# 摘要

用DB作为MQ是一种解决方案, 但是只适用于小吞吐量的系统. 因为DB中为了保证消息不被重复处理, 必然会涉及到锁, 不管是乐观锁还是悲观锁 (optimistic lock and pessimistic lock)都会导致吞吐量上不去. 而且in-DB queue 明显是一种重复造轮子的行为, 应该尽量避免.

普通的Queue可能存在的问题是visibility, 难以对消息进行分析. Visibility可以通过DLQ来增加一部分.

# 内容

普通Queue可能存在的问题:

* ~~消息没有确定被消费~~ (在queue里面, 如果被消费了, 就会被删除)
* 消息的visibility

Schema

```sql
DROP TABLE IF EXISTS messages;
DROP TYPE IF EXISTS message_status;

CREATE TYPE message_status AS ENUM ('init', 'processing', 'completed');
CREATE TABLE messages
(
  id serial NOT NULL,
  account_id character varying(64),
  -- message body
  body character varying(500) NOT NULL,
  created_at timestamptz NOT NULL DEFAULT NOW(),
  -- message status
  status message_status DEFAULT 'init',
  CONSTRAINT message_pkey PRIMARY KEY (id)
);
```

![image](https://user-images.githubusercontent.com/5662692/197344696-73342ad0-cb34-48c9-952e-773d7625c8a7.png)


Fetch messages

不考虑account的情况下, FIFO

```sql
UPDATE messages SET status='processing'
WHERE id IN (
	SELECT id FROM messages 
	WHERE status='init'
	ORDER BY created_at ASC Limit 1 FOR UPDATE
) 
RETURNING id, body
```

考虑account_id, 每个account都要拿最老的message

```sql
UPDATE messages SET status='init'
WHERE id IN (
	SELECT id FROM messages WHERE id in (
		SELECT min(id) FROM messages 
		WHERE status='init' 
		GROUP BY account_id
	) FOR UPDATE 
) 
RETURNING id, body, account_id;
```

```sql
WITH ranked_messages AS (
  SELECT m.*, ROW_NUMBER() OVER (
    PARTITION BY account_id ORDER BY id ASC
  ) AS rn
  FROM messages AS m
)
UPDATE messages SET status='init'
WHERE id IN (
	SELECT id FROM ranked_messages WHERE rn = 1 FOR UPDATE
)
RETURNING id, body, account_id;
```

# 如何实现无锁

模拟MQ中的topic来减少锁冲突
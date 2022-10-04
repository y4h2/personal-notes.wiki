
遍历多行输出

```sh
> echo "test1\ntest2\ntest3" | xargs -I {} echo "print {}"

print test1
print test2
print test3
```

{}为替换用的标记符，可以指定任意字符串
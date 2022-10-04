
核心参考[Richardson Maturity Model](https://martinfowler.com/articles/richardsonMaturityModel.html), 即生成的response告诉用户下一步可以用什么API.

例子：
```
GET /users/123

HTTP/1.1 200 OK
user profile: /users/123/profile
```


API版本控制
- query: `api/student?version=1`
- path: `api/v1/student`
- header: `Accept-Version: v2`


RESTful API的核心
* 将业务模型抽象成资源
* 保证每个资源对应一个唯一的资源标识符
* 用HTTP的方法对资源进行操作


API文档管理
- Swagger


其他常见问题：
- pagination: 参考github [Traversing with pagination](https://docs.github.com/en/rest/guides/traversing-with-pagination)
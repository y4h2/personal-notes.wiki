# Golang

* gjson: [https://github.com/tidwall/gjson](https://github.com/tidwall/gjson)

  快速从json string中读取想要的值
  对应的sjson

* Viper: 配置工具
* Cobra: 命令行工具
* Faker

  generate mock data with struct tag

  [https://github.com/bxcodec/faker](https://github.com/bxcodec/faker)

* Validaor: [https://github.com/go-playground/validator](https://github.com/go-playground/validator)

  custom message

  [https://medium.com/@apzuk3/input-validation-in-golang-bc24cdec1835](https://medium.com/@apzuk3/input-validation-in-golang-bc24cdec1835)

* sqlx: [https://github.com/jmoiron/sqlx](https://github.com/jmoiron/sqlx)
* alice: [https://github.com/justinas/alice](https://github.com/justinas/alice)
  middleware chaining
* [https://github.com/getkin/kin-openapi](https://github.com/getkin/kin-openapi)
  基于openapi v3验证json schema
* goreplay: [https://github.com/buger/goreplay/wiki/Capturing-and-replaying-traffic](https://github.com/buger/goreplay/wiki/Capturing-and-replaying-traffic)
  capture and replay traffic
* [caarlos0/env](github.com/caarlos0/env/v6): read env variable
* req: `github.com/imroc/req`  http client

* httpexpect: https://github.com/gavv/httpexpect  test http request
* [go-linq](github.com/ahmetb/go-linq/v3): 仿c# linq
* yaml的坑

`"gopkg.in/yaml.v2"` 和`"sigs.k8s.io/yaml"`

k8s yaml空值会返回null， yaml.v2会返回[]
k8s yaml能识别json tag
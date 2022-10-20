这里选择的是OpenTelemetry

OpenTracing的规范相比有些老了，但是整体概念和OpenTelemetry还是比较类似的
不过OpenTelemetry除了Tracing外，还有metrics的功能



最主要的概念
- Trace：each trace has a unique trace ID
- Span: Span is a smaller range inside trace

to allow user to locate trace information directly, all API response will contain trace ID


跨进程传递Trace
核心就是传递Trace ID


Go语言
需要理解Context和Span是怎么
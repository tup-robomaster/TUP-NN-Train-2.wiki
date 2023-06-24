# 炼丹实用工具推荐
## 1.网络结构可视化
### Netron
一款很棒的网络结构可视化工具，支持直接导入onnx,xml等多种模型.修改模型必备工具.

![Netron](images/netron.png)

[在线版网址](https://netron.app/)
## 2.运行情况分析
### onnx tool
可以由onnx权重文件计算网络MACs(注意此处是Multiple Add Counts，不是Memory Access Counts,FLOPs=2*MACs,别弄混了)、访存量和参数量.

![onnx tool](images/onnx_tool.png)

[onnx tool](https://github.com/ThanatosShinji/onnx-tool)
### Openvino benchmark_app
OpenVINO自带工具用于分析OpenVINO推理，可以导出各层耗时数据为csv，方便进行分析，做针对性的优化.

![benchmark_app](images/benchmark_app.png)

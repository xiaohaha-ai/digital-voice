# 数字人课件工作台

把 PPT、逐页讲稿、配音和数字人视频放在同一个课件制作流程中。应用可以解析 PPT 内容，并提供声音合成、人物口型生成和背景处理的服务接口。

## 本地运行

```sh
cd ppt-courseware-replica
npm ci
npm run dev:full
```

这条命令会一起启动 React 前端和本地 API。默认配置使用本地解析器和模拟服务，生成真实口型视频需要配置相应的模型服务。配置项和视频生成流程见[课件应用说明](./ppt-courseware-replica/README.md)。

# L02：Vue.js 基础介绍与环境搭建

---



为了使用 `Vue` 最新的 `v3.5.29`，实测时专门升级 `NodeJS` 到最新的 `v25.6.1`（`npm` 对应版本为 `v11.9.0`）。



## 1 使用 create-vue 脚手架

执行命令：

```bash
npm create vue@latest
```

除了项目名称手动输入 `createvue` 外，其余选项全部为否，最终按提示安装依赖、启动开发模式即可：

<img src="../assets/2.2.png" style="zoom: 67%;" />

> [!note]
>
> `package.json` 预定义了三个 `script` 脚本命令：`dev`、`build` 和 `preview`。
>
> 其中 `preview` 必须确保先打包（即存在 `dist` 文件夹）。

在最新版提供的示例代码中，图标组件全部使用 `SVG` 格式，最终的打包结果也只有 `JS` 文件，没有专门的 `svg` 文件了：

![](../assets/2.3.png)



## 2 勘误

书中笔误：误将 `http-server` 当成 `Node` 内置的扩展服务，其实原文中的 `http-server` 也好、`hs` 也好，都是 `npm` 平台发布的一个第三方工具包，正常情况下需要提前用 `npm install` 安装；哪怕用 `npx` 命令直接运行 `npx http-server`，系统也会临时安装 `http-server`，然后再执行。

`npx` 的临时安装目录可通过 `npm config get cache` 命令定位：

![](../assets/2.1.png)
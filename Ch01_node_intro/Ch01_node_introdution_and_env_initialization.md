# 第一章：Node.js 基础与环境搭建

---



## 1 增补彩图

`Node.js` 系统架构图（补全彩图）：

![](../assets/1.1.png)

异步 `I/O` 的流程：

![](../assets/1.2.png)

来源：https://devopedia.org/node-js



## 2 关于 Transloadit

在介绍 `Node.js` 的主要应用场景时提到了 `Transloadit`：

<img src="../assets/1.3.png" style="zoom:50%;" />

以下是 `DeepSeek` 的补充说明：

你提到的 **Transloadit**，正是利用 `Node.js` 流式数据处理能力的一个典范。简单来说，它是一个非常强大的 **文件上传与处理API服务**，可以看作是开发者处理文件的【瑞士军刀】。

它核心做的事情是，将开发者从繁杂的多媒体文件处理（如上传、编码、转码、优化等）中解放出来。开发者只需通过简单的API调用，就能实现复杂的文件处理流程。

### 🛠️ Transloadit 能做什么？

`Transloadit` 提供了超过 80 种处理文件的“机器人”（`Robots`），覆盖了几乎所有常见的文件操作场景：

- **视频处理**：进行视频编码、转码，生成适用于不同网络环境的 `HLS` 或 `MPEG-DASH` 流，提取视频截图、添加水印等。
- **图像处理**：调整图像大小、裁剪、应用滤镜、生成缩略图，甚至进行光学字符识别（`OCR`）来提取图片中的文字。
- **音频处理**：转换音频格式、提取音频波形、调整音量等。
- **文档处理**：将 `PDF`、`Word`、`PPT` 等文档互相转换，合并或拆分 `PDF` 文件，以及从扫描的文档中提取文本内容。
- **AI 赋能**：利用 `AI` 能力，可以转录视频/音频中的语音为文字（生成字幕）、检测图像中的人脸、翻译文档中的文本，甚至根据自定义的数据结构（`Schema`）从文件中提取结构化信息

### 💡 为什么它是“流式数据”的好例子？

你最初的描述非常准确，`Transloadit` 正是 `Node.js` 流式处理能力的完美体现：

1. **边传边处理**：传统的 `Web` 应用需要等待整个文件上传完成后，服务器才能开始处理。而 `Transloadit` 充分利用了 `Node.js` 的流式特性，可以在 **文件上传的过程中就开始处理**。例如，它支持 `tus` 协议，可以实现 **断点续传**，这对于处理大文件或网络不稳定的环境至关重要。
2. **管道化的工作流**：你可以将多个处理步骤像管道一样连接起来。比如，一个“实时文件上传系统”的工作流可以是：`接收上传的视频流` → `实时转码为不同分辨率` → `提取视频截图` → `将处理结果存储到云存储`。整个流程是流式、高效的，无需等待前一步完全完成再开始下一步。

### ⚙️ 其他技术亮点

- **开源基因**：`Transloadit` 的创始人是 `Node.js` 的早期贡献者，他们还创建了著名的开源文件上传库 **Uppy** 和断点续传协议 **tus**，这些项目也都被广泛使用。
- **简单集成**：它提供了 `Node.js`、`Python`、`iOS`、`Android`、`Flutter` 等多种平台的 `SDK`（软件开发工具包），几行代码就能集成到现有应用中。
- **MCP 服务器**：最近他们还推出了官方的 `MCP` 服务器，允许 `AI` 代理通过自然语言直接调用其 80 多种媒体处理功能，进一步降低了使用门槛。



> [!note]
>
> `package-lock.json` 文件是 `npm v5` 版本后新增的功能。该文件在运行 `npm install` 命令后自动生成，可以锁定当前安装的小版本号，从而避免因依赖包自动升级到最新版本导致的版本冲突问题。



## 3 关于删除 main 和新增 private 的详细解释

在 Node.js 项目中，`package.json` 文件扮演着元数据管理的核心角色。教程中有时会**删除 `main` 字段**并**添加 `"private": true`**，主要基于以下考虑：

------

### 1️⃣ 删除 `main` 字段

- **`main` 的作用**：指定当其他模块通过 `require('你的包名')` 引入该包时，默认加载的入口文件（例如 `"main": "index.js"`）。
- **为什么删除**：
  - **项目类型不同**：如果教程项目是一个**应用程序**（例如一个 Web 服务器、命令行工具），而不是一个**可复用的库**，那么它不需要被其他项目 `require`。此时 `main` 字段没有实际意义，删除后可以避免初学者误以为必须设置。
  - **简化理解**：一些入门教程希望聚焦于核心代码，避免让新手被 `package.json` 中的非必要字段分散注意力。
  - **避免误导**：如果项目中有多个入口文件（如 `src/` 下的多个模块），删除 `main` 可以防止别人误将该应用当作库来使用。

------

### 2️⃣ 添加 `"private": true`

- **`private` 的作用**：设置为 `true` 后，npm 会拒绝将包发布到公共仓库（执行 `npm publish` 时会报错），同时也能避免某些工具（如 lerna）意外处理该包。
- **为什么添加**：
  - **防止意外发布**：教程项目通常只是练习或示例，不适合发布到 npm。设置 `private: true` 可以**杜绝学习者因误操作而将本地项目发布到全球公开仓库**，保护隐私并避免垃圾包。
  - **强调项目性质**：明确告知阅读者“这是一个私有项目/应用，不打算作为依赖被他人安装”，符合教程的上下文。
  - **兼容性提示**：某些现代构建工具（如 Vue CLI、Create React App 创建的初始项目）也默认添加 `"private": true`，这是常见的行业实践。

------

### ✅ 组合使用的意义

当这两个配置同时出现时，传达的信息非常清晰：

> **这是一个独立的应用程序，不会被其他项目依赖，也严禁意外发布到 npm 仓库。**

这种设置常见于：

- 教学示例代码
- 快速启动模板
- 公司内部项目（需配合私有仓库）
- 个人练习项目



## 4 勘误

问题描述：安装 `webpack-dev-server` 后，只要定义 `dev` 脚本 `"dev": "webpack-dev-server"`，或者直接 `npx webpack serve`，就能打开 `http://localhost:8080` 本地服务。默认的根路径本应该是 `E:\VueProjects\public`，书中截图却是 `E:\VueProjects\dist`，导致实测打开 `http://localhost:8080` 报错：

![](../assets/1.4.png)

解决方案有两个：

- 创建 `public` 文件夹，并将 `index.html` 文件放进去；

- 修改 `webpack.config.js`，将默认的 `public` 目录改为 `dist`（`L14`）：

  ```js
  const path = require('node:path');
  /**
   * module: exports
   */
  module.exports = {
    entry: './src/index.js',
    output: {
      filename: 'bundle.js',
      path: path.resolve(__dirname, 'dist')
    },
    mode: 'development',
    devServer: {
      static: {
        directory: path.resolve(__dirname, 'dist')
      }
    }
  }
  ```

修改后：

![](../assets/1.5.png)

至于课件提供的配置有很多冗余内容，而且动态更新页面根本不用显式引入 `webpack.HotModuleReplacementPlugin` 插件，真正关键配置只有 `devServer.static.directory`：

```js
// 原课件
const path = require('path');
const webpack = require('webpack');
/**
 * module : exports
 */
module.exports = {
  entry: './src/index.js',
  output: {
    filename: 'bundle.js',
    path: path.resolve(__dirname, './dist')
  },
  mode: 'development',
  devServer: {
    // contentBase: path.resolve(__dirname, './dist'),
    static: {
      directory: path.join(__dirname, './dist'),
    },
    compress: true,
    // hot: true,
    // inline: true,
    open: true,
    port: 8080
  },
  module: {
    rules: [
      {
        test: /\.(html)$/,
        use: {
          loader: 'html-loader'
        }
      }
    ]
  },
  plugins: [
    new webpack.HotModuleReplacementPlugin()
  ]
};
```


下面是完整的中文 README，直接复制粘贴即可。

操作步骤

1） 回到你的仓库首页，点 Add file → Create new file

2） 文件名填：

README.md

3） 把下面分割线里的全部内容粘贴进去

4） 提交说明填 添加中文说明文档，选 Commit directly to the main branch，点 Commit changes

# 图片转 PDF · 离线工具箱

纯本地运行的图片转 PDF 工具，支持 OCR 识字、加水印、透视矫正与导出 TXT。
**图片不上传任何服务器，断网可用。**

## 功能

**基础转换**
- 多图批量转 PDF，可拖拽排序
- 页面尺寸自适应（A4 / Letter / 原图尺寸）
- 页边距、图片缩放、对齐方式微调
- 单页旋转（90° / 180° / 270°）

**图像处理**
- 透视变换拉正（拍摄歪斜的纸张自动校正）
- 自动纠偏（扫描 -8° 到 +8° 找最锐利角度）
- 去摩尔纹、去折痕
- 白平衡、暗角修正、纸纹颗粒
- 亮度 / 对比度 / 饱和度调节

**OCR 与导出**
- 中文 + 英文识别，可导出纯文本 TXT
- 导出**可搜索 PDF**（文字层叠加在图像上，能选中、能复制、能 Ctrl+F 搜索）

**其他**
- 加水印（文字水印，可调透明度、角度、位置）
- PDF 打开密码（128 位 RC4）

## 使用方法

### 方式一：直接打开（推荐先用这个）

下载 `index.html`，双击用浏览器打开即可。

图片转 PDF、加水印、旋转、图像处理这些功能**全部可用**。

### 方式二：本地服务器（需要 OCR 时用这个）

OCR 功能依赖 Web Worker，浏览器在 `file://` 协议下会禁止启动，
所以**用 OCR 必须起一个本地服务器**。

进入文件所在目录，执行：

bash
python3 -m http.server 8000

然后浏览器访问：

http://localhost:8000

> 没有 Python 的话，用任意静态服务器都行，比如 VS Code 的 Live Server 插件。

## OCR 配置（首次使用必看）

OCR 引擎不打包在本仓库里，需要自己下载一次。

**1.** 到 tesseract.js 官方仓库下载这几个文件：
   - `tesseract.min.js`
   - `worker.min.js`
   - `tesseract-core-simd.wasm.js`
   - `chi_sim.traineddata`（中文语言包）
   - `eng.traineddata`（英文语言包）

   下载地址：https://github.com/naptha/tesseract.js

**2.** 在本工具同目录下新建 `ocr` 文件夹，把上面文件全部放进去，目录结构如下：

你的目录/
├── index.html
└── ocr/
    ├── tesseract.min.js
    ├── worker.min.js
    ├── tesseract-core-simd.wasm.js
    ├── chi_sim.traineddata
    └── eng.traineddata

**3.** 刷新页面，OCR 功能即可使用。

> 中文语言包约 30–40 MB，首次加载会慢一些，之后浏览器会缓存。

## 技术说明

- **PDF 生成器为手写实现**，未依赖 jsPDF / pdf-lib 等第三方库
- MD5 与 RC4 算法自行实现，用于 PDF 加密
- 透视矫正通过解 8 元线性方程组计算单应矩阵
- 自动纠偏基于行投影锐度扫描
- 可搜索 PDF 通过 PDF 文字渲染模式 `Tr 3` 实现隐藏文字层
- 全程无网络请求，无任何第三方域名调用

## 浏览器要求

建议使用 Chrome / Edge 90 以上版本。
Firefox 需手动开启 SharedArrayBuffer 支持。

## 许可证

本项目采用 MIT 许可证，可自由使用、修改、分发，无需授权。

粘贴后检查两处

第一处：python3 -m http.server 8000 那行，确认没被格式吃掉

第二处：目录结构那个代码块，缩进要对齐，否则显示会乱

提交完刷新仓库首页，README 会自动渲染成漂亮的页面，你的项目就算发布完成了。

之后如果想让别人能直接在线打开试用（不用下载），可以再开 GitHub Pages，两分钟的事。需要的话告诉我。

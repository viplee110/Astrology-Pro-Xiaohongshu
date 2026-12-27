# Astrology Pro — 小红书小工具技术候选版
免费本地专业排盘，非科学命运预测。禁止静默使用缺失的星历数据或近似降级。保留原 Swiss Ephemeris 2.10.03 的计算算法、星历、10宫位制、19星体、13虚点、12恒星、22专业报告类别。输入在内存进行计算，不收集、传输或保存身份/历史；仅用户主动操作时通过官方原生相册接口保存报告图。
 
## 当前版本
候选包 Astrology-Pro-XHS-candidate.zip（尚未正式发布）。生成的静态产物 dist/ 与本源码对应。老版抖音发布包和用户原始 GitHub 不做任何修改。发布前须按小红书创作后台当次的官方口令/Skill再次预检，真实安卓和iOS测试、原生存图、OCR、平台分类审查，确认 AGPL 对应源码发布位置，不以模拟结果替代手机真机验收。

## Build
1. Node 20+，按 buildtools/package.json 中固定版本安装依赖。运行已包含的纯 JS Swiss 引擎源文件，无 WASM 在运行时执行。
2. 复制 build/index-template.html 到 dist/index.html；复制 build/styles-template.css 到 dist/styles.css。
3. 在本目录运行 python build/split-data.py；node build/bundle.cjs；只压缩 dist 内部文件为 ZIP。build/bundle.cjs 使用实测 esbuild 与 JS polyfills。
4. 基础生成由 Swiss Ephemeris 的精确 WASM 制品经 Binaryen 134.0.0 的 wasm2js --all-features --emscripten 在构建时转换，然后 build/prepare.py 根据原版 loader 和完整数据拆分嵌入（该历史脚本生成初始 loader，后续增加本地文件存在性/长度检查；保留最终源码为准）。原上游 C 源码及精确星历在 upstream/，原版 WASM 及其数据作为验证和转换输入保留，不进入 dist。省去仅用于任意编号名录的 seasnam.txt，不改变本项目的19星体、12固定星等专业计算。
5. 回归 build/compare.mjs、build/check-flags.mjs、build/test-ui.cjs。比较脚本依赖原 staged-web 的同版本代码，原项目保持独立。测试用合成日期城市，未使用个人资料。模拟测试中相册桥接为 mock，不可代表真实手机。
6. 完整许可证/第三方声明见 upstream/ 与 HTML 内的软件许可。源文件保留版权；AGPL-3.0-or-later。

## 1.0.1
三视图输入／星盘／报告固定导航，避免小工具容器滚动跳转失效；报告数字按完整词元换行，避免坐标、度数和日期断裂。

## 1.0.2
调整专业轮盘的四色星座环、对比度、符号字号与图例；移动端固定安全区域和底部导航独立，避免宿主状态栏遮挡正文。所有数值原样。

## 1.0.3
轮盘星体和虚点标签自动空间避让；细引导线及精确位置圆点指向星体实际黄经。星历、星体和相位数值不变。

## 1.0.4
新增全文文本全选（系统菜单手动复制；没有调用平台禁用的剪贴板 API），本类别长图、当前模板全文长图一键保存，完整保留原始 Markdown 字符。长报告按可读字号和每张最大 1080×3600 像素自动编号分图；保存前确认超长报告，保存中可停止，逐项统计已确认成功图片。优先原生临时文件和相册桥接；失败明确提示，支持旧版单次图片保存和手动选中文本。未修改星历、专业计算或原始数据模板。build/test-export.cjs 检查全文选择、相册桥接模拟成功及失败、旧客户端回退，真机复制菜单和相册读取需要另验。

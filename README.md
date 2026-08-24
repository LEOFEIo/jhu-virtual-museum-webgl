# 江汉大学虚拟校史馆 WebGL

这是从原 Unity 项目独立导出的浏览器版本，不替换 Windows 成品。

## 在线发布

仓库使用 GitHub Actions 部署到 GitHub Pages。`main` 分支更新后会自动发布。

展厅主数据以小型 LFS 分块保存，发布流程会自动无损合并为 Unity 需要的单个数据文件。

首次进入需要下载约 297 MB，建议使用最新版 Chrome 或 Edge，并在桌面设备上访问。

## 本地预览

WebGL 不能直接双击 `index.html` 运行，需要通过本地静态服务器打开此目录。

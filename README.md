# 宇宙第一工作台 · 公开版本清单

这个仓库只做一件事：让桌面版在启动时能匿名检查有没有新版本。

## 为什么单独建一个公开仓库

主仓库 `yuzhouwudidiyigongzuotai` 是私有的，GitHub 对私有仓库的 Release 接口匿名请求返回 404，桌面版无法直接查询。所以把**版本元数据**（不含任何源码、密钥、Cookie、用户数据）单独放在这个公开仓库，桌面版启动时读 `version.json` 比对本地版本。

## 文件内容

`version.json` 只包含：版本号、发布日期、更新说明、Release 页面链接、安装包文件名。

**不包含**：源码、API Key、Cookie、用户稿件、任何个人信息。

## 下载说明

安装包本体仍托管在私有主仓库的 GitHub Release（见 `downloadUrl`）。因为仓库私有，下载时需要在浏览器里登录 GitHub 账号。这是有意为之，避免安装包被匿名分发。

## 更新流程（维护者）

每次发布新版后，更新 `version.json` 的 `version` / `tag` / `publishedAt` / `title` / `notes` / `releaseUrl` / `downloadUrl` / `assetName` 字段并提交即可。桌面版下次启动会自动读到新版本并提示。

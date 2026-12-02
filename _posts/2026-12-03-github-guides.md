---
title: "GitHub 新手指南"
date: 2026-12-02
---

## github 账号注册

注册入口 https://github.com/signup

学生认证申请说明 https://docs.github.com/zh/education/about-github-education/github-education-for-students/about-github-education-for-students 


## 网速问题

github 服务器在国外，在国内能访问，但是速度很慢，需要魔法。代码下载最好配置代理或使用镜像。

### github 代理配置

github 代理配置

```
git config --global http.https://github.com.proxy http://代理IP:端口
```

取消代理
```
git config --global --unset http.https://github.com.proxy
```

或使用在线工具 [https://git-zh.com/tools/git-proxy](https://git-zh.com/tools/git-proxy)

### github 镜像下载

github 服务器在国外，国内能访问但是速度很慢，需要魔法，或通过
[github 镜像](https://git-zh.com/git-mirrors)。

## git 和 github 区别和关系
git 是只是命令行工具，github 是网站平台
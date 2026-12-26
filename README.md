# 基于微信小程序的校园报修管理系统

> 毕业设计项目 · 26 毕设 · 编号 2653

面向高校后勤报修场景，采用 **微信小程序 + Spring Boot + Vue 3 管理后台** 架构，实现「在线报修 → 工单派发 → 维修处理 → 结果回填 → 评价反馈 → 数据统计」的全流程线上闭环，解决传统电话、纸质登记、微信群沟通中信息易遗漏、进度不透明、统计困难等问题。

## 功能概览

| 角色 | 主要功能 |
| --- | --- |
| 学生端（微信小程序） | 注册登录、在线报修（故障描述、故障图片、紧急程度）、扫码报修、报修进度查询、常见故障方案、意见反馈 |
| 维修员端 | 接收工单、处理维修、回填维修结果、上传维修图片、查看评价 |
| 管理端（Vue 后台） | 数据看板、报修信息管理、地点信息、设备信息、管理员信息、微信用户管理、意见反馈管理、报修助手管理、部门信息 |

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 小程序端 | 微信小程序原生（共 15 个页面） |
| 管理后台 | Vue 3、Vue Router 4、Vuex 4、Element Plus、ECharts、Axios、Vue CLI |
| 后端服务 | Spring Boot 2.5.8、MyBatis、PageHelper、MySQL 8、Redis（Jedis）、weixin-java-mp 3.9.0 |
| 数据库 | MySQL，数据库名 `tubage` |

## 界面截图

### 微信小程序端

| 首页 | 新建报修 | 提交成功 |
| :---: | :---: | :---: |
| ![小程序首页](screenshots/01-home.png) | ![新建报修](screenshots/09-new-repair.png) | ![提交成功](screenshots/04-repair-submit.png) |

### 管理后台（Vue 3）

| 数据看板 | 报修信息列表 | 地点信息 |
| :---: | :---: | :---: |
| ![数据看板](screenshots/03-dashboard.png) | ![报修信息列表](screenshots/05-repair-list.png) | ![地点信息](screenshots/02-address.png) |

| 编辑保存提示 | 报修图片查看 | 删除确认 |
| :---: | :---: | :---: |
| ![编辑保存提示](screenshots/06-edit-success.png) | ![报修图片](screenshots/07-repair-images.png) | ![删除确认](screenshots/08-delete-confirm.png) |

## 目录结构

```text
26bishe-2653-campus-repair-system/
├── README.md                 # 项目说明文档
└── screenshots/              # 系统运行截图（9 张）
    ├── 01-home.png           # 小程序首页
    ├── 02-address.png        # 地点信息管理
    ├── 03-dashboard.png      # 数据看板
    ├── 04-repair-submit.png  # 报修提交成功
    ├── 05-repair-list.png    # 报修信息列表
    ├── 06-edit-success.png   # 编辑保存提示
    ├── 07-repair-images.png  # 报修图片查看
    ├── 08-delete-confirm.png # 删除确认
    └── 09-new-repair.png     # 新建报修表单
```

## 联系与咨询

需要完整毕业设计资料（源码、论文、答辩 PPT、演示视频）或相关定制开发，欢迎联系微信：**ykw5771323**（添加请备注「毕设」）。

## 说明

- 本仓库仅用于展示项目说明与界面截图，完整的源码、论文、PPT 与演示视频保存在本地资料中，未在此公开。
- 项目资料包括：毕业论文、开题报告、答辩 PPT、小程序/后端/管理后台源码、数据库脚本与演示视频。

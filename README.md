# 基于SpringBoot+Vue的关于王者荣耀游戏论坛的网站管理系统

**项目编号** `A-069`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-069，基于SpringBoot+Vue的关于王者荣耀游戏论坛的网站管理系统」。具体材料以回复为准。

## 项目简介

本系统是一个关于王者荣耀KPL职业联赛的综合性游戏论坛网站管理系统，包含前台展示和后台管理两大部分。

为管理员提供帖子、工单、比赛、团队、用户、新闻等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 FrontController、TicketController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员(admin)**　系统最高权限，可管理所有内容。
- **普通用户(user)**　注册用户，可浏览内容、发帖、评论、购票等。
- 角色列表、新增、编辑、删除角色。

#### 核心功能

**首页**

- 轮播Banner展示（KPL宣传海报、亚运会专题图等）。
- 最新赛事预告、近期赛程、实时比分提示。
- **快捷入口**　赛事介绍、战队、名人堂、社区、购票。
- 底部网站简介、版权信息、联系方式。

**KPL赛事介绍**

- KPL王者荣耀职业联赛的起源、发展历程、赛事定位。
- 春季赛、夏季赛、季后赛、总决赛等全年赛事体系说明。
- **赛制规则讲解**　BO5、BO7、全局BP、巅峰对决。
- 历届冠军、银龙杯、FMVP荣誉体系展示。
- KPL赛事价值与电竞体育化发展。

**KPL入运动会**

2018雅加达亚运会（表演项目）介绍。2022杭州亚运会（正式竞赛项目）国家队阵容与金牌历程。电竞体育化、正规化发展成果展示。

**赛事中心**

- **本赛季完整赛程表**　比赛时间、对阵战队、比赛地点。
- 实时比分、胜负结果、赛事状态更新。
- **历史赛事战报**　比赛回顾、数据统计。
- 战队积分榜、胜负排行、赛季数据分析。
- 按时间、战队、赛季筛选赛事信息。

**战队专区**

- KPL全部现役战队列表，支持按赛区查看。
- **战队详情页**　Logo、成立时间、主场、介绍。
- **战队荣誉**　冠军次数、季后赛成绩。
- 现役选手阵容、教练团队介绍。

**选手名人堂**

- KPL传奇选手、现役明星、FMVP获得者、亚运选手。
- **选手详情**　ID、位置、生涯数据、荣誉成就。
- **按位置分类**　对抗路、打野、中路、发育路、游走。

**电竞社区**

- **板块分类**　赛事讨论、战队交流、选手话题、电竞闲聊。
- 热门话题、精华帖子、最新发帖展示。

**赛事购票系统**

- **可购票线下赛事展示**　常规赛、季后赛、总决赛。
- 赛事时间、场馆地址、票价区间显示。
- 我的订单、购票记录、电子票信息查看。

**用户中心**

- 我的帖子、我的评论、我的收藏管理。
- **消息通知**　系统公告、评论回复、点赞提醒。

**数据统计首页（Dashboard）**

5-7个数据统计图表，一屏展示。用户统计（注册趋势、活跃用户）。帖子统计（发帖趋势、板块分布）。订单统计（订单趋势、收入统计）。

**用户管理**

用户列表（分页）、搜索、查看详情。编辑用户信息、禁用/启用用户。

隐藏菜单管理选项（在分配菜单时隐藏菜单管理项）。

发布、编辑、删除赛事新闻与公告。

**赛事管理**

添加赛程、录入比分、编辑战报。赛事列表（分页）、按赛季/状态筛选。

选手列表（分页）、按位置/战队筛选。

帖子列表（分页）、按板块/状态筛选。

#### 系统设计

**技术要求**

文件上传保存到D盘项目同名目录。菜单根据角色权限动态获取。个人信息功能（修改信息、密码、头像同步显示）。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/01.jpg)
[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/02.jpg)

[![演示视频 00:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/03.jpg)
[![演示视频 00:42](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/04.jpg)

[![演示视频 01:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/05.jpg)
[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/06.jpg)

[![演示视频 01:08](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/07.jpg)
[![演示视频 01:11](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/08.jpg)

[![演示视频 01:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-069/09.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-069」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

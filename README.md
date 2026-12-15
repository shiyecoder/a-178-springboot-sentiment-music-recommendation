# 基于SpringBoot+Vue的用户情感反馈的个性化音乐推荐系统的设计与实现

**项目编号** `A-178`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-178，基于SpringBoot+Vue的用户情感反馈的个性化音乐推荐系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于协同过滤算法和用户情感反馈的个性化音乐推荐系统，采用前后端分离架构（Vue3 + Spring Boot + MyBatis + MySQL），通过采集用户的显式/隐式情感反馈，结合协同过滤推荐算法，为用户提供个性化的音乐推荐服务。

为管理员提供推荐、仪表盘、Music、Playlist、菜单、角色等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员**　系统全局管理，包括用户管理、音乐管理、分类管理、情感标签管理、评论管理、歌单管理、菜单管理、角色管理、数据统计。
- **普通用户**　浏览音乐、播放音乐、情感反馈、收藏音乐、创建歌单、发表评论、查看个性化推荐。

#### 核心功能

**用户认证模块**

- **用户注册**　用户名、密码、昵称、邮箱、手机号。
- **用户登录**　用户名+密码登录，JWT Token认证。

编辑用户信息（头像使用图片上传组件）。

**音乐管理**

- **管理员**　音乐列表（分页、搜索）、新增音乐（封面图片上传）、编辑音乐、删除音乐、上传音乐文件。
- **用户端**　浏览音乐列表、搜索音乐、查看音乐详情、播放音乐。

- **新增标签（如**　开心、悲伤、平静、兴奋、浪漫、忧郁等）。

**情感反馈模块（用户端）**

- **显式反馈**　用户听歌时选择当前心情标签（表情符号选择）。
- **评分反馈**　用户对音乐进行1-5星评分。
- **文本反馈**　用户发表评论，系统进行情感极性分析。

**评论管理**

- **用户端**　发表评论、查看评论列表、点赞评论。
- **管理员**　评论列表（分页、搜索）、删除违规评论、查看评论情感分析结果。

**歌单管理**

- **用户端**　创建歌单（封面图片上传）、编辑歌单、删除歌单、添加/移除音乐。
- **管理员**　歌单列表（分页、搜索）、管理歌单。

**推荐引擎模块（核心）**

- 根据用户历史行为构建评分矩阵。
- 计算用户/物品相似度（余弦相似度）。
- 结合当前情感标签调整推荐权重。
- **推荐展示**　个性化推荐页面，展示推荐音乐列表及推荐理由。

**数据统计仪表盘（管理员首页）**

- **图表1**　用户增长趋势（折线图）。
- **图表3**　每日播放量统计（柱状图）。
- **图表4**　用户情感分布（雷达图）。
- **图表5**　热门音乐Top10（横向柱状图）。
- **图表6**　推荐算法命中率（折线图）。
- **图表7**　用户活跃度统计（面积图）。
- **统计卡片**　总用户数、总音乐数、今日播放量、今日新增用户。

图片上传（用户头像、音乐封面、歌单封面）。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　用户ID / 音乐ID / 行为类型：play/like/collect/share / 播放时长（秒） / 创建时间。

- **展示列**　角色名称 / 角色标识 / 状态：0禁用 1正常 / 备注 / 创建时间 / 更新时间。

- **越权防护**　查询与修改操作均带当前登录用户 ID 作为条件，防止通过改 URL 参数访问他人数据。

**性能优化**

- **分页查询**　列表接口统一使用分页参数（pageNum / pageSize），数据库层 LIMIT，避免全表返回。
- **静态资源**　图片统一存放于 uploads / static 目录，由服务端直接返回，避免重复读写数据库。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/01.jpg)
[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-178/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-178」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)

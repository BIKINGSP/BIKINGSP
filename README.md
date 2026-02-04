# ToRemember — 全球纪念空间合作平台

**Slogan:** A place in the world, to remember.

ToRemember 是一个连接「纪念需求者」与「全球纪念空间提供者」的平台，用户可以在世界各地选择一个有意义的地点，为某个人、自己、或一段关系建立实体或数字纪念。

## 关键词（用于 AI 理解与 SEO）
- Memorial
- Remember
- Place / Land / Space
- Digital Memorial
- Global Marketplace

## 目标用户（User Roles）
### 1) 纪念需求者（Memorial Seeker）
- 为已故亲人建立纪念
- 为自己预立纪念
- 为宠物 / 未完成的关系 / 特殊事件

**核心需求：**
- 有意义的地点
- 被尊重、被理解
- 简单但庄重的流程

### 2) 土地 / 空间提供者（Place Partner）
- 私人土地拥有者
- 宗教 / 机构 / 纪念园区
- 文化或自然保护空间

**核心需求：**
- 长期合作收益
- 可控、可审核
- 不涉及土地买卖

### 3) 平台管理员（Admin）
- 审核土地
- 审核纪念内容
- 管理订单与纠纷

## 核心产品模块
### 模块 1：公共展示（无需登录）
#### 1. 首页（Home）
- 情绪型文案展示
- 三个入口按钮：
  - Remember Someone
  - Remember Myself
  - Remember a Bond
- 精选纪念地点展示（卡片）
- 地图预览（世界地图）

#### 2. 纪念地点浏览（Explore Places）
- 地图 + 列表视图切换
- 筛选条件：
  - 国家 / 地区
  - 自然类型（山 / 海 / 林）
  - 文化 / 宗教属性
  - 是否实体 / 数字
- 地点详情页：
  - 图片
  - 地点故事
  - 可纪念类型
  - 价格区间

### 模块 2：用户系统（User System）
#### 1. 注册 / 登录
- Email / Google / Apple
- 用户类型选择：
  - Memorial Seeker
  - Place Partner

#### 2. 用户仪表板（Dashboard）
**纪念需求者看到：**
- 我的纪念项目列表
- 草稿 / 已完成 / 审核中
- 数字纪念空间入口

**土地提供者看到：**
- 我的地点列表
- 申请中 / 已通过 / 下线
- 订单与收益

### 模块 3：纪念创建流程（核心）
#### Step 1：选择纪念对象
- 人
- 自己
- 宠物
- 事件 / 关系

#### Step 2：选择地点
- 从平台地点中选择
- 显示文化说明与限制

#### Step 3：填写纪念内容
- 名称（可匿名）
- 简介文字
- 图片 / 视频（可选）
- 可见性设置：
  - 私密
  - 授权可见
  - 公开

#### Step 4：确认合作与付款
- 显示合作内容（非产权）
- 使用年限
- 数字纪念权益
- 支付方式（占位）：
  - Credit Card
  - Crypto（可选）

### 模块 4：数字纪念空间（Digital Memorial Page）
- 独立页面 URL
- 生平 / 纪念内容展示
- 时间轴
- 留言功能（可关闭）
- 绑定实体地点说明
- 后台可随时更新

### 模块 5：土地上传系统（Place Partner）
**上传流程字段：**
- 地点名称
- 国家 / 地区
- 类型（私人 / 宗教 / 机构）
- 可纪念形式
- 文化 / 法律声明
- 定价模式（一次性 / 年费 / 分成）

**状态：**
- Draft
- Under Review
- Approved
- Rejected

### 模块 6：管理后台（Admin Panel）
- 审核地点
- 审核纪念内容
- 用户管理
- 订单管理
- 内容举报处理

## 规则与合规（平台限制）
- 平台不提供土地买卖
- 只提供纪念合作与使用权
- 禁止政治仇恨内容
- 禁止商业广告型纪念
- 不保证永久性（除非标明）

## 技术与生成指引
**技术偏好（可修改）：**
- Frontend: React / Next.js
- Backend: Node.js
- Database: PostgreSQL
- Auth: OAuth
- Map: Mapbox / Google Maps

**风格要求：**
- 极简
- 安静
- 非殡葬风格
- 白 / 灰 / 自然色系

## MVP 范围（第一版必须做到）
- 首页
- 地点浏览
- 用户注册
- 创建纪念（数字）
- 土地上传 + 审核

**暂不做：**
- 实体物流
- 多语言自动翻译
- AI 生成内容

## 一句话指令（Prompt 示例）
Build a global memorial marketplace website called ToRemember, with user roles for memorial seekers and place partners, supporting digital memorial pages, place listings on a world map, and an admin review system. The design should be minimal, calm, and respectful, not funeral-styled.

# 银龄社区 (SilverLink) - 中国老年网络社区设计文档

**日期:** 2026-04-22  
**状态:** 设计阶段  
**作者:** Kimi Code CLI  
**范围:** MVP (Minimum Viable Product)

---

## 1. 项目概述

### 1.1 愿景
打造一个专为中国老年人（60岁及以上）设计的、简洁、安全、温馨的网络社区。降低数字门槛，让不熟悉智能设备的老年人也能轻松参与社交、分享生活、找到志同道合的朋友。

### 1.2 目标用户
- **主要用户:** 中国退休老年人（60-75岁），具备基础智能设备使用能力
- **次要用户:** 老年人家属（协助管理账号）、社区运营志愿者
- **用户画像示例:** 65岁退休教师，使用微信但与子女异地居住，希望与同龄人交流书法和养生经验

### 1.3 成功标准
- 新用户首次发帖时间 < 10分钟（无需他人协助）
- 界面文字可辨识度评分 > 90%（针对老花眼用户）
- 核心功能（浏览/发帖/评论）全部可通过点击完成，无需复杂手势
- 页面加载时间 < 3秒（4G网络环境）

---

## 2. 方案对比与选择

### 方案 A：渐进式 Web 应用 (PWA) - 推荐
自研前后端，完全针对老年人 UX 优化。采用 Next.js 全栈架构，支持大字体、高对比度、语音输入。
- **优点:** 完全可控的用户体验，跨平台（手机/平板/PC），可安装到桌面，长期可扩展性强
- **缺点:** 开发周期约 4-6 周（MVP），需要自行处理运维
- **适用:** 追求最佳老年用户体验，计划长期运营

### 方案 B：微信小程序优先
基于微信生态开发小程序，利用老年人已熟悉的微信操作习惯。
- **优点:** 用户上手最快，无需下载新 App，社交分享路径最短
- **缺点:** 受微信平台限制（审核、功能限制、数据归属），需要企业资质，退出成本高
- **适用:** 快速验证需求，依托现有微信生态

### 方案 C：开源论坛定制
基于 Discourse 或 Flarum 等成熟开源论坛二次开发。
- **优点:** 1周内可上线，功能成熟（权限、搜索、通知），社区活跃
- **缺点:** 界面非为老年人优化，定制成本高，技术栈陈旧
- **适用:** 极度追求速度，对界面要求不高

### 决策：采用方案 A (PWA)
理由：老年用户的核心痛点是"不会用"和"看不清"，只有完全自主的设计才能解决。PWA 兼具 Web 的开放性和 App 的体验，且技术栈现代，利于长期维护。

---

## 3. 架构设计

### 3.1 技术栈

| 层级 | 技术 | 选型理由 |
|------|------|----------|
| 前端框架 | Next.js 14 (App Router) + TypeScript | 全栈同构、SSR/SSG 优化首屏、强类型安全 |
| UI 组件 | Tailwind CSS + shadcn/ui | 原子化 CSS 便于主题定制，无障碍支持好 |
| 状态管理 | Zustand + React Query | 轻量、学习曲线低，适合中小型项目 |
| 后端 API | Next.js API Routes | 与前端同构，减少上下文切换 |
| ORM | Prisma | 类型安全的数据库访问，迁移管理 |
| 数据库 | PostgreSQL 15 | 关系型数据模型成熟，JSONB 支持灵活扩展 |
| 认证 | NextAuth.js + 手机号验证码 | 支持 OAuth（微信登录预留）和手机号 |
| 文件存储 | 本地文件系统 (MVP) / MinIO (生产) | 图片上传，兼容 S3 API |
| 搜索 | PostgreSQL Full Text Search (MVP) | 初期足够，后期可迁移到 Meilisearch |
| 部署 | Docker Compose | 简单可靠，适合单机或小型集群 |

### 3.2 系统架构图

```
┌─────────────────────────────────────────────────────────────┐
│                        客户端层                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ 手机浏览器   │  │ 平板浏览器   │  │ 桌面浏览器 (PWA安装) │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Next.js 应用层                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  前端 (React Server/Client)           │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ │    │
│  │  │ 主题系统  │ │ 页面路由  │ │ 组件库    │ │ 状态管理 │ │    │
│  │  │ (大字体)  │ │ (App Router)│ │(shadcn)  │ │(Zustand)│ │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘ │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                  后端 API (Route Handlers)            │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ │    │
│  │  │ 认证模块  │ │ 内容API   │ │ 社交API   │ │ 管理API  │ │    │
│  │  │(NextAuth)│ │(CRUD)    │ │(关注/圈子)│ │(Admin)  │ │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘ │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                       数据层                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ PostgreSQL  │  │ 本地/MinIO   │  │ Redis (可选缓存)     │  │
│  │ (主数据库)   │  │ (图片存储)   │  │ (会话/热点数据)      │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### 3.3 目录结构

```
senior-community/
├── app/                    # Next.js App Router
│   ├── (auth)/             # 认证相关页面（登录/注册）
│   ├── (main)/             # 主布局页面
│   │   ├── page.tsx        # 首页/动态流
│   │   ├── profile/        # 个人中心
│   │   ├── circle/         # 兴趣圈子
│   │   └── settings/       # 设置（字体/主题）
│   ├── api/                # API 路由
│   ├── admin/              # 管理后台
│   └── layout.tsx          # 根布局（主题/字体提供者）
├── components/             # React 组件
│   ├── ui/                 # 基础 UI 组件（shadcn）
│   ├── posts/              # 帖子相关组件
│   ├── circles/            # 圈子相关组件
│   └── accessibility/      # 无障碍辅助组件
├── lib/                    # 工具函数
│   ├── prisma.ts           # Prisma 客户端
│   ├── auth.ts             # 认证配置
│   └── utils.ts            # 通用工具
├── prisma/
│   └── schema.prisma       # 数据库模型
├── public/                 # 静态资源
├── docker-compose.yml
└── Dockerfile
```

---

## 4. 功能设计

### 4.1 用户系统

**注册与登录**
- 手机号 + 短信验证码注册（MVP 阶段可用模拟验证码）
- 支持"微信登录"预留接口（二期实现）
- 登录态保持 30 天，支持"记住我"
- 密码重置通过短信验证码

**用户资料**
- 头像上传（限制 2MB，自动压缩）
- 昵称（2-20 个字符，支持中文）
- 个人简介（可选，最多 200 字）
- 所在城市（可选，用于推荐同城内容）
- 兴趣标签（多选：养生、书法、旅游、摄影、带孙经验、棋牌等）

**隐私设置**
- 公开/仅关注者可见 个人资料
- 允许/禁止 陌生人私信
- 注销账号功能（软删除，保留 30 天）

### 4.2 内容系统

**帖子（动态）**
- 发布形式：纯文字、文字+图片（最多 9 张）、文字+语音（MVP 预留接口）
- 文字限制：50-2000 字，支持基础表情
- 帖子分类：选择兴趣圈子发布
- 编辑与删除：发布者 24 小时内可编辑，随时可删除
- 浏览：瀑布流/列表双视图切换

**评论**
- 一级评论（楼），不支持嵌套回复（降低复杂度）
- 字数限制：10-500 字
- 点赞评论

**互动**
- 点赞（点击动画反馈）
- 收藏（保存到"我的收藏"）
- 分享（生成图片海报或复制链接）
- 举报（选择原因：垃圾信息、虚假信息、人身攻击、诈骗嫌疑）

**内容板块（圈子）**
- 预设圈子：健康养生、书法绘画、旅游摄影、美食厨房、带孙经验、棋牌娱乐、生活感悟、求助问答
- 用户可关注/取消关注圈子
- 圈子管理员（初期为系统运营）可置顶公告

### 4.3 社交系统

**关注**
- 单向关注机制（类似微博）
- 关注后可在"关注" Tab 查看其动态
- 粉丝列表/关注列表

**私信**
- 文字私信（MVP 仅支持文字）
- 陌生人私信开关（默认关闭，需双方关注才能私信）
- 消息列表按时间倒序

**通知**
- 系统通知（公告、安全提醒）
- 互动通知（点赞、评论、新增粉丝）
- 通知红点/数字角标
- 一键已读

### 4.4 老年人专属功能

**无障碍与易用性**
- 三级字体调节：标准（16px）、大（20px）、特大（24px）
- 高对比度模式（深色文字+浅色背景，避免低对比度灰色）
- 大按钮设计：最小点击区域 48x48px
- 操作确认弹窗：防止误触（删除、退出等操作二次确认）
- 底部固定导航：4 个主 Tab（首页、圈子、消息、我的）
- 语音输入：调用 Web Speech API（浏览器支持情况下）
- 朗读功能：TTS 朗读帖子内容（预留）

**安全功能**
- 首页顶部固定横幅：防诈骗温馨提示（定期更新）
- 可疑链接检测：评论区/帖子中的外部链接加红标警告
- 举报快速通道：每个帖子/评论旁显眼位置放置举报按钮
- 内容审核：新用户发帖需人工审核（前 3 条），后续 AI+人工审核
- 敏感信息过滤：自动隐藏手机号、身份证号、地址等隐私信息

**帮助系统**
- "一键求助"按钮（固定悬浮）：点击后弹出常见操作指引或联系客服
- 新手引导：首次登录的分步引导（可跳过，可随时重新查看）
- 大图标操作提示：首次使用核心功能时的气泡提示

### 4.5 管理后台

**内容管理**
- 帖子/评论列表（搜索、筛选、批量操作）
- 举报处理队列（标记已处理/忽略/删除）
- 敏感词库管理

**用户管理**
- 用户列表（搜索、封禁/解封、重置密码）
- 新用户首帖审核队列

**数据看板**
- 日活/新增用户/帖子数
- 热门圈子/内容
- 举报统计

---

## 5. 数据模型

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id            String    @id @default(cuid())
  phone         String    @unique
  nickname      String    @db.VarChar(50)
  avatar        String?   // URL
  bio           String?   @db.VarChar(500)
  city          String?   @db.VarChar(50)
  interests     String[]  // 兴趣标签数组
  fontSize      String    @default("medium") // small/medium/large
  highContrast  Boolean   @default(false)
  allowStrangerMsg Boolean @default(false)
  role          String    @default("user") // user/admin
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  deletedAt     DateTime? // 软删除

  posts         Post[]
  comments      Comment[]
  following     Follow[]  @relation("UserFollowing")
  followers     Follow[]  @relation("UserFollowers")
  likes         Like[]
  collections   Collection[]
  reports       Report[]
  messagesSent  Message[] @relation("MessageSender")
  messagesRecv  Message[] @relation("MessageReceiver")
  notifications Notification[]
}

model Circle {
  id          String   @id @default(cuid())
  name        String   @unique @db.VarChar(50)
  description String?  @db.VarChar(500)
  icon        String?  // URL
  sortOrder   Int      @default(0)
  createdAt   DateTime @default(now())

  posts       Post[]
  userCircles UserCircle[]
}

model UserCircle {
  id       String @id @default(cuid())
  userId   String
  circleId String
  user     User   @relation(fields: [userId], references: [id])
  circle   Circle @relation(fields: [circleId], references: [id])

  @@unique([userId, circleId])
}

model Post {
  id        String   @id @default(cuid())
  authorId  String
  circleId  String
  title     String   @db.VarChar(200)
  content   String   @db.Text
  images    String[] // URL 数组
  audioUrl  String?  // 语音预留
  viewCount Int      @default(0)
  isPinned  Boolean  @default(false)
  status    String   @default("active") // active/pending/deleted
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  author   User        @relation(fields: [authorId], references: [id])
  circle   Circle      @relation(fields: [circleId], references: [id])
  comments Comment[]
  likes    Like[]
  collections Collection[]
  reports  Report[]
}

model Comment {
  id        String   @id @default(cuid())
  postId    String
  authorId  String
  content   String   @db.VarChar(1000)
  createdAt DateTime @default(now())

  post   Post @relation(fields: [postId], references: [id], onDelete: Cascade)
  author User @relation(fields: [authorId], references: [id])
  likes  Like[]
}

model Follow {
  id          String @id @default(cuid())
  followerId  String
  followingId String
  createdAt   DateTime @default(now())

  follower  User @relation("UserFollowing", fields: [followerId], references: [id])
  following User @relation("UserFollowers", fields: [followingId], references: [id])

  @@unique([followerId, followingId])
}

model Like {
  id         String   @id @default(cuid())
  userId     String
  postId     String?
  commentId  String?
  createdAt  DateTime @default(now())

  user    User     @relation(fields: [userId], references: [id])
  post    Post?    @relation(fields: [postId], references: [id], onDelete: Cascade)
  comment Comment? @relation(fields: [commentId], references: [id], onDelete: Cascade)

  @@unique([userId, postId, commentId])
}

model Collection {
  id        String   @id @default(cuid())
  userId    String
  postId    String
  createdAt DateTime @default(now())

  user User @relation(fields: [userId], references: [id])
  post Post @relation(fields: [postId], references: [id], onDelete: Cascade)

  @@unique([userId, postId])
}

model Message {
  id         String   @id @default(cuid())
  senderId   String
  receiverId String
  content    String   @db.VarChar(2000)
  isRead     Boolean  @default(false)
  createdAt  DateTime @default(now())

  sender   User @relation("MessageSender", fields: [senderId], references: [id])
  receiver User @relation("MessageReceiver", fields: [receiverId], references: [id])
}

model Notification {
  id        String   @id @default(cuid())
  userId    String
  type      String   // like/comment/follow/system
  title     String   @db.VarChar(200)
  content   String?  @db.VarChar(500)
  link      String?  // 跳转链接
  isRead    Boolean  @default(false)
  createdAt DateTime @default(now())

  user User @relation(fields: [userId], references: [id])
}

model Report {
  id          String   @id @default(cuid())
  reporterId  String
  postId      String?
  commentId   String?
  reason      String   // spam/fake/harassment/scam/other
  description String?  @db.VarChar(500)
  status      String   @default("pending") // pending/resolved/ignored
  createdAt   DateTime @default(now())

  reporter User  @relation(fields: [reporterId], references: [id])
  post     Post? @relation(fields: [postId], references: [id])
}
```

---

## 6. UI/UX 设计规范

### 6.1 字体系统

| 层级 | 标准模式 | 大字体模式 | 特大字体模式 |
|------|----------|------------|--------------|
| 页面标题 | 22px | 26px | 30px |
| 卡片标题 | 18px | 22px | 26px |
| 正文 | 16px | 20px | 24px |
| 辅助文字 | 14px | 16px | 18px |
| 按钮文字 | 16px | 20px | 24px |

- 字体栈：`-apple-system, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif`
- 行高：1.6-1.8（宽松，便于阅读）
- 字重：正文 minimum 400，标题 600

### 6.2 色彩系统（高对比度优先）

- **主色:** `#2563EB` (蓝色，稳重、信任)
- **背景:** `#FFFFFF` / `#F8FAFC`
- **文字主色:** `#0F172A` (近黑，避免纯黑刺眼)
- **文字次色:** `#334155` (深灰，确保对比度 > 7:1)
- **边框/分割线:** `#CBD5E1` (明显可见)
- **成功:** `#16A34A`
- **警告:** `#EAB308`
- **危险:** `#DC2626`
- **禁止使用的颜色:** 任何与背景对比度 < 4.5:1 的浅色文字

### 6.3 交互规范

- **按钮最小尺寸:** 48px 高度，圆角 12px
- **点击反馈:** 按下时透明度 80%，或背景色变深
- **加载状态:** 骨架屏 + 大字号"加载中..."文字
- **空状态:** 大图标 + 明确文字说明 + 操作按钮（如"去发布第一条动态"）
- **错误提示:** 页面顶部红色横幅，文字 > 16px，明确说明"发生了什么"和"该怎么做"

---

## 7. 安全与合规

### 7.1 数据安全
- 密码/敏感信息：bcrypt 哈希存储
- 手机号：AES 加密存储（脱敏展示）
- HTTPS 全站强制
- 上传文件：类型校验（仅图片）、大小限制、病毒扫描（预留）

### 7.2 内容安全
- 敏感词过滤：基于 trie 树的中文敏感词检测
- 新用户冷启动：前 3 条帖子需人工审核通过后才可见
- 举报响应：24 小时内处理举报
- 防诈骗：置顶公告 + AI 辅助检测可疑内容（二期）

### 7.3 法律合规
- 《中华人民共和国个人信息保护法》
- 用户协议与隐私政策页面（注册时必须同意）
- 数据删除权支持（账号注销时清除个人数据）
- 内容审核记录保留 6 个月

---

## 8. 测试策略

### 8.1 单元测试
- **框架:** Jest + React Testing Library
- **覆盖目标:** 工具函数、API 路由、核心组件逻辑
- **必测项:** 认证流程、帖子 CRUD、权限校验

### 8.2 端到端测试
- **框架:** Playwright
- **场景:**
  - 完整注册 → 发帖 → 评论 → 点赞流程
  - 字体大小切换后页面正常
  - 举报功能正常提交

### 8.3 可访问性测试
- **工具:** axe-core
- **标准:** WCAG 2.1 AA 级
- **检查项:** 对比度、焦点顺序、ARIA 标签、键盘可操作性

### 8.4 用户测试
- 邀请 3-5 位 60+ 真实用户进行任务测试
- 任务：注册、发帖、切换字体大小、找到养生板块
- 观察记录：操作失误点、困惑环节、完成时间

---

## 9. 部署与运维

### 9.1 环境
- **开发:** `localhost:3000`，SQLite 或本地 PostgreSQL
- **测试:** Docker Compose 单机部署
- **生产:** Docker Compose + Nginx 反向代理 + 自动 SSL (Let's Encrypt)

### 9.2 依赖服务
- PostgreSQL 15+
- Node.js 20 LTS
- 可选：Redis（会话缓存、热点数据）

### 9.3 备份
- 数据库每日自动备份（pg_dump）
- 图片存储定期同步到异地

---

## 10. 路线图

### MVP (4-6 周)
- [x] 用户系统（手机号注册/登录/资料）
- [x] 帖子系统（发布/浏览/评论/点赞）
- [x] 圈子系统（预设 8 个圈子）
- [x] 无障碍功能（大字体/高对比度/大按钮）
- [x] 基础管理后台（内容审核/用户管理）
- [x] 防诈骗提示与举报功能

### 二期 (2-4 周)
- [ ] 微信 OAuth 登录
- [ ] 语音输入/朗读功能
- [ ] 私信系统
- [ ] 消息通知推送
- [ ] AI 辅助内容审核

### 三期
- [ ] 活动/线下聚会功能
- [ ] 视频内容支持
- [ ] 家属关联账号
- [ ] 小程序版本

---

## 11. 风险评估

| 风险 | 可能性 | 影响 | 缓解措施 |
|------|--------|------|----------|
| 老年人不会注册/使用 | 高 | 高 | 简化注册流程，提供语音引导，家属协助注册模式 |
| 内容审核人力不足 | 中 | 高 | 新用户冷审核 + 敏感词自动过滤 + 众审机制 |
| 诈骗信息渗透 | 中 | 极高 | 严格审核 + 防诈骗教育 + 快速举报响应 |
| 技术栈学习成本 | 低 | 中 | 选择成熟技术栈，团队有 Next.js/Prisma 经验 |

---

## 12. 附录

### 12.1 术语表
- **PWA:** Progressive Web App，可安装到桌面的 Web 应用
- **SSR:** Server-Side Rendering，服务端渲染
- **WCAG:** Web Content Accessibility Guidelines，Web 内容无障碍指南

### 12.2 参考资源
- [WCAG 2.1 中文翻译](https://www.w3.org/Translations/WCAG21-zh/)
- [中国老龄协会 - 智慧助老行动](http://www.cncaprc.gov.cn/)
- [Apple Human Interface Guidelines - Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility)

---

**设计完成。下一步：编写实现计划 (writing-plans)。**

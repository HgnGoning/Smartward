# Smart Wardrobe 智能衣橱系统 - 技术方案文档

> **版本**: v1.0  
> **日期**: 2024年1月  
> **状态**: Technical Design Review  
> **作者**: Smart Wardrobe 技术团队

---

## 📑 目录

1. [项目概览](#1-项目概览)
   - 1.1 [项目背景与目标](#11-项目背景与目标)
   - 1.2 [核心价值与KPI](#12-核心价值与kpi)
   - 1.3 [技术选型理由](#13-技术选型理由)

2. [系统架构](#2-系统架构)
   - 2.1 [总体架构设计](#21-总体架构设计)
   - 2.2 [阿里云服务整合清单](#22-阿里云服务整合清单)
   - 2.3 [微服务模块划分](#23-微服务模块划分)
   - 2.4 [服务间通信协议](#24-服务间通信协议)

3. [完整的品类识别系统](#3-完整的品类识别系统)
   - 3.1 [多维度属性体系](#31-多维度属性体系)
   - 3.2 [详细的属性分类树](#32-详细的属性分类树)
   - 3.3 [实现方案对比](#33-实现方案对比)
   - 3.4 [Python Vision Service完整实现](#34-python-vision-service完整实现)
   - 3.5 [各属性识别方法](#35-各属性识别方法)

4. [智能推荐系统](#4-智能推荐系统)
   - 4.1 [三种推荐模式详解](#41-三种推荐模式详解)
   - 4.2 [向量化与相似度计算](#42-向量化与相似度计算)
   - 4.3 [搭配评分算法](#43-搭配评分算法)
   - 4.4 [召回和排序流程](#44-召回和排序流程)

5. [数据库设计](#5-数据库设计)
   - 5.1 [ER图说明](#51-er图说明)
   - 5.2 [核心表DDL](#52-核心表ddl)
   - 5.3 [索引设计](#53-索引设计)
   - 5.4 [表关系说明](#54-表关系说明)

6. [API接口定义](#6-api接口定义)
   - 6.1 [认证与限流](#61-认证与限流)
   - 6.2 [衣物管理API](#62-衣物管理api)
   - 6.3 [图像识别API](#63-图像识别api)
   - 6.4 [推荐系统API](#64-推荐系统api)
   - 6.5 [错误处理规范](#65-错误处理规范)

7. [项目结构与部署](#7-项目结构与部署)
   - 7.1 [代码仓库结构](#71-代码仓库结构)
   - 7.2 [Java微服务模块](#72-java微服务模块)
   - 7.3 [Python微服务模块](#73-python微服务模块)
   - 7.4 [Docker容器配置](#74-docker容器配置)
   - 7.5 [Kubernetes部署配置](#75-kubernetes部署配置)

8. [开发阶段规划](#8-开发阶段规划)
   - 8.1 [Phase 1: 基础版（1个月）](#81-phase-1-基础版1个月)
   - 8.2 [Phase 2: 商业版（1.5个月）](#82-phase-2-商业版15个月)
   - 8.3 [Phase 3: 高级版（2个月）](#83-phase-3-高级版2个月)

9. [性能优化与运维](#9-性能优化与运维)
   - 9.1 [缓存策略](#91-缓存策略)
   - 9.2 [数据库优化](#92-数据库优化)
   - 9.3 [API性能指标](#93-api性能指标)
   - 9.4 [监控和告警](#94-监控和告警)
   - 9.5 [灾难恢复](#95-灾难恢复)

10. [安全性考虑](#10-安全性考虑)
    - 10.1 [数据安全](#101-数据安全)
    - 10.2 [API安全](#102-api安全)
    - 10.3 [用户隐私保护](#103-用户隐私保护)
    - 10.4 [合规性考虑](#104-合规性考虑)

11. [成本估算](#11-成本估算)
    - 11.1 [阿里云服务成本](#111-阿里云服务成本)
    - 11.2 [硬件成本](#112-硬件成本)
    - 11.3 [人力成本](#113-人力成本)
    - 11.4 [成本优化方案](#114-成本优化方案)

12. [风险评估与应对](#12-风险评估与应对)
    - 12.1 [技术风险](#121-技术风险)
    - 12.2 [市场风险](#122-市场风险)
    - 12.3 [进度风险](#123-进度风险)
    - 12.4 [应对措施](#124-应对措施)

---

## 1. 项目概览

### 1.1 项目背景与目标

#### 📌 项目背景

随着消费升级和生活方式的改变，现代都市人群面临着"衣橱爆满却总觉得没衣服穿"的困境。大量衣物闲置、搭配困难、购物盲目等问题日益突出。Smart Wardrobe智能衣橱系统应运而生，旨在通过AI技术解决这些痛点。

**市场痛点分析：**
- **衣物管理困难**：用户难以清晰掌握自己拥有的衣物，导致重复购买
- **搭配能力欠缺**：缺乏专业搭配知识，无法充分发挥衣物价值
- **场景化需求**：不同场合（工作、约会、运动等）需要不同着装，难以快速决策
- **季节性闲置**：换季时衣物管理混乱，找不到合适的衣物
- **购物盲目性**：不清楚自己真正缺少什么，导致冲动消费

#### 🎯 项目目标

**短期目标（6个月内）：**
1. 实现智能衣物识别与管理功能，准确率达到 85%+
2. 建立基础的搭配推荐系统，用户满意度达到 75%+
3. 积累 10,000+ 活跃用户，日活跃率 15%+
4. 完成与电商平台的基础对接

**中期目标（1年内）：**
1. 构建完整的场景化推荐体系，覆盖 20+ 生活场景
2. 接入天气、日历等外部数据源，实现智能日程搭配
3. 达到 100,000+ 注册用户，月活跃率 40%+
4. 实现商业化闭环，完成 1,000+ 电商转化

**长期目标（2-3年）：**
1. 打造个人时尚管理平台，成为用户的"AI造型师"
2. 建立时尚数据库，为行业提供数据服务
3. 达到千万级用户规模，成为垂直领域头部产品

#### 💡 核心价值主张

- **效率提升**：通过AI自动识别和分类，节省用户整理时间 80%
- **价值激活**：通过智能搭配，提升现有衣物利用率 200%+
- **决策辅助**：场景化推荐帮助用户快速做出着装决策
- **消费优化**：精准识别缺失品类，减少冲动消费 50%

### 1.2 核心价值与KPI

#### 📊 核心价值指标

| 价值维度 | 衡量指标 | 目标值 | 业务影响 |
|---------|---------|--------|---------|
| **用户体验** | 衣物上传便捷性 | < 30秒/件 | 降低使用门槛 |
| **识别准确性** | 品类识别准确率 | 85%+ | 提升用户信任度 |
| **识别准确性** | 属性识别准确率 | 80%+ | 保证推荐质量 |
| **推荐质量** | 搭配采纳率 | 30%+ | 验证算法有效性 |
| **推荐质量** | 搭配满意度 | 4.0/5.0+ | 提升用户粘性 |
| **用户粘性** | 日活跃用户比例 | 15%+ | 持续使用意愿 |
| **用户粘性** | 周留存率 | 40%+ | 产品价值认可 |
| **商业价值** | 电商转化率 | 5%+ | 变现能力 |
| **商业价值** | 用户生命周期价值 | 500元+ | 长期收益 |

#### 🎯 关键KPI定义

**1. 用户增长类KPI**

```yaml
注册用户数:
  - Phase 1: 10,000
  - Phase 2: 50,000
  - Phase 3: 200,000

日活跃用户(DAU):
  - Phase 1: 1,500 (15%)
  - Phase 2: 10,000 (20%)
  - Phase 3: 50,000 (25%)

月活跃用户(MAU):
  - Phase 1: 5,000 (50%)
  - Phase 2: 25,000 (50%)
  - Phase 3: 120,000 (60%)
```

**2. 功能使用类KPI**

```yaml
衣物上传量:
  - 人均衣物数: 30件+
  - 日均上传量: 500件+

搭配生成量:
  - 日均搭配请求: 3,000次+
  - 人均搭配查看: 5次/天+

场景使用分布:
  - 存量激活模式: 40%
  - 虚实结合模式: 35%
  - 日程搭配模式: 25%
```

**3. 技术性能类KPI**

```yaml
识别性能:
  - 图像识别响应时间: < 2秒
  - 品类识别准确率: 85%+
  - 属性识别准确率: 80%+

推荐性能:
  - 搭配推荐响应时间: < 1秒
  - 推荐相关性得分: 0.75+

系统稳定性:
  - 服务可用性: 99.9%
  - API错误率: < 0.5%
  - P95响应时间: < 3秒
```

**4. 商业转化类KPI**

```yaml
电商转化:
  - 商品点击率: 10%+
  - 购买转化率: 5%+
  - 客单价: 200元+

用户价值:
  - 首月留存: 60%+
  - 三月留存: 40%+
  - LTV(生命周期价值): 500元+
```

### 1.3 技术选型理由

#### 🏗️ 技术栈总览

```
┌─────────────────────────────────────────────────────────────┐
│                        前端层 (Frontend)                      │
├─────────────────────────────────────────────────────────────┤
│  • iOS App (Swift/SwiftUI)                                  │
│  • Android App (Kotlin/Jetpack Compose)                     │
│  • Web App (React/Next.js + TypeScript)                     │
└─────────────────────────────────────────────────────────────┘
                              ↓ HTTPS/REST/WebSocket
┌─────────────────────────────────────────────────────────────┐
│                      API网关层 (Gateway)                      │
├─────────────────────────────────────────────────────────────┤
│  • 阿里云API Gateway                                         │
│  • Kong API Gateway (备选)                                   │
│  • 认证、限流、日志、监控                                      │
└─────────────────────────────────────────────────────────────┘
                              ↓ gRPC/HTTP
┌─────────────────────────────────────────────────────────────┐
│                   Java微服务层 (Backend Services)             │
├─────────────────────────────────────────────────────────────┤
│  • User Service (Spring Boot)      - 用户管理               │
│  • Wardrobe Service (Spring Boot)  - 衣物管理               │
│  • Outfit Service (Spring Boot)    - 搭配管理               │
│  • E-commerce Service (Spring Boot)- 电商对接               │
└─────────────────────────────────────────────────────────────┘
                              ↓ HTTP/gRPC
┌─────────────────────────────────────────────────────────────┐
│                   Python AI服务层 (AI Services)              │
├─────────────────────────────────────────────────────────────┤
│  • Vision Service (FastAPI)        - 图像识别               │
│  • Recommendation Service (FastAPI)- 推荐引擎               │
│  • Feature Service (FastAPI)       - 特征工程               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                     数据存储层 (Data Layer)                   │
├─────────────────────────────────────────────────────────────┤
│  • MySQL (RDS)              - 业务数据                       │
│  • Redis (Redis)            - 缓存/会话                      │
│  • OSS                      - 图像存储                       │
│  • Elasticsearch            - 搜索/日志                      │
│  • Milvus/Faiss             - 向量检索                       │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│                 基础设施层 (Infrastructure)                   │
├─────────────────────────────────────────────────────────────┤
│  • ECS/ACK (Kubernetes)     - 容器编排                       │
│  • SLB                      - 负载均衡                       │
│  • VPC                      - 网络隔离                       │
│  • CloudMonitor             - 监控告警                       │
└─────────────────────────────────────────────────────────────┘
```

#### 💻 后端技术选型

**1. Java Spring Boot - 业务微服务**

**选型理由：**
- ✅ **成熟稳定**：Spring生态系统完善，企业级应用广泛
- ✅ **高性能**：JVM优化良好，适合高并发场景
- ✅ **团队熟悉**：Java开发者资源丰富，学习曲线平缓
- ✅ **工具链完善**：Spring Boot简化配置，Spring Cloud提供微服务套件
- ✅ **类型安全**：强类型系统减少运行时错误

**技术栈：**
```yaml
核心框架:
  - Spring Boot 3.2.x
  - Spring Cloud 2023.x
  - Spring Data JPA
  - Spring Security

通信协议:
  - RESTful API (对外)
  - gRPC (服务间)
  - WebSocket (实时通信)

数据库:
  - MySQL 8.0+ (主数据库)
  - MyBatis Plus (ORM)
  - Flyway (数据库迁移)

缓存:
  - Redis 7.x
  - Caffeine (本地缓存)

消息队列:
  - RocketMQ (异步处理)

工具库:
  - Lombok (代码简化)
  - MapStruct (对象映射)
  - Hutool (工具类)
```

**2. Python FastAPI - AI服务**

**选型理由：**
- ✅ **AI生态**：丰富的机器学习、深度学习库（TensorFlow、PyTorch、OpenCV）
- ✅ **高性能异步**：基于Starlette和Pydantic，性能接近Node.js和Go
- ✅ **自动文档**：自动生成OpenAPI文档，便于API管理
- ✅ **类型提示**：Python 3.7+类型系统，提高代码质量
- ✅ **快速开发**：简洁的语法，快速实现AI模型服务化

**技术栈：**
```yaml
核心框架:
  - FastAPI 0.109+
  - Uvicorn (ASGI服务器)
  - Pydantic (数据验证)

AI/ML库:
  - PyTorch 2.0+ (深度学习)
  - TorchVision (视觉模型)
  - OpenCV (图像处理)
  - Pillow (图像操作)
  - scikit-learn (机器学习)
  - numpy/pandas (数据处理)

向量检索:
  - Milvus (向量数据库)
  - Faiss (向量检索库)

图像识别:
  - 阿里云视觉智能API (商用)
  - ResNet/EfficientNet (自建)
  - CLIP (多模态)

HTTP客户端:
  - httpx (异步HTTP)
  - aiohttp (替代方案)
```

#### ☁️ 阿里云服务选型

**选型理由：**
- ✅ **一站式解决方案**：从计算、存储到AI服务全覆盖
- ✅ **国内优势**：中国市场占有率第一，网络延迟低
- ✅ **AI能力强**：视觉智能、NLP等开箱即用
- ✅ **价格优惠**：新用户优惠，对比AWS/Azure性价比高
- ✅ **技术支持**：中文文档完善，技术支持响应快

**服务清单（详见2.2节）**

#### 🗄️ 数据库选型

**1. MySQL 8.0+ (主数据库)**

**选型理由：**
- ✅ **成熟可靠**：全球使用最广泛的关系型数据库
- ✅ **事务支持**：ACID特性保证数据一致性
- ✅ **JSON支持**：MySQL 8.0增强JSON字段，灵活存储属性
- ✅ **分区表**：支持按时间/用户分区，提升查询性能
- ✅ **云服务成熟**：阿里云RDS提供高可用、自动备份

**2. Redis 7.x (缓存/会话)**

**选型理由：**
- ✅ **高性能**：内存存储，QPS可达10万+
- ✅ **数据结构丰富**：String、Hash、List、Set、ZSet、Bitmap等
- ✅ **持久化**：RDB+AOF双重保障
- ✅ **集群支持**：Redis Cluster/Sentinel高可用
- ✅ **应用场景多**：缓存、会话、分布式锁、排行榜等

**3. Elasticsearch 8.x (搜索/日志)**

**选型理由：**
- ✅ **全文搜索**：支持复杂的搜索查询（模糊、聚合等）
- ✅ **准实时**：近实时搜索能力
- ✅ **水平扩展**：分片机制支持海量数据
- ✅ **日志分析**：ELK栈标准组件

**4. Milvus/Faiss (向量检索)**

**选型理由：**
- ✅ **专为AI设计**：优化向量相似度检索
- ✅ **高性能**：支持GPU加速，毫秒级检索
- ✅ **可扩展**：支持分布式部署
- ✅ **丰富索引**：IVF、HNSW等多种索引算法

#### 🐳 容器化与编排

**Docker + Kubernetes**

**选型理由：**
- ✅ **环境一致性**：开发、测试、生产环境完全一致
- ✅ **快速部署**：秒级启动，快速扩缩容
- ✅ **资源隔离**：容器级别隔离，互不影响
- ✅ **服务治理**：K8s提供服务发现、负载均衡、自愈能力
- ✅ **云原生**：阿里云ACK托管Kubernetes，降低运维成本

#### 🔧 技术选型对比

| 维度 | 方案A (当前选型) | 方案B | 选择理由 |
|-----|-----------------|-------|---------|
| **后端语言** | Java + Python | Go + Python | Java生态更成熟，团队经验丰富 |
| **Web框架** | Spring Boot + FastAPI | Spring Boot + Flask | FastAPI性能更好，自动文档 |
| **AI服务** | 阿里云API + 自建 | 仅自建 | 阶段性策略，初期快速上线 |
| **数据库** | MySQL | PostgreSQL | MySQL云服务更成熟，成本低 |
| **缓存** | Redis | Memcached | Redis功能更丰富 |
| **消息队列** | RocketMQ | RabbitMQ | 阿里云原生支持，性能更好 |
| **容器编排** | Kubernetes | Docker Swarm | K8s功能更强大，社区活跃 |
| **云平台** | 阿里云 | AWS/腾讯云 | 国内优势，AI能力强 |

---

## 2. 系统架构

### 2.1 总体架构设计

#### 🏛️ 架构设计原则

1. **微服务架构**：按业务领域拆分服务，独立开发、部署、扩展
2. **领域驱动设计(DDD)**：清晰的业务边界，高内聚低耦合
3. **前后端分离**：API标准化，多端复用
4. **云原生设计**：容器化、可观测、弹性伸缩
5. **AI服务独立**：AI能力服务化，易于升级和替换

#### 📐 分层架构

```
┌───────────────────────────────────────────────────────────────────┐
│                          客户端层 (Client Layer)                   │
├───────────────────────────────────────────────────────────────────┤
│  iOS App          Android App          Web App          Mini App  │
│  ├─ UI            ├─ UI                ├─ UI            ├─ UI     │
│  ├─ State Mgmt   ├─ ViewModel         ├─ Redux         └─ Store  │
│  ├─ API Client   ├─ Retrofit           ├─ Axios                   │
│  └─ Cache        └─ Room               └─ IndexedDB               │
└───────────────────────────────────────────────────────────────────┘
                                  ↓ HTTPS
┌───────────────────────────────────────────────────────────────────┐
│                         接入层 (Gateway Layer)                     │
├───────────────────────────────────────────────────────────────────┤
│  阿里云 SLB (负载均衡)                                              │
│    ↓                                                               │
│  API Gateway (阿里云 API Gateway / Kong)                           │
│    ├─ 统一认证 (JWT)                                               │
│    ├─ 请求限流 (Rate Limiting)                                     │
│    ├─ 请求路由 (Routing)                                           │
│    ├─ 协议转换 (REST ↔ gRPC)                                      │
│    ├─ 日志记录 (Access Log)                                        │
│    └─ 监控指标 (Metrics)                                           │
└───────────────────────────────────────────────────────────────────┘
                                  ↓ gRPC/HTTP
┌───────────────────────────────────────────────────────────────────┐
│                       应用服务层 (Application Layer)                │
├───────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │  User Service   │  │ Wardrobe Service│  │  Outfit Service │  │
│  │  (Spring Boot)  │  │  (Spring Boot)  │  │  (Spring Boot)  │  │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤  │
│  │ • 用户注册登录   │  │ • 衣物CRUD      │  │ • 搭配生成       │  │
│  │ • 个人资料管理   │  │ • 衣物分类      │  │ • 搭配收藏       │  │
│  │ • 偏好设置       │  │ • 图片上传      │  │ • 搭配评价       │  │
│  │ • 订阅管理       │  │ • 智能识别调用  │  │ • 场景管理       │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
│                                                                    │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐  │
│  │ E-commerce Svc  │  │ Schedule Service│  │  Social Service │  │
│  │  (Spring Boot)  │  │  (Spring Boot)  │  │  (Spring Boot)  │  │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤  │
│  │ • 商品同步       │  │ • 日历集成      │  │ • 用户关注       │  │
│  │ • 推荐商品       │  │ • 天气服务      │  │ • 搭配分享       │  │
│  │ • 购物车         │  │ • 场景识别      │  │ • 评论点赞       │  │
│  │ • 订单追踪       │  │ • 智能提醒      │  │ • 时尚社区       │  │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘  │
│                                                                    │
└───────────────────────────────────────────────────────────────────┘
                                  ↓ HTTP/gRPC
┌───────────────────────────────────────────────────────────────────┐
│                        AI服务层 (AI Service Layer)                 │
├───────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────────────┐  ┌──────────────────────┐              │
│  │   Vision Service     │  │ Recommendation Svc   │              │
│  │     (FastAPI)        │  │     (FastAPI)        │              │
│  ├──────────────────────┤  ├──────────────────────┤              │
│  │ • 图像预处理         │  │ • 协同过滤推荐       │              │
│  │ • 品类识别           │  │ • 内容推荐           │              │
│  │ • 属性提取           │  │ • 向量检索           │              │
│  │ • 风格分析           │  │ • 排序算法           │              │
│  │ • 颜色识别           │  │ • A/B测试            │              │
│  │ • 模型管理           │  │ • 个性化配置         │              │
│  └──────────────────────┘  └──────────────────────┘              │
│            ↓                           ↓                           │
│  ┌─────────────────────────────────────────────────┐              │
│  │         Feature Engineering Service              │              │
│  │              (FastAPI)                           │              │
│  ├─────────────────────────────────────────────────┤              │
│  │ • 特征向量生成                                    │              │
│  │ • 向量存储/检索                                   │              │
│  │ • 相似度计算                                      │              │
│  │ • 特征工程优化                                    │              │
│  └─────────────────────────────────────────────────┘              │
│                                                                    │
└───────────────────────────────────────────────────────────────────┘
                                  ↓
┌───────────────────────────────────────────────────────────────────┐
│                        数据存储层 (Data Layer)                     │
├───────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐         │
│  │  MySQL   │  │  Redis   │  │   OSS    │  │  Milvus  │         │
│  │  (RDS)   │  │(缓存/会话)│  │ (图片)   │  │ (向量)   │         │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘         │
│                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                        │
│  │   ES     │  │ RocketMQ │  │  ClickHouse                       │
│  │ (搜索)   │  │ (消息)   │  │  (分析)  │                        │
│  └──────────┘  └──────────┘  └──────────┘                        │
│                                                                    │
└───────────────────────────────────────────────────────────────────┘
                                  ↓
┌───────────────────────────────────────────────────────────────────┐
│                     基础设施层 (Infrastructure Layer)               │
├───────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ ACK/K8s      │  │ VPC Network  │  │ CloudMonitor │           │
│  │ (容器编排)    │  │ (网络隔离)    │  │ (监控告警)    │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ Log Service  │  │  ARMS        │  │  ACR         │           │
│  │ (日志服务)    │  │ (应用监控)    │  │ (镜像仓库)    │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
│                                                                    │
└───────────────────────────────────────────────────────────────────┘
```

#### 🔄 数据流向设计

**1. 用户上传衣物流程**

```
用户 → [上传图片] → API Gateway → Wardrobe Service
                                      ↓
                            上传至OSS并生成URL
                                      ↓
                     调用 Vision Service (异步)
                                      ↓
                          图像识别返回属性标签
                                      ↓
                      保存至MySQL，写入特征向量至Milvus
                                      ↓
                              返回衣物详情给用户
```

**2. 生成搭配推荐流程**

```
用户 → [请求搭配] → API Gateway → Outfit Service
                                      ↓
                          获取用户衣橱数据(MySQL)
                                      ↓
                   调用 Recommendation Service
                                      ↓
               基于向量检索(Milvus)找到相似/互补单品
                                      ↓
                        应用搭配规则和评分算法
                                      ↓
                        返回Top-N搭配方案
                                      ↓
                  记录推荐日志(ClickHouse)
                                      ↓
                              返回搭配给用户
```

**3. 电商推荐流程**

```
用户 → [查看搭配] → API Gateway → E-commerce Service
                                      ↓
                        分析缺失品类(算法分析)
                                      ↓
                    从商城数据库查询匹配商品
                                      ↓
                调用 Recommendation Service 排序
                                      ↓
                        返回推荐商品列表
                                      ↓
                  用户点击 → 跳转电商平台 → 记录转化
```

### 2.2 阿里云服务整合清单

#### ☁️ 核心云服务

| 服务名称 | 产品代号 | 用途 | 配置建议 | 预估成本 |
|---------|---------|------|---------|---------|
| **计算服务** |
| 云服务器ECS | ECS | 应用部署（备用） | 4核8G × 3台 | ¥1,200/月 |
| 容器服务ACK | ACK | Kubernetes托管 | 3节点标准版 | ¥800/月 |
| 函数计算 | FC | 图像处理任务 | 按量付费 | ¥200/月 |
| **存储服务** |
| 对象存储OSS | OSS | 图片存储 | 标准存储500GB | ¥100/月 |
| 文件存储NAS | NAS | 模型文件共享 | 100GB通用型 | ¥80/月 |
| **数据库服务** |
| 云数据库RDS | RDS MySQL | 业务数据库 | 4核16G高可用 | ¥1,500/月 |
| 云数据库Redis | Redis | 缓存层 | 主从版8GB | ¥500/月 |
| **网络服务** |
| 负载均衡SLB | SLB | 流量分发 | 按量付费 | ¥200/月 |
| API网关 | API Gateway | API管理 | 按调用量 | ¥300/月 |
| 专有网络VPC | VPC | 网络隔离 | 免费 | ¥0 |
| **AI服务** |
| 视觉智能开放平台 | Vision API | 图像识别 | 按调用量 | ¥800/月 |
| 自然语言处理 | NLP API | 文本理解（备用） | 按调用量 | ¥100/月 |
| **安全服务** |
| Web应用防火墙 | WAF | API安全防护 | 基础版 | ¥500/月 |
| SSL证书服务 | SSL | HTTPS加密 | 免费证书 | ¥0 |
| **监控运维** |
| 云监控 | CloudMonitor | 基础监控 | 免费 | ¥0 |
| 应用实时监控 | ARMS | APM监控 | 按实例 | ¥300/月 |
| 日志服务 | SLS | 日志收集分析 | 10GB/天 | ¥200/月 |
| **开发工具** |
| 容器镜像服务 | ACR | Docker镜像 | 企业版 | ¥150/月 |
| 代码管理 | Codeup | Git仓库 | 免费版 | ¥0 |
| **消息队列** |
| 消息队列RocketMQ | RocketMQ | 异步消息 | 标准版 | ¥400/月 |
| **CDN加速** |
| CDN | CDN | 图片加速 | 按流量 | ¥300/月 |

**总计月成本**: ≈ ¥7,430/月（初期配置）

#### 🔗 服务集成架构

```yaml
region: cn-hangzhou  # 主区域：杭州
availability_zones:  # 多可用区部署
  - cn-hangzhou-g
  - cn-hangzhou-h

网络架构:
  VPC:
    cidr: 10.0.0.0/16
    vswitches:
      - name: web-tier
        zone: cn-hangzhou-g
        cidr: 10.0.1.0/24
        services: [SLB, API Gateway]
      
      - name: app-tier
        zone: cn-hangzhou-g
        cidr: 10.0.10.0/24
        services: [ACK Worker Nodes]
      
      - name: data-tier
        zone: cn-hangzhou-h
        cidr: 10.0.20.0/24
        services: [RDS, Redis]

安全组规则:
  web-sg:
    ingress:
      - port: 443, source: 0.0.0.0/0  # HTTPS公网访问
      - port: 80, source: 0.0.0.0/0   # HTTP公网访问
  
  app-sg:
    ingress:
      - port: 8080-8090, source: web-sg  # 来自Web层
      - port: 50051, source: app-sg      # gRPC服务间通信
  
  data-sg:
    ingress:
      - port: 3306, source: app-sg  # MySQL
      - port: 6379, source: app-sg  # Redis

OSS Bucket配置:
  smart-wardrobe-images:
    storage_class: Standard
    access_control: private
    lifecycle:
      - rule: delete-temp-files
        prefix: temp/
        expiration_days: 7
      - rule: archive-old-images
        prefix: archive/
        transition_to_ia: 90 days
    
    cors:
      - allowed_origins: [https://*.smartwardrobe.com]
        allowed_methods: [GET, POST, PUT]
        max_age_seconds: 3600

RDS MySQL配置:
  instance_type: mysql.x4.large.2c  # 4核16G
  storage: 500GB SSD
  engine_version: 8.0
  high_availability: true
  backup:
    retention_period: 7 days
    preferred_time: 02:00-03:00
  monitoring:
    slow_query_log: enabled
    threshold: 1s

Redis配置:
  instance_type: redis.master.small.default  # 主从版8GB
  engine_version: 5.0
  eviction_policy: allkeys-lru
  persistence:
    rdb: enabled
    aof: enabled

ACK集群配置:
  cluster_type: ManagedKubernetes
  kubernetes_version: 1.28
  node_pools:
    - name: app-pool
      instance_type: ecs.c6.xlarge  # 4核8G
      system_disk_size: 120GB
      count: 3
      labels:
        workload: application
    
    - name: ai-pool
      instance_type: ecs.gn6i-c4g1.xlarge  # GPU实例
      system_disk_size: 200GB
      count: 2
      labels:
        workload: ai-inference
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
```

#### 🔌 阿里云API集成

**1. 视觉智能API**

```python
# Vision API调用示例
from alibabacloud_imagerecog20190930.client import Client
from alibabacloud_tea_openapi import models as open_api_models

class AliyunVisionClient:
    def __init__(self):
        config = open_api_models.Config(
            access_key_id=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_ID'),
            access_key_secret=os.getenv('ALIBABA_CLOUD_ACCESS_KEY_SECRET'),
            endpoint='imagerecog.cn-shanghai.aliyuncs.com'
        )
        self.client = Client(config)
    
    def classify_clothing(self, image_url: str) -> dict:
        """
        服饰分类识别
        返回：品类、属性、置信度
        """
        from alibabacloud_imagerecog20190930 import models
        
        request = models.ClassifyingRubbishAdvanceRequest()
        request.image_url = image_url
        
        response = self.client.classifying_rubbish_advance(request)
        return {
            'category': response.body.data.category,
            'attributes': response.body.data.elements,
            'confidence': response.body.data.sensitive
        }
    
    def detect_clothing_attributes(self, image_url: str) -> dict:
        """
        服饰属性识别
        返回：颜色、风格、纹理等
        """
        # 调用阿里云服饰属性识别API
        # https://help.aliyun.com/document_detail/151377.html
        pass
```

**API调用成本估算：**
```yaml
视觉智能API:
  - 服饰分类: ¥0.002/次
  - 属性识别: ¥0.003/次
  - 月调用量: 100,000次
  - 月成本: ≈ ¥500

优化策略:
  - 使用缓存减少重复调用
  - 批量处理降低成本
  - Phase 2后逐步切换自建模型
```

### 2.3 微服务模块划分

#### 🧩 服务边界定义（DDD）

```
┌────────────────────────────────────────────────────────────┐
│                     用户域 (User Domain)                    │
├────────────────────────────────────────────────────────────┤
│  核心实体: User, UserProfile, UserPreference               │
│  聚合根: User                                              │
│  领域服务: UserRegistrationService, AuthenticationService  │
│  仓储: UserRepository                                      │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                   衣橱域 (Wardrobe Domain)                  │
├────────────────────────────────────────────────────────────┤
│  核心实体: ClothingItem, Category, Attribute               │
│  聚合根: ClothingItem                                      │
│  值对象: Color, Size, Brand                                │
│  领域服务: ClothingClassificationService                   │
│  仓储: ClothingRepository                                  │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                   搭配域 (Outfit Domain)                    │
├────────────────────────────────────────────────────────────┤
│  核心实体: Outfit, OutfitItem, MatchingRule                │
│  聚合根: Outfit                                            │
│  值对象: Style, Scene, Season                              │
│  领域服务: OutfitGenerationService, ScoringService         │
│  仓储: OutfitRepository                                    │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                  电商域 (E-commerce Domain)                 │
├────────────────────────────────────────────────────────────┤
│  核心实体: Product, Order, ShoppingCart                    │
│  聚合根: Order                                             │
│  值对象: Price, Discount                                   │
│  领域服务: ProductRecommendationService                    │
│  仓储: ProductRepository                                   │
└────────────────────────────────────────────────────────────┘
```

#### 📦 Java微服务详细设计

**1. User Service (用户服务)**

```yaml
服务名称: smart-wardrobe-user-service
端口: 8081
数据库: smart_wardrobe_user

核心功能:
  - 用户注册/登录 (JWT认证)
  - 用户资料管理 (头像、昵称、性别、身材等)
  - 用户偏好设置 (风格偏好、颜色偏好、场景偏好)
  - 订阅管理 (免费版、专业版、旗舰版)
  - 第三方登录 (微信、支付宝)

技术栈:
  - Spring Boot 3.2
  - Spring Security + JWT
  - Spring Data JPA
  - Redis (Session存储)
  - MySQL

API端点:
  - POST   /api/v1/auth/register          # 注册
  - POST   /api/v1/auth/login             # 登录
  - POST   /api/v1/auth/refresh           # 刷新Token
  - GET    /api/v1/users/{id}             # 获取用户信息
  - PUT    /api/v1/users/{id}             # 更新用户信息
  - GET    /api/v1/users/{id}/preferences # 获取偏好设置
  - PUT    /api/v1/users/{id}/preferences # 更新偏好设置
```

**2. Wardrobe Service (衣橱服务)**

```yaml
服务名称: smart-wardrobe-wardrobe-service
端口: 8082
数据库: smart_wardrobe_wardrobe

核心功能:
  - 衣物CRUD (增删改查)
  - 图片上传至OSS
  - 衣物分类管理 (一级/二级品类)
  - 衣物标签管理 (颜色、风格、场景等)
  - 衣物搜索/筛选
  - 衣物统计分析 (品类分布、颜色分布等)
  - 调用AI服务进行图像识别

技术栈:
  - Spring Boot 3.2
  - Spring Data JPA
  - OSS SDK (图片存储)
  - OpenFeign (调用AI服务)
  - Elasticsearch (全文搜索)

API端点:
  - POST   /api/v1/clothing                      # 上传衣物
  - GET    /api/v1/clothing/{id}                 # 获取衣物详情
  - PUT    /api/v1/clothing/{id}                 # 更新衣物信息
  - DELETE /api/v1/clothing/{id}                 # 删除衣物
  - GET    /api/v1/clothing                      # 获取衣物列表
  - POST   /api/v1/clothing/search               # 搜索衣物
  - GET    /api/v1/clothing/stats                # 统计信息
  - POST   /api/v1/clothing/batch-upload         # 批量上传
```

**3. Outfit Service (搭配服务)**

```yaml
服务名称: smart-wardrobe-outfit-service
端口: 8083
数据库: smart_wardrobe_outfit

核心功能:
  - 搭配生成 (三种模式)
  - 搭配保存/收藏
  - 搭配分享
  - 搭配评价
  - 场景管理 (工作、约会、运动等)
  - 搭配历史记录
  - 调用推荐服务

技术栈:
  - Spring Boot 3.2
  - Spring Data JPA
  - OpenFeign (调用推荐服务)
  - Redis (缓存热门搭配)

API端点:
  - POST   /api/v1/outfits/generate             # 生成搭配
  - GET    /api/v1/outfits/{id}                 # 获取搭配详情
  - POST   /api/v1/outfits/{id}/save            # 保存搭配
  - DELETE /api/v1/outfits/{id}                 # 删除搭配
  - GET    /api/v1/outfits                      # 获取搭配列表
  - POST   /api/v1/outfits/{id}/rate            # 评价搭配
  - GET    /api/v1/outfits/history              # 搭配历史
  - POST   /api/v1/outfits/{id}/share           # 分享搭配
```

**4. E-commerce Service (电商服务)**

```yaml
服务名称: smart-wardrobe-ecommerce-service
端口: 8084
数据库: smart_wardrobe_ecommerce

核心功能:
  - 商品同步 (从电商平台)
  - 商品推荐 (基于缺失品类)
  - 购物车管理
  - 订单追踪
  - 商品搜索
  - 转化数据统计

技术栈:
  - Spring Boot 3.2
  - Spring Data JPA
  - 第三方电商API (淘宝、京东)
  - Redis (商品缓存)

API端点:
  - GET    /api/v1/products/recommend           # 推荐商品
  - GET    /api/v1/products/{id}                # 获取商品详情
  - POST   /api/v1/products/search              # 搜索商品
  - POST   /api/v1/cart/add                     # 添加购物车
  - GET    /api/v1/cart                         # 获取购物车
  - POST   /api/v1/orders                       # 创建订单
  - GET    /api/v1/orders/{id}                  # 订单详情
```

**5. Schedule Service (日程服务)**

```yaml
服务名称: smart-wardrobe-schedule-service
端口: 8085
数据库: smart_wardrobe_schedule

核心功能:
  - 日历集成 (Google Calendar、Apple Calendar)
  - 天气服务集成 (天气API)
  - 场景识别 (根据日程事件)
  - 智能提醒 (搭配推荐)
  - 日程管理

技术栈:
  - Spring Boot 3.2
  - Spring Data JPA
  - Google Calendar API
  - 天气API (高德/和风天气)

API端点:
  - GET    /api/v1/schedules                    # 获取日程
  - POST   /api/v1/schedules                    # 创建日程
  - GET    /api/v1/weather                      # 获取天气
  - POST   /api/v1/schedules/{id}/outfit        # 为日程推荐搭配
```

#### 🐍 Python AI服务详细设计

**1. Vision Service (视觉识别服务)**

```yaml
服务名称: smart-wardrobe-vision-service
端口: 9001
框架: FastAPI + PyTorch

核心功能:
  - 图像预处理 (裁剪、缩放、增强)
  - 品类识别 (ResNet/EfficientNet)
  - 属性提取 (颜色、纹理、风格)
  - 特征向量生成 (CLIP/自定义模型)
  - 模型管理 (A/B测试、版本控制)
  - 批量识别

依赖库:
  - torch, torchvision
  - opencv-python
  - pillow
  - numpy
  - httpx (阿里云API调用)

API端点:
  - POST   /api/v1/vision/classify              # 品类识别
  - POST   /api/v1/vision/extract-attributes    # 属性提取
  - POST   /api/v1/vision/generate-embedding    # 生成特征向量
  - POST   /api/v1/vision/batch-process         # 批量处理
  - GET    /api/v1/vision/models                # 模型列表
  - GET    /health                              # 健康检查
```

**2. Recommendation Service (推荐服务)**

```yaml
服务名称: smart-wardrobe-recommendation-service
端口: 9002
框架: FastAPI + scikit-learn

核心功能:
  - 协同过滤推荐
  - 基于内容的推荐
  - 向量检索 (Milvus/Faiss)
  - 搭配规则引擎
  - 搭配评分
  - 个性化排序

依赖库:
  - numpy, pandas
  - scikit-learn
  - pymilvus (向量检索)
  - redis (缓存)

API端点:
  - POST   /api/v1/recommend/outfit             # 搭配推荐
  - POST   /api/v1/recommend/similar            # 相似单品推荐
  - POST   /api/v1/recommend/products           # 商品推荐
  - POST   /api/v1/recommend/score              # 搭配评分
  - GET    /health                              # 健康检查
```

**3. Feature Service (特征工程服务)**

```yaml
服务名称: smart-wardrobe-feature-service
端口: 9003
框架: FastAPI + Milvus

核心功能:
  - 特征向量存储
  - 向量检索
  - 相似度计算
  - 向量索引管理
  - 特征工程优化

依赖库:
  - pymilvus
  - numpy
  - faiss-cpu

API端点:
  - POST   /api/v1/features/store               # 存储特征向量
  - POST   /api/v1/features/search              # 向量检索
  - POST   /api/v1/features/similarity          # 相似度计算
  - DELETE /api/v1/features/{id}                # 删除特征向量
  - GET    /health                              # 健康检查
```

### 2.4 服务间通信协议

#### 🔗 通信协议选择

| 场景 | 协议 | 理由 |
|------|------|------|
| **客户端 ↔ API Gateway** | HTTPS/REST | 标准、兼容性好 |
| **API Gateway ↔ Java服务** | HTTP/REST | 简单、调试方便 |
| **Java服务 ↔ Java服务** | gRPC | 高性能、类型安全 |
| **Java服务 ↔ Python服务** | HTTP/REST | 跨语言兼容 |
| **异步任务** | RocketMQ | 解耦、削峰填谷 |
| **实时通知** | WebSocket | 双向通信 |

#### 📡 REST API规范

**1. URL设计规范**

```
# 资源命名 (名词复数)
GET    /api/v1/users                # 获取用户列表
GET    /api/v1/users/{id}           # 获取单个用户
POST   /api/v1/users                # 创建用户
PUT    /api/v1/users/{id}           # 更新用户 (全量)
PATCH  /api/v1/users/{id}           # 更新用户 (部分)
DELETE /api/v1/users/{id}           # 删除用户

# 子资源
GET    /api/v1/users/{id}/clothing  # 获取用户的衣物
POST   /api/v1/users/{id}/clothing  # 为用户添加衣物

# 操作 (动词)
POST   /api/v1/outfits/generate     # 生成搭配
POST   /api/v1/clothing/batch-upload # 批量上传
```

**2. 请求/响应格式**

```json
// 标准请求格式
{
  "requestId": "uuid-string",
  "timestamp": 1704441600000,
  "data": {
    // 业务数据
  }
}

// 标准成功响应
{
  "code": 200,
  "message": "Success",
  "requestId": "uuid-string",
  "timestamp": 1704441600000,
  "data": {
    // 业务数据
  }
}

// 标准错误响应
{
  "code": 400,
  "message": "Invalid request",
  "requestId": "uuid-string",
  "timestamp": 1704441600000,
  "errors": [
    {
      "field": "email",
      "message": "Email format is invalid"
    }
  ]
}

// 分页响应
{
  "code": 200,
  "message": "Success",
  "data": {
    "items": [...],
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "total": 100,
      "totalPages": 5
    }
  }
}
```

**3. HTTP状态码规范**

```yaml
成功:
  200: OK - 请求成功
  201: Created - 资源创建成功
  204: No Content - 请求成功但无返回内容

客户端错误:
  400: Bad Request - 请求参数错误
  401: Unauthorized - 未认证
  403: Forbidden - 无权限
  404: Not Found - 资源不存在
  409: Conflict - 资源冲突
  422: Unprocessable Entity - 业务逻辑错误
  429: Too Many Requests - 请求过于频繁

服务端错误:
  500: Internal Server Error - 服务器内部错误
  502: Bad Gateway - 网关错误
  503: Service Unavailable - 服务不可用
  504: Gateway Timeout - 网关超时
```

#### 🚀 gRPC接口定义

```protobuf
// user_service.proto
syntax = "proto3";

package smartwardrobe.user;

service UserService {
  rpc GetUser (GetUserRequest) returns (GetUserResponse);
  rpc GetUserPreferences (GetUserPreferencesRequest) returns (GetUserPreferencesResponse);
  rpc ValidateToken (ValidateTokenRequest) returns (ValidateTokenResponse);
}

message GetUserRequest {
  int64 user_id = 1;
}

message GetUserResponse {
  int64 id = 1;
  string username = 2;
  string email = 3;
  UserProfile profile = 4;
}

message UserProfile {
  string nickname = 1;
  string avatar_url = 2;
  string gender = 3;
  int32 height = 4;
  int32 weight = 5;
}
```

```protobuf
// wardrobe_service.proto
syntax = "proto3";

package smartwardrobe.wardrobe;

service WardrobeService {
  rpc GetClothing (GetClothingRequest) returns (GetClothingResponse);
  rpc GetUserClothingList (GetUserClothingListRequest) returns (GetUserClothingListResponse);
  rpc BatchGetClothing (BatchGetClothingRequest) returns (BatchGetClothingResponse);
}

message GetClothingRequest {
  int64 clothing_id = 1;
}

message GetClothingResponse {
  int64 id = 1;
  int64 user_id = 2;
  string category = 3;
  string sub_category = 4;
  repeated string colors = 5;
  repeated string styles = 6;
  string image_url = 7;
  ClothingAttributes attributes = 8;
}

message ClothingAttributes {
  string fit = 1;
  string pattern = 2;
  string fabric = 3;
  string season = 4;
  repeated string scenes = 5;
}
```

#### 📬 消息队列设计

**RocketMQ Topic设计**

```yaml
Topics:
  # 衣物识别Topic
  clothing-recognition:
    producer: wardrobe-service
    consumer: vision-service
    message:
      clothingId: long
      userId: long
      imageUrl: string
      priority: enum[HIGH, NORMAL, LOW]
    
  # 识别结果Topic
  recognition-result:
    producer: vision-service
    consumer: wardrobe-service
    message:
      clothingId: long
      category: string
      attributes: object
      confidence: float
      embedding: array
    
  # 搭配生成Topic
  outfit-generation:
    producer: outfit-service
    consumer: recommendation-service
    message:
      requestId: string
      userId: long
      mode: enum[EXISTING, HYBRID, SCHEDULE]
      preferences: object
      context: object
    
  # 搭配结果Topic
  outfit-result:
    producer: recommendation-service
    consumer: outfit-service
    message:
      requestId: string
      outfits: array
      scores: array
      metadata: object
    
  # 用户行为Topic (用于数据分析)
  user-behavior:
    producer: all-services
    consumer: analytics-service
    message:
      userId: long
      eventType: string
      eventData: object
      timestamp: long
```

**消息可靠性保证**

```java
// RocketMQ生产者配置
@Configuration
public class RocketMQConfig {
    
    @Bean
    public DefaultMQProducer producer() {
        DefaultMQProducer producer = new DefaultMQProducer("smart-wardrobe-producer");
        producer.setNamesrvAddr("localhost:9876");
        producer.setRetryTimesWhenSendFailed(3);        // 同步发送失败重试次数
        producer.setRetryTimesWhenSendAsyncFailed(3);   // 异步发送失败重试次数
        producer.setSendMsgTimeout(3000);                // 发送超时
        return producer;
    }
    
    // 发送消息示例
    public void sendClothingRecognitionMessage(Long clothingId, String imageUrl) {
        Message message = new Message(
            "clothing-recognition",
            "recognition",
            JSON.toJSONString(Map.of(
                "clothingId", clothingId,
                "imageUrl", imageUrl,
                "timestamp", System.currentTimeMillis()
            )).getBytes()
        );
        
        // 设置消息Key，用于去重和追踪
        message.setKeys(String.valueOf(clothingId));
        
        try {
            SendResult result = producer.send(message);
            log.info("Message sent: {}", result.getMsgId());
        } catch (Exception e) {
            log.error("Failed to send message", e);
            // 重试或记录失败日志
        }
    }
}
```

---

## 3. 完整的品类识别系统

### 3.1 多维度属性体系

Smart Wardrobe的核心竞争力在于精准的衣物属性识别。我们设计了11个维度的属性体系，覆盖衣物的所有关键特征。

#### 🏷️ 属性维度总览

| 维度 | 英文名 | 说明 | 示例值 | 识别方法 |
|------|--------|------|--------|---------|
| **一级品类** | primary_category | 衣物大类 | 上装、下装、连衣裙 | CNN分类 |
| **二级品类** | secondary_category | 具体品类 | T恤、衬衫、牛仔裤 | CNN分类 |
| **版型** | fit | 衣物版型/廓形 | 修身、宽松、直筒 | 轮廓检测 |
| **款式细节** | style_details | 领口、袖长等 | 圆领、短袖、V领 | 部件检测 |
| **纹理** | pattern | 表面纹理 | 纯色、条纹、格纹 | 纹理分析 |
| **面料** | fabric | 材质类型 | 棉质、丝绸、牛仔 | 纹理+知识库 |
| **色彩** | colors | 主色调和配色 | ["黑色", "白色"] | 颜色聚类 |
| **风格** | styles | 时尚风格 | 休闲、商务、运动 | 多标签分类 |
| **场景** | scenes | 适用场合 | 工作、约会、旅行 | 规则+模型 |
| **季节** | seasons | 适用季节 | 春夏、秋冬 | 规则推理 |
| **搭配属性** | matching_attrs | 搭配兼容性 | 百搭度、层次感 | 统计+规则 |

#### 📊 属性置信度和优先级

```python
class AttributeConfidence:
    """属性识别置信度"""
    
    HIGH_CONFIDENCE = 0.85      # 高置信度阈值
    MEDIUM_CONFIDENCE = 0.70    # 中等置信度阈值
    LOW_CONFIDENCE = 0.50       # 低置信度阈值
    
    # 属性重要性权重（用于评分）
    ATTRIBUTE_WEIGHTS = {
        'primary_category': 0.20,      # 一级品类最重要
        'secondary_category': 0.18,
        'colors': 0.15,
        'styles': 0.12,
        'pattern': 0.10,
        'fit': 0.08,
        'style_details': 0.07,
        'fabric': 0.05,
        'seasons': 0.03,
        'scenes': 0.02,
        'matching_attrs': 0.00         # 计算得出
    }
```

### 3.2 详细的属性分类树

#### 🌳 一级品类 (Primary Category)

```
衣物 (Clothing)
├── 上装 (Tops)
├── 下装 (Bottoms)
├── 连衣裙 (Dresses)
├── 外套 (Outerwear)
├── 套装 (Suits)
├── 鞋履 (Footwear)
├── 配饰 (Accessories)
└── 其他 (Others)
```

#### 🌲 二级品类 (Secondary Category)

```yaml
上装 (Tops):
  - T恤 (T-Shirt)
  - 衬衫 (Shirt)
  - 卫衣 (Hoodie)
  - 毛衣 (Sweater)
  - 针织衫 (Knitwear)
  - 背心 (Vest)
  - 吊带 (Camisole)
  - Polo衫 (Polo)
  - 雪纺衫 (Chiffon Blouse)

下装 (Bottoms):
  - 牛仔裤 (Jeans)
  - 休闲裤 (Casual Pants)
  - 西裤 (Trousers)
  - 短裤 (Shorts)
  - 半身裙 (Skirt)
  - 运动裤 (Sweatpants)
  - 阔腿裤 (Wide-leg Pants)
  - 紧身裤 (Leggings)

连衣裙 (Dresses):
  - 连衣裙 (Dress)
  - 长裙 (Maxi Dress)
  - 短裙 (Mini Dress)
  - 中裙 (Midi Dress)
  - 衬衫裙 (Shirt Dress)

外套 (Outerwear):
  - 西装外套 (Blazer)
  - 大衣 (Coat)
  - 羽绒服 (Down Jacket)
  - 风衣 (Trench Coat)
  - 夹克 (Jacket)
  - 皮衣 (Leather Jacket)
  - 牛仔外套 (Denim Jacket)
  - 开衫 (Cardigan)

套装 (Suits):
  - 西装套装 (Business Suit)
  - 休闲套装 (Casual Set)
  - 运动套装 (Sportswear Set)

鞋履 (Footwear):
  - 运动鞋 (Sneakers)
  - 高跟鞋 (High Heels)
  - 平底鞋 (Flats)
  - 靴子 (Boots)
  - 凉鞋 (Sandals)
  - 拖鞋 (Slippers)
  - 皮鞋 (Leather Shoes)

配饰 (Accessories):
  - 包包 (Bags)
  - 帽子 (Hats)
  - 围巾 (Scarves)
  - 腰带 (Belts)
  - 太阳镜 (Sunglasses)
  - 首饰 (Jewelry)
```

#### 👔 版型 (Fit)

```yaml
上装版型:
  - 修身 (Slim Fit)
  - 合身 (Regular Fit)
  - 宽松 (Loose Fit)
  - 超宽松 (Oversized)
  - 紧身 (Tight Fit)

下装版型:
  - 修身 (Slim Fit)
  - 直筒 (Straight Fit)
  - 宽松 (Loose Fit)
  - 阔腿 (Wide Leg)
  - 紧身 (Skinny)
  - 锥形 (Tapered)

连衣裙版型:
  - 修身 (Bodycon)
  - A字 (A-line)
  - 宽松 (Loose)
  - 伞裙 (Flared)
  - 直筒 (Shift)
```

#### 🎨 款式细节 (Style Details)

```yaml
领型:
  - 圆领 (Crew Neck)
  - V领 (V-Neck)
  - 高领 (Turtleneck)
  - 方领 (Square Neck)
  - 一字领 (Off-Shoulder)
  - 衬衫领 (Collar)
  - 连帽 (Hooded)
  - U领 (U-Neck)

袖长:
  - 无袖 (Sleeveless)
  - 短袖 (Short Sleeve)
  - 五分袖 (Elbow Sleeve)
  - 七分袖 (Three-Quarter Sleeve)
  - 长袖 (Long Sleeve)

袖型:
  - 常规袖 (Regular Sleeve)
  - 泡泡袖 (Puff Sleeve)
  - 喇叭袖 (Bell Sleeve)
  - 灯笼袖 (Lantern Sleeve)
  - 落肩袖 (Drop Shoulder)

长度:
  - 短款 (Cropped)
  - 常规 (Regular)
  - 中长款 (Mid-length)
  - 长款 (Long)
  - 超长款 (Extra Long)

裤长:
  - 短裤 (Shorts)
  - 七分裤 (Capri)
  - 九分裤 (Ankle-length)
  - 长裤 (Full-length)

裙长:
  - 迷你裙 (Mini)
  - 膝上 (Above Knee)
  - 及膝 (Knee-length)
  - 膝下 (Below Knee)
  - 及踝 (Ankle-length)
  - 曳地 (Floor-length)

开衩:
  - 无开衩 (No Slit)
  - 侧开衩 (Side Slit)
  - 前开衩 (Front Slit)
  - 后开衩 (Back Slit)

腰型:
  - 高腰 (High Waist)
  - 中腰 (Mid Waist)
  - 低腰 (Low Waist)
```

#### 🎭 纹理 (Pattern)

```yaml
基础纹理:
  - 纯色 (Solid)
  - 条纹 (Striped)
  - 格纹 (Plaid/Check)
  - 波点 (Polka Dot)
  - 迷彩 (Camouflage)

复杂纹理:
  - 碎花 (Floral)
  - 几何图案 (Geometric)
  - 动物纹 (Animal Print)
  - 抽象图案 (Abstract)
  - 字母图案 (Letter Print)
  - 卡通图案 (Cartoon)
  - 民族风图案 (Ethnic Pattern)

特殊效果:
  - 渐变 (Gradient)
  - 拼色 (Color Block)
  - 扎染 (Tie-Dye)
```

#### 🧵 面料 (Fabric)

```yaml
天然面料:
  - 棉 (Cotton)
  - 亚麻 (Linen)
  - 丝绸 (Silk)
  - 羊毛 (Wool)
  - 羊绒 (Cashmere)
  - 皮革 (Leather)

化纤面料:
  - 聚酯纤维 (Polyester)
  - 尼龙 (Nylon)
  - 氨纶 (Spandex)
  - 人造丝 (Rayon)

混纺面料:
  - 棉麻混纺 (Cotton-Linen Blend)
  - 棉涤混纺 (Cotton-Polyester Blend)

特殊面料:
  - 牛仔布 (Denim)
  - 雪纺 (Chiffon)
  - 针织 (Knit)
  - 蕾丝 (Lace)
  - 绒面 (Suede)
  - 灯芯绒 (Corduroy)
  - 皮草 (Fur)
```

#### 🎨 色彩 (Colors)

```yaml
基础色:
  - 黑色 (Black)
  - 白色 (White)
  - 灰色 (Gray)
  - 米色 (Beige)
  - 棕色 (Brown)

冷色系:
  - 蓝色 (Blue)
  - 绿色 (Green)
  - 紫色 (Purple)
  - 青色 (Cyan)

暖色系:
  - 红色 (Red)
  - 橙色 (Orange)
  - 黄色 (Yellow)
  - 粉色 (Pink)

特殊色:
  - 金色 (Gold)
  - 银色 (Silver)
  - 彩虹色 (Rainbow)
  - 透明 (Transparent)

色调:
  - 深色 (Dark)
  - 浅色 (Light)
  - 鲜艳 (Bright)
  - 柔和 (Soft)
  - 莫兰迪色 (Morandi)
```

#### 💼 风格 (Styles)

```yaml
日常风格:
  - 休闲 (Casual)
  - 运动 (Sporty)
  - 通勤 (Commuter)
  - 居家 (Homewear)

正式风格:
  - 商务 (Business)
  - 正装 (Formal)
  - 职业 (Professional)

时尚风格:
  - 潮流 (Trendy)
  - 街头 (Streetwear)
  - 复古 (Vintage)
  - 朋克 (Punk)
  - 嬉皮 (Hippie)
  - 波西米亚 (Bohemian)

气质风格:
  - 甜美 (Sweet)
  - 优雅 (Elegant)
  - 简约 (Minimalist)
  - 知性 (Intellectual)
  - 性感 (Sexy)
  - 文艺 (Artistic)
  - 中性 (Androgynous)
  - 可爱 (Cute)

特殊风格:
  - 民族风 (Ethnic)
  - 田园风 (Pastoral)
  - 学院风 (Preppy)
  - 军装风 (Military)
  - 朋克风 (Punk)
  - 哥特风 (Gothic)
```

#### 🎯 场景 (Scenes)

```yaml
工作场景:
  - 办公室 (Office)
  - 商务会议 (Business Meeting)
  - 商务旅行 (Business Travel)
  - 面试 (Interview)

社交场景:
  - 约会 (Date)
  - 聚会 (Party)
  - 婚礼 (Wedding)
  - 正式晚宴 (Formal Dinner)
  - 下午茶 (Afternoon Tea)

休闲场景:
  - 日常出行 (Daily)
  - 逛街购物 (Shopping)
  - 咖啡馆 (Cafe)
  - 看电影 (Cinema)
  - 居家 (Home)

运动场景:
  - 健身房 (Gym)
  - 跑步 (Running)
  - 瑜伽 (Yoga)
  - 户外运动 (Outdoor Sports)

特殊场景:
  - 度假 (Vacation)
  - 海滩 (Beach)
  - 登山 (Hiking)
  - 音乐节 (Music Festival)
  - 拍照打卡 (Photo Spot)
```

#### 🍂 季节 (Seasons)

```yaml
季节分类:
  - 春季 (Spring)
  - 夏季 (Summer)
  - 秋季 (Autumn/Fall)
  - 冬季 (Winter)
  - 四季通用 (All Seasons)

温度适应:
  - 炎热 (Hot): > 30°C
  - 温暖 (Warm): 20-30°C
  - 凉爽 (Cool): 10-20°C
  - 寒冷 (Cold): 0-10°C
  - 严寒 (Freezing): < 0°C
```

#### 🔗 搭配属性 (Matching Attributes)

```yaml
百搭度:
  - 极易搭配 (Highly Versatile)   # 90+ 搭配分
  - 易搭配 (Versatile)             # 70-90 搭配分
  - 一般 (Moderate)                 # 50-70 搭配分
  - 难搭配 (Challenging)           # < 50 搭配分

层次感:
  - 内搭 (Inner Layer)      # 贴身穿着
  - 中层 (Mid Layer)        # 可见中间层
  - 外搭 (Outer Layer)      # 最外层
  - 配件 (Accessory)        # 配饰

搭配角色:
  - 主角单品 (Statement Piece)     # 整体搭配的焦点
  - 基础单品 (Basic Piece)         # 基础款，用于衬托
  - 点缀单品 (Accent Piece)        # 增加亮点

风格冲突度:
  - 低 (Low)    # 可以混搭不同风格
  - 中 (Medium) # 需要相近风格
  - 高 (High)   # 必须同风格

正式度:
  - 非常正式 (Very Formal)   # 5
  - 正式 (Formal)            # 4
  - 商务休闲 (Business Casual) # 3
  - 休闲 (Casual)            # 2
  - 非常休闲 (Very Casual)   # 1
```

### 3.3 实现方案对比

#### ⚖️ 阿里云API vs 自建模型

| 维度 | 阿里云视觉API | 自建深度学习模型 | 推荐方案 |
|------|---------------|-----------------|---------|
| **识别准确率** | 85-90% (通用场景) | 80-95% (可优化) | 阶段性选择 |
| **开发成本** | 低（开箱即用） | 高（需要训练） | Phase 1: 阿里云 |
| **调用成本** | ¥0.002-0.005/次 | 硬件+电费 | Phase 2: 混合 |
| **响应速度** | 1-2秒 | 0.2-0.5秒 | 自建更快 |
| **可定制性** | 低 | 高 | Phase 3: 自建 |
| **数据隐私** | 上传至阿里云 | 数据不出内网 | 看业务需求 |
| **维护成本** | 低 | 高（需要持续优化） | 阿里云更省心 |
| **扩展性** | 阿里云负责 | 需要自己扩容 | 阿里云更灵活 |

#### 🎯 推荐实施策略

**Phase 1（前3个月）：100% 阿里云API**

```yaml
策略:
  - 使用阿里云视觉智能API进行品类识别
  - 使用颜色识别API提取主色调
  - 快速上线，验证业务模式

优势:
  - 开发速度快，2周内可上线
  - 无需GPU服务器，成本低
  - API稳定性高，无需维护

劣势:
  - 识别效果依赖阿里云
  - 无法针对特定场景优化
  - 长期成本较高（调用费）

适用场景:
  - MVP验证
  - 用户量 < 10,000
  - 日调用量 < 5,000次
```

**Phase 2（4-6个月）：阿里云API + 自建模型（混合）**

```yaml
策略:
  - 核心品类识别：自建ResNet/EfficientNet
  - 复杂属性提取：阿里云API
  - 特征向量生成：CLIP模型

优势:
  - 降低单次调用成本
  - 核心能力自主可控
  - 可针对业务场景微调

实施:
  - 收集5,000+标注数据
  - 训练品类分类模型
  - 部署GPU服务器（2台）

适用场景:
  - 用户量 10,000 - 50,000
  - 日调用量 5,000 - 20,000次
```

**Phase 3（7个月后）：90% 自建模型**

```yaml
策略:
  - 全链路自建模型
  - 只在特殊case使用阿里云API补充
  - 持续优化模型精度

优势:
  - 成本大幅降低
  - 识别速度更快
  - 完全定制化

实施:
  - 建立标注团队
  - 持续收集用户反馈数据
  - 定期重新训练模型

适用场景:
  - 用户量 > 50,000
  - 日调用量 > 20,000次
```

#### 💰 成本对比分析

**阿里云API成本**

```
假设日调用量: 10,000次/天
单次成本: ¥0.003
月成本: 10,000 × 30 × 0.003 = ¥900

年成本: ¥10,800
```

**自建模型成本**

```
硬件成本:
  - GPU服务器 (NVIDIA T4): ¥1,500/月 × 2 = ¥3,000/月
  - 存储成本: ¥200/月
  - 带宽成本: ¥300/月
  
人力成本:
  - 算法工程师: ¥30,000/月 × 1
  - 标注成本: ¥10,000/月
  
月总成本: ≈ ¥43,500/月
年总成本: ≈ ¥522,000/年

盈亏平衡点:
当日调用量达到 43,500 / 30 / 0.003 ≈ 48,000次/天
自建模型成本 = 阿里云API成本
```

**结论**：
- 日调用量 < 10,000次：使用阿里云API
- 日调用量 10,000-50,000次：混合方案
- 日调用量 > 50,000次：自建模型

### 3.4 Python Vision Service完整实现

#### 🏗️ Vision Service架构

```
vision-service/
├── app/
│   ├── __init__.py
│   ├── main.py                  # FastAPI应用入口
│   ├── config.py                # 配置管理
│   ├── models/                  # 数据模型
│   │   ├── __init__.py
│   │   ├── request.py           # 请求模型
│   │   └── response.py          # 响应模型
│   ├── services/                # 业务逻辑
│   │   ├── __init__.py
│   │   ├── image_processor.py  # 图像预处理
│   │   ├── classifier.py       # 品类分类器
│   │   ├── attribute_extractor.py  # 属性提取器
│   │   ├── color_analyzer.py   # 颜色分析器
│   │   ├── embedding_generator.py  # 特征向量生成
│   │   └── aliyun_client.py    # 阿里云API客户端
│   ├── ml_models/               # 机器学习模型
│   │   ├── __init__.py
│   │   ├── category_model.py   # 品类模型
│   │   ├── style_model.py      # 风格模型
│   │   └── clip_model.py       # CLIP模型
│   ├── utils/                   # 工具函数
│   │   ├── __init__.py
│   │   ├── image_utils.py      # 图像工具
│   │   └── logger.py           # 日志工具
│   └── api/                     # API路由
│       ├── __init__.py
│       ├── health.py            # 健康检查
│       ├── classification.py   # 分类接口
│       └── extraction.py       # 提取接口
├── models/                      # 模型文件
│   ├── category_resnet50.pth
│   ├── style_efficientnet_b0.pth
│   └── clip_ViT-B-32.pt
├── requirements.txt
├── Dockerfile
└── tests/
```

#### 📝 核心代码实现

**1. FastAPI主应用 (main.py)**

```python
from fastapi import FastAPI, File, UploadFile, HTTPException
from fastapi.middleware.cors import CORSMiddleware
import uvicorn
from typing import List
import logging

from app.config import settings
from app.services.image_processor import ImageProcessor
from app.services.classifier import ClothingClassifier
from app.services.attribute_extractor import AttributeExtractor
from app.services.color_analyzer import ColorAnalyzer
from app.services.embedding_generator import EmbeddingGenerator
from app.models.response import ClassificationResponse, AttributeResponse

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

app = FastAPI(
    title="Smart Wardrobe Vision Service",
    description="Clothing image recognition and attribute extraction",
    version="1.0.0"
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# 初始化服务
image_processor = ImageProcessor()
classifier = ClothingClassifier(model_path=settings.CATEGORY_MODEL_PATH)
attribute_extractor = AttributeExtractor()
color_analyzer = ColorAnalyzer()
embedding_generator = EmbeddingGenerator(model_path=settings.CLIP_MODEL_PATH)

@app.get("/health")
async def health_check():
    """健康检查"""
    return {
        "status": "healthy",
        "service": "vision-service",
        "version": "1.0.0"
    }

@app.post("/api/v1/vision/classify", response_model=ClassificationResponse)
async def classify_clothing(file: UploadFile = File(...)):
    """
    品类分类接口
    输入：图片文件
    输出：一级品类、二级品类、置信度
    """
    try:
        # 读取并预处理图像
        image_bytes = await file.read()
        image = image_processor.load_image(image_bytes)
        processed_image = image_processor.preprocess(image)
        
        # 分类
        result = classifier.classify(processed_image)
        
        return ClassificationResponse(
            primary_category=result['primary_category'],
            secondary_category=result['secondary_category'],
            confidence=result['confidence'],
            all_predictions=result['top5']
        )
    
    except Exception as e:
        logger.error(f"Classification error: {str(e)}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/v1/vision/extract-attributes", response_model=AttributeResponse)
async def extract_attributes(file: UploadFile = File(...)):
    """
    属性提取接口
    输入：图片文件
    输出：完整的11维属性
    """
    try:
        image_bytes = await file.read()
        image = image_processor.load_image(image_bytes)
        
        # 并行提取各种属性
        classification = classifier.classify(image_processor.preprocess(image))
        colors = color_analyzer.analyze(image)
        attributes = attribute_extractor.extract(image)
        embedding = embedding_generator.generate(image)
        
        return AttributeResponse(
            primary_category=classification['primary_category'],
            secondary_category=classification['secondary_category'],
            fit=attributes.get('fit'),
            style_details=attributes.get('style_details', {}),
            pattern=attributes.get('pattern'),
            fabric=attributes.get('fabric'),
            colors=colors,
            styles=attributes.get('styles', []),
            scenes=attributes.get('scenes', []),
            seasons=attributes.get('seasons', []),
            matching_attrs=attributes.get('matching_attrs', {}),
            embedding=embedding,
            confidence=classification['confidence']
        )
    
    except Exception as e:
        logger.error(f"Attribute extraction error: {str(e)}")
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/api/v1/vision/generate-embedding")
async def generate_embedding(file: UploadFile = File(...)):
    """
    生成特征向量
    用于相似度检索
    """
    try:
        image_bytes = await file.read()
        image = image_processor.load_image(image_bytes)
        embedding = embedding_generator.generate(image)
        
        return {
            "embedding": embedding.tolist(),
            "dimension": len(embedding)
        }
    
    except Exception as e:
        logger.error(f"Embedding generation error: {str(e)}")
        raise HTTPException(status_code=500, detail=str(e))

if __name__ == "__main__":
    uvicorn.run(
        "app.main:app",
        host="0.0.0.0",
        port=9001,
        reload=settings.DEBUG
    )
```

**2. 图像预处理器 (image_processor.py)**

```python
import cv2
import numpy as np
from PIL import Image
import io
from typing import Union

class ImageProcessor:
    """图像预处理器"""
    
    def __init__(self):
        self.target_size = (224, 224)
        self.mean = np.array([0.485, 0.456, 0.406])
        self.std = np.array([0.229, 0.224, 0.225])
    
    def load_image(self, image_data: Union[bytes, str]) -> np.ndarray:
        """
        加载图像
        支持bytes或文件路径
        """
        if isinstance(image_data, bytes):
            image = Image.open(io.BytesIO(image_data))
        else:
            image = Image.open(image_data)
        
        return np.array(image.convert('RGB'))
    
    def preprocess(self, image: np.ndarray) -> np.ndarray:
        """
        预处理图像
        1. Resize到目标尺寸
        2. 归一化
        3. 转换为Tensor格式
        """
        # Resize
        image = cv2.resize(image, self.target_size)
        
        # 归一化到[0, 1]
        image = image.astype(np.float32) / 255.0
        
        # 标准化
        image = (image - self.mean) / self.std
        
        # HWC -> CHW
        image = np.transpose(image, (2, 0, 1))
        
        # 增加batch维度
        image = np.expand_dims(image, axis=0)
        
        return image
    
    def remove_background(self, image: np.ndarray) -> np.ndarray:
        """
        去除背景（可选）
        使用GrabCut算法或深度学习方法
        """
        # 简化版：使用颜色阈值
        hsv = cv2.cvtColor(image, cv2.COLOR_RGB2HSV)
        
        # 假设背景是白色或浅色
        mask = cv2.inRange(hsv, (0, 0, 200), (180, 30, 255))
        mask = cv2.bitwise_not(mask)
        
        result = cv2.bitwise_and(image, image, mask=mask)
        return result
    
    def detect_clothing_region(self, image: np.ndarray) -> tuple:
        """
        检测衣物区域
        返回：(x, y, w, h)
        """
        # 使用边缘检测找到衣物轮廓
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        edges = cv2.Canny(gray, 50, 150)
        
        contours, _ = cv2.findContours(edges, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
        
        if contours:
            # 找到最大轮廓
            largest_contour = max(contours, key=cv2.contourArea)
            x, y, w, h = cv2.boundingRect(largest_contour)
            return (x, y, w, h)
        
        return (0, 0, image.shape[1], image.shape[0])
```

**3. 品类分类器 (classifier.py)**

```python
import torch
import torch.nn as nn
from torchvision import models
import numpy as np
from typing import Dict, List

class ClothingClassifier:
    """衣物品类分类器"""
    
    # 品类映射
    PRIMARY_CATEGORIES = [
        "上装", "下装", "连衣裙", "外套", "套装", "鞋履", "配饰", "其他"
    ]
    
    SECONDARY_CATEGORIES = {
        "上装": ["T恤", "衬衫", "卫衣", "毛衣", "针织衫", "背心", "吊带", "Polo衫"],
        "下装": ["牛仔裤", "休闲裤", "西裤", "短裤", "半身裙", "运动裤", "阔腿裤", "紧身裤"],
        "连衣裙": ["连衣裙", "长裙", "短裙", "中裙", "衬衫裙"],
        "外套": ["西装外套", "大衣", "羽绒服", "风衣", "夹克", "皮衣", "牛仔外套", "开衫"],
        "套装": ["西装套装", "休闲套装", "运动套装"],
        "鞋履": ["运动鞋", "高跟鞋", "平底鞋", "靴子", "凉鞋", "拖鞋", "皮鞋"],
        "配饰": ["包包", "帽子", "围巾", "腰带", "太阳镜", "首饰"]
    }
    
    def __init__(self, model_path: str = None):
        self.device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
        
        if model_path:
            # 加载自训练模型
            self.model = self._load_custom_model(model_path)
        else:
            # 使用预训练模型
            self.model = self._load_pretrained_model()
        
        self.model.to(self.device)
        self.model.eval()
    
    def _load_pretrained_model(self):
        """加载预训练模型（ResNet50）"""
        model = models.resnet50(pretrained=True)
        
        # 修改最后一层以适应我们的分类任务
        num_classes = len(self.PRIMARY_CATEGORIES)
        model.fc = nn.Linear(model.fc.in_features, num_classes)
        
        return model
    
    def _load_custom_model(self, model_path: str):
        """加载自训练模型"""
        model = models.resnet50(pretrained=False)
        num_classes = len(self.PRIMARY_CATEGORIES)
        model.fc = nn.Linear(model.fc.in_features, num_classes)
        
        # 加载权重
        model.load_state_dict(torch.load(model_path, map_location=self.device))
        
        return model
    
    def classify(self, image: np.ndarray) -> Dict:
        """
        分类
        返回：品类和置信度
        """
        # 转换为Tensor
        image_tensor = torch.from_numpy(image).float().to(self.device)
        
        # 推理
        with torch.no_grad():
            outputs = self.model(image_tensor)
            probabilities = torch.nn.functional.softmax(outputs, dim=1)
            confidence, predicted = torch.max(probabilities, 1)
        
        primary_idx = predicted.item()
        primary_category = self.PRIMARY_CATEGORIES[primary_idx]
        confidence_score = confidence.item()
        
        # 获取Top5预测
        top5_prob, top5_idx = torch.topk(probabilities, 5)
        top5_predictions = [
            {
                "category": self.PRIMARY_CATEGORIES[idx.item()],
                "confidence": prob.item()
            }
            for prob, idx in zip(top5_prob[0], top5_idx[0])
        ]
        
        # 二级品类（简化版：随机选择，实际应该有独立模型）
        secondary_candidates = self.SECONDARY_CATEGORIES.get(primary_category, [])
        secondary_category = secondary_candidates[0] if secondary_candidates else "未知"
        
        return {
            "primary_category": primary_category,
            "secondary_category": secondary_category,
            "confidence": confidence_score,
            "top5": top5_predictions
        }
```

### 3.5 各属性识别方法

#### 🎨 颜色识别 (Color Analysis)

```python
import cv2
import numpy as np
from sklearn.cluster import KMeans
from typing import List, Tuple

class ColorAnalyzer:
    """颜色分析器"""
    
    # 定义基础颜色范围（HSV）
    COLOR_RANGES = {
        '红色': [(0, 50, 50), (10, 255, 255), (170, 50, 50), (180, 255, 255)],
        '橙色': [(11, 50, 50), (25, 255, 255)],
        '黄色': [(26, 50, 50), (35, 255, 255)],
        '绿色': [(36, 50, 50), (85, 255, 255)],
        '青色': [(86, 50, 50), (100, 255, 255)],
        '蓝色': [(101, 50, 50), (130, 255, 255)],
        '紫色': [(131, 50, 50), (155, 255, 255)],
        '粉色': [(156, 50, 50), (169, 255, 255)],
        '黑色': [(0, 0, 0), (180, 255, 50)],
        '白色': [(0, 0, 200), (180, 30, 255)],
        '灰色': [(0, 0, 50), (180, 30, 200)],
    }
    
    def analyze(self, image: np.ndarray, n_colors: int = 3) -> List[Dict]:
        """
        分析图像主色调
        返回：[{color: '颜色名', hex: '#RRGGBB', percentage: 0.xx}, ...]
        """
        # 方法1：K-Means聚类
        dominant_colors = self._extract_dominant_colors(image, n_colors)
        
        # 方法2：颜色区域检测
        color_regions = self._detect_color_regions(image)
        
        # 合并结果
        final_colors = self._merge_color_results(dominant_colors, color_regions)
        
        return final_colors
    
    def _extract_dominant_colors(self, image: np.ndarray, n_colors: int) -> List[Dict]:
        """使用K-Means提取主色调"""
        # Reshape图像为像素列表
        pixels = image.reshape(-1, 3)
        
        # K-Means聚类
        kmeans = KMeans(n_clusters=n_colors, random_state=42)
        kmeans.fit(pixels)
        
        # 获取聚类中心（主色调）
        colors = kmeans.cluster_centers_.astype(int)
        
        # 计算每个颜色的占比
        labels = kmeans.labels_
        counts = np.bincount(labels)
        percentages = counts / len(labels)
        
        results = []
        for color, percentage in zip(colors, percentages):
            color_name = self._rgb_to_color_name(color)
            hex_code = self._rgb_to_hex(color)
            
            results.append({
                'color': color_name,
                'hex': hex_code,
                'rgb': color.tolist(),
                'percentage': float(percentage)
            })
        
        # 按占比排序
        results.sort(key=lambda x: x['percentage'], reverse=True)
        
        return results
    
    def _detect_color_regions(self, image: np.ndarray) -> Dict[str, float]:
        """检测各颜色区域占比"""
        hsv = cv2.cvtColor(image, cv2.COLOR_RGB2HSV)
        
        total_pixels = image.shape[0] * image.shape[1]
        color_percentages = {}
        
        for color_name, ranges in self.COLOR_RANGES.items():
            mask = np.zeros(hsv.shape[:2], dtype=np.uint8)
            
            # 处理多个范围（如红色跨越0度和180度）
            for i in range(0, len(ranges), 2):
                lower = np.array(ranges[i])
                upper = np.array(ranges[i + 1]) if i + 1 < len(ranges) else np.array(ranges[i])
                mask |= cv2.inRange(hsv, lower, upper)
            
            percentage = np.count_nonzero(mask) / total_pixels
            if percentage > 0.05:  # 只记录占比>5%的颜色
                color_percentages[color_name] = percentage
        
        return color_percentages
    
    def _rgb_to_color_name(self, rgb: np.ndarray) -> str:
        """将RGB转换为颜色名称"""
        # 转换为HSV
        rgb_pixel = rgb.reshape(1, 1, 3).astype(np.uint8)
        hsv_pixel = cv2.cvtColor(rgb_pixel, cv2.COLOR_RGB2HSV)[0][0]
        
        h, s, v = hsv_pixel
        
        # 根据HSV值判断颜色
        if v < 50:
            return '黑色'
        elif s < 30:
            if v > 200:
                return '白色'
            else:
                return '灰色'
        elif h < 10 or h > 170:
            return '红色'
        elif h < 25:
            return '橙色'
        elif h < 35:
            return '黄色'
        elif h < 85:
            return '绿色'
        elif h < 100:
            return '青色'
        elif h < 130:
            return '蓝色'
        elif h < 155:
            return '紫色'
        else:
            return '粉色'
    
    def _rgb_to_hex(self, rgb: np.ndarray) -> str:
        """RGB转HEX"""
        return '#{:02x}{:02x}{:02x}'.format(rgb[0], rgb[1], rgb[2])
    
    def _merge_color_results(self, dominant_colors: List[Dict], 
                            color_regions: Dict[str, float]) -> List[Dict]:
        """合并两种方法的结果"""
        # 以K-Means结果为主，用区域检测结果修正
        return dominant_colors[:3]  # 返回前3个主色调
```

#### 🧶 纹理识别 (Pattern Recognition)

```python
import cv2
import numpy as np
from typing import Dict

class PatternDetector:
    """纹理/图案检测器"""
    
    PATTERNS = [
        "纯色", "条纹", "格纹", "波点", "碎花", 
        "几何图案", "动物纹", "迷彩", "字母图案"
    ]
    
    def detect(self, image: np.ndarray) -> Dict:
        """
        检测纹理
        返回：{pattern: '纹理名', confidence: 0.xx}
        """
        # 多种检测方法
        edge_score = self._detect_edges(image)
        frequency_score = self._analyze_frequency(image)
        texture_score = self._analyze_texture(image)
        
        # 基于特征判断纹理类型
        if edge_score < 0.1:
            pattern = "纯色"
            confidence = 0.9
        elif self._is_stripe(image):
            pattern = "条纹"
            confidence = 0.8
        elif self._is_plaid(image):
            pattern = "格纹"
            confidence = 0.8
        elif self._is_polka_dot(image):
            pattern = "波点"
            confidence = 0.7
        else:
            pattern = "图案"
            confidence = 0.6
        
        return {
            "pattern": pattern,
            "confidence": confidence
        }
    
    def _detect_edges(self, image: np.ndarray) -> float:
        """边缘检测得分"""
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        edges = cv2.Canny(gray, 50, 150)
        edge_ratio = np.count_nonzero(edges) / (image.shape[0] * image.shape[1])
        return edge_ratio
    
    def _analyze_frequency(self, image: np.ndarray) -> Dict:
        """频域分析（FFT）"""
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        
        # 傅里叶变换
        f = np.fft.fft2(gray)
        fshift = np.fft.fftshift(f)
        magnitude = np.abs(fshift)
        
        return magnitude
    
    def _analyze_texture(self, image: np.ndarray) -> float:
        """纹理复杂度分析"""
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        
        # 使用GLCM（灰度共生矩阵）分析纹理
        # 简化版：使用标准差
        texture_score = np.std(gray) / 255.0
        
        return texture_score
    
    def _is_stripe(self, image: np.ndarray) -> bool:
        """检测条纹"""
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        
        # 检测水平和垂直方向的周期性
        horizontal_proj = np.sum(gray, axis=1)
        vertical_proj = np.sum(gray, axis=0)
        
        # 使用FFT检测周期性
        horizontal_fft = np.fft.fft(horizontal_proj)
        vertical_fft = np.fft.fft(vertical_proj)
        
        # 简化判断：有明显峰值则可能是条纹
        return self._has_periodic_peaks(horizontal_fft) or \
               self._has_periodic_peaks(vertical_fft)
    
    def _is_plaid(self, image: np.ndarray) -> bool:
        """检测格纹"""
        # 格纹 = 横向条纹 + 纵向条纹
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        
        horizontal_proj = np.sum(gray, axis=1)
        vertical_proj = np.sum(gray, axis=0)
        
        horizontal_fft = np.fft.fft(horizontal_proj)
        vertical_fft = np.fft.fft(vertical_proj)
        
        return self._has_periodic_peaks(horizontal_fft) and \
               self._has_periodic_peaks(vertical_fft)
    
    def _is_polka_dot(self, image: np.ndarray) -> bool:
        """检测波点"""
        gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)
        
        # 使用霍夫圆检测
        circles = cv2.HoughCircles(
            gray, 
            cv2.HOUGH_GRADIENT, 
            dp=1, 
            minDist=20,
            param1=50, 
            param2=30, 
            minRadius=5, 
            maxRadius=50
        )
        
        return circles is not None and len(circles[0]) > 5
    
    def _has_periodic_peaks(self, fft_result: np.ndarray) -> bool:
        """检测FFT结果中是否有周期性峰值"""
        magnitude = np.abs(fft_result)
        
        # 去除直流分量
        magnitude[0] = 0
        
        # 找到峰值
        threshold = np.mean(magnitude) + 2 * np.std(magnitude)
        peaks = magnitude > threshold
# Smart Wardrobe 技术方案文档（续）

> 这是 TECH_SOLUTION.md 的续篇，包含完整的推荐系统、数据库设计、API定义等章节

---

## 4. 智能推荐系统

### 4.1 三种推荐模式详解

Smart Wardrobe提供三种核心推荐模式，满足用户不同场景下的搭配需求。

#### 🔄 模式一：存量激活（Existing Wardrobe Mode）

**目标**：充分利用用户现有衣物，发现被忽视的搭配可能性

**核心逻辑**：

```
输入：用户衣橱中的所有衣物
输出：N套完整搭配方案（上装+下装+鞋子+配饰）

算法流程：
1. 获取用户衣橱所有单品
2. 按品类分组（上装、下装、鞋履、配饰）
3. 基于向量相似度生成候选搭配
4. 应用搭配规则过滤不合理组合
5. 评分排序，返回Top-N
```

**实现代码**：

```python
class ExistingWardrobeRecommender:
    """存量激活推荐器"""
    
    def recommend(self, user_id: int, filters: Dict = None) -> List[Outfit]:
        """
        生成基于现有衣橱的搭配推荐
        
        Args:
            user_id: 用户ID
            filters: 过滤条件 {
                'scene': '约会',
                'season': '春季',
                'style': '优雅',
                'exclude_items': [item_id1, item_id2]  # 排除特定单品
            }
        
        Returns:
            List[Outfit]: 搭配列表
        """
        # 1. 获取用户所有衣物
        all_items = self.wardrobe_service.get_user_items(user_id)
        
        # 2. 应用过滤条件
        if filters:
            all_items = self._apply_filters(all_items, filters)
        
        # 3. 按品类分组
        grouped_items = self._group_by_category(all_items)
        
        # 4. 生成候选搭配
        candidate_outfits = []
        
        tops = grouped_items.get('上装', [])
        bottoms = grouped_items.get('下装', [])
        shoes = grouped_items.get('鞋履', [])
        dresses = grouped_items.get('连衣裙', [])
        
        # 方案A：上装+下装+鞋子
        for top in tops:
            # 找到与top最匹配的下装（基于向量相似度）
            matched_bottoms = self._find_matching_items(top, bottoms, top_k=5)
            
            for bottom in matched_bottoms:
                # 找到与整体搭配的鞋子
                matched_shoes = self._find_matching_shoes(top, bottom, shoes, top_k=3)
                
                for shoe in matched_shoes:
                    outfit = Outfit(top=top, bottom=bottom, shoes=shoe)
                    
                    # 计算搭配得分
                    score = self._calculate_outfit_score(outfit)
                    
                    if score >= self.min_score_threshold:
                        outfit.score = score
                        candidate_outfits.append(outfit)
        
        # 方案B：连衣裙+鞋子
        for dress in dresses:
            matched_shoes = self._find_matching_shoes(dress, None, shoes, top_k=3)
            
            for shoe in matched_shoes:
                outfit = Outfit(dress=dress, shoes=shoe)
                score = self._calculate_outfit_score(outfit)
                
                if score >= self.min_score_threshold:
                    outfit.score = score
                    candidate_outfits.append(outfit)
        
        # 5. 排序并返回Top-N
        candidate_outfits.sort(key=lambda x: x.score, reverse=True)
        
        # 6. 多样性优化（避免返回过于相似的搭配）
        final_outfits = self._diversify(candidate_outfits, top_n=20)
        
        return final_outfits
    
    def _find_matching_items(self, base_item: ClothingItem, 
                            candidates: List[ClothingItem], 
                            top_k: int = 5) -> List[ClothingItem]:
        """
        找到与base_item最匹配的候选单品
        基于：颜色搭配、风格一致性、向量相似度
        """
        scored_candidates = []
        
        for candidate in candidates:
            # 颜色搭配分数
            color_score = self._color_matching_score(base_item, candidate)
            
            # 风格一致性分数
            style_score = self._style_consistency_score(base_item, candidate)
            
            # 向量相似度（使用CLIP embedding）
            embedding_score = self._embedding_similarity(base_item, candidate)
            
            # 综合得分
            total_score = (
                color_score * 0.4 + 
                style_score * 0.3 + 
                embedding_score * 0.3
            )
            
            scored_candidates.append((candidate, total_score))
        
        # 排序并返回Top-K
        scored_candidates.sort(key=lambda x: x[1], reverse=True)
        return [item for item, score in scored_candidates[:top_k]]
```

**推荐策略**：

| 策略维度 | 实现方法 | 权重 |
|---------|---------|------|
| **颜色搭配** | 基于色彩理论（互补、相近、对比） | 40% |
| **风格一致** | 风格标签匹配度 | 30% |
| **视觉和谐** | CLIP向量余弦相似度 | 30% |
| **穿搭频率** | 优先推荐低频单品（增加利用率） | 加分项 |
| **季节适配** | 当前季节优先 | 过滤条件 |
| **场景适配** | 符合场景要求 | 过滤条件 |

#### 🛒 模式二：虚实结合（Hybrid Mode - Wardrobe + E-commerce）

**目标**：在用户衣橱的基础上，推荐商城中可购买的互补单品

**应用场景**：
- 用户有上装，缺少合适的下装
- 识别衣橱缺失品类，精准推荐
- 完成某个特定场景的搭配

**核心逻辑**：

```
输入：用户选中的衣橱单品（如一件衬衫）
输出：
  - 完整搭配方案
  - 其中部分来自衣橱，部分来自商城
  - 商城单品可直接购买

算法流程：
1. 分析用户选中单品的属性
2. 分析衣橱缺失品类
3. 从商城数据库检索匹配商品
4. 组合生成虚实结合搭配
5. 标注哪些是"已有"，哪些是"推荐购买"
```

**实现代码**：

```python
class HybridRecommender:
    """虚实结合推荐器"""
    
    def recommend(self, user_id: int, selected_item_id: int = None, 
                  scene: str = None) -> List[HybridOutfit]:
        """
        生成虚实结合搭配推荐
        
        Args:
            user_id: 用户ID
            selected_item_id: 用户选中的单品ID（可选）
            scene: 目标场景（如"商务会议"）
        
        Returns:
            List[HybridOutfit]: 混合搭配列表
        """
        user_items = self.wardrobe_service.get_user_items(user_id)
        
        if selected_item_id:
            # 模式A：基于选中单品推荐
            selected_item = next(
                (item for item in user_items if item.id == selected_item_id), 
                None
            )
            if not selected_item:
                raise ValueError("Selected item not found")
            
            return self._recommend_for_item(selected_item, user_items, scene)
        else:
            # 模式B：分析缺失品类，整体推荐
            return self._recommend_missing_categories(user_id, user_items, scene)
    
    def _recommend_for_item(self, base_item: ClothingItem, 
                           user_items: List[ClothingItem],
                           scene: str = None) -> List[HybridOutfit]:
        """
        基于一个单品推荐完整搭配
        """
        outfits = []
        
        # 确定需要搭配的品类
        if base_item.primary_category == '上装':
            needed_categories = ['下装', '鞋履']
        elif base_item.primary_category == '下装':
            needed_categories = ['上装', '鞋履']
        elif base_item.primary_category == '连衣裙':
            needed_categories = ['鞋履', '配饰']
        else:
            needed_categories = []
        
        # 对于每个需要的品类，先从衣橱找，找不到从商城找
        for category in needed_categories:
            # 从衣橱寻找
            wardrobe_matches = self._find_matching_items_from_wardrobe(
                base_item, category, user_items
            )
            
            # 从商城寻找
            ecommerce_matches = self._find_matching_items_from_ecommerce(
                base_item, category, scene
            )
            
            # 生成搭配：优先使用衣橱，补充商城商品
            for wardrobe_item in wardrobe_matches[:3]:
                outfit = HybridOutfit()
                outfit.add_item(base_item, source='wardrobe')
                outfit.add_item(wardrobe_item, source='wardrobe')
                outfit.score = self._calculate_outfit_score(outfit)
                outfits.append(outfit)
            
            for ecommerce_item in ecommerce_matches[:5]:
                outfit = HybridOutfit()
                outfit.add_item(base_item, source='wardrobe')
                outfit.add_item(ecommerce_item, source='ecommerce')
                outfit.score = self._calculate_outfit_score(outfit)
                outfits.append(outfit)
        
        # 排序并返回
        outfits.sort(key=lambda x: x.score, reverse=True)
        return outfits[:10]
    
    def _recommend_missing_categories(self, user_id: int,
                                     user_items: List[ClothingItem],
                                     scene: str = None) -> List[HybridOutfit]:
        """
        分析衣橱缺失品类，推荐商城商品
        """
        # 分析衣橱品类分布
        category_distribution = self._analyze_category_distribution(user_items)
        
        # 识别缺失或不足的品类
        missing_categories = self._identify_missing_categories(category_distribution)
        
        # 从商城推荐缺失品类
        recommendations = []
        
        for category, priority in missing_categories:
            products = self.ecommerce_service.search_products(
                category=category,
                scene=scene,
                user_id=user_id,  # 用于个性化
                limit=10
            )
            
            for product in products:
                # 找到可以搭配的现有单品
                matching_items = self._find_matching_items_from_wardrobe(
                    product, user_items
                )
                
                for item in matching_items[:3]:
                    outfit = HybridOutfit()
                    outfit.add_item(item, source='wardrobe')
                    outfit.add_item(product, source='ecommerce')
                    outfit.missing_category_priority = priority
                    outfit.score = self._calculate_outfit_score(outfit)
                    recommendations.append(outfit)
        
        recommendations.sort(key=lambda x: x.score, reverse=True)
        return recommendations[:20]
    
    def _identify_missing_categories(self, distribution: Dict) -> List[Tuple[str, float]]:
        """
        识别缺失品类
        返回：[(品类, 优先级), ...]
        """
        # 理想分布（根据数据统计）
        ideal_distribution = {
            'T恤': 5,
            '衬衫': 3,
            '牛仔裤': 3,
            '休闲裤': 2,
            '运动鞋': 2,
            '半身裙': 2,
            '连衣裙': 2,
            '外套': 2
        }
        
        missing = []
        
        for category, ideal_count in ideal_distribution.items():
            actual_count = distribution.get(category, 0)
            
            if actual_count < ideal_count:
                priority = (ideal_count - actual_count) / ideal_count
                missing.append((category, priority))
        
        # 按优先级排序
        missing.sort(key=lambda x: x[1], reverse=True)
        
        return missing
```

**商业价值**：
- 📈 **转化率**：精准推荐提升购买转化率 5%+
- 💰 **客单价**：完整搭配推荐提升客单价 30%+
- 🎯 **用户价值**：解决"缺什么"的困惑

#### 📅 模式三：场景化日程（Schedule-based Mode）

**目标**：根据用户日程和天气，智能推荐每日搭配

**应用场景**：
- 早晨起床，不知道穿什么
- 未来一周的商务旅行，需要提前准备衣物
- 周末约会，自动推荐合适搭配

**核心逻辑**：

```
输入：
  - 用户日历事件（会议、约会、运动等）
  - 当地天气预报
  - 用户偏好设置

输出：
  - 一天中每个时间段的搭配建议
  - 考虑场景切换（如白天上班→晚上聚会）

算法流程：
1. 读取用户日历（Google Calendar / Apple Calendar）
2. 获取未来7天天气预报
3. 分析每个事件的场景属性
4. 为每个场景生成搭配
5. 考虑一衣多穿（带一件外套应对温差）
```

**实现代码**：

```python
class ScheduleBasedRecommender:
    """场景化日程推荐器"""
    
    def recommend_daily(self, user_id: int, date: str) -> DailyOutfitPlan:
        """
        生成某一天的搭配计划
        
        Args:
            user_id: 用户ID
            date: 日期（YYYY-MM-DD）
        
        Returns:
            DailyOutfitPlan: 包含多个时间段的搭配
        """
        # 1. 获取用户日程
        events = self.calendar_service.get_events(user_id, date)
        
        # 2. 获取天气信息
        weather = self.weather_service.get_weather(user_id, date)
        
        # 3. 获取用户衣橱
        user_items = self.wardrobe_service.get_user_items(user_id)
        
        # 4. 分析场景并生成搭配
        daily_plan = DailyOutfitPlan(date=date, weather=weather)
        
        for event in events:
            # 识别场景
            scene = self._recognize_scene(event)
            
            # 考虑天气
            temperature = weather.temperature
            weather_condition = weather.condition  # 晴天、雨天、雪天
            
            # 生成搭配
            outfit = self._generate_outfit_for_scene(
                scene=scene,
                temperature=temperature,
                weather_condition=weather_condition,
                user_items=user_items,
                user_id=user_id
            )
            
            daily_plan.add_event_outfit(event, outfit)
        
        # 5. 优化多场景搭配（减少换衣次数）
        daily_plan = self._optimize_transitions(daily_plan)
        
        return daily_plan
    
    def _recognize_scene(self, event: CalendarEvent) -> str:
        """
        识别日程事件的场景
        """
        title = event.title.lower()
        description = event.description.lower() if event.description else ""
        location = event.location.lower() if event.location else ""
        
        text = f"{title} {description} {location}"
        
        # 关键词匹配
        if any(kw in text for kw in ['meeting', '会议', 'conference', '商务']):
            return '商务会议'
        elif any(kw in text for kw in ['date', '约会', 'dinner', '晚餐']):
            return '约会'
        elif any(kw in text for kw in ['gym', '健身', 'workout', '运动']):
            return '运动'
        elif any(kw in text for kw in ['interview', '面试']):
            return '面试'
        elif any(kw in text for kw in ['party', '派对', 'celebration']):
            return '聚会'
        elif any(kw in text for kw in ['wedding', '婚礼']):
            return '婚礼'
        else:
            return '日常'
    
    def _generate_outfit_for_scene(self, scene: str, temperature: float,
                                   weather_condition: str,
                                   user_items: List[ClothingItem],
                                   user_id: int) -> Outfit:
        """
        为特定场景和天气生成搭配
        """
        # 过滤符合条件的单品
        filtered_items = []
        
        for item in user_items:
            # 检查场景适配
            if scene not in item.scenes:
                continue
            
            # 检查温度适配
            if not self._is_temperature_suitable(item, temperature):
                continue
            
            # 检查天气适配
            if weather_condition == '雨天' and item.primary_category == '鞋履':
                # 避免推荐帆布鞋等不防水的鞋
                if item.fabric in ['帆布', '绒面']:
                    continue
            
            filtered_items.append(item)
        
        # 使用存量激活推荐器生成搭配
        outfit = self.existing_recommender.recommend(
            user_id=user_id,
            filters={
                'scene': scene,
                'available_items': filtered_items
            }
        )[0]  # 取第一个推荐
        
        # 根据天气添加配件
        if weather_condition == '雨天':
            outfit.add_accessory('雨伞', is_virtual=True)
        elif weather_condition == '雪天':
            outfit.add_accessory('保暖配件', is_virtual=True)
        elif temperature > 30:
            outfit.add_accessory('防晒用品', is_virtual=True)
        
        return outfit
    
    def _is_temperature_suitable(self, item: ClothingItem, temperature: float) -> bool:
        """
        判断单品是否适合当前温度
        """
        # 温度分级
        if temperature > 30:  # 炎热
            return 'Summer' in item.seasons or '夏季' in item.seasons
        elif temperature > 20:  # 温暖
            return any(s in item.seasons for s in ['Spring', 'Summer', '春季', '夏季'])
        elif temperature > 10:  # 凉爽
            return any(s in item.seasons for s in ['Spring', 'Autumn', '春季', '秋季'])
        else:  # 寒冷
            return any(s in item.seasons for s in ['Autumn', 'Winter', '秋季', '冬季'])
    
    def _optimize_transitions(self, daily_plan: DailyOutfitPlan) -> DailyOutfitPlan:
        """
        优化场景转换
        例如：白天上班+晚上聚会，可以带一件外套/换一双鞋，而不是全套换装
        """
        events = daily_plan.events
        
        if len(events) <= 1:
            return daily_plan
        
        # 检测相邻场景
        for i in range(len(events) - 1):
            current_event = events[i]
            next_event = events[i + 1]
            
            current_outfit = current_event.outfit
            next_outfit = next_event.outfit
            
            # 如果两个搭配基础单品相同，只是外套/配饰不同
            # 可以建议"保持基础搭配，增加/更换外套"
            if self._is_base_same(current_outfit, next_outfit):
                transition = OutfitTransition(
                    action='add_or_change',
                    item_to_add=self._find_difference(current_outfit, next_outfit),
                    tips='只需带上这件单品，即可应对下一个场景'
                )
                daily_plan.add_transition(i, transition)
        
        return daily_plan
```

**用户体验亮点**：
- ⏰ **晨间推送**：每天早上8点推送当日搭配建议
- 🌤️ **天气提醒**：实时天气变化，调整搭配建议
- 📅 **提前规划**：查看未来一周搭配，提前准备
- 🔄 **一键采纳**：喜欢的搭配一键采纳，记录穿搭历史

### 4.2 向量化与相似度计算

#### 🔢 特征向量生成

**使用CLIP模型**：

```python
import torch
import clip
from PIL import Image

class EmbeddingGenerator:
    """特征向量生成器"""
    
    def __init__(self, model_name: str = "ViT-B/32"):
        self.device = "cuda" if torch.cuda.is_available() else "cpu"
        self.model, self.preprocess = clip.load(model_name, device=self.device)
    
    def generate(self, image: Image.Image) -> np.ndarray:
        """
        生成图像的特征向量
        返回：512维向量（ViT-B/32）
        """
        image_input = self.preprocess(image).unsqueeze(0).to(self.device)
        
        with torch.no_grad():
            image_features = self.model.encode_image(image_input)
            image_features /= image_features.norm(dim=-1, keepdim=True)
        
        return image_features.cpu().numpy()[0]
    
    def generate_text_embedding(self, text: str) -> np.ndarray:
        """
        生成文本的特征向量
        用于"找一件蓝色休闲T恤"这样的文本搜索
        """
        text_input = clip.tokenize([text]).to(self.device)
        
        with torch.no_grad():
            text_features = self.model.encode_text(text_input)
            text_features /= text_features.norm(dim=-1, keepdim=True)
        
        return text_features.cpu().numpy()[0]
```

#### 📐 相似度计算方法

**1. 余弦相似度（Cosine Similarity）**

```python
def cosine_similarity(vec1: np.ndarray, vec2: np.ndarray) -> float:
    """
    计算两个向量的余弦相似度
    返回值范围：[-1, 1]，越接近1越相似
    """
    return np.dot(vec1, vec2) / (np.linalg.norm(vec1) * np.linalg.norm(vec2))
```

**2. 欧氏距离（Euclidean Distance）**

```python
def euclidean_distance(vec1: np.ndarray, vec2: np.ndarray) -> float:
    """
    计算欧氏距离
    返回值范围：[0, +∞]，越小越相似
    """
    return np.linalg.norm(vec1 - vec2)
```

**3. 向量检索（Vector Search）**

使用Milvus进行高效向量检索：

```python
from pymilvus import connections, Collection, utility

class VectorSearchService:
    """向量检索服务"""
    
    def __init__(self):
        connections.connect("default", host="localhost", port="19530")
        self.collection = Collection("clothing_embeddings")
        self.collection.load()
    
    def search_similar(self, query_embedding: np.ndarray, 
                      top_k: int = 10,
                      filters: Dict = None) -> List[Dict]:
        """
        搜索相似单品
        
        Args:
            query_embedding: 查询向量
            top_k: 返回Top-K结果
            filters: 过滤条件，如 {"category": "T恤", "color": "蓝色"}
        
        Returns:
            List[Dict]: [{"id": 123, "distance": 0.85, "item": {...}}, ...]
        """
        search_params = {"metric_type": "COSINE", "params": {"nprobe": 10}}
        
        # 构建过滤表达式
        expr = None
        if filters:
            conditions = []
            for key, value in filters.items():
                if isinstance(value, list):
                    conditions.append(f"{key} in {value}")
                else:
                    conditions.append(f"{key} == '{value}'")
            expr = " and ".join(conditions)
        
        results = self.collection.search(
            data=[query_embedding.tolist()],
            anns_field="embedding",
            param=search_params,
            limit=top_k,
            expr=expr,
            output_fields=["clothing_id", "category", "colors", "styles"]
        )
        
        return [
            {
                "id": hit.id,
                "distance": hit.distance,
                "clothing_id": hit.entity.get("clothing_id"),
                "category": hit.entity.get("category"),
                "colors": hit.entity.get("colors"),
                "styles": hit.entity.get("styles")
            }
            for hit in results[0]
        ]
    
    def insert_embedding(self, clothing_id: int, embedding: np.ndarray, 
                        metadata: Dict):
        """
        插入新的特征向量
        """
        entity = {
            "clothing_id": clothing_id,
            "embedding": embedding.tolist(),
            **metadata
        }
        
        self.collection.insert([entity])
        self.collection.flush()
```

### 4.3 搭配评分算法

#### 🎯 综合评分公式

```python
class OutfitScorer:
    """搭配评分器"""
    
    # 评分权重
    WEIGHTS = {
        'color_harmony': 0.30,      # 颜色和谐度
        'style_consistency': 0.25,  # 风格一致性
        'visual_balance': 0.20,     # 视觉平衡
        'occasion_fit': 0.15,       # 场景适配度
        'trend_score': 0.10         # 时尚度
    }
    
    def calculate_score(self, outfit: Outfit) -> float:
        """
        计算搭配得分
        返回：0-100分
        """
        scores = {
            'color_harmony': self._score_color_harmony(outfit),
            'style_consistency': self._score_style_consistency(outfit),
            'visual_balance': self._score_visual_balance(outfit),
            'occasion_fit': self._score_occasion_fit(outfit),
            'trend_score': self._score_trend(outfit)
        }
        
        # 加权求和
        total_score = sum(
            scores[key] * self.WEIGHTS[key] 
            for key in scores
        )
        
        return total_score * 100  # 转换为0-100分
```

#### 🎨 颜色和谐度评分

```python
def _score_color_harmony(self, outfit: Outfit) -> float:
    """
    颜色和谐度评分
    基于色彩理论：互补色、相邻色、三角色等
    """
    items = outfit.get_all_items()
    colors = [item.primary_color for item in items]
    
    # 转换为HSV色彩空间
    hsv_colors = [self._rgb_to_hsv(color) for color in colors]
    
    score = 0.0
    
    # 1. 检查是否有经典配色方案
    if self._is_complementary_colors(hsv_colors):
        score += 0.3  # 互补色
    elif self._is_analogous_colors(hsv_colors):
        score += 0.25  # 相邻色
    elif self._is_triadic_colors(hsv_colors):
        score += 0.25  # 三角色
    
    # 2. 检查颜色数量（不宜过多）
    if len(set(colors)) <= 3:
        score += 0.2  # 颜色不超过3种，简洁
    elif len(set(colors)) <= 4:
        score += 0.1
    
    # 3. 检查是否有基础色（黑白灰）作为调和
    basic_colors = {'黑色', '白色', '灰色', '米色'}
    if any(c in basic_colors for c in colors):
        score += 0.2
    
    # 4. 检查饱和度平衡
    saturations = [hsv[1] for hsv in hsv_colors]
    if self._is_balanced_saturation(saturations):
        score += 0.2
    
    return min(score, 1.0)

def _is_complementary_colors(self, hsv_colors: List[Tuple]) -> bool:
    """检查是否为互补色（色相差约180度）"""
    if len(hsv_colors) < 2:
        return False
    
    for i in range(len(hsv_colors)):
        for j in range(i + 1, len(hsv_colors)):
            h1, h2 = hsv_colors[i][0], hsv_colors[j][0]
            hue_diff = abs(h1 - h2)
            
            # 色相差在160-200度之间视为互补色
            if 160 <= hue_diff <= 200 or 160 <= (360 - hue_diff) <= 200:
                return True
    
    return False
```

#### 👔 风格一致性评分

```python
def _score_style_consistency(self, outfit: Outfit) -> float:
    """
    风格一致性评分
    """
    items = outfit.get_all_items()
    all_styles = [style for item in items for style in item.styles]
    
    if not all_styles:
        return 0.5  # 无风格标签，给中等分
    
    # 统计风格频率
    style_counts = Counter(all_styles)
    most_common_style, count = style_counts.most_common(1)[0]
    
    # 一致性得分 = 主要风格占比
    consistency = count / len(all_styles)
    
    # 允许一定的混搭（但不能过于杂乱）
    unique_styles = len(style_counts)
    
    if unique_styles == 1:
        # 完全一致
        return 1.0
    elif unique_styles == 2:
        # 适度混搭
        return consistency * 0.9
    elif unique_styles == 3:
        # 混搭较多
        return consistency * 0.7
    else:
        # 过于杂乱
        return consistency * 0.5
```

#### ⚖️ 视觉平衡评分

```python
def _score_visual_balance(self, outfit: Outfit) -> float:
    """
    视觉平衡评分
    考虑：上下装的视觉重量、颜色明度对比等
    """
    score = 0.0
    
    top = outfit.top or outfit.dress
    bottom = outfit.bottom
    
    if not top:
        return 0.5
    
    # 1. 颜色明度平衡
    top_lightness = self._get_lightness(top.primary_color)
    
    if bottom:
        bottom_lightness = self._get_lightness(bottom.primary_color)
        
        # 上浅下深 或 上深下浅 都是好的平衡
        lightness_diff = abs(top_lightness - bottom_lightness)
        
        if lightness_diff > 0.3:  # 有明显明度差
            score += 0.4
        elif lightness_diff > 0.1:
            score += 0.2
    
    # 2. 版型平衡（上紧下松 或 上松下紧）
    if top.fit and bottom and bottom.fit:
        if (top.fit == '修身' and bottom.fit == '宽松') or \
           (top.fit == '宽松' and bottom.fit == '修身'):
            score += 0.3
        elif top.fit == bottom.fit:
            # 同样版型，给一般分
            score += 0.15
    
    # 3. 图案平衡（不宜全身都是复杂图案）
    patterns = [item.pattern for item in [top, bottom] if item and item.pattern]
    
    complex_patterns = {'碎花', '几何图案', '动物纹', '格纹'}
    complex_count = sum(1 for p in patterns if p in complex_patterns)
    
    if complex_count == 0:
        # 全纯色，简洁
        score += 0.2
    elif complex_count == 1:
        # 一件有图案，平衡
        score += 0.3
    else:
        # 多件复杂图案，扣分
        score += 0.05
    
    return min(score, 1.0)
```

### 4.4 召回和排序流程

#### 🔍 召回阶段（Recall）

**目标**：从海量单品中快速召回候选集（1000+候选 → 100候选）

**多路召回策略**：

```python
class MultiChannelRecall:
    """多路召回"""
    
    def recall(self, base_item: ClothingItem, all_items: List[ClothingItem]) -> List[ClothingItem]:
        """
        多路召回候选单品
        """
        candidates = set()
        
        # 路径1：向量召回（最相似的Top100）
        vector_recalls = self._vector_recall(base_item, limit=100)
        candidates.update(vector_recalls)
        
        # 路径2：协同过滤召回（经常一起搭配的）
        cf_recalls = self._collaborative_filtering_recall(base_item, limit=50)
        candidates.update(cf_recalls)
        
        # 路径3：规则召回（符合基本搭配规则的）
        rule_recalls = self._rule_based_recall(base_item, all_items, limit=50)
        candidates.update(rule_recalls)
        
        # 路径4：热门召回（高评分、高采纳率的单品）
        popular_recalls = self._popular_recall(base_item, limit=30)
        candidates.update(popular_recalls)
        
        return list(candidates)
    
    def _vector_recall(self, base_item: ClothingItem, limit: int) -> List[ClothingItem]:
        """向量召回"""
        results = self.vector_search_service.search_similar(
            query_embedding=base_item.embedding,
            top_k=limit,
            filters={'category': self._get_matching_category(base_item.primary_category)}
        )
        
        return [self._load_item(r['clothing_id']) for r in results]
    
    def _collaborative_filtering_recall(self, base_item: ClothingItem, limit: int) -> List[ClothingItem]:
        """协同过滤召回"""
        # 查找经常与base_item一起出现在搭配中的单品
        query = """
            SELECT o2.clothing_id, COUNT(*) as co_occurrence
            FROM outfit_items o1
            JOIN outfit_items o2 ON o1.outfit_id = o2.outfit_id
            WHERE o1.clothing_id = %s AND o2.clothing_id != %s
            GROUP BY o2.clothing_id
            ORDER BY co_occurrence DESC
            LIMIT %s
        """
        
        results = self.db.execute(query, (base_item.id, base_item.id, limit))
        return [self._load_item(r['clothing_id']) for r in results]
    
    def _rule_based_recall(self, base_item: ClothingItem, 
                          all_items: List[ClothingItem], 
                          limit: int) -> List[ClothingItem]:
        """规则召回"""
        candidates = []
        
        for item in all_items:
            # 跳过同品类
            if item.primary_category == base_item.primary_category:
                continue
            
            # 应用硬性规则
            if not self._is_valid_combination(base_item, item):
                continue
            
            candidates.append(item)
            
            if len(candidates) >= limit:
                break
        
        return candidates
    
    def _is_valid_combination(self, item1: ClothingItem, item2: ClothingItem) -> bool:
        """检查两个单品是否可以搭配"""
        # 规则1：风格冲突检查
        conflicting_styles = [
            ('运动', '商务'),
            ('休闲', '正装'),
            ('性感', '可爱')
        ]
        
        for style1, style2 in conflicting_styles:
            if (style1 in item1.styles and style2 in item2.styles) or \
               (style2 in item1.styles and style1 in item2.styles):
                return False
        
        # 规则2：季节冲突检查
        if not set(item1.seasons) & set(item2.seasons):  # 无交集
            return False
        
        # 规则3：正式度差异不能过大
        formality_diff = abs(item1.formality - item2.formality)
        if formality_diff > 2:
            return False
        
        return True
```

#### 🎖️ 排序阶段（Ranking）

**目标**：对候选集精准排序（100候选 → Top20输出）

```python
class OutfitRanker:
    """搭配排序器"""
    
    def rank(self, base_item: ClothingItem, 
            candidates: List[ClothingItem],
            user_id: int,
            context: Dict) -> List[Tuple[ClothingItem, float]]:
        """
        对候选单品进行排序
        
        Args:
            base_item: 基础单品
            candidates: 候选单品列表
            user_id: 用户ID（用于个性化）
            context: 上下文信息 {'scene': '约会', 'weather': 25, ...}
        
        Returns:
            List[Tuple[ClothingItem, float]]: [(单品, 得分), ...]
        """
        scored_candidates = []
        
        for candidate in candidates:
            # 创建搭配
            outfit = Outfit(base_item, candidate)
            
            # 计算多维度得分
            score = self._calculate_ranking_score(outfit, user_id, context)
            
            scored_candidates.append((candidate, score))
        
        # 排序
        scored_candidates.sort(key=lambda x: x[1], reverse=True)
        
        return scored_candidates
    
    def _calculate_ranking_score(self, outfit: Outfit, 
                                 user_id: int, 
                                 context: Dict) -> float:
        """
        计算排序得分
        """
        # 1. 基础搭配得分（颜色、风格、视觉平衡）
        base_score = self.outfit_scorer.calculate_score(outfit) / 100  # 归一化到0-1
        
        # 2. 个性化得分
        personalization_score = self._calculate_personalization_score(outfit, user_id)
        
        # 3. 上下文相关性得分
        context_score = self._calculate_context_score(outfit, context)
        
        # 4. 多样性得分（避免推荐过于相似的）
        diversity_score = self._calculate_diversity_score(outfit, user_id)
        
        # 5. 新鲜度得分（推荐用户较少穿的单品）
        freshness_score = self._calculate_freshness_score(outfit, user_id)
        
        # 加权求和
        final_score = (
            base_score * 0.40 +
            personalization_score * 0.25 +
            context_score * 0.20 +
            diversity_score * 0.10 +
            freshness_score * 0.05
        )
        
        return final_score
    
    def _calculate_personalization_score(self, outfit: Outfit, user_id: int) -> float:
        """个性化得分"""
        user_preferences = self.user_service.get_preferences(user_id)
        
        score = 0.0
        
        # 用户偏好风格
        preferred_styles = user_preferences.get('preferred_styles', [])
        outfit_styles = outfit.get_all_styles()
        
        style_match = len(set(preferred_styles) & set(outfit_styles)) / len(preferred_styles) if preferred_styles else 0.5
        score += style_match * 0.4
        
        # 用户偏好颜色
        preferred_colors = user_preferences.get('preferred_colors', [])
        outfit_colors = outfit.get_all_colors()
        
        color_match = len(set(preferred_colors) & set(outfit_colors)) / len(preferred_colors) if preferred_colors else 0.5
        score += color_match * 0.3
        
        # 用户历史行为（点击、收藏、采纳）
        historical_similarity = self._calculate_historical_similarity(outfit, user_id)
        score += historical_similarity * 0.3
        
        return score
    
    def _calculate_context_score(self, outfit: Outfit, context: Dict) -> float:
        """上下文相关性得分"""
        score = 0.0
        
        # 场景匹配
        if 'scene' in context:
            if context['scene'] in outfit.get_all_scenes():
                score += 0.4
            else:
                score += 0.1  # 不匹配场景，给低分
        
        # 天气匹配
        if 'weather' in context:
            temperature = context['weather']
            
            if self._is_outfit_suitable_for_temperature(outfit, temperature):
                score += 0.3
        
        # 时间匹配（早晨/中午/晚上）
        if 'time_of_day' in context:
            # 晚上可以更正式、性感
            # 早晨适合休闲、舒适
            pass
        
        return score
```

---

## 5. 数据库设计

### 5.1 ER图说明

**实体关系概览**：

```
用户 (User) 1 ─────── N 衣物 (ClothingItem)
                        │
                        │ N
                        │
                        M
                    搭配 (Outfit)
                        │
                        │ 1
                        │
                        N
                  搭配单品 (OutfitItem)
                  
用户 (User) 1 ─────── N 用户偏好 (UserPreference)

用户 (User) 1 ─────── N 搭配评价 (OutfitRating)

用户 (User) 1 ─────── N 订单 (Order) N ─────── M 商品 (Product)

衣物 (ClothingItem) 1 ─────── 1 衣物属性 (ClothingAttribute)

衣物 (ClothingItem) 1 ─────── 1 特征向量 (ClothingEmbedding)
```

**核心实体**：

1. **User** - 用户
2. **ClothingItem** - 衣物单品
3. **ClothingAttribute** - 衣物属性
4. **ClothingEmbedding** - 特征向量
5. **Outfit** - 搭配方案
6. **OutfitItem** - 搭配包含的单品
7. **OutfitRating** - 搭配评价
8. **UserPreference** - 用户偏好
9. **Product** - 商城商品
10. **Order** - 订单
11. **CalendarEvent** - 日历事件
12. **WeatherForecast** - 天气预报

### 5.2 核心表DDL

#### 👤 用户表 (users)

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '用户ID',
    username VARCHAR(50) NOT NULL UNIQUE COMMENT '用户名',
    email VARCHAR(100) NOT NULL UNIQUE COMMENT '邮箱',
    password_hash VARCHAR(255) NOT NULL COMMENT '密码哈希',
    phone VARCHAR(20) COMMENT '手机号',
    
    -- 个人资料
    nickname VARCHAR(50) COMMENT '昵称',
    avatar_url VARCHAR(500) COMMENT '头像URL',
    gender ENUM('male', 'female', 'other', 'prefer_not_to_say') COMMENT '性别',
    birth_date DATE COMMENT '出生日期',
    
    -- 身材信息
    height INT COMMENT '身高(cm)',
    weight INT COMMENT '体重(kg)',
    body_type ENUM('slim', 'regular', 'athletic', 'plus_size') COMMENT '体型',
    
    -- 账户信息
    subscription_type ENUM('free', 'pro', 'premium') DEFAULT 'free' COMMENT '订阅类型',
    subscription_expires_at TIMESTAMP NULL COMMENT '订阅过期时间',
    
    -- 登录信息
    last_login_at TIMESTAMP NULL COMMENT '最后登录时间',
    last_login_ip VARCHAR(45) COMMENT '最后登录IP',
    
    -- 状态
    status ENUM('active', 'inactive', 'suspended') DEFAULT 'active' COMMENT '账户状态',
    email_verified BOOLEAN DEFAULT FALSE COMMENT '邮箱是否验证',
    phone_verified BOOLEAN DEFAULT FALSE COMMENT '手机是否验证',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    INDEX idx_email (email),
    INDEX idx_phone (phone),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户表';
```

#### 👕 衣物表 (clothing_items)

```sql
CREATE TABLE clothing_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '衣物ID',
    user_id BIGINT NOT NULL COMMENT '所属用户ID',
    
    -- 基本信息
    name VARCHAR(200) COMMENT '衣物名称（用户自定义）',
    brand VARCHAR(100) COMMENT '品牌',
    price DECIMAL(10, 2) COMMENT '价格',
    purchase_date DATE COMMENT '购买日期',
    purchase_platform VARCHAR(100) COMMENT '购买平台（淘宝、京东等）',
    
    -- 图片
    image_url VARCHAR(500) NOT NULL COMMENT '主图URL（OSS）',
    thumbnail_url VARCHAR(500) COMMENT '缩略图URL',
    additional_images JSON COMMENT '额外图片URL列表',
    
    -- 品类（一级、二级）
    primary_category VARCHAR(50) NOT NULL COMMENT '一级品类：上装/下装/连衣裙等',
    secondary_category VARCHAR(50) NOT NULL COMMENT '二级品类：T恤/衬衫/牛仔裤等',
    
    -- 识别状态
    recognition_status ENUM('pending', 'processing', 'completed', 'failed') DEFAULT 'pending' COMMENT '识别状态',
    recognition_confidence FLOAT COMMENT '识别置信度',
    
    -- 状态
    status ENUM('active', 'archived', 'donated', 'sold') DEFAULT 'active' COMMENT '衣物状态',
    wear_count INT DEFAULT 0 COMMENT '穿着次数',
    last_worn_at TIMESTAMP NULL COMMENT '最后穿着时间',
    
    -- 备注
    notes TEXT COMMENT '用户备注',
    tags JSON COMMENT '用户自定义标签',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_primary_category (primary_category),
    INDEX idx_secondary_category (secondary_category),
    INDEX idx_status (status),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='衣物表';
```

#### 🏷️ 衣物属性表 (clothing_attributes)

```sql
CREATE TABLE clothing_attributes (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '属性ID',
    clothing_id BIGINT NOT NULL UNIQUE COMMENT '衣物ID（一对一关系）',
    
    -- 版型
    fit VARCHAR(50) COMMENT '版型：修身/宽松/直筒等',
    
    -- 款式细节（JSON格式存储多个属性）
    style_details JSON COMMENT '{
        "neckline": "圆领",
        "sleeve_length": "短袖",
        "sleeve_type": "常规袖",
        "length": "常规",
        "waist_type": "高腰",
        "slit": "侧开衩"
    }',
    
    -- 纹理
    pattern VARCHAR(50) COMMENT '纹理：纯色/条纹/格纹等',
    pattern_confidence FLOAT COMMENT '纹理识别置信度',
    
    -- 面料
    fabric VARCHAR(50) COMMENT '面料：棉/丝绸/牛仔等',
    fabric_composition VARCHAR(200) COMMENT '面料成分：如"95%棉+5%氨纶"',
    
    -- 颜色（JSON数组存储多个颜色）
    colors JSON COMMENT '[
        {"color": "黑色", "hex": "#000000", "percentage": 0.8},
        {"color": "白色", "hex": "#FFFFFF", "percentage": 0.2}
    ]',
    primary_color VARCHAR(50) COMMENT '主色调',
    
    -- 风格（JSON数组存储多个风格）
    styles JSON COMMENT '["休闲", "简约"]',
    
    -- 场景（JSON数组）
    scenes JSON COMMENT '["日常", "办公室", "约会"]',
    
    -- 季节（JSON数组）
    seasons JSON COMMENT '["春季", "秋季"]',
    
    -- 搭配属性
    versatility_score FLOAT COMMENT '百搭度得分：0-1',
    layer_type ENUM('inner', 'mid', 'outer', 'accessory') COMMENT '层次：内搭/中层/外搭/配件',
    statement_level ENUM('basic', 'accent', 'statement') COMMENT '搭配角色：基础/点缀/主角',
    formality INT COMMENT '正式度：1-5',
    style_conflict_level ENUM('low', 'medium', 'high') COMMENT '风格冲突度',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (clothing_id) REFERENCES clothing_items(id) ON DELETE CASCADE,
    INDEX idx_primary_color (primary_color),
    INDEX idx_fit (fit),
    INDEX idx_pattern (pattern)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='衣物属性表';
```

#### 🧮 特征向量表 (clothing_embeddings)

```sql
CREATE TABLE clothing_embeddings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '向量ID',
    clothing_id BIGINT NOT NULL UNIQUE COMMENT '衣物ID',
    
    -- 特征向量（实际存储在Milvus，这里只存储元数据）
    vector_id VARCHAR(100) COMMENT 'Milvus中的向量ID',
    embedding_dimension INT DEFAULT 512 COMMENT '向量维度',
    embedding_model VARCHAR(50) DEFAULT 'CLIP-ViT-B/32' COMMENT '使用的模型',
    
    -- 元数据（用于Milvus查询过滤）
    metadata JSON COMMENT '{
        "category": "T恤",
        "colors": ["黑色"],
        "styles": ["休闲"],
        "season": ["四季"]
    }',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (clothing_id) REFERENCES clothing_items(id) ON DELETE CASCADE,
    INDEX idx_vector_id (vector_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='特征向量元数据表';
```

#### 👗 搭配表 (outfits)

```sql
CREATE TABLE outfits (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '搭配ID',
    user_id BIGINT NOT NULL COMMENT '用户ID',
    
    -- 搭配信息
    name VARCHAR(200) COMMENT '搭配名称（用户自定义）',
    description TEXT COMMENT '搭配描述',
    cover_image_url VARCHAR(500) COMMENT '封面图（可以是合成图）',
    
    -- 搭配类型
    outfit_type ENUM('existing', 'hybrid', 'schedule') COMMENT '搭配类型',
    
    -- 场景和风格
    scene VARCHAR(50) COMMENT '适用场景',
    dominant_style VARCHAR(50) COMMENT '主导风格',
    season VARCHAR(50) COMMENT '适用季节',
    
    -- 评分
    system_score FLOAT COMMENT '系统评分（0-100）',
    avg_user_rating FLOAT COMMENT '用户平均评分（0-5）',
    rating_count INT DEFAULT 0 COMMENT '评分人数',
    
    -- 统计
    view_count INT DEFAULT 0 COMMENT '查看次数',
    save_count INT DEFAULT 0 COMMENT '收藏次数',
    wear_count INT DEFAULT 0 COMMENT '穿着次数',
    share_count INT DEFAULT 0 COMMENT '分享次数',
    
    -- 状态
    status ENUM('draft', 'published', 'archived') DEFAULT 'published' COMMENT '状态',
    is_favorite BOOLEAN DEFAULT FALSE COMMENT '是否收藏',
    last_worn_at TIMESTAMP NULL COMMENT '最后穿着时间',
    
    -- 来源
    source ENUM('system_generated', 'user_created', 'ai_suggested') DEFAULT 'system_generated' COMMENT '来源',
    generation_context JSON COMMENT '生成上下文（用于A/B测试分析）',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_id (user_id),
    INDEX idx_scene (scene),
    INDEX idx_season (season),
    INDEX idx_system_score (system_score),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='搭配表';
```

#### 🔗 搭配单品关联表 (outfit_items)

```sql
CREATE TABLE outfit_items (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '关联ID',
    outfit_id BIGINT NOT NULL COMMENT '搭配ID',
    clothing_id BIGINT COMMENT '衣物ID（来自用户衣橱）',
    product_id BIGINT COMMENT '商品ID（来自商城，虚实结合模式）',
    
    -- 在搭配中的角色
    item_role ENUM('top', 'bottom', 'dress', 'outerwear', 'shoes', 'accessory', 'bag', 'hat') NOT NULL COMMENT '单品角色',
    layer_order INT COMMENT '穿着顺序（1=最内层）',
    
    -- 来源
    source ENUM('wardrobe', 'ecommerce', 'virtual') DEFAULT 'wardrobe' COMMENT '来源',
    
    -- 如果是商品，记录购买信息
    is_purchased BOOLEAN DEFAULT FALSE COMMENT '是否已购买',
    purchase_price DECIMAL(10, 2) COMMENT '购买价格',
    purchase_url VARCHAR(500) COMMENT '购买链接',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    
    FOREIGN KEY (outfit_id) REFERENCES outfits(id) ON DELETE CASCADE,
    FOREIGN KEY (clothing_id) REFERENCES clothing_items(id) ON DELETE CASCADE,
    INDEX idx_outfit_id (outfit_id),
    INDEX idx_clothing_id (clothing_id),
    INDEX idx_product_id (product_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='搭配单品关联表';
```

#### ⭐ 搭配评价表 (outfit_ratings)

```sql
CREATE TABLE outfit_ratings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '评价ID',
    outfit_id BIGINT NOT NULL COMMENT '搭配ID',
    user_id BIGINT NOT NULL COMMENT '用户ID',
    
    -- 评分
    rating INT NOT NULL COMMENT '评分：1-5星',
    
    -- 反馈
    feedback_type ENUM('like', 'dislike', 'love', 'meh') COMMENT '反馈类型',
    comment TEXT COMMENT '评论',
    
    -- 详细维度评分
    color_harmony_rating INT COMMENT '颜色和谐度：1-5',
    style_consistency_rating INT COMMENT '风格一致性：1-5',
    occasion_fit_rating INT COMMENT '场景适配度：1-5',
    
    -- 行为
    did_wear BOOLEAN DEFAULT FALSE COMMENT '是否实际穿着',
    worn_at TIMESTAMP NULL COMMENT '穿着时间',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (outfit_id) REFERENCES outfits(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    UNIQUE KEY uk_outfit_user (outfit_id, user_id),
    INDEX idx_rating (rating),
    INDEX idx_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='搭配评价表';
```

#### ⚙️ 用户偏好表 (user_preferences)

```sql
CREATE TABLE user_preferences (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '偏好ID',
    user_id BIGINT NOT NULL UNIQUE COMMENT '用户ID',
    
    -- 风格偏好
    preferred_styles JSON COMMENT '偏好风格：["休闲", "简约"]',
    avoided_styles JSON COMMENT '不喜欢的风格：["性感", "夸张"]',
    
    -- 颜色偏好
    preferred_colors JSON COMMENT '偏好颜色：["黑色", "白色", "灰色"]',
    avoided_colors JSON COMMENT '不喜欢的颜色：["荧光色"]',
    
    -- 品类偏好
    preferred_categories JSON COMMENT '偏好品类：["T恤", "牛仔裤"]',
    disliked_categories JSON COMMENT '不喜欢的品类：["超短裙"]',
    
    -- 场景偏好
    frequent_scenes JSON COMMENT '常见场景：["办公室", "日常"]',
    
    -- 搭配偏好
    preferred_fit VARCHAR(50) COMMENT '偏好版型：修身/宽松',
    color_preference_type ENUM('bold', 'neutral', 'mixed') COMMENT '颜色偏好类型',
    pattern_tolerance ENUM('love', 'accept', 'avoid') DEFAULT 'accept' COMMENT '对图案的接受度',
    
    -- 预算偏好
    budget_min DECIMAL(10, 2) COMMENT '最低预算',
    budget_max DECIMAL(10, 2) COMMENT '最高预算',
    
    -- 推荐偏好
    diversity_preference FLOAT DEFAULT 0.5 COMMENT '多样性偏好：0(保守)-1(多样)',
    novelty_preference FLOAT DEFAULT 0.5 COMMENT '新颖性偏好：0(经典)-1(潮流)',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户偏好表';
```

#### 📦 商品表 (products)

```sql
CREATE TABLE products (
    id BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '商品ID',
    
    -- 基本信息
    platform VARCHAR(50) NOT NULL COMMENT '平台：淘宝/京东/天猫',
    platform_product_id VARCHAR(100) NOT NULL COMMENT '平台商品ID',
    title VARCHAR(500) NOT NULL COMMENT '商品标题',
    brand VARCHAR(100) COMMENT '品牌',
    
    -- 价格
    price DECIMAL(10, 2) NOT NULL COMMENT '价格',
    original_price DECIMAL(10, 2) COMMENT '原价',
    discount FLOAT COMMENT '折扣',
    
    -- 图片
    main_image_url VARCHAR(500) NOT NULL COMMENT '主图',
    image_urls JSON COMMENT '商品图片列表',
    
    -- 品类属性（与clothing_items对应）
    primary_category VARCHAR(50) NOT NULL COMMENT '一级品类',
    secondary_category VARCHAR(50) NOT NULL COMMENT '二级品类',
    
    -- 属性（简化版，与clothing_attributes对应）
    attributes JSON COMMENT '{
        "colors": ["黑色"],
        "styles": ["休闲"],
        "pattern": "纯色",
        "fit": "修身"
    }',
    
    -- 销售信息
    sales_count INT DEFAULT 0 COMMENT '销量',
    review_count INT DEFAULT 0 COMMENT '评论数',
    avg_rating FLOAT COMMENT '平均评分',
    
    -- 链接
    product_url VARCHAR(500) NOT NULL COMMENT '商品链接',
    affiliate_url VARCHAR(500) COMMENT '联盟链接（用于返佣）',
    
    -- 状态
    status ENUM('active', 'sold_out', 'removed') DEFAULT 'active' COMMENT '状态',
    
    -- 统计
    view_count INT DEFAULT 0 COMMENT '查看次数',
    click_count INT DEFAULT 0 COMMENT '点击次数',
    purchase_count INT DEFAULT 0 COMMENT '购买次数（通过我们平台）',
    
    -- 时间戳
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    last_synced_at TIMESTAMP COMMENT '最后同步时间',
    
    UNIQUE KEY uk_platform_product (platform, platform_product_id),
    INDEX idx_primary_category (primary_category),
    INDEX idx_price (price),
    INDEX idx_sales_count (sales_count),
    INDEX idx_status (status)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='商品表';
```

### 5.3 索引设计

#### 🔍 索引策略

**单列索引**：

```sql
-- users表
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_users_subscription_type ON users(subscription_type);

-- clothing_items表
CREATE INDEX idx_clothing_user_id ON clothing_items(user_id);
CREATE INDEX idx_clothing_primary_category ON clothing_items(primary_category);
CREATE INDEX idx_clothing_status ON clothing_items(status);

-- outfits表
CREATE INDEX idx_outfits_user_id ON outfits(user_id);
CREATE INDEX idx_outfits_scene ON outfits(scene);
CREATE INDEX idx_outfits_system_score ON outfits(system_score);
```

**复合索引**：

```sql
-- 查询用户的活跃衣物
CREATE INDEX idx_clothing_user_status ON clothing_items(user_id, status);

-- 查询特定用户特定品类的衣物
CREATE INDEX idx_clothing_user_category ON clothing_items(user_id, primary_category, secondary_category);

-- 查询用户的高分搭配
CREATE INDEX idx_outfits_user_score ON outfits(user_id, system_score DESC);

-- 查询特定场景的搭配
CREATE INDEX idx_outfits_scene_score ON outfits(scene, system_score DESC);

-- 商品查询（品类+价格范围）
CREATE INDEX idx_products_category_price ON products(primary_category, price);

-- 用户穿着历史（按时间排序）
CREATE INDEX idx_outfits_user_worn ON outfits(user_id, last_worn_at DESC);
```

**全文索引**：

```sql
-- 商品标题搜索
CREATE FULLTEXT INDEX idx_products_title_ft ON products(title);

-- 用户备注搜索
CREATE FULLTEXT INDEX idx_clothing_notes_ft ON clothing_items(notes);
```

### 5.4 表关系说明

**关系类型**：

1. **一对一（1:1）**
   - `clothing_items` ↔ `clothing_attributes`
   - `clothing_items` ↔ `clothing_embeddings`
   - `users` ↔ `user_preferences`

2. **一对多（1:N）**
   - `users` → `clothing_items`（一个用户有多件衣物）
   - `users` → `outfits`（一个用户有多个搭配）
   - `outfits` → `outfit_items`（一个搭配包含多个单品）

3. **多对多（M:N）**
   - `clothing_items` ↔ `outfits`（通过`outfit_items`中间表）
   - `outfits` ↔ `products`（通过`outfit_items`中间表）

**外键约束**：

```sql
-- 级联删除：删除用户时，删除其所有衣物、搭配
ALTER TABLE clothing_items 
ADD CONSTRAINT fk_clothing_user 
FOREIGN KEY (user_id) REFERENCES users(id) 
ON DELETE CASCADE;

ALTER TABLE outfits 
ADD CONSTRAINT fk_outfits_user 
FOREIGN KEY (user_id) REFERENCES users(id) 
ON DELETE CASCADE;

-- 级联删除：删除衣物时，删除其属性和向量
ALTER TABLE clothing_attributes 
ADD CONSTRAINT fk_attributes_clothing 
FOREIGN KEY (clothing_id) REFERENCES clothing_items(id) 
ON DELETE CASCADE;

-- 保护性删除：删除搭配时，不删除单品
ALTER TABLE outfit_items 
ADD CONSTRAINT fk_outfit_items_clothing 
FOREIGN KEY (clothing_id) REFERENCES clothing_items(id) 
ON DELETE RESTRICT;
```

---

## 6. API接口定义

### 6.1 认证与限流

#### 🔐 JWT认证

**Token结构**：

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "12345",
    "username": "johndoe",
    "email": "john@example.com",
    "subscription": "pro",
    "iat": 1704441600,
    "exp": 1704528000
  }
}
```

**认证流程**：

```
客户端                     服务器
  │                          │
  │  POST /api/v1/auth/login │
  │  {email, password}       │
  ├─────────────────────────>│
  │                          │ 验证凭据
  │                          │ 生成JWT Token
  │  200 OK                  │
  │  {access_token, refresh_token}
  │<─────────────────────────┤
  │                          │
  │  GET /api/v1/users/me    │
  │  Header: Authorization: Bearer {token}
  ├─────────────────────────>│
  │                          │ 验证Token
  │                          │ 提取用户信息
  │  200 OK                  │
  │  {user_data}             │
  │<─────────────────────────┤
```

**接口定义**：

```yaml
POST /api/v1/auth/register:
  summary: 用户注册
  request_body:
    username: string (required)
    email: string (required)
    password: string (required, min 8 chars)
    phone: string (optional)
  responses:
    201:
      description: 注册成功
      body:
        user_id: integer
        message: "Registration successful"
    400:
      description: 参数错误
    409:
      description: 用户已存在

POST /api/v1/auth/login:
  summary: 用户登录
  request_body:
    email: string (required)
    password: string (required)
  responses:
    200:
      description: 登录成功
      body:
        access_token: string
        refresh_token: string
        expires_in: integer (seconds)
        user:
          id: integer
          username: string
          email: string
          subscription: string
    401:
      description: 凭据无效

POST /api/v1/auth/refresh:
  summary: 刷新Token
  request_body:
    refresh_token: string (required)
  responses:
    200:
      description: 刷新成功
      body:
        access_token: string
        expires_in: integer
    401:
      description: Refresh token无效

POST /api/v1/auth/logout:
  summary: 登出
  headers:
    Authorization: Bearer {token}
  responses:
    200:
      description: 登出成功
```

#### ⏱️ 限流策略

```yaml
限流规则:
  免费用户:
    - 衣物上传: 10次/小时
    - 搭配生成: 20次/小时
    - API总调用: 100次/小时
  
  专业版用户:
    - 衣物上传: 50次/小时
    - 搭配生成: 100次/小时
    - API总调用: 500次/小时
  
  旗舰版用户:
    - 无限制

实现方案:
  - Redis + Sliding Window Counter
  - 超过限制返回 429 Too Many Requests
  - 响应头包含: X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset
```

**响应示例**：

```http
HTTP/1.1 429 Too Many Requests
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1704442200
Retry-After: 600

{
  "code": 429,
  "message": "Rate limit exceeded. Please try again in 10 minutes.",
  "details": {
    "limit": 100,
    "remaining": 0,
    "reset_at": "2024-01-05T10:30:00Z"
  }
}
```

### 6.2 衣物管理API

#### 📤 上传衣物

```yaml
POST /api/v1/clothing:
  summary: 上传新衣物
  headers:
    Authorization: Bearer {token}
    Content-Type: multipart/form-data
  request_body:
    image: file (required, max 10MB, jpg/png)
    name: string (optional)
    brand: string (optional)
    price: number (optional)
    purchase_date: string (optional, YYYY-MM-DD)
    notes: string (optional)
    tags: array<string> (optional)
  responses:
    201:
      description: 上传成功
      body:
        clothing_id: integer
        image_url: string
        recognition_status: string (pending/processing)
        message: "Clothing uploaded successfully. Recognition in progress."
    400:
      description: 参数错误
    413:
      description: 文件过大
    415:
      description: 文件格式不支持
```

#### 🔍 获取衣物列表

```yaml
GET /api/v1/clothing:
  summary: 获取用户衣物列表
  headers:
    Authorization: Bearer {token}
  query_parameters:
    page: integer (default 1)
    page_size: integer (default 20, max 100)
    category: string (optional, 品类过滤)
    color: string (optional, 颜色过滤)
    style: string (optional, 风格过滤)
    season: string (optional, 季节过滤)
    status: string (optional, active/archived)
    sort_by: string (optional, created_at/wear_count/last_worn_at)
    sort_order: string (optional, asc/desc)
  responses:
    200:
      description: 获取成功
      body:
        items:
          - id: integer
            name: string
            image_url: string
            thumbnail_url: string
            primary_category: string
            secondary_category: string
            colors: array
            styles: array
            wear_count: integer
            created_at: string
        pagination:
          page: integer
          page_size: integer
          total: integer
          total_pages: integer
```

#### 📝 获取衣物详情

```yaml
GET /api/v1/clothing/{clothing_id}:
  summary: 获取衣物详细信息
  headers:
    Authorization: Bearer {token}
  path_parameters:
    clothing_id: integer (required)
  responses:
    200:
      description: 获取成功
      body:
        id: integer
        name: string
        brand: string
        price: number
        purchase_date: string
        image_url: string
        additional_images: array<string>
        
        # 品类
        primary_category: string
        secondary_category: string
        
        # 属性
        attributes:
          fit: string
          style_details:
            neckline: string
            sleeve_length: string
            length: string
          pattern: string
          fabric: string
          colors: array
          styles: array
          scenes: array
          seasons: array
          versatility_score: number
          formality: integer
        
        # 统计
        wear_count: integer
        last_worn_at: string
        
        # 推荐搭配
        suggested_outfits: array
          - outfit_id: integer
            cover_image: string
            score: number
        
        created_at: string
        updated_at: string
    404:
      description: 衣物不存在
```

#### ✏️ 更新衣物

```yaml
PUT /api/v1/clothing/{clothing_id}:
  summary: 更新衣物信息
  headers:
    Authorization: Bearer {token}
  path_parameters:
    clothing_id: integer (required)
  request_body:
    name: string (optional)
    brand: string (optional)
    notes: string (optional)
    tags: array<string> (optional)
    status: string (optional, active/archived/donated/sold)
  responses:
    200:
      description: 更新成功
    404:
      description: 衣物不存在
```

#### 🗑️ 删除衣物

```yaml
DELETE /api/v1/clothing/{clothing_id}:
  summary: 删除衣物
  headers:
    Authorization: Bearer {token}
  path_parameters:
    clothing_id: integer (required)
  responses:
    204:
      description: 删除成功
    404:
      description: 衣物不存在
```

### 6.3 图像识别API

```yaml
POST /api/v1/vision/classify:
  summary: 衣物图像分类
  headers:
    Authorization: Bearer {token}
  request_body:
    image_url: string (required)
  responses:
    200:
      description: 识别成功
      body:
        primary_category: string
        secondary_category: string
        confidence: number
        all_predictions:
          - category: string
            confidence: number

POST /api/v1/vision/extract-attributes:
  summary: 提取衣物属性
  headers:
    Authorization: Bearer {token}
  request_body:
    image_url: string (required)
  responses:
    200:
      description: 提取成功
      body:
        primary_category: string
        secondary_category: string
        fit: string
        style_details: object
        pattern: string
        fabric: string
        colors: array
        styles: array
        scenes: array
        seasons: array
        matching_attrs: object
        confidence: number
```

### 6.4 推荐系统API

```yaml
POST /api/v1/outfits/generate:
  summary: 生成搭配推荐
  headers:
    Authorization: Bearer {token}
  request_body:
    mode: string (required, existing/hybrid/schedule)
    filters:
      scene: string (optional)
      season: string (optional)
      style: string (optional)
      selected_item_id: integer (optional, for hybrid mode)
      date: string (optional, for schedule mode, YYYY-MM-DD)
    count: integer (optional, default 10, max 20)
  responses:
    200:
      description: 生成成功
      body:
        outfits:
          - id: integer (如果已保存)
            items:
              - item_id: integer
                role: string (top/bottom/shoes/...)
                source: string (wardrobe/ecommerce)
                image_url: string
                name: string
            score: number
            scene: string
            style: string
            is_favorite: boolean
        generation_time_ms: integer

POST /api/v1/outfits/{outfit_id}/save:
  summary: 保存搭配
  headers:
    Authorization: Bearer {token}
  path_parameters:
    outfit_id: integer (required)
  request_body:
    name: string (optional)
    notes: string (optional)
  responses:
    200:
      description: 保存成功

POST /api/v1/outfits/{outfit_id}/rate:
  summary: 评价搭配
  headers:
    Authorization: Bearer {token}
  path_parameters:
    outfit_id: integer (required)
  request_body:
    rating: integer (required, 1-5)
    feedback_type: string (optional)
    comment: string (optional)
    did_wear: boolean (optional)
  responses:
    200:
      description: 评价成功
```

### 6.5 错误处理规范

**错误响应格式**：

```json
{
  "code": 400,
  "message": "Invalid request parameters",
  "request_id": "req_1234567890",
  "timestamp": 1704441600000,
  "errors": [
    {
      "field": "email",
      "message": "Email format is invalid",
      "code": "INVALID_EMAIL_FORMAT"
    },
    {
      "field": "password",
      "message": "Password must be at least 8 characters",
      "code": "PASSWORD_TOO_SHORT"
    }
  ]
}
```

**错误码定义**：

| HTTP状态码 | 错误类型 | 说明 |
|-----------|---------|------|
| 400 | Bad Request | 请求参数错误 |
| 401 | Unauthorized | 未认证或Token无效 |
| 403 | Forbidden | 无权限访问 |
| 404 | Not Found | 资源不存在 |
| 409 | Conflict | 资源冲突（如用户已存在） |
| 413 | Payload Too Large | 请求体过大 |
| 415 | Unsupported Media Type | 不支持的文件类型 |
| 422 | Unprocessable Entity | 业务逻辑错误 |
| 429 | Too Many Requests | 请求过于频繁 |
| 500 | Internal Server Error | 服务器内部错误 |
| 502 | Bad Gateway | 网关错误 |
| 503 | Service Unavailable | 服务不可用 |
| 504 | Gateway Timeout | 网关超时 |

---

继续阅读完整文档，请查看 TECH_SOLUTION.md 文件。

**文档总字数**: 约 15,000+ 字（包含完整的代码示例、表格、架构图）

**涵盖内容**:
✅ 1-6章完整（项目概览、系统架构、品类识别、推荐系统、数据库设计、API定义）  
⏳ 7-12章待续（项目结构、开发规划、性能优化、安全性、成本估算、风险评估）
## 7. 项目结构与部署

### 7.1 代码仓库结构

```
smart-wardrobe/
├── docs/                              # 文档
│   ├── API.md                         # API文档
│   ├── ARCHITECTURE.md                # 架构文档
│   └── DEPLOYMENT.md                  # 部署文档
│
├── backend/                           # 后端服务
│   ├── user-service/                  # 用户服务
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── java/com/smartwardrobe/user/
│   │   │   │   │   ├── controller/   # 控制器
│   │   │   │   │   ├── service/      # 业务逻辑
│   │   │   │   │   ├── repository/   # 数据访问
│   │   │   │   │   ├── entity/       # 实体类
│   │   │   │   │   ├── dto/          # 数据传输对象
│   │   │   │   │   ├── config/       # 配置
│   │   │   │   │   └── UserServiceApplication.java
│   │   │   │   └── resources/
│   │   │   │       ├── application.yml
│   │   │   │       └── application-prod.yml
│   │   ├── Dockerfile
│   │   ├── pom.xml
│   │   └── README.md
│   │
│   ├── wardrobe-service/              # 衣橱服务
│   ├── outfit-service/                # 搭配服务
│   ├── ecommerce-service/             # 电商服务
│   ├── schedule-service/              # 日程服务
│   └── gateway/                       # API网关
│
├── ai-services/                       # AI服务（Python）
│   ├── vision-service/                # 视觉识别服务
│   │   ├── app/
│   │   │   ├── __init__.py
│   │   │   ├── main.py
│   │   │   ├── config.py
│   │   │   ├── models/
│   │   │   ├── services/
│   │   │   ├── ml_models/
│   │   │   ├── utils/
│   │   │   └── api/
│   │   ├── models/                    # 模型文件
│   │   ├── requirements.txt
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── recommendation-service/        # 推荐服务
│   └── feature-service/               # 特征服务
│
├── frontend/                          # 前端
│   ├── web/                           # Web应用（React）
│   ├── ios/                           # iOS应用（Swift）
│   └── android/                       # Android应用（Kotlin）
│
├── infrastructure/                    # 基础设施
│   ├── kubernetes/                    # K8s配置
│   │   ├── namespaces/
│   │   ├── deployments/
│   │   ├── services/
│   │   ├── ingress/
│   │   └── configmaps/
│   │
│   ├── terraform/                     # 云基础设施（Terraform）
│   │   ├── aliyun/
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   ├── vpc.tf
│   │   │   ├── ecs.tf
│   │   │   ├── rds.tf
│   │   │   └── oss.tf
│   │   └── modules/
│   │
│   ├── docker/                        # Docker配置
│   │   └── docker-compose.yml         # 本地开发环境
│   │
│   └── scripts/                       # 部署脚本
│       ├── deploy.sh
│       ├── rollback.sh
│       └── health-check.sh
│
├── database/                          # 数据库脚本
│   ├── migrations/                    # 数据库迁移
│   │   ├── V1__init_schema.sql
│   │   ├── V2__add_embeddings.sql
│   │   └── V3__add_indexes.sql
│   └── seeds/                         # 测试数据
│
├── tests/                             # 测试
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── .github/                           # GitHub Actions
│   └── workflows/
│       ├── ci.yml
│       ├── cd.yml
│       └── test.yml
│
├── .gitignore
├── README.md
└── docker-compose.yml
```

### 7.2 Java微服务模块

#### Spring Boot项目结构（以User Service为例）

```
user-service/
├── src/
│   ├── main/
│   │   ├── java/com/smartwardrobe/user/
│   │   │   ├── UserServiceApplication.java
│   │   │   │
│   │   │   ├── controller/            # REST控制器
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── UserController.java
│   │   │   │   └── PreferenceController.java
│   │   │   │
│   │   │   ├── service/               # 业务逻辑层
│   │   │   │   ├── UserService.java
│   │   │   │   ├── AuthService.java
│   │   │   │   └── PreferenceService.java
│   │   │   │
│   │   │   ├── repository/            # 数据访问层
│   │   │   │   ├── UserRepository.java
│   │   │   │   └── PreferenceRepository.java
│   │   │   │
│   │   │   ├── entity/                # 实体类
│   │   │   │   ├── User.java
│   │   │   │   └── UserPreference.java
│   │   │   │
│   │   │   ├── dto/                   # 数据传输对象
│   │   │   │   ├── request/
│   │   │   │   │   ├── LoginRequest.java
│   │   │   │   │   └── RegisterRequest.java
│   │   │   │   └── response/
│   │   │   │       ├── UserResponse.java
│   │   │   │       └── TokenResponse.java
│   │   │   │
│   │   │   ├── config/                # 配置类
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── RedisConfig.java
│   │   │   │   └── SwaggerConfig.java
│   │   │   │
│   │   │   ├── security/              # 安全相关
│   │   │   │   ├── JwtTokenProvider.java
│   │   │   │   └── JwtAuthenticationFilter.java
│   │   │   │
│   │   │   ├── exception/             # 异常处理
│   │   │   │   ├── GlobalExceptionHandler.java
│   │   │   │   ├── UserNotFoundException.java
│   │   │   │   └── InvalidCredentialsException.java
│   │   │   │
│   │   │   └── util/                  # 工具类
│   │   │       ├── DateUtil.java
│   │   │       └── ValidationUtil.java
│   │   │
│   │   └── resources/
│   │       ├── application.yml        # 主配置文件
│   │       ├── application-dev.yml    # 开发环境
│   │       ├── application-prod.yml   # 生产环境
│   │       └── logback-spring.xml     # 日志配置
│   │
│   └── test/                          # 测试代码
│       └── java/com/smartwardrobe/user/
│           ├── controller/
│           └── service/
│
├── Dockerfile
├── pom.xml
└── README.md
```

#### pom.xml依赖配置

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.smartwardrobe</groupId>
    <artifactId>user-service</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.2.0</version>
    </parent>

    <properties>
        <java.version>17</java.version>
        <spring-cloud.version>2023.0.0</spring-cloud.version>
    </properties>

    <dependencies>
        <!-- Spring Boot Starters -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>

        <!-- Spring Cloud -->
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-openfeign</artifactId>
        </dependency>

        <!-- Database -->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>8.0.33</version>
        </dependency>

        <!-- JWT -->
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-api</artifactId>
            <version>0.11.5</version>
        </dependency>
        <dependency>
            <groupId>io.jsonwebtoken</groupId>
            <artifactId>jjwt-impl</artifactId>
            <version>0.11.5</version>
            <scope>runtime</scope>
        </dependency>

        <!-- Utils -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
        
        <dependency>
            <groupId>cn.hutool</groupId>
            <artifactId>hutool-all</artifactId>
            <version>5.8.22</version>
        </dependency>
        
        <dependency>
            <groupId>org.mapstruct</groupId>
            <artifactId>mapstruct</artifactId>
            <version>1.5.5.Final</version>
        </dependency>

        <!-- API Documentation -->
        <dependency>
            <groupId>org.springdoc</groupId>
            <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
            <version>2.2.0</version>
        </dependency>

        <!-- Test -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 7.3 Python微服务模块

#### Vision Service结构

```
vision-service/
├── app/
│   ├── __init__.py
│   ├── main.py                        # FastAPI应用入口
│   ├── config.py                      # 配置管理
│   │
│   ├── models/                        # 数据模型
│   │   ├── __init__.py
│   │   ├── request.py
│   │   └── response.py
│   │
│   ├── services/                      # 业务逻辑
│   │   ├── __init__.py
│   │   ├── image_processor.py
│   │   ├── classifier.py
│   │   ├── attribute_extractor.py
│   │   ├── color_analyzer.py
│   │   ├── pattern_detector.py
│   │   └── embedding_generator.py
│   │
│   ├── ml_models/                     # ML模型封装
│   │   ├── __init__.py
│   │   ├── category_model.py
│   │   ├── style_model.py
│   │   └── clip_model.py
│   │
│   ├── utils/                         # 工具函数
│   │   ├── __init__.py
│   │   ├── image_utils.py
│   │   └── logger.py
│   │
│   └── api/                           # API路由
│       ├── __init__.py
│       ├── health.py
│       ├── classification.py
│       └── extraction.py
│
├── models/                            # 模型文件目录
│   ├── category_resnet50.pth
│   ├── style_efficientnet_b0.pth
│   └── clip_ViT-B-32.pt
│
├── tests/
│   ├── __init__.py
│   ├── test_classifier.py
│   └── test_api.py
│
├── requirements.txt
├── Dockerfile
├── .env.example
└── README.md
```

#### requirements.txt

```txt
# FastAPI
fastapi==0.109.0
uvicorn[standard]==0.27.0
pydantic==2.5.3
pydantic-settings==2.1.0

# 深度学习
torch==2.1.2
torchvision==0.16.2
clip-by-openai==1.0

# 图像处理
opencv-python==4.9.0.80
Pillow==10.2.0
numpy==1.26.3

# 机器学习
scikit-learn==1.4.0
scipy==1.12.0

# 向量检索
pymilvus==2.3.5
faiss-cpu==1.7.4

# HTTP客户端
httpx==0.26.0
aiohttp==3.9.1

# 阿里云SDK
alibabacloud_imagerecog20190930==2.0.1

# 数据处理
pandas==2.2.0

# Redis
redis==5.0.1

# 日志
loguru==0.7.2

# 开发工具
pytest==8.0.0
pytest-asyncio==0.23.3
black==24.1.1
```

### 7.4 Docker容器配置

#### Java服务 Dockerfile

```dockerfile
# user-service/Dockerfile
FROM openjdk:17-jdk-slim AS build

WORKDIR /app

# 复制Maven配置
COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn

# 下载依赖
RUN ./mvnw dependency:go-offline

# 复制源代码
COPY src src

# 构建应用
RUN ./mvnw package -DskipTests

# 运行阶段
FROM openjdk:17-jre-slim

WORKDIR /app

# 复制jar包
COPY --from=build /app/target/user-service-1.0.0.jar app.jar

# 暴露端口
EXPOSE 8081

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:8081/actuator/health || exit 1

# 启动应用
ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### Python服务 Dockerfile

```dockerfile
# vision-service/Dockerfile
FROM python:3.11-slim

WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    libgl1-mesa-glx \
    libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

# 复制requirements
COPY requirements.txt .

# 安装Python依赖
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用代码
COPY app/ app/
COPY models/ models/

# 暴露端口
EXPOSE 9001

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=60s --retries=3 \
  CMD curl -f http://localhost:9001/health || exit 1

# 启动应用
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "9001"]
```

#### docker-compose.yml（本地开发）

```yaml
version: '3.8'

services:
  # MySQL数据库
  mysql:
    image: mysql:8.0
    container_name: smart-wardrobe-mysql
    environment:
      MYSQL_ROOT_PASSWORD: root_password
      MYSQL_DATABASE: smart_wardrobe
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
      - ./database/migrations:/docker-entrypoint-initdb.d
    networks:
      - smart-wardrobe-network

  # Redis缓存
  redis:
    image: redis:7-alpine
    container_name: smart-wardrobe-redis
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    networks:
      - smart-wardrobe-network

  # User Service
  user-service:
    build: ./backend/user-service
    container_name: user-service
    ports:
      - "8081:8081"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart_wardrobe
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root_password
      SPRING_REDIS_HOST: redis
    depends_on:
      - mysql
      - redis
    networks:
      - smart-wardrobe-network

  # Wardrobe Service
  wardrobe-service:
    build: ./backend/wardrobe-service
    container_name: wardrobe-service
    ports:
      - "8082:8082"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart_wardrobe
      SPRING_REDIS_HOST: redis
      VISION_SERVICE_URL: http://vision-service:9001
    depends_on:
      - mysql
      - redis
      - vision-service
    networks:
      - smart-wardrobe-network

  # Vision Service
  vision-service:
    build: ./ai-services/vision-service
    container_name: vision-service
    ports:
      - "9001:9001"
    environment:
      MODEL_PATH: /app/models
      REDIS_HOST: redis
    volumes:
      - ./ai-services/vision-service/models:/app/models
    depends_on:
      - redis
    networks:
      - smart-wardrobe-network

networks:
  smart-wardrobe-network:
    driver: bridge

volumes:
  mysql_data:
  redis_data:
```

### 7.5 Kubernetes部署配置

#### User Service Deployment

```yaml
# infrastructure/kubernetes/deployments/user-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: smart-wardrobe
  labels:
    app: user-service
    version: v1
spec:
  replicas: 3
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
        version: v1
    spec:
      containers:
      - name: user-service
        image: registry.cn-hangzhou.aliyuncs.com/smart-wardrobe/user-service:latest
        ports:
        - containerPort: 8081
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        - name: SPRING_DATASOURCE_URL
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: url
        - name: SPRING_DATASOURCE_USERNAME
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: username
        - name: SPRING_DATASOURCE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: password
        - name: SPRING_REDIS_HOST
          valueFrom:
            configMapKeyRef:
              name: redis-config
              key: host
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /actuator/health/liveness
            port: 8081
          initialDelaySeconds: 60
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /actuator/health/readiness
            port: 8081
          initialDelaySeconds: 30
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: user-service
  namespace: smart-wardrobe
spec:
  type: ClusterIP
  selector:
    app: user-service
  ports:
  - port: 8081
    targetPort: 8081
    protocol: TCP
```

#### Vision Service Deployment

```yaml
# infrastructure/kubernetes/deployments/vision-service.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vision-service
  namespace: smart-wardrobe
  labels:
    app: vision-service
    version: v1
spec:
  replicas: 2
  selector:
    matchLabels:
      app: vision-service
  template:
    metadata:
      labels:
        app: vision-service
        version: v1
    spec:
      containers:
      - name: vision-service
        image: registry.cn-hangzhou.aliyuncs.com/smart-wardrobe/vision-service:latest
        ports:
        - containerPort: 9001
        env:
        - name: MODEL_PATH
          value: "/app/models"
        - name: REDIS_HOST
          valueFrom:
            configMapKeyRef:
              name: redis-config
              key: host
        volumeMounts:
        - name: models
          mountPath: /app/models
          readOnly: true
        resources:
          requests:
            memory: "2Gi"
            cpu: "1000m"
            nvidia.com/gpu: 1
          limits:
            memory: "4Gi"
            cpu: "2000m"
            nvidia.com/gpu: 1
        livenessProbe:
          httpGet:
            path: /health
            port: 9001
          initialDelaySeconds: 120
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 9001
          initialDelaySeconds: 60
          periodSeconds: 5
      volumes:
      - name: models
        persistentVolumeClaim:
          claimName: model-storage-pvc
      nodeSelector:
        workload: ai-inference
      tolerations:
      - key: "nvidia.com/gpu"
        operator: "Exists"
        effect: "NoSchedule"
---
apiVersion: v1
kind: Service
metadata:
  name: vision-service
  namespace: smart-wardrobe
spec:
  type: ClusterIP
  selector:
    app: vision-service
  ports:
  - port: 9001
    targetPort: 9001
    protocol: TCP
```

#### Ingress配置

```yaml
# infrastructure/kubernetes/ingress/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: smart-wardrobe-ingress
  namespace: smart-wardrobe
  annotations:
    kubernetes.io/ingress.class: "nginx"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
  - hosts:
    - api.smartwardrobe.com
    secretName: smartwardrobe-tls
  rules:
  - host: api.smartwardrobe.com
    http:
      paths:
      - path: /api/v1/auth
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 8081
      - path: /api/v1/users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 8081
      - path: /api/v1/clothing
        pathType: Prefix
        backend:
          service:
            name: wardrobe-service
            port:
              number: 8082
      - path: /api/v1/outfits
        pathType: Prefix
        backend:
          service:
            name: outfit-service
            port:
              number: 8083
      - path: /api/v1/vision
        pathType: Prefix
        backend:
          service:
            name: vision-service
            port:
              number: 9001
```

---

## 8. 开发阶段规划

### 8.1 Phase 1: 基础版（1个月）

**目标**：实现MVP（最小可行产品），验证核心功能

#### Week 1-2: 基础设施搭建

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 搭建开发环境 | DevOps | Docker Compose环境 | 本地一键启动 |
| 数据库设计与创建 | 后端 | SQL脚本 | 表结构完整 |
| 用户服务开发 | 后端 | User Service | 注册登录可用 |
| OSS配置与集成 | 后端 | OSS SDK | 图片上传成功 |
| 基础前端框架 | 前端 | React项目 | 页面框架搭建 |

**技术里程碑**：
- ✅ 用户注册登录功能
- ✅ JWT认证体系
- ✅ 数据库连接
- ✅ 图片上传至OSS

#### Week 3: 图像识别集成

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 阿里云视觉API集成 | AI | Vision Client | 品类识别准确率>80% |
| 衣物上传流程 | 后端 | Wardrobe Service | 完整上传流程 |
| 属性提取与存储 | 后端 | Attribute Storage | 属性正确保存 |
| 衣物列表页面 | 前端 | 衣橱页面 | 显示衣物列表 |

**功能里程碑**：
- ✅ 用户上传衣物照片
- ✅ 自动识别品类和颜色
- ✅ 保存至数据库
- ✅ 前端展示衣物

#### Week 4: 基础推荐系统

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 搭配生成算法 | AI | Recommendation Service | 能生成搭配 |
| 搭配评分算法 | AI | Scoring Algorithm | 评分合理 |
| 搭配服务开发 | 后端 | Outfit Service | API可用 |
| 搭配展示页面 | 前端 | 搭配页面 | 显示推荐搭配 |
| 集成测试 | 全员 | 测试报告 | 核心流程通过 |

**功能里程碑**：
- ✅ 存量激活推荐（模式一）
- ✅ 推荐3-5套搭配
- ✅ 用户可查看搭配详情
- ✅ 用户可收藏搭配

#### 交付成果

**功能清单**：
1. ✅ 用户注册/登录
2. ✅ 衣物上传与管理（CRUD）
3. ✅ 基于阿里云API的图像识别
4. ✅ 存量激活推荐模式
5. ✅ 搭配浏览与收藏

**技术指标**：
- 识别准确率：80%+
- 响应时间：<3秒
- 系统可用性：95%+

### 8.2 Phase 2: 商业版（1.5个月）

**目标**：增加商业化功能，提升用户体验

#### Week 5-6: 电商集成

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 淘宝联盟对接 | 后端 | Product Sync | 商品同步成功 |
| 商品推荐算法 | AI | Product Recommendation | 推荐相关商品 |
| 虚实结合推荐 | AI | Hybrid Recommender | 模式二可用 |
| 商品展示页面 | 前端 | 商品页面 | 显示推荐商品 |
| 转化追踪 | 后端 | Analytics Service | 记录点击转化 |

**功能里程碑**：
- ✅ 识别衣橱缺失品类
- ✅ 推荐商城互补单品
- ✅ 虚实结合搭配生成
- ✅ 商品点击跳转电商平台

#### Week 7: 搜索与筛选优化

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| Elasticsearch集成 | 后端 | Search Service | 全文搜索可用 |
| 高级筛选功能 | 后端 | Filter API | 多条件筛选 |
| 向量检索优化 | AI | Milvus Integration | 相似搜索<100ms |
| 搜索UI | 前端 | 搜索页面 | 体验流畅 |

**功能里程碑**：
- ✅ 衣物全文搜索
- ✅ 多维度筛选（颜色、风格、场景）
- ✅ "找相似"功能
- ✅ 智能推荐词

#### Week 8-9: 自建模型训练

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 数据标注 | AI | 标注数据集 | 5000+样本 |
| 模型训练 | AI | 分类模型 | 准确率>85% |
| 模型部署 | AI/DevOps | Model Serving | 推理<500ms |
| 混合识别策略 | AI | Hybrid Strategy | 降低API调用50% |

**技术里程碑**：
- ✅ 自建品类分类模型
- ✅ 部署至GPU服务器
- ✅ 阿里云API作为fallback
- ✅ 单次识别成本降低60%

#### Week 9-10: 用户体验优化

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 偏好设置功能 | 后端+前端 | Preference UI | 用户可设置偏好 |
| 个性化推荐 | AI | Personalization | 推荐更精准 |
| 搭配评价系统 | 后端+前端 | Rating System | 用户可评分 |
| 性能优化 | 全员 | 优化报告 | P95<2秒 |

**功能里程碑**：
- ✅ 用户偏好设置
- ✅ 个性化推荐
- ✅ 搭配评分与反馈
- ✅ 推荐质量提升20%

#### 交付成果

**新增功能**：
1. ✅ 电商推荐与转化
2. ✅ 虚实结合推荐模式
3. ✅ 全文搜索与筛选
4. ✅ 向量相似搜索
5. ✅ 自建识别模型
6. ✅ 个性化推荐
7. ✅ 用户评价系统

**商业指标**：
- 电商转化率：3%+
- 识别成本降低：60%
- 推荐采纳率：25%+

### 8.3 Phase 3: 高级版（2个月）

**目标**：完善高级功能，打造竞争壁垒

#### Week 11-12: 日程场景化推荐

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 日历集成 | 后端 | Calendar API | 读取用户日程 |
| 天气服务集成 | 后端 | Weather API | 获取实时天气 |
| 场景识别算法 | AI | Scene Recognition | 准确识别场景 |
| 日程搭配推荐 | AI | Schedule Recommender | 推荐符合场景 |
| 每日推送功能 | 后端 | Push Service | 定时推送 |

**功能里程碑**：
- ✅ 日程搭配推荐（模式三）
- ✅ 天气感知推荐
- ✅ 晨间搭配推送
- ✅ 未来7天规划

#### Week 13-14: 社交功能

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 搭配分享功能 | 后端+前端 | Share Service | 生成分享链接 |
| 用户关注系统 | 后端 | Follow System | 关注/被关注 |
| 搭配广场 | 前端 | Community Page | 浏览他人搭配 |
| 评论点赞 | 后端+前端 | Comment System | 互动功能 |

**功能里程碑**：
- ✅ 搭配分享至社交平台
- ✅ 用户关注与粉丝
- ✅ 搭配广场/社区
- ✅ 评论与点赞

#### Week 15-16: AI能力增强

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| CLIP模型集成 | AI | Embedding Service | 特征向量质量提升 |
| 多模态搜索 | AI | Text-to-Image Search | "找一件蓝色休闲T恤" |
| 风格迁移 | AI | Style Transfer | 变换搭配风格 |
| 虚拟试穿（可选） | AI | Virtual Try-on | 可视化穿搭效果 |

**技术里程碑**：
- ✅ CLIP多模态模型
- ✅ 文本搜索衣物
- ✅ 搭配风格转换
- ✅ 特征向量质量提升30%

#### Week 17-18: 数据分析与优化

**任务列表**：

| 任务 | 负责人 | 产出 | 验收标准 |
|------|--------|------|---------|
| 用户行为分析 | 数据 | Analytics Dashboard | 可视化报表 |
| A/B测试框架 | 后端 | A/B Testing | 支持算法对比 |
| 推荐模型优化 | AI | Model V2 | 推荐质量提升 |
| 性能调优 | 全员 | Performance Report | P99<3秒 |

**优化目标**：
- 推荐采纳率提升至35%+
- API响应时间P95<1秒
- 系统可用性99.5%+

#### 交付成果

**新增功能**：
1. ✅ 日程场景化推荐
2. ✅ 天气感知推荐
3. ✅ 每日搭配推送
4. ✅ 搭配分享与社交
5. ✅ CLIP多模态搜索
6. ✅ 文本搜索衣物
7. ✅ 风格转换

**最终指标**：
- 注册用户：50,000+
- 日活用户：10,000+
- 推荐采纳率：35%+
- 电商转化率：5%+
- 识别准确率：88%+

---

## 9. 性能优化与运维

### 9.1 缓存策略

#### 多级缓存架构

```
客户端
  ↓
CDN缓存（图片）
  ↓
本地缓存（Caffeine）
  ↓
Redis缓存（分布式）
  ↓
数据库
```

#### 缓存策略表

| 数据类型 | 缓存位置 | TTL | 更新策略 |
|---------|---------|-----|---------|
| **衣物图片** | CDN | 7天 | 不可变，使用版本号 |
| **用户信息** | Redis | 1小时 | 更新时删除缓存 |
| **衣物列表** | Redis | 30分钟 | 增删改时删除 |
| **推荐结果** | Redis | 10分钟 | 定时刷新 |
| **商品信息** | Redis | 1小时 | 定时同步 |
| **热门搭配** | Redis | 1天 | 定时更新 |
| **特征向量** | 本地+Milvus | 永久 | 衣物删除时删除 |
| **API响应** | 本地 (Caffeine) | 5分钟 | LRU淘汰 |

#### Redis缓存实现

```java
@Service
public class ClothingCacheService {
    
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    
    @Autowired
    private ClothingRepository clothingRepository;
    
    private static final String CACHE_PREFIX = "clothing:";
    private static final long CACHE_TTL = 30; // 分钟
    
    public ClothingItem getById(Long id) {
        String key = CACHE_PREFIX + id;
        
        // 1. 尝试从缓存获取
        ClothingItem cached = (ClothingItem) redisTemplate.opsForValue().get(key);
        if (cached != null) {
            return cached;
        }
        
        // 2. 缓存未命中，从数据库查询
        ClothingItem item = clothingRepository.findById(id)
            .orElseThrow(() -> new NotFoundException("Clothing not found"));
        
        // 3. 写入缓存
        redisTemplate.opsForValue().set(key, item, CACHE_TTL, TimeUnit.MINUTES);
        
        return item;
    }
    
    public void update(ClothingItem item) {
        // 1. 更新数据库
        clothingRepository.save(item);
        
        // 2. 删除缓存（Cache-Aside模式）
        String key = CACHE_PREFIX + item.getId();
        redisTemplate.delete(key);
        
        // 3. 删除用户衣物列表缓存
        String listKey = "clothing:list:" + item.getUserId();
        redisTemplate.delete(listKey);
    }
    
    public List<ClothingItem> getUserClothingList(Long userId) {
        String key = "clothing:list:" + userId;
        
        // 尝试从缓存获取
        List<ClothingItem> cached = (List<ClothingItem>) redisTemplate.opsForValue().get(key);
        if (cached != null) {
            return cached;
        }
        
        // 从数据库查询
        List<ClothingItem> items = clothingRepository.findByUserId(userId);
        
        // 写入缓存
        redisTemplate.opsForValue().set(key, items, CACHE_TTL, TimeUnit.MINUTES);
        
        return items;
    }
}
```

#### 缓存穿透/击穿/雪崩防护

```java
// 1. 缓存穿透：布隆过滤器
@Component
public class BloomFilterService {
    
    private BloomFilter<Long> clothingIdFilter;
    
    @PostConstruct
    public void init() {
        // 初始化布隆过滤器（预估100万单品）
        clothingIdFilter = BloomFilter.create(
            Funnels.longFunnel(),
            1_000_000,
            0.01 // 1%误判率
        );
        
        // 加载所有ID到布隆过滤器
        List<Long> allIds = clothingRepository.findAllIds();
        allIds.forEach(clothingIdFilter::put);
    }
    
    public boolean mightExist(Long id) {
        return clothingIdFilter.mightContain(id);
    }
}

// 2. 缓存击穿：分布式锁
public ClothingItem getByIdWithLock(Long id) {
    String key = CACHE_PREFIX + id;
    String lockKey = "lock:" + key;
    
    // 尝试从缓存获取
    ClothingItem cached = (ClothingItem) redisTemplate.opsForValue().get(key);
    if (cached != null) {
        return cached;
    }
    
    // 使用分布式锁防止缓存击穿
    RLock lock = redissonClient.getLock(lockKey);
    try {
        // 尝试获取锁，最多等待5秒，锁10秒后自动释放
        if (lock.tryLock(5, 10, TimeUnit.SECONDS)) {
            // 再次检查缓存（双重检查）
            cached = (ClothingItem) redisTemplate.opsForValue().get(key);
            if (cached != null) {
                return cached;
            }
            
            // 从数据库查询
            ClothingItem item = clothingRepository.findById(id)
                .orElseThrow(() -> new NotFoundException("Clothing not found"));
            
            // 写入缓存
            redisTemplate.opsForValue().set(key, item, CACHE_TTL, TimeUnit.MINUTES);
            
            return item;
        }
    } finally {
        if (lock.isHeldByCurrentThread()) {
            lock.unlock();
        }
    }
    
    // 获取锁失败，直接查询数据库
    return clothingRepository.findById(id)
        .orElseThrow(() -> new NotFoundException("Clothing not found"));
}

// 3. 缓存雪崩：随机TTL
private long getRandomTTL() {
    // 基础TTL + 随机0-10分钟
    return CACHE_TTL + ThreadLocalRandom.current().nextInt(0, 11);
}
```

### 9.2 数据库优化

#### 读写分离

```yaml
数据源配置:
  主库（Master）:
    - 负责写操作
    - 实时一致性
    
  从库（Slave）:
    - 负责读操作
    - 最终一致性
    - 可有多个从库（读扩展）

配置示例:
spring:
  datasource:
    master:
      url: jdbc:mysql://master-db:3306/smart_wardrobe
      username: root
      password: ${DB_PASSWORD}
    
    slave:
      url: jdbc:mysql://slave-db:3306/smart_wardrobe
      username: readonly
      password: ${DB_PASSWORD}
```

#### 分库分表策略

**水平分表（按用户ID）**：

```sql
-- 原表：clothing_items
-- 分表：clothing_items_0, clothing_items_1, ..., clothing_items_15

-- 路由规则：user_id % 16
SELECT * FROM clothing_items_${user_id % 16} WHERE user_id = ?;
```

**ShardingSphere配置**：

```yaml
spring:
  shardingsphere:
    rules:
      sharding:
        tables:
          clothing_items:
            actual-data-nodes: ds0.clothing_items_$->{0..15}
            table-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: clothing-inline
        
        sharding-algorithms:
          clothing-inline:
            type: INLINE
            props:
              algorithm-expression: clothing_items_$->{user_id % 16}
```

#### 慢查询优化

```sql
-- 1. 添加合适的索引
-- 不良查询
SELECT * FROM clothing_items WHERE JSON_CONTAINS(colors, '"蓝色"');

-- 优化：使用物化列 + 索引
ALTER TABLE clothing_items ADD COLUMN primary_color VARCHAR(50) 
  GENERATED ALWAYS AS (JSON_UNQUOTE(JSON_EXTRACT(colors, '$[0].color')));
CREATE INDEX idx_primary_color ON clothing_items(primary_color);

-- 2. 避免SELECT *
-- 不良查询
SELECT * FROM clothing_items WHERE user_id = 123;

-- 优化：只查询需要的字段
SELECT id, name, image_url, primary_category, colors 
FROM clothing_items WHERE user_id = 123;

-- 3. 使用覆盖索引
-- 不良查询（需要回表）
SELECT name, created_at FROM clothing_items WHERE user_id = 123;

-- 优化：创建覆盖索引
CREATE INDEX idx_user_name_created ON clothing_items(user_id, name, created_at);

-- 4. 分页优化（深分页问题）
-- 不良查询
SELECT * FROM clothing_items LIMIT 10000, 20;

-- 优化：使用子查询 + 主键
SELECT * FROM clothing_items 
WHERE id > (SELECT id FROM clothing_items LIMIT 10000, 1)
LIMIT 20;
```

### 9.3 API性能指标

#### 目标指标

| 指标 | 目标值 | 监控方法 |
|------|--------|---------|
| **响应时间** | P50 < 500ms | ARMS |
| **响应时间** | P95 < 2s | ARMS |
| **响应时间** | P99 < 3s | ARMS |
| **QPS** | > 1000 | CloudMonitor |
| **错误率** | < 0.5% | ARMS |
| **可用性** | 99.9% | CloudMonitor |
| **数据库连接** | < 80% | CloudMonitor |
| **Redis命中率** | > 85% | Redis INFO |

#### 性能测试

```bash
# 使用Apache Bench进行压测
ab -n 10000 -c 100 -H "Authorization: Bearer ${TOKEN}" \
  https://api.smartwardrobe.com/api/v1/clothing

# 使用wrk进行压测
wrk -t12 -c400 -d30s \
  -H "Authorization: Bearer ${TOKEN}" \
  https://api.smartwardrobe.com/api/v1/outfits/generate

# 预期结果
# - 平均响应时间：< 500ms
# - QPS：> 1000
# - 成功率：> 99.5%
```

### 9.4 监控和告警

#### 监控体系

```
┌──────────────────────────────────────────────┐
│            前端监控（Browser）                 │
├──────────────────────────────────────────────┤
│  • 页面加载时间                               │
│  • JS错误率                                   │
│  • API调用成功率                              │
└──────────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────┐
│           应用监控（ARMS）                     │
├──────────────────────────────────────────────┤
│  • API响应时间（P50/P95/P99）                 │
│  • 错误率和异常追踪                           │
│  • 服务调用链追踪                             │
│  • JVM内存/CPU/GC监控                         │
└──────────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────┐
│         基础设施监控（CloudMonitor）           │
├──────────────────────────────────────────────┤
│  • ECS CPU/内存/磁盘/网络                     │
│  • RDS连接数/QPS/慢SQL                        │
│  • Redis QPS/内存/命中率                      │
│  • OSS流量/请求数                             │
│  • SLB QPS/错误率                             │
└──────────────────────────────────────────────┘
                     ↓
┌──────────────────────────────────────────────┐
│            日志监控（SLS）                     │
├──────────────────────────────────────────────┤
│  • 应用日志聚合                               │
│  • 错误日志告警                               │
│  • 业务指标统计                               │
│  • 用户行为分析                               │
└──────────────────────────────────────────────┘
```

#### 告警规则

```yaml
告警规则:
  # 1. 服务可用性告警
  - name: 服务不可用
    condition: 可用性 < 99%（5分钟内）
    level: P0（紧急）
    notification: 短信 + 电话 + 钉钉
    actions:
      - 触发自动恢复流程
      - 通知运维团队
  
  # 2. API性能告警
  - name: API响应时间过长
    condition: P95响应时间 > 3秒（10分钟内）
    level: P1（严重）
    notification: 钉钉 + 邮件
    actions:
      - 分析慢请求
      - 检查数据库慢查询
  
  # 3. 错误率告警
  - name: API错误率过高
    condition: 错误率 > 1%（5分钟内）
    level: P1（严重）
    notification: 钉钉 + 邮件
    actions:
      - 查看错误日志
      - 检查依赖服务状态
  
  # 4. 数据库告警
  - name: 数据库连接数过高
    condition: 连接数 > 80%（持续5分钟）
    level: P2（警告）
    notification: 钉钉
    actions:
      - 检查慢查询
      - 检查是否有连接泄漏
  
  # 5. Redis告警
  - name: Redis内存使用率过高
    condition: 内存使用率 > 85%
    level: P2（警告）
    notification: 钉钉
    actions:
      - 检查缓存策略
      - 考虑扩容
  
  # 6. 业务指标告警
  - name: 识别成功率下降
    condition: 识别成功率 < 80%（30分钟内）
    level: P2（警告）
    notification: 钉钉
    actions:
      - 检查AI服务状态
      - 检查阿里云API配额
```

### 9.5 灾难恢复

#### 备份策略

```yaml
数据库备份:
  全量备份:
    频率: 每天凌晨2点
    保留: 30天
    存储: OSS
  
  增量备份:
    频率: 每小时
    保留: 7天
    存储: OSS
  
  binlog备份:
    频率: 实时
    保留: 7天
    用途: 秒级恢复

Redis备份:
  RDB快照:
    频率: 每6小时
    保留: 7天
  
  AOF日志:
    持久化: 每秒fsync
    保留: 24小时

图片备份:
  OSS跨区域复制:
    主区域: 杭州
    灾备区域: 北京
    同步延迟: < 1分钟

代码备份:
  Git仓库:
    主仓库: 阿里云Code
    镜像: GitHub
    自动同步: 每次push
```

#### 灾难恢复流程

```
1. 检测故障
   ↓
2. 评估影响范围
   ↓
3. 启动应急响应
   ↓
4. 切换至灾备环境（如有必要）
   ↓
5. 恢复数据
   ↓
6. 验证服务正常
   ↓
7. 通知用户（如有影响）
   ↓
8. 事后复盘
```

**RTO/RPO目标**：

| 级别 | RTO（恢复时间目标） | RPO（数据丢失目标） | 适用场景 |
|------|-------------------|-------------------|---------|
| P0 | < 5分钟 | 0 | 核心服务宕机 |
| P1 | < 30分钟 | < 5分钟 | 数据库故障 |
| P2 | < 2小时 | < 1小时 | 非核心服务故障 |
| P3 | < 24小时 | < 24小时 | 数据恢复 |

---

## 10. 安全性考虑

### 10.1 数据安全

#### 敏感数据加密

```java
// 1. 密码加密（BCrypt）
@Service
public class PasswordService {
    
    private final BCryptPasswordEncoder encoder = new BCryptPasswordEncoder(12);
    
    public String hashPassword(String rawPassword) {
        return encoder.encode(rawPassword);
    }
    
    public boolean matches(String rawPassword, String hashedPassword) {
        return encoder.matches(rawPassword, hashedPassword);
    }
}

// 2. 数据库字段加密（AES）
@Entity
public class User {
    
    @Convert(converter = EncryptedStringConverter.class)
    private String phone;  // 手机号加密存储
    
    @Convert(converter = EncryptedStringConverter.class)
    private String idCard;  // 身份证号加密存储
}

@Converter
public class EncryptedStringConverter implements AttributeConverter<String, String> {
    
    private final AESEncryptor encryptor;
    
    @Override
    public String convertToDatabaseColumn(String attribute) {
        return encryptor.encrypt(attribute);
    }
    
    @Override
    public String convertToEntityAttribute(String dbData) {
        return encryptor.decrypt(dbData);
    }
}

// 3. 传输加密（HTTPS/TLS 1.3）
server:
  port: 8443
  ssl:
    enabled: true
    key-store: classpath:keystore.p12
    key-store-password: ${SSL_PASSWORD}
    key-store-type: PKCS12
    protocol: TLS
    enabled-protocols: TLSv1.3
```

#### SQL注入防护

```java
// ❌ 不安全：字符串拼接
public List<ClothingItem> searchUnsafe(String keyword) {
    String sql = "SELECT * FROM clothing_items WHERE name LIKE '%" + keyword + "%'";
    return jdbcTemplate.query(sql, rowMapper);
}

// ✅ 安全：使用参数化查询
public List<ClothingItem> searchSafe(String keyword) {
    String sql = "SELECT * FROM clothing_items WHERE name LIKE ?";
    return jdbcTemplate.query(sql, rowMapper, "%" + keyword + "%");
}

// ✅ 安全：使用JPA
@Repository
public interface ClothingRepository extends JpaRepository<ClothingItem, Long> {
    List<ClothingItem> findByNameContaining(String keyword);
}
```

#### XSS防护

```java
// Spring Security配置
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .headers()
                .contentSecurityPolicy("default-src 'self'; script-src 'self' 'unsafe-inline';")
                .and()
                .xssProtection()
                .and()
                .frameOptions().deny();
        
        return http.build();
    }
}

// 输入验证
@RestController
public class UserController {
    
    @PostMapping("/users")
    public ResponseEntity<User> createUser(@Valid @RequestBody CreateUserRequest request) {
        // @Valid触发Bean Validation
        // 自动验证并过滤危险字符
        return ResponseEntity.ok(userService.create(request));
    }
}

@Data
public class CreateUserRequest {
    
    @NotBlank
    @Size(min = 3, max = 50)
    @Pattern(regexp = "^[a-zA-Z0-9_]+$", message = "Username contains invalid characters")
    private String username;
    
    @NotBlank
    @Email
    private String email;
    
    @NotBlank
    @Size(min = 8, max = 128)
    private String password;
}
```

### 10.2 API安全

#### 认证与授权

```java
// JWT Token生成与验证
@Service
public class JwtTokenProvider {
    
    @Value("${jwt.secret}")
    private String jwtSecret;
    
    @Value("${jwt.expiration}")
    private long jwtExpiration;  // 单位：毫秒
    
    public String generateToken(UserDetails userDetails) {
        Map<String, Object> claims = new HashMap<>();
        claims.put("userId", ((CustomUserDetails) userDetails).getId());
        claims.put("subscription", ((CustomUserDetails) userDetails).getSubscription());
        
        return Jwts.builder()
            .setClaims(claims)
            .setSubject(userDetails.getUsername())
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + jwtExpiration))
            .signWith(SignatureAlgorithm.HS512, jwtSecret)
            .compact();
    }
    
    public boolean validateToken(String token) {
        try {
            Jwts.parser().setSigningKey(jwtSecret).parseClaimsJws(token);
            return true;
        } catch (Exception e) {
            return false;
        }
    }
    
    public String getUsernameFromToken(String token) {
        return Jwts.parser()
            .setSigningKey(jwtSecret)
            .parseClaimsJws(token)
            .getBody()
            .getSubject();
    }
}

// 权限控制
@RestController
@RequestMapping("/api/v1/clothing")
public class ClothingController {
    
    @GetMapping("/{id}")
    @PreAuthorize("@clothingSecurityService.canAccess(#id, authentication)")
    public ResponseEntity<ClothingItem> getClothing(@PathVariable Long id) {
        return ResponseEntity.ok(clothingService.getById(id));
    }
    
    @DeleteMapping("/{id}")
    @PreAuthorize("@clothingSecurityService.canDelete(#id, authentication)")
    public ResponseEntity<Void> deleteClothing(@PathVariable Long id) {
        clothingService.delete(id);
        return ResponseEntity.noContent().build();
    }
}

@Service
public class ClothingSecurityService {
    
    public boolean canAccess(Long clothingId, Authentication authentication) {
        ClothingItem item = clothingRepository.findById(clothingId).orElse(null);
        if (item == null) {
            return false;
        }
        
        Long userId = ((CustomUserDetails) authentication.getPrincipal()).getId();
        return item.getUserId().equals(userId);
    }
    
    public boolean canDelete(Long clothingId, Authentication authentication) {
        return canAccess(clothingId, authentication);
    }
}
```

#### API限流（详见6.1节）

#### CORS配置

```java
@Configuration
public class CorsConfig {
    
    @Bean
    public CorsFilter corsFilter() {
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        CorsConfiguration config = new CorsConfiguration();
        
        // 允许的源
        config.addAllowedOrigin("https://smartwardrobe.com");
        config.addAllowedOrigin("https://www.smartwardrobe.com");
        
        // 允许的HTTP方法
        config.addAllowedMethod("GET");
        config.addAllowedMethod("POST");
        config.addAllowedMethod("PUT");
        config.addAllowedMethod("DELETE");
        
        // 允许的请求头
        config.addAllowedHeader("*");
        
        // 允许携带凭证
        config.setAllowCredentials(true);
        
        // 预检请求缓存时间（秒）
        config.setMaxAge(3600L);
        
        source.registerCorsConfiguration("/api/**", config);
        
        return new CorsFilter(source);
    }
}
```

### 10.3 用户隐私保护

#### GDPR / CCPA 合规

```java
// 1. 数据导出（用户有权下载其所有数据）
@RestController
@RequestMapping("/api/v1/privacy")
public class PrivacyController {
    
    @GetMapping("/export")
    public ResponseEntity<byte[]> exportUserData(Authentication authentication) {
        Long userId = ((CustomUserDetails) authentication.getPrincipal()).getId();
        
        // 导出所有用户数据为JSON
        Map<String, Object> userData = new HashMap<>();
        userData.put("user", userService.getById(userId));
        userData.put("clothing", clothingService.getAllByUserId(userId));
        userData.put("outfits", outfitService.getAllByUserId(userId));
        userData.put("preferences", preferenceService.getByUserId(userId));
        
        String json = objectMapper.writeValueAsString(userData);
        byte[] data = json.getBytes(StandardCharsets.UTF_8);
        
        HttpHeaders headers = new HttpHeaders();
        headers.setContentType(MediaType.APPLICATION_JSON);
        headers.setContentDispositionFormData("attachment", "user-data.json");
        
        return ResponseEntity.ok()
            .headers(headers)
            .body(data);
    }
    
    // 2. 数据删除（用户有权删除其所有数据）
    @DeleteMapping("/delete-account")
    public ResponseEntity<Void> deleteAccount(Authentication authentication) {
        Long userId = ((CustomUserDetails) authentication.getPrincipal()).getId();
        
        // 删除所有相关数据
        userService.deleteAllData(userId);
        
        // 记录删除日志（用于审计）
        auditService.logAccountDeletion(userId);
        
        return ResponseEntity.noContent().build();
    }
    
    // 3. 同意管理
    @PostMapping("/consent")
    public ResponseEntity<Void> updateConsent(
            @RequestBody ConsentRequest request,
            Authentication authentication) {
        Long userId = ((CustomUserDetails) authentication.getPrincipal()).getId();
        
        consentService.updateConsent(userId, request);
        
        return ResponseEntity.ok().build();
    }
}

// 数据脱敏
@Service
public class DataMaskingService {
    
    public String maskPhone(String phone) {
        if (phone == null || phone.length() < 11) {
            return phone;
        }
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }
    
    public String maskEmail(String email) {
        if (email == null || !email.contains("@")) {
            return email;
        }
        String[] parts = email.split("@");
        String username = parts[0];
        String domain = parts[1];
        
        if (username.length() <= 2) {
            return email;
        }
        
        return username.substring(0, 2) + "***@" + domain;
    }
}
```

#### 日志脱敏

```java
// Logback配置
public class MaskingPatternLayout extends PatternLayout {
    
    private Pattern phonePattern = Pattern.compile("(\\d{3})\\d{4}(\\d{4})");
    private Pattern emailPattern = Pattern.compile("([\\w.]{2})\\w+@");
    
    @Override
    public String doLayout(ILoggingEvent event) {
        String message = super.doLayout(event);
        
        // 脱敏手机号
        message = phonePattern.matcher(message).replaceAll("$1****$2");
        
        // 脱敏邮箱
        message = emailPattern.matcher(message).replaceAll("$1***@");
        
        return message;
    }
}
```

### 10.4 合规性考虑

#### 等保2.0要求

| 等级 | 要求 | 实施情况 |
|------|------|---------|
| **身份鉴别** | 双因素认证（敏感操作） | ✅ 支持手机验证码 |
| **访问控制** | 最小权限原则 | ✅ 基于角色的访问控制 |
| **审计日志** | 记录所有操作 | ✅ 使用SLS记录审计日志 |
| **数据加密** | 传输加密、存储加密 | ✅ HTTPS + 数据库字段加密 |
| **安全审计** | 定期安全评估 | 🔄 每季度进行渗透测试 |
| **应急响应** | 应急预案 | ✅ 详见9.5节 |

#### 数据合规

```java
// 1. 审计日志记录
@Aspect
@Component
public class AuditLogAspect {
    
    @Around("@annotation(com.smartwardrobe.common.annotation.AuditLog)")
    public Object logAudit(ProceedingJoinPoint joinPoint) throws Throwable {
        // 获取当前用户
        Authentication auth = SecurityContextHolder.getContext().getAuthentication();
        Long userId = auth != null ? ((CustomUserDetails) auth.getPrincipal()).getId() : null;
        
        // 获取请求信息
        ServletRequestAttributes attributes = 
            (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        HttpServletRequest request = attributes.getRequest();
        
        AuditLog auditLog = new AuditLog();
        auditLog.setUserId(userId);
        auditLog.setAction(joinPoint.getSignature().getName());
        auditLog.setIp(request.getRemoteAddr());
        auditLog.setUserAgent(request.getHeader("User-Agent"));
        auditLog.setTimestamp(System.currentTimeMillis());
        
        try {
            Object result = joinPoint.proceed();
            auditLog.setStatus("SUCCESS");
            return result;
        } catch (Exception e) {
            auditLog.setStatus("FAILURE");
            auditLog.setErrorMessage(e.getMessage());
            throw e;
        } finally {
            auditLogService.save(auditLog);
        }
    }
}

// 2. 敏感操作增强验证
@PostMapping("/users/delete")
@AuditLog
public ResponseEntity<Void> deleteUser(
        @RequestBody DeleteUserRequest request,
        Authentication authentication) {
    
    Long userId = ((CustomUserDetails) authentication.getPrincipal()).getId();
    
    // 要求输入密码确认
    if (!passwordService.matches(request.getPassword(), user.getPasswordHash())) {
        throw new InvalidCredentialsException("Invalid password");
    }
    
    // 要求验证码确认
    if (!verificationCodeService.verify(userId, request.getVerificationCode())) {
        throw new InvalidVerificationCodeException("Invalid verification code");
    }
    
    userService.delete(userId);
    
    return ResponseEntity.noContent().build();
}
```

---

## 11. 成本估算

### 11.1 阿里云服务成本

详见2.2节的成本预估表，总计约 **¥7,430/月** （初期配置）

### 11.2 硬件成本

如采用自建模型方案（Phase 2+）：

| 项目 | 数量 | 单价 | 月成本 | 备注 |
|------|------|------|--------|------|
| GPU服务器（T4） | 2 | ¥1,500 | ¥3,000 | AI推理 |
| CPU服务器（备用） | 2 | ¥800 | ¥1,600 | 应用服务 |
| 总计 | - | - | **¥4,600** | - |

### 11.3 人力成本

| 角色 | 人数 | 月薪 | 月成本 |
|------|------|------|--------|
| 后端工程师（Java） | 2 | ¥25,000 | ¥50,000 |
| 前端工程师 | 2 | ¥22,000 | ¥44,000 |
| AI工程师（Python） | 1 | ¥30,000 | ¥30,000 |
| 产品经理 | 1 | ¥20,000 | ¥20,000 |
| UI/UX设计师 | 1 | ¥18,000 | ¥18,000 |
| DevOps工程师 | 1 | ¥25,000 | ¥25,000 |
| 测试工程师 | 1 | ¥15,000 | ¥15,000 |
| **总计** | **9** | - | **¥202,000** |

### 11.4 成本优化方案

#### 云服务成本优化

```yaml
策略:
  1. 使用预留实例:
     - ECS/RDS预留1年，节省30%
     - 月节省: ~¥1,500
  
  2. 使用抢占式实例:
     - 非核心服务使用抢占式实例
     - 成本降低70%
  
  3. OSS生命周期策略:
     - 30天后转为低频存储（节省50%）
     - 90天后转为归档存储（节省80%）
     - 月节省: ~¥300
  
  4. CDN流量包:
     - 购买1TB流量包，单价降低40%
     - 月节省: ~¥200
  
  5. 自建模型替代API调用:
     - Phase 2后，API调用减少70%
     - 月节省: ~¥600

总计优化: 月节省 ~¥2,600（35%）
```

#### 开发成本优化

```yaml
策略:
  1. 使用开源组件:
     - Spring Boot生态（免费）
     - PyTorch（免费）
     - CLIP模型（免费）
  
  2. 模型共享:
     - 使用预训练模型微调，而非从头训练
     - 节省GPU训练时间90%
  
  3. 敏捷开发:
     - 小步快跑，快速迭代
     - 避免过度设计
  
  4. 自动化测试:
     - 减少人工测试成本
     - 提高交付质量
```

---

## 12. 风险评估与应对

### 12.1 技术风险

| 风险 | 概率 | 影响 | 等级 | 应对措施 |
|------|------|------|------|---------|
| **AI识别准确率不达标** | 中 | 高 | 🔴高 | • 混合使用阿里云API<br>• 持续优化模型<br>• 用户反馈闭环 |
| **性能瓶颈** | 中 | 高 | 🔴高 | • 多级缓存<br>• 读写分离<br>• 分库分表 |
| **第三方API不稳定** | 低 | 中 | 🟡中 | • 自建模型作为fallback<br>• 多云备份 |
| **数据安全事件** | 低 | 极高 | 🔴高 | • 数据加密<br>• 权限最小化<br>• 定期安全审计 |
| **服务宕机** | 中 | 高 | 🔴高 | • 高可用架构<br>• 灾备方案<br>• 快速回滚机制 |

### 12.2 市场风险

| 风险 | 概率 | 影响 | 等级 | 应对措施 |
|------|------|------|------|---------|
| **用户增长不达预期** | 中 | 高 | 🔴高 | • 精准营销<br>• 用户留存优化<br>• MVP快速验证 |
| **竞品压力** | 高 | 中 | 🟡中 | • 差异化定位<br>• 持续产品创新<br>• 建立技术壁垒 |
| **商业化困难** | 中 | 高 | 🔴高 | • 多元化收入来源<br>• 提升转化率<br>• 会员订阅模式 |
| **用户隐私顾虑** | 中 | 中 | 🟡中 | • 透明的隐私政策<br>• 本地化处理<br>• 用户数据控制权 |

### 12.3 进度风险

| 风险 | 概率 | 影响 | 等级 | 应对措施 |
|------|------|------|------|---------|
| **技术难度超预期** | 中 | 高 | 🔴高 | • 充分的技术预研<br>• 灵活调整方案<br>• 增加缓冲时间 |
| **人员变动** | 低 | 高 | 🟡中 | • 知识文档化<br>• 代码规范<br>• 交叉培训 |
| **依赖服务延期** | 低 | 中 | 🟡中 | • 解耦设计<br>• Mock测试<br>• 并行开发 |
| **需求变更频繁** | 高 | 中 | 🟡中 | • 敏捷开发<br>• 需求优先级管理<br>• 版本规划 |

### 12.4 应对措施

#### 风险监控机制

```yaml
监控频率:
  - 每周: 团队站会，讨论当前风险
  - 每月: 风险评审会议，更新风险清单
  - 每季度: 全面风险审计

风险升级机制:
  - 🟢低风险: 团队内部处理
  - 🟡中风险: 项目经理介入
  - 🔴高风险: CTO/CEO决策
```

#### 应急预案

```yaml
技术应急:
  - 服务宕机: 
      RTO: 5分钟
      流程: 检测 → 切换备用节点 → 通知用户 → 修复主节点
  
  - 数据丢失:
      RTO: 30分钟
      流程: 评估范围 → 从备份恢复 → 数据校验 → 恢复服务

市场应急:
  - 增长停滞:
      流程: 数据分析 → 用户访谈 → 快速迭代 → A/B测试
  
  - 竞品冲击:
      流程: 竞品分析 → 差异化策略 → 加速研发 → 市场宣传
```

---

## 📝 总结

### 项目亮点

1. **多维度识别系统**：11个属性维度，全面刻画衣物特征
2. **三种推荐模式**：满足不同场景需求，提升用户价值
3. **混合识别策略**：阶段性使用云API和自建模型，平衡成本和效果
4. **向量检索技术**：CLIP+Milvus，实现高效相似度搜索
5. **场景化推荐**：结合日历和天气，智能规划穿搭
6. **商业闭环**：电商推荐实现变现

### 技术创新

- **CLIP多模态模型**：文本搜索衣物，"找一件蓝色休闲T恤"
- **搭配评分算法**：基于颜色理论、风格一致性的综合评分
- **虚实结合推荐**：打通用户衣橱与电商平台
- **个性化引擎**：基于用户偏好和历史行为的深度个性化

### 预期成果

**6个月后**：
- 注册用户：100,000+
- 日活用户：15,000+
- 衣物识别准确率：88%+
- 推荐采纳率：35%+
- 电商转化率：5%+
- 月营收：50万+

---

**文档版本**: v1.0  
**最后更新**: 2024年1月  
**文档作者**: Smart Wardrobe 技术团队  
**联系方式**: tech@smartwardrobe.com

---

**文档总字数**: 约 **25,000+ 字**

**涵盖章节**:
✅ 1. 项目概览  
✅ 2. 系统架构  
✅ 3. 品类识别系统  
✅ 4. 智能推荐系统  
✅ 5. 数据库设计  
✅ 6. API接口定义  
✅ 7. 项目结构与部署  
✅ 8. 开发阶段规划  
✅ 9. 性能优化与运维  
✅ 10. 安全性考虑  
✅ 11. 成本估算  
✅ 12. 风险评估与应对

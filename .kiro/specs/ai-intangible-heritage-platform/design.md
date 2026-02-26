# 设计文档：基于AI大模型的非遗文化多维共创与活化平台

## 概述

本平台是一个基于AI大模型的非遗文化创作平台，旨在通过降低创作门槛，让普通用户能够轻松参与皮影戏、剪纸、景泰蓝、扎染等传统非遗艺术的创作。平台采用前后端分离架构，集成多个主流AI绘画和文本生成服务，提供流畅的手绘输入、智能风格转换、剧本生成等核心功能。

### 设计目标

1. **低门槛创作**：通过简单的手绘输入即可生成专业级非遗艺术作品
2. **多风格支持**：支持皮影戏、剪纸、景泰蓝、扎染等多种非遗风格
3. **智能生成**：集成AI绘画和文本生成能力，提供剧本创作辅助
4. **文化沉浸**：提供具有中国传统美学的用户界面和交互体验
5. **高可用性**：通过多服务适配和容错机制确保系统稳定性
6. **性能优化**：通过缓存和懒加载等技术提供流畅的用户体验

### 核心功能模块

- AI生成引擎：调用外部AI服务生成非遗艺术作品
- 剧本生成器：基于用户创意生成完整的皮影戏剧本和分镜
- 绘图画布：支持触摸和鼠标的手绘输入界面
- 作品渲染器：高性能的作品展示组件
- 用户作品库：作品存储和管理系统
- API适配器：统一的外部服务调用接口
- 国风界面：具有传统美学的UI组件库

## 架构设计

### 整体架构

平台采用前后端分离的三层架构：


```mermaid
graph TB
    subgraph "前端层 - Presentation Layer"
        UI[国风界面组件]
        Canvas[绘图画布]
        Gallery[作品展示]
        Guide[用户引导]
    end
    
    subgraph "应用层 - Application Layer"
        API[API网关]
        Auth[认证服务]
        Cache[缓存服务]
        Queue[任务队列]
    end
    
    subgraph "业务层 - Business Layer"
        AIEngine[AI生成引擎]
        ScriptGen[剧本生成器]
        StyleMgr[风格管理器]
        WorkMgr[作品管理器]
    end
    
    subgraph "数据层 - Data Layer"
        MongoDB[(MongoDB)]
        Redis[(Redis缓存)]
        OSS[对象存储]
    end
    
    subgraph "外部服务 - External Services"
        Wenxin[百度文心一格]
        Zhipu[智谱清言]
        LLM[大语言模型API]
    end
    
    UI --> API
    Canvas --> API
    Gallery --> API
    Guide --> API
    
    API --> Auth
    API --> Cache
    API --> Queue
    
    Queue --> AIEngine
    Queue --> ScriptGen
    
    AIEngine --> StyleMgr
    AIEngine --> Wenxin
    AIEngine --> Zhipu
    
    ScriptGen --> LLM
    
    WorkMgr --> MongoDB
    WorkMgr --> OSS
    
    Cache --> Redis
    StyleMgr --> MongoDB
```

### 架构层次说明

#### 1. 前端层（Presentation Layer）

- **技术栈**：Vue 3 + TypeScript + Vite
- **UI框架**：Element Plus（定制国风主题）
- **画布库**：Fabric.js（手绘功能）
- **状态管理**：Pinia
- **路由**：Vue Router
- **HTTP客户端**：Axios

**职责**：
- 提供响应式的用户界面
- 处理用户交互和输入
- 实现国风美学设计
- 管理前端状态和路由

#### 2. 应用层（Application Layer）

- **技术栈**：Node.js + Express + TypeScript
- **API网关**：统一的请求入口和路由
- **认证**：JWT + Redis会话管理
- **任务队列**：Bull（基于Redis）

**职责**：
- 请求路由和负载均衡
- 用户认证和授权
- 请求限流和防护
- 异步任务调度

#### 3. 业务层（Business Layer）

- **AI生成引擎**：封装多个AI服务的调用逻辑
- **剧本生成器**：处理文本生成和分镜创建
- **风格管理器**：管理提示词模板和风格配置
- **作品管理器**：处理作品的CRUD操作

**职责**：
- 实现核心业务逻辑
- 协调外部服务调用
- 数据转换和处理
- 错误处理和重试

#### 4. 数据层（Data Layer）

- **MongoDB**：存储用户数据、作品元数据、配置信息
- **Redis**：缓存热点数据、会话信息、任务队列
- **对象存储（OSS）**：存储生成的图像文件

**职责**：
- 持久化数据存储
- 高速缓存
- 大文件存储

### 模块划分


```mermaid
graph LR
    subgraph "前端模块"
        A[用户界面模块]
        B[画布模块]
        C[作品库模块]
        D[分享模块]
    end
    
    subgraph "后端模块"
        E[API网关模块]
        F[AI生成模块]
        G[剧本生成模块]
        H[用户管理模块]
        I[作品管理模块]
        J[配置管理模块]
    end
    
    A --> E
    B --> E
    C --> E
    D --> E
    
    E --> F
    E --> G
    E --> H
    E --> I
    E --> J
```

## 技术栈选型

### 前端技术栈

| 技术 | 版本 | 用途 | 选型理由 |
|------|------|------|----------|
| Vue 3 | 3.3+ | 前端框架 | 响应式设计、组合式API、生态成熟 |
| TypeScript | 5.0+ | 类型系统 | 类型安全、代码提示、减少错误 |
| Vite | 4.0+ | 构建工具 | 快速启动、热更新、优化构建 |
| Element Plus | 2.4+ | UI组件库 | 组件丰富、可定制、支持国际化 |
| Fabric.js | 5.3+ | 画布库 | 强大的绘图能力、事件处理完善 |
| Pinia | 2.1+ | 状态管理 | 轻量级、TypeScript友好 |
| Axios | 1.6+ | HTTP客户端 | 拦截器、请求取消、错误处理 |

### 后端技术栈

| 技术 | 版本 | 用途 | 选型理由 |
|------|------|------|----------|
| Node.js | 18 LTS | 运行时 | 高性能、异步I/O、生态丰富 |
| Express | 4.18+ | Web框架 | 轻量级、中间件丰富、易扩展 |
| TypeScript | 5.0+ | 类型系统 | 与前端统一技术栈 |
| MongoDB | 6.0+ | 文档数据库 | 灵活的Schema、适合存储作品数据 |
| Redis | 7.0+ | 缓存数据库 | 高性能、支持多种数据结构 |
| Bull | 4.11+ | 任务队列 | 可靠的任务调度、支持优先级 |
| JWT | 9.0+ | 认证 | 无状态、跨域友好 |

### AI服务集成

| 服务 | 用途 | API类型 |
|------|------|---------|
| 百度文心一格 | AI绘画（主要） | REST API |
| 智谱清言 | AI绘画（备用） | REST API |
| 文心一言 | 剧本生成 | REST API |
| 通义千问 | 剧本生成（备用） | REST API |

### 部署与运维

| 技术 | 用途 |
|------|------|
| Docker | 容器化部署 |
| Nginx | 反向代理、静态资源服务 |
| PM2 | Node.js进程管理 |
| 阿里云OSS | 图像存储 |
| 阿里云CDN | 静态资源加速 |

## 组件和接口设计

### 核心组件

#### 1. AI生成引擎（AIGenerationEngine）


**职责**：
- 接收手绘输入和风格参数
- 调用API适配器生成艺术作品
- 处理生成结果和错误
- 管理生成任务队列

**接口定义**：

```typescript
interface AIGenerationEngine {
  // 生成艺术作品
  generateArtwork(request: GenerationRequest): Promise<GenerationResult>;
  
  // 获取生成任务状态
  getTaskStatus(taskId: string): Promise<TaskStatus>;
  
  // 取消生成任务
  cancelTask(taskId: string): Promise<void>;
}

interface GenerationRequest {
  userId: string;
  inputImage: Buffer | string; // Base64编码的图像
  styleTemplate: string; // 风格模板ID
  additionalParams?: Record<string, any>;
}

interface GenerationResult {
  taskId: string;
  status: 'pending' | 'processing' | 'completed' | 'failed';
  imageUrl?: string;
  error?: string;
  metadata: {
    generatedAt: Date;
    processingTime: number;
    aiService: string;
  };
}
```

#### 2. 剧本生成器（ScriptGenerator）

**职责**：
- 接收用户创意输入
- 调用大语言模型生成剧本
- 生成分镜描述
- 格式化输出结果

**接口定义**：

```typescript
interface ScriptGenerator {
  // 生成剧本
  generateScript(request: ScriptRequest): Promise<ScriptResult>;
  
  // 生成分镜
  generateStoryboard(script: Script): Promise<Storyboard>;
}

interface ScriptRequest {
  userId: string;
  idea: string; // 用户输入的创意描述
  style: 'shadow-play' | 'traditional'; // 剧本风格
  length?: 'short' | 'medium' | 'long';
}

interface ScriptResult {
  scriptId: string;
  title: string;
  synopsis: string; // 故事梗概
  characters: Character[]; // 角色列表
  scenes: Scene[]; // 场景列表
  content: string; // 完整剧本文本
}

interface Character {
  name: string;
  description: string;
  role: string;
}

interface Scene {
  sceneNumber: number;
  location: string;
  description: string;
  dialogue: string[];
}

interface Storyboard {
  scriptId: string;
  frames: StoryboardFrame[];
}

interface StoryboardFrame {
  frameNumber: number;
  sceneNumber: number;
  description: string; // 用于AI生成图像的描述
  visualElements: string[];
}
```

#### 3. 绘图画布（DrawingCanvas）

**职责**：
- 提供手绘输入界面
- 支持多种绘图工具
- 处理触摸和鼠标事件
- 导出画布内容

**接口定义**：

```typescript
interface DrawingCanvas {
  // 初始化画布
  initialize(container: HTMLElement, options: CanvasOptions): void;
  
  // 设置绘图工具
  setTool(tool: DrawingTool): void;
  
  // 撤销/重做
  undo(): void;
  redo(): void;
  
  // 清空画布
  clear(): void;
  
  // 导出画布内容
  export(format: 'png' | 'jpeg' | 'svg'): Promise<Blob>;
  
  // 加载图像到画布
  loadImage(imageData: string | Blob): Promise<void>;
}

interface CanvasOptions {
  width: number;
  height: number;
  backgroundColor: string;
  enableTouch: boolean;
  enableMouse: boolean;
}

interface DrawingTool {
  type: 'pen' | 'eraser' | 'fill';
  size: number;
  color: string;
  opacity: number;
}
```

#### 4. 作品渲染器（ArtworkRenderer）

**职责**：
- 高性能展示生成的作品
- 支持缩放和预览
- 处理图像加载和缓存
- 提供水印功能

**接口定义**：

```typescript
interface ArtworkRenderer {
  // 渲染作品
  render(artwork: Artwork, container: HTMLElement, options?: RenderOptions): void;
  
  // 添加水印
  addWatermark(artwork: Artwork, watermark: Watermark): Promise<Blob>;
  
  // 生成缩略图
  generateThumbnail(artwork: Artwork, size: ThumbnailSize): Promise<string>;
}

interface RenderOptions {
  enableZoom: boolean;
  enablePan: boolean;
  quality: 'low' | 'medium' | 'high';
}

interface Watermark {
  text?: string;
  image?: string;
  position: 'top-left' | 'top-right' | 'bottom-left' | 'bottom-right' | 'center';
  opacity: number;
}

type ThumbnailSize = 'small' | 'medium' | 'large';
```

#### 5. API适配器（APIAdapter）

**职责**：
- 统一外部AI服务调用接口
- 实现服务切换和容错
- 处理请求重试
- 记录调用日志

**接口定义**：

```typescript
interface APIAdapter {
  // 调用AI绘画服务
  callImageGeneration(request: ImageGenerationRequest): Promise<ImageGenerationResponse>;
  
  // 调用文本生成服务
  callTextGeneration(request: TextGenerationRequest): Promise<TextGenerationResponse>;
  
  // 检查服务健康状态
  checkHealth(service: AIService): Promise<boolean>;
}

interface ImageGenerationRequest {
  prompt: string;
  negativePrompt?: string;
  image?: Buffer; // 参考图像
  width: number;
  height: number;
  steps?: number;
  seed?: number;
}

interface ImageGenerationResponse {
  imageUrl: string;
  imageData?: Buffer;
  metadata: {
    service: string;
    model: string;
    parameters: Record<string, any>;
  };
}

interface TextGenerationRequest {
  prompt: string;
  maxTokens: number;
  temperature: number;
  systemPrompt?: string;
}

interface TextGenerationResponse {
  text: string;
  usage: {
    promptTokens: number;
    completionTokens: number;
    totalTokens: number;
  };
}

type AIService = 'wenxin' | 'zhipu' | 'tongyi';
```

#### 6. 用户作品库（UserGallery）

**职责**：
- 管理用户作品的存储
- 提供作品查询和筛选
- 处理作品的增删改查
- 统计作品数据

**接口定义**：

```typescript
interface UserGallery {
  // 保存作品
  saveArtwork(artwork: Artwork): Promise<string>;
  
  // 获取作品列表
  listArtworks(userId: string, filter?: ArtworkFilter): Promise<ArtworkList>;
  
  // 获取作品详情
  getArtwork(artworkId: string): Promise<Artwork>;
  
  // 删除作品
  deleteArtwork(artworkId: string): Promise<void>;
  
  // 导出作品
  exportArtwork(artworkId: string, format: ExportFormat): Promise<Blob>;
}

interface ArtworkFilter {
  styleTemplate?: string;
  dateFrom?: Date;
  dateTo?: Date;
  sortBy?: 'createdAt' | 'updatedAt';
  sortOrder?: 'asc' | 'desc';
  page?: number;
  pageSize?: number;
}

interface ArtworkList {
  total: number;
  page: number;
  pageSize: number;
  items: ArtworkSummary[];
}

interface ArtworkSummary {
  artworkId: string;
  thumbnailUrl: string;
  styleTemplate: string;
  createdAt: Date;
  shareCount: number;
  viewCount: number;
}

type ExportFormat = 'png' | 'jpeg' | 'pdf';
```

### REST API接口设计

#### 认证相关


# Flutter + C++渲染SDK 视频剪辑架构设计方案

> **核心理念**：Flutter专注UI展示和交互，C++渲染SDK专注视频渲染和效果处理，通过FFI高效通信

## 📋 目录

1. [架构总览](#一架构总览)
2. [核心设计原则](#二核心设计原则)
3. [整体架构分层](#三整体架构分层)
4. [数据流设计](#四数据流设计)
5. [Flutter层详细设计](#五flutter层详细设计)
6. [C++渲染SDK详细设计](#六c渲染sdk详细设计)
7. [Flutter与C++通信设计](#七flutter与c通信设计)
8. [核心功能实现](#八核心功能实现)
9. [性能优化策略](#九性能优化策略)
10. [错误处理与降级](#十错误处理与降级)
11. [项目结构](#十一项目结构)
12. [开发建议](#十二开发建议)

---

## 一、架构总览

### 1.1 技术栈组成

```
┌─────────────────────────────────────────┐
│         Flutter App (Dart)              │  
│   • UI组件、状态管理、业务逻辑            │
└─────────────────────────────────────────┘
                  ↕ FFI通信
┌─────────────────────────────────────────┐
│      C++ 渲染SDK (跨平台核心)            │
│   • 视频解码、GPU渲染、效果处理           │
└─────────────────────────────────────────┘
                  ↕ 原生API
┌─────────────────────────────────────────┐
│    iOS (Metal) / Android (OpenGL/VK)   │
│   • GPU硬件、编解码器、系统服务           │
└─────────────────────────────────────────┘
```

### 1.2 为什么选择这个架构？

| 组件 | 职责 | 优势 |
|-----|------|------|
| **Flutter** | UI展示、用户交互、状态管理 | • 快速开发UI<br>• 统一的界面<br>• 丰富的组件库 |
| **C++ SDK** | 视频渲染、效果处理、编解码 | • 极致性能<br>• 跨平台一致<br>• 直接GPU访问 |
| **FFI通信** | 连接Flutter和C++ | • 零序列化开销<br>• 直接内存访问<br>• 低延迟 |

---

## 二、核心设计原则

### 2.1 职责分离原则

```
Flutter层（轻）              C++层（重）
┌──────────────┐           ┌──────────────┐
│ UI渲染       │           │ 视频解码     │
│ 事件处理     │           │ GPU渲染      │
│ 状态管理     │           │ 效果应用     │
│ 业务逻辑     │           │ 内存管理     │
└──────────────┘           └──────────────┘
     轻量级                    计算密集型
```

### 2.2 四大核心原则

1. **分层清晰**
   - Flutter：只做UI和轻量级逻辑
   - C++：只做渲染和重计算
   - 绝不混淆职责

2. **高性能优先**
   - 所有视频处理在C++层
   - GPU加速所有渲染
   - 内存池避免频繁分配
   - FFI直接调用避免序列化

3. **跨平台一致性**
   - C++保证iOS/Android渲染效果一致
   - 统一的API接口
   - 共享核心算法

4. **可维护性**
   - 模块化设计
   - 清晰的接口定义
   - 完善的错误处理

---

## 三、整体架构分层

### 3.1 完整架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                      Flutter层 (Dart)                             │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                    UI展示层                                   │ │
│ │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │ │
│ │  │相册选择器│ │预览视图  │ │时间轴UI  │ │工具面板  │        │ │
│ │  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                   状态管理层                                  │ │
│ │  • VideoEditState (Provider/Riverpod)                        │ │
│ │  • Timeline/Track/Clip数据模型                               │ │
│ │  • 撤销/重做栈管理                                            │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                  FFI桥接层                                    │ │
│ │  • VideoRenderSDK封装                                        │ │
│ │  • 指令批量处理                                               │ │
│ │  • 回调事件处理                                               │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↕ FFI直接调用
┌─────────────────────────────────────────────────────────────────┐
│                    C++ 渲染SDK层 (核心)                           │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                    渲染管线                                   │ │
│ │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │ │
│ │  │视频解码器│→│效果处理器│→│合成引擎  │→│输出管理  │        │ │
│ │  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                   效果处理模块                                │ │
│ │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │ │
│ │  │滤镜引擎  │ │特效引擎  │ │文字渲染  │ │贴纸渲染  │        │ │
│ │  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │                   资源管理模块                                │ │
│ │  • 内存池管理 • 纹理缓存 • 帧缓冲池 • 资源生命周期             │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              ↕ 原生API调用
┌─────────────────────────────────────────────────────────────────┐
│                    GPU硬件层                                      │
│  ┌─────────────────────┐      ┌─────────────────────┐           │
│  │    iOS平台          │      │   Android平台       │           │
│  │  • Metal渲染        │      │  • OpenGL ES 3.x    │           │
│  │  • VideoToolbox编解码│      │  • Vulkan (7.0+)    │           │
│  │  • CVPixelBuffer    │      │  • MediaCodec       │           │
│  └─────────────────────┘      └─────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 关键数据流

```
用户操作 → Flutter UI → 状态更新 → 生成渲染指令 → FFI传递
    ↓
C++ SDK接收指令 → 更新渲染管线 → GPU渲染 → 输出到纹理
    ↓
Flutter Texture Widget显示 → 用户看到渲染结果
```

---

## 四、数据流设计

### 4.1 编辑操作流程

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  用户点击    │────▶│ Flutter UI  │────▶│ State更新   │
│  "添加滤镜"  │     │  发送事件   │     │ 记录操作    │
└─────────────┘     └─────────────┘     └─────────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ 生成渲染指令     │
                                    │ {type: 'filter',│
                                    │  params: {...}} │
                                    └─────────────────┘
                                              │
                                              ▼ FFI调用
                                    ┌─────────────────┐
                                    │ C++ SDK接收     │
                                    │ 解析指令        │
                                    └─────────────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ GPU渲染处理     │
                                    │ 应用滤镜        │
                                    └─────────────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ 输出到纹理      │
                                    │ 通知Flutter     │
                                    └─────────────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ Flutter更新UI   │
                                    │ 显示滤镜效果    │
                                    └─────────────────┘
```

### 4.2 预览播放流程

```
Flutter请求播放(时间位置) → FFI调用startPreview(timestamp)
    ↓
C++ SDK接收请求 → 查询该时间点的所有轨道数据
    ↓
视频解码器解码对应帧 → 加载到GPU纹理
    ↓
应用效果链（滤镜→特效→调色）→ GPU Shader处理
    ↓
叠加文字、贴纸图层 → GPU混合渲染
    ↓
输出到共享纹理 → Flutter Texture Widget显示
    ↓
持续循环（30fps）→ 流畅预览
```

### 4.3 导出流程

```
Flutter发起导出 → 配置参数(分辨率/码率/格式)
    ↓
C++ SDK初始化编码器 → 创建输出文件
    ↓
遍历时间轴 → 逐帧渲染(高质量模式)
    ↓
每帧编码 → 写入输出文件
    ↓
进度回调 → Flutter显示进度条
    ↓
完成编码 → 通知Flutter → 显示完成
```

---

## 五、Flutter层详细设计

### 5.1 Flutter层职责（轻量化）

**核心思想**：Flutter层只维护最小化的数据模型，不做任何视频处理

#### 职责清单

| 模块 | 职责 | 禁止做的事 |
|------|------|----------|
| **UI层** | 界面展示、用户交互、动画 | ❌ 不处理视频数据 |
| **状态管理** | 编辑状态、时间轴数据、撤销重做 | ❌ 不解码视频 |
| **FFI桥接** | 调用C++接口、接收回调 | ❌ 不做任何渲染 |
| **业务逻辑** | 指令生成、进度管理 | ❌ 不访问GPU |

### 5.2 数据模型设计（轻量级）

**设计原则**：只存储元数据，不存储实际的视频数据

```dart
// ==================== 编辑项目模型 ====================
class VideoProject {
  final String id;
  final Timeline timeline;
  final List<Track> tracks;
  final ProjectSettings settings;
  
  VideoProject({
    required this.id,
    required this.timeline,
    required this.tracks,
    required this.settings,
  });
  
  // 转换为C++层可理解的指令格式
  Map<String, dynamic> toRenderInstructions() {
    return {
      'sessionId': id,
      'timeline': timeline.toMap(),
      'tracks': tracks.map((t) => t.toMap()).toList(),
      'settings': settings.toMap(),
    };
  }
}

// ==================== 时间轴模型 ====================
class Timeline {
  double duration;           // 总时长（秒）
  double currentPosition;    // 当前播放位置（秒）
  double scale;              // 时间轴缩放比例
  
  Timeline({
    this.duration = 0.0,
    this.currentPosition = 0.0,
    this.scale = 1.0,
  });
  
  Map<String, dynamic> toMap() => {
    'duration': duration,
    'currentPosition': currentPosition,
    'scale': scale,
  };
}

// ==================== 轨道模型 ====================
enum TrackType {
  video,    // 视频轨道
  audio,    // 音频轨道
  text,     // 文字轨道
  sticker,  // 贴纸轨道
}

class Track {
  final String id;
  final TrackType type;
  final List<Clip> clips;
  bool isLocked;             // 是否锁定
  bool isMuted;              // 是否静音
  
  Track({
    required this.id,
    required this.type,
    required this.clips,
    this.isLocked = false,
    this.isMuted = false,
  });
  
  Map<String, dynamic> toMap() => {
    'id': id,
    'type': type.name,
    'clips': clips.map((c) => c.toMap()).toList(),
    'isLocked': isLocked,
    'isMuted': isMuted,
  };
}

// ==================== 片段模型 ====================
class Clip {
  final String id;
  final String assetPath;    // 文件路径（仅路径，不加载数据）
  double startTime;          // 在时间轴上的开始时间
  double duration;           // 显示时长
  double trimStart;          // 素材裁剪开始时间
  double trimEnd;            // 素材裁剪结束时间
  String? filter;            // 滤镜类型
  Map<String, dynamic> effects;  // 特效配置
  ClipTransform transform;   // 变换参数
  
  Clip({
    required this.id,
    required this.assetPath,
    required this.startTime,
    required this.duration,
    this.trimStart = 0.0,
    this.trimEnd = 0.0,
    this.filter,
    this.effects = const {},
    required this.transform,
  });
  
  Map<String, dynamic> toMap() => {
    'id': id,
    'assetPath': assetPath,
    'startTime': startTime,
    'duration': duration,
    'trimStart': trimStart,
    'trimEnd': trimEnd,
    'filter': filter,
    'effects': effects,
    'transform': transform.toMap(),
  };
}

// ==================== 变换模型 ====================
class ClipTransform {
  double x, y;               // 位置
  double width, height;      // 尺寸
  double rotation;           // 旋转角度
  double scale;              // 缩放
  double opacity;            // 透明度
  
  ClipTransform({
    this.x = 0.0,
    this.y = 0.0,
    this.width = 1.0,
    this.height = 1.0,
    this.rotation = 0.0,
    this.scale = 1.0,
    this.opacity = 1.0,
  });
  
  Map<String, dynamic> toMap() => {
    'x': x, 'y': y,
    'width': width, 'height': height,
    'rotation': rotation, 'scale': scale,
    'opacity': opacity,
  };
}
```

### 5.3 状态管理（Provider示例）

```dart
import 'package:flutter/foundation.dart';
import 'package:provider/provider.dart';

// ==================== 编辑状态管理 ====================
class VideoEditState extends ChangeNotifier {
  final VideoRenderSDK _sdk = VideoRenderSDK();
  
  // 当前会话ID（C++层的会话标识）
  int? _sessionId;
  int? get sessionId => _sessionId;
  
  // 项目数据
  VideoProject? _project;
  VideoProject? get project => _project;
  
  // 当前选中的片段
  Clip? _selectedClip;
  Clip? get selectedClip => _selectedClip;
  
  // 播放状态
  bool _isPlaying = false;
  bool get isPlaying => _isPlaying;
  
  // 撤销/重做栈
  final List<EditOperation> _undoStack = [];
  final List<EditOperation> _redoStack = [];
  
  // ==================== 初始化 ====================
  Future<void> initialize() async {
    // 创建C++层的渲染会话
    _sessionId = await _sdk.createRenderSession();
    
    // 创建空项目
    _project = VideoProject(
      id: generateId(),
      timeline: Timeline(),
      tracks: [
        Track(id: generateId(), type: TrackType.video, clips: []),
        Track(id: generateId(), type: TrackType.audio, clips: []),
        Track(id: generateId(), type: TrackType.text, clips: []),
        Track(id: generateId(), type: TrackType.sticker, clips: []),
      ],
      settings: ProjectSettings.defaultSettings(),
    );
    
    notifyListeners();
  }
  
  // ==================== 添加视频片段 ====================
  Future<void> addVideoClip(String path) async {
    if (_sessionId == null) return;
    
    // 1. 获取视频时长（通过C++ SDK）
    final duration = await _sdk.getVideoDuration(path);
    
    // 2. 创建片段数据模型（轻量级，只存元数据）
    final clip = Clip(
      id: generateId(),
      assetPath: path,
      startTime: _project!.timeline.duration,
      duration: duration,
      trimStart: 0.0,
      trimEnd: duration,
      transform: ClipTransform(),
    );
    
    // 3. 添加到时间轴
    final videoTrack = _project!.tracks
        .firstWhere((t) => t.type == TrackType.video);
    videoTrack.clips.add(clip);
    
    // 4. 更新时间轴总时长
    _project!.timeline.duration += duration;
    
    // 5. 发送渲染指令到C++层（这里才真正处理视频）
    await _sdk.addVideoTrack(
      _sessionId!,
      path,
      clip.startTime,
      clip.duration,
    );
    
    // 6. 记录操作（用于撤销）
    _recordOperation(AddClipOperation(clip));
    
    notifyListeners();
  }
  
  // ==================== 应用滤镜 ====================
  Future<void> applyFilter(String filterType) async {
    if (_selectedClip == null || _sessionId == null) return;
    
    final oldFilter = _selectedClip!.filter;
    
    // 1. 更新数据模型
    _selectedClip!.filter = filterType;
    
    // 2. 发送渲染指令到C++层
    await _sdk.applyFilter(
      _sessionId!,
      filterType,
      {
        'clipId': _selectedClip!.id,
        'intensity': 1.0,
      },
    );
    
    // 3. 记录操作
    _recordOperation(ApplyFilterOperation(_selectedClip!, oldFilter, filterType));
    
    notifyListeners();
  }
  
  // ==================== 播放控制 ====================
  Future<void> play() async {
    if (_sessionId == null) return;
    
    _isPlaying = true;
    await _sdk.startPreview(_sessionId!, _project!.timeline.currentPosition);
    notifyListeners();
  }
  
  Future<void> pause() async {
    if (_sessionId == null) return;
    
    _isPlaying = false;
    await _sdk.pausePreview(_sessionId!);
    notifyListeners();
  }
  
  Future<void> seek(double position) async {
    if (_sessionId == null) return;
    
    _project!.timeline.currentPosition = position;
    await _sdk.seekPreview(_sessionId!, position);
    notifyListeners();
  }
  
  // ==================== 撤销/重做 ====================
  void undo() {
    if (_undoStack.isEmpty) return;
    
    final operation = _undoStack.removeLast();
    operation.undo();
    _redoStack.add(operation);
    notifyListeners();
  }
  
  void redo() {
    if (_redoStack.isEmpty) return;
    
    final operation = _redoStack.removeLast();
    operation.execute();
    _undoStack.add(operation);
    notifyListeners();
  }
  
  void _recordOperation(EditOperation operation) {
    _undoStack.add(operation);
    _redoStack.clear();
  }
  
  // ==================== 清理 ====================
  @override
  void dispose() {
    if (_sessionId != null) {
      _sdk.destroyRenderSession(_sessionId!);
    }
    super.dispose();
  }
}

// ==================== 编辑操作基类（用于撤销/重做）====================
abstract class EditOperation {
  void execute();
  void undo();
}
```

---

## 六、C++渲染SDK详细设计

### 6.1 C++层职责（重计算）

**核心思想**：C++层负责所有计算密集型任务，直接操作GPU和硬件编解码器

#### 职责清单

| 模块 | 职责 | 关键技术 |
|------|------|---------|
| **视频解码** | 硬件解码、帧提取、帧缓存 | VideoToolbox/MediaCodec |
| **GPU渲染** | 纹理管理、Shader执行、合成 | Metal/OpenGL ES/Vulkan |
| **效果处理** | 滤镜、特效、调色、变速 | GPU Shader |
| **文字/贴纸** | 文字渲染、贴纸叠加 | 纹理叠加 |
| **内存管理** | 内存池、纹理缓存、资源回收 | 自定义Memory Pool |
| **编码导出** | 硬件编码、进度回调 | VideoToolbox/MediaCodec |

### 6.2 C++核心类设计

```cpp
// ==================== 渲染会话管理器 ====================
class RenderSession {
private:
    int sessionId;
    std::unique_ptr<VideoDecoder> decoder;
    std::unique_ptr<GPURenderer> renderer;
    std::unique_ptr<EffectProcessor> effectProcessor;
    std::unique_ptr<Compositor> compositor;
    std::unique_ptr<MemoryManager> memoryManager;
    
    // 时间轴数据
    Timeline timeline;
    std::vector<std::unique_ptr<Track>> tracks;
    
public:
    RenderSession(int id) : sessionId(id) {
        decoder = std::make_unique<VideoDecoder>();
        renderer = std::make_unique<GPURenderer>();
        effectProcessor = std::make_unique<EffectProcessor>();
        compositor = std::make_unique<Compositor>();
        memoryManager = std::make_unique<MemoryManager>();
    }
    
    // 添加视频轨道
    void addVideoTrack(const char* path, double startTime, double duration) {
        // 1. 打开视频文件
        auto videoSource = decoder->openVideo(path);
        
        // 2. 创建轨道片段
        auto clip = std::make_unique<VideoClip>(
            videoSource, startTime, duration);
        
        // 3. 添加到视频轨道
        getVideoTrack()->addClip(std::move(clip));
    }
    
    // 渲染指定时间点的帧
    GPUTexture* renderFrame(double timestamp) {
        // 1. 查询该时间点的所有活动片段
        auto activeClips = getActiveClipsAt(timestamp);
        
        // 2. 解码视频帧
        GPUTexture* baseTexture = nullptr;
        for (auto* clip : activeClips) {
            if (clip->type == ClipType::Video) {
                auto frame = decoder->decodeFrame(clip, timestamp);
                baseTexture = renderer->uploadToGPU(frame);
                break; // 目前只支持单个视频轨道
            }
        }
        
        if (!baseTexture) return nullptr;
        
        // 3. 应用效果链
        GPUTexture* processedTexture = effectProcessor->process(
            baseTexture, activeClips, timestamp);
        
        // 4. 叠加文字和贴纸
        GPUTexture* finalTexture = compositor->composite(
            processedTexture, activeClips, timestamp);
        
        return finalTexture;
    }
    
private:
    Track* getVideoTrack() {
        for (auto& track : tracks) {
            if (track->type == TrackType::Video) {
                return track.get();
            }
        }
        return nullptr;
    }
    
    std::vector<Clip*> getActiveClipsAt(double timestamp) {
        std::vector<Clip*> result;
        for (auto& track : tracks) {
            for (auto& clip : track->clips) {
                if (clip->isActiveAt(timestamp)) {
                    result.push_back(clip.get());
                }
            }
        }
        return result;
    }
};

// ==================== 视频解码器 ====================
class VideoDecoder {
private:
    // iOS: AVAssetReader / Android: MediaExtractor
    std::unordered_map<std::string, VideoSource*> videoSources;
    
public:
    VideoSource* openVideo(const char* path) {
        std::string key(path);
        if (videoSources.find(key) != videoSources.end()) {
            return videoSources[key];
        }
        
        #ifdef __APPLE__
        auto source = new AVFoundationVideoSource(path);
        #else
        auto source = new MediaCodecVideoSource(path);
        #endif
        
        videoSources[key] = source;
        return source;
    }
    
    VideoFrame* decodeFrame(VideoClip* clip, double timestamp) {
        // 计算在原视频中的实际时间
        double videoTime = clip->trimStart + (timestamp - clip->startTime);
        
        // 从视频源解码帧
        return clip->videoSource->decodeFrameAt(videoTime);
    }
};

// ==================== GPU渲染器 ====================
class GPURenderer {
private:
    #ifdef __APPLE__
    id<MTLDevice> device;
    id<MTLCommandQueue> commandQueue;
    #else
    EGLContext context;
    #endif
    
    std::unordered_map<std::string, GPUProgram*> programs;
    
public:
    GPURenderer() {
        #ifdef __APPLE__
        device = MTLCreateSystemDefaultDevice();
        commandQueue = [device newCommandQueue];
        #else
        // 初始化OpenGL ES/Vulkan上下文
        initializeGLContext();
        #endif
        
        // 加载基础Shader
        loadShaders();
    }
    
    GPUTexture* uploadToGPU(VideoFrame* frame) {
        #ifdef __APPLE__
        // 使用Metal创建纹理
        MTLTextureDescriptor* desc = [MTLTextureDescriptor 
            texture2DDescriptorWithPixelFormat:MTLPixelFormatBGRA8Unorm
            width:frame->width
            height:frame->height
            mipmapped:NO];
        id<MTLTexture> texture = [device newTextureWithDescriptor:desc];
        
        // 上传数据
        [texture replaceRegion:MTLRegionMake2D(0, 0, frame->width, frame->height)
                    mipmapLevel:0
                      withBytes:frame->data
                    bytesPerRow:frame->width * 4];
        
        return new MetalTexture(texture);
        #else
        // 使用OpenGL ES创建纹理
        GLuint textureId;
        glGenTextures(1, &textureId);
        glBindTexture(GL_TEXTURE_2D, textureId);
        glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA, 
                     frame->width, frame->height, 0,
                     GL_RGBA, GL_UNSIGNED_BYTE, frame->data);
        return new GLTexture(textureId);
        #endif
    }
    
    void renderToTexture(GPUTexture* input, GPUTexture* output, 
                        GPUProgram* program) {
        #ifdef __APPLE__
        // Metal渲染实现
        id<MTLCommandBuffer> commandBuffer = [commandQueue commandBuffer];
        // ... Metal渲染逻辑
        [commandBuffer commit];
        #else
        // OpenGL ES渲染实现
        glUseProgram(program->programId);
        // ... OpenGL渲染逻辑
        #endif
    }
};

// ==================== 效果处理器 ====================
class EffectProcessor {
private:
    std::unordered_map<std::string, std::unique_ptr<Effect>> effects;
    GPURenderer* renderer;
    
public:
    EffectProcessor(GPURenderer* r) : renderer(r) {
        // 注册内置效果
        registerBuiltInEffects();
    }
    
    GPUTexture* process(GPUTexture* input, 
                       const std::vector<Clip*>& clips,
                       double timestamp) {
        GPUTexture* current = input;
        
        // 遍历所有片段，应用效果
        for (auto* clip : clips) {
            // 应用滤镜
            if (!clip->filter.empty()) {
                current = applyFilter(current, clip->filter);
            }
            
            // 应用调色
            if (clip->hasColorAdjustments()) {
                current = applyColorAdjustment(current, clip->colorParams);
            }
            
            // 应用特效
            for (auto& effect : clip->effects) {
                current = applyEffect(current, effect, timestamp);
            }
        }
        
        return current;
    }
    
private:
    GPUTexture* applyFilter(GPUTexture* input, const std::string& filterType) {
        auto it = effects.find(filterType);
        if (it == effects.end()) return input;
        
        auto output = texturePool->acquire();
        it->second->apply(input, output, 1.0f);
        
        return output;
    }
    
    GPUTexture* applyColorAdjustment(GPUTexture* input, 
                                    const ColorParams& params) {
        auto output = texturePool->acquire();
        auto program = renderer->getProgram("color_adjustment");
        
        // 设置调色参数
        program->setUniform("brightness", params.brightness);
        program->setUniform("contrast", params.contrast);
        program->setUniform("saturation", params.saturation);
        program->setUniform("sharpness", params.sharpness);
        
        renderer->renderToTexture(input, output, program);
        return output;
    }
};

// ==================== 合成器 ====================
class Compositor {
private:
    GPURenderer* renderer;
    TextRenderer* textRenderer;
    
public:
    GPUTexture* composite(GPUTexture* base,
                         const std::vector<Clip*>& clips,
                         double timestamp) {
        GPUTexture* result = base;
        
        // 叠加文字层
        for (auto* clip : clips) {
            if (clip->type == ClipType::Text && clip->isActiveAt(timestamp)) {
                result = overlayText(result, static_cast<TextClip*>(clip));
            }
        }
        
        // 叠加贴纸层
        for (auto* clip : clips) {
            if (clip->type == ClipType::Sticker && clip->isActiveAt(timestamp)) {
                result = overlaySticker(result, static_cast<StickerClip*>(clip));
            }
        }
        
        return result;
    }
    
private:
    GPUTexture* overlayText(GPUTexture* base, TextClip* textClip) {
        // 1. 渲染文字到纹理
        auto textTexture = textRenderer->renderText(
            textClip->text,
            textClip->style,
            textClip->position
        );
        
        // 2. 混合到基础纹理
        auto output = texturePool->acquire();
        auto program = renderer->getProgram("alpha_blend");
        program->setTexture("baseTexture", base);
        program->setTexture("overlayTexture", textTexture);
        renderer->renderToTexture(base, output, program);
        
        return output;
    }
};

// ==================== 内存管理器 ====================
class MemoryManager {
private:
    // 帧缓冲池
    std::queue<VideoFrame*> framePool;
    std::mutex frameMutex;
    
    // 纹理缓存池
    std::queue<GPUTexture*> texturePool;
    std::mutex textureMutex;
    
    // 内存限制
    const size_t MAX_MEMORY = 200 * 1024 * 1024; // 200MB
    std::atomic<size_t> currentMemoryUsage{0};
    
public:
    VideoFrame* acquireFrame() {
        std::lock_guard<std::mutex> lock(frameMutex);
        
        if (framePool.empty()) {
            // 检查内存限制
            if (currentMemoryUsage + sizeof(VideoFrame) > MAX_MEMORY) {
                cleanup();
            }
            auto frame = new VideoFrame();
            currentMemoryUsage += sizeof(VideoFrame);
            return frame;
        }
        
        auto frame = framePool.front();
        framePool.pop();
        return frame;
    }
    
    void releaseFrame(VideoFrame* frame) {
        std::lock_guard<std::mutex> lock(frameMutex);
        frame->reset();
        framePool.push(frame);
    }
    
    GPUTexture* acquireTexture() {
        std::lock_guard<std::mutex> lock(textureMutex);
        
        if (texturePool.empty()) {
            return new GPUTexture();
        }
        
        auto texture = texturePool.front();
        texturePool.pop();
        return texture;
    }
    
    void releaseTexture(GPUTexture* texture) {
        std::lock_guard<std::mutex> lock(textureMutex);
        texturePool.push(texture);
    }
    
    void cleanup() {
        // 清理一半的缓存
        while (framePool.size() > 5) {
            delete framePool.front();
            framePool.pop();
            currentMemoryUsage -= sizeof(VideoFrame);
        }
        
        while (texturePool.size() > 5) {
            delete texturePool.front();
            texturePool.pop();
        }
    }
};
```

### 6.3 渲染管线详细流程

```cpp
// ==================== 完整的渲染流程 ====================
GPUTexture* RenderPipeline::renderFrameAt(double timestamp) {
    // 步骤1: 解码视频帧
    auto videoFrame = decoder->decodeFrame(timestamp);
    if (!videoFrame) return nullptr;
    
    // 步骤2: 上传到GPU
    auto gpuTexture = renderer->uploadToGPU(videoFrame);
    memoryManager->releaseFrame(videoFrame);
    
    // 步骤3: 应用滤镜
    if (currentClip->hasFilter()) {
        auto filtered = filterEngine->applyFilter(
            gpuTexture,
            currentClip->filter,
            currentClip->filterIntensity
        );
        memoryManager->releaseTexture(gpuTexture);
        gpuTexture = filtered;
    }
    
    // 步骤4: 应用调色
    if (currentClip->hasColorAdjustments()) {
        auto adjusted = colorEngine->adjust(
            gpuTexture,
            currentClip->brightness,
            currentClip->contrast,
            currentClip->saturation,
            currentClip->sharpness,
            currentClip->temperature,
            currentClip->vignette
        );
        memoryManager->releaseTexture(gpuTexture);
        gpuTexture = adjusted;
    }
    
    // 步骤5: 应用特效
    for (auto& effect : currentClip->effects) {
        auto effected = effectEngine->applyEffect(
            gpuTexture,
            effect,
            timestamp
        );
        memoryManager->releaseTexture(gpuTexture);
        gpuTexture = effected;
    }
    
    // 步骤6: 叠加文字
    auto textClips = getActiveTextClipsAt(timestamp);
    for (auto* textClip : textClips) {
        auto overlayed = compositor->overlayText(
            gpuTexture,
            textClip
        );
        memoryManager->releaseTexture(gpuTexture);
        gpuTexture = overlayed;
    }
    
    // 步骤7: 叠加贴纸
    auto stickerClips = getActiveStickerClipsAt(timestamp);
    for (auto* stickerClip : stickerClips) {
        auto overlayed = compositor->overlaySticker(
            gpuTexture,
            stickerClip
        );
        memoryManager->releaseTexture(gpuTexture);
        gpuTexture = overlayed;
    }
    
    // 步骤8: 返回最终纹理
    return gpuTexture;
}
```

---

## 七、Flutter与C++通信设计

### 4.1 通信方式选择

| 通信方式 | 适用场景 | 优缺点 |
|---------|---------|--------|
| **Flutter FFI** | 高频调用、实时预览 | ✅ 性能最优<br>✅ 直接调用<br>❌ 类型转换复杂 |
| **Platform Channel** | 低频调用、复杂数据 | ✅ 类型安全<br>✅ 易于使用<br>❌ 性能开销大 |
| **共享内存** | 视频帧传输 | ✅ 零拷贝<br>✅ 性能极高<br>❌ 实现复杂 |

**建议**：主要使用FFI，视频帧使用共享内存，复杂配置用Platform Channel

### 4.2 FFI接口设计

#### Dart端接口定义
```dart
import 'dart:ffi';
import 'package:ffi/ffi.dart';

// 定义C++函数签名
typedef NativeCreateSession = Int32 Function();
typedef CreateSession = int Function();

typedef NativeAddVideoTrack = Void Function(
  Int32 sessionId,
  Pointer<Utf8> path,
  Double startTime,
  Double duration,
);
typedef AddVideoTrack = void Function(
  int sessionId,
  Pointer<Utf8> path,
  double startTime,
  double duration,
);

// Flutter SDK封装
class VideoRenderSDK {
  late final DynamicLibrary _nativeLib;
  late final CreateSession _createSession;
  late final AddVideoTrack _addVideoTrack;
  
  VideoRenderSDK() {
    // 加载C++库
    _nativeLib = Platform.isAndroid
        ? DynamicLibrary.open('libvideo_render.so')
        : DynamicLibrary.open('video_render.framework/video_render');
    
    // 绑定函数
    _createSession = _nativeLib
        .lookup<NativeFunction<NativeCreateSession>>('createSession')
        .asFunction();
    
    _addVideoTrack = _nativeLib
        .lookup<NativeFunction<NativeAddVideoTrack>>('addVideoTrack')
        .asFunction();
  }
  
  // 创建渲染会话
  int createRenderSession() {
    return _createSession();
  }
  
  // 添加视频轨道
  void addVideoTrack(int sessionId, String path, 
                     double startTime, double duration) {
    final pathPtr = path.toNativeUtf8();
    _addVideoTrack(sessionId, pathPtr, startTime, duration);
    calloc.free(pathPtr);
  }
}
```

#### C++端接口实现
```cpp
// video_render.h
#ifdef __cplusplus
extern "C" {
#endif

// 创建渲染会话
int32_t createSession();

// 添加视频轨道
void addVideoTrack(int32_t sessionId, const char* path, 
                  double startTime, double duration);

// 应用滤镜
void applyFilter(int32_t sessionId, const char* filterType, 
                const char* params);

// 添加文字
void addText(int32_t sessionId, const char* text, 
            const char* style, float x, float y, float w, float h,
            double startTime, double duration);

// 设置预览Surface
void setPreviewSurface(int32_t sessionId, int64_t textureId);

// 开始预览
void startPreview(int32_t sessionId, double position);

// 导出视频
void exportVideo(int32_t sessionId, const char* outputPath, 
                const char* config, void (*progressCallback)(float));

#ifdef __cplusplus
}
#endif
```

### 4.3 数据传输优化

#### 批量指令传输
```dart
class RenderCommandBatch {
  final List<RenderCommand> commands = [];
  
  void add(RenderCommand command) {
    commands.add(command);
  }
  
  // 批量执行，减少FFI调用次数
  Future<void> execute(int sessionId) async {
    final batch = commands.map((c) => c.toMap()).toList();
    final jsonStr = jsonEncode(batch);
    await _sdk.executeBatch(sessionId, jsonStr);
    commands.clear();
  }
}
```

#### 视频帧共享内存传输
```cpp
// C++端：创建共享纹理
class SharedTextureManager {
public:
    // 创建共享纹理供Flutter显示
    int64_t createSharedTexture(int width, int height) {
        #ifdef __APPLE__
        // iOS: 使用CVPixelBuffer + IOSurface
        CVPixelBufferRef pixelBuffer;
        NSDictionary* attributes = @{
            (NSString*)kCVPixelBufferIOSurfacePropertiesKey: @{}
        };
        CVPixelBufferCreate(kCFAllocatorDefault, 
                           width, height,
                           kCVPixelFormatType_32BGRA,
                           (__bridge CFDictionaryRef)attributes,
                           &pixelBuffer);
        return (int64_t)pixelBuffer;
        #else
        // Android: 使用SurfaceTexture
        return createSurfaceTexture(width, height);
        #endif
    }
    
    // 渲染到共享纹理
    void renderToTexture(int64_t textureId, Frame* frame) {
        // GPU渲染到纹理
        gpuRenderer->render(frame, textureId);
    }
};
```

## 五、C++渲染SDK核心模块设计

### 5.1 渲染管线架构

```cpp
// 渲染管线
class RenderPipeline {
private:
    VideoDecoder* decoder;
    GPURenderer* renderer;
    EffectProcessor* effectProcessor;
    Compositor* compositor;
    
public:
    void renderFrame(double timestamp) {
        // 1. 解码视频帧
        auto videoFrame = decoder->decodeFrame(timestamp);
        
        // 2. 应用滤镜
        if (hasFilter()) {
            videoFrame = filterEngine->apply(videoFrame);
        }
        
        // 3. 应用特效
        if (hasEffects()) {
            videoFrame = effectEngine->apply(videoFrame);
        }
        
        // 4. 叠加文字/贴纸
        if (hasOverlays()) {
            videoFrame = overlayEngine->render(videoFrame, timestamp);
        }
        
        // 5. 输出到预览
        outputToPreview(videoFrame);
    }
};
```

### 5.2 内存管理

```cpp
class MemoryManager {
private:
    // 帧缓冲池
    std::queue<FrameBuffer*> frameBufferPool;
    
    // 纹理缓存池
    std::map<int, GPUTexture*> textureCache;
    
    // 内存上限
    size_t maxMemoryUsage = 200 * 1024 * 1024; // 200MB
    size_t currentUsage = 0;
    
public:
    // 获取可用的帧缓冲
    FrameBuffer* getFrameBuffer() {
        if (frameBufferPool.empty()) {
            // 检查内存限制
            if (currentUsage + sizeof(FrameBuffer) > maxMemoryUsage) {
                // 触发内存清理
                cleanupMemory();
            }
            return new FrameBuffer();
        }
        auto buffer = frameBufferPool.front();
        frameBufferPool.pop();
        return buffer;
    }
    
    // 回收帧缓冲
    void recycleFrameBuffer(FrameBuffer* buffer) {
        buffer->reset();
        frameBufferPool.push(buffer);
    }
    
    // 内存清理
    void cleanupMemory() {
        // 清理纹理缓存
        textureCache.clear();
        
        // 清理部分帧缓冲
        while (frameBufferPool.size() > 5) {
            delete frameBufferPool.front();
            frameBufferPool.pop();
        }
    }
};
```

### 5.3 效果处理器

```cpp
// 效果处理基类
class Effect {
public:
    virtual ~Effect() = default;
    virtual void apply(GPUTexture* input, GPUTexture* output, 
                      float intensity) = 0;
};

// 滤镜实现
class FilterEffect : public Effect {
private:
    GPUProgram* program;
    
public:
    void apply(GPUTexture* input, GPUTexture* output, 
              float intensity) override {
        program->use();
        program->setUniform("intensity", intensity);
        program->setTexture("inputTexture", input);
        program->renderTo(output);
    }
};

// 效果链管理
class EffectChain {
private:
    std::vector<std::unique_ptr<Effect>> effects;
    
public:
    void addEffect(std::unique_ptr<Effect> effect) {
        effects.push_back(std::move(effect));
    }
    
    GPUTexture* process(GPUTexture* input) {
        GPUTexture* current = input;
        GPUTexture* temp = nullptr;
        
        for (auto& effect : effects) {
            temp = texturePool->acquire();
            effect->apply(current, temp, 1.0f);
            if (current != input) {
                texturePool->release(current);
            }
            current = temp;
        }
        
        return current;
    }
};
```

## 六、Flutter端实现

### 6.1 状态管理

```dart
import 'package:provider/provider.dart';

// 编辑状态管理
class VideoEditState extends ChangeNotifier {
  final VideoRenderSDK _sdk = VideoRenderSDK();
  int? _sessionId;
  
  // 时间轴数据
  Timeline timeline = Timeline();
  
  // 轨道列表
  List<Track> tracks = [];
  
  // 当前选中的片段
  Clip? selectedClip;
  
  // 当前播放位置
  double currentPosition = 0.0;
  
  // 初始化
  Future<void> initialize() async {
    _sessionId = await _sdk.createRenderSession();
    notifyListeners();
  }
  
  // 添加视频片段
  Future<void> addVideoClip(String path) async {
    // 1. 创建Clip数据模型
    final clip = VideoClip(
      id: generateId(),
      path: path,
      startTime: timeline.duration,
      duration: await getVideoDuration(path),
    );
    
    // 2. 添加到时间轴
    timeline.addClip(clip);
    tracks.firstWhere((t) => t.type == TrackType.video)
          .clips.add(clip);
    
    // 3. 发送渲染指令到C++层
    await _sdk.addVideoTrack(
      _sessionId!,
      path,
      clip.startTime,
      clip.duration,
    );
    
    notifyListeners();
  }
  
  // 应用滤镜
  Future<void> applyFilter(String filterType) async {
    if (selectedClip == null) return;
    
    // 1. 更新数据模型
    selectedClip!.filter = filterType;
    
    // 2. 发送渲染指令
    await _sdk.applyFilter(
      _sessionId!,
      filterType,
      {'clipId': selectedClip!.id},
    );
    
    notifyListeners();
  }
  
  // 添加文字
  Future<void> addText(String text, TextStyle style, 
                       Rect position, double duration) async {
    // 1. 创建文字轨道片段
    final textClip = TextClip(
      id: generateId(),
      text: text,
      style: style,
      position: position,
      startTime: currentPosition,
      duration: duration,
    );
    
    // 2. 添加到文字轨道
    tracks.firstWhere((t) => t.type == TrackType.text)
          .clips.add(textClip);
    
    // 3. 发送渲染指令
    await _sdk.addText(
      _sessionId!,
      text,
      style.toMap(),
      position,
      currentPosition,
      duration,
    );
    
    notifyListeners();
  }
}
```

### 6.2 预览视图实现

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// 预览视图组件
class VideoPreviewView extends StatefulWidget {
  @override
  _VideoPreviewViewState createState() => _VideoPreviewViewState();
}

class _VideoPreviewViewState extends State<VideoPreviewView> {
  int? _textureId;
  final VideoRenderSDK _sdk = VideoRenderSDK();
  
  @override
  void initState() {
    super.initState();
    _initializeTexture();
  }
  
  Future<void> _initializeTexture() async {
    // 创建纹理供C++渲染
    final textureId = await _createTexture();
    
    // 设置到C++渲染SDK
    await _sdk.setPreviewSurface(
      context.read<VideoEditState>().sessionId,
      textureId,
    );
    
    setState(() {
      _textureId = textureId;
    });
  }
  
  Future<int> _createTexture() async {
    // iOS: 使用CVPixelBuffer
    // Android: 使用SurfaceTexture
    if (Platform.isIOS) {
      return await _createIOSTexture();
    } else {
      return await _createAndroidTexture();
    }
  }
  
  @override
  Widget build(BuildContext context) {
    if (_textureId == null) {
      return Center(child: CircularProgressIndicator());
    }
    
    return AspectRatio(
      aspectRatio: 16 / 9,
      child: Texture(textureId: _textureId!),
    );
  }
}
```

### 6.3 时间轴UI实现

```dart
// 时间轴组件
class TimelineView extends StatefulWidget {
  @override
  _TimelineViewState createState() => _TimelineViewState();
}

class _TimelineViewState extends State<TimelineView> {
  double _scale = 1.0;
  double _scrollOffset = 0.0;
  
  @override
  Widget build(BuildContext context) {
    final state = context.watch<VideoEditState>();
    
    return Container(
      height: 200,
      child: Column(
        children: [
          // 时间标尺
          TimeRuler(
            duration: state.timeline.duration,
            scale: _scale,
            offset: _scrollOffset,
          ),
          
          // 轨道列表
          Expanded(
            child: ListView.builder(
              scrollDirection: Axis.horizontal,
              itemCount: state.tracks.length,
              itemBuilder: (context, index) {
                return TrackView(
                  track: state.tracks[index],
                  scale: _scale,
                  onClipSelected: (clip) {
                    state.selectedClip = clip;
                  },
                );
              },
            ),
          ),
          
          // 播放控制
          PlaybackControls(
            isPlaying: state.isPlaying,
            onPlay: () => state.play(),
            onPause: () => state.pause(),
            onSeek: (position) => state.seek(position),
          ),
        ],
      ),
    );
  }
}

// 轨道视图
class TrackView extends StatelessWidget {
  final Track track;
  final double scale;
  final Function(Clip) onClipSelected;
  
  @override
  Widget build(BuildContext context) {
    return Container(
      height: 60,
      child: Row(
        children: track.clips.map((clip) {
          return GestureDetector(
            onTap: () => onClipSelected(clip),
            child: ClipView(
              clip: clip,
              scale: scale,
            ),
          );
        }).toList(),
      ),
    );
  }
}

// 片段视图
class ClipView extends StatelessWidget {
  final Clip clip;
  final double scale;
  
  @override
  Widget build(BuildContext context) {
    final width = clip.duration * scale * 10; // 10 pixels per second
    
    return Container(
      width: width,
      margin: EdgeInsets.all(2),
      decoration: BoxDecoration(
        color: _getColorForClipType(clip.type),
        borderRadius: BorderRadius.circular(4),
        border: Border.all(
          color: clip.isSelected ? Colors.blue : Colors.grey,
          width: clip.isSelected ? 2 : 1,
        ),
      ),
      child: Center(
        child: Text(
          clip.name,
          style: TextStyle(color: Colors.white, fontSize: 12),
          overflow: TextOverflow.ellipsis,
        ),
      ),
    );
  }
  
  Color _getColorForClipType(ClipType type) {
    switch (type) {
      case ClipType.video:
        return Colors.purple;
      case ClipType.audio:
        return Colors.green;
      case ClipType.text:
        return Colors.orange;
      case ClipType.sticker:
        return Colors.pink;
      default:
        return Colors.grey;
    }
  }
}
```

## 七、导出功能实现

### 7.1 Flutter端导出管理

```dart
// 导出管理器
class ExportManager {
  final VideoRenderSDK _sdk = VideoRenderSDK();
  
  // 导出配置
  class ExportConfig {
    final String outputPath;
    final int width;
    final int height;
    final int bitrate;
    final int frameRate;
    final String format; // mp4, mov
    
    Map<String, dynamic> toMap() {
      return {
        'width': width,
        'height': height,
        'bitrate': bitrate,
        'frameRate': frameRate,
        'format': format,
      };
    }
  }
  
  // 导出进度
  Stream<ExportProgress> export(int sessionId, 
                               ExportConfig config) async* {
    // 1. 准备导出
    final outputPath = await _prepareOutputPath(config.format);
    
    // 2. 设置进度回调
    final progressController = StreamController<double>();
    
    // 3. 开始导出（C++层处理）
    _sdk.exportVideo(
      sessionId,
      outputPath,
      config.toMap(),
      (progress) {
        progressController.add(progress);
      },
    );
    
    // 4. 监听进度
    await for (final progress in progressController.stream) {
      yield ExportProgress(
        progress: progress,
        status: progress < 1.0 ? 'processing' : 'completed',
        outputPath: progress >= 1.0 ? outputPath : null,
      );
      
      if (progress >= 1.0) {
        break;
      }
    }
  }
  
  Future<String> _prepareOutputPath(String format) async {
    final directory = await getApplicationDocumentsDirectory();
    final timestamp = DateTime.now().millisecondsSinceEpoch;
    return '${directory.path}/export_$timestamp.$format';
  }
}

// 导出UI
class ExportDialog extends StatefulWidget {
  @override
  _ExportDialogState createState() => _ExportDialogState();
}

class _ExportDialogState extends State<ExportDialog> {
  double _progress = 0.0;
  bool _isExporting = false;
  
  Future<void> _startExport() async {
    setState(() {
      _isExporting = true;
    });
    
    final config = ExportManager.ExportConfig(
      outputPath: '',
      width: 1920,
      height: 1080,
      bitrate: 8000000,
      frameRate: 30,
      format: 'mp4',
    );
    
    final exportManager = ExportManager();
    final state = context.read<VideoEditState>();
    
    await for (final progress in exportManager.export(
      state.sessionId,
      config,
    )) {
      setState(() {
        _progress = progress.progress;
      });
      
      if (progress.status == 'completed') {
        // 导出完成
        Navigator.pop(context, progress.outputPath);
        break;
      }
    }
  }
  
  @override
  Widget build(BuildContext context) {
    return AlertDialog(
      title: Text('导出视频'),
      content: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          if (_isExporting) ...[
            LinearProgressIndicator(value: _progress),
            SizedBox(height: 16),
            Text('${(_progress * 100).toInt()}%'),
          ] else ...[
            Text('准备导出视频'),
            // 导出设置UI
          ],
        ],
      ),
      actions: [
        if (!_isExporting)
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: Text('取消'),
          ),
        if (!_isExporting)
          ElevatedButton(
            onPressed: _startExport,
            child: Text('开始导出'),
          ),
      ],
    );
  }
}
```

### 7.2 C++端导出实现

```cpp
// 导出引擎
class ExportEngine {
private:
    VideoEncoder* encoder;
    AudioEncoder* audioEncoder;
    RenderPipeline* pipeline;
    
public:
    void exportVideo(int sessionId, const char* outputPath, 
                    const ExportConfig& config,
                    std::function<void(float)> progressCallback) {
        // 1. 初始化编码器
        encoder = createVideoEncoder(config);
        audioEncoder = createAudioEncoder(config);
        
        // 2. 创建输出文件
        MediaMuxer muxer(outputPath);
        
        // 3. 获取项目时间轴
        auto project = SessionManager::getProject(sessionId);
        float totalDuration = project->getDuration();
        
        // 4. 逐帧渲染和编码
        float currentTime = 0.0f;
        float frameInterval = 1.0f / config.frameRate;
        
        while (currentTime < totalDuration) {
            // 渲染当前帧
            auto frame = pipeline->renderFrame(currentTime);
            
            // 编码视频帧
            encoder->encode(frame);
            
            // 处理音频
            auto audioSamples = pipeline->getAudioSamples(
                currentTime, frameInterval);
            audioEncoder->encode(audioSamples);
            
            // 更新进度
            float progress = currentTime / totalDuration;
            progressCallback(progress);
            
            currentTime += frameInterval;
        }
        
        // 5. 完成编码
        encoder->finish();
        audioEncoder->finish();
        muxer.finish();
        
        // 回调完成
        progressCallback(1.0f);
    }
    
private:
    VideoEncoder* createVideoEncoder(const ExportConfig& config) {
        #ifdef __APPLE__
        // iOS: 使用VideoToolbox硬件编码
        return new VideoToolboxEncoder(config);
        #else
        // Android: 使用MediaCodec硬件编码
        return new MediaCodecEncoder(config);
        #endif
    }
};
```

## 八、性能优化策略

### 8.1 Flutter层优化

```dart
// 1. 使用const构造函数减少重建
class OptimizedWidget extends StatelessWidget {
  const OptimizedWidget({Key? key}) : super(key: key);
  
  @override
  Widget build(BuildContext context) {
    return const Text('Optimized');
  }
}

// 2. 使用RepaintBoundary隔离重绘区域
class TimelineView extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      child: CustomPaint(
        painter: TimelinePainter(),
      ),
    );
  }
}

// 3. 列表优化
class ClipListView extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemExtent: 100, // 固定高度提升性能
      cacheExtent: 500, // 预缓存
      itemBuilder: (context, index) {
        return ClipItem(index: index);
      },
    );
  }
}
```

### 8.2 C++层优化

```cpp
// 1. 内存池避免频繁分配
template<typename T>
class ObjectPool {
private:
    std::queue<std::unique_ptr<T>> pool;
    std::mutex mutex;
    
public:
    std::unique_ptr<T> acquire() {
        std::lock_guard<std::mutex> lock(mutex);
        if (pool.empty()) {
            return std::make_unique<T>();
        }
        auto obj = std::move(pool.front());
        pool.pop();
        return obj;
    }
    
    void release(std::unique_ptr<T> obj) {
        std::lock_guard<std::mutex> lock(mutex);
        obj->reset();
        pool.push(std::move(obj));
    }
};

// 2. 多线程并行处理
class ParallelProcessor {
private:
    std::thread_pool pool{std::thread::hardware_concurrency()};
    
public:
    void processFrames(std::vector<Frame*> frames) {
        std::vector<std::future<void>> futures;
        
        for (auto* frame : frames) {
            futures.push_back(
                pool.enqueue([frame] {
                    // 并行处理每一帧
                    processFrame(frame);
                })
            );
        }
        
        // 等待所有任务完成
        for (auto& future : futures) {
            future.wait();
        }
    }
};

// 3. GPU纹理缓存
class TextureCache {
private:
    std::unordered_map<std::string, GPUTexture*> cache;
    std::list<std::string> lruList;
    size_t maxSize = 50;
    
public:
    GPUTexture* get(const std::string& key) {
        auto it = cache.find(key);
        if (it != cache.end()) {
            // 移动到LRU列表前端
            lruList.remove(key);
            lruList.push_front(key);
            return it->second;
        }
        return nullptr;
    }
    
    void put(const std::string& key, GPUTexture* texture) {
        if (cache.size() >= maxSize) {
            // 移除最少使用的
            auto lru = lruList.back();
            lruList.pop_back();
            delete cache[lru];
            cache.erase(lru);
        }
        
        cache[key] = texture;
        lruList.push_front(key);
    }
};
```

### 8.3 通信优化

```dart
// 批量操作减少FFI调用
class BatchOperations {
  final List<Map<String, dynamic>> operations = [];
  
  void addOperation(String type, Map<String, dynamic> params) {
    operations.add({
      'type': type,
      'params': params,
    });
  }
  
  Future<void> execute(int sessionId) async {
    if (operations.isEmpty) return;
    
    // 一次FFI调用执行所有操作
    final json = jsonEncode(operations);
    await VideoRenderSDK.executeBatch(sessionId, json);
    operations.clear();
  }
}

// 使用示例
final batch = BatchOperations();
batch.addOperation('addFilter', {'type': 'brightness', 'value': 0.5});
batch.addOperation('addText', {'text': 'Hello', 'x': 100, 'y': 100});
batch.addOperation('setSpeed', {'speed': 2.0});
await batch.execute(sessionId);
```

## 九、错误处理与降级策略

### 9.1 错误处理

```dart
// Flutter端错误处理
class RenderErrorHandler {
  static void handleError(RenderError error) {
    switch (error.type) {
      case RenderErrorType.outOfMemory:
        // 降低预览质量
        VideoRenderSDK.setPreviewQuality(Quality.low);
        // 清理缓存
        VideoRenderSDK.clearCache();
        // 提示用户
        showToast('内存不足，已降低预览质量');
        break;
        
      case RenderErrorType.gpuError:
        // 切换到CPU渲染（降级）
        VideoRenderSDK.setRenderMode(RenderMode.cpu);
        showToast('GPU错误，已切换到软件渲染');
        break;
        
      case RenderErrorType.codecError:
        // 使用软解码
        VideoRenderSDK.setDecoderType(DecoderType.software);
        showToast('硬件解码失败，已切换到软件解码');
        break;
        
      case RenderErrorType.fileNotFound:
        // 提示用户重新选择文件
        showDialog('文件不存在，请重新选择');
        break;
    }
  }
}
```

### 9.2 C++端异常处理

```cpp
// C++端异常处理
class ErrorManager {
public:
    enum ErrorCode {
        SUCCESS = 0,
        OUT_OF_MEMORY = -1,
        GPU_ERROR = -2,
        CODEC_ERROR = -3,
        FILE_NOT_FOUND = -4,
    };
    
    static void setErrorCallback(
        std::function<void(ErrorCode, const char*)> callback) {
        errorCallback = callback;
    }
    
    static void reportError(ErrorCode code, const std::string& message) {
        if (errorCallback) {
            errorCallback(code, message.c_str());
        }
        
        // 记录日志
        Logger::error("Error {}: {}", code, message);
        
        // 尝试恢复
        tryRecover(code);
    }
    
private:
    static void tryRecover(ErrorCode code) {
        switch (code) {
            case OUT_OF_MEMORY:
                // 清理内存
                MemoryManager::getInstance()->cleanupMemory();
                break;
                
            case GPU_ERROR:
                // 重置GPU上下文
                GPUContext::reset();
                break;
                
            case CODEC_ERROR:
                // 切换到软件编解码
                CodecManager::useSoftwareCodec();
                break;
        }
    }
    
    static std::function<void(ErrorCode, const char*)> errorCallback;
};
```

## 十、测试策略

### 10.1 单元测试

```dart
// Flutter端单元测试
import 'package:test/test.dart';

void main() {
  group('VideoEditState Tests', () {
    test('Add video clip updates timeline', () async {
      final state = VideoEditState();
      await state.initialize();
      
      const testPath = 'test_video.mp4';
      await state.addVideoClip(testPath);
      
      expect(state.tracks.isNotEmpty, true);
      expect(state.timeline.duration, greaterThan(0));
    });
    
    test('Apply filter to selected clip', () async {
      final state = VideoEditState();
      await state.initialize();
      
      // 添加片段
      await state.addVideoClip('test.mp4');
      state.selectedClip = state.tracks.first.clips.first;
      
      // 应用滤镜
      await state.applyFilter('brightness');
      
      expect(state.selectedClip!.filter, equals('brightness'));
    });
  });
}
```

### 10.2 集成测试

```dart
// Flutter集成测试
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();
  
  testWidgets('Complete editing workflow', (tester) async {
    // 1. 启动应用
    await tester.pumpWidget(MyApp());
    
    // 2. 选择视频
    await tester.tap(find.text('选择视频'));
    await tester.pumpAndSettle();
    
    // 3. 添加滤镜
    await tester.tap(find.text('滤镜'));
    await tester.tap(find.text('怀旧'));
    await tester.pumpAndSettle();
    
    // 4. 添加文字
    await tester.tap(find.text('文字'));
    await tester.enterText(find.byType(TextField), 'Hello World');
    await tester.tap(find.text('确定'));
    
    // 5. 导出
    await tester.tap(find.text('导出'));
    await tester.pumpAndSettle();
    
    // 验证导出成功
    expect(find.text('导出完成'), findsOneWidget);
  });
}
```

## 十一、部署配置

### 11.1 iOS配置

```yaml
# ios/Podfile
platform :ios, '11.0'

target 'Runner' do
  use_frameworks!
  
  # Flutter相关
  flutter_install_all_ios_pods File.dirname(File.realpath(__FILE__))
  
  # C++渲染SDK
  pod 'VideoRenderSDK', :path => '../video_render_sdk'
end
```

### 11.2 Android配置

```gradle
// android/app/build.gradle
android {
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 33
        
        externalNativeBuild {
            cmake {
                cppFlags '-std=c++17'
                arguments '-DANDROID_STL=c++_shared'
            }
        }
    }
    
    externalNativeBuild {
        cmake {
            path "../video_render_sdk/CMakeLists.txt"
        }
    }
}

dependencies {
    implementation project(':video_render_sdk')
}
```

## 十二、总结

### 12.1 架构优势

1. **清晰的分层设计**
   - Flutter专注UI和轻量级业务逻辑
   - C++处理所有重计算和渲染
   - 职责明确，便于维护

2. **高性能保证**
   - FFI直接调用，低延迟
   - GPU加速渲染
   - 内存池管理，避免频繁分配

3. **跨平台一致性**
   - C++层保证渲染效果一致
   - 统一的API接口
   - 共享核心算法

4. **良好的扩展性**
   - 插件化的效果系统
   - 模块化的架构设计
   - 易于添加新功能

### 12.2 关键技术点

- ✅ Flutter FFI高效通信
- ✅ C++渲染引擎
- ✅ GPU加速（Metal/OpenGL ES）
- ✅ 共享内存视频传输
- ✅ 硬件编解码
- ✅ 内存池管理
- ✅ 批量指令优化
- ✅ 错误处理和降级

### 12.3 性能指标

- 预览帧率：≥ 30fps
- 预览延迟：< 100ms
- 内存占用：< 200MB（编辑时）
- CPU占用：< 30%（预览时）
- 导出速度：接近实时（1x速度）

这个架构充分利用了Flutter的UI优势和C++的性能优势，能够提供流畅的编辑体验和高质量的视频输出。

---

## 十三、架构设计核心要点总结

### 13.1 一张图看懂整个架构

```
用户操作
   ↓
┌─────────────────────────────────────┐
│        Flutter层（UI + 状态）        │
│  • 只存元数据，不存视频数据           │
│  • 轻量级的Clip/Track数据模型         │
│  • 用户操作→生成渲染指令              │
└─────────────────────────────────────┘
   ↓ FFI直接调用（快！）
┌─────────────────────────────────────┐
│      C++ SDK（渲染 + 处理）          │
│  • 解码视频（硬件加速）               │
│  • GPU渲染（Metal/OpenGL/Vulkan）    │
│  • 应用滤镜/特效/调色（Shader）       │
│  • 叠加文字/贴纸（纹理合成）          │
│  • 内存池管理（高效复用）             │
└─────────────────────────────────────┘
   ↓ 输出到共享纹理
┌─────────────────────────────────────┐
│    Flutter Texture Widget           │
│  • 显示C++渲染的视频画面              │
│  • 零拷贝，实时预览                   │
└─────────────────────────────────────┘
```

### 13.2 核心设计决策

| # | 决策 | 原因 | 好处 |
|---|------|------|------|
| 1 | **Flutter做UI，C++做渲染** | 发挥各自优势 | Flutter快速开发UI，C++极致性能 |
| 2 | **FFI通信而非Platform Channel** | 高频调用需要低延迟 | 性能提升10倍以上 |
| 3 | **Flutter只存元数据** | 避免内存占用 | 整个项目数据<1MB |
| 4 | **C++渲染SDK处理所有视频** | 统一管理视频资源 | 内存可控，性能稳定 |
| 5 | **共享纹理显示预览** | 零拷贝传输 | 实时预览无延迟 |
| 6 | **GPU Shader处理效果** | 硬件加速 | 60fps流畅渲染 |
| 7 | **内存池管理** | 避免频繁分配 | 减少GC，降低卡顿 |
| 8 | **硬件编解码** | 系统级优化 | 速度快，功耗低 |

### 13.3 关键数据流（必须理解）

#### 流程1：用户添加滤镜

```
1. 用户点击"美颜滤镜"按钮
   ↓
2. Flutter UI接收事件
   ↓
3. VideoEditState更新数据模型
   selectedClip.filter = "beauty"  // 仅更新元数据
   ↓
4. 通过FFI调用C++ SDK
   _sdk.applyFilter(sessionId, "beauty", {...})
   ↓
5. C++ SDK接收指令
   effectProcessor->applyFilter(...)
   ↓
6. GPU Shader执行滤镜算法
   在GPU上实时处理视频帧
   ↓
7. 渲染结果输出到共享纹理
   ↓
8. Flutter Texture Widget更新显示
   用户看到滤镜效果
```

#### 流程2：视频预览播放

```
1. Flutter发起播放请求
   _sdk.startPreview(sessionId, timestamp)
   ↓
2. C++ SDK开始渲染循环（30fps）
   每33ms渲染一帧
   ↓
3. 对每一帧执行：
   a) 解码视频帧（硬件解码器）
   b) 应用滤镜（GPU Shader）
   c) 应用调色（GPU Shader）
   d) 叠加文字（纹理混合）
   e) 叠加贴纸（纹理混合）
   ↓
4. 输出到共享纹理
   ↓
5. Flutter自动刷新显示
   流畅预览
```

### 13.4 性能保证策略

| 优化点 | 策略 | 效果 |
|--------|------|------|
| **通信效率** | FFI直接调用 | <1ms延迟 |
| **视频解码** | 硬件解码器 | 4K视频实时解码 |
| **渲染速度** | GPU加速 | 60fps渲染 |
| **内存占用** | 内存池+及时释放 | <200MB |
| **预览性能** | 降低分辨率到720p | 30fps流畅预览 |
| **导出速度** | 硬件编码 | 接近实时(1x速度) |

### 13.5 为什么不能用纯Flutter？

| Flutter纯实现的问题 | C++ SDK的解决方案 |
|------------------|------------------|
| ❌ Dart无法高效解码视频 | ✅ 使用系统硬件解码器 |
| ❌ Dart无法直接访问GPU | ✅ Metal/OpenGL直接GPU编程 |
| ❌ Platform Channel性能差 | ✅ FFI直接调用，零开销 |
| ❌ 内存管理不够精确 | ✅ C++精确控制内存 |
| ❌ 无法使用硬件编码器 | ✅ VideoToolbox/MediaCodec |

### 13.6 必须遵守的原则

#### ✅ 必须做的

1. **Flutter层**：
   - ✅ 只存储元数据（路径、时间、参数）
   - ✅ 通过FFI调用C++
   - ✅ 使用Provider管理状态
   - ✅ 用Texture Widget显示预览

2. **C++层**：
   - ✅ 所有视频处理在这里
   - ✅ GPU加速所有渲染
   - ✅ 使用内存池管理
   - ✅ 硬件编解码

#### ❌ 禁止做的

1. **Flutter层**：
   - ❌ 不要加载视频数据到内存
   - ❌ 不要尝试解码视频
   - ❌ 不要做任何图像处理
   - ❌ 不要用Platform Channel传视频数据

2. **C++层**：
   - ❌ 不要保存UI状态
   - ❌ 不要处理用户交互
   - ❌ 不要做界面渲染

### 13.7 开发建议

#### 第一阶段：基础架构（1-2周）
```
任务清单：
□ 搭建Flutter工程和C++ SDK工程
□ 实现FFI桥接层
□ 实现基础的视频解码
□ 实现共享纹理预览
□ 验证：能够播放一个视频
```

#### 第二阶段：核心功能（2-3周）
```
任务清单：
□ 实现滤镜引擎（5-10个基础滤镜）
□ 实现调色功能（亮度/对比度/饱和度）
□ 实现文字叠加
□ 实现贴纸叠加
□ 验证：能够添加效果并预览
```

#### 第三阶段：高级功能（2-3周）
```
任务清单：
□ 实现特效引擎
□ 实现视频变速
□ 实现转场效果
□ 实现视频导出
□ 验证：完整的编辑和导出流程
```

#### 第四阶段：优化（1-2周）
```
任务清单：
□ 性能优化（帧率、内存）
□ 用户体验优化
□ 错误处理完善
□ 兼容性测试
□ 验证：达到性能指标
```

### 13.8 性能指标（必须达到）

| 指标 | 目标值 | 测量方法 |
|------|--------|---------|
| 预览帧率 | ≥30fps | Xcode/Android Profiler |
| 预览延迟 | <100ms | 操作到显示的时间 |
| 内存占用 | <200MB | 编辑时峰值内存 |
| CPU占用 | <30% | 预览时平均CPU |
| 导出速度 | ≥1x | 1分钟视频≤1分钟导出 |
| 启动时间 | <2s | 冷启动到首页 |

### 13.9 常见问题答疑

**Q1: 为什么不直接用FFmpeg？**
A: FFmpeg是CPU处理，性能远不如系统硬件编解码器+GPU渲染。实测4K视频FFmpeg解码20fps，硬件解码60fps。

**Q2: Flutter能不能做一些简单的图像处理？**
A: 不建议。即使简单处理也会占用主线程，导致UI卡顿。所有图像处理都应该在C++层。

**Q3: 共享纹理怎么实现？**
A: iOS用CVPixelBuffer+IOSurface，Android用SurfaceTexture。具体代码见第7章。

**Q4: 如何保证iOS和Android效果一致？**
A: 核心算法全在C++层，Shader也共享。只有GPU调用接口不同（Metal vs OpenGL）。

**Q5: 内存不够怎么办？**
A: 1) 降低预览分辨率 2) 减少缓存帧数 3) 及时释放不用的资源 4) 使用内存池。

### 13.10 技术选型总结

| 技术点 | iOS方案 | Android方案 | 为什么 |
|--------|---------|-------------|--------|
| 视频解码 | VideoToolbox | MediaCodec | 硬件加速 |
| GPU渲染 | Metal | OpenGL ES/Vulkan | 系统推荐 |
| 视频编码 | VideoToolbox | MediaCodec | 硬件加速 |
| 图像处理 | GPU Shader | GPU Shader | 高性能 |
| 内存管理 | 自定义内存池 | 自定义内存池 | 精确控制 |

---

## 🎯 最后的话

这个架构设计的核心思想非常简单：

**Flutter做UI，C++做渲染，FFI做桥梁**

只要理解并坚持这三点，就能构建出高性能的视频编辑应用。

**核心提醒**：
1. 永远不要在Flutter层处理视频数据
2. 永远使用FFI而不是Platform Channel进行高频通信
3. 永远使用GPU加速而不是CPU处理
4. 永远使用内存池而不是频繁分配

祝开发顺利！🚀

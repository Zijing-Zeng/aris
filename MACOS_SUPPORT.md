# macOS 支持说明

本文档总结了为使aris项目支持macOS所做的所有修改。

## 修改概述

aris项目现已完全支持在macOS上编译和运行（仿真模式）。所有修改都保持了与Ubuntu和Windows的兼容性。

## 详细修改列表

### 1. CMakeLists.txt 主要修改

#### 1.0 配置文件模板修复 (config/aris-config.cmake.in)
- **修改原因**: macOS使用Apple ld链接器，不支持GNU ld的`--start-group`和`--end-group`选项
- **修改内容**:
  ```cmake
  # 原来
  if(UNIX)
      set(aris_LIBRARIES -Wl,--start-group ${aris_LIBRARIES} -Wl,--end-group)
  endif(UNIX)

  # 修改后
  if(UNIX AND NOT APPLE)
      # --start-group/--end-group is only needed on Linux with GNU ld
      # macOS uses Apple ld which doesn't support these options
      set(aris_LIBRARIES -Wl,--start-group ${aris_LIBRARIES} -Wl,--end-group)
  endif()
  ```
- **影响**: 这个修复对于在macOS上使用aris库的项目至关重要，否则会出现链接错误

#### 1.1 安装路径配置 (第15-26行)
- **修改原因**: macOS通常使用 `/usr/local` 作为用户安装软件的标准路径
- **修改内容**:
  - macOS: `/usr/local/aris/aris-版本号`
  - Linux: `/usr/aris/aris-版本号` (保持不变)
  - Windows: `C:/aris/aris-版本号` (保持不变)

#### 1.2 编译选项配置 (第33-38行)
- **修改原因**: macOS上-fPIC选项不是必需的
- **修改内容**: 仅在非Apple的UNIX系统上添加-fPIC定义

#### 1.3 依赖库配置 (第43-53行)
- **修改原因**: macOS不需要libatomic、stdc++fs和dl库
- **修改内容**:
  - macOS: 仅链接pthread
  - Linux: atomic、pthread、stdc++fs、dl
  - Windows: ws2_32

#### 1.4 实时定时器配置 (第55-85行)
- **修改原因**: macOS不支持实时系统（Xenomai、RT_PREEMPT）
- **修改内容**:
  - macOS: 强制使用NON模式（非实时）
  - Linux: 支持NON/RT_PREEMT/XENOMAI3
  - Windows: 仅支持NON

#### 1.5 EtherCAT配置 (第87-117行)
- **修改原因**: macOS不支持EtherLab实时EtherCAT驱动
- **修改内容**:
  - macOS: 强制使用SIMULATION模式
  - Linux: 支持SIMULATION/ETHERLAB
  - Windows: 仅支持SIMULATION

### 2. 源代码修改

#### 2.1 socket.cpp 和 socket_multi_io.cpp
- **现有代码已包含macOS兼容性**
- 处理了以下差异:
  ```cpp
  #ifndef SOL_TCP
  #define SOL_TCP IPPROTO_TCP
  #endif

  #ifndef TCP_KEEPIDLE
  #ifdef TCP_KEEPALIVE
  #define TCP_KEEPIDLE TCP_KEEPALIVE
  #endif
  #endif
  ```

#### 2.2 rt_timer.cpp
- **现有代码已包含完善的跨平台支持**
- 使用编译期宏选择实现:
  - `ARIS_USE_XENOMAI3`: Xenomai实时系统
  - `ARIS_USE_RT_PREEMT`: RT_PREEMPT实时系统
  - 默认: 标准C++ chrono/thread (适用于macOS、Windows、普通Linux)

### 3. 示例项目修改

#### 3.1 sh/demo/CMakeLists.txt
- **修改原因**: demo项目需要适配macOS的依赖库
- **修改内容**:
  - macOS: 移除stdc++fs依赖
  - 添加对Xenomai和EtherLab的平台检查，避免在macOS上误用

### 4. 文档更新

#### 4.1 README.md
- 新增macOS安装章节
- 包含详细的安装步骤和注意事项
- 说明macOS仅支持仿真模式的限制

## 平台兼容性矩阵

| 功能          | Windows | macOS | 普通Linux | 实时Linux |
| ------------- | ------- | ----- | --------- | --------- |
| 编译构建      | ✅       | ✅     | ✅         | ✅         |
| 机器人建模    | ✅       | ✅     | ✅         | ✅         |
| 仿真          | ✅       | ✅     | ✅         | ✅         |
| 运动学/动力学 | ✅       | ✅     | ✅         | ✅         |
| Socket通信    | ✅       | ✅     | ✅         | ✅         |
| 实时定时器    | ❌       | ❌     | ❌         | ✅         |
| EtherCAT      | ❌       | ❌     | ❌         | ✅         |

## macOS编译安装步骤

```bash
# 1. 安装必要工具
xcode-select --install
brew install cmake

# 2. 克隆或下载aris源码
cd /path/to/aris

# 3. 编译和安装
mkdir build
cd build
cmake ..
make -j4
sudo make install
```

## 测试建议

建议在以下场景测试:
1. ✅ 机器人建模和仿真（核心功能）
2. ✅ 运动学和动力学计算
3. ✅ Socket网络通信
4. ✅ 命令解析器
5. ✅ 各种demo程序

**不需要测试**: 实时控制和EtherCAT通信（这些功能在macOS上被明确禁用）

## 技术说明

### 为什么macOS不支持实时功能？
1. **实时内核**: macOS不提供Xenomai或RT_PREEMPT等实时内核扩展
2. **EtherCAT驱动**: EtherLab的EtherCAT驱动需要内核模块支持，macOS不支持
3. **设计定位**: macOS版本定位为开发、仿真和测试环境，不用于实际控制

### 第三方库兼容性
- **mongoose**: 已包含`__APPLE__`宏处理
- **sqlite3**: 已包含完善的macOS支持
- **tinyxml2**: 跨平台库，无需特殊处理

## 后续维护建议

1. 保持CMakeLists.txt中的平台判断逻辑清晰
2. 新增平台相关代码时，始终考虑三个平台：Windows、Linux、macOS
3. 使用标准C++17特性，避免平台特定API
4. 对于必需的平台API（如socket、pthread），使用编译期宏隔离

## 已知限制

1. **实时性能**: macOS版本无法保证实时性能
2. **硬件控制**: 无法使用EtherCAT等实时总线控制硬件
3. **精确定时**: 使用标准sleep函数，精度受操作系统调度影响

## 联系与贡献

如果在macOS上遇到编译或运行问题，请提供:
- macOS版本
- Xcode/Clang版本
- CMake版本
- 完整的错误日志

---
**修改日期**: 2025-01-18
**修改人**: AI Assistant
**测试平台**: macOS



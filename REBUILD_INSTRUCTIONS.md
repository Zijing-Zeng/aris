# 修复macOS链接器问题 - 重新安装说明

## 问题说明

macOS使用Apple ld链接器，不支持GNU ld的 `--start-group` 和 `--end-group` 选项。
已修复 `config/aris-config.cmake.in` 文件，现在需要重新安装aris。

## 已完成的修改

✅ 修改了 `config/aris-config.cmake.in` 第8-10行
- 原来：`if(UNIX)`
- 现在：`if(UNIX AND NOT APPLE)`

这样macOS就不会添加这些GNU ld特有的选项了。

## 重新安装步骤

请在终端执行以下命令：

```bash
# 1. 进入build目录
cd /Users/zzj/Desktop/SynSpace/project/aris/build

# 2. 重新配置（已经完成）
# cmake ..

# 3. 编译（已经完成）
# make -j4

# 4. 重新安装（需要你手动执行）
sudo make install
```

## 验证安装

安装完成后，检查新的配置文件：

```bash
cat /usr/local/aris/aris-2.3.13.250402/share/aris/cmake/aris-config.cmake | grep -A2 "if(UNIX"
```

应该看到：
```cmake
if(UNIX AND NOT APPLE)
	# --start-group/--end-group is only needed on Linux with GNU ld
	# macOS uses Apple ld which doesn't support these options
	set(aris_LIBRARIES -Wl,--start-group ${aris_LIBRARIES} -Wl,--end-group)
endif()
```

## 重新构建你的项目

安装完成后，清理并重新构建你的项目：

```bash
cd /Users/zzj/Desktop/SynSpace/project/human_plan/test_aris_plan/test2/build
rm -rf *
cmake ..
make
```

这次应该能成功编译链接了！

## 技术说明

### 为什么需要 --start-group 和 --end-group？

在Linux上，这些选项告诉GNU ld链接器多次扫描库文件以解决循环依赖。

### 为什么macOS不需要？

Apple的ld链接器默认就会多次扫描库文件，不需要显式指定这些选项。而且它根本不支持这些选项，使用会导致链接错误。

### 其他可能的解决方案

如果不想修改aris源码，也可以在你的项目CMakeLists.txt中手动处理：

```cmake
if(APPLE)
    # 移除GNU ld特有的选项
    string(REPLACE "-Wl,--start-group" "" aris_LIBRARIES "${aris_LIBRARIES}")
    string(REPLACE "-Wl,--end-group" "" aris_LIBRARIES "${aris_LIBRARIES}")
endif()
```

但修改aris源码是更好的解决方案，因为它能让所有使用aris的macOS项目受益。


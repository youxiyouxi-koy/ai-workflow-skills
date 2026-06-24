# Modern C++ Starter Workflow Skill

## 概述

**Modern C++ Starter** 是一个完整的现代 C++ 项目模板，集成了 CMake、测试框架、CI/CD、代码检查和自动文档生成。本 Skill 提供完整的工作流程指导。

---

## 核心功能模块

### 1. 项目初始化阶段

**目标**：快速搭建现代 C++ 项目的基础框架

**步骤**：
1. Fork 或使用该模板创建新仓库
   ```
   https://github.com/TheLartians/ModernCppStarter
   ```

2. 重命名项目（替换所有 "Greeter" 为你的项目名）
   - 修改 `CMakeLists.txt` 中的项目名
   - 重命名 `include/greeter/` 为 `include/yourproject/`
   - 更新所有 `#include` 语句

3. 项目结构说明
   ```
   your-project/
   ├── include/yourproject/    # 库的公共头文件
   ├── source/                 # 库的实现文件
   ├── standalone/             # 可执行程序（如有）
   ├── test/                   # 单元测试
   ├── documentation/          # API 文档源
   ├── cmake/                  # CMake 工具脚本
   │   ├── CPM.cmake          # 依赖管理
   │   ├── Format.cmake       # 代码格式化
   │   └── tools.cmake        # 额外工具配置
   └── .github/workflows/      # CI/CD 自动化
   ```

---

### 2. 构建与编译阶段

**目标**：使用现代 CMake 实现跨平台编译

#### 2.1 单个目标构建

**库构建**：
```bash
cmake -S . -B build
cmake --build build
```

**测试构建**：
```bash
cmake -S test -B build/test
cmake --build build/test
CTEST_OUTPUT_ON_FAILURE=1 cmake --build build/test --target test
```

**可执行程序构建**：
```bash
cmake -S standalone -B build/standalone
cmake --build build/standalone
./build/standalone/YourProject --help
```

#### 2.2 一次性构建所有目标

**用于 IDE 完整支持**：
```bash
cmake -S all -B build
cmake --build build
```

---

### 3. 代码质量检查阶段

**目标**：确保代码符合规范和最佳实践

#### 3.1 代码格式化

**查看格式更改**：
```bash
cmake -S test -B build/test
cmake --build build/test --target format
```

**应用格式修复**：
```bash
cmake --build build/test --target fix-format
```

**依赖项安装**（仅需一次）：
```bash
pip install clang-format==14.0.6 cmake_format==0.6.11 pyyaml
```

#### 3.2 静态代码分析

**启用单个分析器**：
```bash
# clang-tidy
cmake -S test -B build/test -DUSE_STATIC_ANALYZER=clang-tidy
cmake --build build/test

# cppcheck
cmake -S test -B build/test -DUSE_STATIC_ANALYZER=cppcheck

# include-what-you-use
cmake -S test -B build/test -DUSE_STATIC_ANALYZER=iwyu
```

**启用多个分析器**：
```bash
cmake -S test -B build/test -DUSE_STATIC_ANALYZER="clang-tidy;cppcheck"
cmake --build build/test
```

**传递自定义参数**：
```bash
cmake -S test -B build/test \
  -DUSE_STATIC_ANALYZER=clang-tidy \
  -DCLANG_TIDY_ARGS="-checks=*,-fuchsia-*"
```

---

### 4. 测试与覆盖率阶段

**目标**：确保代码质量和可靠性

#### 4.1 运行测试

```bash
# 构建测试
cmake -S test -B build/test
cmake --build build/test

# 运行所有测试
CTEST_OUTPUT_ON_FAILURE=1 cmake --build build/test --target test

# 或直接运行测试可执行文件
./build/test/YourProjectTests
```

#### 4.2 代码覆盖率分析

**启用覆盖率**：
```bash
cmake -S test -B build/test -DENABLE_TEST_COVERAGE=1
cmake --build build/test
CTEST_OUTPUT_ON_FAILURE=1 cmake --build build/test --target test
```

**上传到 Codecov**：
1. 获取项目的 Codecov 令牌
2. 在 GitHub 仓库设置中添加 `CODECOV_TOKEN` 密钥
3. CI/CD 工作流自动上传覆盖率数据

---

### 5. 内存检查与调试阶段

**目标**：检测内存泄漏和未定义行为

#### 5.1 Sanitizers 配置

**地址检查（推荐用于调试）**：
```bash
cmake -S test -B build/test -DUSE_SANITIZER=Address
cmake --build build/test
```

**内存检查**：
```bash
cmake -S test -B build/test -DUSE_SANITIZER=Memory
cmake --build build/test
```

**未定义行为检查**：
```bash
cmake -S test -B build/test -DUSE_SANITIZER=Undefined
cmake --build build/test
```

**线程检查**：
```bash
cmake -S test -B build/test -DUSE_SANITIZER=Thread
cmake --build build/test
```

**多个 Sanitizers**：
```bash
cmake -S test -B build/test -DUSE_SANITIZER="Address;Undefined"
cmake --build build/test
```

#### 5.2 编译缓存优化

**启用 Ccache 加速构建**：
```bash
cmake -S all -B build -DUSE_CCACHE=ON
cmake --build build
```

---

### 6. 文档生成与发布阶段

**目标**：自动生成 API 文档并发布到 GitHub Pages

#### 6.1 本地构建文档

**手动生成**：
```bash
cmake -S documentation -B build/doc
cmake --build build/doc --target GenerateDocs
# 查看文档
open build/doc/doxygen/html/index.html
```

**依赖项**（仅需一次）：
```bash
pip install jinja2 pygments
# 并安装 Doxygen
brew install doxygen  # macOS
# 或 apt-get install doxygen  # Ubuntu
```

#### 6.2 自动发布工作流

**触发条件**：创建 GitHub Release 时自动触发
1. 文档自动生成
2. 发布到 GitHub Pages
3. 可在以下地址查看：
   ```
   https://yourusername.github.io/your-project/
   ```

**配置步骤**：
1. 启用 GitHub Pages（Settings > Pages）
2. 选择 "Deploy from a branch"
3. 选择 `gh-pages` 分支和 `root` 目录

---

### 7. 依赖管理阶段

**目标**：使用 CPM.cmake 管理外部依赖

#### 7.1 添加依赖

**在 CMakeLists.txt 中添加**：
```cmake
include(cmake/CPM.cmake)

# 示例：添加 fmt 库
CPMAddPackage(
  NAME fmt
  GIT_TAG 12.1.0
  GITHUB_REPOSITORY fmtlib/fmt
  OPTIONS "FMT_INSTALL YES"
)

# 链接到你的项目
target_link_libraries(${PROJECT_NAME} PRIVATE fmt::fmt)
```

#### 7.2 离线构建

**设置缓存目录**：
```bash
export CPM_SOURCE_CACHE=$HOME/.cache/CPM
cmake -S all -B build
cmake --build build
```

**优点**：
- 依赖只下载一次
- 支持浅克隆
- 支持离线构建（依赖已缓存）

---

### 8. CI/CD 自动化阶段

**目标**：在 GitHub Actions 上自动测试和部署

#### 8.1 自动工作流

**包含的工作流**：
- ✅ **MacOS** - 在 macOS 上构建和测试
- ✅ **Windows** - 在 Windows 上构建和测试
- ✅ **Ubuntu** - 在 Linux 上构建和测试
- ✅ **Style** - 检查代码格式和风格
- ✅ **Install** - 验证安装目标
- ✅ **Codecov** - 上传代码覆盖率

#### 8.2 工作流配置

**位置**：`.github/workflows/` 目录

**主要配置**：
```yaml
# 触发条件
on:
  push:
    branches: [main, develop]
  pull_request:

# 运行平台
runs-on: ubuntu-latest  # macos-latest, windows-latest

# 构建步骤
- name: Configure
  run: cmake -S all -B build -DENABLE_TEST_COVERAGE=1

- name: Build
  run: cmake --build build

- name: Test
  run: CTEST_OUTPUT_ON_FAILURE=1 cmake --build build --target test

- name: Upload Coverage
  run: bash <(curl -s https://codecov.io/bash)
```

---

### 9. 安装与分发阶段

**目标**：打包库供其他项目使用

#### 9.1 本地安装

```bash
cmake -S . -B build
cmake --build build
cmake --install build --prefix /usr/local
```

#### 9.2 在其他项目中使用

**通过 find_package**：
```cmake
find_package(YourProject 1.0 REQUIRED CONFIG)
target_link_libraries(my_target PRIVATE YourProject::YourProject)
```

#### 9.3 版本管理

自动生成版本头文件：
```cpp
// yourproject/version.h
#define YOURPROJECT_VERSION_MAJOR 1
#define YOURPROJECT_VERSION_MINOR 0
#define YOURPROJECT_VERSION_PATCH 0
```

---

## 完整工作流程示例

### 场景：启动新项目并提交首个版本

```bash
# 1️⃣ 从模板创建项目
git clone https://github.com/TheLartians/ModernCppStarter.git my-awesome-lib
cd my-awesome-lib

# 2️⃣ 修改项目名称
# 编辑 CMakeLists.txt, 重命名 include/greeter -> include/awesome/

# 3️⃣ 编写源代码
# 编辑 source/ 和 include/awesome/ 目录

# 4️⃣ 完整构建和测试
cmake -S all -B build
cmake --build build
./build/test/AwesomeLibTests

# 5️⃣ 代码格式检查
cmake --build build --target fix-format

# 6️⃣ 静态分析
cmake -S test -B build/test -DUSE_STATIC_ANALYZER=clang-tidy
cmake --build build/test

# 7️⃣ 代码覆盖率
cmake -S test -B build/test -DENABLE_TEST_COVERAGE=1
cmake --build build/test
CTEST_OUTPUT_ON_FAILURE=1 cmake --build build/test --target test

# 8️⃣ 生成文档
cmake -S documentation -B build/doc
cmake --build build/doc --target GenerateDocs

# 9️⃣ 提交代码
git add .
git commit -m "feat: initial awesome-lib implementation"
git push origin main

# 🔟 创建 Release（触发自动文档发布）
git tag v1.0.0
git push origin v1.0.0
```

---

## 常见问题与解决方案

### Q1: 如何创建只有头文件的库？

**A**：修改 CMakeLists.txt：
```cmake
# 改为 INTERFACE 库
add_library(${PROJECT_NAME} INTERFACE)
set_target_properties(${PROJECT_NAME} PROPERTIES CXX_STANDARD 17)

# 使用 PUBLIC 改为 INTERFACE
target_link_libraries(${PROJECT_NAME} INTERFACE fmt::fmt)
target_include_directories(${PROJECT_NAME} INTERFACE ...)
```

### Q2: 如何移除不需要的组件（如 standalone）？

**A**：
```bash
# 删除目录
rm -rf standalone/

# 删除工作流
rm .github/workflows/standalone.yml

# 从 all/CMakeLists.txt 中删除该行
# add_subdirectory(${CMAKE_CURRENT_LIST_DIR}/../standalone ...)
```

### Q3: 如何离线构建？

**A**：
```bash
# 第一次（有网络）
export CPM_SOURCE_CACHE=$HOME/.cache/CPM
cmake -S all -B build
cmake --build build

# 之后可以离线使用，依赖已缓存
```

### Q4: 如何集成其他 C++ 库？

**A**：在 CMakeLists.txt 中使用 CPM：
```cmake
CPMAddPackage(
  NAME Boost
  VERSION 1.80.0
  GITHUB_REPOSITORY boostorg/boost
  GIT_TAG boost-1.80.0
)
```

---

## 快速参考命令

| 任务 | 命令 |
|------|------|
| 构建库 | `cmake -S . -B build && cmake --build build` |
| 构建并测试 | `cmake -S all -B build && cmake --build build && ./build/test/*Tests` |
| 检查格式 | `cmake --build build/test --target format` |
| 修复格式 | `cmake --build build/test --target fix-format` |
| 运行分析 | `cmake -S test -B build/test -DUSE_STATIC_ANALYZER=clang-tidy && cmake --build build/test` |
| 启用覆盖率 | `cmake -S test -B build/test -DENABLE_TEST_COVERAGE=1 && cmake --build build/test` |
| 内存检查 | `cmake -S test -B build/test -DUSE_SANITIZER=Address && cmake --build build/test` |
| 生成文档 | `cmake -S documentation -B build/doc && cmake --build build/doc --target GenerateDocs` |
| 安装库 | `cmake --install build --prefix /usr/local` |
| 一键清理 | `rm -rf build/` |

---

## 最佳实践

1. ✅ **始终在 `all` 目录中构建** - 让 IDE 看到全景
2. ✅ **每次提交前运行** `fix-format` - 保持代码风格统一
3. ✅ **在提交前运行静态分析** - 捕获潜在问题
4. ✅ **为所有公共 API 编写测试** - 覆盖率目标 ≥ 80%
5. ✅ **使用 Sanitizers 进行调试** - 及时发现内存问题
6. ✅ **定期创建 Release** - 自动发布文档
7. ✅ **使用 CPM 管理依赖** - 保持可重现性

---

## 相关资源

- 📖 [现代 CMake 最佳实践](https://pabloariasal.github.io/2018/02/19/its-time-to-do-cmake-right/)
- 📖 [CPM.cmake 文档](https://github.com/TheLartians/CPM.cmake)
- 📖 [Doxygen 文档](https://www.doxygen.nl)
- 📖 [GitHub Actions 文档](https://docs.github.com/en/actions)
- 🔗 [ModernCppStarter 仓库](https://github.com/TheLartians/ModernCppStarter)

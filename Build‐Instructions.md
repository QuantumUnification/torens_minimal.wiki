下面给出 **Build-Instructions** 一整页 Markdown，依旧「复制→粘贴→Save」就能上线。  
按 **零依赖 → Python → C++ → Rust → 常见报错** 顺序写，**新手也能 1 分钟走完**。

```markdown
# Build Instructions

## 0 要求 / Requirements
| 工具链 | 最低版本 | 备注 |
|---|---|---|
| Python | 3.8 | 零依赖，开箱即用 |
| C++    | 17  | 需 CMake ≥ 3.14 |
| Rust   | 1.70| 无第三方 crate |

---

## 1 Python 参考实现（30 秒）
```bash
git clone https://github.com/YOUR_ID/torens_minimal.git
cd torens_minimal
python lorenz_demo.py        # 立刻出图
```
**无 pip 安装步骤**，仓库里 `torens.py` 即单文件库。

---

## 2 C++ 生产分支（2 分钟）
```bash
git checkout cpp_dev              # 已含 CMakeLists.txt
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
./bench/lorenz_bench              # 性能对比结果自动输出
```
默认安装到 `./install`；如需系统路径：
```bash
cmake .. -DCMAKE_INSTALL_PREFIX=/usr/local
sudo make install
```
头文件 `torens/torens.hpp`，使用示例见 `cpp/examples/lorenz.cpp`。

---

## 3 Rust（社区版，可选）
```bash
git checkout rust_dev
cargo build --release
cargo run --example lorenz        # 运行 1000 步演示
```
静态链接，单文件可执行 `target/release/examples/lorenz`。

---

## 4 常见编译错误 & 解决
| 报错信息 | 原因 | 一键修复 |
|---|---|---|
`CMake too old` | < 3.14 | `pip install --user cmake` |
`cargo: rust edition 2021` | 工具链老 | `rustup update` |
Python `ModuleNotFoundError` | 把 `torens.py` 放同目录或 `pip install -e .` |

---

## 5 运行测试套件
```bash
# Python
python -m pytest tests/

# C++
ctest --test-dir build

# Rust
cargo test
```
全部绿色 ✅ 即可放心提 PR。

---

## 6 交叉编译提示
- **ARM64**: `cmake .. -DCMAKE_TOOLCHAIN_FILE=cmake/aarch64-linux-gnu.cmake`  
- **Windows MSVC**: 用 `cmake .. -G "Visual Studio 17 2022"` 然后打开 `.sln`

---

» 返回 [Home](Home)



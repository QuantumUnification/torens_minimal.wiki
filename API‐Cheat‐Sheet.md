下面给出「API-Cheat-Sheet」一整页 Markdown，**连代码带注释**都写好了——  
**复制 → 粘贴 → Save Page** 即可一键上线。

```markdown
# API-Cheat-Sheet  
一页速查，5 分钟上手 TORENS（Python 版）

---

## 1. 创建数值
```python
from torens import T          # 单文件 torens.py 已在仓库根目录

x = T(3.14159, star=0, s=2048, history="x0")   # 普通量
y = T(0.0,     star=3, s=1024, history="zero_div")  # 高危零
```
参数顺序：  
`T(value, star, precision, history_string)`

star 等级（int）：  
0 ·  1 *  2 ~  3 ?  
越低越“安全”。

---

## 2. 四则运算（全自动历史+精度）
```python
z = x + y            # 历史拼接，精度自动降级
z = x - y
z = x * y
z = x / y            # 若 y=0 会生成符号零，不抛异常
```

---

## 3. 只读属性
```python
z.v        # float → 当前数值
z.star     # int   → 不确定等级
z.s        # int   → 精度（实际用 2^-s 当作误差界）
z.h        # str   → 完整历史表达式
```

---

## 4. 常用工具函数
```python
T.concat(a, b)       # 手工合并历史，返回新 T
z.hash()             # 返回 z.h 的 SHA256 前 8 字符，方便对比
z.estimate_error()   # 返回 float，估算绝对误差上界 ≈ 2^-z.s
T.lyapunov_step(x, f, dt)  # 针对混沌迭代自动降精度（见 lorenz_demo.py）
```

---

## 5. 一行代码混沌实验
```python
from torens import T
x, y, z = T(0.,0,2048,"x"), T(1.,0,2048,"y"), T(1.05,0,2048,"z")
for i in range(1000):
    nx = x + (y - x) * 0.01
    ny = y + (28*x - y - x*z) * 0.01
    nz = z + (x*y - 8*z/3) * 0.01
    x, y, z = nx, ny, nz
print(x.hash())        # 64 位历史指纹
```

---

## 6. 性能提示
- 纯 Python 参考实现偏重可读性；**生产请用 cpp_dev 分支**  
- 历史字符串累积会膨胀，调用 `z.compress()` 可哈希化长表达式（lossy）

---

## 7. 最小依赖安装
```bash
pip install -r requirements.txt   # 目前为空，真正生产可看 cpp/rust 分支
```

---

## 8. 一页 PDF 下载
[API-Cheat-Sheet.pdf](https://github.com/YOUR_ID/torens_minimal/raw/wiki/API-Cheat-Sheet.pdf) （自动生成，同步更新）

---

» 返回 [Home](Home)
```

保存后，读者打开 Wiki 就能**“一眼复制、立刻跑通”**——这就是最实用的 Cheat-Sheet。
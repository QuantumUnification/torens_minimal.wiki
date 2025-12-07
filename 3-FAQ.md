# FAQ · 常见问题

---
Q1: 我只是学生，30 分钟能跑起来吗？  
A:  能！装好 Python≥3.8 → `python lorenz_demo.py` → 出图即成功。

---
Q2: 必须 Linux 吗？  
A:  跨平台，Windows / macOS / Linux 均已测，零依赖。

---
Q3: 历史字符串会无限膨胀吗？  
A:  默认 2048 步后自动 `compress()` 成 64 位哈希，内存占用 <5 MB。

---
Q4: 精度 4096 级是不是噱头？  
A:  可手动降 `s=256`，误差仍优于 `float64`；级数留给量子级场景。

---
Q5: 和 IEEE-754 能比速度吗？  
A:  纯 Python 版慢 3-4×，C++ 分支快 1.2×；换分支即可。

---
Q6: 商用要不要付费？  
A:  代码 MIT 开源，**专利部分**另谈；联系作者拿 FTO 报告。

---
Q7: 如何贡献代码？  
A:  Fork → 改 → Push → PR，**任何语言实现都欢迎**。

---
Q8: 找不到作者怎么办？  
A:  提 Issue 或发邮件 `yourname@domain.com`，48 h 内必回复。

---
» 返回 [Home](Home)
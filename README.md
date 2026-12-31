<div align="center">

# 🐍✨ Python 刷题题库 ✨🐍

### 🎓 大学期末 / 机考复习 · 244 道题 · 分难度闯关 🎓

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Questions](https://img.shields.io/badge/题目总数-244-FF6B6B?style=for-the-badge)
![Verified](https://img.shields.io/badge/参考答案-全部实跑验证-4ECDC4?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-FFE66D?style=for-the-badge)

🌱 入门 107 题 &nbsp;·&nbsp; 🔥 进阶 85 题 &nbsp;·&nbsp; 💀 挑战 52 题

</div>

---

## 📊 题型分布

| 题型 | 数量 | 说明 |
|---|---:|---|
| ✅ 选择题 | 93 | 点选即判对错，附解析 |
| ✏️ 程序填空 | 45 | 补全 `____` 处代码 |
| 🐛 程序改错 | 32 | 找出并改正一处错误 |
| 💻 程序设计 | 62 | 从零编写完整程序 |
| 🐢 Turtle 绘图 | 12 | 本地 IDLE 运行看图 |
| **合计** | **244** | 含原复习题 28 道 |

## 🎯 难度板块

- 🌱 **入门（107）**：变量、运算符、条件、循环、字符串、列表、字典基础
- 🔥 **进阶（85）**：函数与作用域、推导式、排序、集合、异常处理、文件、类基础、标准库
- 💀 **挑战（52）**：闭包、装饰器、生成器、递归与算法、动态规划、类与继承、位运算

## 🚀 怎么用

**在线刷题（推荐，不用部署）**：直接打开 👉 https://lyon-leey.github.io/python-review/ 即可刷题。非选择题点「▶ 运行并判题」，代码就在浏览器里运行（Pyodide，首次运行需下载几 MB 运行环境），`input()` 从页面上的标准输入框逐行读，输出会自动和期望输出比对，对了自动标记完成。你的代码和进度都保存在浏览器里（localStorage），刷新不丢。Turtle 题浏览器里没有图形窗口，在线只能做语法检查，看图效果请复制到本地 IDLE 运行。

**本地刷题**：

```bash
git clone https://github.com/Lyon-leey/python-review.git
cd python-review
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

> ⚠️ 不要直接双击 `index.html`，浏览器会拦截读取 `questions.json`；用上面的本地服务器或 GitHub Pages 打开。

页面功能：🔍 搜索题目/考点 · 🎚️ 按难度和题型筛选 · ▶️ 浏览器内运行 Python 并自动判题 · 👀 参考答案默认隐藏 · ✔️ 标记完成看进度条 · ⬅️➡️ 上一题/下一题。

## 🧪 答案靠谱吗

靠谱。每道编程题的参考答案都用 Python 实际运行过并记录了示例输出，选择题答案逐题计算核对，Turtle 代码通过语法编译检查（图形效果在本地 IDLE 查看）。验证结果：**244 题全部通过，0 失败**。

## 📚 题目来源说明

考点与题型参考了各高校《Python 程序设计》期末考试大纲、样题与机考系统（单选 / 程序填空 / 程序改错 / 程序设计 / Turtle 绘图的常见结构），包括字符串格式化、循环 `else`、数据结构操作、函数参数与作用域、异常与文件、标准库等高频考点。题目均为按考点编写的同类型原创题，未照抄任何学校题库原文；其中 28 道来自作者自己的课程复习题。

## 📁 文件说明

| 文件 | 说明 |
|---|---|
| `index.html` | 刷题页面（单文件，含样式与逻辑） |
| `questions.json` | 244 道题数据（题干、选项、参考答案、示例输入输出） |

<div align="center">

⭐ 觉得有用就点个 Star 吧 ⭐

*Made with ❤️ for Python learners*

</div>

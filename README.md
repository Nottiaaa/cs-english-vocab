<!--
  README for cs-english-vocab
  Keep this page focused on the learning experience, vocabulary scope and usage.
-->

<div align="center">

# 计算机专业英语 · 复试词汇

**面向计算机专业复试的轻量级英语词汇学习工具**

从专业范文中整理高频术语与表达，用速刷、回忆和练习，把“见过”变成“记住”。

<p>
  <a href="https://nottiaaa.github.io/cs-english-vocab/"><strong>打开在线学习页面 →</strong></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Language-中文和英文-2f6f58?style=flat-square" alt="Language">
  <img src="https://img.shields.io/badge/Platform-Web-4263a6?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/No%20install-静态网页-777777?style=flat-square" alt="No install">
  <a href="https://github.com/Nottiaaa/cs-english-vocab/stargazers"><img src="https://img.shields.io/github/stars/Nottiaaa/cs-english-vocab?style=flat-square&color=e3a23b" alt="GitHub stars"></a>
  <a href="https://github.com/Nottiaaa/cs-english-vocab/commits/main"><img src="https://img.shields.io/github/last-commit/Nottiaaa/cs-english-vocab?style=flat-square" alt="Last commit"></a>
</p>

</div>

---

## 项目简介

这是一个为**计算机专业英语学习与研究生复试准备**整理的词汇学习页面。

词库围绕计算机与人工智能相关主题，从专业英语范文及配套生词表中提取词条，并补充中文释义和语境例句。页面采用纯静态实现，打开浏览器即可使用，无需注册、安装或配置环境。

## 词库概览

<div align="center">

| 4 个学习日 | 20 篇范文 | 203 个去重词条 |
|:---:|:---:|:---:|
| Day 01–04 | 每天 5 篇 | 合并重复词项 |

</div>

| 学习日 | 主题 | 词条数（按篇去重后） |
|:---|:---|---:|
| Day 01 | 大模型与推理 | 58 |
| Day 02 | 智能体、AI 安全与对齐 | 52 |
| Day 03 | 机器学习系统与高效计算 | 50 |
| Day 04 | 计算机视觉、图形与成像 | 49 |
| **合计** | **20 篇范文** | **203** |

> 每天包含 5 篇范文。上表统计的是各天内部去重后的词条数；同一词条可能出现在不同范文或不同主题中。

## 学习功能

| 功能 | 说明 |
|:---|:---|
| **速刷** | 快速浏览词条，按自己的掌握程度标记 |
| **回忆** | 先回忆词义，再显示释义与例句 |
| **选择题** | 通过选项检验对词义的理解 |
| **词表** | 浏览、搜索词条与中文释义 |
| **学习筛选** | 按全部、未刷、待复习、已掌握等状态筛选 |
| **顺序切换** | 按范文原序、错词优先或随机顺序学习 |
| **全文搜索** | 支持搜索英文词条、中文释义和范文标题 |
| **进度管理** | 自动保存学习记录，并支持导入、导出和清空 |
| **多端适配** | 支持桌面浏览器与移动端，并提供深色模式 |

### 词条卡片包含什么？

- 英文词条与中文释义；
- 结合专业语境的英文例句及中文翻译；
- 词条所属的学习主题；
- 对应的学习状态。

重复出现的词条会合并展示，并保留不同语境或释义；在相关范文分类中仍可找到该词条。

## 如何使用

### 在线使用

直接打开：

**[https://nottiaaa.github.io/cs-english-vocab/](https://nottiaaa.github.io/cs-english-vocab/)**

建议从 Day 01 开始，按范文顺序学习；完成一轮后，可以切换到“错词优先”或“待复习”筛选进行巩固。

### 本地运行

项目是纯静态网页，无需安装依赖或执行构建命令。

```bash
git clone https://github.com/Nottiaaa/cs-english-vocab.git
cd cs-english-vocab

python3 -m http.server 8000
```

浏览器访问：

`http://127.0.0.1:8000/`

也可以直接打开项目中的 `index.html`。

## 学习进度与隐私

- 学习记录保存在当前浏览器的本地存储中，不需要创建账号。
- 更换浏览器或设备时，可先导出进度，再在另一端导入。
- 清理浏览器站点数据可能导致本地学习记录丢失，建议定期导出备份。
- 项目不要求提交个人信息，也不依赖后端服务。

## 数据来源与说明

词条与释义整理自灰灰考研「专业英语」系列文章 Day 01–Day 04 的范文配图底部生词表。范文及生词表由原公众号编辑整理，本项目对词条进行提取、归类与去重。

例句主要选自对应范文原文，并配有中文翻译；其中个别内容可能受图片 OCR 识别影响，仍需持续校对。当前版本收录 Day 01–Day 04，后续内容将视资料获取情况更新。

**说明：** 本项目是个人学习整理工具，不代表任何考试机构或培训机构的官方资料。词汇释义与例句用于辅助学习，建议结合原文和专业语境理解。

## 致谢

- 感谢灰灰考研「专业英语」系列内容提供学习素材。
- 本项目页面交互与学习框架参考了 [Nottiaaa/english-study](https://github.com/Nottiaaa/english-study)，并针对计算机专业英语词库进行了整理与适配。

---

<div align="center">

**把专业词汇放进语境里学习。**

如果这个项目对你有帮助，欢迎点亮一颗 ⭐

[在线学习](https://nottiaaa.github.io/cs-english-vocab/) · [项目源码](https://github.com/Nottiaaa/cs-english-vocab)

</div>

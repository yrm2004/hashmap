# HashMap 源码深度解析 (Deep Dive into HashMap)

> 从底层数据结构到核心机制，彻底搞懂 HashMap 的实现原理。

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/language-Java-orange.svg)](https://www.java.com/)
[![Status](https://img.shields.io/badge/status-updating-brightgreen.svg)]()

## 📖 简介 (Introduction)

本项目旨在从源码层面深入剖析 `HashMap` 的底层实现。通过对核心方法的逐行注释、图解分析以及工程实践，帮助开发者真正理解哈希表的设计思想，从容应对日常开发与面试中的底层原理考察。

## ✨ 核心内容 (Features)

本项目涵盖了 HashMap 的以下几个核心难点与高频考点：

- **数据结构设计**：数组 + 链表 + 红黑树的底层存储结构演变。
- **哈希函数与寻址**：扰动函数如何降低哈希冲突，以及 `(n - 1) & hash` 的寻址机制。
- **核心操作解析**：`put`、`get`、`resize` 等核心方法的源码全链路追踪。
- **扩容机制**：为什么容量必须是 2 的幂次方？高并发下的死循环（JDK1.7）与数据丢失（JDK1.8）问题。
- **红黑树转换**：链表树化的条件（阈值 8 与 64）及树化过程。

## 📂 目录结构 (Directory Structure)

```text
hashmap/
├── LICENSE              # Apache-2.0 开源协议
├── README.md            # 项目说明文档
└── src/
    └── hashmap源码.md     # 核心源码解析文档（包含详细图解与代码注释）
```
## 🚀 开始阅读 (Getting Started)

建议按照以下顺序阅读源码解析文档：

1. 点击进入 👉 [`src/hashmap源码.md`](./src/hashmap源码.md)
2. 建议配合 JDK 1.8 的源码同步阅读。
3. 遇到图解部分，可自行在纸上推导一遍数据结构的变化过程。

## 🤝 参与贡献 (Contributing)

欢迎任何形式的交流与补充！如果你发现文档中有错误，或者有更好的见解，非常欢迎提交 PR (Pull Request) 或 Issue。

## 📄 开源协议 (License)

本项目采用 [Apache-2.0 License](LICENSE) 开源协议。

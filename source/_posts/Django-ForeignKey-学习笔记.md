---
title: Django ForeignKey 学习笔记
date: 2026-05-19 18:00:00
tags:
  - Django
  - 后端
categories:
  - 后端学习
---

# Django ForeignKey 学习笔记

ForeignKey 是 Django ORM 中用来表示外键关系的字段，常用于建立两个模型之间的一对多关系。

比如一个老师可以对应多个课程，一个课程只属于一个老师，这种关系就可以使用 ForeignKey 来表示。

## 常见参数

### 1. on_delete

`on_delete` 用来设置被关联对象删除时，当前对象应该如何处理。

常见写法：

```python
teacher = models.ForeignKey(Teacher, on_delete=models.CASCADE)
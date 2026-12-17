# 018 - 小部件

Template authors use widgets repeatedly in views. Keep widget syntax concise
and easy to read and write.

## 类名

小部件不使用后缀或前缀。

## 继承

You can use inheritance with the following restrictions.

- 如果类不是抽象的，它应该是 final 的。
- Keep the hierarchy as linear as possible.

## 不可变性

小部件应该：

- 没有状态。
- 是不可变的。

## 方法

### Names

- 与其他类不同，返回修改了某些属性的对象克隆的方法不使用前缀。
- 保持方法名称尽可能简短，但不要影响可读性。

### 布尔标志

Name the method after the boolean attribute and give it a boolean flag
argument.

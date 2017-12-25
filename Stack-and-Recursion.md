## Stack
implementation: linked list, resizing arrays

stack applications:
* Parsing in a complier, expression
* Undo in a WordProcessor/TextEditor
* Back button in web-browser/directory-view
* Function call in operating system or in compiler

## On recursion and non-recursion
Function call is actually a stack structure, recursion, therefore, is a way of calling functions using stack. Therefore, for any recursion algorithm, we could implement a non-recursion version using stack control.

Take Fibonacci calculation as example, recursion code:
```python
def F_c(n):
    if n >= 2:
        return F_c(n-1) + F_c(n-2)
    else:
        return 1
```
We could see that the actual function call stack would read the number `n`, if it is greater than 2, then insert `n-1` and `n-2` to the stack. The calculation is finished when the stack is empty. Here is the stack version:
```python
F = []
n = 10
F.append(n)

F_c = []
while F:
    a = F.pop()
    print(a)
    print(type(a))
    if a >= 2:
        F.append(a-1)
        F.append(a-2)
    else:
        F_c.append(1)
print(sum(F_c))
```

## 使用递归时的注意事项
1. 递归一定会全部run完，因为你没有一步到位的全部释放system memory的方法。单个函数中，复杂嵌套循环中一旦遇到return语句就会不顾一切直接返回，但是我们没有system memory层面的return。所以这方面也不要想着找到什么一步到位返回的方法，而是应该花点精力如何在一步一步收回system memory的过程中尽量快——最后的答案基本上跟单个函数不需使用return类似：建立一个indicator，然后每一步放行的时候都验证这个indicator，满足就直接放行。
1. 递归调用一定是在函数体的后半部分。如果一个函数如下的形式，那么它根本就无法停下来：
```python
def func(n):
    func(n-1)
    # ... other code
```
1. 先想清楚你通过递归究竟建起了怎样的一个结构，怎样的一个stack，然后再去想在这个结构下如何嵌入你想要的东西。比如说以Binary Search Tree的Least Common Ancestor问题为例，它建起的结构实际上是BST的DFT（深度优先遍历）。对一个node来说，如果派出去的两只分队（对`node.left`和`node.right`进行的递归调用）加上自己本身的值的判断返回两个True，则立刻给`self.solution`赋上值，同时在函数递归调用之前和之后都写上`if self.solution then return 0`。
1. 递归中后面的调用怎么影响到前面的调用？前面调用的出栈晚于后面调用的出栈，所以，利用全局变量（对python来说就是`self`家族的变量），在函数体的递归调用部分之后加上判断语句。
1. 递归中后面的调用怎么影响到后面的调用？后面调用的进栈晚于前面调用的进栈，所以，同样利用全局变量，然后在函数体的递归调用部分之前加上判断语句。
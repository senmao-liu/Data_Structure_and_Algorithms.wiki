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
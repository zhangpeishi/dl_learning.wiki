#### 导入pytorch 创建一个5*3的未初始化的Tensor


```python
import torch
x = torch.empty(5,3)
print(x)
```

    tensor([[1.5654e-14, 4.5843e-41, 4.4153e-16],
            [4.5843e-41, 1.5693e-14, 4.5843e-41],
            [4.4153e-16, 4.5843e-41, 6.2962e-16],
            [4.5843e-41, 6.5208e-16, 4.5843e-41],
            [3.4441e-16, 4.5843e-41, 7.5000e-34]])


#### 创建一个5*3的随机初始化的Tensor


```python
x = torch.rand(5,3)
print(x)
```

    tensor([[0.6334, 0.0577, 0.4755],
            [0.3590, 0.7183, 0.1135],
            [0.2866, 0.4006, 0.8603],
            [0.7946, 0.6642, 0.1554],
            [0.1753, 0.9028, 0.3505]])


##### 创建一个5*3的Long型全0的tensor


```python
x = torch.zeros(5,3, dtype = torch.long)
print(x)
```

    tensor([[0, 0, 0],
            [0, 0, 0],
            [0, 0, 0],
            [0, 0, 0],
            [0, 0, 0]])


##### 直接根据数据创建


```python
x  = torch. tensor([5.5,3])
print(x)
```

    tensor([5.5000, 3.0000])


##### 通过现有的张量来创建


```python
x = x.new_ones(5,3, dtype = torch.float64)
print(x)
```

    tensor([[1., 1., 1.],
            [1., 1., 1.],
            [1., 1., 1.],
            [1., 1., 1.],
            [1., 1., 1.]], dtype=torch.float64)


##### 指定新的数据类型


```python
x = torch.randn_like(x,dtype = torch.float)
print(x)
```

    tensor([[ 0.7649, -1.5030, -1.8745],
            [ 0.3803, -0.3920,  0.4211],
            [ 0.1336,  0.3140,  2.0072],
            [-1.0361, -0.3115, -1.1644],
            [-1.0737,  0.5793, -0.3550]])


##### 通过shape或者size()获取tensor的形状


```python
print(x.shape)
```

    torch.Size([5, 3])



```python
print(x.size())
```

    torch.Size([5, 3])



```python
x = torch.tensor(3)
print(x)
```

    tensor(3)


### 算数操作


```python

```


Exercise: https://github.com/mrdbourke/pytorch-deep-learning/blob/main/extras/exercises/00_pytorch_fundamentals_exercises.ipynb

2. 
```py
import torch 
x = torch.rand(size=(7,7))
```

3. 
```py
import torch 
x = torch.rand(size=(7,7))
y = torch.rand(size=(1, 7))

torch.matmul(x, y.T)
```

4. 
```py
import torch 

torch.manual_seed(0)
x = torch.rand(size=(7,7))
print(x)

torch.random.manual_seed(0)
y = torch.rand(size=(1, 7))
print(y)

torch.matmul(x, y.T)
```

5. 
```py
torch.cuda.manual_seed(0)
```

6.
```py
import torch 

torch.manual_seed(0)
x = torch.rand(2,3)
torch.random.manual_seed(0)
y = torch.rand(2,3)

device = "cuda" if torch.cuda.is_available() else "cpu"

x = x.to(device)
y = y.to(device)

print(x)
print(y)
```

7.
```py
import torch 

torch.manual_seed(0)
x = torch.rand(2,3)
torch.random.manual_seed(0)
y = torch.rand(2,3)

device = "cuda" if torch.cuda.is_available() else "cpu"

x = x.to(device)
y = y.to(device)

torch.matmul(x, y.T)
```

8. 
```py
import torch 

torch.manual_seed(0)
x = torch.rand(2,3)
torch.random.manual_seed(0)
y = torch.rand(2,3)

device = "cuda" if torch.cuda.is_available() else "cpu"

x = x.to(device)
y = y.to(device)

res = torch.matmul(x, y.T)

print(res.max(), res.min(), sep=" --- ")
```

9.
```py
import torch 

torch.manual_seed(0)
x = torch.rand(2,3)
torch.random.manual_seed(0)
y = torch.rand(2,3)

device = "cuda" if torch.cuda.is_available() else "cpu"

x = x.to(device)
y = y.to(device)

res = torch.matmul(x, y.T)

print(res.argmax(), res.argmin(), sep=" --- ")
```

10.
```py
import torch 

torch.manual_seed(7)

tensor = torch.rand(size=(1, 1, 1, 10))

new_tensor = x.squeeze() # removes all 1D's

print(tensor, tensor.shape)
print(new_tensor, new_tensor.shape)
```

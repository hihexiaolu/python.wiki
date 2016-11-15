#  pytest 第一章

##  1.1  安装
### 安装：
pip install -U pytest
### 查看版本：
pytest --version
## 1.2 第一个测试

```````
import pytest

def func(x):
    return x+1
def test_answer():
    assert func(3)==5

pytest.main('sample.py')
```````

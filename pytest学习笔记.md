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
##1.5一个类中多个测试
```````
import pytest


class TestClass:
    def test_one(self):
        x = "this"
        assert 'h' in x

    def test_two(self):
        x = "hello"
        assert hasattr(x, 'hello')


pytest.main('sample.py')
```````
#  pytest 第二章
##2.3在出现几个错误后停止运行case
pytest -x #第一个错误后停止运行

pytest --maxfail=2 #出现两个错误后停止
```````
eg: pytest.main('-x sample.py')
```````
##2.4指定运行某些测试
```````
pytest  test_mod.py # 运行模块中的测试

pytest  sompath #运行某个路径下的测试

pytest -k stringexpr #只运行名字符合的测试，如 “MyClass and not method”  TestMyClass.test_something被选中，但不会选中TestMyClass.test_method_simple

pytest test_mod.py::test_func #仅运行模块中的某个方法

pytest test_mod.py::TestClass::test_method #仅运行一个类中的一个方法

```````
##2.11 发送测试报告到在线pastebin服务器
pytest --pastebin=failed  #仅发送到服务器并生成每个失败的case的url

pytest --pastebin=all #所有的测试日志
```````
pytest.main('--pastebin=failed sample.py')
```````
#  pytest 第三章
##3.4 使用显式文本对比
```````
def test_set_comparison():
set1 = set("1308")
set2 = set("8035")
assert set1 == set2
```````
# pytest 第五章
```````

```````
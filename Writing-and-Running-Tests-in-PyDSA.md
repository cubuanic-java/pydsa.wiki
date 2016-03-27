# Writing Tests
## Correct way of writing tests in PyDSA

```python
def test_foo():
    assert foo(a) == bar
```

## Incorrect way of writing tests in PyDSA

```python
def foo_func():
    self.assertTrue(foo_func(a) == solution_bar)
```

```python
self.assertEqual(self.test_list.head.return_data() == "b")
```

# Running Tests

PyDSA requires py.test for testing. You can install py.test from pip.

```
$ pip install -U pytest # or
$ easy_install -U pytest
```

To run tests, run the following command in the project directory:

```
$ py.test
```
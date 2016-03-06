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
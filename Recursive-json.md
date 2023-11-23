
```python
def print_dict_recursive(d, indent=0):
    for key, value in d.items():
        if isinstance(value, dict):
            print(' ' * indent + f'{key}:')
            print_dict_recursive(value, indent + 2)
        else:
            print(' ' * indent + f'{key}: {value}')

# Example usage:
my_dict = {
    'name': 'John',
    'age': 25,
    'address': {
        'city': 'New York',
        'zip': '10001',
        'details': {
            'street': '123 Main St',
            'floor': 5
        }
    }
}

print_dict_recursive(my_dict)

```
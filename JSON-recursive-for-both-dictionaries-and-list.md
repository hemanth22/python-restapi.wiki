```python

def print_dict_and_list_recursive(data, indent=0):
    if isinstance(data, dict):
        for key, value in data.items():
            print(' ' * indent + f'{key}:')
            print_dict_and_list_recursive(value, indent + 2)
    elif isinstance(data, list):
        for index, item in enumerate(data):
            print(' ' * indent + f'[{index}]:')
            print_dict_and_list_recursive(item, indent + 2)
    else:
        print(' ' * indent + str(data))

# Example usage:
my_data = {
    'name': 'John',
    'age': 25,
    'address': {
        'city': 'New York',
        'zip': '10001',
        'details': {
            'street': '123 Main St',
            'floor': 5
        }
    },
    'hobbies': ['reading', 'coding', {'type': 'outdoor', 'activities': ['hiking', 'biking']}]
}

print_dict_and_list_recursive(my_data)

```
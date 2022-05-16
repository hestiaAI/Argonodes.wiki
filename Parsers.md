> Note: If the data you have found is already in a correct JSON format, then you can skip this step and [[move on to the next|Nodes]].

Parsers are tools for converting data sources into a JSON format, usable by Argonodes. There are different Parsers depending on the original source.

Basically, Parsers should implement the dunder `__call__`, that takes into account a parameter `data_in`, which corresponds to, well, the data to parse. That data may be either a string, or a File object.

## Example: a dummy Parser

```python
class JSONParser(Parser):
    def __call__(self, data_in):
        if isinstance(data_in, str):
            try:
                return json.loads(data_in)
            except ValueError:
                raise ValueError("This is not a correct JSON string.")
        else:
            try:
                return json.load(data_in)
            except ValueError:
                raise ValueError("This is not a correct JSON file.")
```

### Usage

```python
from argonodes.Parsers import JSONParser

data = ...
parser = JSONParser()
json_data = parser(data)

assert data == json_data
```
# Working With JSON in Python

## Summary
Python's `json` module converts JSON text into ordinary Python values. `json.loads()` **parses a string**, and `json.load()` **parses an open file**.

 | JSON | Python |
 | --- | --- |
 | object | `dict` | 
 | array | `list` | 
 | string | `str` | 
 | integer number | `int` | 
 | decimal number | `float` | 
 | `true`, `false` | `True`, `False` | 
 | `null` | `None` | 

*Invalid JSON* raises `json.JSONDecodeError`, a subclass of `ValueError`.

After parsing, nested data is dictionaries and lists inside each other, and each pair of brackets goes one level deeper. Use brackets for keys that must exist, since a missing key raises `KeyError`. Use `dict.get(key, default)` for optional keys: it returns the default (or `None`) instead of raising.

### Extra Doc
- [`json` module](https://docs.python.org/3/library/json.html)
- [JSON to Python conversion table](https://docs.python.org/3/library/json.html#json-to-py-table)
- [`dict.get()`](https://docs.python.org/3/builtins/stdtypes.html#dict.get)

## Examples
**Parsing and reading nested values:**
```Python
import json

order = json.loads(
    '{"customer": {"name": "Ada", "vip": true}, "items": [{"sku": "A1", "qty": 2}], "coupon": null}'
)
print(order["customer"]["name"])
# Ada
print(order["customer"]["vip"])
# True
print(order["items"][0]["qty"])
# 2
print(order["coupon"])
# None
```

**Optional keys:**
```Python
print(order.get("notes"))
# None
print(order.get("notes", "none"))
# none
```

**A missing key with brackets:**
```Python
order["notes"]
# KeyError: 'notes'
```

**Invalid JSON:**
```Python
try:
    json.loads("{'name': 'Ada'}")
except json.JSONDecodeError as err:
    print(err)
    # Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
```

# Variable-Depth JSON
Simple JSON access is easy:
```Python
score = data["player"]["stats"]["score"]
```

The problem is that real API responses aren't always so predictable. Sometimes a field is nested 2 levels deep. Sometimes it's 4. Sometimes part of the path is missing entirely.

If you keep chaining `.get()` over and over, the code can get... unwieldy.

## A Reusable Pattern
I like this helper function:
```Python
from typing import Any


def extract_nested_value(data: dict[str, Any], *keys: str) -> Any | None:
    current = data
    for key in keys:
        if not isinstance(current, dict):
            return None
        current = current.get(key)
        if current is None:
            return None
    return current
```
It walks through a nested dictionary one key at a time, and if any key is missing, it returns `None` instead of crashing. Here's the usage:
```Python
game_data = {"player": {"stats": {"score": 4500, "level": 12}}}

score = extract_nested_value(game_data, "player", "stats", "score")
# 4500
mana = extract_nested_value(game_data, "player", "stats", "mana")
# None (but no crash)
```
**NOTE**
>This is just a clean way to avoid writing the same nested-access logic over and over.

## What `*keys` Means
The [`*keys` parameter](https://docs.python.org/3/tutorial/controlflow.html#arbitrary-argument-lists) accepts *however many* extra arguments are passed in and collects them into a tuple called keys. So in this call:
```Python
extract_nested_value(game_data, "player", "stats", "score")
```
`keys` is:
```Python
("player", "stats", "score")
```
#Fetching JSON

So far, our JSON has been sitting there waiting for us. But in many cases, you'll need to go fetch it from an API first. If an API serves you JSON over HTTP, that means you'll:

1. Make a request
2. Read the response body
3. Parse the JSON

Python's built-in [`urllib.request` module](https://docs.python.org/3/library/urllib.request.html) can make simple HTTP requests.
```Python
import urllib.request

url = "https://api.example.com/stocks"

with urllib.request.urlopen(url) as response:
    raw_data = response.read()
    data = json.loads(raw_data)
```

**NOTE**
`urllib.urlopen()` returns a [`urllib.error.URLError`](https://docs.python.org/3/library/urllib.request.html#urllib.request.urlopen) exception in case of error.

`json.loads()` return a [`json.JSONDecodeError`](https://docs.python.org/3/library/json.html#json.JSONDecodeError) exception if it cannnot decode the input.

It is possible to combine multiple exceptions together in a single `except [...]:` statemets using a tulpe:
```Python
		....
	except (urllib.error.URLError, json.JSONDecodeError):
		....
```


### Docs

- [`urlopen()`](https://docs.python.org/3/library/urllib.request.html#urllib.request.urlopen) sends the request
- [`read()`](https://docs.python.org/3/library/http.client.html#httpresponse-objects) gets the response body
- [`json.loads()`](https://docs.python.org/3/library/json.html#json.loads) parses the JSON

















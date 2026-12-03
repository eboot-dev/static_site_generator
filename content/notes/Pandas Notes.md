# Pandas Notes

These are my notes form Boot.dev course on pandas


# Welcome to Pandas

[Pandas](https://pandas.pydata.org/) is Python's go-to library for working with tables of data, like spreadsheets, CSV files, and database results.

A Pandas [`Series`](https://pandas.pydata.org/docs/reference/api/pandas.Series.html) represents **one column**, and the easiest way to make one is to simply convert from a Python list:

```Python
import pandas as pd

temperatures = [42.0, 69.69, 9000]
temperature_series = pd.Series(temperatures)
```

# Data Types

Raw data is often given to you with the wrong types! For example, **numbers as strings can't directly be used** in calculations:

```Python
grade_strings = pd.Series(["99.8", "95.0", "81.5"])
```
The handy Pandas [`.astype()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.astype.html) **converts every value in a Series**, so we can use it to quickly get actual floats:

```Python
grade_floats = grade_strings.astype(float)
```

# Extracting Data

Data work can get messy fast, so a reliable workflow often uses 7 stages:

1. **Extract** the raw data from files, APIs, databases, event logs, or other sources.
2. **Inspect**  its fields, types, size, and a few sample records before changing anything.
3. **Clean** missing values, duplicates, inconsistent formats, and wrong types.
4. **Transform** the data by reshaping it, combining sources, or deriving new fields.
5. **Aggregate** detailed records into summaries.
6. **Analyze** the prepared data to answer a specific question.
7. **Deliver** the result as a report, dashboard, API response, or automated message.

Keeping the stages separate makes errors easier to trace, and it keeps you from analyzing data you haven't looked at yet. In practice the stages overlap and repeat: cleaning often turns up something that sends you back to inspection.

**ETL** (*extract, transform, load*) describes a pipeline that prepares data before loading it into the system where it's analyzed. **ELT** loads the raw data first and transforms it inside the destination system.

### Docs

- [Data analysis](https://en.wikipedia.org/wiki/Data_analysis)
- [ETL vs. ELT](https://learn.microsoft.com/en-us/azure/architecture/data-guide/relational-data/etl)


Let's practice **extracting** readings from a raw string. Python's [`str.split()`](https://docs.python.org/3/library/stdtypes.html#str.split) method splits a string into a list using the provided separator:

```Python
raw_statuses = "true,false,false,true"
status_strings = raw_statuses.split(",")
# ["true", "false", "false", "true"]
```

# Dates and Times

Dates are deceptively tricky. They look simple, but they are not. Fortunately, Python has a [`datetime` module](https://docs.python.org/3/library/datetime.html) built into the standard library, which offers tools for working with dates.

In real datasets, you'll find:

- Different date formats
- Missing time zones
- Weird offsets
- Inconsistent timestamps
- Business logic like "last 30 days" or "next business week"

... and it's up to you to figure out how to handle it.

## Parsing Timestamps

You'll often receive a timestamp as a string:

```Python
timestamp = "2026-05-28 14:30:00"
```

Which you'll then convert to a [`datetime` object](https://docs.python.org/3/library/datetime.html#datetime-objects) using [`datetime.strptime()`](https://docs.python.org/3/library/datetime.html#datetime.datetime.strptime):

```Python
from datetime import datetime

timestamp = datetime.strptime("2026-05-28 14:30:00", "%Y-%m-%d %H:%M:%S")
print(timestamp)
# 2026-05-28 14:30:00
```

The `timestamp` here is an actual `datetime` object, not just a string. You can do math with it, compare it to other dates, etc.

That [format string](https://docs.python.org/3/library/datetime.html#strftime-and-strptime-format-codes), `"%Y-%m-%d %H:%M:%S"`, tells Python how to parse the text as a date and time:

- `%Y` = 4-digit year
- `%m` = month
- `%d` = day
- `%H` = hour in 24-hour time
- `%M` = minute
- `%S` = second

## Mixture of Formats

Different sources will often hand you different stringified date and time formats:

```Python
iso_date = datetime.strptime("2024-01-15", "%Y-%m-%d")
us_date = datetime.strptime("01/15/2024", "%m/%d/%Y")
eu_date = datetime.strptime("15/01/2024", "%d/%m/%Y")
```

If the format string doesn't match the text exactly, parsing fails, and that's why dates are such a common cleaning problem.

**NOTE**
> The standard library makes working with dates and times *bearable*, but they're still annoying. For more complex pipelines, you'll eventually lean on tools like Pandas, `dateutil`, or `zoneinfo`... more on that later.

**MY NOTE**
> `ValueError` is raised if the date_string and format can’t be parsed by `time.strptime()` or if it returns a value which isn’t a time tuple. See documentation of [`datetime.strptime()`](https://docs.python.org/3/library/datetime.html#datetime.datetime.strptime)


# Datetime Math

Once you've parsed a date or timestamp, you usually want to *do* something with it. You might want to know:

- How long has an order been in transit?
- When should the package arrive?

That's where [`timedelta`](https://docs.python.org/3/library/datetime.html#timedelta-objects) comes in.

**NOTE**
>Working with data is all about *answering real questions*. You can't do data work without a goal in mind, or you'll just be shuffling numbers around.

### Date Difference

Subtract one `datetime` from another and you get a `timedelta`:

```Python
order_placed = datetime(2026, 5, 25, 14, 30, 0)
delivered_at = datetime(2026, 5, 29, 14, 30, 0)
difference = delivered_at - order_placed  # difference is a timedelta object
print(difference.days)  # the .days is... exactly what you expect
# 4
```

### Adding Time

You can also add or subtract a `timedelta` from a `datetime` to get a new `datetime`:

```Python
order_placed = datetime(2026, 5, 25, 14, 30, 0)
expected_by = order_placed + timedelta(hours=6)
print(expected_by)
# 2026-05-25 20:30:00
```

# Comparing Dates

Sometimes you don't need to do date math; you just need to know which date comes first. Questions like:

- Was this book returned before its due date?
- Is this record inside the reporting window?
- Which event happened earliest?

Luckily, compatible `datetime` values support normal comparison operators

### Basic Comparisons

You can **compare** two `datetime` values with operators like `<`, `>`, `<=`, and `>=`:

```Python
returned_at = datetime(2026, 5, 15)
due_date = datetime(2026, 6, 1)

if returned_at < due_date:
    print("Book returned on time")
```

Which comes in handy whenever you want to *filter a dataset by date*.

### Sorting Dates

You can also **sort** `datetime` values directly:

```Python
dates = [datetime(2026, 3, 1), datetime(2026, 1, 1), datetime(2026, 2, 1)]
dates.sort()
print(dates)
# [datetime.datetime(2026, 1, 1, 0, 0), datetime.datetime(2026, 2, 1, 0, 0), datetime.datetime(2026, 3, 1, 0, 0)]
```

# Data Formats

Data providers pick the format that's convenient for *them*. As an analyst or engineer, you have the ~~pain~~ privilege of dealing with whatever shows up.

That usually means a small handful of formats over and over again. Some of the most common are:

- [JSON](https://www.json.org/json-en.html) for nested API data
- [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) for plain tabular data
- [Parquet](https://parquet.apache.org/) for compressed analytics data

## JSON

`JSON` is everywhere. It's the default format for many APIs because it's so easy to work with, and can represent nested data easily:

```JSON
{
  "user": {
    "name": "Alice",
    "id": 123
  },
  "class": "CS 140"
}
```

## CSV

`CSV` is more common for tabular data. It's a simple text format where each **row is a record**, and each **column is a field**:

```CSV
user,score
Alice,150
Bob,200
Lane,90000
Miriah,90001
```

## Parquet

`Parquet` is a **binary** [**columnar format**](https://en.wikipedia.org/wiki/Data_orientation#Column-oriented) used in many larger analytics systems. 
You wouldn't open it in a text editor like `CSV`, but it's great for *massive* datasets because it's:

- binary (not human-readable)
- commonly compressed
- typed
- columnar (data is stored by column instead of row, which can make analytics queries faster)

## Summary

`JSON`, `CSV`, and `Parquet` store data differently, so each fits a different job.

 | Format | Structure | Types | Human-readable | Good fit
 | --- | --- | --- | --- | --- |
 | `JSON` | Nested objects and arrays | Numbers, strings, booleans, nulls, objects, and arrays | Yes | APIs and hierarchical data |
 | `CSV` | Rows and columns	 | Values are stored as text | Yes | Simple tabular exports and spreadsheet workflows |
 | `Parquet` | Typed, column-oriented tables | Schema-backed column types | No | Large analytical datasets |

`JSON` handles records with nested or optional fields. 
`CSV` opens in any spreadsheet or text editor, but every value is text, so the reader has to convert types and agree with the writer on headers, delimiters, and quoting. 
`Parquet` stores a schema with the data, is usually compressed, and is laid out by column, so a query can read only the columns it needs.

### Extra Docs

- [Introducing JSON](https://www.json.org/json-en.html)
- [CSV format](https://www.rfc-editor.org/rfc/rfc4180.html)
- [Apache Parquet documentation](https://parquet.apache.org/docs/)

# `JSON` Missing Keys

Real API data is messy, and sometimes you try to grab a value from a key that doesn't exist:

```Python
data = {"title": "Breaking Bad"}

seasons = data["seasons"]
# raises KeyError: 'seasons'
```

Fortunately, the [`.get()` method](https://docs.python.org/3/library/stdtypes.html#dict.get) lets you handle that case gracefully. It returns `None` if the key doesn't exist:

```Python
seasons = data.get("seasons")
# seasons = None
```

Alternatively, you can provide a *default value* to return instead of `None`:

```Python
seasons = data.get("seasons", 5)
# seasons = 5
```

**NOTE**
> Use bracket notation when a field must exist. Use `.get()` when you're not sure and a default value is acceptable.

# Fetching JSON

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

**MY NOTE**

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



# What Is Pandas?

[Pandas](https://pandas.pydata.org/) is the most popular Python library for data manipulation. It's *the* tool for working with **tabular data** like spreadsheets, CSV files, and database tables.

**NOTE**
> Later in this course we'll look at [Polars](https://pola.rs/), a newer alternative to Pandas that's quickly gaining popularity. But today, Pandas is still the dominant library.

Wes McKinney created Pandas in 2008 while working at a hedge fund to solve real-world data problems:

- Loading datasets from CSV, Excel, relational databases, APIs
- Filtering rows by conditions
- Creating new columns
- Grouping and aggregating
- Handling missing data
- Merging multiple datasets

Tasks that take many lines of code in Python become *one-liners* with Pandas. They also tend to be much faster, because Pandas relies on optimized, compiled array operations under the hood.

**NOTE**
> If you're considering a career in data analytics, Pandas is non-negotiable. Data scientists, analysts, and even some backend engineers use it regularly.

# Series

A [`Series`](https://pandas.pydata.org/docs/reference/api/pandas.Series.html): in Pandas is a one-dimensional labeled array (like a single column from a table with a label for each row). A single column selected from a `DataFrame` is a `Series`.

If we had a spreadsheet of player data from an RPG, where each row represented a player, and each column represented some attribute about the player, **we could take any one of those columns as a Pandas `Series`**. For example, a column representing each player's `gold_earned`:

```Python
import pandas as pd

gold_earned = pd.Series([150, 300, 75, 420])
print(gold_earned)
```

Prints:

```Python
0    150
1    300
2     75
3    420
dtype: int64
```

- The **index labels** are on the left: `0, 1, 2, 3`
- The **values** are on the right: `150, 300, 75, 420`
- The **dtype** (data type) is at the bottom: `int64` (64-bit integer)

You can access an individual value by its index:

```Python
print(gold_earned[0])  # 150
```

## When to Use a Series

You may be thinking, "Isn't this just a list?" Kinda... but the `Series` structure has advantages, most importantly:

- **Performance**: A `Series` uses optimized C-array operations under the hood, so it can be *much faster* than the same operations on a regular Python list, especially at large sizes.

- **Powerful indexing**: A `Series` isn't just *ordered* – it's *labeled*. That means you can manipulate data using custom labels instead of just integer positions. And if you perform an operation involving multiple `Series`, **Pandas will automatically align** the data based on the index labels.

A `Series` **differs from a Python list** in a few ways:

- It has **one data type** (`dtype`) for all its values, such as `int64`, `float64`, or `str`.
- It has an *index* of row labels. The default index is `0, 1, 2, ...`, but labels can be strings, dates, or other values.
- Arithmetic and comparisons apply to every value at once (vectorized), without a Python loop.
- Operations between two `Series` **line values up by index label**, not by position. A label that only one side has produces `NaN`.

Methods like `.mean()`, `.max()`, `.min()`, and `.sum()` reduce a `Series` to a single value and skip missing values by default.

### Docs

- [`pandas.Series`](https://pandas.pydata.org/docs/reference/api/pandas.Series.html)
- [Series data structure](https://pandas.pydata.org/docs/user_guide/dsintro.html#series)
- [Vectorized operations and label alignment](https://pandas.pydata.org/docs/user_guide/dsintro.html#vectorized-operations-and-label-alignment-with-series)

## Examples

**Creating a Series and reading values:**

```Python
import pandas as pd

scores = pd.Series([88, 95, 73], index=["Ada", "Linus", "Grace"])
print(scores)
# Ada      88
# Linus    95
# Grace    73
# dtype: int64
print(scores["Linus"])
# 95
print(scores.max())
# 95
```

**Vectorized math and label alignment:**

```Python
bonus = pd.Series([5, 10], index=["Grace", "Ada"])
print(scores * 2)
# Ada      176
# Linus    190
# Grace    146
# dtype: int64
print(scores + bonus)
# Ada      98.0
# Grace    78.0
# Linus     NaN
# dtype: float64
```

# DataFrames

A Pandas [`DataFrame`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)  is a two-dimensional table with *labeled rows and columns*. Each column is a `Series` with its own data type, and all columns share the same row index. `pd.DataFrame(data)` builds a `DataFrame` from a dictionary that maps column names to equal-length lists. While a `Series` represents a single column of data, a `DataFrame` is basically a table that can contain an arbitrary number of `Series` (columns).

It's essentially Pandas' version of an Excel spreadsheet, CSV file, or SQL table.

Say we have a *collection* of a few columns that represent player data from an RPG:

```Python
data = {
    "player": ["Geralt", "Ciri", "Triss"],
    "gold_earned": [150, 300, 75],
    "online": [True, False, True],
}

df = pd.DataFrame(data)
print(df)
```
Prints:

```Python
   player  gold_earned  online
0  Geralt          150    True
1    Ciri          300   False
2   Triss           75    True
```

- The **index labels** are on the left: `0, 1, 2`
- The **column labels** are at the top: `player`, `gold_earned`, `online`
- The **values** are in the middle: the actual data for each player

`DataFrames` are everywhere in data manipulation; we'll be using these a lot.

**NOTE**
> The variable name `df` is usually used as a concise way of representing a `DataFrame`.


Column selection decides the type of the result:

- `df["price"]` selects one column and returns a `Series`.
- `df[["product", "price"]]` passes a list of names and returns a `DataFrame`, even if the list has one name.

`Series` and `DataFrame` have different methods and attributes, so it pays to know which one you're holding.


### Docs

- [`pandas.DataFrame`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)
- [`DataFrame` data structure](https://pandas.pydata.org/docs/user_guide/dsintro.html#dataframe)
- [Selecting a subset of a `DataFrame`](https://pandas.pydata.org/docs/getting_started/intro_tutorials/03_subset_data.html)

## Examples

**Building a DataFrame from a dictionary:**

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "product": ["tea", "coffee", "cocoa"],
        "price": [3.5, 4.0, 2.75],
        "in_stock": [True, False, True],
    }
)
print(df)
#   product  price  in_stock
# 0     tea   3.50      True
# 1  coffee   4.00     False
# 2   cocoa   2.75      True
```

**Add a column:**

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "product": ["tea", "coffee", "cocoa"],
        "price": [3.5, 4.0, 2.75],
        "in_stock": [True, False, True],
    }
)
df["new_col"] = ["val_1","val_2","val_3"]
print(df)
#   product  price  in_stock	new_col
# 0     tea   3.50      True	"val_1"
# 1  coffee   4.00     False	"val_2"
# 2   cocoa   2.75      True	"val_3"

```

**One column versus a list of columns:**

```Python
print(type(df["price"]))
# <class 'pandas.Series'>
print(df["price"])
# 0    3.50
# 1    4.00
# 2    2.75
# Name: price, dtype: float64

print(type(df[["price"]]))
# <class 'pandas.DataFrame'>
print(df[["product", "price"]])
#   product  price
# 0     tea   3.50
# 1  coffee   4.00
# 2   cocoa   2.75
```

# Derived Columns

A **derived column** is a *new* column calculated from columns you already have. You create one simply by assigning to a new column name. Pandas runs the operation across the *whole column at once*, no loop required:

```Python
# df already contains a "subtotal" column
df["order_total"] = df["subtotal"] * 1.08 + 5
# now it also has an "order_total" column
```

It works like a spreadsheet formula that fills down every row. You can use any arithmetic, including combining multiple columns:

```Python
# Adding a "discount" column by subtracting
# the "sale_price" column from "list_price" column
df["discount"] = df["list_price"] - df["sale_price"]
```
Of course, it also works with text. You can concatenate text with `+`, which is handy for building labels:

```Python
# Add a "label" column by combining
# the "brand" and "category" columns with a hyphen in between
df["label"] = df["brand"] + "-" + df["category"]
```
In general

- Arithmetic works between two columns and between a column and a scalar.
- `+` concatenates string columns.
- Series methods like `.round()` chain onto the expression.
- Assigning to a column name that already exists *replaces* that column.

`df.assign(name=expression)` does the same thing but returns a new `DataFrame` and leaves the original alone.

**NOTE**
> Assigning to a column name that already exists *replaces* that column instead of adding a new one.

## Docs

- [Creating new columns derived from existing columns](https://pandas.pydata.org/docs/getting_started/intro_tutorials/05_add_columns.html)
- [`DataFrame.assign`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.assign.html)
- [`Series.round`](https://pandas.pydata.org/docs/reference/api/pandas.Series.round.html)
- [`pd.to_datetime`](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)

## Examples

**Numeric and text columns:**

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "brand": ["Acme", "Globex"],
        "product": ["kettle", "toaster"],
        "list_price": [39.99, 24.5],
        "sale_price": [29.99, 19.25],
    }
)
df["discount"] = (df["list_price"] - df["sale_price"]).round(2)
df["label"] = df["brand"] + " " + df["product"]
print(df[["label", "discount"]])
#             label  discount
# 0     Acme kettle     10.00
# 1  Globex toaster      5.25
```

**Convert colum to datetime objects:**

```Python
df["timestamp"] = pd.to_datetime(df["timestamp"])
```

# Series vs. DataFrame

When you **select one column** from a `DataFrame`, you get a `Series`. Given the following `DataFrame`:

```
        title   author  page_count
0  The Hobbit  Tolkien         310
1        Dune  Herbert         412
2          It     King        1138
```

We can select the `title` column:

```Python
titles = df["title"]
print(titles)
```

Which prints the following `Series`:

```
0    The Hobbit
1          Dune
2            It
Name: title, dtype: str
```

## Selecting Multiple Columns

When you **select multiple columns** from a `DataFrame`, you get another (smaller) `DataFrame`. We use double brackets here because we're actually passing a *list* of column names as the key for selection:

```Python
subset = df[["title", "page_count"]]
print(subset)
```

Which yields the following DataFrame:

```
        title  page_count
0  The Hobbit         310
1        Dune         412
2          It        1138
```

**`Series` and `DataFrame` objects are not interchangeable**. They support different methods and properties, so keeping track of which one you have will help you avoid errors.

## Table vs. Column

Say we have a table of library books:

 | book_id | title | page_count | 	in_stock |
 | --- | --- | --- | --- | 
 | 101 | The Hobbit | 310 | true |
 | 102 | Dune | 412 | false |
 | 103 | It | 1138 | true |

- The **entire table** is a `DataFrame`.
- The **`title` column alone** is a `Series`.
- The **`page_count` column alone** is a `Series`.
- If we select **just the `title` and `in_stock` columns**, we'll have a smaller two-column `DataFrame`.

# Filtering Data

The standard way of filtering out specific rows in Pandas is **boolean indexing**. You put a boolean expression in the brackets, and Pandas keeps the rows where that expression evaluates to `True`.

**NOTE**
> "Boolean expression" means logic that can be applied to *each row* to yield `True` or `False`.

Say you have a `DataFrame` of movie data, and you want a subset with only the films rated above a certain score:

```Python
top_films = df[df["imdb_rating"] > 8.5]
print(top_films)
#            title   genre  imdb_rating     status
# 0  The Godfather   crime          9.2  streaming
# 2   Pulp Fiction   crime          8.9  streaming
# 4    Interstellar  sci-fi         8.7   archived
```

`top_films` is a new `DataFrame` with all the same columns, but we filtered it down to only the rows that meet our condition.

**NOTE**
> Pandas column comparisons like this are **vectorized** – they operate on entire columns at once, which is much faster than looping through rows individually!

The condition itself is just a `Series` of `True`/`False` values, one per row. You can store it in a variable and reuse it:

```Python
# this is the same thing as above
is_top_film = df["imdb_rating"] > 8.5
top_films = df[is_top_film]
print(top_films)
```

Because `True` counts as `1` and `False` as `0`, calling `.sum()` on that boolean `Series` tells you how many rows match:

```Python
top_count = int(is_top_film.sum())
print(top_count)
# 3
```

# The Index in Pandas

Every Series and `DataFrame` has an **index** – a set of row labels, which appear on the left side when you print one of these structures. By default, Pandas assigns integer indexes starting at 0:

```
0    28
1    35
2    19
3    42
```
# Not Just an Offset

The index isn't just a display nicety, nor is it a naïve row counter. It's a much more **flexible and powerful** means for Pandas to keep track of rows internally. Two important things to know:

1. **The index persists through filtering**. When you filter a `DataFrame` to keep only certain rows, the original index values come with those rows – they don't reset to `0, 1, 2....` You might end up with index values like `1, 3, 7` after a filter.

	```Python
	# Original DataFrame has index 0, 1, 2
	df = pd.DataFrame(
    	{
        	"player": ["Curry", "Jokic", "Doncic"],
	        "points": [22, 45, 50],
	   	}
	)

	# After filtering, index values are preserved
	big_games = df[df["points"] > 40]
	print(big_games)
	#    player  points
	# 1   Jokic      45
	# 2  Doncic      50
	```

2. **You can reset the index with** [`.reset_index(drop=True)`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html) to get a new `DataFrame` with a clean `0, 1, 2...` sequence after filtering.

	```Python
	big_games_reset = big_games.reset_index(drop=True)
	print(big_games_reset)
	#    player  points
	# 0   Jokic      45
	# 1  Doncic      50
	```

**NOTE**
If you call `reset_index` without setting `drop=True`, the old index becomes a *new column* called `"index"`. Probably not what you want!

# The Pandas Index (II)

Every `Series` and `DataFrame` has an *index*: the row labels printed down the left side. The default is a `RangeIndex` of `0, 1, 2, ...`, but the labels identify rows, they aren't positions. Filtering keeps each surviving row's original label, so a filtered frame can have labels like `1, 3, 7`. Operations between two objects line rows up by label.

**Common index operations:**

 | Code | Result |
 | --- | --- |
 | `df.set_index("col")` | Uses an existing column as the row labels | 
 | `df.loc[label]` | Selects a row by its label | 
 | `df.reset_index(drop=True)` | Replaces the labels with a fresh `0, 1, 2, ...` and discards the old ones |
 | `df.reset_index()` | Same, but moves the old labels into a column (named `index` if the index had no name) | 
 | `df.index` | The index object itself, which you can iterate over |
A custom index is most useful when its labels uniquely identify rows, like an ID, a SKU, or a timestamp. Otherwise the default index is fine.

## Docs

- [Indexing and selecting data](https://pandas.pydata.org/docs/user_guide/indexing.html)
- [`DataFrame.set_index`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html)
- [`DataFrame.reset_index`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html)

## Examples

**Filtering keeps the original labels:**

```Python
import pandas as pd

games = pd.DataFrame({"player": ["Curry", "Jokic", "Doncic"], "points": [22, 45, 50]})
big_games = games[games["points"] > 40]
print(big_games)
#    player  points
# 1   Jokic      45
# 2  Doncic      50
print(big_games.reset_index(drop=True))
#    player  points
# 0   Jokic      45
# 1  Doncic      50
print(big_games.reset_index())
#    index  player  points
# 0      1   Jokic      45
# 1      2  Doncic      50
```

**Using a column as the index:**

```Python
flights = pd.DataFrame(
    {
        "flight": ["UA123", "DL456", "AA789"],
        "destination": ["Denver", "Atlanta", "Dallas"],
    }
).set_index("flight")
print(flights)
#        destination
# flight
# UA123       Denver
# DL456      Atlanta
# AA789       Dallas
print(flights.loc["DL456", "destination"])
# Atlanta
```

# Custom Indexes

While Pandas assigns integers as index labels by default – and that's often perfectly sufficient – you can also set **custom indexes**. This unlocks powerful features like [automatic alignment](https://pandas.pydata.org/docs/user_guide/dsintro.html#dsintro-alignment), where Pandas matches rows by label instead of position.

## Setting a Custom Index

If you have a column in a `DataFrame` that contains a unique identifier for each row, you can use that column as the index by calling the [`.set_index()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html) method:

```Python
df = pd.DataFrame(
    {
        "flight": ["UA123", "DL456", "AA789"],
        "destination": ["Denver", "Atlanta", "Dallas"],
        "delay_minutes": [12, 0, 45],
    }
)

df = df.set_index("flight")
print(df)
#        destination  delay_minutes
# flight
# UA123       Denver             12
# DL456      Atlanta              0
# AA789       Dallas             45
```

Now rows are identified directly by the flight number (`UA123`, `DL456`...) instead of by sequential integers.

You can select rows directly using [`.loc[]`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html) with the index labels:

```Python
print(df.loc["UA123"])
# destination      Denver
# delay_minutes        12
# Name: UA123, dtype: object
```

## Common Index Types

Two types of column that are often used for custom indexes are **strings**, like a product SKU:

```Python
products = pd.DataFrame(
    {
        "sku": ["BOOK-HIST-HC-9781", "JCKT-DNM-BLU-L", "LAMP-DSK-LED-WHT"],
        "price": [19.99, 29.99, 9.99],
        "stock": [100, 50, 200],
    }
).set_index("sku")

print(products)
#                    price  stock
# sku
# BOOK-HIST-HC-9781  19.99    100
# JCKT-DNM-BLU-L     29.99     50
# LAMP-DSK-LED-WHT    9.99    200
```

Though another common one is *timestamps*, which we'll cover later in the course.

# Loading Data

We've set up a few small example `DataFrames` in code, but real data usually comes from *files*, which, as you know, need to be loaded.

For CSV data, Pandas offers the [`pd.read_csv()`](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html) function function, which loads a CSV file directly into a `DataFrame`:

```Python
df = pd.read_csv("stream_history.csv")
```

That's it! One line of code loads your entire dataset into a convenient form in memory.

Pandas is also smart enough to use the first row of the CSV as column headers, so you don't have to worry about that (as long as the file is well-formed).

## Read Row by Row

Sometimes reading a massive file into memory isn't what you want. Maybe you're on a machine with limited RAM, and you're trying to work with a `25GB` CSV file. The `chunksize` parameter lets you read the file in smaller `DataFrame` chunks:

```Python
# will read 100 lines into a DataFrame at a time
chunk_size_num_lines = 100

for chunk in pd.read_csv("large_file.csv", chunksize=chunk_size_num_lines):
    # do stuff with each dataframe...
    process_chunk(chunk)
```

# Loading CSV Data with Pandas (II)

`pd.read_csv()` reads a CSV file into a `DataFrame`. By default it uses the first row as column names and infers a type for each column: whole numbers become `int64`, decimals become `float64`, and text becomes `str`. Dates stay as text unless you ask for them to be parsed.

**Useful parameters:**

 | Parameter | What it does |
 | --- | --- |
 | parse_dates=[...] | Parses the listed columns as `datetime64` while loading |
 | usecols=[...] | Loads only the listed columns |
 | dtype={...} | Sets column types instead of inferring them |
 | chunksize=n | Returns an iterator of `DataFrames` with up to `n` rows each  |

`chunksize` lets you process a file that doesn't fit in memory one piece at a time.

## Docs

- [`pandas.read_csv`](https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html)
- [CSV and text files](https://pandas.pydata.org/docs/user_guide/io.html#csv-text-files)
- [Iterating through files chunk by chunk](https://pandas.pydata.org/docs/user_guide/io.html#iterating-through-files-chunk-by-chunk)

## Examples

**Loading `orders.csv`:**

```CSV
order_id,ordered_at,total
1,2026-03-02 18:30,16.5
2,2026-03-02 18:45,12.0
3,2026-03-03 09:10,7.5
```

```Python
import pandas as pd

df = pd.read_csv("orders.csv")
print(df.dtypes)
# order_id        int64
# ordered_at        str
# total         float64
# dtype: object

df = pd.read_csv("orders.csv", parse_dates=["ordered_at"])
print(df.dtypes)
# order_id               int64
# ordered_at    datetime64[us]
# total                float64
# dtype: object
```

**Reading in chunks:**

```Python
for chunk in pd.read_csv("orders.csv", chunksize=2):
    print(len(chunk), chunk["total"].sum())
    # 2 28.5
    # 1 7.5
```

# Inspect Head

*Never* start manipulating data without inspecting it first. In the real world, data gets messy. Inspection reveals:

- Missing values that could break your analysis
- Wrong data types (e.g., numbers stored as text)
- Unexpected values (negative prices, dates far in the future)
- Inconsistent column names

Skipping inspection leads to bugs that are hard to track down later.

The **[`.head()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html) is straightforward**: it returns a new `DataFrame` with *just* the first few rows. Use this to get a quick look at your data's shape, to see if it even makes sense.

```Python
head_df = df.head()  # Returns the first 5 rows (default setting)
print(head_df)
```

Which prints something like this:

```CSV
         dish  price        ordered_at
0   Carbonara   16.5  2024-03-02 18:30
1  Margherita   12.0  2024-03-02 18:45
2    Tiramisu    7.5  2024-03-02 19:00
3  Bruschetta    6.0  2024-03-02 19:15
4     Negroni   11.0  2024-03-02 19:30
```

You can optionally pass a number to `.head()` to get a different number of rows:

```Python
df.head(10)  # Returns the first 10 rows
```

# Inspecting a Pandas DataFrame (II)

Inspect a new dataset before transforming it. A quick first pass looks at sample rows, size, column names, types, missing values, and numeric ranges:

 | Tool | What it shows |
 | --- | --- |
 | `df.head(n)` | A new `DataFrame` with the first `n` rows (5 by default) |
 | `df.info()` | Prints row count, columns, types, non-null counts, and memory use |
 | `df.describe()` | A `DataFrame` of count, mean, std, min, quartiles, and max for numeric columns |
 | `df.shape` | A `(rows, columns)` tuple |
 | `df.columns` | The column labels |
 | `df.dtypes` | A Series with each column's type |

Things worth flagging on a first look:

- non-null counts **lower** than the row count (missing values)
- numbers or dates stored as `str`
- impossible minimums or maximums, like negative prices
- inconsistent column names, like `user_id` and `userId`
- a row count that doesn't match what the source said

`info()` prints and returns `None`, so call it on its own line instead of wrapping it in `print()`. `describe()` returns a `DataFrame` with the statistic names as its index, so `stats.loc["mean", "price"]` pulls out one number.

## Docs

- [`DataFrame.head`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html)
- [`DataFrame.info`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html)
- [`DataFrame.describe`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html)

## Examples

**A first look at a small dataset:**

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "city": ["Austin", "Denver", "Boise", "Tulsa"],
        "price": [450000.0, 615000.0, None, 230000.0],
        "beds": [3, 4, 2, 3],
    }
)
print(df.head(2))
#      city     price  beds
# 0  Austin  450000.0     3
# 1  Denver  615000.0     4
print(df.shape)
# (4, 3)
print(list(df.columns))
# ['city', 'price', 'beds']
df.info(memory_usage=False)
# <class 'pandas.DataFrame'>
# RangeIndex: 4 entries, 0 to 3
# Data columns (total 3 columns):
#  #   Column  Non-Null Count  Dtype
# ---  ------  --------------  -----
#  0   city    4 non-null      str
#  1   price   3 non-null      float64
#  2   beds    4 non-null      int64
# dtypes: float64(1), int64(1), str(1)
```

**Summary statistics:**

```Python
stats = df.describe()
print(stats)
#                price      beds
# count       3.000000  4.000000
# mean   431666.666667  3.000000
# std    193153.652136  0.816497
# min    230000.000000  2.000000
# 25%    340000.000000  2.750000
# 50%    450000.000000  3.000000
# 75%    532500.000000  3.250000
# max    615000.000000  4.000000
print(stats.loc["mean", "price"])
# 431666.6666666667
```

# Info & Describe

The [`.head()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html) is good for a quick "sniff test" of a new `DataFrame`, but you'll also want to look at **summary info** about the data. This is where the `.info()` and `.describe()` methods come in.

## Info

The [`.info()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.info.html) prints a concise summary of your `DataFrame`.

```Python
df.info()
```

Prints something like this:

```Python
<class 'pandas.DataFrame'>
RangeIndex: 20 entries, 0 to 19
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype
---  ------  --------------  -----
 0   city    20 non-null     str
 1   price   20 non-null     float64
 2   sqft    19 non-null     float64
dtypes: float64(2), str(1)
memory usage: 472.0 bytes
```

We get a *bunch* of useful info at once:

- The **number of rows** (in this example, `20`)
- The **number of columns** (`3`)
- The **column names** and their **data types** (`str`, `float64`)
- The **count of non-null values** in each column (`sqft` has `19` non-null, meaning `1` missing value)
- The **memory footprint** of the `DataFrame` (`472.0 bytes`)

## Describe

The [`.describe()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.describe.html) digs a bit deeper, generating descriptive statistics for numeric columns by default:

```Python
stats_df = df.describe()
print(stats_df)
```

This `returns` a new `DataFrame` containing the statistics. If you `print` it, the output will look something like this:

```Python
               price         sqft
count      20.000000    19.000000
mean   470250.000000  1575.263158
std    150939.818959   410.573696
min    225000.000000   880.000000
25%    373750.000000  1325.000000
50%    465000.000000  1550.000000
75%    548750.000000  1825.000000
max    815000.000000  2400.000000
```

- **`count`**: Number of non-null (non-missing) values
- **`mean`**: Average value
- **`std`**: Standard deviation (how spread out the values are; higher = more variation)
- **`min`**: Minimum (smallest) value
- **`25%`**: First quartile (25% of values are below this)
- **`50%`**: Median (middle value; half of values are above, half below)
- **`75%`**: Third quartile (75% of values are below this)
- **`max`**: Maximum (largest) value

Because `.describe()` returns a `DataFrame`, you can select from it like any other `DataFrame`. The [`.loc[]` indexer](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html) selects by **label** instead of numeric position.

```Python
stats = df.describe()
price_stats = stats["price"]
print(price_stats.loc["mean"])
# 470250.0
```

# Inspecting Workflow

When you're inspecting a new dataset, here's what "good data" looks like:

1. **Reasonable null counts** – A few missing values are normal, but if 50% of a column is null, that's usually a problem.

2. **Expected data types** – Numbers should use an appropriate numeric type, not `object` (i.e., text).

3. **Realistic min/max values** – Negative ages? Dates in the year 2200? Investigate.

4. **Consistent column names** – If you see `user_id` and `userId`, something's off.

5. **Expected row counts** – Does the number of rows match what you were told about the data?

Real-world data is often messy, so you need to know what you're dealing with. If you see any of the issues mentioned above, it's a sign that **you need to do some data cleaning** before you can conduct any meaningful analysis.

**NOTE**
>When I start working with a dataset, after loading it into a `DataFrame`, the first thing I do is run `.head()`, `.info()`, and `.describe()` in that order. For example:
> 1. **I get a new dataset for last month's sales**.
> 2. I run `.head()` – "Okay, the columns make sense."
> 3. I run `.info()` – "Hmm, 500 null values in the email column seems weird."
> 4. I run `.describe()` – "Wait, the mean price is negative? Must be a bug..."

**NOTE 2**

>A clear inspection order before touching the data: 
> - `.head()` to confirm the data makes sense, 
> - `.info()` to verify the data types and that columns are mostly non-null, 
> - `.describe()` to check that values fall within an expected range. 
>
>Watching for unexpected types, too many nulls, and out-of-range values covers the key red flags to check before any cleaning or analysis.

# Data Properties

In addition to the methods we just covered, `DataFrames` have a few useful properties for figuring out what's inside:

- The [`.shape` property](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.shape.html) returns a tuple of the number of rows and columns in the `DataFrame`.
- The [`.columns` property](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.columns.html) returns the names of the columns.
- The [`.dtypes` property](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dtypes.html) returns the data types of each column.

```Python
df = pd.read_csv("posts.csv")

print(df.shape)
# (997, 3)

print(df.columns)
# Index(['username', 'engagement_rate', 'platform'], dtype='str')

print(df.dtypes)
# username               str
# engagement_rate    float64
# platform               str
# dtype: object
```

In the example above, we have:

- A `DataFrame` with `997` rows and `3` columns
- Columns named `username` (`str`), `engagement_rate` (`float64`), and `platform` (`str`)

You can get similar context by calling the `.info()` method, but these individual properties are convenient when you only need one piece of metadata.

# Inspecting Columns

Once you understand your `DataFrame` as a whole, you can inspect individual `Series` (columns) with a few more tools:

- The [`.unique()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.unique.html) returns an array of the unique values in a `Series`.
- The [`.value_counts()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html) returns a `Series` containing *counts* of unique values.

```Python
df = pd.read_csv("games.csv")

print(df["genre"].unique())
# <StringArray>
# ['RPG', 'Shooter', 'Puzzle']
# Length: 3, dtype: str

print(df["genre"].value_counts())
# genre
# RPG        150
# Shooter    120
# Puzzle      80
# Name: count, dtype: int64
```

In the example above, there are:

- 3 unique values in the `"genre"` column
- 150 rows where `"genre"` is `"RPG"`, `120` rows where it's `"Shooter"`, etc.

**NOTE**
>The `.value_counts()` method lists results in descending order by default.

# Inspecting Column Values in Pandas (II)

After looking at a whole `DataFrame`, check the values inside the columns that matter, especially text and category columns:

- `series.unique()` returns each distinct value once, in order of first appearance. Wrap it in `list()` if you need a plain list.

- `series.nunique()` returns how many distinct values there are.

- `series.value_counts()` returns a `Series` of counts indexed by value, sorted from most to least frequent. Pass `normalize=True` for proportions instead of counts.

Both `unique()` and `value_counts()` skip missing values by default (`value_counts(dropna=False)` includes them). They're the quickest way to spot inconsistent spellings, unexpected labels, and rare values.

## Docs

- [`Series.unique`](https://pandas.pydata.org/docs/reference/api/pandas.Series.unique.html)
- [`Series.value_counts`](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html)
- [`Series.nunique`](https://pandas.pydata.org/docs/reference/api/pandas.Series.nunique.html)

## Examples

**Spotting an inconsistent label:**

```Python
import pandas as pd

genres = pd.Series(["RPG", "Shooter", "RPG", "rpg", "Puzzle", "RPG"], name="genre")
print(list(genres.unique()))
# ['RPG', 'Shooter', 'rpg', 'Puzzle']
print(genres.nunique())
# 4
print(genres.value_counts())
# genre
# RPG        3
# Shooter    1
# rpg        1
# Puzzle     1
# Name: count, dtype: int64
```

# Multiple Conditions

Real-world filtering rarely involves just one condition. Pandas lets you combine conditions using the logical operators `&` ("and") and `|` ("or").

## AND Condition

Say I want to filter for basketball players averaging between `20` and `30` points per game:

```Python
solid_scorers = df[(df["ppg"] >= 20.0) & (df["ppg"] <= 30.0)]
print(solid_scorers)
#             player     team   ppg    status
# 0     Jayson Tatum  Celtics  26.9    active
# 13    Devin Booker     Suns  27.1    active
# 15    Jrue Holiday  Celtics  21.4   injured
```

**NOTE**
>Each condition must be wrapped in its own parentheses when combined: `(condition_1) & (condition_2)`. Leaving them out causes a Python operator precedence error.

## Don't Confuse Operators

**In Pandas, always use `&` and `|` instead of `and` and `or`.**

**We can't use** the regular Python logical operators because they work with single `True`/`False` values. When filtering a `DataFrame`, we're comparing entire `Series` at once.

## OR Condition

Say we want the records for players at the extremes – either bench warmers (under `5` ppg) or superstars (over `35` ppg):

```Python
extreme_scorers = df[(df["ppg"] < 5) | (df["ppg"] > 35)]
print(extreme_scorers)
#               player       team   ppg  status
# 4        Joel Embiid      76ers  35.3  active
# 9   Payton Pritchard    Celtics   4.1  active
# 16       Luka Doncic  Mavericks  38.7  active
```

You can mix `&` and `|` in a single filter – just keep each piece wrapped in parentheses so the grouping is clear.

# Filtering Pandas DataFrames (II)

A *boolean mask* is a `Series` of `True` and `False` values, one per row. `df[mask]` keeps the rows where the mask is `True` and keeps their original index labels. A column comparison like `df["price"] > 20` produces a mask, which you can store in a variable and reuse. Calling `.sum()` on a mask counts the True values.

Combine masks with element-wise operators:

 | **Operator** | **Meaning** |
 | --- | --- |
 | `&` | both conditions are true |
 | `|` | at least one condition is true |
 | `~` | flips `True` and `False` |

Python's `and`, `or`, and `not` **don't work on a whole Series** and raise a `ValueError` about an ambiguous truth value. Wrap each comparison in parentheses, because `&` and `|` **bind tighter than** `>` and `==`.

Methods that build masks for common checks:

- `.isin([...])`: the value is one of the listed values
- `.between(low, high)`: the value is in the range, both ends included by default
- `.notna()` (alias `.notnull()`) and `.isna()`: the value is present or missing

## Docs

- [Boolean indexing](https://pandas.pydata.org/docs/user_guide/indexing.html#boolean-indexing)
- [`Series.isin`](https://pandas.pydata.org/docs/reference/api/pandas.Series.isin.html)
- [`Series.between`](https://pandas.pydata.org/docs/reference/api/pandas.Series.between.html)

## Examples

**Combining and negating conditions:**

```Python
import pandas as pd

games = pd.DataFrame(
    {
        "title": ["Hades", "Celeste", "Halo", "Tetris"],
        "platform": ["Switch", "PC", "Xbox", "Switch"],
        "price": [25.0, 20.0, 40.0, None],
    }
)
print(games[(games["platform"] == "Switch") & (games["price"] < 30)])
#    title platform  price
# 0  Hades   Switch   25.0
print(games[~(games["platform"] == "Switch")])
#      title platform  price
# 1  Celeste       PC   20.0
# 2     Halo     Xbox   40.0
```

**Mask methods:**

```Python
print(games[games["title"].isin(["Halo", "Tetris"])])
#     title platform  price
# 2    Halo     Xbox   40.0
# 3  Tetris   Switch    NaN
print(games[games["price"].between(20, 25)])
#      title platform  price
# 0    Hades   Switch   25.0
# 1  Celeste       PC   20.0
print(games["price"].notna().sum())
# 3
```

**Python's `and` fails on a `Series`:**

```Python
games[(games["price"] > 10) and (games["price"] < 30)]
# ValueError: The truth value of a Series is ambiguous. Use a.empty, a.bool(), a.item(), a.any() or a.all().
```

# The Not Operator

What about `negating` a boolean mask? In Pandas, you use the **`~` operator**, though direct comparisons can still use `!=`.

```Python
# Tracks that are NOT available
unavailable = df[~(df["status"] == "available")]

# Available tracks that are NOT in the US market
available_not_us = df[(df["status"] == "available") & ~(df["market"] == "US")]
```

The `~` flips boolean values – `True` becomes `False` and vice versa.

**NOTE**
>Just like `&` and `|`, wrap the thing you're negating in parentheses: `~(df["market"] == "US")`. It keeps the precedence unambiguous.

# Filter Methods

Pandas provides convenient built-in methods for common filtering operations. Each one returns a boolean `Series` you can use to index a `DataFrame`.

The [`.isin()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.isin.html) checks whether each value in a column appears in a given list:

```Python
target_platforms = df[df["platform"].isin(["PS5", "Switch"])]
```

The [`.between()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.between.html) checks whether values fall within a range (inclusive by default):

```Python
mid_priced = df[df["price"].between(20, 40)]
```

The [`.notnull()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.notnull.html) returns `True` wherever a value is present (not missing):

```Python
rated_games = df[df["metascore"].notnull()]
```

# Binning

"Binning" means grouping *continuous* numbers into *discrete* categories. Say you have some temperature readings, you could "bin" them into three categories: "Cold", "Normal", and "Hot".

Other examples include:

- Instead of raw test scores, you could "bin" them into the letter grades `A`, `B`, `C`, `D`, and `F`.
- Instead of raw star ratings (`3.2`, `4.7`...), you could use tiers (`Low`, `Mid`, `Top`).

So, why bin your data?

- It **simplifies analysis** (patterns are easier to see in groups).
- It **creates segments** for business decisions.
- It **reduces noise** in the data.

The [`pd.cut()` function](https://pandas.pydata.org/docs/reference/api/pandas.cut.html) is an easy way to create "bins" in a `DataFrame`.

Here we create a new `rating_tier` column set to `"Low"`, `"Mid"`, or `"Top"` based on the `rating` column:

```Python
# 0 up to 3 = Low
# above 3 up to 4 = Mid
# above 4 up to 5 = Top
df["rating_tier"] = pd.cut(
    df["rating"],
    bins=[0, 3, 4, 5],
    labels=["Low", "Mid", "Top"],
    include_lowest=True,
)
```

**NOTE**
>The `include_lowest=True` argument makes sure the very first edge (`0`) is included in the lowest bin.

**NOTE 2**
> Use `float("-inf")` and `float("inf")` when the values are unbounded

# Binning Continuous Data With Pandas (II)

*Binning* turns continuous numbers into a few discrete categories, like test scores into letter grades or ratings into `Low`, `Mid`, and `Top`. Groups are easier to compare and report on than raw values, and binning smooths out small differences that don't matter for the question.

`pd.cut(values, bins=edges, labels=names)` assigns each value to an interval between two adjacent edges:

- Intervals **include the right edge and exclude the left** by default, so `bins=[0, 3, 4, 5]` makes `(0, 3]`, `(3, 4]`, and `(4, 5]`.
- `include_lowest=True` also includes the very first edge, so a value of exactly `0` lands in the first bin instead of becoming `NaN`.
- `right=False` flips the rule to **include left edges and exclude right ones**.
- Values **outside every bin** become `NaN`. Use `float("-inf")` and `float("inf")` as outer edges when the ends should be unbounded.
- `labels` needs one fewer name than there are edges.

The result has the `category` dtype, with the labels as its ordered categories.

## Docs

- [`pandas.cut`](https://pandas.pydata.org/docs/reference/api/pandas.cut.html)
- [Categorical data](https://pandas.pydata.org/docs/user_guide/categorical.html)
- [Discretization and quantiling](https://pandas.pydata.org/docs/user_guide/reshaping.html#cut)

## Examples

**Rating tiers:**

```Python
import pandas as pd

ratings = pd.Series([0.0, 2.9, 3.0, 3.5, 4.0, 4.8])
tiers = pd.cut(
    ratings, bins=[0, 3, 4, 5], labels=["Low", "Mid", "Top"], include_lowest=True
)
print(tiers)
# 0    Low
# 1    Low
# 2    Low
# 3    Mid
# 4    Mid
# 5    Top
# dtype: category
# Categories (3, str): ['Low' < 'Mid' < 'Top']
```

**Without include_lowest, the first edge is excluded:**

```Python
print(pd.cut(ratings, bins=[0, 3, 4, 5], labels=["Low", "Mid", "Top"]).tolist())
# [nan, 'Low', 'Low', 'Mid', 'Mid', 'Top']
```

# String Operations

Text data is *especially messy*. Restaurant names don't follow a consistent format, cuisines are typed by hand, menu items drift... it never ends.

Fortunately, Pandas [`.str` methods](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.html) let you transform text columns efficiently. You'll often need to:

- **Standardize case** – `"TACOS"`, `"Tacos"`, and `"tacos"` should all match
- **Remove whitespace** – `" Los Pollos Hermanos "` should be `"Los Pollos Hermanos"`
- **Replace text** – swap spaces for hyphens in every restaurant name
- **Extract patterns** – pull the domain out of a reservation email

Leaving text data in a dirty state causes incorrect groupings, failed joins, and misleading reports!

## Common String Methods

- Applying **uppercase**, **lowercase**, or **title case**:

  ```Python
  df["restaurant"].str.upper()  # ALL CAPS
  df["restaurant"].str.lower()  # all lowercase
  df["city"].str.title()  # Title Case
  ```

- Removing **leading/trailing whitespace**:

  ```Python
  # " Los Pollos Hermanos " becomes "Los Pollos Hermanos"
  df["restaurant"].str.strip()
  ```

- **Replacing text**:

  ```Python
  # Replace spaces with hyphens
  df["restaurant"].str.replace(" ", "-", regex=False)
  ```

- Checking if a string **contains** a given substring:

  ```Python
  # Returns a boolean Series
  df["cuisine"].str.contains("taco")
  ```

- **Splitting** strings into parts:

  ```Python
  # Split a reservation email at the @ symbol
  df["email"].str.split("@")  # Returns a Series of lists
  df["email"].str.split("@").str[1]  # Returns a Series of just the domain parts
  ```

## Chaining

Because each `.str` method returns a new `Series`, you can **chain** them to apply several transformations in a row:

```Python
df["restaurant"].str.strip().str.lower().str.replace(" ", "-", regex=False)
```

# Pandas String Operations (II)

The `.str` accessor runs a string method on every value in a text `Series` and returns a new `Series`. Missing values stay missing instead of raising an error.

Transformations, which return text:

 | Method | Does |
 | --- | --- |
 | `.str.lower()`, `.str.upper()`, `.str.title()` | Standardizes case |
 | `.str.strip()` | Removes leading and trailing whitespace |
 | `.str.replace(old, new, regex=False)` | Replaces literal text | 
 | `.str.split(sep)` | Splits each value into a list |
 | `.str[i]` | Takes item `i` from each string or list | 

Predicates, which return a boolean `Series` you can filter with:

- `.str.contains(pattern)` is *case-sensitive* and treats `pattern` as a regular expression by default. Pass `case=False` to ignore case and `regex=False` to match literal text, since characters like `.` and `+` mean something in a regex.
- `.str.startswith(prefix)` and `.str.endswith(suffix)` match literal text.

On the default `str` dtype, predicates return `False` for missing values. On an `object` column they return *missing values*, which can't be used as a mask, so pass `na=False` there.

Each method returns a **new `Series`**, so calls chain left to right. Assign the result to a column to keep it.

## Docs

- [Working with text data](https://pandas.pydata.org/docs/user_guide/text.html)
- [`Series.str.contains`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.contains.html)
- [`Series.str.replace`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.replace.html)

## Examples

**Cleaning and splitting text:**

```Python
import pandas as pd

df = pd.DataFrame(
    {
        "restaurant": ["  Los Pollos Hermanos ", "TACO town", "Krusty Burger"],
        "email": ["gus@pollos.com", "tim@tacotown.io", "krusty@krusty.biz"],
    }
)
df["restaurant"] = df["restaurant"].str.strip().str.title()
df["domain"] = df["email"].str.split("@").str[1]
print(df[["restaurant", "domain"]])
#             restaurant       domain
# 0  Los Pollos Hermanos   pollos.com
# 1            Taco Town  tacotown.io
# 2        Krusty Burger   krusty.biz
```

**Filtering with predicates:**

```Python
print(df[df["restaurant"].str.contains("taco", case=False)])
#   restaurant            email       domain
# 1  Taco Town  tim@tacotown.io  tacotown.io
print(
    df.loc[
        df["email"].str.endswith(".com") | df["email"].str.startswith("krusty"),
        "restaurant",
    ]
)
# 0    Los Pollos Hermanos
# 2          Krusty Burger
# Name: restaurant, dtype: str
```

**A regex pattern versus a literal:**

```Python
print(df["email"].str.contains("t.w").tolist())
# [False, True, False]
print(df["email"].str.contains("t.w", regex=False).tolist())
# [False, False, False]
```

# Filtering With String Methods

Predicate `.str` methods like these return boolean `Series`, which means you can use them to filter a `DataFrame` just like a numeric comparison. If the source can contain missing values, pass `na=False` or handle them first.

```Python
# Flights whose number contains "UA"
united = df[df["flight_number"].str.contains("UA")]

# Flights whose number starts with "DL"
delta = df[df["flight_number"].str.startswith("DL")]

# Flights whose route ends with "-JFK"
to_jfk = df[df["route"].str.endswith("-JFK")]
```

- [`.str.contains(sub)`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.contains.html) – `True` if the substring appears anywhere
- [`.str.startswith(prefix)`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html) – `True` if the string starts with `prefix`
- [`.str.endswith(suffix)`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.endswith.html) – `True` if the string ends with `suffix`

## Case Sensitivity

`.str.contains()` is case-sensitive by default, so `"DELAYED"` won't match `"delayed"`. Pass `case=False` to match regardless of case:

```Python
# Matches "delayed", "Delayed", "DELAYED", etc.
df[df["status"].str.contains("delayed", case=False)]
```

## Combining String Filters

Just like numeric conditions, you can combine string conditions with `&` and `|`:

```Python
# Delta flights that are currently delayed
df[
    df["flight_number"].str.startswith("DL")
    & df["status"].str.contains("delayed", case=False)
]
```

# Sorting Data

Pandas provides a convenient [`.sort_values()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html) to sort a `DataFrame` by column values.

```Python
# Sort by a single column (ascending by default)
df_sorted = df.sort_values("price")

# Sort in descending order
df_sorted = df.sort_values("price", ascending=False)
```

You can **get the top N rows** by chaining [`.head()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.head.html) after sorting:

```Python
# 10 most expensive listings
priciest = df.sort_values("price", ascending=False).head(10)

# 5 cheapest listings
cheapest = df.sort_values("price").head(5)
```

## Sorting by Multiple Columns

To sort by multiple columns, pass a *list* of column names. Pandas **sorts by the first column, then breaks ties with the next**:

```Python
# Sort by type first, then by price within each type
df_sorted = df.sort_values(["property_type", "price"])

# Mix ascending and descending
df_sorted = df.sort_values(
    ["property_type", "price"],
    ascending=[True, False],  # type A–Z, then price high–low
)
```

A second sort column is great for **deterministic tie-breaking**. If two listings have the same price, sorting by `listing_id` next guarantees the same order every time.

# Sorting Pandas DataFrames (II)

`df.sort_values(by)` returns a new `DataFrame` ordered by one or more columns. Rows keep their original index labels.

- Sorting is ascending by default. Pass `ascending=False` for descending.

- Pass a list of columns to sort by the first and break ties with the next. `ascending` can be a matching list, like `[True, False]`.

- Missing values go **last** by default, in either direction. `na_position="first"` puts them first.

- Chain `.head(n)` after a sort to get the top or bottom `n` rows.

With the default single-column sort (`kind="quicksort"`), rows that tie *aren't guaranteed to keep their original order*. Add a unique column, like an ID, as a final tie-breaker, or pass `kind="stable"`, when the order has to be repeatable.

`df.sort_index()` sorts by the row labels instead of a column, which puts a filtered frame back in label order or orders a frame indexed by IDs or timestamps. Both methods accept `inplace=True` to *modify* the original and return `None`, but reassigning the result is more common.

## Docs

- [`DataFrame.sort_values`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_values.html)
- [`DataFrame.sort_index`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_index.html)
- [Sorting in the user guide](https://pandas.pydata.org/docs/user_guide/basics.html#sorting)

## Examples

**Multiple columns with mixed directions:**

```Python
import pandas as pd

listings = pd.DataFrame(
    {
        "listing_id": [101, 102, 103, 104],
        "type": ["condo", "house", "condo", "house"],
        "price": [310_000, 450_000, None, 380_000],
    }
)
print(listings.sort_values(["type", "price"], ascending=[True, False]))
#    listing_id   type     price
# 0         101  condo  310000.0
# 2         103  condo       NaN
# 1         102  house  450000.0
# 3         104  house  380000.0
```

**Missing values first, then back to label order:**

```Python
by_price = listings.sort_values("price", na_position="first")
print(by_price)
#    listing_id   type     price
# 2         103  condo       NaN
# 0         101  condo  310000.0
# 3         104  house  380000.0
# 1         102  house  450000.0
print(by_price.sort_index())
#    listing_id   type     price
# 0         101  condo  310000.0
# 1         102  house  450000.0
# 2         103  condo       NaN
# 3         104  house  380000.0
```

# More Sorting

The [`.sort_index()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.sort_index.html) sorts a `DataFrame` by its index (the row labels) instead of by a column's values.

After filtering, those labels are often out of order. Sorting by index is also particularly handy when you've set a custom index like string IDs or timestamps.

```Python
# Sort by index
df_sorted = df.sort_index()

# Sort by index in descending order
df_sorted = df.sort_index(ascending=False)
```

## In-Place Sorting

By default, `.sort_values()` returns a *new* `DataFrame`. Pass `inplace=True` to modify the original instead:

```Python
df.sort_values("close_price", inplace=True)
```

## Handling Missing Values

Real market data has gaps. You can control where `NaN` ("Not a Number") values land in the sorted output:

```Python
# NaN values at the end (the default)
df_sorted = df.sort_values("close_price", na_position="last")

# NaN values at the beginning
df_sorted = df.sort_values("close_price", na_position="first")
```

This matters any time you sort by a numeric column that has missing values.

# Conditional Updates

Filtering creates a new `DataFrame` containing only the rows that match a condition. But sometimes you may want to keep all rows while updating some of them.

For this, we can use [`.loc[]`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html) with a boolean mask and a column name:

```Python
needs_service = df["battery_level"] < 20
df.loc[needs_service, "status"] = "needs service"
```

The first input to `.loc[]` is a mask that selects rows with `battery_level` under `20`; the second input selects the `status` column as the one to update. Rows with a low battery level will get a `status` of `"needs service"`, while other rows are left unchanged.

**NOTE**
>Assigning through `.loc[]` **modifies** the `DataFrame` directly. If you need to preserve the original data, create a copy before updating rows.

## Update Operations

You can also perform an operation on the selected values. For example, to increment the count of connection retries for offline devices:

```Python
is_offline = df["status"] == "offline"
df.loc[is_offline, "retry_count"] += 1
```

**NOTE**
> Don't try to do this with a chained assignment like `df[is_offline]["retry_count"] += 1`. The first selection produces a **temporary `DataFrame`**, so the update *never reaches* `df`. Pandas will also emit a [`ChainedAssignmentError` warning](https://pandas.pydata.org/docs/reference/api/pandas.errors.ChainedAssignmentError.html).

# Conditional Updates in Pandas (II)

`df.loc[mask, column] = value` updates one column only in the rows where a boolean mask is `True`. **Filtering drops** the other rows, while a **conditional update keeps** every row and changes some of them.

- The value can be a scalar or an expression computed from the same rows.
- Augmented assignment works too: `df.loc[mask, "count"] += 1`.
- Reuse one mask to update several columns for the same rows. Build the mask once, before the first update, if an update changes a column the mask reads.
- Assigning to a column that doesn't exist yet creates it, and rows outside the mask get `NaN`.

`.loc` assignment modifies the `DataFrame` *in place*, so call `.copy()` first when the original has to stay unchanged. Chained assignment like `df[mask]["status"] = "x"` **never** reaches `df`: the first selection returns a new object, the update lands on that, and Pandas emits a `ChainedAssignmentError` warning.

## Docs

- [`DataFrame.loc`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.loc.html)
- [Setting values with `.loc`](https://pandas.pydata.org/docs/user_guide/indexing.html#selection-by-label)
- [Copy-on-Write and chained assignment](https://pandas.pydata.org/docs/user_guide/copy_on_write.html#chained-assignment)

## Examples

**Updating a subset of rows:**

```Python
import pandas as pd

orders = pd.DataFrame(
    {
        "order_id": [1, 2, 3],
        "status": ["paid", "pending", "pending"],
        "attempts": [1, 2, 4],
    }
)
stuck = orders["attempts"] >= 2
orders.loc[stuck, "status"] = "needs review"
orders.loc[stuck, "attempts"] += 10
print(orders)
#    order_id        status  attempts
# 0         1          paid         1
# 1         2  needs review        12
# 2         3  needs review        14
```

**Chained assignment does nothing:**

```Python
orders[stuck]["status"] = "cancelled"
print(orders["status"].tolist())
# ['paid', 'needs review', 'needs review']
```

# Data Cleaning

Raw data kinda sucks. It usually has problems like:

- **Missing values**: `NaN`, `None`, empty strings
- **Duplicates**: the same record shows up more than once
- **Wrong types**: numbers stored as strings
- **Inconsistent formats**: `2024-01-15` vs. `01/15/2024` vs. `Jan 15, 2024`
- **Invalid data**: ages of `200`, negative prices, future dates

Before you analyze anything, you need to make the data consistent enough to trust. That's **data cleaning**: finding problems, deciding what to do about them, and making those fixes repeatable.

## **Cleaning Is Not Optional**

"Garbage in, garbage out" is the basic rule of data work. If the input is dirty, so's the output.

The more you can *standardize* and *automate* your cleaning with tools like Pandas or Polars, the easier it is to produce usable results.

**NOTE**
>You'll spend 60–80% of your time cleaning data. Get it right, and make it repeatable, so you don't keep fixing the same messes by hand.
>
>I have 3 rules:
>
> 1. Handle missing data explicitly in code
> 2. Always validate after cleaning
> 3. Keep the original data by only cleaning a copy

# Handling Missing Values

Missing data is everywhere. People skip fields, systems fail to populate values, imports go awry.

You generally have three options: **remove it**, **fill it in**, or **leave it**. Which one is right depends on the situation. Sometimes a missing value is actually meaningful, but sometimes it's an artifact of system failure.

## Detecting Missing Values

Pandas uses several markers for missing data, including [`NaN`](https://pandas.pydata.org/docs/user_guide/missing_data.html), [`NaT`](https://pandas.pydata.org/docs/reference/api/pandas.NaT.html), and `None`, depending on the column type.

The nice part: [`isna()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isna.html) and [`isnull()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.isnull.html) treat *all* of those values as missing. `isna()` is more common, but they do basically the same thing:

```Python
# Check for nulls
df.isna()  # Returns a boolean DataFrame
df.isnull()  # Same result

# Count nulls per Series
df.isna().sum()

# Count nulls in full DataFrame
df.isna().sum().sum()
```

## Drop Missing Values

The [`dropna()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html) removes rows (or columns) with nulls:

```Python
# Drop rows with any nulls
df = df.dropna()

# Drop rows where specific column is null
df = df.dropna(subset=["customer_id"])

# Drop columns with any nulls
df = df.dropna(axis="columns")
```

## Fill-In Missing Values

The [`fillna()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.fillna.html) replaces nulls with a given value:

```Python
# Fill with zero
df["discount_amount"] = df["discount_amount"].fillna(0)

# Fill with the mean (i.e. average) value of the column
df["order_total"] = df["order_total"].fillna(df["order_total"].mean())

# Forward fill (reuse the last valid value)
df["shipment_status"] = df["shipment_status"].ffill()

# Fill different values per column
df = df.fillna(
    {
        "discount_amount": 0,
        "shipment_status": "unknown",
        "order_total": df["order_total"].median(),
    }
)
```

# Missing Data in Pandas (II)

Pandas marks missing values differently depending on the column type: `NaN` in numeric and default `str` columns, `NaT` in `datetime` columns, and `None` or `pd.NA` in some others. `isna()` (alias `isnull()`) and `notna()` treat *all* of them as missing, so use those instead of comparing with `==`. **Note `NaN == NaN` is `False`**.

Counting is the first step: `df.isna().sum()` gives missing values per column, because `True` counts as `1`.

There are three ways to handle a missing value, and the right one depends on what the gap means:

 | Approach | Method | Use when |
 | --- | --- | --- |
 | Drop | `dropna()` | The row can't be used without the value. `subset=[...]` limits the check to required columns, and `axis="columns"` drops columns instead |
 | Fill | `fillna(value)` | There's a sensible default, like `0` or a column's mean or median. A dict fills each column with its own value |
 | Fill from neighbors | `ffill()`, `bfill()` | Rows are ordered and the previous or next value is a reasonable stand-in |
 | Leave it | nothing | The gap is meaningful, or any fill would be invented data |

Aggregations like `.sum()` and `.mean()` skip missing values by default.

## Docs

- [Working with missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
- [`DataFrame.dropna`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.dropna.html)
- [`DataFrame.fillna`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.fillna.html)

## Examples

**Finding missing values:**

```Python
import pandas as pd

orders = pd.DataFrame(
    {
        "customer_id": ["c1", None, "c3", "c4"],
        "discount": [5.0, None, None, 2.0],
        "status": ["shipped", None, "delayed", None],
    }
)
print(orders.isna().sum())
# customer_id    1
# discount       2
# status         2
# dtype: int64
print(orders.isna().sum().sum())
# 5
```

**Dropping and filling:**

```Python
print(orders.dropna(subset=["customer_id"]))
#   customer_id  discount   status
# 0          c1       5.0  shipped
# 2          c3       NaN  delayed
# 3          c4       2.0      NaN
print(orders.fillna({"discount": 0, "status": "unknown"}))
#   customer_id  discount   status
# 0          c1       5.0  shipped
# 1         NaN       0.0  unknown
# 2          c3       0.0  delayed
# 3          c4       2.0  unknown
print(orders["status"].ffill().tolist())
# ['shipped', 'shipped', 'delayed', 'delayed']
```

# Handling Duplicates

Duplicate records are sadly very common. In distributed systems, it's often easier to allow an event to be recorded more than once than to guarantee it happens *exactly* once... but they can obviously ruin your analysis.

## Why Do Duplicates Occur?

"At-least-once delivery" is a common cause, but other sources include:

- An Excel jockey accidentally copies and pastes the same rows twice
- A Database export has duplicate rows due to an erroneous join
- Webhook retries create repeated records

## Detecting Duplicates

Pandas gives you the [`duplicated()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html), which returns a boolean `Series`: each `True` value indicates a duplicate row (or duplicate key) in the `DataFrame`. So, you can use it to filter them out:

```Python
duplicates_mask = df.duplicated()
# [False, False, True, False, True, ...]

df = df[duplicates_mask]  # Keep only the duplicates
```

Alternatively, you can only check for duplicates based on specific columns:

```Python
duplicates_mask = df.duplicated(subset=["order_id", "purchase_time"])
```

Or, you can keep the last occurrence of each duplicate instead of the first (default):

```Python
duplicates_mask = df.duplicated(keep="last")
```

## Removing Duplicates

The [`drop_duplicates()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html) outright removes duplicate rows:

```Python
df = df.drop_duplicates()
```

Similarly, it has some useful options:

```Python
# keep last occurrence instead
df = df.drop_duplicates(keep="last")

# keep NO occurrences
df = df.drop_duplicates(keep=False)

# only consider specific columns for duplicates
df = df.drop_duplicates(subset=["order_id", "purchase_time"])
```

# Finding and Removing Duplicates in Pandas (II)

Duplicate rows inflate counts and skew averages. They show up from retried webhooks, at-least-once event delivery, bad joins, and copy-pasted spreadsheet rows. Before removing anything, decide what makes a record unique: every column matching, or a key like an order ID.

`duplicated()` returns a boolean mask that marks repeats, which is useful for inspecting them. `drop_duplicates()` returns a new `DataFrame` without them. Both take the same options:

 | Option | Effect |
 | --- | --- | 
 | `subset=[...]` | Compares only these columns instead of the whole row | 
 | `keep="first"` | Default. The first occurrence survives and later ones are duplicates |
 | `keep="last"` | The last occurrence survives |
 | `keep=False` | Every row in a duplicate group is marked or dropped |

`keep` **picks by position**, so sort first when a specific record should win, like the most recently updated one.

## Docs

- [`DataFrame.duplicated`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html)
- [`DataFrame.drop_duplicates`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html)
- [Duplicate labels and duplicate rows](https://pandas.pydata.org/docs/user_guide/duplicates.html)

## Examples

**Exact duplicates and key duplicates:**

```Python
import pandas as pd

orders = pd.DataFrame(
    {
        "order_id": [1, 2, 2, 3, 3],
        "status": ["paid", "pending", "pending", "pending", "shipped"],
        "updated": [1, 1, 1, 1, 2],
    }
)
print(orders.duplicated().tolist())
# [False, False, True, False, False]
print(orders.duplicated(subset=["order_id"], keep=False).tolist())
# [False, True, True, True, True]
```

**Keeping the newest record for each key:**

```Python
latest = orders.sort_values(["order_id", "updated"]).drop_duplicates(
    subset=["order_id"], keep="last"
)
print(latest)
#    order_id   status  updated
# 0         1     paid        1
# 2         2  pending        1
# 4         3  shipped        2
```

# Type Normalization

Raw data is so often the wrong type. Numbers, dates, and booleans often arrive as strings:` "100"`, `"2024-01-15"`, `"Yes"`.

**Type normalization** means converting values into the types that make the most sense. Say you want the average shipping cost from an order export, but the values are strings:

```Python
df["shipping_cost"] = ["7.25", "12.00", "4.50"]
df["shipping_cost"].mean()
# TypeError
```

## Converting to Numeric

[`pd.to_numeric()`](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html) converts strings to numbers:

```Python
# Convert a column to numeric
df["shipping_cost"] = pd.to_numeric(df["shipping_cost"], errors="coerce")

# Now you can do math
df["shipping_cost"].mean()
```

The `errors="coerce"` option turns unconvertible values into `NaN` instead of crashing your code.

## Checking Types

Before you convert anything, check what you actually have:

```Python
# Show types of all columns
print(df.dtypes)

# Check a specific column
print(df["shipping_cost"].dtype)
```

# Type Normalization in Pandas

*Type normalization* converts raw values into the types that fit them. CSV imports, APIs, and spreadsheets often deliver numbers, dates, and booleans as text, and text columns don't support math: calling `.mean()` on a `str` column raises `TypeError`, and sorting text puts `"10"` before `"9"`.

Check what you have with `df.dtypes` or `df["col"].dtype`, then convert:

- `pd.to_numeric(series)` parses numeric text into `int64` or `float64`. By default a value it can't parse raises `ValueError`. With `errors="coerce"`, those values become `NaN`, so failures show up in `isna()` counts instead of stopping the script.

- `series.astype(type)` converts every value to a type you name, like `str`, `int`, or `float`. It raises on values that can't convert. `astype(str)` is a common way to make a mixed column all text before using `.str` methods on it.

Some values need cleanup before they parse. Strip symbols like `%`, `$`, or `,` with `.str.replace(..., regex=False)` first.

## Docs

- [`pandas.to_numeric`](https://pandas.pydata.org/docs/reference/api/pandas.to_numeric.html)
- [`Series.astype`](https://pandas.pydata.org/docs/reference/api/pandas.Series.astype.html)
- [dtypes in the user guide](https://pandas.pydata.org/docs/user_guide/basics.html#dtypes)

## Examples

**Coercing bad values to `NaN`:**

```Python
import pandas as pd

shipping = pd.Series(["7.25", "12.00", "free", "4.50"])
print(shipping.dtype)
# str
costs = pd.to_numeric(shipping, errors="coerce")
print(costs)
# 0     7.25
# 1    12.00
# 2      NaN
# 3     4.50
# dtype: float64
print(costs.mean())
# 7.916666666666667
```

**Cleaning before converting:**

```Python
prices = pd.Series(["$1,200", "$85", "$40"])
print(
    pd.to_numeric(
        prices.str.replace("$", "", regex=False).str.replace(",", "", regex=False)
    )
)
# 0    1200
# 1      85
# 2      40
# dtype: int64
```

**Mixed values to text:**

```Python
codes = pd.Series([1001, "A17", 2.5])
print(codes.astype(str).tolist())
# ['1001', 'A17', '2.5']
```

**Without `errors="coerce"`:**

```Python
pd.to_numeric(shipping)
# ValueError: Unable to parse string "free" at position 2
```

# Converting Types

If you need to go from a number back to a string, use the [`.astype()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.astype.html):

```Python
df["customer_id"] = df["customer_id"].astype(str)
```

This is especially useful when you have a column with mixed types: the `astype()` call will convert any individual number rows into strings.

Also, remember that sometimes conversion isn't straightforward and needs to start with some basic cleanup. For example, say we need to remove a `%` sign and then convert from a string to a number... we can use `str.replace()` before using `pd.to_numeric()`:

```Python
df["discount"] = df["discount"].str.replace("%", "", regex=False)
df["discount"] = pd.to_numeric(df["discount"], errors="coerce")
```

# Cleaning Dates

Dates are messy because everyone writes them differently. `2024-01-15`, `01/15/2024`, and `Jan 15, 2024` are all the same day, but completely different strings.

The [`pd.to_datetime()` function](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html) can convert dates into a single `datetime64[us]` type. Pass `format="mixed"` when the input contains multiple formats. It can also handle invalid dates with the `errors="coerce"` option, which turns them into `NaT` ("Not a Time").

```Python
# Parse mixed formats
df["date"] = pd.to_datetime(df["date"], format="mixed")

# Coerce invalid values to NaT
df["date"] = pd.to_datetime(df["date"], format="mixed", errors="coerce")
```

# Parsing Datetimes in Pandas

`pd.to_datetime()` converts a column of date strings into a `datetime64` column, so you can sort, compare, and do date math on it. `2024-01-15`, `01/15/2024`, and `Jan 15, 2024` all become the same timestamp.

- `format="%Y-%m-%d"` (or any `strptime`-style format) parses a single known format, which is faster and catches surprises.
- `format="mixed"` infers the format for each value separately. Use it only when the source does mix formats, since ambiguous values like `01/02/2024` get guessed as month first.
- By default, a value that can't be parsed raises an error. `errors="coerce"` turns it into `NaT` ("Not a Time"), which `isna()` and `dropna()` treat as missing.

Once a column is a datetime, the `.dt` accessor pulls out parts of each value as a new `Series`:

 | Accessor | Returns |
 | --- | --- |
 | `.dt.year`, `.dt.month`, `.dt.day` | Calendar parts as numbers |
 | `.dt.hour` | Hour, `0` to `23` |
 | `.dt.dayofweek` | `0` for Monday to `6` for Sunday |
 | `.dt.quarter` | `1` to `4` |
 | `.dt.day_name()` | `"Monday"`, `"Tuesday"`, ... |
 | `.dt.date` | Plain `datetime.date` values |

## Docs

- [`pandas.to_datetime`](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
- [Datetimelike properties (`.dt`)](https://pandas.pydata.org/docs/reference/series.html#datetimelike-properties)
- [Time series and date functionality](https://pandas.pydata.org/docs/user_guide/timeseries.html)

## Examples

**Mixed formats and invalid values:**

```Python
import pandas as pd

raw = pd.Series(["2024-01-15", "01/15/2024", "Jan 15, 2024 14:30", "soon"])
dates = pd.to_datetime(raw, format="mixed", errors="coerce")
print(dates)
# 0   2024-01-15 00:00:00
# 1   2024-01-15 00:00:00
# 2   2024-01-15 14:30:00
# 3                   NaT
# dtype: datetime64[us]
print(dates.isna().sum())
# 1
```

**Pulling out date parts:**

```Python
valid_dates = dates.dropna()
print(valid_dates.dt.day_name().tolist())
# ['Monday', 'Monday', 'Monday']
print(valid_dates.dt.hour.tolist())
# [0, 0, 14]
print(valid_dates.dt.quarter.tolist())
# [1, 1, 1]
```

**A failed parse without errors="coerce":**

```Python
pd.to_datetime(raw, format="mixed")
# pandas._libs.tslibs.parsing.DateParseError: Unknown datetime string format, unable to parse: soon
```

# Working With Date Values

Once a column is a `datetime`, you can ask time-based questions.

- What hour do orders spike?
- Which quarter had the most signups?
- Which weekday is ~~cursed~~ has fewer sales?

Pandas exposes date helpers through the [`.dt` accessor](https://pandas.pydata.org/docs/reference/series.html#datetimelike-properties), so you can pull out a Series of date parts directly:

```Python
df["signup_year"] = df["signup_at"].dt.year  # 2024
df["signup_month"] = df["signup_at"].dt.month  # 1 = January
df["signup_day"] = df["signup_at"].dt.day  # 15
df["signup_hour"] = df["signup_at"].dt.hour  # 0-23
df["signup_weekday"] = df["signup_at"].dt.dayofweek  # 0 = Monday
df["signup_quarter"] = df["signup_at"].dt.quarter  # 2 (April-June)
df["signup_day_name"] = df["signup_at"].dt.day_name()  # "Monday"
```

# Data Validation

Even after nulls and type conversions, data still isn't clean if the values are **impossible**. For example, product ratings can't exceed 5 stars, and order totals can't be negative.

Data validation has to start with: "Do these values match my expectations?". Just use boolean masks to find rows breaking the rules, for example, using the `between()` method:

```Python
valid_ratings = df["rating"].between(1, 5)

num_valid_ratings = int(valid_ratings.sum())
```

# Validating Data with Boolean Masks

A value can have the right type and still be impossible: a rating of 7 on a 1 to 5 scale, a negative order total, a username with two characters. Validation turns those business rules into boolean masks, one rule per mask:

- `series.between(low, high)` checks a range, inclusive on both ends by default.
- Plain comparisons like `df["total"] >= 0` check one-sided limits.
- `series.str.len()` returns each string's length, so `.str.len() == 32` or `.str.len().between(5, 20)` checks text length.
- `&` combines rules into a single "row is valid" mask, and `~` flips it to find the bad rows.

Missing values fail every comparison, so a `NaN` rating counts as invalid under `between()`.

Dropping invalid rows silently hides problems. Count them first (`.sum()` on a mask counts `True` values) and keep that count in a summary or log, then filter with `df[valid]`.

## Docs

- [`Series.between`](https://pandas.pydata.org/docs/reference/api/pandas.Series.between.html)
- [`Series.str.len`](https://pandas.pydata.org/docs/reference/api/pandas.Series.str.len.html)
- [Boolean indexing](https://pandas.pydata.org/docs/user_guide/indexing.html#boolean-indexing)

## Examples

**Checking rules and keeping a count:**

```Python
import pandas as pd

reviews = pd.DataFrame(
    {
        "username": ["ada_l", "bo", "grace_h", "linus_t"],
        "rating": [4.5, 3.0, 7.0, None],
    }
)
good_rating = reviews["rating"].between(1, 5)
good_name = reviews["username"].str.len().between(5, 20)
valid = good_rating & good_name

print(valid.tolist())
# [True, False, False, False]
print(f"dropping {(~valid).sum()} of {len(reviews)} rows")
# dropping 3 of 4 rows
print(reviews[valid])
#   username  rating
# 0    ada_l     4.5
```

# String Length

I often find myself needing to check the length of a string column. For example, a `username` should be at least `5` characters long, but perhaps no more than `20`.

```Python
df = df[(df["username"].str.len() >= 5) & (df["username"].str.len() < 20)]
```

Alternatively, a `movie_id` might always be a fixed length of `32` characters:

```Python
df = df[df["movie_id"].str.len() == 32]
```

# Validation Summary

If there isn't a trustworthy fix for invalid rows, sometimes it's best just to remove them:

```Python
valid_mask = df["rating"].between(1, 5)
df_clean = df[valid_mask]
```

That said, *silently* dropping bad rows can hide real problems. I like to *add* a validation summary so that the damage remains visible:

```Python
invalid_mask = ~df["rating"].between(1, 5)
validation_summary = {
    "total_rows": len(df),
    "invalid_ratings": invalid_mask.sum(),
}
```

# Data Merging

Real data almost never lives in one neat table. You might have:

- `customers.csv` with customer info
- `orders.csv` with purchases
- `products.csv` with product details

If you want customer names, product details, and order history in one place, you need to *combine* those datasets by matching shared keys. In Pandas you'll usually do that with [`pd.merge()`](https://pandas.pydata.org/docs/reference/api/pandas.merge.html).

We use the term **merge** in Pandas to refer to this process; it's similar to what SQL calls a `JOIN`. Different **join types** answer different kinds of questions.

## Merging Is Usually Necessary

Production data is often **normalized**, which means related information is split across multiple tables to avoid duplication. Analysis usually wants the *opposite*: a wider dataset with the relevant context all in a single place. That's how you answer questions like:

- Which customers bought which products?
- What was revenue by product category?
- Which orders reference missing customers or products?

# Inner and Left Joins

Merging combines `DataFrame`s by matching values in one or more key columns.

```Python
pd.merge(left_df, right_df, on="column_name", how="join_type")
```

This [`pd.merge()`](https://pandas.pydata.org/docs/reference/api/pandas.merge.html) call has four key parameters:

- `left_df`: the first `DataFrame`
- `right_df`: the second `DataFrame`
- `on`: the shared column, also called the key
- `how`: what kind of join to perform (`'inner'`, `'left'`, `'right'`, `'outer'`)

For example, these two `DataFrame`s share a `product_id` key:

```Python
sales = pd.DataFrame(
    {"product_id": ["CHL-482", "TST-731", "OVN-205"], "quantity": [10, 20, 30]}
)

products = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731", "BRW-619"],
        "name": ["ChillVault Mini", "ToastForge Pro", "BrewPilot"],
    }
)
```

And only the rows with `product_id` `CHL-482` and `TST-731` exist in **both** `DataFrame`s.

## Inner Join

An "inner" join only keeps rows where the key exists in **both `DataFrame`s**.

```Python
result = pd.merge(sales, products, on="product_id", how="inner")
print(result)
#   product_id  quantity             name
# 0    CHL-482        10  ChillVault Mini
# 1    TST-731        20   ToastForge Pro
```

**Use inner joins when:** you only want complete matches. If a sale doesn't have a matching product, exclude it.

## Left Join

A "left" join keeps **all** rows from the left `DataFrame`, and adds matching rows from the right `DataFrame`. If there is no match, the right-side columns are filled with `NaN`.

```Python
result = pd.merge(sales, products, on="product_id", how="left")
print(result)
#   product_id  quantity             name
# 0    CHL-482        10  ChillVault Mini
# 1    TST-731        20   ToastForge Pro
# 2    OVN-205        30              NaN
```

This time, all three sales survive the merge. Product `OVN-205` has no matching product data, so its `name` is `NaN`.

**Use left joins when:** your left table is the source of truth. *This is the most common join in analytics*. For example, you may have transactions on the left, and you want to enrich them with user data on the right.

**NOTE**
>Left joins can hide data quality issues. If your right table has duplicate keys, one left-side row can turn into many rows after the merge. Always check the row count before and after!

# Joining DataFrames

`pd.merge(left, right, on="key", how="left")` combines two `DataFrame`s side by side by matching values in one or more key columns. It's the Pandas version of a SQL join, and it's how you put normalized tables (customers, orders, products) back together for analysis.

The `how` argument decides which rows survive:

 | how | Rows kept |
 | --- | --- |
 | `"inner"` | Only keys found in both tables (the default) |
 | `"left"` | Every left row, plus matching right data |
 | `"right"` | Every right row, plus matching left data | 
 | `"outer"` | Every key from either table, sorted by key |

A kept row with no match gets `NaN` in the other table's columns, and **integer columns turn into `float64` to hold it**. Left joins are the usual choice when one table is the source of truth, like transactions enriched with user details. Outer joins show gaps on both sides, which makes them useful for audits. A right join is a left join with the arguments swapped.

Other parameters for awkward keys and columns:

- `left_on="prod_id", right_on="id"` matches keys with different names. Both columns end up in the result, so drop one.
- `on=["store", "date"]` matches on a composite key, when one column doesn't identify a (single) row. Joining on only part of the key pairs every row with every partial match.
- `suffixes=("_sale", "_list")` names clashing non-key columns (left and right have columns with the same name that aren't used as a  join/key column), which otherwise get `_x` and `_y`. Renaming the column before the merge works too.

If the right table repeats a key, each matching left row is duplicated once per repeat. Compare row counts before and after merging.

## Docs

- [`pandas.merge`](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- [Database-style joins](https://pandas.pydata.org/docs/user_guide/merging.html#merge)
- [Comparison with SQL joins](https://pandas.pydata.org/docs/getting_started/comparison/comparison_with_sql.html#join)

# Examples

**Join types:**

```Python
import pandas as pd

sales = pd.DataFrame({"sku": ["A1", "B2", "C3"], "qty": [10, 20, 30]})
products = pd.DataFrame(
    {"sku": ["A1", "B2", "D4"], "name": ["kettle", "toaster", "blender"]}
)

print(pd.merge(sales, products, on="sku", how="inner"))
#   sku  qty     name
# 0  A1   10   kettle
# 1  B2   20  toaster
print(pd.merge(sales, products, on="sku", how="left"))
#   sku  qty     name
# 0  A1   10   kettle
# 1  B2   20  toaster
# 2  C3   30      NaN
print(pd.merge(sales, products, on="sku", how="outer"))
#   sku   qty     name
# 0  A1  10.0   kettle
# 1  B2  20.0  toaster
# 2  C3  30.0      NaN
# 3  D4   NaN  blender
```

**Different key names and clashing columns:**

```Python
orders = pd.DataFrame({"product": ["A1", "B2"], "price": [9.0, 18.0]})
catalog = pd.DataFrame({"sku": ["A1", "B2"], "price": [12.0, 20.0]})

merged = pd.merge(
    orders, catalog, left_on="product", right_on="sku", suffixes=("_paid", "_list")
)
print(merged.drop(columns="sku"))
#   product  price_paid  price_list
# 0      A1         9.0        12.0
# 1      B2        18.0        20.0
```

**A composite key:**

```Python
visits = pd.DataFrame(
    {
        "store": ["Austin", "Austin", "Boise"],
        "day": ["Mon", "Tue", "Mon"],
        "visits": [50, 70, 20],
    }
)
staff = pd.DataFrame(
    {"store": ["Austin", "Austin"], "day": ["Mon", "Tue"], "staff": [3, 4]}
)

print(pd.merge(visits, staff, on="store", how="left"))
#    store day_x  visits day_y  staff
# 0  Austin   Mon      50   Mon    3.0
# 1  Austin   Mon      50   Tue    4.0
# 2  Austin   Tue      70   Mon    3.0
# 3  Austin   Tue      70   Tue    4.0
# 4   Boise   Mon      20   NaN    NaN

print(pd.merge(visits, staff, on=["store", "day"], how="left"))
#     store  day  visits  staff
# 0  Austin  Mon      50    3.0
# 1  Austin  Tue      70    4.0
# 2   Boise  Mon      20    NaN
```

# Outer Joins

Outer joins are less common than *inner* and *left*, but they can be useful to solve specific problems. As for "right" joins... **they're dumb**. A right join is just a left join with the `DataFrame`s swapped. Don't use them.

An "outer" join keeps all rows from **both** `DataFrame`s, filling in `NaN` where data is missing from either side.

```Python
sales = pd.DataFrame(
    {"product_id": ["CHL-482", "TST-731", "OVN-205"], "quantity": [10, 20, 30]}
)

products = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731", "BRW-619"],
        "name": ["ChillVault Mini", "ToastForge Pro", "BrewPilot"],
    }
)

result = pd.merge(sales, products, on="product_id", how="outer")
print(result)
#   product_id  quantity             name
# 0    BRW-619       NaN        BrewPilot
# 1    CHL-482      10.0  ChillVault Mini
# 2    OVN-205      30.0              NaN
# 3    TST-731      20.0   ToastForge Pro
```

With this join, everything survives the merge. Product `OVN-205` has a `name` of `NaN`, and product `BRW-619` has a quantity of `NaN`.

**Use outer joins when:** you want to see everything, including gaps. This is especially useful for audits and data quality checks.

## Comparing Join Results

Count rows to understand your data overlap:

```Python
inner_count = len(pd.merge(sales, products, on="product_id", how="inner"))
left_count = len(pd.merge(sales, products, on="product_id", how="left"))
outer_count = len(pd.merge(sales, products, on="product_id", how="outer"))

print(f"Inner: {inner_count}")  # 2 (only matches)
print(f"Left: {left_count}")  # 3 (all sales)
print(f"Outer: {outer_count}")  # 4 (everything)
```

In a larger dataset, if `inner_count` were much smaller than `left_count`, you'd probably have a lot of sales with invalid product IDs. That's a data-quality problem worth investigating.

# Merging on Different Keys

Sometimes the key columns you want to use in a merge have **different names across tables**, so a simple `on="column"` isn't enough. One table might call the key `prod_id` while another calls it `id`.

```Python
sales = pd.DataFrame({"prod_id": ["CHL-482", "TST-731"], "quantity": [10, 20]})
products = pd.DataFrame(
    {"id": ["CHL-482", "TST-731"], "name": ["ChillVault Mini", "ToastForge Pro"]}
)
```

Use `left_on` and `right_on` to tell Pandas which columns should be matched up:

```Python
result = pd.merge(sales, products, left_on="prod_id", right_on="id", how="left")
print(result)
#    prod_id  quantity       id             name
# 0  CHL-482        10  CHL-482  ChillVault Mini
# 1  TST-731        20  TST-731   ToastForge Pro
```

Notice that both `prod_id` and `id` are in the result! They're redundant, so it's common practice to drop one:

```Python
result = result.drop(columns="id")
```

**NOTE**
>You'll see this pattern constantly in database work. Real systems are far from guaranteed to use the same column names across tables.

# Merging on Composite Keys

A more nuanced problem is that sometimes a **single column isn't enough to uniquely identify a row**. In such cases, we need a **composite key**, i.e., a key made from two or more columns.

Say we have daily sales data organized by store:

```Python
sales = pd.DataFrame(
    {
        "store": ["Seattle", "Seattle", "Portland"],
        "date": ["2024-01-01", "2024-01-02", "2024-01-01"],
        "sales": [100, 150, 200],
    }
)

targets = pd.DataFrame(
    {
        "store": ["Seattle", "Seattle"],
        "date": ["2024-01-01", "2024-01-02"],
        "target": [120, 130],
    }
)
```

If we *merge only on `store`*, we'll get an invalid result:

```Python
bad_result = pd.merge(sales, targets, on="store", how="left")
print(bad_result)
#       store      date_x  sales      date_y  target
# 0   Seattle  2024-01-01    100  2024-01-01   120.0
# 1   Seattle  2024-01-01    100  2024-01-02   130.0
# 2   Seattle  2024-01-02    150  2024-01-01   120.0
# 3   Seattle  2024-01-02    150  2024-01-02   130.0
# 4  Portland  2024-01-01    200         NaN     NaN
```

`Seattle` matched every `Seattle` row in `targets`, even when the dates didn't match! So we have 4 rows for Seattle instead of 2, with **messy** duplicated `date` columns. The problem is that we need to look at both `store` *and* `date` to uniquely identify the correct target for each sales record.

## Multiple Key Columns

`pd.merge()` supports composite keys by allowing you to specify multiple columns in the `on` parameter:

```Python
result = pd.merge(sales, targets, on=["store", "date"], how="left")
print(result)
#       store        date  sales  target
# 0   Seattle  2024-01-01    100   120.0
# 1   Seattle  2024-01-02    150   130.0
# 2  Portland  2024-01-01    200     NaN
```

Now rows are merged only when `store` and `date` both match. Seattle has one `target` for each date, while Portland never appears in `targets`, so its `target` for `2024-01-01` is `NaN`.

# Handling Column Name Conflicts

When two `DataFrame`s share a column name that *isn't* the merge key, Pandas needs to distinguish them in the result. By default, it appends `_x` and `_y` suffixes, which technically works... but is frankly just slop of the non-ai variety.

```Python
sales = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731"],
        "price": [10, 20],  # Sale price
    }
)

products = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731"],
        "price": [12, 25],  # List price
    }
)

result = pd.merge(sales, products, on="product_id", how="left")
print(result)
#   product_id  price_x  price_y
# 0    CHL-482       10       12
# 1    TST-731       20       25
```

Instead, use the `suffixes` parameter to replace `_x` and `_y` with something descriptive:

```Python
result = pd.merge(
    sales, products, on="product_id", how="left", suffixes=("_sale", "_list")
)
print(result)
#   product_id  price_sale  price_list
# 0    CHL-482          10          12
# 1    TST-731          20          25
```

## Rename Before Merging

When you know ahead of time that there are going to be column name conflicts, it's even better to **rename them before doing the merge**:

```Python
products_renamed = products.rename(columns={"price": "list_price"})

# No conflict: 'price' and 'list_price' are already distinct
result = pd.merge(sales, products_renamed, on="product_id", how="left")
print(result)
#   product_id  price  list_price
# 0    CHL-482     10          12
# 1    TST-731     20          25
```

The merge call stays clean, and the resulting columns have unambiguous, self-documenting names.

# Understanding Cardinality

Cardinality is a mathematical term that has somewhat different meanings in different contexts. When talking about merging datasets, cardinality describes *how many times each key appears in each table*. It's a way to understand whether a merge will preserve rows or create extras.

A **key** is the column, or set of columns, used to link rows between datasets during a merge.

When you have duplicate keys, joins can create extra rows. If product `CHL-482` appears twice in your `products` table and once in your `sales` table, that single sale will match both product rows and turn into two rows. If *both* tables have duplicates for the same key, the duplicate explosion gets much worse.

That's why cardinality matters: **it tells you whether repeated keys are expected or not**.

## Types of Cardinality

### One-to-One

Each key appears *once* in both tables.

```
sales:    CHL-482, TST-731, OVN-205  (each appears once)
products: CHL-482, TST-731, OVN-205  (each appears once)
```

This is the easiest case, since there will be no duplicates after merging.

### One-to-Many

Each key appears *once in the left table, but can repeat in the right table*.

```
sales:    CHL-482, TST-731, OVN-205           (each appears once)
products: CHL-482, CHL-482, TST-731, OVN-205  (CHL-482 appears twice)
```

### Many-to-Many

*Both sides have duplicates*.
```
sales:    CHL-482, CHL-482, TST-731  (CHL-482 appears twice)
products: CHL-482, CHL-482, TST-731  (CHL-482 appears twice)
```

This is *dangerous*. `2` sales × `2` product rows = `4` rows for product `CHL-482`!

```Python
# 3 rows, CHL-482 appears twice
sales = pd.DataFrame(
    {"product_id": ["CHL-482", "CHL-482", "TST-731"], "quantity": [10, 15, 20]}
)

# 3 rows, CHL-482 appears twice
products = pd.DataFrame(
    {"product_id": ["CHL-482", "CHL-482", "TST-731"], "price": [100, 105, 200]}
)

merged = pd.merge(sales, products, on="product_id", how="left")
print(merged)
#   product_id  quantity  price
# 0    CHL-482        10    100
# 1    CHL-482        10    105
# 2    CHL-482        15    100
# 3    CHL-482        15    105
# 4    TST-731        20    200
```

We started with 3 sales rows and got 5 merged rows, with 4 of them representing a single product ID.

Many-to-many relationships exist in real data, and they aren't automatically wrong. The problem is joining on them carelessly. You can create duplicate rows that are hard to clean up later.

If you're seeing duplicate keys where there shouldn't be any (a bad export, a key that isn't actually unique, etc.), that's not a Pandas problem. It's a data quality problem worth addressing.

# Cardinality and Safe DataFrame Merges

*Cardinality* describes how many times each key can appear on each side of a merge. It decides whether a merge keeps the row count or multiplies it.

 | Cardinality | Left keys | Right keys | Effect |
 | --- | --- | --- | --- |
 | One-to-one | Unique | Unique | At most one output row per matched key | 
 | One-to-many | Unique | May repeat | One left row can become several | 
 | Many-to-one | May repeat | Unique | Each left row matches at most once | 
 | Many-to-many | May repeat | May repeat | Each key produces left count × right count rows | 

Two left rows and three right rows with the same key produce six output rows. Sometimes that's a real many-to-many relationship, but more often it means duplicate data or a merge key that's missing a column.

A bad merge doesn't raise an exception. It returns the wrong rows. Ways to check one:

- **Compare `len()`** before and after. A left join onto a table with unique keys keeps the left row count.
- **Look for repeated keys** with `df["key"].duplicated().any()` before merging.
- **Compare a trusted total**, like `sales["quantity"].sum()`, before and after.
- **Pass** `validate="one_to_one"`, `"one_to_many"`, or `"many_to_one"` to `pd.merge()`. It raises `MergeError` if the keys break that expectation.
- **Pass** `indicator=True` to add a `_merge` column with `"both"`, `"left_only"`, or `"right_only"` for each row. Filtering on it finds unmatched records, and an outer join shows unmatched records from both sides at once.

## Docs

- [`pandas.merge`](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)
- [Checking for duplicate keys](https://pandas.pydata.org/docs/user_guide/merging.html#merge-key-uniqueness)
- [Merge indicator](https://pandas.pydata.org/docs/user_guide/merging.html#merge-result-indicator)

## Examples

**A many-to-many merge multiplies rows:**

```Python
import pandas as pd

sales = pd.DataFrame({"sku": ["A1", "A1", "B2"], "qty": [10, 15, 20]})
prices = pd.DataFrame({"sku": ["A1", "A1", "B2"], "price": [100, 105, 200]})

merged = pd.merge(sales, prices, on="sku", how="left")
print(len(sales), len(merged))
# 3 5
print(sales["qty"].sum(), merged["qty"].sum())
# 45 70
print(prices["sku"].duplicated().any())
# True
```

**Finding unmatched rows with indicator:**

```Python
catalog = pd.DataFrame({"sku": ["A1", "C3"], "name": ["kettle", "blender"]})
audit = pd.merge(
    sales.drop_duplicates("sku"), catalog, on="sku", how="outer", indicator=True
)
print(audit)
#   sku   qty     name      _merge
# 0  A1  10.0   kettle        both
# 1  B2  20.0      NaN   left_only
# 2  C3   NaN  blender  right_only
print(audit.loc[audit["_merge"] == "left_only", "sku"].tolist())
# ['B2']
```

**validate catches duplicate keys:**

```Python
pd.merge(sales, prices, on="sku", how="left", validate="many_to_one")
# pandas.errors.MergeError: Merge keys are not unique in right dataset; not a many-to-one merge
#
# Duplicates in right:
#  sku
#  A1 ...
```

# Merge Validation

The scary thing about merges is that mistakes can happen silently. The table that comes out of the merge could be missing data or contain duplicates, and your code probably won't raise an exception. The data will just be *wrong*. Bad merges cause problems like:

- Lost revenue data (incomplete joins)
- Duplicate records (many-to-many joins)
- Wrong conclusions (joined on the wrong keys)

So be careful! There are steps you can take to validate merges and catch problems early.

## Row Count Validation

The simplest check: count rows before *and* after merging.

```Python
original_count = len(sales)
merged = pd.merge(sales, products, on="product_id", how="left")
merged_count = len(merged)

if merged_count != original_count:
    print(f"WARNING: Expected {original_count} rows, got {merged_count}")
```

- **For inner joins:** the row count should be *less than or equal* to the left table, when you expect at most one match per left row.
- **For left joins:** the row count should usually *stay the same*. If it grows, the right table probably has duplicate keys.
- **For outer joins:** the row count should be *at least as large* as the larger input table.

If you see record counts that surprise you, inspect the keys before trusting the result.

It can also be helpful to check the right table *directly* for duplicates before merging, since that's where the problem usually is. For example, given a `products` table with a `product_id` key:

```Python
# Check if product_id has duplicates
has_dupes = products["product_id"].duplicated().any()

if has_dupes:
    print("WARNING: Duplicate keys in products table")
    dupes = products[products["product_id"].duplicated(keep=False)]
    print(dupes)
```

## Validating Aggregates

Check that a trusted left-side metric didn't change unexpectedly:

```Python
total_before = sales["quantity"].sum()

merged = pd.merge(sales, products, on="product_id", how="left")
total_after = merged["quantity"].sum()

if total_before != total_after:
    print("ERROR: Totals changed!")
    print(f"Before: {total_before}, After: {total_after}")
```

If totals change, you may have duplicate keys creating extra rows.

## Automatic Validation

The `pd.merge()` function has a `validate` parameter that can catch cardinality mistakes for you:

```Python
merged = pd.merge(sales, products, on="product_id", how="left", validate="many_to_one")
```

You can specify `"one_to_one"`, `"one_to_many"`, or `"many_to_one"`; Pandas raises an error when the keys violate that expectation. `"many_to_many"` is also accepted, but performs no checks.

# Finding Unmatched Records

Merging may reveal that some rows don't match. It's important to identify those records before they degrade the analysis. One indication of match failures is the presence of `NaN` values in the merged `DataFrame`. In a *left* join, you can check a right-side column that is guaranteed to contain a value for every valid match:

```Python
sales = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731", "OVN-205", "BRW-619"],
        "quantity": [10, 20, 15, 25],
    }
)

# BRW-619 is missing!
products = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731", "OVN-205"],
        "name": ["ChillVault Mini", "ToastForge Pro", "CrispWave Oven"],
    }
)

merged = pd.merge(sales, products, on="product_id", how="left")

# Find sales with no matching product
unmatched = merged[merged["name"].isna()]
print(unmatched)

print(f"{len(unmatched)} sales have no matching product")
# 1 sales have no matching product

print(unmatched["product_id"].unique())
# <StringArray>
# ['BRW-619']
# Length: 1, dtype: str
```

This quickly shows us there's a single product ID not found in the `products` table. It's a data quality issue that we can investigate further.

## Merge Indicator

Checking a guaranteed non-null column works in a pinch, but `pd.merge()` also has a tool designed specifically for auditing matches: `indicator=True`.

```Python
merged = pd.merge(sales, products, on="product_id", how="left", indicator=True)
print(merged)
#   product_id  quantity             name     _merge
# 0    CHL-482        10  ChillVault Mini       both
# 1    TST-731        20   ToastForge Pro       both
# 2    OVN-205        15   CrispWave Oven       both
# 3    BRW-619        25              NaN  left_only
```

The new `_merge` column shows where each row came from: `both`, `left_only`, or `right_only`. For a left join, unmatched records are the `left_only` rows:

```Python
unmatched = merged[merged["_merge"] == "left_only"]
print(unmatched["product_id"].unique())
# <StringArray>
# ['BRW-619']
# Length: 1, dtype: str
```

# Multi-Table Joins

What happens when you have more than two datasets to join together? Say you want sales with product names *and* customer names. That's a **multi-table join**.

```Python
sales = pd.DataFrame(
    {
        "sale_id": ["K8mQ2xV7", "N4pL9sR2", "B7vD3kT6"],
        "product_id": ["CHL-482", "TST-731", "CHL-482"],
        "customer_id": ["CUS-4821", "CUS-7316", "CUS-4821"],
        "quantity": [5, 3, 2],
    }
)

products = pd.DataFrame(
    {
        "product_id": ["CHL-482", "TST-731"],
        "product_name": ["ChillVault Mini", "ToastForge Pro"],
        "category": ["Refrigeration", "Toasters"],
    }
)

customers = pd.DataFrame(
    {
        "customer_id": ["CUS-4821", "CUS-7316"],
        "customer_name": ["Alice Chen", "Bob Martinez"],
        "city": ["Seattle", "Portland"],
    }
)
```

The simplest way to handle this is by joining one table at a time, i.e., performing two successive merges:

```Python
# Step 1: Add products to sales
step1 = pd.merge(sales, products, on="product_id", how="left")

# Step 2: Add customers to sales + products
final = pd.merge(step1, customers, on="customer_id", how="left")
```

This works, but the intermediate `DataFrame` wastes memory and is often unnecessary.

## Method Chaining

[Method chaining](https://en.wikipedia.org/wiki/Method_chaining) lets you skip the extra variable:

```Python
result = sales.merge(
    products,
    on="product_id",
    how="left",
).merge(
    customers,
    on="customer_id",
    how="left",
)
```

## Four-Dataset Example

The same pattern scales to four datasets (or to an arbitrarily large number):

```Python
sales = ...  # sale_id, product_id, customer_id, store_id
products = ...  # product_id, product_name, category
customers = ...  # customer_id, customer_name, city
stores = ...  # store_id, store_name, region

complete = (
    sales.merge(products, on="product_id", how="left")
    .merge(customers, on="customer_id", how="left")
    .merge(stores, on="store_id", how="left")
)
```

Just add one table at a time, keep the keys straight, and watch out for overlapping column names.

# Concatenating DataFrames

We've been using `pd.merge()` to combine related `DataFrame`s by matching keys. By default, [`pd.concat()`](https://pandas.pydata.org/docs/reference/api/pandas.concat.html) solves a different problem: stacking them *vertically*. Here, we're literally just adding more records to the `DataFrame`.

Say you have two months of sales data with the same columns:

```Python
sales_jan = pd.DataFrame(
    {
        "sale_id": ["K8mQ2xV7", "N4pL9sR2"],
        "month": ["Jan", "Jan"],
        "amount": [100, 150],
    }
)

sales_feb = pd.DataFrame(
    {
        "sale_id": ["B7vD3kT6", "R2cF8nJ5"],
        "month": ["Feb", "Feb"],
        "amount": [200, 125],
    }
)
```

Concatenate them to create one taller `DataFrame`:

```Python
combined = pd.concat([sales_jan, sales_feb])
print(combined)
#     sale_id  month  amount
# 0  K8mQ2xV7    Jan     100
# 1  N4pL9sR2    Jan     150
# 0  B7vD3kT6    Feb     200
# 1  R2cF8nJ5    Feb     125
```

## Ignore the Index

By default, `pd.concat()` keeps the original index labels from each `DataFrame`. That's why the result above has two rows labeled `0` and two rows labeled `1`.

That's *usually* not what you want! Set `ignore_index=True` to create a fresh sequential index:

```Python
combined = pd.concat([sales_jan, sales_feb], ignore_index=True)
print(combined)
#     sale_id  month  amount
# 0  K8mQ2xV7    Jan     100
# 1  N4pL9sR2    Jan     150
# 2  B7vD3kT6    Feb     200
# 3  R2cF8nJ5    Feb     125
```

Real-world Pandas code is full of [`df.reset_index()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.reset_index.html), `ignore_index=True` on `pd.concat()`, and similar "index hygiene." This is how analysts work around Pandas' quirky default behavior.

# Concatenating DataFrames

`pd.concat([df1, df2, ...])` stacks `DataFrame`s on top of each other, adding rows. Use it to combine datasets with the same columns, like one export per month. A merge matches related rows by key and adds columns. Concatenation lines up columns by name and appends the rows.

- Each input keeps its own index labels by default, so the result can have repeated labels like `0, 1, 0, 1`. `ignore_index=True` gives the result a fresh `0, 1, 2, ...` index.
- A column that only some inputs have is kept, and rows from the other inputs get `NaN` in it. Unexpected `NaN` columns after a concat usually mean the inputs used different names for the same thing.
- `axis="columns"` places frames side by side instead, aligning rows by index label.

## Docs

- [`pandas.concat`](https://pandas.pydata.org/docs/reference/api/pandas.concat.html)
- [Concatenating objects](https://pandas.pydata.org/docs/user_guide/merging.html#concat)
- [Merge, join, concatenate and compare](https://pandas.pydata.org/docs/user_guide/merging.html)

## Examples

**Stacking rows:**

```Python
import pandas as pd

week_1 = pd.DataFrame({"order_id": [101, 102], "amount": [40, 25]})
week_2 = pd.DataFrame({"order_id": [201, 202], "amount": [60, 15]})

print(pd.concat([week_1, week_2]))
#    order_id  amount
# 0       101      40
# 1       102      25
# 0       201      60
# 1       202      15
print(pd.concat([week_1, week_2], ignore_index=True))
#    order_id  amount
# 0       101      40
# 1       102      25
# 2       201      60
# 3       202      15
```

**Mismatched columns:**

```Python
week_3 = pd.DataFrame({"order_id": [301], "total": [90]})
print(pd.concat([week_2, week_3], ignore_index=True))
#    order_id  amount  total
# 0       201    60.0    NaN
# 1       202    15.0    NaN
# 2       301     NaN   90.0
```

# Standardizing Schemas

The `pd.concat()` function works best when the `DataFrames` have the same columns... but real data often doesn't. Before stacking rows from multiple sources, you usually need to standardize the **schema**: the names and meanings of the columns in a dataset.

Imagine a support team that exports incident data from two systems: email and chat.

```Python
email = pd.DataFrame(
    {
        "ticket_id": ["E001", "E002"],
        "opened_at": ["2024-01-01", "2024-01-01"],
        "severity": ["high", "low"],
        "inbox": ["billing", "support"],
    }
)

chat = pd.DataFrame(
    {
        "conversation_id": ["C101", "C102"],
        "started_at": ["2024-01-02", "2024-01-02"],
        "priority": ["high", "medium"],
        "queue": ["support", "sales"],
    }
)
```

The tricky part is that the two `DataFrames` use different column names for the same concepts:

- `conversation_id` vs. `ticket_id`
- `started_at` vs. `opened_at`
- `priority` vs. `severity`
- `queue` vs. `inbox`

If we concatenate these tables as-is, Pandas will keep all the different columns and fill the gaps with `NaN`. The resulting `DataFrame` won't allow for any meaningful analysis... lame. So, we should rename to a common schema:

```Python
email_std = email.rename(columns={"inbox": "source_detail"})

chat_std = chat.rename(
    columns={
        "conversation_id": "ticket_id",
        "started_at": "opened_at",
        "priority": "severity",
        "queue": "source_detail",
    }
)
```

Now both tables have the same core columns: `ticket_id`, `opened_at`, `severity`, and `source_detail`. For clarity, I also like to mark which system each incident came from:

```Python
email_std["source"] = "email"
chat_std["source"] = "chat"
```

Finally, we can concatenate the data:

```Python
combined = pd.concat([email_std, chat_std], ignore_index=True)
print(combined)
#   ticket_id   opened_at severity source_detail source
# 0      E001  2024-01-01     high       billing  email
# 1      E002  2024-01-01      low       support  email
# 2      C101  2024-01-02     high       support   chat
# 3      C102  2024-01-02   medium         sales   chat
```

Now we have one clean incidents table with consistent columns and a clear indication of the source system.

# Schema Standardization for Data Integration

A dataset's *schema* is the set of column names, what each column means, and its type. Two sources often describe the same things with different names, like `ticket_id` and `conversation_id`. Concatenating them as-is keeps both names and fills the gaps with `NaN`, so standardize to one schema first.

A typical pass over each source:

 | Step | What happens | 
 | --- | --- | 
 | Rename | `df.rename(columns={"old": "new"})` maps equivalent fields to shared names | 
 | Tag | A column like `source` records which system each row came from | 
 | Align | Select the same columns, in the same order, from each source | 
 | Combine | `pd.concat(..., ignore_index=True)` stacks the matching frames | 

Matching names isn't enough if the meanings differ. Check that units, value labels (`"hi"` versus `"high"`), and date formats agree too.

## Docs

- [`DataFrame.rename`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rename.html)
- [`pandas.concat`](https://pandas.pydata.org/docs/reference/api/pandas.concat.html)
- [Concatenating objects](https://pandas.pydata.org/docs/user_guide/merging.html#concat)

## Examples

**Two payment exports with different column names:**

```Python
import pandas as pd

card = pd.DataFrame(
    {
        "charge_id": ["ch_1", "ch_2"],
        "amount_usd": [20, 35],
        "card_brand": ["visa", "amex"],
    }
)
wallet = pd.DataFrame({"txn": ["w_9"], "amount": [12], "wallet": ["paypal"]})

print(pd.concat([card, wallet], ignore_index=True))
#   charge_id  amount_usd card_brand  txn  amount  wallet
# 0      ch_1        20.0       visa  NaN     NaN     NaN
# 1      ch_2        35.0       amex  NaN     NaN     NaN
# 2       NaN         NaN        NaN  w_9    12.0  paypal

card_std = card.rename(
    columns={"charge_id": "payment_id", "amount_usd": "amount", "card_brand": "method"}
)
wallet_std = wallet.rename(columns={"txn": "payment_id", "wallet": "method"})
card_std["source"] = "card"
wallet_std["source"] = "wallet"

columns = ["payment_id", "amount", "method", "source"]
payments = pd.concat([card_std[columns], wallet_std[columns]], ignore_index=True)
print(payments)
#   payment_id  amount  method  source
# 0       ch_1      20    visa    card
# 1       ch_2      35    amex    card
# 2        w_9      12  paypal  wallet
```

# Building an Integration Pipeline

Real integration pipelines typically follow the same pattern:

1. Load raw files
2. Standardize the schemas
3. Combine similar datasets
4. Enrich with lookup tables
5. Validate the result

These steps represent the merging and concatenation tools we've been using in this chapter, arranged in a safe order:

- **Standardize first** so that similar datasets can be stacked cleanly
- **Combine rows, then merge lookup tables** to build one enriched fact table
- **Validate before calculating metrics** so you don't build analysis on broken joins

Below is a small pipeline for support ticket data from two systems, plus agent and team reference tables. The goal is to combine the raw ticket exports, enrich them with context, and verify that the enrichment didn't duplicate rows.

## Complete Pipeline

```Python
def create_ticket_dataset(data_dir: str) -> pd.DataFrame:
    # 1. Load all files
    email = pd.read_csv(f"{data_dir}/email_tickets.csv")
    chat = pd.read_csv(f"{data_dir}/chat_tickets.csv")
    agents = pd.read_csv(f"{data_dir}/agents.csv")
    teams = pd.read_csv(f"{data_dir}/teams.csv")

    # 2. Standardize columns
    email_std = email.rename(columns={"inbox": "queue"})
    chat_std = chat.rename(
        columns={
            "conversation_id": "ticket_id",
            "started_at": "opened_at",
        }
    )

    # 3. Add source identifiers
    email_std["source"] = "email"
    chat_std["source"] = "chat"

    # 4. Combine
    combined = pd.concat([email_std, chat_std], ignore_index=True)

    # 5. Enrich with agent information
    with_agents = pd.merge(combined, agents, on="agent_id", how="left")
    if len(with_agents) != len(combined):
        raise ValueError("agent merge changed row count")

    # 6. Enrich with teams
    complete = pd.merge(with_agents, teams, on="team_id", how="left")
    if len(complete) != len(with_agents):
        raise ValueError("team merge changed row count")

    # 7. Calculate metrics
    complete["response_hours"] = complete["response_minutes"] / 60

    return complete
```

That's the whole integration flow in one function. It starts with raw files and returns a clean, analysis-ready `DataFrame`.

## Validation

Always validate after integration. For this pipeline, there are two especially important checks. First, row-count checks catch **accidental duplication**:

```Python
email = pd.read_csv(f"{data_dir}/email_tickets.csv")
chat = pd.read_csv(f"{data_dir}/chat_tickets.csv")
unified = create_ticket_dataset(data_dir)

original_count = len(email) + len(chat)
final_count = len(unified)

if original_count != final_count:
    print(f"ERROR: Expected {original_count}, got {final_count}")
```

Missing-value checks catch **failed lookups**:

```Python
missing_agents = unified["agent_email"].isna().sum()
missing_teams = unified["team_name"].isna().sum()

if missing_agents > 0:
    print(f"WARNING: {missing_agents} tickets missing agent data")

if missing_teams > 0:
    print(f"WARNING: {missing_teams} tickets missing team data")
```

# Aggregation

Raw data is usually rows of individual events: one order, one click, one transaction. Business questions, on the other hand, are usually about **summaries**.

- "What's our total revenue by region?"
- "How many orders did each customer place?"
- "What's the average order value by product category?"

You don't answer these by reading individual rows, but rather by **aggregating**: grouping rows together and calculating summary statistics. Common aggregations include:

- Sums
- Medians
- Counts
- Averages
- Minimums and maximums
- etc

Aggregations take you from `10,000` "raw" order rows to `50` category-level summaries.

# Grouping With Dictionaries

While single-value metrics are useful, many business questions need a breakdown. Total revenue is nice; but total revenue *by product* is better.

That's where **grouping** comes in. Instead of calculating one number, you calculate one value per group: sales **by region**, revenue **by product category**, errors **by error type**, etc.

**NOTE**
>Pandas has a way to group and aggregate data in one step, but we're going to do it "manually" in Python first so you can really understand the concepts.

## The Grouping Challenge

Let's say you have a list of support tickets and want to know how many tickets came from each channel:

```Python
tickets = [
    {"channel": "email", "ticket_id": "T-1"},
    {"channel": "chat", "ticket_id": "T-2"},
    {"channel": "email", "ticket_id": "T-3"},
    {"channel": "phone", "ticket_id": "T-4"},
]
# Expected: {"email": 2, "chat": 1, "phone": 1}
```

You can't use a single accumulator here. You need a dictionary to track each category separately:

1. Create an empty dictionary to store results.
2. For each record, identify the group (the key).
3. Check if that key exists in the dictionary yet.
4. Add or update the value for that key.

```Python
def tickets_by_channel(tickets: list[dict]) -> dict[str, int]:
    counts = {}
    for ticket in tickets:
        channel = ticket.get("channel", "unknown")
        if channel not in counts:
            counts[channel] = 0
        counts[channel] += 1
    return counts
```

## Finding Top Results

What if you want the busiest channels? Easy, just sort and slice.

```Python
sorted_channels = sorted(counts.items(), key=lambda x: x[1], reverse=True)
top_channels = sorted_channels[:n]
```

- The [`.items()`](https://docs.python.org/3/library/stdtypes.html#dict.items) method gives us the dictionary's (key, value) pairs as tuples.
- The `key=lambda x: x[1]` argument tells [`sorted()`](https://docs.python.org/3/library/functions.html#sorted) to sort by the *second* value in each tuple, in our case, **ticket count**.

# Grouping in Pandas

[`groupby()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) is the built-in way to aggregate in Pandas. It uses the **split-apply-combine** pattern.

```Python
orders = pd.DataFrame(
    {
        "region": ["West", "East", "West", "East", "West"],
        "revenue": [100, 200, 150, 300, 250],
    }
)

revenue_by_region = orders.groupby("region")["revenue"].sum()
```

The result:

```
region
East    500
West    500
```

Here's what happened:

1. **Split** – Pandas grouped the rows by `region` (`West` rows together, `East` rows together)
2. **Apply** – `.sum()` ran on each group's `revenue` column
3. **Combine** – Pandas returned the results as a single `Series`, with the group keys (`region`) as its index

You can run other aggregation functions as well, once you've grouped the data:

```Python
orders.groupby("region")["revenue"].mean()  # average
orders.groupby("region")["revenue"].count()  # number of non-null values
orders.groupby("region")["revenue"].min()  # smallest value
orders.groupby("region")["revenue"].max()  # largest value
```

# Grouping and Aggregating in Pandas

`df.groupby("col")` turns row-level data into one summary per group using *split-apply-combine*: split the rows by the key's values, apply a calculation to each group, and combine the results into a new `Series` or `DataFrame` indexed by the group keys.

- Select a column, then aggregate: `df.groupby("region")["revenue"].sum()`. `mean()`, `count()`, `min()`, `max()`, `median()`, and `nunique()` work the same way.
- Pass a list to group by every combination of several columns: `groupby(["region", "category"])`. The result has a multi-level index, in the order you listed the columns.
- `.size()` counts rows per group, including rows with missing values. `.count()` counts non-missing values in a column.
- `.agg(["sum", "mean"])` runs several functions and returns one column per function.
- Named aggregation, `.agg(out_name=("source_col", func))`, picks the output column names and can pull from different source columns. `func` can be a string like `"sum"`, a lambda, or a named function that takes a `Series` and returns one value.
- Group keys become the index. `.reset_index()` turns them back into columns, and `.reset_index(name="n")` names the values column when the result is a `Series`.

Groups come back sorted by key by default (`sort=False` keeps first-appearance order), and rows with a missing key are dropped unless you pass `dropna=False`.

## Docs

- [`DataFrame.groupby`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)
- [Group by: split-apply-combine](https://pandas.pydata.org/docs/user_guide/groupby.html)
- [Named aggregation](https://pandas.pydata.org/docs/user_guide/groupby.html#named-aggregation)

## Examples

**One key, one column:**

```Python
import pandas as pd

orders = pd.DataFrame(
    {
        "region": ["West", "East", "West", "East", "West"],
        "category": ["Books", "Books", "Toys", "Toys", "Books"],
        "revenue": [500, 300, 200, 400, 150],
        "units": [5, 2, 4, 8, 1],
    }
)
print(orders.groupby("region")["revenue"].sum())
# region
# East    700
# West    850
# Name: revenue, dtype: int64
```

**Several keys, counted:**

```Python
print(orders.groupby(["region", "category"]).size().reset_index(name="orders"))
#   region category  orders
# 0   East    Books       1
# 1   East     Toys       1
# 2   West    Books       2
# 3   West     Toys       1
```

**Several functions and named outputs:**

```Python
print(orders.groupby("category")["revenue"].agg(["sum", "max"]))
#           sum  max
# category
# Books     950  500
# Toys      600  400

summary = orders.groupby("category").agg(
    total_revenue=("revenue", "sum"),
    avg_units=("units", "mean"),
    revenue_spread=("revenue", lambda s: s.max() - s.min()),
)
print(summary.reset_index())
#   category  total_revenue  avg_units  revenue_spread
# 0    Books            950   2.666667             350
# 1     Toys            600   6.000000             200
```

# Category Type

If a column repeats the same small set of labels over and over, plain strings are wasteful. Pandas' [`category` type](https://pandas.pydata.org/docs/user_guide/categorical.html) stores each label once, then uses compact integer codes under the hood. This saves memory and speeds up operations like grouping, sorting, and filtering. It's great for things like:

- membership_tier: `"free"`, `"pro"`, `"enterprise"`
- region: `"West"`, `"Midwest"`, `"Northeast"`, `"South"`
- ticket_status: `"open"`, `"pending"`, `"closed"`

You can convert a column to category with [`astype()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.astype.html):

```Python
df["region"] = df["region"].astype("category")
```

## Grouping by Category

If you use `groupby()` on a category column, `observed=True` keeps the result focused on categories that actually appear in the data:

```Python
df.groupby("region", observed=True)["sales_lead"].count()
```

# Categorical Data in Pandas

The `category` dtype is for columns that repeat a small, fixed set of labels, like regions, statuses, or membership tiers. Pandas stores each distinct label once and represents every row with a small integer code, which uses less memory than repeating the strings and speeds up grouping and sorting.

- `series.astype("category")` converts a column. The categories default to the distinct values, sorted.
- `series.cat.categories` lists the allowed labels, and `series.cat.codes` shows the integer code for each row.
- `pd.Categorical(values, categories=[...], ordered=True)` sets an explicit order, so sorting and comparisons like `< "high"` follow it instead of alphabetical order.
- Assigning a label that isn't one of the categories raises a `TypeError`.

Grouping by a categorical column takes an `observed` argument. `observed=True` (the default since Pandas 3.0) returns only categories that appear in the data. `observed=False` returns every defined category, including empty ones, which is useful when a report must list every possible value.

## Docs

- [Categorical data](https://pandas.pydata.org/docs/user_guide/categorical.html)
- [`CategoricalDtype`](https://pandas.pydata.org/docs/reference/api/pandas.CategoricalDtype.html)
- [`DataFrame.groupby`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html)

## Examples

**Converting a column:**

```Python
import pandas as pd

tiers = pd.Series(["pro", "free", "free", "enterprise", "free"]).astype("category")
print(tiers.cat.categories.tolist())
# ['enterprise', 'free', 'pro']
print(tiers.cat.codes.tolist())
# [2, 1, 1, 0, 1]
```

**An ordered category with an unused label:**

```Python
tickets = pd.DataFrame(
    {
        "priority": pd.Categorical(
            ["low", "high", "low"], categories=["low", "medium", "high"], ordered=True
        ),
        "hours": [2, 9, 4],
    }
)
print(tickets.sort_values(["priority", "hours"]))
#   priority  hours
# 0      low      2
# 2      low      4
# 1     high      9
print(tickets.groupby("priority", observed=True)["hours"].sum())
# priority
# low     6
# high    9
# Name: hours, dtype: int64
print(tickets.groupby("priority", observed=False)["hours"].sum())
# priority
# low       6
# medium    0
# high      9
# Name: hours, dtype: int64
```

# Grouping by Multiple Columns

Sometimes one grouping column isn't enough. If you group only by `region`, you can answer:

>"How much revenue did each region generate?"

But if you group by `region` and `category`, you can answer:

>"How much revenue did each product category generate in each region?"

Pass a list of column names to `groupby()` to group by more than one column.

```Python
orders = pd.DataFrame(
    {
        "region": ["West", "East", "West", "East", "West"],
        "category": [
            "Electronics",
            "Electronics",
            "Clothing",
            "Clothing",
            "Electronics",
        ],
        "revenue": [500, 300, 200, 400, 150],
    }
)

revenue_by_region_category = orders.groupby(["region", "category"])["revenue"].sum()
print(revenue_by_region_category)
# region  category
# East    Clothing       400
#         Electronics    300
# West    Clothing       200
#         Electronics    650
```

This creates one group for every **unique combination** of `region` and `category`. `West` + `Electronics` is a different group from `East` + `Electronics`.

## Order Matters

The *order* of the columns controls the order of the grouped result:

```Python
orders.groupby(["category", "region"])["revenue"].sum()
```

**NOTE**
>I recommend starting with a single `groupby` column. Get the result you expect, then add more columns. Debugging a multi-column `groupby` all at once is painful.

## Counting Group Sizes

The `.size()` method counts the rows in each group. It returns a `Series` *indexed by the group keys*, so to get back to a tidy `DataFrame`, **reset the index**. The `name` parameter labels the new column of counts:

```Python
counts = orders.groupby(["region", "category"]).size().reset_index(name="order_count")
print(counts)
#   region     category  order_count
# 0   East     Clothing            1
# 1   East  Electronics            1
# 2   West     Clothing            1
# 3   West  Electronics            2
```

# Multiple Aggregations

Often you need more than one summary per group: total revenue, average order value, and largest sale all at once. The [`.agg()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.agg.html) lets you apply multiple aggregation functions in a single call: just pass a list of function names.

```Python
orders = pd.DataFrame(
    {
        "category": [
            "Electronics",
            "Electronics",
            "Clothing",
            "Clothing",
            "Electronics",
        ],
        "revenue": [500, 300, 200, 400, 150],
    }
)

summary = orders.groupby("category")["revenue"].agg(["sum", "mean", "max"])
print(summary)
#              sum        mean  max
# category
# Clothing     600  300.000000  400
# Electronics  950  316.666667  500
```

The result is a `DataFrame` with one column per aggregation, each named after the function that produced it.

## Common Aggregation Functions

These strings work with `.agg()`:

 | Function | What it does |
 | --- | --- |
 | `'sum'` | Total |
 | `'mean'` | Average | 
 | `'count'` | Number of non-null values | 
 | `'size'` | Number of rows | 
 | `'min'` | Minimum value | 
 | `'max'` | Maximum value | 
 | `'std'` | Standard deviation | 
 | `'nunique'` | Number of unique values | 

**NOTE**
>`count` **excludes** `NaN` values, while `size` **includes** them. If your data has missing values, the difference matters.

# Named Aggregations

Passing a list to `.agg()` names the output columns after the functions themselves: `sum`, `mean`, `max`. That's fine for a quick look, but a real(tm) report has descriptive names, and sometimes the stats you need come from *different* columns. [Named aggregations](https://pandas.pydata.org/docs/reference/api/pandas.api.typing.DataFrameGroupBy.aggregate.html) solve both problems at once.

Use keyword arguments inside `.agg()`, where each keyword is the output column name and its value is a tuple of `(source_column, function)`:

```Python
orders = pd.DataFrame(
    {
        "category": ["Electronics", "Electronics", "Clothing", "Clothing"],
        "revenue": [500, 300, 200, 400],
        "quantity": [1, 2, 3, 1],
    }
)

summary = orders.groupby("category").agg(
    total_revenue=("revenue", "sum"),
    avg_revenue=("revenue", "mean"),
    total_units=("quantity", "sum"),
    order_count=("revenue", "count"),
)
print(summary)
#              total_revenue  avg_revenue  total_units  order_count
# category
# Clothing               600        300.0            4            2
# Electronics            800        400.0            3            2
```

Every output column has exactly the name you gave it, and the four columns pull from two different source columns in a single call.

# Custom Aggregations

Built-in functions like `sum` and `mean` cover most cases, but sometimes you need a calculation that doesn't exist out-of-the-box, like a revenue range. Luckily, you can pass custom functions to [`.agg()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.agg.html) using **lambda functions** or regular ol' **named functions**.

```Python
orders = pd.DataFrame(
    {
        "category": ["Electronics", "Electronics", "Clothing", "Clothing", "Clothing"],
        "revenue": [500, 100, 200, 400, 350],
        "cost": [300, 60, 100, 200, 175],
    }
)

summary = orders.groupby("category").agg(
    revenue_range=("revenue", lambda x: x.max() - x.min()),
)
```

You can also just define a regular named function, and pass it in:

```Python
def revenue_range(series):
    return series.max() - series.min()


summary = orders.groupby("category").agg(
    spread=("revenue", revenue_range),
)
```

**NOTE**
>If your lambda is longer than one line of logic, write a named function instead. Named functions are easier to test and debug.

## Mixing Custom and Built-in Functions

There's nothing wrong with using custom functions *and* built-in ones in the same `.agg()` call:

```Python
summary = orders.groupby("category").agg(
    total_revenue=("revenue", "sum"),
    order_count=("revenue", "count"),
    revenue_spread=("revenue", lambda x: x.max() - x.min()),
)
```

# Pivot Tables

A pivot table reshapes data from **long format** (many rows, few columns) to **wide format** (fewer rows, more columns). Think of it as a `groupby` that spreads one column's values into new columns.

**NOTE**
>Pivot tables are often exactly what you want in a report or dashboard – they map 1:1 to what stakeholders expect to see.

## Long vs. Wide Format

In long format, every observation is a *row*:

 | team | priority | response_minutes |
 | --- | --- | --- |
 | Support | high | 45 |
 | Support | low | 12 |
 | Billing | high | 60 |
 | Billing | low | 20 |

In wide format, categories become *columns*:

 | team | high | low |
 | --- | --- | --- |
 | Support | 45 | 12 |
 | Billing | 60 | 20 |

## Creating a Pivot Table

Use [`pd.pivot_table()`](https://pandas.pydata.org/docs/reference/api/pandas.pivot_table.html):

```Python
tickets = pd.DataFrame(
    {
        "team": ["Support", "Support", "Billing", "Billing", "Support", "Billing"],
        "priority": ["high", "low", "high", "low", "high", "low"],
        "response_minutes": [45, 12, 60, 20, 30, 25],
    }
)

pivot = pd.pivot_table(
    tickets,
    values="response_minutes",
    index="team",
    columns="priority",
    aggfunc="mean",
)
```

**NOTE**
>Pivot for presentation, but keep long format for computation. Long format is usually easier to work with for further analysis.

## Handling Missing Combinations

If some group combinations don't exist, you'll get `NaN`. Use `fill_value` to replace missing combinations:

```Python
pivot = pd.pivot_table(
    tickets,
    values="response_minutes",
    index="team",
    columns="priority",
    aggfunc="mean",
    fill_value=0,
)
```

# Pivot Tables in Pandas

A pivot table reshapes *long* data (one row per observation) into a *wide* grid: one row per value of one field, one column per value of another, and a summary in each cell. It's a `groupby` on two keys with the second key spread across the columns.

`pd.pivot_table(df, values=..., index=..., columns=..., aggfunc=...):`

 | Argument | Sets |
 | --- | --- | 
 | `index` | The row groups | 
 | `columns` | The field whose values become column headers | 
 | `values` | The column to summarize | 
 | `aggfunc` | The summary, `"mean"` by default. A list like `["mean", "max"]` adds a block of columns per function | 
 | `fill_value` | A replacement for cells whose row and column combination never occurs (NaN otherwise) | 

With a list of functions, the result has two column levels: the function on top and the pivoted values below, so `pivot["max"]["high"]` selects one column. Those layered labels are awkward to compute with, so keep data long for analysis and pivot at the end for presentation.

## Docs

- [`pandas.pivot_table`](https://pandas.pydata.org/docs/reference/api/pandas.pivot_table.html)
- [Reshaping and pivot tables](https://pandas.pydata.org/docs/user_guide/reshaping.html#pivot-table)

## Examples

**Long to wide:**

```Python
import pandas as pd

tickets = pd.DataFrame(
    {
        "team": ["Support", "Support", "Billing", "Billing", "Support", "Sales"],
        "priority": ["high", "low", "high", "low", "high", "low"],
        "minutes": [45, 12, 60, 20, 30, 15],
    }
)
print(pd.pivot_table(tickets, values="minutes", index="team", columns="priority"))
# priority  high   low
# team
# Billing   60.0  20.0
# Sales      NaN  15.0
# Support   37.5  12.0
```

**Counting, with missing combinations filled:**

```Python
counts = pd.pivot_table(
    tickets,
    values="minutes",
    index="team",
    columns="priority",
    aggfunc="count",
    fill_value=0,
)
print(counts)
# priority  high  low
# team
# Billing      1    1
# Sales        0    1
# Support      2    1
```

**Two functions at once:**

```Python
both = pd.pivot_table(
    tickets, values="minutes", index="team", columns="priority", aggfunc=["mean", "max"]
)
print(both)
#           mean         max
# priority  high   low  high   low
# team
# Billing   60.0  20.0  60.0  20.0
# Sales      NaN  15.0   NaN  15.0
# Support   37.5  12.0  45.0  12.0
print(both["max"]["high"].tolist())
# [60.0, nan, 45.0]
```

# Pivot Table Aggregations

A pivot table can calculate more than one summary at a time, which is useful when a report needs multiple views of the same data, like:

- Average response time by support team and priority
- Maximum response time by support team and priority

Pass a list of functions to `aggfunc`:

```Python
tickets = pd.DataFrame(
    {
        "team": ["Support", "Support", "Billing", "Billing", "Support", "Billing"],
        "priority": ["high", "low", "high", "low", "high", "low"],
        "response_minutes": [45, 12, 60, 20, 30, 25],
    }
)

# Calculate both mean and max
pivot = pd.pivot_table(
    tickets,
    values="response_minutes",
    index="team",
    columns="priority",
    aggfunc=["mean", "max"],
)
print(pivot)
#             mean        max
# priority    high   low high low
# team
# Billing     60.0  22.5   60  25
# Support     37.5  12.0   45  12
```

The result has a set of columns for each *aggregation function*. Read it in two layers:

1. The top column level is the aggregation function, `mean` or `max`.
2. The second column level is the pivoted value, `high` or `low`.

So `mean -> high` means average response time for high-priority tickets, while `max -> high` means the slowest high-priority response time.

## When to Use Multiple Aggregations

Multiple pivot aggregations are useful for compact report tables, since they let you compare related metrics without building several separate pivots. But they can create awkward column labels.

If you need clean column names for more analysis, a named `groupby().agg()` is often easier to work with.

# Star Schema

Now that we know how to aggregate data, let's talk about how to *organize* it. In a [star schema](https://en.wikipedia.org/wiki/Star_schema), data is split into **fact tables** and **dimension tables**. Fact tables sit in the center, and dimension tables branch out like points of a star.

```

                         CUSTOMERS
                    +----------------------+
                    | customer_id (PK)     |
                    | name                 |
                    | region               |
                    +----------------------+
                      |
                      | 1
                      |
                      | *
+---------------+     |     +--------------------+     +-----------------+
|    STORES     |     |     |      ORDERS        |     |    PRODUCTS     |
|---------------|     +-----|--------------------|-----+-----------------|
| store_id (PK) | 1 ------- | order_id           |     | product_id (PK) |
| city          |           | customer_id (FK)   |     | name            |
| region        |           | product_id (FK)    |     | category        |
+---------------+           | store_id (FK)      |     +-----------------+
                            | date_id (FK)       |
                            | quantity           |
                            | revenue            |
                            +---------+----------+
                                      |
                                      | *
                                      | 1
                           +--------------+
                           |    DATES     |
                           |--------------|
                           | date_id (PK) |
                           | month        |
                           | quarter      |
                           | year         |
                           +--------------+

       DIMENSION TABLES                         FACT TABLE
       -----------------                         -----------
       Customers, Stores,                        Orders
       Products, Dates

       Facts = what happened.
       Dimensions = descriptive context.

```

A fact table stores events: things that happened. Each row represents one event, like an order placed, a payment processed, or a page viewed.

## What Makes a Fact Table

Fact tables have 4 types of columns:

1. **Event key** – an ID for the event, like `order_id` (optional)
2. **Foreign keys** – references to dimension tables (`customer_id`, `product_id`, `store_id`)
3. **Metrics** – measurable values (`revenue`, `quantity`, `discount_amount`)
4. **Timestamps** – when the event occurred (`order_date`, `payment_time`)

```Python
orders = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-9P4X", "ORD-3D8V", "ORD-6N1R"],
        "customer_id": ["CUS-4821", "CUS-7316", "CUS-4821", "CUS-2059"],
        "product_id": ["CHL-482", "TST-731", "CHL-482", "OVN-205"],
        "order_date": ["2024-01-15", "2024-01-15", "2024-01-16", "2024-01-16"],
        "quantity": [2, 1, 3, 1],
        "revenue": [1598.00, 129.00, 2397.00, 349.00],
    }
)
```

**NOTE**
>No customer names or product descriptions – just IDs, metrics, and timestamps. The descriptive details live elsewhere, in dimension tables.

## Benefits of Fact Tables

Fact tables are where your metrics live. When someone asks, "What's total revenue by region?" the revenue comes from a fact table. You join it to dimension tables to get the region.

Keeping facts separate from descriptive data means:

- **No duplication** – customer name appears once in the customer table, not on every order
- **Consistent metrics** – one source of truth for revenue, quantity, etc.
- **Flexible analysis** – join to any dimension table to slice the data differently

# Star Schema Data Modeling

A *star schema* organizes analytical data as one central fact table surrounded by dimension tables.

 | Table type | One row per | Contains |
 | --- | --- | --- |
 | Fact | Event, like an order or a page view | An event ID, foreign keys to dimensions, numeric metrics, and timestamps | 
 | Dimension | Entity, like a customer or a product | The entity's key plus descriptive attributes like names, regions, and categories | 

**Facts hold the numbers** you sum and average. **Dimensions hold the labels** you filter and group by. To answer "revenue by region", join the customer dimension onto the order facts and group by its region column.

Splitting the data this way stores each customer's name once instead of on every order, keeps one source for each metric, and lets the same facts be sliced by any dimension. A dimension's key has to be unique, or joining it to the facts duplicates fact rows.

Building a model from a flat export usually means selecting each entity's columns and running `drop_duplicates()` to get one row per entity, then keeping only keys, metrics, and timestamps in the fact table.

## Docs

- [Understand star schema (Microsoft)](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)
- [Dimensional modeling techniques (Kimball Group)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/)

## Examples

**Splitting a flat table into facts and a dimension:**

```Python
import pandas as pd

flat = pd.DataFrame(
    {
        "order_id": [1, 2, 3],
        "customer_id": ["c1", "c2", "c1"],
        "customer_name": ["Ada", "Grace", "Ada"],
        "region": ["West", "East", "West"],
        "revenue": [120.0, 80.0, 45.0],
    }
)
dim_customers = flat[["customer_id", "customer_name", "region"]].drop_duplicates()
fact_orders = flat[["order_id", "customer_id", "revenue"]]
print(dim_customers)
#   customer_id customer_name region
# 0          c1           Ada   West
# 1          c2         Grace   East
```

**Joining back to answer a question:**

```Python
by_region = fact_orders.merge(dim_customers, on="customer_id", validate="many_to_one")
print(by_region.groupby("region")["revenue"].sum())
# region
# East     80.0
# West    165.0
# Name: revenue, dtype: float64
```

# Grain Validation

The **grain** of a table is *what one row represents*. An `orders` table might have one row per order, or one row per line item. Getting this wrong leads to double-counting and incorrect numbers in every report that uses the table.

## Why Grain Matters

If your `orders` table has a grain of "one row per order" but accidentally contains duplicate order IDs, every aggregation will be inflated:

```Python
# This looks fine...
orders = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-9P4X", "ORD-9P4X", "ORD-3D8V"],
        "revenue": [50, 75, 75, 100],
    }
)

# But total revenue is wrong
print(orders["revenue"].sum())  # 300, but it should be 225
```

**NOTE**
>Order `ORD-9P4X` appears twice, and revenue is overcounted by $75. This is a **grain violation**.

## Validating

Use `.duplicated()` to check whether your grain is valid:

```Python
# Check for duplicate order IDs
duplicates = orders[orders.duplicated(subset=["order_id"], keep=False)]
print(f"Found {len(duplicates)} rows with duplicate order_ids")
```

If you get zero duplicates, your grain is valid.

## Multi-Column Grain

Sometimes *multiple columns* define the grain. An order line item table might have a grain of "one row per order + product combination":

```Python
line_items = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-7K2M", "ORD-9P4X", "ORD-9P4X"],
        "product_id": ["CHL-482", "TST-731", "CHL-482", "OVN-205"],
        "quantity": [2, 1, 3, 1],
    }
)

# Validate: no duplicate order_id + product_id combinations
dupes = line_items.duplicated(subset=["order_id", "product_id"])
print(f"Grain violations: {dupes.sum()}")  # 0, so the grain is valid
```

# Table Grain and Grain Validation

A table's *grain* is what one row represents: one row per order, one row per order line item, one row per device per day. Sums and counts are only correct when the rows match the declared grain. If an orders table promises one row per order but contains an order twice, every revenue total that includes it is inflated.

The columns that identify a row at that grain form the **grain key**. It can be one column (`order_id`) or several (`order_id` plus `product_id` for line items). Repeats in part of a composite key are expected, since several line items share an `order_id`. Only repeats of the *whole key* are violations.

- **Check**: `df.duplicated(subset=key).sum()` should be `0`. Add `keep=False` to see *every row involved*, not just the extra copies.
- **Fix** exact copies, like a double-loaded batch, with `drop_duplicates()`. If rows share a key but other values differ, find out why before dropping any of them.
- If the table is finer-grained than the question, **roll it up** with `groupby(key).agg(...)` instead of deduplicating. Line items summed per `order_id` give one row per order.

## Docs

- [`DataFrame.duplicated`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.duplicated.html)
- [`DataFrame.drop_duplicates`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.drop_duplicates.html)
- [Declare the grain (Kimball Group)](https://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/grain/)

## Examples

**A grain violation inflates totals:**

```Python
import pandas as pd

orders = pd.DataFrame({"order_id": ["A", "B", "B", "C"], "revenue": [50, 75, 75, 100]})
print(orders["revenue"].sum())
# 300
print(orders.duplicated(subset=["order_id"]).sum())
# 1
print(orders.drop_duplicates()["revenue"].sum())
# 225
```

**Rolling line items up to the order grain:**

```Python
items = pd.DataFrame(
    {
        "order_id": ["A", "A", "B"],
        "product_id": ["p1", "p2", "p1"],
        "line_revenue": [30, 20, 75],
    }
)
print(items.duplicated(subset=["order_id", "product_id"]).sum())
# 0
print(
    items.groupby("order_id").agg(
        revenue=("line_revenue", "sum"), lines=("product_id", "count")
    )
)
#           revenue  lines
# order_id
# A              50      2
# B              75      1
```

# Fixing Grain Violations

You found some duplicate rows. Now what? The fix depends on *why* the duplicates exist.

The most common sign of a grain violation is inflated numbers. Revenue is higher than expected, counts are too large, or averages look off.

**NOTE**
>Gut checks are worth the moment they take. Before you run an aggregation, ask yourself: what do I expect? If the result matches your expectation, move on. If it doesn't, dig in – something *may* be wrong with your grain.

## Strategy 1: Drop Exact Duplicates

If rows are completely identical, they're likely data loading errors. Just use `drop_duplicates()`:

```Python
orders = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-7K2M", "ORD-9P4X", "ORD-3D8V"],
        "customer_id": ["CUS-4821", "CUS-4821", "CUS-7316", "CUS-2059"],
        "revenue": [50.00, 50.00, 75.00, 100.00],
    }
)


clean = orders.drop_duplicates()
print(clean["revenue"].sum())  # 225, correct
```

You can also keep the first, last, or no occurrence of each duplicate group (default is "first"):

```Python
clean = orders.drop_duplicates(keep="first")
clean = orders.drop_duplicates(keep="last")
clean = orders.drop_duplicates(keep=False)
```

**NOTE**
>Only use `drop_duplicates()` when you're confident the duplicates are truly redundant. If two rows share an `order_id` but have different values, dropping one silently can hide a real problem.

## Strategy 2: Re-Aggregate to a Different Grain

Sometimes duplicates exist because the data is at a finer grain than you need. An "order" can have multiple "line items". So if your rows represent line items, multiple `order_id`s aren't a problem – you just need to roll up to the order grain before order-level aggregations.

```Python
line_items = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-7K2M", "ORD-9P4X"],
        "product_id": ["CHL-482", "TST-731", "CHL-482"],
        "quantity": [2, 1, 3],
        "line_revenue": [1598.00, 129.00, 2397.00],
    }
)

# Roll up to order grain
order_summary = (
    line_items.groupby("order_id")
    .agg(
        total_revenue=("line_revenue", "sum"),
        total_items=("quantity", "sum"),
        product_count=("product_id", "nunique"),
    )
    .reset_index()
)
```

Now each `order_id` appears exactly once.

# Building a Data Model

Now let's bring everything together:

1. **Create dimension tables** – extract unique entities
2. **Create the fact table** – keep only keys, metrics, timestamps
3. **Validate grain** – check for duplicates
4. **Aggregate** – answer business questions by joining facts to dimensions


Say we have this flat dataset: everything in one table.

```Python
raw = pd.DataFrame(
    {
        "order_id": ["ORD-7K2M", "ORD-9P4X", "ORD-3D8V", "ORD-6N1R", "ORD-5C9J"],
        "customer_id": ["CUS-4821", "CUS-7316", "CUS-4821", "CUS-2059", "CUS-7316"],
        "customer_name": [
            "Alice Chen",
            "Bob Martinez",
            "Alice Chen",
            "Carol Singh",
            "Bob Martinez",
        ],
        "region": ["West", "East", "West", "West", "East"],
        "product_id": ["CHL-482", "TST-731", "OVN-205", "CHL-482", "TST-731"],
        "product_name": [
            "ChillVault Mini",
            "ToastForge Pro",
            "CrispWave Oven",
            "ChillVault Mini",
            "ToastForge Pro",
        ],
        "category": ["Refrigeration", "Toasters", "Ovens", "Refrigeration", "Toasters"],
        "order_date": [
            "2024-01-15",
            "2024-01-15",
            "2024-01-16",
            "2024-01-16",
            "2024-01-17",
        ],
        "revenue": [799.00, 129.00, 349.00, 799.00, 129.00],
    }
)
```

## Step 1: Build Dimension Tables

```Python
dim_customers = raw[["customer_id", "customer_name", "region"]].drop_duplicates()
dim_products = raw[["product_id", "product_name", "category"]].drop_duplicates()
```

## Step 2: Build the Fact Table

```Python
fact_orders = raw[["order_id", "customer_id", "product_id", "order_date", "revenue"]]
```

## Step 3: Validate Grain

```Python
dupes = fact_orders.duplicated(subset=["order_id"])
assert dupes.sum() == 0, f"Grain violation: {dupes.sum()} duplicates"
```

## Step 4: Aggregate

Join facts to dimensions, then aggregate:

```Python
analysis = fact_orders.merge(dim_customers, on="customer_id")

revenue_by_region = (
    analysis.groupby("region")
    .agg(
        total_revenue=("revenue", "sum"),
        order_count=("order_id", "count"),
        unique_customers=("customer_id", "nunique"),
    )
    .reset_index()
)
```

# Event Data

Every click, signup, purchase, and page view on a website generates an **event**: a timestamped record that something happened. "Event-based analytics" means collecting all these user actions and analyzing them to understand how people actually use your product.

**NOTE**
>At every analytics job I've had, the event log was the single most valuable table in the warehouse. Everything else – dashboards, reports, ML features – was derived from it.

At minimum, "event" records include:

- **A timestamp** – when it happened
- **A user ID or anonymous identifier** – who did it
- **An event type** – what they did

```Python
events = pd.DataFrame(
    {
        "timestamp": [
            "2024-01-15 09:23:11",
            "2024-01-15 09:24:05",
            "2024-01-15 10:01:33",
        ],
        "user_id": [101, 101, 202],
        "event_type": ["page_view", "signup", "login"],
    }
)
events["timestamp"] = pd.to_datetime(events["timestamp"])
```

The `DataFrame` stores the event log, and `pd.to_datetime()` turns timestamp strings into real datetime values.

## Why Events?

Pre-aggregated metrics (like "total signups this month") are great for *final* reports, but impossible to investigate. When the number of signups drops, you want to know: which user segments are affected? Which marketing channels are underperforming? Are there any time-based patterns?

Raw events give you flexibility. You can slice by user segment, time window, device, or any property attached to the event. The tradeoff is that you need to do the aggregation yourself – which is exactly what pandas is good at.

**NOTE**
>Make sure `timestamp` columns are always parsed as a datetime with `pd.to_datetime()` before doing any time-based analysis.


# Event Data (II)

*Event data* is a log of things that happened: page views, signups, logins, purchases. Each row is one event, and a well-built event record has:

 | Column | Answers | Example | 
 | --- | --- | --- | 
 | `timestamp` | When | `2024-03-15 14:22:01` | 
 | `user_id` | Who | `user_4821`, or an anonymous cookie or device ID | 
 | `event_type` | What | `purchase` | 
 | `properties` | Extra context | `{"amount": 29.99, "plan": "pro"}` | 

Pre-aggregated numbers like "signups this month" can't be broken down after the fact. Raw events can be counted, bucketed by time, split by segment, and turned into funnels, cohorts, and retention curves without deciding every question in advance. The cost is that you do the aggregation yourself.

Two cleanup steps come first. Parse `timestamp` with `pd.to_datetime()`, since time-based tools need real datetimes. Properties often arrive as JSON strings that vary by event type, so parse them with `json.loads` and read keys with `dict.get()`, which returns `None` when an event doesn't have that property.

## Docs

- [`pandas.to_datetime`](https://pandas.pydata.org/docs/reference/api/pandas.to_datetime.html)
- [`Series.apply`](https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html)
- [`json.loads`](https://docs.python.org/3/library/json.html#json.loads)

## Examples

**A small event log:**

```Python
import json

import pandas as pd

events = pd.DataFrame(
    {
        "timestamp": [
            "2024-01-15 09:23:11",
            "2024-01-15 09:24:05",
            "2024-01-15 10:01:33",
        ],
        "user_id": [101, 101, 202],
        "event_type": ["page_view", "signup", "page_view"],
        "properties": [
            '{"url": "/pricing"}',
            "{}",
            '{"url": "/docs", "referrer": "google"}',
        ],
    }
)
events["timestamp"] = pd.to_datetime(events["timestamp"])
props = events["properties"].apply(json.loads)
events["referrer"] = props.apply(lambda p: p.get("referrer"))
print(events[["timestamp", "event_type", "referrer"]])
#             timestamp event_type referrer
# 0 2024-01-15 09:23:11  page_view      NaN
# 1 2024-01-15 09:24:05     signup      NaN
# 2 2024-01-15 10:01:33  page_view   google
```

# Event Structure

Every (well-built) event record should have these columns:

 | Column | Purpose | Example |
 | --- | --- | --- |
 | timestamp | When it happened | 2024-03-15 14:22:01 |
 | user_id | Who did it | user_4821 |
 | event_type | What they did | purchase |
 | properties | Extra context | {"amount": 29.99, "plan": "pro"} |

**NOTE**
>If the event can occur without authentication, like a pageview, then the `user_id` might be an anonymous identifier like a cookie ID, device ID, or unique request ID instead.

The `properties` column is the most interesting. It stores event-specific details in a fairly loose key-value format. A purchase event might have `amount` and `plan` properties, while a pageview event might have `url` and `referrer` properties.

While you *could* have a separate table for each event type with its own columns, many organizations take a less strict approach so that it's easier to add new event types and properties without changing the schema.

## Handling Properties

Properties often arrive as JSON strings, and in our case, we'll parse them with `json.loads()` to turn them into Python dictionaries.

```Python
events = pd.DataFrame(
    {
        "event_type": ["page_view", "page_view"],
        "properties": [
            '{"url": "/pricing", "referrer": "google"}',
            '{"url": "/docs", "referrer": "newsletter"}',
        ],
    }
)

parsed = events["properties"].apply(json.loads)
events["has_referrer"] = parsed.apply(lambda props: props.get("referrer") is not None)
```

The [`apply()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html) runs the parsing function on each row's `properties` value. After parsing, each row is a normal dictionary, so you can inspect it or extract values safely.

**NOTE**
>Always handle missing keys with `dict.get()` to avoid errors when events don't have certain properties. Missing keys will return `None` automatically.

# Event Counting

The most fundamental question in event analytics: **how many times did the thing happen?**

Counting *sounds* trivial, but it often comes down to how you slice and group the data. Given our "events" `DataFrame` and `event_type` column, we can count in several ways. By event type:

```Python
print(events["event_type"].value_counts())
```

Which gives you:

```
event_type
page_view    4521
login        1893
purchase      312
signup        287
Name: count, dtype: int64
```

The [`value_counts()`](https://pandas.pydata.org/docs/reference/api/pandas.Series.value_counts.html) method gives you the overall distribution. Are most events page views? That's normal. Are most events purchases? Something is probably wrong with your data... there's no way your boss's product is *that* popular...

## Count Per User

You can use the [`groupby()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.groupby.html) to count the total events by user:

```Python
print(events.groupby("user_id")["event_type"].count())
```

Which prints:

```
user_id
101    73
202    23
532    45
...
Name: event_type, dtype: int64
```

You can also add a filter to count specific event types per user:

```Python
print(events[events["event_type"] == "purchase"].groupby("user_id").size())
```

Which prints:

```
user_id
101    23
202    5
...
dtype: int64
```

**NOTE**
>The difference between `count()` and `size()` trips people up. `.count()` **excludes `NaN`** values, while `.size()` **counts everything**. For event counting, `.size()` is usually what you want.

**NOTE 2**
> you can convert a `Series` to a dictionary using [`.to_dict()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.to_dict.html)

# Resample

Daily, weekly, and monthly rollups are the bread and butter of product analytics, and [`resample()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html) is built for exactly that.

It's kinda like `groupby()`, but for time periods. It needs datetime-like values, either in a [`DatetimeIndex`](https://pandas.pydata.org/docs/reference/api/pandas.DatetimeIndex.html) or in a column passed with `on=`.

```Python
events = events.set_index("timestamp")
print(events.resample("D").size())
```

Which prints something like:

```
timestamp
2023-12-29    3
2023-12-30    3
2023-12-31    4
2024-01-01    4
2024-01-02    4
2024-01-03    5
Freq: D, dtype: int64
```

The [`set_index()` method](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.set_index.html) moves the timestamp column into the index so pandas can group rows by time. Some of the common frequency codes for resampling are:

 | Code | Period | 
 | --- | --- | 
 | "h" | Hourly | 
 | "D" | Daily | 
 | "W" | Weekly (ends Sunday) | 
 | "ME" | Month end | 

**NOTE**
>I always start an event analysis with a (usually daily) event count chart. If there are gaps, spikes, or drops, you want to know about them *before* you start calculating metrics.

# Time-Based Aggregation in Pandas

`resample()` is a `groupby()` for time: it puts timestamped rows into regular buckets (hourly, daily, weekly, monthly) and an aggregation summarizes each bucket. The timestamps must be datetimes, either in a `DatetimeIndex` (`df.set_index("timestamp")`) or in a column passed as `on="timestamp"`.

Common frequency strings:

 | Code | Bucket | 
 | --- | --- | 
 | `"h"` | Hour | 
 | `"D"` | Day | 
 | `"W"` | Week ending Sunday (`W-SUN`), labeled by that Sunday | 
 | `"ME"` | Calendar month, labeled by the month's last day | 

Buckets with no rows still appear in the result, so gaps show up as zeros instead of disappearing. That's why a daily count is a good first look at an event log.

- `.size()` counts rows per bucket, missing values included. `.count()` counts non-missing values in a column.
- `.sum()` gives 0 for an empty bucket. `.sum(min_count=1)` gives `NaN` instead, which separates "nothing happened" from a real total of `0`.
- `.mean()`, `.max()`, and the others give `NaN` for empty buckets.
- `.agg(["sum", "mean", "count"])` computes several statistics at once.

When there's no numeric column to aggregate, a `Series` of `1`s indexed by the timestamps works as a per-event marker: its `sum` is the event count.

## Docs

- [`DataFrame.resample`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html)
- [Resampling](https://pandas.pydata.org/docs/user_guide/timeseries.html#resampling)
- [Offset aliases](https://pandas.pydata.org/docs/user_guide/timeseries.html#timeseries-offset-aliases)

## Examples

**Daily counts with an empty day:**

```Python
import pandas as pd

purchases = pd.DataFrame(
    {
        "timestamp": pd.to_datetime(
            [
                "2024-01-01 09:00",
                "2024-01-01 17:30",
                "2024-01-03 12:15",
                "2024-01-08 08:00",
            ]
        ),
        "amount": [20.0, 35.0, 15.0, 50.0],
    }
)
print(purchases.resample("D", on="timestamp").size())
# timestamp
# 2024-01-01    2
# 2024-01-02    0
# 2024-01-03    1
# 2024-01-04    0
# 2024-01-05    0
# 2024-01-06    0
# 2024-01-07    0
# 2024-01-08    1
# Freq: D, dtype: int64
```

**Sums, min_count, and several statistics:**

```Python
by_day = purchases.set_index("timestamp")["amount"].resample("D")
print(by_day.sum().head(3))
# timestamp
# 2024-01-01    55.0
# 2024-01-02     0.0
# 2024-01-03    15.0
# Freq: D, Name: amount, dtype: float64
print(by_day.sum(min_count=1).head(3))
# timestamp
# 2024-01-01    55.0
# 2024-01-02     NaN
# 2024-01-03    15.0
# Freq: D, Name: amount, dtype: float64
print(
    purchases.set_index("timestamp")["amount"]
    .resample("W")
    .agg(["sum", "mean", "count"])
)
#              sum       mean  count
# timestamp
# 2024-01-07  70.0  23.333333      3
# 2024-01-14  50.0  50.000000      1
```

# Resample Aggregations

As you'd expect, you can apply any aggregation function after resampling:

```Python
purchases = events[events["event_type"] == "purchase"]
purchases = purchases.set_index("timestamp")
weekly_avg_order = purchases["amount"].resample("W").mean()
print(weekly_avg_order)
```

Which prints:

```
timestamp
2023-12-31    29.99
2024-01-07    39.99
Freq: W-SUN, Name: amount, dtype: float64
```

The `agg()` method allows you to compute several statistics at once:

```Python
weekly_stats = purchases["amount"].resample("W").agg(["sum", "mean", "count"])
print(weekly_stats)
```

Which prints:

```
               sum   mean  count
timestamp
2023-12-31   29.99  29.99      1
2024-01-07  159.96  39.99      4
```

## Counting Events With a Marker

What if your events don't have a numeric column to total up? A raw event log might only have a `timestamp`, a `user_id`, and an `event_type` – nothing to sum or average.

The trick is to add a **marker**: give every event the value `1`, then aggregate those `1`s.

```Python
indexed = events.set_index("timestamp")
markers = pd.Series(1, index=indexed.index)
daily_counts = markers.resample("D").sum()
print(daily_counts)
```

```
timestamp
2023-12-30    1
2023-12-31    0
2024-01-01    2
2024-01-02    1
2024-01-03    1
Freq: D, dtype: int64
```
Because every marker is a `1`:

- **`sum`** adds the `1`s together, which is just the number of events in that bucket
- **`count`** counts the rows, which is also the number of events in that bucket
- **`mean`** averages the `1`s, so it's `1.0` for any bucket that has events (every value is a `1`)

## Filling Gaps

Some days may have zero purchases (sad day for business). By default, `.sum()` fills those empty periods with `0`:

```Python
daily_revenue = purchases["amount"].resample("D").sum()
print(daily_revenue)
```

Which prints something like:

```
timestamp
2023-12-30    29.99
2023-12-31     0.00
2024-01-01    59.98
2024-01-02    19.99
2024-01-03    79.99
Freq: D, Name: amount, dtype: float64
```

If you want `NaN` for empty periods (to distinguish "no purchases happened" from an actual `$0` total), use `min_count=1`:

```Python
daily_revenue_nan = purchases["amount"].resample("D").sum(min_count=1)
print(daily_revenue_nan)

timestamp
2023-12-30    29.99
2023-12-31      NaN
2024-01-01    59.98
2024-01-02    19.99
2024-01-03    79.99
Freq: D, Name: amount, dtype: float64
```

# Active Users

DAU, WAU, and MAU – daily, weekly, and monthly active users – are the most watched metrics at most product companies. An **active user** is a unique user who performed at least one "qualifying event" in a time window. These metrics answer the important question: **how many people are actually using this thing?**

**NOTE**
>At Boot.dev, we use "lesson submissions" as our "qualifying event." So a "daily active user" is someone who attempted to submit at least one lesson on a given day.

You can count distinct values in each group using `nunique()`. It ignores duplicates, so repeated values don't inflate the numbers:

```Python
unique_devices = events.groupby("event_type")["device_id"].nunique()
```

This groups events by `event_type`, then counts how many distinct `device_id`s appeared in each group. For active-user metrics, the value you count is usually a user ID, and the group is usually a time bucket like a day, week, or month.

**NOTE**
>DAU/MAU ratio is often used as a product "health check." A ratio above 0.5 means people use your product on *most* days of the month (like a messaging app). Below 0.1 means it's a monthly-visit product (like a billing portal). Neither is inherently bad – it depends on your product.

# Active Users

An *active user* is a distinct user who did at least one qualifying event during a time window. DAU, WAU, and MAU count active users per day, week, and month, and they're the headline usage metrics at most product companies.

The qualifying event is part of the metric's definition. A login might be too passive for one product, while a sent message or a completed lesson fits another. Changing the event changes the metric, so keep it fixed when comparing periods.

Count users, not events: one person doing 40 things in a day is still one active user. In Pandas, bucket events by period and call `nunique()` on the user ID column, either with `groupby()` on a date column or with `resample()` on the timestamps.

The DAU/MAU ratio describes how often people come back. Above 0.5 means most users show up on most days, like a messaging app. Below 0.1 fits a product people visit monthly, like a billing portal. Neither is good or bad on its own.

Grouping the same unique-user count by `dt.hour` or `dt.dayofweek` shows when people are active, and `idxmax()` returns the busiest label.

## Docs

- [`SeriesGroupBy.nunique`](https://pandas.pydata.org/docs/reference/api/pandas.api.typing.SeriesGroupBy.nunique.html)
- [`Series.dt.date`](https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.date.html)
- [`Series.idxmax`](https://pandas.pydata.org/docs/reference/api/pandas.Series.idxmax.html)

## Examples

**Events versus active users:**

```Python
import pandas as pd

events = pd.DataFrame(
    {
        "timestamp": pd.to_datetime(
            [
                "2024-01-01 09:00",
                "2024-01-01 09:05",
                "2024-01-01 18:00",
                "2024-01-02 10:00",
                "2024-01-09 11:00",
            ]
        ),
        "user_id": [1, 1, 2, 1, 3],
    }
)
print(events.resample("D", on="timestamp").size().head(2))
# timestamp
# 2024-01-01    3
# 2024-01-02    1
# Freq: D, dtype: int64
print(events.resample("D", on="timestamp")["user_id"].nunique().head(2))
# timestamp
# 2024-01-01    2
# 2024-01-02    1
# Freq: D, Name: user_id, dtype: int64
```

**Weekly active users, and active users per weekday:**

```Python
print(events.resample("W", on="timestamp")["user_id"].nunique())
# timestamp
# 2024-01-07    2
# 2024-01-14    1
# Freq: W-SUN, Name: user_id, dtype: int64
print(events.groupby(events["timestamp"].dt.day_name())["user_id"].nunique())
# timestamp
# Monday     2
# Tuesday    2
# Name: user_id, dtype: int64
```

# Time Patterns

It's common to want to know when users are most active:

```Python
events["hour"] = events["timestamp"].dt.hour
hourly_activity = events.groupby("hour")["user_id"].nunique()
peak_hour = hourly_activity.idxmax()
```

The [`idxmax()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.idxmax.html) returns the index label for the largest value. I often use it to find when it's best to send notifications or when to schedule downtime maintenance (jk we never have downtime).

## Day-of-Week Patterns

```Python
events["day_of_week"] = events["timestamp"].dt.dayofweek
dow_activity = events.groupby("day_of_week")["user_id"].nunique()
```

B2B products spike Monday-Friday. Consumer products often spike on weekends. If your pattern doesn't match expectations, investigate further!

# Funnel Metrics

A **funnel** tracks users through a multi-step process. At each step, some users continue and some leave. Measuring where users drop off tells you where to focus your improvement efforts.

For example, on Boot.dev, the "conversion" funnel is:

- **Visit homepage** – User arrives
- **Signup** – User creates an account
- **Submit lesson** – User does their first free lesson
- **Purchase** – User buys a paid membership

Not every user completes every step. The percentage who make it from one step to the next is the **conversion rate**... more on that soon.


A simple loop and the `pd.Series` constructor can turn a few related counts into one labeled result:

```Python
channels = ["search", "social", "email"]

visitor_counts = {}
for channel in channels:
    visitors = visits[visits["source"] == channel]["visitor_id"].nunique()
    visitor_counts[channel] = visitors

traffic_series = pd.Series(visitor_counts)
print(traffic_series)
```

```
search    5000
social    1200
email      800
dtype: int64
```

# Funnel Analysis

A *funnel* tracks users through an ordered series of steps, like visit, signup, first lesson, purchase. Each step counts distinct users, and the drop between steps shows where people leave.

- Count users, not events, at each step: `nunique()` on the user ID or the size of a `set` of IDs.
- **Step conversion** is users at a step divided by users at the previous step. **Overall conversion** divides by users at the first step. If 100 people visit, 10 sign up, and 5 of those submit a lesson, signup-to-lesson conversion is 50% and visit-to-lesson is 5%.
- Intersecting each step's user set with the previous one (`&`) only counts users who also did the earlier steps. Without it, a user who purchased without a recorded signup still counts at the purchase step.
- Set difference (`-`) finds the users who dropped off between two steps, so you can look at what they did instead.

Those set-based funnels ignore timing. An *ordered funnel* sorts each user's events by timestamp and only counts a step if it happened after the previous one, so a purchase before a signup doesn't count. When ordered counts come out much lower than unordered ones, users are taking paths you didn't expect.

## Docs

- [`Series.nunique`](https://pandas.pydata.org/docs/reference/api/pandas.Series.nunique.html)
- [`Series.shift`](https://pandas.pydata.org/docs/reference/api/pandas.Series.shift.html)
- [`Python set operations`](https://docs.python.org/3/builtins/stdtypes.html#set-types-set-frozenset)

## Examples

**Step and overall conversion:**

```Python
import pandas as pd

events = pd.DataFrame(
    {
        "user_id": [1, 1, 1, 2, 2, 3, 4, 4, 4, 5],
        "event": [
            "visit",
            "signup",
            "buy",
            "visit",
            "signup",
            "visit",
            "visit",
            "signup",
            "signup",
            "buy",
        ],
    }
)
steps = ["visit", "signup", "buy"]

reached = None
users = []
for step in steps:
    step_users = set(events.loc[events["event"] == step, "user_id"])
    reached = step_users if reached is None else reached & step_users
    users.append(len(reached))

funnel = pd.DataFrame({"step": steps, "users": users})
funnel["overall"] = funnel["users"] / funnel["users"].iloc[0]
funnel["step_conversion"] = funnel["users"] / funnel["users"].shift(1)
print(funnel)
#      step  users  overall  step_conversion
# 0   visit      4     1.00              NaN
# 1  signup      3     0.75         0.750000
# 2     buy      1     0.25         0.333333
```

**Who dropped off:**

```Python
signed_up = set(events.loc[events["event"] == "signup", "user_id"])
bought = set(events.loc[events["event"] == "buy", "user_id"])
print(signed_up - bought)
# {2, 4}
print(bought - signed_up)
# {5}
```

# Conversion Rates

The "conversion rate" is the percentage of users who complete a desired action, like signing up. If `100` people visit your homepage and `10` sign up, the conversion rate is `10%`.

If only `5` of those signups submit a lesson, the "step conversion rate" from signup to lesson submission is `50%`, but the "overall conversion rate" from homepage visit to lesson submission is only `5%`.

 | Step | Users | Overall conversion | Conversion from previous step | 
 | --- | --- | --- | --- | 
 | Homepage visit | 100 | 100% | - | 
 | Signup | 10 | 10% | 10% | 
 | Lesson submission | 5 | 5% | 50% | 

# Funnel Drop-Offs

Sometimes you want to dig into your funnels even further to find **who** dropped off at a given step. I use Python `set` operations to deduplicate my users into cohorts.

```Python
viewers = set(events[events["event_type"] == "page_view"]["user_id"])
signups = set(events[events["event_type"] == "signup"]["user_id"])
submitters = set(events[events["event_type"] == "lesson_submit"]["user_id"])
buyers = set(events[events["event_type"] == "purchase"]["user_id"])
```

You can subtract one set from another to find users who were in the first but not the second. For example, **users who viewed but never signed up**:

```Python
dropped_at_signup = viewers - signups
print(f"{len(dropped_at_signup)} users viewed but never signed up")
```

Or **users who signed up but never submitted a lesson**:

```Python
dropped_at_submit = signups - submitters
```

**NOTE**
>Once you have the set of dropped users, you can filter back to the event log and look at what they *did do*. Sometimes you find they used a different path that you didn't expect.

# Ordered Funnels

Our funnel approach from before has a flaw: it doesn't enforce order. A user could have a `purchase` event *before* a `signup` event (from a different session, a data bug, etc.).

Sometimes you want a *strict ordered funnel*, to only count steps that happened in the **expected sequence**:

```Python
def user_completed_ordered_funnel(user_events, steps):
    user_events = user_events.sort_values("timestamp")
    event_list = user_events["event_type"].tolist()

    last_idx = -1
    completed = []
    for step in steps:
        # Search for each step after the position of the previous step,
        # so repeated events are handled correctly.
        if step in event_list[last_idx + 1 :]:
            last_idx = event_list.index(step, last_idx + 1)
            completed.append(step)
        else:
            break
    return completed
```

Apply this function per user with `groupby()` and a `lambda` to get the ordered funnel steps each user completed:

```Python
steps = ["page_view", "signup", "lesson_submit", "purchase"]
user_funnels = events.groupby("user_id").apply(
    lambda df: user_completed_ordered_funnel(df, steps)
)
```

Which prints something like:

```
user_id
101    [page_view, signup, lesson_submit, purchase]
202              [page_view, signup, lesson_submit]
303                             [page_view, signup]
404                                     [page_view]
505    [page_view, signup, lesson_submit, purchase]
dtype: object
```

## Why Order Matters

Say you're trying to test the conversion rate of a specific landing page, perhaps one that has traffic coming from a specific influencer partner.

If you use an unordered funnel, you'll be counting signups that come from your homepage *as well as* signups that come from the specific landing page. If you use an event or property specific to that landing page (like `path: "/pewdiepie-lander"`) and an ordered funnel, your results will be specific to that landing page.

**NOTE**
>If your ordered funnel numbers are significantly lower than your unordered numbers, it means users are taking unexpected paths – which is worth investigating.

# Cohorts

A **cohort** is a group of users who share a common starting point. Usually it's the day, week, or month they first had an event. Say we want to see how many users from each cohort are still active in later months. We can create a monthly `cohort` label with [`dt.to_period()`](https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.to_period.html), which converts each timestamp into a pandas [`Period`](https://pandas.pydata.org/docs/reference/api/pandas.Period.html) value like `2024-01`:

```Python
first_event = events.groupby("user_id")["timestamp"].min().dt.to_period("M")
first_event.name = "cohort"
```

Then merge it back into the `events` and calculate how many months have passed since each user's first event:

```Python
# Add cohort Series to the events DataFrame
events_c = events.merge(first_event.reset_index(), on="user_id")

# Calculate months since the user's first event
events_c["event_month"] = events_c["timestamp"].dt.to_period("M")
events_c["months_since"] = (
    # Subtracting two Period objects returns the time difference
    events_c["event_month"] - events_c["cohort"]
).apply(lambda x: x.n)  # .n is the number of months in the difference

cohort_table = (
    events_c.groupby(["cohort", "months_since"])["user_id"].nunique().unstack()
)
print(cohort_table)
```

Which prints something like this:

```
months_since    0    1    2
cohort
2024-01       3.0  2.0  2.0
2024-02       2.0  1.0  2.0
2024-03       1.0  1.0  NaN
```

Which means:

- The January cohort had 3 users. After 1 month, 2 of them were still active. After 2 months, 2 were still active.
- The February cohort had 2 users. After 1 month, 1 was still active. After 2 months, 2 were still active.
- The March cohort had 1 user. After 1 month, 1 was still active. Month 2 hasn't happened yet, so it is NaN.

**NOTE**
>The [`unstack()` function](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.unstack.html) pivots `months_since` into columns, so each row is one cohort and each column is a month offset. Missing combinations become `NaN`, which turns the counts into floats. Pass `fill_value=`0 to `unstack()` to show `0` instead.

# Cohort Retention

One of the most common visualizations for cohorts is their **retention rate** (percentage) by cohort. It's often drawn like this, with nice colors to highlight the decay:

```
                 MONTHS SINCE SIGNUP

                  0       1       2       3
              +-------+-------+-------+-------+
 Jan 2024     | 100%  |  80%  |  65%  |  50%  |
              +-------+-------+-------+-------+
 Feb 2024     | 100%  |  75%  |  60%  |
              +-------+-------+-------+
 Mar 2024     | 100%  |  70%  |
              +-------+-------+
 Apr 2024     | 100%  |
              +-------+


 SIGNUP MONTH
```

To calculate it, [`divide`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.div.html) each row by the cohort's initial size (month 0):

```Python
cohort_sizes = cohort_table[0]
retention = cohort_table.div(cohort_sizes, axis=0)
print(retention)
```

Which prints something like this:

```
months_since    0         1         2
cohort
2024-01       1.0  0.666667  0.666667
2024-02       1.0  0.500000  1.000000
2024-03       1.0  1.000000       NaN
```

**NOTE**
>Newer cohorts often have fewer columns filled in because not enough time has passed. Don't compare incomplete periods.

## Why Month 0 Is Always 100%

Every cohort starts at `1.0` (100%) in month `0`, because you're dividing the cohort's starting size by *itself*. That's the baseline. The interesting signal is how fast each row *decays* from there: a row that's still near `1.0` several months out is a sticky cohort, while one that drops to `0.10` has a retention problem.

# Cohort Analysis and Retention (II)

A *cohort* is a group of users who share a starting point, usually the day, week, or month of their first event. Cohort analysis compares users at the same age (months since they started) instead of mixing new and long-time users in one calendar metric.

Building a monthly cohort table from an event log:

1. Find each user's first event with `groupby("user_id")["timestamp"].min()`, and turn it into a month label with `.dt.to_period("M")`.
2. Merge that cohort label back onto the events.
3. Subtract the cohort period from each event's period. The result is a month offset whose `.n` attribute is the number of months.
4. Group by cohort and offset, count distinct users with `nunique()`, and `unstack()` the offsets into columns.

Column `0` is each cohort's starting size. Dividing every row by it with `table.div(table[0], axis=0)` gives retention rates: column `0` is always `1.0`, and the interesting part is how fast each row decays. Cells for months that haven't happened yet are `NaN`. Leave them missing instead of treating them as zero activity.

Counting distinct users measures retention. Counting rows with `size()` instead measures engagement: how many events a cohort generates at each age. The table shape is the same.

## Docs

- [`Series.dt.to_period`](https://pandas.pydata.org/docs/reference/api/pandas.Series.dt.to_period.html)
- [`DataFrame.unstack`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.unstack.html)
- [`DataFrame.div`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.div.html)

## Examples

**Cohort table and retention rates:**

```Python
import pandas as pd

events = pd.DataFrame(
    {
        "user_id": [1, 1, 1, 2, 2, 3, 3, 4],
        "timestamp": pd.to_datetime(
            [
                "2024-01-05",
                "2024-02-10",
                "2024-03-02",
                "2024-01-20",
                "2024-03-15",
                "2024-02-01",
                "2024-03-09",
                "2024-02-14",
            ]
        ),
    }
)
cohort = events.groupby("user_id")["timestamp"].min().dt.to_period("M").rename("cohort")
events = events.merge(cohort.reset_index(), on="user_id")
events["age"] = (events["timestamp"].dt.to_period("M") - events["cohort"]).apply(
    lambda offset: offset.n
)

table = events.groupby(["cohort", "age"])["user_id"].nunique().unstack()
print(table)
# age        0    1    2
# cohort
# 2024-01  2.0  1.0  2.0
# 2024-02  2.0  1.0  NaN
print(table.div(table[0], axis=0))
# age        0    1    2
# cohort
# 2024-01  1.0  0.5  1.0
# 2024-02  1.0  0.5  NaN
```

# Rolling Metrics

Raw metrics can be terribly noisy. Mornings are busier than evenings. Holidays create big dips. A sale creates an artificial spike.

[**Rolling averages**](https://en.wikipedia.org/wiki/Moving_average) smooth out all that noise by averaging the numbers over a moving time window, so you can see the actual trend. The window can be anything: days, weeks, months, etc.

It's not just the value for a single day. It's the average of the values in the window up to that day. So a 3-day rolling average for January 3rd is the average of January 1st, 2nd, and 3rd.

The [`rolling()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.rolling.html) computes a function over a sliding window of `N` observations. To make each observation one calendar day, include missing dates first:

```Python
events["date"] = events["timestamp"].dt.floor("D")
daily_users = events.groupby("date")["user_id"].nunique().asfreq("D", fill_value=0)

# 7-day rolling average
rolling_7d = daily_users.rolling(7).mean()
```

Which prints something like:

```
7-day rolling average:
date
2024-01-01          NaN
2024-01-02          NaN
2024-01-03          NaN
2024-01-04          NaN
2024-01-05          NaN
2024-01-06          NaN
2024-01-07    13.000000
2024-01-08    14.142857
2024-01-09    14.857143
...
Name: user_id, dtype: float64
```

The first 6 values are `NaN` because there aren't enough prior days to fill the 7-day window! The [`min_periods`](https://pandas.pydata.org/docs/reference/api/pandas.Series.rolling.html) parameter can relax that restriction and start calculating the average as soon as there's at least 1 day of data:

```Python
rolling_7d = daily_users.rolling(7, min_periods=1).mean()
```

```
7-day rolling average:
date
2024-01-01    10.000000
2024-01-02    11.000000
2024-01-03    11.000000
2024-01-04    11.750000
2024-01-05    12.400000
2024-01-06    12.500000
2024-01-07    13.000000
2024-01-08    14.142857
2024-01-09    14.857143
...
Name: user_id, dtype: float64
```

**NOTE**
>I default to 7-day rolling averages for daily metrics. It naturally cancels out day-of-week effects. A 28-day window is better for monthly patterns but reacts more slowly to real changes.

# Rolling Metrics (II)

A *rolling metric* applies a calculation over a window that slides along the data. A 7-day rolling average for January 7th averages January 1st through 7th, which smooths out one-day spikes and the weekday/weekend cycle so the trend is visible.

`series.rolling(n).mean()` uses the current row and the n - 1 rows before it. Windows count rows, not time, so prepare the data first:

- Sort by time. `rolling()` walks the rows in their current order.
- Give every period its own row. If quiet days are missing instead of `0`, a 7-row window can span two weeks. `asfreq("D", fill_value=0)` on a daily `DatetimeIndex` fills in the missing days.

The first `n - 1` results are `NaN` because the window isn't full yet. `min_periods=1` computes them from whatever rows are available, which avoids the gap but makes the early values less smooth. A time-based window like `rolling("7D")` on a `DatetimeIndex` covers seven calendar days no matter how many rows fall inside.

Short windows react quickly but stay noisy. Long windows show broad trends but lag behind real changes. Seven days is a common default for daily metrics because it covers each weekday once.

## Docs

- [`Series.rolling`](https://pandas.pydata.org/docs/reference/api/pandas.Series.rolling.html)
- [Windowing operations](https://pandas.pydata.org/docs/user_guide/window.html)
- [`Series.asfreq`](https://pandas.pydata.org/docs/reference/api/pandas.Series.asfreq.html)

## Examples

**Filling missing days, then smoothing:**

```Python
import pandas as pd

daily = pd.Series(
    [10, 14, 9, 12],
    index=pd.to_datetime(["2024-01-01", "2024-01-02", "2024-01-04", "2024-01-05"]),
)
daily = daily.asfreq("D", fill_value=0)
print(daily.rolling(3).mean())
# 2024-01-01         NaN
# 2024-01-02         NaN
# 2024-01-03    8.000000
# 2024-01-04    7.666667
# 2024-01-05    7.000000
# Freq: D, dtype: float64
print(daily.rolling(3, min_periods=1).mean().round(2).tolist())
# [10.0, 12.0, 8.0, 7.67, 7.0]
```

# Growth Rates

**Growth rates** show how quickly your numbers are changing over time. Pandas has built-in methods for both cumulative totals and percentage changes.

The [`cumsum()`](https://pandas.pydata.org/docs/reference/api/pandas.Series.cumsum.html) gives a running total:

```Python
events["date"] = events["timestamp"].dt.date
daily_signups = events[events["event_type"] == "signup"].groupby("date").size()
cumulative_signups = daily_signups.cumsum()
print(cumulative_signups)
```

Which prints something like:

```
date
2024-01-01     12
2024-01-02     25
2024-01-03     40
2024-01-04     54
2024-01-05     70
2024-01-06     88
dtype: int64
```

This shows total signups over time. It's useful for milestone tracking ("When did we hit 10,000 users?") and bragging on social media because the line can only go up.

## Day-Over-Day Growth

The [`pct_change()` method](https://pandas.pydata.org/docs/reference/api/pandas.Series.pct_change.html) calculates the percentage change from one period to the next:

```Python
daily_users = events.groupby("date")["user_id"].nunique().asfreq("D", fill_value=0)
dod_growth = daily_users.pct_change()
print(dod_growth)
```

Which prints something like:

```
date
2024-01-01         NaN
2024-01-02    0.044643
2024-01-03    0.051282
2024-01-04    0.024390
2024-01-05    0.047619
2024-01-06    0.045455
2024-01-07    0.021739
2024-01-08    0.063830
2024-01-09    0.026667
Name: user_id, dtype: float64
```

A value of `0.044643` means `4.46%` growth from the previous day. A value of `-0.10` would mean a `10%` decline.

**NOTE**
>Day-over-day growth is almost always noisy and hard to act on. I rarely report it directly. Week-over-week on a 7-day rolling average is much more stable and useful for decision-making.

Once `daily_users` is sorted with one value per calendar day, you can use `pct_change(periods=7)` to compare each day to the same day last week:

```Python
wow_growth = daily_users.pct_change(periods=7)
```

Which prints something like:

```
date
2024-01-01         NaN
2024-01-02         NaN
2024-01-03         NaN
2024-01-04         NaN
2024-01-05         NaN
2024-01-06         NaN
2024-01-07         NaN
2024-01-08    0.339286
2024-01-09    0.316239
2024-01-10    0.268293
2024-01-11    0.285714
2024-01-12    0.234848
2024-01-13    0.210145
2024-01-14    0.212766
2024-01-15   -0.280000
```

This naturally removes day-of-week effects. Tuesday gets compared to last Tuesday, not Monday.

**NOTE**
>Be careful with `pct_change()` when the base value is very small. Going from 2 users to 4 is a 100% increase, but it doesn't mean much.

# Growth Rates and Cumulative Metrics (II)

Cumulative totals and growth rates describe change in two different ways:

- `series.cumsum()` gives a running total, how much has accumulated so far. It only goes up when the values are non-negative, which makes it good for milestones ("when did we pass 10,000 signups?") and bad for spotting slowdowns.
- `series.pct_change()` compares each value to the one before it: `(current - previous) / previous`. `0.05` is 5% growth and `-0.10` is a 10% decline. The first row is `NaN`.
- `pct_change(periods=7)` compares each row to the row seven before it. On daily data, that's the same weekday last week, which removes the weekday cycle that makes day-over-day numbers noisy.

Both count rows, not dates. Sort by time and fill missing days (`asfreq("D", fill_value=0)`) first, or "the previous row" might be several days back.

Percentages need context. Going from 2 users to 4 is 100% growth but only 2 people. Growth from a previous value of `0` comes out as `inf`, which usually needs to be handled separately.

## Docs

- [`Series.cumsum`](https://pandas.pydata.org/docs/reference/api/pandas.Series.cumsum.html)
- [`Series.pct_change`](https://pandas.pydata.org/docs/reference/api/pandas.Series.pct_change.html)
- [`Series.asfreq`](https://pandas.pydata.org/docs/reference/api/pandas.Series.asfreq.html)

## Examples

**Running totals and day-over-day change:**

```Python
import pandas as pd

signups = pd.Series(
    [20, 25, 0, 30], index=pd.date_range("2024-01-01", periods=4, freq="D")
)
print(signups.cumsum().tolist())
# [20, 45, 45, 75]
print(signups.pct_change())
# 2024-01-01     NaN
# 2024-01-02    0.25
# 2024-01-03   -1.00
# 2024-01-04     inf
# Freq: D, dtype: float64

Week-over-week change:

daily = pd.Series(
    range(100, 109), index=pd.date_range("2024-01-01", periods=9, freq="D")
)
print(daily.pct_change(periods=7).dropna().round(3))
# 2024-01-08    0.070
# 2024-01-09    0.069
# Freq: D, dtype: float64
```

# Polars

[Polars](https://pola.rs/) is a fast `DataFrame` library for Python, written in Rust. It was created by Ritchie Vink in 2020 as a modern alternative to Pandas. It's become popular for a few reasons:

- **Speed** – often much faster than Pandas on larger workloads
- **Memory efficiency** – typically uses less RAM than Pandas
- **Clean API** – expression-based syntax that's easy to read

**NOTE**
>Pandas is still the *most* popular `DataFrame` library, but I and many others now prefer Polars as a more modern alternative.

I particularly like Polars for:

- Large datasets where performance matters
- ETL pipelines that need to be snappy
- Teams that want fewer Pandas quirks

# Basic Operations

Unlike Pandas, Polars leans hard on an **expression-based API**. You usually build expressions with the [`pl.col()` function](https://docs.pola.rs/api/python/stable/reference/expressions/col.html), which means "use this column in an operation."

## Filter Rows

To filter for devices with temperatures above 80, use [`df.filter()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.filter.html):

```Python
df.filter(pl.col("temperature_c") > 80)
```

## Select Columns

To select the `device_id` and `temperature_c` columns, use [`df.select()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.select.html):

```Python
df.select(["device_id", "temperature_c"])
df.select(pl.col("device_id"), pl.col("temperature_c"))
```

## Create Derived Columns

To add or replace columns, use [`df.with_columns()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.with_columns.html). For example, to convert Celsius readings to Fahrenheit:

```Python
df.with_columns(((pl.col("temperature_c") * 9 / 5) + 32).alias("temperature_f"))
```

The [`.alias()` method](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.alias.html) names the new column.

## Tip

Expressions often need to be **nested**. For example, `pl.col()` expressions will go inside the `.filter()` and `.with_columns()` calls.


# Polars vs. Pandas

Polars and Pandas solve the same problem: `DataFrame` manipulation. They just take different approaches.

 | Feature | Pandas | Polars | 
 | --- | --- | --- | 
 | Written in | Python/Cython/C | Rust | 
 | Speed | Slower on big data | Often faster | 
 | API style | Indexing + methods | Expressions | 
 | Row labels | Has an index | No index | 
 | Memory | Often higher usage | Often lower usage | 

Say we want to import a CSV of transaction data, filter for purchases over $100, and select just the customer ID and amount. In **Pandas**:

```Python
df = pd.read_csv("transactions.csv")
large_purchases = df[df["amount"] > 100][["customer_id", "amount"]]
```

And similarly in **Polars**:

```Python
import polars as pl

df = pl.read_csv("transactions.csv")
large_purchases = df.filter(pl.col("amount") > 100).select(["customer_id", "amount"])
```

Pandas often feels like accessing values in a Python dictionary: `df["amount"]`, while Polars leans on explicit **expressions**: `pl.col("amount") > 100`.

Larger expressions tell Polars *what we want*, not just *what to do right now*. That gives Polars more freedom to optimize the work, especially in "lazy mode" (more on this later).

Pandas generally executes operations immediately. That's great for small, interactive analysis, but it can be less efficient in large pipelines.

**NOTE**
>For most use cases, both libraries work just fine. If you're building a larger data pipeline, Polars is often the more efficient choice.

## Docs

- [Coming from Pandas](https://docs.pola.rs/user-guide/migration/pandas/)
- [Polars concepts](https://docs.pola.rs/user-guide/concepts/)

## Examples

**The same filter and select in each library:**

```Python
import pandas as pd
import polars as pl

data = {"customer_id": ["c1", "c2", "c3"], "amount": [250, 40, 120]}

pd_df = pd.DataFrame(data)
print(pd_df[pd_df["amount"] > 100][["customer_id", "amount"]])
#   customer_id  amount
# 0          c1     250
# 2          c3     120

pl_df = pl.DataFrame(data)
print(pl_df.filter(pl.col("amount") > 100).select("customer_id", "amount"))
# shape: (2, 2)
# ┌─────────────┬────────┐
# │ customer_id ┆ amount │
# │ ---         ┆ ---    │
# │ str         ┆ i64    │
# ╞═════════════╪════════╡
# │ c1          ┆ 250    │
# │ c3          ┆ 120    │
# └─────────────┴────────┘
```

# Expression-Based Operations

For an individual operation, Polars' expression-based syntax may not feel all that different from the equivalent in Pandas.

```Python
# Polars
df.filter(pl.col("level") > 25)

# Pandas
df[df["level"] > 25]
```

But if you have a sequence of operations to carry out, the expression-based system can feel much cleaner.

## Polars Example

```Python
result = (
    df.filter(pl.col("region") == "west")
    .with_columns(
        (pl.col("tickets_closed") / pl.col("hours_worked")).alias("tickets_per_hour")
    )
    .sort("tickets_per_hour", descending=True)
)
```

## Pandas Example

```Python
filtered_df = df[df["region"] == "west"].copy()
filtered_df["tickets_per_hour"] = (
    filtered_df["tickets_closed"] / filtered_df["hours_worked"]
)
result = filtered_df.sort_values("tickets_per_hour", ascending=False)
```

The Pandas version *works*, but the transformation is split across multiple names and stores intermediate `DataFrame`s. In Polars, each operation returns a `DataFrame` that can be passed directly into the next method.

Polars prefers expressions because they're **readable** (the step-by-step transformation is laid out in order), **optimizable** (Polars can plan the execution), and **composable** (they're simple to combine and reuse).

Pandas now also has tools for chaining, like [`.pipe()`](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.pipe.html), but expressions are built into Polars from the ground up.

# Polars Expressions

A Polars *expression* describes a computation on columns, like `pl.col("price") * 2`. Building one doesn't compute anything. A *context* evaluates expressions against a `DataFrame` or `LazyFrame`:

 | Context | Result | 
 | --- | --- | 
 | `select(...)` | Only the listed columns or expressions | 
 | `with_columns(...)` | Every existing column, plus new or replaced ones | 
 | `filter(...)` | The rows where a boolean expression is true | 
 | `group_by(...).agg(...)` | One row per group, with aggregation expressions as columns | 

- `pl.col("name")` refers to a column. Arithmetic, comparisons, and methods like `.round()` or `.str.to_uppercase()` return new expressions.
- `.alias("new_name")` names the result. Without it, a computed column keeps the name of the first column in the expression, so `with_columns` would overwrite that column.
- `&`, `|`, and `~` combine boolean expressions. Wrap each comparison in parentheses.
- `select` and friends accept column names as plain strings too, so `select("a", "b")` and `select(pl.col("a"), pl.col("b"))` are the same.

Every context returns a new frame, so a transformation reads top to bottom as one chain instead of a series of reassignments and temporary frames. Polars can also run the independent expressions in one context in parallel.

## Docs

- [Expressions and contexts](https://docs.pola.rs/user-guide/concepts/expressions-and-contexts/)
- [Basic operations](https://docs.pola.rs/user-guide/expressions/basic-operations/)
- [`polars.col`](https://docs.pola.rs/api/python/stable/reference/expressions/col.html)

## Examples

**One chain of contexts:**

```Python
import polars as pl

df = pl.DataFrame(
    {
        "agent": ["Ana", "Bo", "Cy", "Di"],
        "region": ["west", "east", "west", "west"],
        "closed": [12, 30, 21, 8],
        "hours": [6, 10, 7, 4],
    }
)
result = (
    df.filter((pl.col("region") == "west") & (pl.col("closed") > 10))
    .with_columns((pl.col("closed") / pl.col("hours")).alias("per_hour"))
    .select("agent", "per_hour")
)
print(result)
# shape: (2, 2)
# ┌───────┬──────────┐
# │ agent ┆ per_hour │
# │ ---   ┆ ---      │
# │ str   ┆ f64      │
# ╞═══════╪══════════╡
# │ Ana   ┆ 2.0      │
# │ Cy    ┆ 3.0      │
# └───────┴──────────┘
```

**Without .alias(), the first column is replaced:**

```Python
print(df.with_columns(pl.col("closed") / pl.col("hours")).columns)
# ['agent', 'region', 'closed', 'hours']
print(df.with_columns(pl.col("closed") / pl.col("hours"))["closed"].to_list())
# [2.0, 3.0, 3.0, 2.0]
```

# Lazy vs. Eager Execution

Polars has two execution modes: **eager** and **lazy**.

## Eager Mode

In eager mode (the default), operations run immediately:

```Python
df = pl.read_csv("players.csv")
result = df.filter(pl.col("level") > 25)
```

Which, to be fair, is what you'd probably expect from most Python code.

## Lazy Mode

For higher performance, enter lazy mode with [`df.lazy()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.lazy.html), then chain your operations and execute the query plan with [`.collect()`](https://docs.pola.rs/api/python/stable/reference/lazyframe/api/polars.LazyFrame.collect.html):

```Python
df = pl.read_csv("players.csv")
result = (
    df.lazy()  # Start lazy mode
    .filter(pl.col("level") > 25)
    .select(["player", "level"])
    .collect()  # Execute the query
)
```

Lazy mode lets Polars **optimize** the entire query before it runs. By the time `.collect()` is called, Polars understands the whole pipeline, not just one step at a time.

For large datasets, this can make a *huge* difference.

**NOTE**
>If you're writing code to reuse or deploy, lazy mode is often better. If you're working interactively, prototyping, or just doing one-off analysis, eager mode is fine.

**NOTE 2**
>Normally, you'd use [`pl.scan_csv()`](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_csv.html) to load CSV data lazily. Our browser runtime doesn't support it, so we load the file into memory first, then build a lazy query with `df.lazy()`.

# Lazy and Eager Execution in Polars

Polars runs queries in one of two modes:

 | Mode | How it runs | Start with | 
 | --- | --- | --- | 
 | Eager | Each method runs immediately and returns a `DataFrame` | `pl.read_csv()`, `pl.DataFrame()` | 
 | Lazy | Methods build a query plan on a `LazyFrame`, and `.collect()` runs it | `df.lazy()`, `pl.scan_csv()`, `pl.scan_parquet()` | 

Because a lazy query is planned as a whole, Polars can optimize it before doing any work. It applies filters as early as possible, skips columns the result never uses, and with `scan_*` functions can avoid reading those rows and columns from the file at all. That saves CPU time, memory, and I/O on large data.

Eager mode is fine for exploring data and one-off analysis, where you want to see each intermediate result. Lazy mode fits reusable pipelines and large files. `LazyFrame.explain()` prints the optimized plan without running it, and printing a `LazyFrame` shows the plan instead of data.

## Docs

- [Lazy API](https://docs.pola.rs/user-guide/concepts/lazy-api/)
- [Query optimizations](https://docs.pola.rs/user-guide/lazy/optimizations/)
- [`LazyFrame.collect`](https://docs.pola.rs/api/python/stable/reference/lazyframe/api/polars.LazyFrame.collect.html)

## Examples

**Building and running a lazy query:**

```Python
import polars as pl

df = pl.DataFrame(
    {"player": ["ana", "bo", "cy"], "level": [30, 12, 41], "guild": ["x", "y", "x"]}
)

query = df.lazy().filter(pl.col("level") > 25).select("player", "level")
print(type(query).__name__)
# LazyFrame
print(query.collect())
# shape: (2, 2)
# ┌────────┬───────┐
# │ player ┆ level │
# │ ---    ┆ ---   │
# │ str    ┆ i64   │
# ╞════════╪═══════╡
# │ ana    ┆ 30    │
# │ cy     ┆ 41    │
# └────────┴───────┘
```

**Building and running a lazy query 2:**

```Python

import polars as pl


def build_lazy_alert_report(alerts: pl.DataFrame) -> pl.DataFrame:
    return (
        alerts.lazy()
        .filter(pl.col("duration_s") > 300)
        .with_columns(
            (pl.col("duration_s") / 60).alias("duration_m")
        ).select("alert_id","device_id","duration_s","duration_m")
        .collect()
    )
```

# No Index

In Pandas, every `DataFrame` has an index:

```Python
df = pd.DataFrame(
    {"player": ["Sam", "Dario"], "level": [10, 20]},
    index=["closedai", "clawd"],
)
print(df)
#           player  level
# closedai     Sam     10
# clawd      Dario     20
```

The `closedai` and `clawd` labels on the left are *index labels*. Pandas lets you define custom indexes, reset them, and use them for selection.

Polars does **not** have a Pandas-style index. Here's the same data in Polars:

```Python
df = pl.DataFrame({"player": ["Sam", "Dario"], "level": [10, 20]})
print(df)
# shape: (2, 2)
# ┌────────┬───────┐
# │ player ┆ level │
# │ ---    ┆ ---   │
# │ str    ┆ i64   │
# ╞════════╪═══════╡
# │ Sam    ┆ 10    │
# │ Dario  ┆ 20    │
# └────────┴───────┘
```

**No index labels at all**. Rows are identified by **position**, and any other kind of identifier that you want to add should go in a normal column.

Why No Index?
The Pandas index exists for [complicated historical reasons](https://stackoverflow.com/a/79680270). It can be convenient, but it's also a common source of confusion, and it creates extra rules around filtering, alignment, and joins.

Polars takes the simpler route: no hidden row labels. That means you have to be more explicit about what you want when joining and filtering data, which is usually a good tradeoff.

# Data Without a Pandas-Style Index

Polars has no index. Rows have positions, and identifiers like `user_id` or `sku` stay ordinary columns. That removes a few Pandas habits:

 | Pandas | Polars | 
 | --- | --- | 
 | `df.set_index("sku").loc["A1"]` | `df.filter(pl.col("sku") == "A1")` | 
 | Arithmetic aligns two frames by index label | `left.join(right, on="sku")`, then compute | 
 | `reset_index(drop=True)` after filtering | Not needed, a filter returns rows `0..n` | 
 | `sort_index()` | `sort("some_column")` | 

Joining explicitly means rows can't line up by accident because two frames happened to share labels. When you do need row numbers, `with_row_index("name")` adds them as a regular column, starting at `0` (or at `offset`).

To get one value out of a one-row result, select the column and call `.item()`.

## Docs

- [Coming from Pandas: no index](https://docs.pola.rs/user-guide/migration/pandas/#polars-does-not-have-a-multi-indexindex)
- [Joins](https://docs.pola.rs/user-guide/transformations/joins/)
- [`DataFrame.with_row_index`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.with_row_index.html)

## Examples

**Looking up a row by an ID column:**

```Python
import polars as pl

products = pl.DataFrame({"sku": ["A1", "B2", "C3"], "price": [19.99, 29.99, 9.99]})
print(products.filter(pl.col("sku") == "B2")["price"].item())
# 29.99
```

**Joining instead of aligning:**

```Python
stock = pl.DataFrame({"sku": ["C3", "A1"], "on_hand": [40, 12]})
print(products.join(stock, on="sku", how="left"))
# shape: (3, 3)
# ┌─────┬───────┬─────────┐
# │ sku ┆ price ┆ on_hand │
# │ --- ┆ ---   ┆ ---     │
# │ str ┆ f64   ┆ i64     │
# ╞═════╪═══════╪═════════╡
# │ A1  ┆ 19.99 ┆ 12      │
# │ B2  ┆ 29.99 ┆ null    │
# │ C3  ┆ 9.99  ┆ 40      │
# └─────┴───────┴─────────┘
```

**Row numbers as a column:**

```Python
print(products.filter(pl.col("price") > 10).with_row_index("row"))
# shape: (2, 3)
# ┌─────┬─────┬───────┐
# │ row ┆ sku ┆ price │
# │ --- ┆ --- ┆ ---   │
# │ u32 ┆ str ┆ f64   │
# ╞═════╪═════╪═══════╡
# │ 0   ┆ A1  ┆ 19.99 │
# │ 1   ┆ B2  ┆ 29.99 │
# └─────┴─────┴───────┘
```

# Filtering With No Index

In Pandas, when you filter, the index is *preserved*, which can be super confusing! That's why we had so much code that calls `reset_index()`:

```Python
df = df[df["level"] > 10].reset_index(drop=True)
```

You don't need to worry about that in Polars because there's no index in the first place:

```Python
df = df.filter(pl.col("level") > 10)
```

Filtering just returns a new `DataFrame` with only the rows that match your condition. The whole "index preservation" is simply a non-issue:

```Python
result = df.filter(pl.col("level") > 10).filter(pl.col("gold") > 100)
```
Here's how you'd combine conditions in a single filter:

```Python
result = df.filter((pl.col("level") > 10) & (pl.col("gold") > 100))
```

**NOTE**
>The `&` operator (**not** `and`!) combines expressions in Polars, and each condition must be wrapped in parentheses.

# Index Alternatives

In Pandas, you might set a column as the index of a `DataFrame` for convenient lookups:

```Python
products = pd.DataFrame(
    {
        "sku": ["TSH-BLU-MED", "CL-SAN-LT-8-GRN", "AP-AN001-SM"],
        "price": [19.99, 29.99, 9.99],
    }
)

# Set "sku" as the index
prices = products.set_index("sku")["price"]
print(prices["TSH-BLU-MED"])
# 19.99
```

In Polars, because you don't have index labels, you just **filter by the column directly**:

```Python
products = pl.DataFrame(
    {
        "sku": ["TSH-BLU-MED", "CL-SAN-LT-8-GRN", "AP-AN001-SM"],
        "price": [19.99, 29.99, 9.99],
    }
)
tshirt_price = products.filter(pl.col("sku") == "TSH-BLU-MED")["price"].item()
print(tshirt_price)
# 19.99
```

## Alignment Without Index

Pandas automatically matches rows by index labels when performing operations across `DataFrame`s:

```Python
products = pd.DataFrame(
    {
        "sku": ["TSH-BLU-MED", "CL-SAN-LT-8-GRN", "AP-AN001-SM"],
        "price": [19.99, 29.99, 9.99],
    }
)
products.set_index("sku", inplace=True)

# The order is different, but Pandas will align by index labels!
fees = pd.DataFrame(
    {
        "sku": ["AP-AN001-SM", "CL-SAN-LT-8-GRN", "TSH-BLU-MED"],
        "base_shipping": [3.50, 6.00, 4.25],
        "fuel_surcharge": [1.25, 2.00, 1.50],
    }
)
fees.set_index("sku", inplace=True)

total_delivery_cost = fees["base_shipping"] + fees["fuel_surcharge"]
print(total_delivery_cost)
# sku
# AP-AN001-SM        4.75
# CL-SAN-LT-8-GRN    8.00
# TSH-BLU-MED        5.75
```

In Polars, you **join explicitly** by the column that connects the data, like you would in SQL:

```Python
products = pl.DataFrame(
    {
        "sku": ["TSH-BLU-MED", "CL-SAN-LT-8-GRN", "AP-AN001-SM"],
        "price": [19.99, 29.99, 9.99],
    }
)

fees = pl.DataFrame(
    {
        "sku": ["AP-AN001-SM", "CL-SAN-LT-8-GRN", "TSH-BLU-MED"],
        "base_shipping": [3.50, 6.00, 4.25],
        "fuel_surcharge": [1.25, 2.00, 1.50],
    }
)

# Join on "sku"; add the two fee columns for total delivery cost
delivery_costs = (
    products.join(fees, on="sku")
    .with_columns(
        (pl.col("base_shipping") + pl.col("fuel_surcharge")).alias(
            "total_delivery_cost"
        )
    )
    .select(pl.col("sku"), pl.col("total_delivery_cost"))
)
print(delivery_costs)
# shape: (3, 2)
# ┌─────────────────┬─────────────────────┐
# │ sku             ┆ total_delivery_cost │
# │ ---             ┆ ---                 │
# │ str             ┆ f64                 │
# ╞═════════════════╪═════════════════════╡
# │ AP-AN001-SM     ┆ 4.75                │
# │ CL-SAN-LT-8-GRN ┆ 8.0                 │
# │ TSH-BLU-MED     ┆ 5.75                │
# └─────────────────┴─────────────────────┘
```

**NOTE**
>Sometimes it's a bit more typing, but I prefer Polars' explicit approach.

# Sorting

In Pandas, we can sort by a column or by the index:

```Python
# Sort by the price column
df = df.sort_values("price")

# Sort by index
df = df.sort_index()
```

In Polars, with no index available, the [`sort()` method](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.sort.html) sorts by columns or expressions:
```Python
# Sort by the price column
df = df.sort("price")
```

## Sort by Expression

Say we had a `DataFrame` of RPG character stats, and we wanted to sort by the *sum of* `attack_rating` and `luck_bonus`. In Pandas, you'd often create a temporary calculated column. In Polars, you can sort by an expression directly:

```Python
df = df.sort(pl.col("attack_rating") + pl.col("luck_bonus"))
```

# Sorting in Polars

`df.sort(...)` returns a new `DataFrame` ordered by one or more columns or expressions. Since Polars has no index, there's no `sort_index()`: everything sorts by column values.

- Sorting is ascending by default. `descending=True` reverses it, and a list like` descending=[False, True]` sets the direction per column.
- An expression sorts by a computed value without adding a temporary column: `df.sort(pl.col("a") + pl.col("b"))`.
- Nulls go first by default. `nulls_last=True` moves them to the end.

The parameter names and defaults are flipped compared with Pandas, which is an easy bug when moving code between the two:

 |     | Pandas `sort_values()` | `Polars sort()` | 
 | --- | --- | --- | 
 | Direction | `ascending=True` by default | `descending=False` by default | 
 | Missing values | Last (`na_position="last"`) | First (`nulls_last=False`) | 

Polars treats `null` (missing) and floating-point `NaN` as different values. `nulls_last` |  controls nulls only.

## Docs

- [`DataFrame.sort`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.sort.html)
- [Missing data](https://docs.pola.rs/user-guide/expressions/missing-data/)
- [`Expr.sort`](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.sort.html)

## Examples

**Sorting by an expression:**

```Python
import polars as pl

heroes = pl.DataFrame(
    {
        "name": ["Kai", "Rin", "Ole"],
        "attack": [7, 9, 4],
        "luck": [5, 1, 4],
        "gold": [None, 300, 120],
    }
)
print(heroes.sort(pl.col("attack") + pl.col("luck"), descending=True)["name"].to_list())
# ['Kai', 'Rin', 'Ole']
```

**Where nulls land:**

```Python
print(heroes.sort("gold")["gold"].to_list())
# [None, 120, 300]
print(heroes.sort("gold", nulls_last=True)["gold"].to_list())
# [120, 300, None]
```

# Sorting Footguns

Both Pandas and Polars sort in ascending order by default... but the parameters are named in opposite ways.

Pandas' `sort_values()` method has an `ascending` parameter that's `True` by default. Polars' [`sort()` method](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.sort.html) has a `descending` parameter that's `False` by default. Don't mix them up.

## Sort Nulls and NaNs

Polars generally refers to missing values as **nulls**. It can also contain [floating-point `NaN` values](https://docs.pola.rs/user-guide/expressions/missing-data/), but `null` and `NaN` are different things in Polars.

Pandas is looser with its terminology. You'll see "missing values," "NA values," "nulls," and `NaN`s used around missing data.

**WARNING**
>The trickiest footgun here is that, by default, Pandas' `sort_values()` places missing values at the **end** of the sorted output, while Polars' `sort()` places null values at the **beginning**. This is a common source of bugs when migrating between libraries!
>
>Both libraries let you control this behavior, but the *default* is different.
> - **Pandas default**: `sort_values(..., na_position="last")`
> - **Polars default**: `sort(..., nulls_last=False)`
>
>To make Polars match Pandas' default, use `sort(..., nulls_last=True)`.

# Time-Based Operations

Time-based operations require a `datetime`-type column in both Pandas and Polars. In Pandas, we often make that column the index, i.e., a [`DatetimeIndex`](https://pandas.pydata.org/docs/reference/api/pandas.DatetimeIndex.html):

```Python
sales = pd.DataFrame(
    {
        "date": ["2024-05-01 14:30", "2024-05-02 09:00", "2024-05-02 16:45"],
        "sku": ["TSH-BLU-MED", "AP-AN001-SM", "TSH-BLU-MED"],
        "quantity": [2, 1, 4],
        "unit_price": [19.99, 29.99, 19.99],
    }
)

# Add a column calculating total revenue for each sale
sales["line_total"] = sales["quantity"] * sales["unit_price"]

# Convert the date column to datetime, and set it as the index for resampling
sales["date"] = pd.to_datetime(sales["date"])
sales = sales.set_index("date")

# Resample to group rows by day, and sum line_total for daily revenue
daily_revenue = sales.resample("D")["line_total"].sum()
print(daily_revenue)
# date
# 2024-05-01     39.98
# 2024-05-02    109.95
```

In Polars, you can use time-based operations directly on a `datetime`-type column. No need to muck with indexes:

```Python
incidents = pl.DataFrame(
    {
        "opened_at": ["2024-05-01 14:30", "2024-05-02 09:00", "2024-05-02 16:45"],
        "ticket_id": ["T-1", "T-2", "T-3"],
        "response_minutes": [45, 30, 90],
    }
)

# Convert the opened_at column to datetime
incidents = incidents.with_columns(
    pl.col("opened_at").str.strptime(pl.Datetime, "%Y-%m-%d %H:%M")
)

# Group by date (truncated to day), and average response_minutes
daily_response = incidents.group_by(pl.col("opened_at").dt.truncate("1d")).agg(
    pl.col("response_minutes").mean().alias("avg_response_minutes")
)
print(daily_response)
# shape: (2, 2)
# ┌─────────────────────┬──────────────────────┐
# │ opened_at           ┆ avg_response_minutes │
# │ ---                 ┆ ---                  │
# │ datetime[μs]        ┆ f64                  │
# ╞═════════════════════╪══════════════════════╡
# │ 2024-05-01 00:00:00 ┆ 45.0                 │
# │ 2024-05-02 00:00:00 ┆ 60.0                 │
# └─────────────────────┴──────────────────────┘
```

The result has one row per day and an average response time for that day. The important Polars-specific pieces are:

- [`.group_by()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.DataFrame.group_by.html) groups rows by a column or expression
- [`.dt`](https://docs.pola.rs/api/python/stable/reference/expressions/temporal.html) accesses `datetime`-specific methods on a `datetime` column
- [`.dt.truncate()`](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.dt.truncate.html) truncates a datetime to a time unit, like "1d" for "day"
- [`.agg()`](https://docs.pola.rs/api/python/stable/reference/dataframe/api/polars.dataframe.group_by.GroupBy.agg.html) aggregates grouped rows with expressions like sum() or mean()

# Time-Based Operations in Polars (II)

Polars runs time-based operations on `Date` and `Datetime` columns directly. There's no datetime index to set up first, the way Pandas `resample()` expects.

- Parse text into datetimes with `pl.col("ts").str.strptime(pl.Datetime, "%Y-%m-%d %H:%M")`, or `str.to_datetime(...)`, inside with_columns.
- The `.dt` namespace works on datetime expressions: `.dt.hour()`, `.dt.weekday()` (1 for Monday to 7 for Sunday), `.dt.date()`, and more.
- `.dt.truncate("1d")` rounds each timestamp down to the start of its bucket. Other units include `"1h"`, `"1w"`, and `"1mo"`. Grouping by the truncated expression gives one row per calendar bucket.
- `df.group_by_dynamic("ts", every="1d")` does the same bucketing in one step. The frame has to be sorted by `ts` first.

`group_by()` returns groups in no particular order, so add `.sort(...)` or pass `maintain_order=True` when the order matters. Unlike Pandas `resample()`, buckets with no rows don't appear in the result.

## Docs

- [Parsing dates and times](https://docs.pola.rs/user-guide/transformations/time-series/parsing/)
- [Grouping by time](https://docs.pola.rs/user-guide/transformations/time-series/rolling/)
- [`Expr.dt.truncate`](https://docs.pola.rs/api/python/stable/reference/expressions/api/polars.Expr.dt.truncate.html)

## Examples

**Parsing, then extracting parts:**

```Python
import polars as pl

tickets = pl.DataFrame(
    {
        "opened_at": [
            "2024-05-01 14:30",
            "2024-05-02 09:00",
            "2024-05-02 16:45",
            "2024-05-09 08:15",
        ],
        "minutes": [45, 30, 90, 20],
    }
).with_columns(pl.col("opened_at").str.strptime(pl.Datetime, "%Y-%m-%d %H:%M"))

print(
    tickets.select(
        pl.col("opened_at").dt.hour().alias("hour"),
        pl.col("opened_at").dt.weekday().alias("weekday"),
    )
)
# shape: (4, 2)
# ┌──────┬─────────┐
# │ hour ┆ weekday │
# │ ---  ┆ ---     │
# │ i8   ┆ i8      │
# ╞══════╪═════════╡
# │ 14   ┆ 3       │
# │ 9    ┆ 4       │
# │ 16   ┆ 4       │
# │ 8    ┆ 4       │
# └──────┴─────────┘
```

**Weekly buckets:**

```Python
weekly = (
    tickets.group_by(pl.col("opened_at").dt.truncate("1w").alias("week"))
    .agg(pl.len().alias("tickets"), pl.col("minutes").mean().alias("avg_minutes"))
    .sort("week")
)
print(weekly)
# shape: (2, 3)
# ┌─────────────────────┬─────────┬─────────────┐
# │ week                ┆ tickets ┆ avg_minutes │
# │ ---                 ┆ ---     ┆ ---         │
# │ datetime[μs]        ┆ u32     ┆ f64         │
# ╞═════════════════════╪═════════╪═════════════╡
# │ 2024-04-29 00:00:00 ┆ 3       ┆ 55.0        │
# │ 2024-05-06 00:00:00 ┆ 1       ┆ 20.0        │
# └─────────────────────┴─────────┴─────────────┘
```

# Parquet

[Apache Parquet](https://parquet.apache.org/) is a [columnar](https://clickhouse.com/resources/engineering/what-is-columnar-database), binary file format. It's designed for storage efficiency and fast analytics on large datasets.

## Columnar

"Columnar" means the data is organized by column instead of by row.

Imagine a table like this:

 | product | inventory | unit_price |
 | --- | --- | --- | 
 | t-shirt | 10 | 19.99 |
 | lamp | 67 | 9.99 |

A row-based format stores *each record's data* together. A columnar format instead stores the `product` values together, then the `inventory` values, then the `unit_price` values:

 | column | stored values | 
 | --- | --- | 
 | product | t-shirt, lamp | 
 | inventory | 10, 67 | 
 | unit_price | 19.99, 9.99 | 

This matters because analytics questions often need only a few columns. If you want the average `unit_price`, a columnar format can often avoid reading unrelated columns entirely!

**NOTE**
>Columnar formats are usually better for *analytics* workloads. Row-based formats are usually better for *transactional* workloads.

## Binary

Unlike CSV, JSON, or YAML, Parquet is a binary format. Those other formats are *text-based*, meaning you can open them in a text editor and read them.

Parquet files are *not* human-readable. That's annoying when you want to inspect one manually, but it's great for machines: Parquet stores different data types natively, compresses well, and can be much faster to read and write.

In Polars, `pl.read_parquet()` loads a file, `pl.scan_parquet()` starts a lazy query that reads only the needed columns and row groups, and `df.write_parquet()` saves one. Pandas has `pd.read_parquet()` and `df.to_parquet()`.

## Docs

- [Apache Parquet overview](https://parquet.apache.org/docs/overview/)
- [Parquet file format](https://parquet.apache.org/docs/file-format/)
- [Polars `read_parquet`](https://docs.pola.rs/api/python/stable/reference/api/polars.read_parquet.html)

# Parquet With Polars

Polars has great Parquet support. Use [`pl.read_parquet()`](https://docs.pola.rs/api/python/stable/reference/api/polars.read_parquet.html) to read a Parquet file into a `DataFrame`:

```Python
df = pl.read_parquet("sales_data.parquet")
```

You can also use lazy mode with Parquet for even better performance:

```Python
df = (
    pl.scan_parquet("large_data.parquet")  # Lazy scan
    .filter(pl.col("year") == 2024)
    .select(["product", "revenue"])
    .collect()
)
```

The [`pl.scan_parquet()`](https://docs.pola.rs/api/python/stable/reference/api/polars.scan_parquet.html) function builds a lazy query. Polars can use that query to read only the columns and row groups that it needs.

## Writing Parquet

Polars can write Parquet too:

```Python
df.write_parquet("filtered_sales.parquet")
```

Use [`write_parquet()`](https://docs.pola.rs/api/python/stable/reference/api/polars.DataFrame.write_parquet.html) when you want to save a processed `DataFrame` back to disk.

Parquet files are usually compressed. Polars supports several compression options, including the modern [zstd algorithm](https://github.com/facebook/zstd):

```Python
df.write_parquet("filtered_sales.parquet", compression="zstd")
```

**NOTE**
>Our browser-based Python environment has limited support for Polars' native Parquet writer, so this lesson's assignment includes a small `write_parquet()` helper for you to call. You won't need it in the real world.


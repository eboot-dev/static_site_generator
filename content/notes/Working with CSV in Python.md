# CSV Files

[`CSV`](https://en.wikipedia.org/wiki/Comma-separated_values) is the default "just export it to a file" data format.

It's simple, everywhere, and kind of *dumb*. That's not an insult; dumb formats are useful formats because everyone understands them.

**NOTE**
>If you do a lot of work with non-technical stakeholders, you'll work with CSVs via Microsoft Excel or Google Sheets *constantly*.

This is what CSV data looks like:
```CSV
title,author,year
Dune,Frank Herbert,1965
The Hobbit,J.R.R. Tolkien,1937
Neuromancer,William Gibson,1984
```

Each line is a row, and **rows** are separated by **newlines**. **Fields** are separated by **commas**.

The first row *usually* contains column names.

## Why CSV Is So Common
`CSV` sticks around because it's:

- Easy to export
- Easy to share
- Easy to open in any spreadsheet software
- Easy to parse in almost any programming language

One downside is that CSV has almost no built-in type information. Unlike `JSON`, **everything is text**.

## Reading a CSV File

Python's built-in [`csv` module](https://docs.python.org/3/library/csv.html) parses CSV text, including quoted fields that contain commas or newlines, which is where splitting each line on `","` breaks. [`csv.DictReader`](https://docs.python.org/3/library/csv.html#csv.DictReader) uses the header row as keys and yields one dictionary per data row.

`csv.DictReader` expects a file-like object: something it can read text from one line at a time. When you call [`open()`](https://docs.python.org/3/library/functions.html#open), Python gives you a file object. `DictReader` reads from that and parses each CSV row as a dictionary.

Open CSV files with `newline=""` is *recommended* so the `csv` module handles line endings itself, which avoids weird blank-line behavior on some systems. Always use a [`with` statement](https://docs.python.org/3/reference/compound_stmts.html#the-with-statement) when opening files. It **closes** the file **automatically**, even if something goes wrong (failed pasring).

## CSV Type Conversion

CSV has no type information. Every value `DictReader` returns is a **string**, including numbers and booleans, so **convert fields** with `int()`, `float()`, or a comparison like `value == "true"` before doing math or comparisons. Comparing a numeric string to a number raises `TypeError`, and comparing two numeric strings compares them alphabetically.

## Writing CSV Files
Once you've read a CSV, you'll usually process it somehow, then write the result *back out* in CSV.

The [`csv.DictWriter` class](https://docs.python.org/3/library/csv.html#csv.DictWriter) writes a dictionary to a CSV file. Give it the output columns, write the header, then write rows:
```Python
def save_attendance(filename: str, attendees: list[dict[str, str]]) -> None:
    fieldnames = ["name", "role", "checked_in"]

    with open(filename, "w", newline="") as file:
        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(attendees)
```

- `fieldnames` decides the column order
- [`writeheader()`](https://docs.python.org/3/library/csv.html#csv.DictWriter.writeheader) writes the first row
- [`writerows()`](https://docs.python.org/3/library/csv.html#csv.csvwriter.writerows) writes many rows
- `newline=""` avoids blank-line weirdness on Windows

If you're generating results incrementally, the [`writerow()`](https://docs.python.org/3/library/csv.html#csv.csvwriter.writerow) function can be used to write one row at a time in a loop:
```Python
for attendee in attendees:
    writer.writerow(attendee)
```

## Streaming Row by Row
For large datasets, it's more memory-efficient to work with files (both reading and writing) by streaming rows instead of first collecting them in a list. Do you really want to load a 20GB CSV directly into RAM?

This example opens both an input and output file, then reads, processes, and writes one row at a time:
```Python
def stream_inventory_flags(input_file: str, output_file: str) -> None:
    with (
        open(input_file, "r", newline="") as in_f,
        open(output_file, "w", newline="") as out_f,
    ):
        reader = csv.DictReader(in_f)
        writer = csv.DictWriter(out_f, fieldnames=["sku", "needs_restock"])
        writer.writeheader()

        for row in reader:
            writer.writerow(
                {
                    "sku": row["sku"],
                    "needs_restock": int(row["quantity"]) < int(row["reorder_at"]),
                }
            )
```

This can handle *suuuuper* large files. You're no longer limited by RAM, just by disk space.

## Appending to CSV Files
Sometimes you want to create a brand-new CSV file, but sometimes you want to keep the existing file and *append more rows to the end*.

If you open a file in [`"a"` (append) mode](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files), Python appends new content instead of overwriting the file:
```Python
with open("posts.csv", "a", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=["post_id", "likes", "published"])
    writer.writerow({"post_id": "post-12", "likes": "350", "published": "true"})
```
**WARNING**

**When appending, don't call `writeheader()` again** unless you're creating a brand-new file. You could wind up with duplicate headers in the middle of your CSV:
```CSV
	post_id,likes,published
	post-01,1200,true
	post_id,likes,published
	post-12,350,true
```

### Docs

- [`csv` module](https://docs.python.org/3/library/csv.html)
- [`csv.DictReader`](https://docs.python.org/3/library/csv.html#csv.DictReader)
- [Reading and writing files with Python](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files)
- [`csv.DictWriter`](https://docs.python.org/3/library/csv.html#csv.DictWriter)
- [`writeheader()`](https://docs.python.org/3/library/csv.html#csv.DictWriter.writeheader) writes the first row
- [`writerows()`](https://docs.python.org/3/library/csv.html#csv.csvwriter.writerows)
- [`writerow()`](https://docs.python.org/3/library/csv.html#csv.csvwriter.writerow) 

## Examples

**Reading rows as dictionaries from `books.csv`**:
```CSV
title,author,year
Dune,Frank Herbert,1965
"Good Omens","Pratchett, Terry",1990
```

```Python
import csv

with open("books.csv", "r", newline="") as file:
    books = list(csv.DictReader(file))

print(books[1])
# {'title': 'Good Omens', 'author': 'Pratchett, Terry', 'year': '1990'}
print(books[1]["author"])
# Pratchett, Terry
```

**Converting types:**
```Python
print(type(books[0]["year"]))
# <class 'str'>
print(int(books[1]["year"]) - int(books[0]["year"]))
# 25
print("9" > "10")
# True
```

**Printing rows from `books.csv`**:
```Python
import csv

with open("books.csv", "r", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row)
```
Each `row` comes back as a dictionary:
```Python
{"title": "Dune", "author": "Frank Herbert", "year": "1965"}
```


**Loading Rows Into a List**

If you want the whole file in memory, you can build a list of dictionaries, one for each row:

```Python
def load_book_data(filename: str) -> list[dict]:
    books = []
    with open(filename, "r", newline="") as file:
        reader = csv.DictReader(file)
        for row in reader:
            books.append(dict(row))
    return books
```

**Filtering CSV Rows**

CSV files often contain way more rows than you need for the question you're answering. If you only want part of the file, filter rows by skipping them with [`continue`](https://docs.python.org/3/tutorial/controlflow.html#break-and-continue-statements-and-else-clauses-on-loops) as you read them:

```Python
with open("flights.csv", "r", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        if row["on_time"] != "true":
            continue
        print(row["flight_number"])
```

In this example, only on-time flights make it to `print(row["flight_number"])`. If you need to do something later with the matching rows, append them to a list instead:
```Python
delayed_flights = []
with open(filename, "r", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        delay_minutes = float(row["delay_minutes"])
        if delay_minutes <= 30.0:
            continue
        delayed_flights.append(row)
```


**Writing a new file:**
```Python
import csv

scores = [
    {"player": "Ada", "points": 150, "team": "red"},
    {"player": "Grace", "points": 200, "team": "blue"},
]

with open("scores.csv", "w", newline="") as file:
    writer = csv.DictWriter(
        file, fieldnames=["player", "points"], extrasaction="ignore"
    )
    writer.writeheader()
    writer.writerows(scores)

with open("scores.csv") as file:
    print(file.read())
    # player,points
    # Ada,150
    # Grace,200
```

**Appending a row without a second header:**
```Python
with open("scores.csv", "a", newline="") as file:
    writer = csv.DictWriter(file, fieldnames=["player", "points"])
    writer.writerow({"player": "Linus", "points": 90})

with open("scores.csv") as file:
    print(file.read())
    # player,points
    # Ada,150
    # Grace,200
    # Linus,90
```











# Basic usage

After setting up the storage using environment variables import the `default_storage` object from `storages.provider` module and use it as an interface for storing and retrieving your data.

## Writing data

```python
from storages.provider import default_storage

default_storage.write(
    name="example.txt",
    content="Lorem ipsum dolor sit amet...",
    mode="x",
)
```

## Reading data

```python
from storages.provider import default_storage

data = default_storage.read(name="example.txt")
```

## Deleting a resource

```python
from storages.provider import default_storage

default_storage.delete(name="example.txt")
```

## Check if a resource exists

```python
from storages.provider import default_storage

if default_storage.exists(name="example.txt"):
    print("Hooray! The resource exists")
```

## Check the size of a resource (in bytes)

```python
from storages.provider import default_storage

size_in_bytes = default_storage.size(name="example.txt")
print(f"The file size is: {size_in_bytes} bytes")
```

## Check the creation time

```python
from storages.provider import default_storage

creation_datetime = default_storage.get_created_time(name="example.txt")
```

## Check the last modification time

```python
from storages.provider import default_storage

modification_datetime = default_storage.get_modified_time(name="example.txt")
```

## Check the last access time

```python
from storages.provider import default_storage

access_time = default_storage.get_access_time(name="example.txt")
```
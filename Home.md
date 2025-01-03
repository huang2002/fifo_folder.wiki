<a id="FIFOFolder"></a>

# FIFOFolder

<a id="FIFOFolder.FileData"></a>

## FileData Objects

```python
class FileData(NamedTuple)
```

Item data for use in [FIFOFolder](#fifofolder-objects).

**Attributes**:

- `path` _str_ - Absolute path to the file.
- `birthtime` _float_ - The birth time of the file.
- `ctime` _float_ - The creation time of the file.
- `mtime` _float_ - The last modification time of the file.
- `atime` _float_ - The last access time of the file.
- `size` _int_ - The size of the file in bytes.

<a id="FIFOFolder.FIFOFolder"></a>

## FIFOFolder Objects

```python
class FIFOFolder(FIFOManager[FileData, FileKey])
```

FIFO folder mananger.

This manages files in specific folder based on queue-like principles.

**Arguments**:

- `base_path` _os.PathLike | str_ - Path to the folder to manage.
- `sort_key` _FileSortKey, optional_ - Key to sort files by. (Default: `"ctime"`)
- `count_limit` _int | float, optional_ - Limit of files to keep. (Default: `inf`)
- `total_size_limit` _int | float, optional_ - Limit of total bytes of files to keep. (Default: `inf`)
- `sort_key_limit` _FileKey | None, optional_ - Keep files whose keys are greater than or equal to this limit.
  If set to some value other than `None`,
  this limit must be consistent with `sort_key`.
  `None` disables this limit. (Default: `None`)
- `**kwargs` - Additional arguments for [`FIFOManager`](#fifomanager-objects).
  

**Attributes**:

- `base_path` _os.PathLike | str_ - Path to target folder.
- `sort_key` _FileSortKey_ - The key used to sort file items.
- `count_limit` _int | float_ - Keep up to this amount of files.
- `total_size_limit` _int | float_ - Keep sum of file sizes (in bytes) no greater than this limit.
- `sort_key_limit` _FileKey | None_ - The key used to limit file items by sort key.
  Keep files where `key >= sort_key_limit` if `self.sort_reverse` is true;
  `<=` otherwise.

<a id="FIFOManager"></a>

# FIFOManager

<a id="FIFOManager.FIFOItem"></a>

## FIFOItem Objects

```python
class FIFOItem()
```

Item class used in [FIFOManager](#fifomanager-objects).

**Attributes**:

- `data` _DataType_ - Item data.
- `key` _KeyType_ - Item key.

<a id="FIFOManager.FIFOManager"></a>

## FIFOManager Objects

```python
class FIFOManager()
```

Base class for FIFO managers.

Subclasses must implement the following methods:

- `_get_data()`
- `_get_key()`
- `_get_extra_count()`
- `_remove_item()`

**Arguments**:

- `sort_reverse` _bool, optional_ - Whether to sort items in descending order. (Default: `True`)
- `filter_function` _FIFOFilter[FIFOItem[DataType, KeyType]] | None, optional_ - If a function is provided, it will be used to filter the items
  returned by `_get_data()`. The function should return `True` for
  items to keep and `False` for items to ignore. (Default: `None`)
  

**Attributes**:

- `sort_reverse` _bool_ - Whether to sort items in decending order.
- `items` _list[FIFOItem[DataType, KeyType]]_ - Items to manage, sorted in ascending order.
- `filter_function` _FIFOFilter[FIFOItem[DataType, KeyType]] | None_ - If a function is provided, it will be used to filter the items
  returned by `_get_data()`. The function should return `True` for
  items to keep and `False` for items to ignore.

<a id="FIFOManager.FIFOManager._get_data"></a>

#### \_get\_data

```python
@abstractmethod
def _get_data() -> Iterable[DataType]
```

Get data to manage.

<a id="FIFOManager.FIFOManager._get_key"></a>

#### \_get\_key

```python
@abstractmethod
def _get_key(data: DataType) -> KeyType
```

Get custom key to specific data.

<a id="FIFOManager.FIFOManager._get_extra_count"></a>

#### \_get\_extra\_count

```python
@abstractmethod
def _get_extra_count() -> int
```

Get count of extra items to remove.

<a id="FIFOManager.FIFOManager._remove_item"></a>

#### \_remove\_item

```python
@abstractmethod
def _remove_item(item: FIFOItem[DataType, KeyType]) -> None
```

Remove specific item.

<a id="FIFOManager.FIFOManager.load_items"></a>

#### load\_items

```python
def load_items() -> Self
```

Load the items to manage. (Won't automatically invoke `self.manage()`.)

<a id="FIFOManager.FIFOManager.add"></a>

#### add

```python
def add(data: DataType) -> None
```

Add a new item by providing its data.

<a id="FIFOManager.FIFOManager.manage"></a>

#### manage

```python
def manage() -> list[FIFOItem[DataType, KeyType]]
```

Remove and return extra items (from last to first).


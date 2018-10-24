### `[b2_link]`

Returns a hyperlink of the specified object/file (or error string if bucket/file do not exist).

🚧 Currently, only files in _public_ buckets are supported.

#### Parameters

- `bucket` (string): The name of the B2 bucket (optional; defaults to selected bucket in plugin settings)
- `object` (string): The relative path to the file within the bucket
- `silent` (bool): Whether or not to output errors if bucket or object does not exist. Default: false

#### Usage Examples

Return the URL of an object:

```
[b2_link bucket="my-bucket-name" object="path/to/file/example.pdf"][/b2_link]
```

Result:

```
https://f001.backblazeb2.com/file/my-bucket-name/path/to/file/example.pdf
```

Return a hyperlink (nested shortcodes supported):

```
[b2_link bucket="some-bucket" object="images/kiwi-fruit.png"]A Photo of a Kiwi[/b2_link]
```

Result:

```html
<a href="https://f001.backblazeb2.com/file/some-bucket/images/kiwi-fruit.png">A Photo of a Kiwi</a>
```
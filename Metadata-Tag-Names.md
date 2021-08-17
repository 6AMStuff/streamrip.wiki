This is a list of tag names that you can exclude using the `metadata.exclude` key in the config file

```toml
# config.toml, v1.4 or greater
[metadata]
# The following metadata tags won't be applied
exclude = []
```

- `title`
- `albumartist`
- `composer`
- `albumcomposer`
- `comment`
- `description`
- `purchase_date`
- `date`
- `grouping`
- `lyrics`
- `encoder`
- `compilation`
- `tracktotal`
- `tracknumber`
- `discnumber`
- `disctotal`

**Example usage:**

This will make streamrip skip adding the `genre` and `albumartist` tags

```toml
[metadata]
# The following metadata tags won't be applied
exclude = ["genre", "albumartist"]
```

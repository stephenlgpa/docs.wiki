# VIM Search and Replace Commands

## Search

- `/searchTerm <enter>`: search for all occurrences of the searchTerm
- then `n` (next found)

## Search and Replace

```
:%s/searchTerm/replaceTerm/options

Options: `g`=global, `c`=confirmation
```

## Search and Replace across multiple buffers

```
:buffdo %s/searchTerm/replaceTerm/ge | update

All buffers will be searched and written if changes made.
```

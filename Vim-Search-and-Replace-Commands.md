# VIM Search and Replace Commands

## Search

```
/searchTerm or ?searchTerm - highlights next occurrence of searchTerm
<enter> - goes to first occurrence, highlights others

n - move cursor to next found result
:noh - to remove highlighting (no highlighting)
```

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

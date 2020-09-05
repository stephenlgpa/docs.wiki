# VIM Search and Replace Commands

## Search

```
/searchTerm <enter> - search for next occurrence of the searchTerm
?searchTerm <enter> - same

n - move cursor to next found.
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

# Using Windows and Buffers in VIM

**Buffers** hold open files in memory. **Windows** display buffers.

## Buffers

Buffers are referred to using a *name* (the name of the file) and a *number* (the number in the list of buffers).

### Open a file in a new buffer

- `:e filepath/filename`: opens a file in a new buffer

### Create a new empty buffer

- `:enew`: creates new buffer and displays in the current window
- `:new`: creates new buffer and displays in horizontally split window
- `:vnew`: creates new buffer and displays in vertically split window

### Display buffers

- `:ls`: shows a list of all buffers with their numbers

### Navigate buffers

- `:b1`: display buffer number 1
- `:bn`: display next buffer in list
- `:bp`: display previous buffer in list
- `:bn2`: display the 2nd next buffer in list

## Windows

### Create a new window

### Split a window


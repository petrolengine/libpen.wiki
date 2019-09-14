# Callbacks

```c
typedef void (*on_file_monitor_cb)(const char *filename, uint32_t mask);
```

# Functions

### pen_file_monitor_add

```c
bool pen_file_monitor_add(const char *filename, on_file_monitor_cb cb);
```

### pen_file_monitor_del

```c
bool pen_file_monitor_del(const char *filename);
```


# Structs

### PenTimer_t

```c
typedef struct {
    PenContext_t ctx_;
    PenContextFactory_t *cf_;
    MinHeap_t mh_;
    PenMtx_t mtx_;
#if HAVE_SYS_TIMERFD_H
    uint64_t buf_;
#endif
    struct timespec min_time_;
} PenTimer_t
```

# Callbacks

```c
typedef void (*on_timer_cb)(void *data);
```

# Functions

### pen_timer_add

```c
PenTimer_t *pen_timer_add(int ms, on_timer_cb cb, void *data);
```

### pen_timer_del

```c
bool pen_timer_del(PemTimer_t *self);
```

### pen_timer_update

```c
bool pen_timer_update(PenTimer_t *self, int ms);
```


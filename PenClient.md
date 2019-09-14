# Structs

```c
typedef struct {
    PenContext_t ctx_;
    bool is_writeable_;
    bool is_readable_;
    uint8_t server_type_;
    void *user_;
} PenClient_t
```

# Functions

### pen_client_send

```c
void pen_client_send(PenClient_t *self, void *data, size_t len)
```

### pen_client_del

```c
void pen_client_del(PenClient_t *self)
```


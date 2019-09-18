# Structs

### PenEvent_t

```c
typedef struct {
    SOCKET fd_;
    on_event_cb cb_;
    uint32_t state_;
#if HAVE_SYS_EVENT_H
    uint32_t events_;
    int data_size_;
#endif
} PenEvent_t;
```

`Use by event looper(epool in linux, kevent in osx)`

### PenReader_t

```c
typedef struct {
    PenReaderCallback_t *cbs_;
    void *rest_;
    size_t rest_len_;
    size_t rest_capacity_;
    bool is_readable_;
    PenMtx_t wr_mtx_;
    struct PenHttpRequest *req_;
} PenReader_t;
```

`Use by read thread: tcp, tcp direct, http, udp... `

### PenContext_t

```c
typedef struct {
    atomic_uint ref_;
    PenEvent_t ev_;
    PenReader_t rd_;
    PenUserCallback_t *cbs_;
    void *user_;
} PenContext_t;
```

`Client context: one client, one connection, one context `

### PenReaderCallback_t

```c
typedef struct {
    on_read_finish_cb  finish;
    on_close_cb        close;
    on_tcp_message_cb  tcp_message;
    on_tcp_direct_cb   tcp_direct;
    on_http_message_cb http_message;
} PenReaderCallback_t;
```

### PenUserCallback_t

```c
typedef struct {
    on_message msg;
    on_message_direct msg_direct;
    on_close close;
} PenUserCallback_t;
```

# Callbacks

### Event

```c
typedef void (*on_event_cb)(PenContext_t *ctx);
```

### Reader

```c
typedef void (*on_tcp_message_cb)(PenContext_t *ctx, PenTcpHeader_t *hdr, void *data);
typedef void (*on_tcp_direct_cb)(PenContext_t *ctx, void *data, size_t len);
typedef void (*on_http_message_cb)(PenContext_t *ctx, void *data);
typedef void (*on_read_finish_cb)(PenContext_t *ctx);
typedef void (*on_close_cb)(PenContext_t *ctx);
```

### Client

```c
typedef void (*on_message)(void *user, void *hdr, void *data);
typedef void (*on_message_direct)(void *user, void *data, unsigned long len);
typedef void (*on_close)(void *user);
```

# Enums

### Events

```c
enum {
    PEN_EVENT_READ  = 0x01,
    PEN_EVENT_WRITE = 0x02,
#if HAVE_SYS_EVENT_H
    PEN_EVENT_TIMER = 0x08,
    PEN_EVENT_FILE_MONITOR = 0x10,
#endif
};
```

### States

```c
enum {
    PEN_EVENT_STATE_NONE  = 0,
    PEN_EVENT_STATE_READ  = 0x01,
    PEN_EVENT_STATE_WRITE = 0x02,
    PEN_EVENT_STATE_CLOSE = 0x08,
#if HAVE_SYS_EVENT_H
    PEN_EVENT_STATE_TIMER = 0x10,
#endif
    PEN_EVENT_STATE_SIGNAL = 0x20,
};
```


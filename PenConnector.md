# Struct
```c
typedef struct {

} PenConnector_t
```

# Functions

### pen_connector_open

```c
PenContector_t *pen_connector_open(
                    int type,
                    const char *host,
                    unsigned port,
                    int retry,
                    int retry_timeout_ms)
```
`retry -1: never,  0: always,  n: n times`

### pen_connector_close

```c
void pen_connector_close(PenConnector_t *self)
```

### pen_connector_send

```c
void pen_connector_send(PenConnector_t *self, const void *data, size_t len)
```

### pen_connector_broadcast

```c
void pen_connector_broadcast(uint8_t tp, const void *data, size_t len)
```

# Callbacks

```c
typedef void (*on_connect)(void);
typedef void (*on_disconnect)(void);
typedef void (*on_message)(void);
```


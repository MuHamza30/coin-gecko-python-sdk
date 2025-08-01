# Ping

```python
ping_controller = client.ping
```

## Class Name

`PingController`


# Ping-Server

This endpoint allows you to **check the API server status**

```python
def ping_server(self)
```

## Response Type

[`Ping`](../../doc/models/ping.md)

## Example Usage

```python
result = ping_controller.ping_server()
print(result)
```


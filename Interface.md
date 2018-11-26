After launching, Judy should immediately accept one connection on `localhost:8000` and one on `localhost:8001`, before executing any code. The first connection carries requests (from adapter to debugger). The second connection carries events (from debugger to adapter). The following protocol describes the communication on these connections.

# Packet
```
+-----------------------------------------------+----------------------------+
| length (8-digit decimal number padded with 0) | JSON data (`length` bytes) |
+-----------------------------------------------+----------------------------+
```
The JSON data follows [JSON-RPC 2.0](https://www.jsonrpc.org/specification).

Example communication on the request connection:

- adapter: `00000112{"jsonrpc": "2.0", "id": 1, "method": "setBreakPoints", "params": {"path": "C:\\foo\\bar.jl", "lines": [1, 2, 3]}}`
- debugger: `00000141{"jsonrpc": "2.0", "id": 1, "result": [{"verified": false}, {"verified": true, "line": 2, "id": 1}, {"verified": true, "line": 10, "id": 2}]}`
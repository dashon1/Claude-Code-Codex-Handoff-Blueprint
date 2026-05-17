# WebSocket Implementation Task

**Task Type:** Real-time Feature  
**Priority:** High  
**Estimated Time:** [X] hours

---

## Task Summary
[One sentence description of the WebSocket feature]

## Connection Management

**Protocol:** [Socket.io/SignalR/Pure WebSocket]

**Authentication:**
- [ ] Token-based auth
- [ ] Handshake validation
- [ ] Connection timeout: [X] minutes

## Events

### Client to Server
| Event | Payload | Description |
|-------|---------|-------------|
| [event] | [data] | [description] |

### Server to Client
| Event | Payload | Description |
|-------|---------|-------------|
| [event] | [data] | [description] |

## Implementation

### Server Setup
```typescript
const wss = new WebSocketServer({ server });

wss.on('connection', async (ws, req) => {
  const token = extractToken(req);
  const user = await authenticate(token);
  
  ws.userId = user.id;
  ws.room = user.room;
  
  // Join user to their room
  ws.join(`user:${user.id}`);
  
  ws.on('message', handleMessage);
  ws.on('close', handleDisconnect);
});
```

### Event Handler
```typescript
function handleMessage(ws: WebSocket, message: string) {
  const { event, data } = JSON.parse(message);
  
  switch (event) {
    case 'subscribe':
      handleSubscribe(ws, data);
      break;
    case 'send_message':
      handleSendMessage(ws, data);
      break;
  }
}
```

## Scalability

- [ ] Redis adapter for multi-instance
- [ ] Connection limits per user
- [ ] Heartbeat ping/pong
- [ ] Auto-reconnect client-side

---

**Created:** [Date]
**Task ID:** [TASK-WS-XXXX]
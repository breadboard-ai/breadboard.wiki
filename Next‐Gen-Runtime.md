## Node Lifecycle

```mermaid
stateDiagram-v2
    [*] --> inactive
    inactive --> ready: Deps Met
    inactive --> skipped: Deps Can't Be Met
    
    ready --> working: Invoke Node
    
    working --> waiting: Input Requested
    waiting --> working: Input Provided
    
    working --> succeeded: Success
    working --> failed: Failure
    working --> interrupted: Node work aborted
    
    waiting --> interrupted: Stopped without submitting inputs
    
    succeeded --> [*]
    failed --> [*]
    skipped --> [*]
    interrupted --> [*]
```

## In Graph

| Current State | Icon | Hover | Hover text | Action | Next State |
| :---- | :---- | :---- | :---- | :---- | :---- |
| inactive | disabled play\_arrow | disabled play\_arrow | None | None | None |
| ready | play\_arrow | play\_arrow | Restart from here | Restart run from here | working |
| working | spinner | stop | Stop | Stop | interrupted |
| waiting | spinner | stop | Stop | Stop | interrupted |
| succeeded | play\_arrow | play\_arrow | Restart from here | Restart run from here | working |
| failed | play\_arrow | play\_arrow | Restart from here | Restart run from here | working |
| skipped | disabled play\_arrow | disabled play\_arrow | None | None | None |
| interrupted | play\_arrow | play\_arrow | Restart from here | Restart run from here | working |

## In Console

| Current State | Icon | Hover | Hover text | Action | Next State |
| :---- | :---- | :---- | :---- | :---- | :---- |
| inactive | disabled play\_circle | disabled play\_circle | None | None | None |
| ready | play\_circle | play\_circle | Run this step only | Run this step only | working |
| working | spinner | stop | Stop | Stop | interrupted |
| waiting | spinner | stop | Stop | Stop | interrupted |
| succeeded | play\_circle | play\_circle | Run this step only | Run this step only | working |
| failed | play\_circle | play\_circle | Run this step only | Run this step only | working |
| skipped | disabled play\_circle | disabled play\_circle | None | None | None |
| interrupted | play\_circle | play\_circle | Run this step only | Run this step only | working |
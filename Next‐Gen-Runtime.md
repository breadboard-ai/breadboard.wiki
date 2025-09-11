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

## Graph States

| Current State | Icon | Hover | Hover text | Action | Next State |
| :---- | :---- | :---- | :---- | :---- | :---- |
| inactive | grayed-out play\_arrow | Same | None | None | None |
| ready | play\_arrow | play\_arrow | Run this step only | Restart run from here | working |
| working | spinner | stop | Stop | Stop run | interrupted |
| waiting | spinner | stop | Stop | Stop run | interrupted |
| succeeded | play\_arrow | Same | Restart from here | Restart run from here | working |
| failed | play\_arrow | Same | Restart from here | Restart run from here | working |
| skipped | grayed-out play\_arrow | Same | None | None | None |
| interrupted | play\_arrow | Same | Restart from here | Restart run from here | working |

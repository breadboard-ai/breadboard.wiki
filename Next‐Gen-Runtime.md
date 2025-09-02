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
| Current State | Icon | Hover | Hover text | Action | Next State |
| :---- | :---- | :---- | :---- | :---- | :---- |
| inactive |  | pause | Stop at this step | Insert one-time breakpoint | inactive / will stop here |
| ready | play\_arrow | play\_arrow | Run this step only | Run this node | working |
| working | spinner | stop | Stop | Stop work | interrupted |
| waiting | spinner | stop | Stop | Stop work | interrupted |
| succeeded | autorenew | autorenew | Run this step only | Run this node (again) | working |
| failed | autorenew | autorenew | Re-run this step | Run this node (again) | working |
| skipped |  | pause | Stop at this step | Insert one-time breakpoint | inactive / will stop here |
| interrupted | autorenew | autorenew | Re-run this step | Run this node (again) | working |
| breakpoint | pause | close | Don’t stop at this step | Remove one-time breakpoint | inactive |

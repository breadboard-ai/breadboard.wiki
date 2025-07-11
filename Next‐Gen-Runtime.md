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
    working --> interrupted: Node work interrupted
    
    waiting --> interrupted: Stopped without submitting inputs
    
    succeeded --> [*]
    failed --> [*]
    skipped --> [*]
    interrupted --> [*]
```
```mermaid

sequenceDiagram
    participant Host as Host Environment / Renderer
    participant PromptBuilder as Prompt Builder (in Host)
    participant LLM as Generator LLM
    participant Sandbox as Sandbox Environment
    participant GenCode as Generated Code (in Sandbox)
    participant User

    %% Step 1: Prompt Assembly
    Host->>PromptBuilder: Provide component definitions & data
    PromptBuilder->>LLM: Send complete prompt (API spec, component def, data, task)
    
    %% Step 2: Code Generation & Execution
    LLM-->>Host: Return TypeScript code string ("function createProfileCard() { ... }")
    Host->>Sandbox: Inject and execute `createProfileCard()` function
    
    %% Step 3: Initial Render
    activate GenCode
    GenCode->>Sandbox: suip.create('Card')
    GenCode->>Sandbox: suip.render(cardComponent)
    deactivate GenCode
    
    activate Sandbox
    Sandbox->>Host: JSON-RPC Request: suip/handshake
    Host-->>Sandbox: JSON-RPC Response
    Sandbox->>Host: JSON-RPC Notification: suip/append, suip/replace, etc.
    deactivate Sandbox

    activate Host
    Host->>User: Display rendered card UI
    deactivate Host
    
    %% Step 4: User Interaction Loop
    User->>Host: Click "Accept" button
    activate Host
    Host->>Sandbox: JSON-RPC Request: suip/event (handler: 'onClick_accept', ...)
    deactivate Host
    
    activate Sandbox
    Sandbox->>GenCode: Invoke onClick handler
    deactivate Sandbox
    
    activate GenCode
    GenCode->>GenCode: Modify statusText.content
    GenCode->>Sandbox: suip.update(statusText)
    deactivate GenCode
    
    activate Sandbox
    Sandbox->>Host: JSON-RPC Notification: suip/replace (for statusText)
    deactivate Sandbox
    
    activate Host
    Host->>User: Update UI to show "Status: Accepted!"
    deactivate Host

```
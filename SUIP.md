# Semantic UI Protocol (SUIP)

## 1. Abstract

This document specifies the Semantic UI Protocol (SUIP), a format and protocol for generating user interfaces with Large Language Models (LLMs) or other untrusted code. The protocol establishes a secure, asynchronous, and bidirectional communication channel between a sandboxed **Generator** (the LLM-driven code) and a host **Renderer** (the UI presentation layer). The core principle is the separation of UI *semantics* from UI *rendering*. The Generator emits a stream of semantic data structures, called **Particles**, which the Renderer interprets and presents to the user. This allows the host environment to retain full control over rendering, security, and performance, while enabling the LLM to dynamically drive the UI's content and structure.

## 2. Guiding Principles

The protocol design is guided by the following principles:

* **Security via Sandboxing**: The environment executing the Generator's logic MUST be isolated from the environment that renders the UI. The Generator MUST NOT have direct access to the DOM or other sensitive browser APIs.  
* **Semantic Communication**: The Generator describes *what* it intends to convey, not *how* it should be displayed. The Renderer has the final say on presentation.  
* **Reactivity by Default**: The protocol is designed around a reactive data flow. The Renderer should be able to efficiently update the UI in response to a stream of changes from the Generator.  
* **Bidirectional Interaction**: The protocol MUST support communication from the Renderer back to the Generator, enabling user interactions (e.g., button clicks, form submissions) to trigger logic within the sandbox.

## 3. Architecture

The protocol defines three core components:

* **The Generator**: Resides inside the sandbox. This component, driven by LLM-generated code, produces and manipulates a semantic representation of the UI.  
* **The Renderer**: Resides outside the sandbox. This component receives semantic information from the Generator, renders the actual UI, and forwards user interaction events back to the Generator.  
* **The Channel**: A bidirectional communication layer that guarantees reliable and ordered message delivery and enforces the sandbox boundary by transmitting serialized messages between the Generator and the Renderer.

```mermaid
flowchart TD  
    subgraph "Host Environment"  
        Renderer("Renderer (View)")  
        UI("UI Framework (e.g., Lit, React)")  
    end

    subgraph "Sandboxed Environment"  
        Generator("Generator (Model \+ Controller)")  
        LLM("LLM-generated code")  
    end

    Channel("Channel (Message Bus)")

    LLM -- "Drives" --> Generator  
    Generator -- "Sends Operation Messages" --> Channel  
    Channel -- "Delivers Operation Messages" --> Renderer  
    Renderer -- "Updates" --> UI  
    UI -- "User Interactions" --> Renderer  
    Renderer -- "Sends Event Messages" --> Channel  
    Channel -- "Delivers Event Messages" --> Generator
```

## 4. The Particle Format

The fundamental unit of semantic information is the **Particle**. Particles are serializable data structures that form a tree.

### 4.1. Particle Types

There are three primary particle types.

* **TextParticle**: Represents textual information.  

```ts
  type TextParticle = {  
    text: string;  
    mimeType?: string; // Defaults to "text/markdown"  
  };
```

* **DataParticle**: Represents binary or rich media information.

```ts
  type DataParticle = {  
    data: string; // A URL or data URI  
    mimeType: string;  
  };
```

* **GroupParticle**: Represents a logical grouping of other particles. This is the basis for creating hierarchies.  

```ts
  type GroupParticle = {  
    group: Map<ParticleIdentifier, Particle>;  
    type?: string; // Optional semantic type, e.g., "card", "form", "list"  
    on?: Record<string, EventHandler>; // Event handlers for the group  
  };
```
### 4.2. Interactivity: The EventHandler

To enable bidirectional communication, any particle can include an on property. This property maps event names (e.g., click, submit) to an EventHandler object.

```ts
type EventHandler = {  
  /**  
   * A unique identifier for the handler logic within the Generator.  
   */  
  handler: string;  
  /**  
   * If true, the default browser action for this event should be prevented.  
   */  
  preventDefault?: boolean;  
  /**  
   * Specifies which data from the event to send back to the Generator.  
   * - "none": (Default) No payload is sent.  
   * - "value": Sends the element's value (e.g., for inputs).  
   * - "formData": For a form, sends all named input values.  
   */  
  data?: "none" | "value" | "formData";  
};
```

When a user triggers an event on a rendered element, the Renderer MUST send an EventMessage back through the Channel.

## 5. The Communication Protocol

Communication occurs via asynchronous, serialized messages sent over the Channel.

### 5.1. The Particle Tree

The Renderer maintains the state of the UI as a tree of Particles, rooted in a top-level GroupParticle. The Generator never sends the whole tree, but rather a series of **Operation Messages** to manipulate it. A ParticleIdentifier is a string that uniquely identifies a particle within its parent GroupParticle. A ParticlePath is an array of identifiers representing the path from the root to a specific particle.

### 5.2. Generator-to-Renderer: Operation Messages

The Generator manipulates the particle tree by sending one of the following message types.

* **append**: Adds a particle to a group.  

```json
  { "op": "append", "path": ["parent"], "id": "new", "particle": { ... } }

```

* **insert**: Inserts a particle into a group before a specific sibling.

```json  
  { "op": "insert", "path": ["parent"], "id": "new", "particle": { ... }, "before": "sibling" }
```

* **remove**: Removes a particle.  

```json
  { "op": "remove", "path": ["parent", "toRemove"] }
```

* **replace**: Replaces an existing particle.  

```json
  { "op": "replace", "path": ["parent", "toReplace"], "particle": { ... } }
```

### **5.3. Renderer-to-Generator: Event Messages**

When a user interaction occurs on an element with a defined EventHandler, the Renderer sends an EventMessage.

```json
{ "type": "event", "handler": "hnd_1", "path": ["p1", "p2"], "payload": { ... } }
```

### **5.4. Transport Agnosticism**

This specification defines the *format* of the messages and the *behavior* of the Generator and Renderer. It does not prescribe a specific transport mechanism. Implementations are free to choose any reliable, ordered, and serializable transport layer that suits their architecture (e.g., window.postMessage, WebSockets, etc.).

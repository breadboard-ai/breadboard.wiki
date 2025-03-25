Connectors provide an extensibility point for Breadboard. The core idea behind Connectors is to allow integration a variety of external sources and sinks in a way that feels intuitive and consistent with the UX patterns already present in Breadboard (chiclets, assets, tools, etc.)

At a very high level, a connector is a bundle of tools. These tools are bundled around a particular integration. For example, a Github Connector might contain multiple tools that allow an LLM to operate on a Github repository. In this way, connectors are spiritually similar to the [set of tools](https://spec.modelcontextprotocol.io/specification/2024-11-05/server/tools/), exposed by an MCP server.

Some of these tools are assigned a special meaning.

For example, unlike in MCP, there's one tool that is designated as the initializer, and its purpose is to do the necessary work of creating a new instance of a connector.

Practically, a Connector is a BGL file with multiple [exports](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L625) that meets these requirements:

- it must have a `connector` tag in its [metadata](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L607)
- it must have at least one export
- one of its exports must have a `connector-initialize` tag. This export will be called the **initializer** export.
- it may have exactly one export with the `connector-asset` tag. If more exports have the same tag, they will be ignored. This export will be called the **asset** export.
- the asset export must have two input ports: `instruction: LLMContent` and `context: LLMContext[]` and one `context: LLMContent[]` output port.
- it may have exactly one export with the `connector-save` tag. If more exports have the same tag, they will be ignored. This export will be called the **save** export.
- the save export must have `context: LLMContent[]` input port and `context: LLMContent[]` output port, passing through the saved data. 

When a BGL file has the "published" tag in its metadata, this tells Breadboard that this file is a published connector and it is ready to be used. 

## Creating a connector instance

Similar to type/instance distinction in programming, each connector represents a type of connection. To make an instance of a connector, the user goes to the asset organizer and selects "Add Connector", then picks from the list of published connectors. The connector may optionally present UI to help with initialization. When the user submits the form, the initialization process begins (some UX affordance). Once initialized, the connector instance shows up in the asset organizer. Just like with other assets, the user can rename or delete it.

### Implementation details

At the start of initialization, Breadboard calls the describer for the connector's initializer export and uses it create the UI to configure the connector. For instance, the describer might request the user or project name for the Github connector.

Once the user submits the configuration, Breadboard invokes the connector's initializer. Here, the initializer can do some additional work that might be necessary to establish an instance. For example, the Semantic Retriever connector might create a new corpus. 

Then, Breadboard stores the value that was returned by the initializer as an asset in `/assets/connectors/[instance id]` in Breadboard File System. The asset contains two values:

- `type`, which is the URL to the connector BGL
- `configuration`, which is JSON of the configuration.


## Using a connector with the "@" menu.

When the user opens the "@" menu, they will see connector instances in these forms:

- if the connector has the **asset** export, the connector will show up as an asset and can be added as an asset
- all other exports will show up as a single _tool bundle_.

When added as an asset, the connector will behave as if it is a regular asset: reading from it will be transparent as if it's a PDF document or text.

When added as tools, the connector exports will behave as the typical Breadboard tools: export arguments will be used to create function call declarations and these functions will be invoked when the LLM decides to do so.

### Implementation details sketch

The process of turning a reference to an asset connector into an asset is called **materialization**. Materialization happens in the A2 framework.

When connector is added as asset, the chiclet is of type `asset`, and the `path` points to the `/assets/connectors/*` path. This allows the A2 framework to detect connector assets and process them differently.

The A2 framework reads the file at the path, which should contain the URL to the connector. It then
- invokes the describer for the connector
- finds the asset export.
- invokes the asset export, passing `instruction` and `context`, reads the result, and makes the substitution.

Passing `instruction` and `context` allows "contextual assets": we can let the asset export adjust what it returns based on them. For instance, it could make an additional LLM call inside of the tool to generate a search query for Google Drive connector, so that it returns back not the entire folder contents, but only entries that match the query.







## Using connector in "Save Outputs" step

In "Save Outputs" step, the usage pattern is similar, but instead of assets and tools, only the connectors that have **save** exports show up. By selecting one or more connectors, the user specifies where to save the incoming context.

## Relevant Concepts

### Tool Bundle
A **tool bundle** looks like a single item in "@" menu, but when inserted, it will automatically expand as multiple tools. For example, I may have "GMail tools" bundle in the "@" menu. When I select it, multiple tools will be added: "read 10 emails", "send email", etc. 


### "Save Outputs" step

A step that has a single configuration port that allows opening the "@" menu that is limited to only save exports and other node outputs. The key difference with "Combine Outputs" is that the UI only allows adding chiclets, and not other text.


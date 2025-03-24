Connectors provide an extensibility point for Breadboard. The core idea behind Connectors is to allow integration a variety of external sources and sinks in a way that feels intuitive and consistent with the UX patterns already present in Breadboard (chiclets, assets, tools, etc.)

At a very high level, a connector is a bundle of tools. These tools are bundled around a particular integration. For example, a Github Connector might contain multiple tools that allow an LLM to operate on a Github repository. In this way, connectors are spiritually similar to the [set of tools](https://spec.modelcontextprotocol.io/specification/2024-11-05/server/tools/), exposed by an MCP server.

Some of these tools are assigned a special meaning.

For example, unlike in MCP, there's one tool that is designated as the initializer, and its purpose is to do the necessary work of creating a new instance of a connector.

Practically, a Connector is a BGL file with multiple [exports](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L625) that meets these requirements:

- it must have a `connector` tag in its [metadata](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L607)
- it must have at least one export
- one of its exports must have a `connector-initialize` tag in its metadata. This export is the initializer for the connector.





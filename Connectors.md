Connectors provide an extensibility point for Breadboard. At a very high level, a connector is a bundle of tools. This bundle is grouped by some broader purpose. For example, a Github Connector might contain multiple tools that allow an LLM to operate on a Github repository. Connectors are spiritually similar to the [set of tools](https://spec.modelcontextprotocol.io/specification/2024-11-05/server/tools/), exposed by an MCP server.

A Connector is a BGL file with multiple [exports](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L625) that meets these requirements:

- it must have a `connector` tag in its [metadata](https://github.com/breadboard-ai/breadboard/blob/27f10bad27434f67e5172e8952596972aa4ceba9/packages/types/src/graph-descriptor.ts#L607)
- it must have at least one export
- one of its exports must have a `connector-initialize` tag in its metadata.



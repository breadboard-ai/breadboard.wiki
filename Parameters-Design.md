New type of a template part: `param`. The `path` value is the name of the parameter. The `title` is a friendly title.

```
{{"type":"param","path":"city","title":"City"}}
```

When entering using "@" menu, just type the name until it's unique (or pick existing param from the list) and then hit enter. A chiclet with a question mark (or something like that) will be inserted -- a new parameter.

Insert an extra step just before calling `runGraph` when starting a new run/invoke. During this step:

- Scan the `GraphDescriptor`, find all `param` templates
- Compare the current values in `inputs` with names of each param
- For those that are missing, ask the user (or fail/presume empty, if not interactive)
- Populate `/env/parameters` and `inputs` with the provided values

When parsing templates in A2:
- For each `param`, read the corresponding id in `/env/parameters`

Optional supplemental type information in `GraphDescriptor.metadata.parameters`. This is not a declaration of params,
but rather a way to provide supplemental type information. By default, each param has a title and the default type is `LLMContent[0].parts[0].text`. The `GraphDescriptor.metadata.parameters` provides a way to change those defaults.
It does not specify which parameters are used, so it can safely go out of sync.

The UI can read this metadata and create a better parameter entry experience. 

## Graph-Local design

The design above is global: all params are global to all subgraphs and nested-run graphs. To make it graph-local:

Modify the describer machinery:

- Unless custom describer exists, scan `GraphDescriptor` for params (just like before `runGraphs`). Compute a Schema based on them. If no params, fall back to current static analysis describer logic.





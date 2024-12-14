This is a proposal to implement interface-like functionality in Breadboard.

The motivating used case:

- A component exposed a `behaviors: ["board"]` port, intended for plugging in a "model board".
- The "model board" must conform to a particular type of interface, which includes **both** input/output schema and potentially an exchange protocol
  - An example of exchange protocol: a board accepts two kinds of requests. One to get information about models and generate content. This can't be easily/succinctly expressed by JSON schema
- How do we know at design time whether or not any given board is a "model board"?
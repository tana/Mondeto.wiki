# Protocol
Defined in [Assets/Scripts/Core/Protocol.cs](../blob/master/Assets/Scripts/Core/Protocol.cs).

Sequence diagrams in this page were created using [SequenceDiagram.org](https://sequencediagram.org/).

## Connection establishment sequence
[![](https://github.com/tana/Mondeto/wiki/imgs/connection_establishment.png)](https://sequencediagram.org/index.html#initialData=A4QwTgLglgxloDsIAIYBsoFMkChSVnhCWQGdMwA3CnHcqigWgD50skAuZAOQHsATTAEl+AWUylSIAOaYAOggAUAFUxo0yBAMzIhAEWQhJUaQkz9kEXpYAWOttggBKWvWpgWDzsgDyAIwArTBgIAGEwTBAIc3FJGXklAGVsC15A4IhSQzQIkH4AT2RMAA8oUmgEaWReBFsdNwoXRzB80lA4SuQABgA6AEY6CndPDEcufyCQ8MjosQkpWUGGD1ZR7wmM6aiY+fil4dX2CHH0qdzZ2IXMIA)

Note: Actual number of `ObjectCreatedMessage` depends on number of objects.
`ObjectCreatedMessage` is processed in a normal process rather than initialization.
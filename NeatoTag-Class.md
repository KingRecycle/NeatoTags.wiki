## Neato Tag
NeatoTag class is a ScriptableObject that represents a tag. You create tags by creating new assets of the NeatoTag ScriptableObject.  
By default includes two properties, Color and Comment, to differentiate tags if needed.

### Properties
 - Color **Color** {get ,set}
 - string **Comment** {get, set}

## Examples
```csharp
public NeatoTag myTag;

Debug.Log( myTag.Color )
Debug.Log( myTag.Comment )
```

>[!WARNING]
>You can add to NeatoTag class if needed but Color and Comment are required as other classes and functions expect them to be there.

## Neato Tags Extension Methods
Provides extension methods for GameObjects to more easily call query functions, as long as the GameObject has a Tagger component.

#### Functions

- static bool **HasTagger**(GameObject gameObject)
    
    - _Returns true if the given GameObject has a Tagger component._
    
    ```csharp
    if (gameObject.HasTagger()) {
        Debug.Log("GameObject has a Tagger");
    }
    ```
    
- static bool **TryCreateTag**(GameObject gameObject, string newTagName)
    
    - _Attempts to create a new tag for the GameObject's Tagger component and returns true if successful._
    
    ```csharp
    if (gameObject.TryCreateTag("Enemy")) {
        Debug.Log("Tag created successfully");
    }
    ```
    
- static void **AddTag**(GameObject gameObject, NeatoTag tag)
    
    - _Adds a tag to the specified GameObject's Tagger component._
    
    ```csharp
    gameObject.AddTag(myTag);
    ```
    
- static void **AddTags**(GameObject gameObject, params NeatoTag[] tags)
    
    - _Adds multiple tags to the specified GameObject's Tagger component._
    
    ```csharp
    gameObject.AddTags(tag1, tag2);
    ```
    
- static void **RemoveTag**(GameObject gameObject, NeatoTag tag)
    
    - _Removes a specific tag from the GameObject's Tagger component._
    
    ```csharp
    gameObject.RemoveTag(myTag);
    ```
    
- static void **RemoveTag**(GameObject gameObject, string tagName)
    
    - _Removes a tag from the GameObject's Tagger component by name._
    
    ```csharp
    gameObject.RemoveTag("Enemy");
    ```
    
- static bool **HasTag**(GameObject gameObject, NeatoTag tag)
    
    - _Returns true if the GameObject's Tagger component has the specified tag._
    
    ```csharp
    if (gameObject.HasTag(myTag)) {
        Debug.Log("GameObject has the tag");
    }
    ```
    
- static bool **HasTag**(GameObject gameObject, string tagName)
    
    - _Returns true if the GameObject's Tagger component has a tag matching the given name._
    
    ```csharp
    if (gameObject.HasTag("Enemy")) {
        Debug.Log("GameObject has the tag");
    }
    ```
## Tagger
The "bread and butter" of Neato Tags. It is a monobehaviour component that you attach to a gameobject you want to have tags. 
- Stores and tracks a gameobjects tags.
- Provides methods for querying the gameobject's tags.
- Includes static variables for tracking tagged gameobjects.

>[!TIP]
>You do not need to GetComponent\<Tagger\> to get access to these functions. You can use the extension methods for GameObjects to bypass this.
>Check out [NeatoTagExtensions.cs](https://github.com/KingRecycle/NeatoTags/wiki/NeatoTagExtensions-Class)

### Properties
- List\<NeatoTag\> **GetTags** {get, set}
	- _Returns a list of all NeatoTags on this Tagger component's GameObject._

## Public Functions

- static bool **HasTagger**(GameObject gameObject)
    
    - _Returns true if the GameObject has a Tagger component._
    
    ```csharp
    bool result = Tagger.HasTagger(myGameObject);
    ```
    
- static bool **TryGetTagger**(GameObject gameObject, out Tagger tagger)
    
    - _Attempts to retrieve the Tagger component from a GameObject and returns true if found._
    
    ```csharp
    if (Tagger.TryGetTagger(myGameObject, out Tagger tagger)) {
        Debug.Log("Tagger found");
    }
    ```
    
- bool **HasTag**(NeatoTag neatoTag)
    
    - _Returns true if the GameObject's Tagger component contains the specified tag._
    
    ```csharp
    if (myTagger.HasTag(myTag)) {
        Debug.Log("Tag exists");
    }
    ```
    
- bool **HasTag**(string neatoTag)
    
    - _Returns true if the GameObject's Tagger component contains a tag with the given name._
    
    ```csharp
    if (myTagger.HasTag("Enemy")) {
        Debug.Log("Tag exists");
    }
    ```
    
- bool **AnyTagsMatch**(IEnumerable tagList)
    
    - _Returns true if any tags in the provided list match the GameObject’s tags._
    
    ```csharp
    if (myTagger.AnyTagsMatch(tagList)) {
        Debug.Log("Some tags match");
    }
    ```
    
- bool **AllTagsMatch**(IEnumerable tagList)
    
    - _Returns true if all provided tags match the GameObject’s tags._
    
    ```csharp
    if (myTagger.AllTagsMatch(tagList)) {
        Debug.Log("All tags match");
    }
    ```
    
- bool **NoTagsMatch**(IEnumerable tagList)
    
    - _Returns true if none of the provided tags match the GameObject’s tags._
    
    ```csharp
    if (myTagger.NoTagsMatch(tagList)) {
        Debug.Log("No tags match");
    }
    ```
    
- NeatoTag **CreateTag**(string tagName)
    
    - _Creates and returns a new tag with the given name._
    
    ```csharp
    NeatoTag newTag = Tagger.CreateTag("Enemy");
    ```
    
- bool **TryCreateAndAddTag**(string tagName)
    
    - _Attempts to create and add a tag to the GameObject, returning true if successful._
    
    ```csharp
    if (myTagger.TryCreateAndAddTag("Enemy")) {
        Debug.Log("Tag created and added");
    }
    ```
    
- void **AddTag**(NeatoTag neatoTag)
    
    - _Adds a tag to the GameObject's Tagger component._
    
    ```csharp
    myTagger.AddTag(myTag);
    ```
    
- void **RemoveTag**(NeatoTag neatoTag)
    
    - _Removes the specified tag from the GameObject's Tagger component._
    
    ```csharp
    myTagger.RemoveTag(myTag);
    ```
    
- void **RemoveAllTags**()
    
    - _Removes all tags from the GameObject's Tagger component._
    
    ```csharp
    myTagger.RemoveAllTags();

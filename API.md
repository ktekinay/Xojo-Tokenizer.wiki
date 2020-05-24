## Public API

The API is centered around the `M_Token` module.

### `M_Token`

#### Classes

* **`Token`**
  * **Methods**
    * `Constructor`()
    * `Constructor`(`bytePos` As `Integer`, `value` As `Variant`)
  * **Events**
    * `GetName`() As `String`
    * `GetNextToken`(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `context` As `BeginBlockToken`, `tokens()` As `Token`, `tag` As `Variant`)
  * **Properties**
    * `BytePosition` As `Integer`
    * `Name` As `String`
    * `Value` As `Variant`
* **`BeginBlockToken`** As `Token`
  * **Events**
    * `CorrespondingEndBlockToken`() As `EndBlockToken`
* **`EndBlockToken`** As `Token`
  * **Properties**
    * `Match` As `BeginBlockToken`
* **`IgnoreThisToken`** As `Token`
* **`Interpreter`**
  * **Methods**
    * `Interpret`(`tokens()` As `Token`, `beginBlockIndex` As `Integer`, `tag` As `Variant`)
  * **Events**
    * `Interpret`(`tokens()` As `Token`, `beginBlockIndex` As `Integer`, `tag` As `Variant`)
  * **Properties**
    * `Value` As `Variant`

#### Interfaces

* **`InterpreterInterface`**
  * **Methods**
    * `Interpret`(`tokens()` As `M_Token.Token`, `beginBlockIndex` As `Integer`, `tag` As `Variant`)

#### Exceptions

* **`TokenizerException`**
* **`InvalidTokenException`** As `TokenizerException`

#### Methods

* **`AdvancePastSpacesAndTabs`**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`)
* **`AdvancePastWhiteSpace`**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`)
* **`ExtractNumber`**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`) As `Variant`
* **`NextWord`**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `enc` As `TextEncoding` = Nil) As `String`
* **`Parse`**(`mb` As `MemoryBlock`, ByRef `position` As `Integer`, `startDocumentToken` As `Token`, `tag` As `Variant` = `Nil`, `interpreter` As `InterpreterInterface` = `Nil`) As `Token()`
* **`Parse`**(`mb` As `MemoryBlock`, `startDocumentToken` As `Token`, `tag` As `Variant` = `Nil`, `interpreter` As `InterpreterInterface` = `Nil`) As `Token()`

## Notes

Since a `String` will convert to a `MemoryBlock` automatically, you can supply a `String` as the first parameter to the `Parse` method.

Other than `Parse`, the methods in the `M_Token` module are provided as a convenience.

* The `Advance...` methods will start at the given `bytePos` advance it to the next point that is not a whitespace.
* `ExtractNumber` will attempt to parse an `Integer` or `Double` starting at the given point and will return that number or `Nil` if one cannot be found. Only if it returns a value will it advance `bytePos`.
* `NextWord` will return the string from the given `bytePos` until it reaches the next whitespace. If the given `enc` parameter is `Nil`, it will define the TextEncoding of the result as UTF-8.

None of the methods will overrun the end of the `MemoryBlock`.

`Parse` will fill in the `Token.BytePosition` for you unless you fill it in yourself.

`Name` will use a name you've set in code, or through the `GetName` event, and finally using Introspection.

The `Match` property of the `EndBlockToken` will be filled in with the matching `BeginBlockToken` for you.

The `CorrespondingEndBlockToken` event of `BeginBlockToken` need only be implemented for subclasses that might be supplied as a parameter to `Parse` where you want the `Token()` array to begin with that `BeginBlockToken` and end with its corresponding `EndBlockToken`.
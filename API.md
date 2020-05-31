## Public API

The API is centered around the `M_Token` module.

### `M_Token`

#### Classes

* **[`Token`](#token-class)**
  * **Methods**
    * `Constructor`()
    * `Constructor`(`bytePos` As `Integer`, `value` As `Variant`)
  * **Events**
    * [`GetName`](#tokengetname-event)() As `String`
    * [`GetNextToken`](#tokengetnexttoken-event)(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `context` As `BeginBlockToken`, `tokens()` As `Token`, `tag` As `Variant`)
  * **Properties**
    * [`BytePosition`](#tokenbyteposition-property) As `Integer`
    * [`Name`](#tokenname-property) As `String`
    * [`Value`](#tokenvalue-property) As `Variant`
* **[`BeginBlockToken`](#beginblocktoken-class)** As `Token`
  * **Events**
    * [`CorrespondingEndBlockToken`](#beginblocktokencorrespondingendblocktoken-event)() As `EndBlockToken`
* **[`EndBlockToken`](#endblocktoken-class)** As `Token`
  * **Properties**
    * [`Match`](#endblocktokenmatch-property) As `BeginBlockToken`
* **[`IgnoreThisToken`](#ignorethistoken-class)** As `Token`
* **[`Interpreter`](#interpreter-class)**
  * **Methods**
    * [`Interpret`](#interpreterinterpret-method)(`tokens()` As `Token`, `beginBlockIndex` As `Integer`, `tag` As `Variant`)
  * **Events**
    * [`Interpret`](#interpreterinterpret-event)(`tokens()` As `Token`, `beginBlockIndex` As `Integer`, `tag` As `Variant`)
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

* **[`AdvancePastBytes`](#advancepastbytes-method)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `skipByte` As Byte, ParamArray `skipBytes()` As `Integer`)
* **[`AdvancePastSpacesAndTabs`](#advancepastspacesandtabs-method)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`)
* **[`AdvancePastWhiteSpace`](#advancepastwhitespace-method)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`)
* **[`AdvanceTillBytes`](#advancetillbytes-method)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `tillByte` As Byte, ParamArray `tillBytes()` As `Integer`)
* **[`AdvanceToNextLine`](#advancetonextline-method)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`)
* **[`ExtractNumber`](#extractnumber-function)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`) As `Variant`
* **[`NextLine`](#nextline-function)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `enc` As `TextEncoding` = Nil) As `String`
* **[`NextWord`](#nextword-function)**(`mb` As `MemoryBlock`, `p` As `Ptr`, ByRef `bytePos` As `Integer`, `enc` As `TextEncoding` = Nil) As `String`
* **[`Parse`](#parse-method)**(`mb` As `MemoryBlock`, \[ByRef `position` As `Integer`, \]`startDocumentToken` As `Token`, `tag` As `Variant` = `Nil`, `interpreter` As `InterpreterInterface` = `Nil`) As `Token()`

## Notes

Since a `String` will convert to a `MemoryBlock` automatically, you can supply a `String` as the first parameter to the `Parse` method.

Other than `Parse`, the methods in the `M_Token` module are provided as a convenience.

* The `Advance...` methods will start at the given `bytePos` advance it to the next point that is not a match. They assume single-byte or UTF-8 encoding.
* `ExtractNumber` will attempt to parse an `Integer` or `Double` starting at the given point and will return that number or `Nil` if one cannot be found. Only if it returns a value will it advance `bytePos`. It is more forgiving than the Xojo native methods like `ToDouble`.
* `NextWord` will return the string from the given `bytePos` until it reaches the next whitespace. If the given `enc` parameter is `Nil`, it will define the TextEncoding of the result as UTF-8.
* `NextLine` will return the string from the given `bytePos` until it reaches the next EOL and leave `bytePos` pointing at that end-of-line. If the given `enc` parameter is `Nil`, it will define the TextEncoding of the result as UTF-8.

None of the methods will overrun the end of the `MemoryBlock`.

`Parse` will fill in the `Token.BytePosition` for you unless you fill it in yourself.

`Name` will use a name you've set in code, or through the `GetName` event, and finally using Introspection.

The `Match` property of the `EndBlockToken` will be filled in with the matching `BeginBlockToken` for you.

The `CorrespondingEndBlockToken` event of `BeginBlockToken` need only be implemented for subclasses that might be supplied as a parameter to `Parse` where you want the `Token()` array to begin with that `BeginBlockToken` and end with its corresponding `EndBlockToken`.

## Details

### `Token` Class

Create a new instance of this class in the [`GetNextToken` event](#token.getnexttoken-event) to represent a token in the your string.

### `Token.GetName` Event

There are times when you might want to represent a token by name, and this is one way to do that. Implement this event to assign that name to the [`Name` property](#token.name-property).

This event will only be raised once per instance.

This event is optional.

### `Token.GetNextToken` Event

This is where you make the magic happens. Every one of your `Token` subclasses should implement this event.

In it, look at the string, as represented by the given `MemoryBlock`, starting at the given `bytePos` to determine what the _next_ `Token` is. Once it determines that, it will advance `bytePos` past that part of the string and return a new `Token` subclass.

For example, say you are parsing the JSON "[1,2]". The initial `Token` subclass will attempt to identify the type of JSON this is, an object or array, so it will look at the first character. The code might look something like this:

```Xojo
if p.Byte( bytePos ) = kSquareBracket then
  bytePos = bytePos + 1
  return new ArrayToken
elseif p.Byte( bytePos ) = kCurlyBrace then
  bytePos = bytePos + 1
  return new ObjectToken
end if
```

If it can't find a match, it will return `Nil` and `Parse` will raise an Exception. In this example, it will return an `ArrayToken` whose `GetNextToken` event will look for either the a curly brace (a new object), a square bracket (a new array), or some value.

Since every `Token` "knows" what may logically come next, you can easily compartmentalize your code.

### `Token.BytePosition` Property

Once a `Token` has been identified, the `BytePosition` property will record the zero-based byte position where it started. You can fill this in yourself in the `GetNextToken` event, or let the `Parse` method do it for you.

### `Token.Name` Property

The human-readable name of the `Token`.

`Name` can be assigned in one of three ways:

1. Implement the `GetName` event.
1. Set the `Name` directly in code.
1. If neither of those has been done, it will automatically assign the name through Introspection, leaving off `Token` if it appears in the subclass name. For example, subclass "Sequence" will return the name "Sequence", and "SeqToken" will return "Seq".

### `Token.Value` Property

The assigned value of the `Token`. You must assign this in the `GetNextToken` event if needed.

### `BeginBlockToken` Class

Return this when starting some block in the series of tokens. For example, this might indicate the start of an array or object, or perhaps a block of code.

Should be matched by some `EndBlockToken`.

### `BeginBlockToken.CorrespondingEndBlockToken` Event

Return a new instance of the `EndBlockToken` that corresponds to this `BeginBlockToken`.

This is only required if you supply a `BeginBlockToken` as the initial `Token` to the `Parse` method, and only if you want that instance to be automatically appended to the `Token` array.

For example, if tokenizing an equation, you might supply some `BeginEquationToken` to the `Parse` method. By implementing this event to return a new instance of `EndEquationToken`, the array will start with that `BeginEquationToken` and end with `EndEquationToken`.

This can be important since a given [`Interpreter`](#interpreter-class) will be called whenever an `EndBlockToken` is encountered.

### `EndBlockToken` Class

Return this when ending some block in the series of tokens. Should match some `BeginBlockToken` subclass.

### `EndBlockToken.Match` Property

Will hold the matching `BeginBlockToken` in the series of tokens.

### `IgnoreThisToken` Class

Subclass this to represent necessary elements in your string that do not have to appear in the `Token` array.

For example, when parsing JSON, you might have a `ValueToken` that can be followed by, among other things, a comma. The `CommaToken.GetNextToken` event will be called so it can determine the next `Token` in the string, but it will not be added to the `Token` array.

### `Interpreter` Class

A class that will convert the `Token` array into something else. For example, a calculator would convert the tokens into a value.

### `Interpreter.Interpret` Method

Will raise the `Interpret` event.

### `Interpreter.Interpret` Event

Implement this event to interpret and manipulate the `Tokens()` array. If you supply your `Interpreter` to the `Parse` method, this will be called every time an `EndBlockToken` is encountered, and again at the end of the string.

The `beginBlockIndex` will be -1 at the end of the string, and will otherwise indicate the array index of the corresponding `BeginBlockToken`. In that case, the last `Token` in the array will be the `EndBlockToken` that triggered the event.

At times it makes sense for the `Interpreter` to consolidate the `Token` array. For example, in an equation, you can calculate values as you go and replace a group with that value. Feel free to do that, but __do not remove items prior to `beginBlockIndex`__. Bad things will happen.

### `AdvancePastBytes` Method

A convenience method to advance `bytePos` past the specified bytes.

### `AdvancePastSpacesAndTabs` Method

A convenience method that will advance `bytePos` to the next byte that is neither a space or a tab. Note: that may be the starting `bytePos`.

### `AdvancePastWhiteSpace` Method

A convenience method that will advance `bytePos` to the next byte that is not a space, tab, linefeed, or return. Note: that may be the starting `bytePos`.

### `AdvanceTillBytes` Method

A convenience method to advance `bytePos` until one of the specified bytes.

### `AdvanceToNextLine` Method

A convenience method that will advance `bytePos` past the EOL character to the next byte that is not an EOL.

Note: If there are multiple newlines in a row, this will advance past all of them.

### `ExtractNumber` Function

A convenience method that will extract a number at the given `bytePos`. That number may be a positive or negative integer or double, or may be scientific notation.

If no number can be extracted, it will return `Nil`.

The `bytePos` will be advanced beyond the number.

### `NextLine` Function

A convenience method that will extract the line and leave `bytePos` pointing at the next end-of-line character.

Each time it is called, it will automatically advance past end-of-line characters so it can be called in sequence.

If the `enc` parameter is `Nil`, the result will be UTF-8 encoded.

### `NextWord` Function

A convenience method that will extract the next group of bytes before any whitespace as a string.

Each time it is called, it will automatically advance past whitespace so it can be called in sequence.

If the `enc` parameter is `Nil`, the result will be UTF-8 encoded.

### `Parse` Method

Call this to convert your string into an array of `Token`.

You must supply the `startDocumentToken` parameter as a starting point. That will be consulted to determine the next `Token` in the series. If it is a [`BeginBlockToken`](#beginblocktoken-class), the `Token` array will start with it too, and the [`CorrespondingEndBlockToken`](#beginblocktoken.correspondingendblocktoken-event) will end the array.

You may supply a `tag` to adjust or record the behavior of your [`GetNextToken`](#token.getnexttoken-event) events or the `Interpreter`, if any. This can be anything, or it can be created on the fly within the [`GetNextToken`](#token.getnexttoken-event) events or the `Interpreter`.

You may supply an [`Interpreter`](#interpreter-class) subclass to interpret or consolidate the `Token` array as it goes.

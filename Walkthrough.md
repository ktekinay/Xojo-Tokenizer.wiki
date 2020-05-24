Let's walk through one of these examples, the Calculator.

**NOTE**: *The code below is similar to the example code in the included project, but not the same. You will not be able to copy-and-paste this without modifications to that project.*

We start by defining the allowable tokens: 

* Operators `*`, `/`, `+`, and `-`.
* Numbers. 
* Groups using `(` and `)`.

Next we outline the rules of how the equation string may be laid out:

* Whitespace is irrelevant.
* The start of the string is a group that encompasses the entire equation.
* At the start of the string, or after a `(`, may come another `(` or a number.
* After a number may come an operator or `)` to close the group.
* After an operator may come a number or `(` to start another group.
* After a `)` may come another `)` or an operator.
* Numbers may be positive or negative integers, doubles, or scientific notation.

Some example equations:

* 1 + 2
* 4*5. - 9
* ( 9 - 4)*2.0
* ( (8-4) +2 ) / 5.0
* -1.56e45 / 2.86e10

We also define how we will handle the equation string:

1. Strings will be UTF-8-encoded and trimmed.
1. The current position will always point to the next byte that is not whitespace.

With these in mind we define our `Token` subclasses:

```Xojo
NumberToken As M_Token.Token
OperatorToken As M_Token.Token
GroupToken As M_Token.BeginBlockToken
GroupEndToken As M_Token.EndBlockToken
```

Implement the `GetNextToken` event for each token. This is where the subclass will examine the byte at the current position and determine the _next_ `Token` that represents it (or them). For example, the `NumberToken` will see if the next byte is `)` and return a `GroupEndToken`, one of the operators and return an `OperatorToken` with its `Value` set to the operator, or neither and return `Nil`. If it does return a `Token`, it will first call `M_Token.AdvancePastWhiteSpace` to leave the `bytePos` at the next available byte that might start a new token.

That's it. We are now ready to call `M_Token.Parse` on an equation like this:

```Xojo
var tokens() as M_Token.Token = M_Token.Parse( equation, new GroupToken )
```

**Note**: *`new GroupToken` defines the starting point of the process since equation is considered one large group. In other situations, you may define a special `Token` to represent the start of your string, and that maybe a `BeginBlockToken` subclass that will start your ultimate `Token` array, or something else that will not be included in the `Token` array.*

`Parse` will return an array of your `Token` subclasses that you may use to convert to a number. The easiest way to do that is to define an interpreter subclass of `M_Token.Interpreter`. The role of the interpreter is to... well, interpret the `Token` array and ultimately convert that to a value (or whatever else is appropriate in other situations).

With an interpreter, the call would look like this:

```Xojo
var interpreter as new CalcInterpreter
call M_Token.Parse (equation, new GroupToken, nil, interpreter )
var result as double = interpreter.Value
```

### About Interpreter

The interpreter will be called on every `EndGroupToken` and again at the end of the process. At each stage, it will evaluate the group, then replace those tokens with a single value.

For example, given the equation "(4+5)*2", the interpreter will be called at the end of the group "(4+5)" with these tokens: `GroupToken`, `NumberToken` (=4), `OperatorToken` (=+), `NumberToken` (=5), and `GroupEndToken`. It will confirm that the series meets this pattern and combine those tokens into a single `NumberToken` with a value of 9, leaving the `Token` array with a single token, `NumberToken`.

The interpreter will be called again at the end of the equation. Since the initial token given to `Parse` was `new GroupToken`, the initial `GroupToken` starts the array, and since we implemented the `CorrespondingEndToken` event with `return new GroupEndToken`, the array will end with `GroupEndToken`, so the array now looks like: `GroupToken`, `NumberToken` (=9), `OperatorToken` (=*), `NumberToken` (=2), and `GroupEndToken`. The interpreter evaluates that to 18 and replaces all those tokens with a single `NumberToken`.

Finally, the interpreter is called at the end of the equation with its `beginBlockIndex` set to -1. At this point, since groups were evaluated and consolidated along the way, all it needs to do is confirm that the array is just a single `NumberToken` and record its value. Anything else would mean an error and it would raise an Exception.

### Handling Errors

If the equation is invalid, the tokenizer or interpreter will raise an exception, and you should be prepared for that:

```Xojo
try
  var interpreter as new CalcInterpreter
  call M_Token.Parse( equation, new GroupToken, nil, interpreter )
  var result as double = interpreter.Value

catch err as M_Token.TokenizerException
  MessageBox "Bad equation!"
end try
```
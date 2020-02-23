Welcome to the crocs docs!

This wiki describes the features and the benefits of using crocs.

# Introduction

## Joining Patterns

## Wildcard

The regex's wildcard character in crocs it becomes a class. It can be used to product patterns
with other existing classes.

~~~python
from crocs.regex import Join, X

e = Join('a', X(), 'b')
e.test()
e.hits()
~~~

That produces:

~~~
Regex: a.b
Input: a.b
Group dict: {}
Group 0: a.b
Groups: ()
Match with:
 a9b alb a|b aVb apb aqb arb aAb a[b a;b
~~~

## Include/Sequence

Regex's sequences are mapped to the Seq class. Such a class receives two arguments
which are used to delim the start and end of the desired sequence.

~~~python
from crocs.regex import Join, Include, Seq

e = Join('x', Include(Seq('0', '9')))
e.test()
e.hits()

~~~

That would give you:

~~~
Regex: x[0-9]
Input: x8
Group dict: {}
Group 0: x8
Groups: ()
Match with:
 x8 x4 x6 x1 x0 x0 x2 x7 x4 x2
~~~

In order to better elucidate:

~~~python
from crocs.regex import Include, Seq

e = Include(Seq('a', 'z'))
e.test()
e.hits()
~~~

Which would output:

~~~
Regex: [a-z]
Input: t
Group dict: {}
Group 0: t
Groups: ()
>>> e.hits()
Match with:
 v o g q v p t x l f
~~~

## Repeat

## Group

## Named Group

## Group Reference

## Named Group Reference

## Consume Next

### Positive Lookbehind

### Negative Lookbehind

## Consume Back

### Positive Lookahead

### Negative Lookahead


# Lex

## Tokens

## Token Extractors

## Basic Example

## Discarded Tokens

## Eof Handling

## Lexical Errors 

## Positional Tracking

## Lexical Conditions

## Debugging

# Parser

## Yacc Class

## Basic Example

## Structs x Rules

## Rules x Structs

## Structs x Structs

Nested structs

## Rules x Rules

Nested rules

## Rule Handles

## Character Literals

## Ambiguous Grammars

## Positional Tracking

## Empty Structs

## Top-down Parsing

## Bottom-up Parseing

## Debugging

# Roll Lang

## Help

* [Quick Guide](https://github.com/jacobguenther/roll_lang/wiki/Home/#quick-guide)
* [Advanced Features](https://github.com/jacobguenther/roll_lang/wiki/Home/#advanced-features)
* [Formal Grammer(EBNF)](https://github.com/jacobguenther/roll_lang/wiki/Home/#formal-grammerebnf)

## Quick Guide

* [Rolling](https://github.com/jacobguenther/roll_lang/wiki/Home/#rolling)
* [Dice](https://github.com/jacobguenther/roll_lang/wiki/Home/#dice)
* [Math Operations](https://github.com/jacobguenther/roll_lang/wiki/Home/#math-operations)
* [Builtin Functions](https://github.com/jacobguenther/roll_lang/wiki/Home/#builtin-functions)
* [Comments](https://github.com/jacobguenther/roll_lang/wiki/Home/#comments)

### Rolling

    /r [roll goes here]
    /r [roll goes here] \
    /roll [roll goes here]
    /roll [roll goes here] \

Rolls start with a **/r** or **/roll** and end with an optional **\\**. Text can be placed before or after a roll which can be useful to give the roll context. The optional backslash is used to denote the end of the roll. This is useful if you want to include text after your roll that could be interpreted as part of it.

For example:

    Rolling my attack /r d20 + 3 +3 is my str modifier

This would print the result of the 20 sided dice roll plus 6.

    Rolling my attack (8) + 3 + 3 = 14 is my str modifier

So to exclude the second + 3 we use a backslash like so

    Rolling my attack /r d20 + 3 \ +3 is my str modifier


### Dice

    dN
    XdN

    Where
        X is the number of dice and
        N is the number of sides
    X and N must be integers

Roll Lang supports dice with at least 1 side. When you use the **XdN** format the dice are summed.

To roll a 20 sided dice enter

    /r d20

To roll four six sided dice and add them together enter

    /r 4d6

    (2+1+5+4) = 12

### Math Operations

    + Addition
    - Subtraction
    * Multiplication
    / Division
    ^ or ** Power
    - Unary Minus
    () Parentheses

### Builtin Functions

    floor( [expression] )
    ceil( [expression] )
    round( [expression] )
    abs( [expression] )

**floor**, **ceil**, and **round** convert decimal numbers to integers by rounding down, up, or to the closest integer respectively.

**abs** stands for absolute value.

### Comments

    [comment goes here]

You can add comments inside your roll by surrounding your comment with braces. This can be useful for labelling parts of your roll.

    I deal /r d6[spear] + 3[str mod] + 4[prof bonus] \ damage

    I deal (4)[spear] + 3[str mod] + 4[prof bonus] = 11 damage

Comments can be combined with inline rolls like so

    I deal /r d6[spear] + [[ 3[str mod] + 4[prof bonus] ]][modifiers] \ damage

    I deal (4)[spear] + (7)[modifiers] = 11 damage

## Advanced Features

* [Inline Rolls](https://github.com/jacobguenther/roll_lang/wiki/Home/#inline-rolls)
* [Tooltips](https://github.com/jacobguenther/roll_lang/wiki/Home/#inline-rolls)
* [Computed Dice](https://github.com/jacobguenther/roll_lang/wiki/Home/#computed-dice)
* [Roll Queries](https://github.com/jacobguenther/roll_lang/wiki/Home/#roll-queries)
* [Roll Modifiers](https://github.com/jacobguenther/roll_lang/wiki/Home/#roll-modifiers)
* [Macros](https://github.com/jacobguenther/roll_lang/wiki/Home/#macros)

### Inline Rolls

    [[ [roll goes here] ]]

Inline rolls can be used on their own or embedded in a larger roll. They will only display their final result.
Inline rolls can be useful if you want to group all of your modifiers together.

    Rolling my attack /r d20 + [[ 3 + 4]]

This would display

    Rolling my attack (12) + (7) = 19

### Tooltips

TODO

### Computed Dice

    ( [expression] )dN
    ( [expression] )d( [expression] )
                    d( [expression] )
                   Xd( [expression] )

### Roll Queries

TODO

### Roll Modifiers

* [Rerolls](https://github.com/jacobguenther/roll_lang/wiki/Home/#rerolls)
* [Drop/Keep](https://github.com/jacobguenther/roll_lang/wiki/Home/#dropkeep)
* [Success/Fail Rolls](https://github.com/jacobguenther/roll_lang/wiki/Home/#successfail-rolls)
* [Exploding Dice](https://github.com/jacobguenther/roll_lang/wiki/Home/#exploding-dice)
* [Penetrating Dice](https://github.com/jacobguenther/roll_lang/wiki/Home/#penetrating-dice)
* [Compounding Dice](https://github.com/jacobguenther/roll_lang/wiki/Home/#compounding-dice)

#### Rerolls

TODO

#### Drop/Keep

TODO

#### Success/Fail Rolls

NOT IMPLEMENTED YET

#### Exploding Dice

TODO

#### Penetrating Dice

TODO

#### Compounding Exploding Dice

TODO

### Macros

TODO


# Formal Grammer(EBNF)

    <roll> ::=
          <explicit_roll>
        | <inline_roll>

    <explicit_roll> ::=
          ("/roll" | "/r") <expression> ["\"]

    <inline_roll> ::=
          "[[" <expression> "]]"

    <expression> ::=
          <expression> ("+" | "-") <mul_div>
        | <mul_div>

    <mul_div> ::=
          <mul_div> ("*" | "/") <power>
        | <power>

    <power> ::=
          <unary> ("**" | "^") <power>
        | <unary>

    <unary> ::=
          [<inline_comment>] "-" <unary>
        | [<inline_comment>] <atom> [<inline_comment>]

    <atom> ::=
          <function>
        | [<tooltip>] <dice>
        | <dice> [<tooltip>]
        | [<tooltip>] <number>
        | <number> [<tooltip>]
        | <roll_query>
        | "(" <expression> ")"

    <function> ::=
         <function_name> "(" <expression> ")"

    <function_name> ::=
          "abs"
        | "ceil"
        | "floor"
        | "round"

    <number> ::=
          <integer>
        | <float>

    <integer> ::=
          {"0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"}-

    <float> ::=
          <integer> "." <integer>

    <roll_query> ::=
          "?{" <any> ["|" <expression>] "}"

    <inline_comment> ::=
          "[" <any>+ "]"

    <tooltip> ::=
          "[?" <any>+ "]"

    <dice> ::=
          (<normal> | <fate> | <computed>) [<modifiers>]

    NOTE: <modifiers> is incomplete

    <modifiers> ::=
          [<exploding> | <compounding>]
        | [(<high> [<low>] | <low> [<high>])]
        | [<critical>]
        | [<successes>]

    <normal> ::=
          [<integer> | <roll_query>] "d" (<integer> | <roll_query>)

    <fate> ::=
          [<integer> | <roll_query>] "dF"

    <computed> ::=
          "(" <expression> ")" "d" "(" <expression> ")"
        | "(" <expression> ")" "d" (<integer> | <roll_query>)
        | [(<integer> | <roll_query>)] "d" "(" <expression> ")"

    <exploding> ::=
          "!" [<integer> | <roll_query>]
        | "!" <comparison_operator> (<integer> | <roll_query>)

    <compounding> ::=
          "!!" [(<integer> | <roll_query>)]
        | "!!" <comparison_operator> (<integer> | <roll_query>)]

    <high> ::=
          ("dh" | "k" | "kh") (<integer> | <roll_query>)

    <low> ::=
          ("d" | "dl" | "kl") (<integer> | <roll_query>)

    <reroll> ::=
          "r" (<integer> | <roll_query>) [reroll]
        | "r" <comparison_operator> (<integer> | <roll_query>) [reroll]

    <successes> ::=
          {<comparison_operator> (<integer> | <roll_query>)}-

    <critical> ::=
          {("cs" | "cf") [<comparison_operator>] (<integer> | <roll_query>)}-

    <comparison_operator> ::=
          "="
        | "<"
        | "<="
        | ">"
        | ">="

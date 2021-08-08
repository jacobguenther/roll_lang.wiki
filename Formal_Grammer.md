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
        | "round_half_down"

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
          [(<exploding> | <penetrating> | <compounding>)]
        | [<reroll>]
        | [(<drop_high> | <drop_low> | <keep_low> | <keep_high>)]
        | [<critical>]
        | [<successes>]
        | [<sort>]

    <normal> ::=
          [<integer> | <roll_query>] "d" (<integer> | <roll_query>)

    <fate> ::=
          [<integer> | <roll_query>] "dF"

    <computed> ::=
          "(" <expression> ")" "d" "(" <expression> ")"
        | "(" <expression> ")" "d" (<integer> | <roll_query>)
        | [(<integer> | <roll_query>)] "d" "(" <expression> ")"

    <exploding> ::=
          "!" [(<integer> | <roll_query>)] [<exploding>]
        | "!" <comparison_operator> (<integer> | <roll_query>) [<exploding>]

    <penetrating> ::=
          "!p" [(<integer> | <roll_query>)] [<penetrating>]
        | "!p" <comparison_operator> (<integer> | <roll_query>) [<penetrating>]

    <compounding> ::=
          "!!" [(<integer> | <roll_query>)] [<compounding>]
        | "!!" <comparison_operator> (<integer> | <roll_query>) [<compounding>]

    <drop_low> ::=
          ("dl" | "d") (<integer> | <roll_query>)

    <drop_high> ::=
          "dh" (<integer> | <roll_query>)

    <keep_low> ::=
          "kl" (<integer> | <roll_query>)

    <drop_high> ::=
          ("k" | "kh") (<integer> | <roll_query>)

    <reroll> ::=
          "r" (<integer> | <roll_query>) [reroll]
        | "r" <comparison_operator> (<integer> | <roll_query>) [reroll]

    <successes> ::=
          {<comparison_operator> (<integer> | <roll_query>)}-

    <critical> ::=
          {("cs" | "cf") [<comparison_operator>] (<integer> | <roll_query>)}-

    <sort> ::=
          ("s" | "sa")
        | "sd"

    <comparison_operator> ::=
          "="
        | "<"
        | "<="
        | ">"
        | ">="

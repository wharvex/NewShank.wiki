# Key

* `this` = exactly 1 this
* `this | that` = this or that
* `this that` = this then that
* `( that )` = 1 or more that(s)
* `{ that }` = 0 or more that(s)
* `[ that ]` = 0 or 1 that(s)
* `< this | that > the_other` = (this or that) then the\_other, as opposed to this or (that then the\_other)
* `this = that` = this is made up of (can be rewritten as) that
* `Terminal` (pascal case, should be a TokenType)
* `non_terminal` (snake case)
* `~SomeTerminal` = any terminal except SomeTerminal
* Non-terminal "first words" in order of increasing granularity:
  * `file`
  * `construct`
  * `line`
  * `segment`
  * `token`

# Comments

* To understand some of our naming decisions vis-a-vis definitions and declarations, consider the following example. In C++, a function _declaration_ is a language construct in which you enumerate all the aspects of the function's type. In a function _definition_, by contrast, you enumerate all the aspects of the function _as a whole_, including its type. So if you have a construct for a _type itself_ that enumerates all the aspects of that type as a whole (e.g. a record with the `record` keyword and its name and then the indented block with the names/types of its members), we call it a "type definition" because no more complete construct is needed to enumerate any missing aspects.
  * Similarly, insofar as such a construct is also a record, we call it a "record definition" because there is no aspect of its "record-ness" that exceeds its "type-ness".

# Rules

001. `token_array = Array`
002. `segment_type_array = token_array segment_range token_of segment_type`
003. `segment_statement_assignment = segment_expression_variable token_assignment segment_expression`
004. `token_assignment = Assignment`
005. `construct_body = token_indent ( line ) token_dedent`
006. `token_characterLiteral = CharacterLiteral`
007. `token_colon = Colon`
008. `token_comma = Comma`
009. `segment_declaration_variable_constant = token_constants { segment_declaration_variable_constant_core token_semicolon } segment_declaration_variable_constant_core`
009. `segment_declaration_variable_constant_core = token_identifier token_equals segment_expression`
012. `token_constants = Constants`
013. `token_dedent = Dedent`
014. `token_divide = Divide`
015. `token_dot = Dot`
016. `segment_endOfLine = ~LineBreak EndOfLine`
017. `token_equals = Equals`
018. `token_export = Export`
019. `segment_directive_export = token_export segment_set_identifier`
027. `segment_set_identifier = { token_identifier token_comma } token_identifier`
020. `segment_expression = segment_expression_literal | segment_expression_variable | segment_expression_mathOp`
021. `segment_expression_literal = token_number | token_true | token_false | token_stringLiteral | token_characterLiteral`
021. `segment_expression_mathOp_base = segment_expression_mathOppable { segment_punctuation_mathOperator segment_expression_mathOppable }`
021. `segment_expression_mathOp_paren = token_leftParen segment_expression_mathOp_base token_rightParen`
021. `segment_expression_mathOppable = token_number | token_stringLiteral | segment_expression_variable`
068. `segment_expression_variable = segment_expression_variable_base { token_dot segment_expression_variable_base }`
069. `segment_expression_variable_base = token_identifier { token_leftBracket segment_expression token_rightBracket }`
070. `segment_punctuation_mathOperator = token_plus | token_minus | token_times | token_divide | token_modulo`
022. `token_false = False`
023. `file = construct_top { construct_standard }`
060. `construct_top = construct_standard | line_declaration_scope`
026. `construct_form_standard = construct_definition_type | variable_declaration_line | scope_directive_line`
024. `from_keyword_token = From`
025. `function_definition_form = function_definition_header_line { variable_declaration_line } function_definition_body`
027. `identifier_or_type_keyword_segment = { < identifier_token | type_unit > comma_token } < identifier_token | type_unit >`
028. `identifier_segment_bracket_group = left_bracket_token identifier_segment right_bracket_token`
029. `identifier_token = Identifier`
030. `if_statement = if_token left_paren_token expression right_paren_token body`
031. `import_keyword_token = Import`
032. `import_line = Import < identifier_segment | < identifier_token identifier_segment_bracket_group > >`
033. `indent_token = Indent`
034. `left_bracket_token = LeftBracket`
035. `minus_token = Minus`
036. `module_keyword_token = Module`
037. `modulo_token = Mod`
038. `mutable_variable_declaration_line = variables_keyword_token mutable_variable_declaration_line_segment EndOfLine`
039. `mutable_variable_declaration_line_segment = identifier_segment Colon type_segment`
040. `number_token = Number`
041. `of_keyword_token = Of`
042. `plus_token = Plus`
043. `program = ( file )`
044. `range_segment = from_keyword_token number_token to_keyword_token number_token`
045. `ranged_type_segment = array_type_segment | simple_ranged_type_segment `
046. `record_definition_form = record_definition_header_line record_definition_body`
047. `refers_to_keyword_token = RefersTo`
048. `right_bracket_token = RightBracket`
049. `scope_declaration_line = module_keyword_token identifier_token end_of_line_token`
050. `scope_directive_line = import_line | export_line`
051. `semicolon_token = Semicolon`
052. `simple_rangeable_type_unit = Integer | String | Real | Character`
053. `simple_ranged_type_segment = simple_rangeable_type_unit range_segment`
054. `statement = assignment_statement | if_statement | for_statement | while_statement | repeat_statement | function_call_statement`
055. `statement_line = statement end_of_line_token`
056. `string_literal_token = StringLiteral`
057. `term = factor { < times_token | modulo_token | divide_token > factor }`
058. `times_token = Times`
059. `to_keyword_token = To`
061. `true_token = True`
062. `type_definition_construct = type_definition_form | type_definition_line`
063. `type_definition_form = record_definition_form | function_definition_form`
064. `type_definition_line = enum_definition_line`
065. `type_segment = ranged_type_segment | simple_type_unit | unknown_type_segment`
052. `type_unit = Integer | String | Real | Character | Boolean`
052. `type_or_identifier_unit = Integer | String | Real | Character | Boolean`
066. `unknown_type_segment = [ refers_to_keyword_token ] identifier_token { identifier_or_type_keyword_segment }`
067. `variable_declaration_line = mutable_variable_declaration_line | constant_variable_declaration_line`
070. `variables_keyword_token = Variables`

# Examples

## type\_definition\_construct

```
record Student
    name : string
    age : integer
```

OR

```
enum color = [red, green, blue]
```

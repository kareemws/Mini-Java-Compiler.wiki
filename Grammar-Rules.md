The Grammar Rules implemented by the Mini Java Compilers are documented below,  for more readable version [FOLLOW THIS](https://goo.gl/eUPgAm).

# Grammar Rules
Goal -> MainClass ( ClassDeclaration )* <EOF>

MainClass -> "class" Identifier "{" "public" "static" "void" "main" "(" "String" "[" "]" Identifier ")" "{" Statement "}" "}"

ClassDeclaration -> "class" Identifier ( "extends" Identifier )? "{" ( VarDeclaration )* ( MethodDeclaration )* "}"

VarDeclaration -> Type Identifier ";"

MethodDeclaration -> ("public" | "private") Type Identifier "(" ( Type Identifier ( "," Type Identifier )* )? ")" "{" 
(VarDeclaration )* ( Statement )* "return" Expression ";" "}"

Type -> "int" Bracket
| "boolean" Bracket
| "float" Bracket
| "String" Bracket
| "char" Bracket

Bracket -> “[“ “]” | epsilon

Statement -> "{" ( Statement )* "}"
| IfStatement
| "while" "(" Expression ")" Statement
| "System.out.println" "(" Expression ")" ";"
| Identifier AfterIdentifierStmnt

IfStatement -> Matched | UnMatched
Matched -> “if” “(“ Expression “)” Matched “else” Matched
| Statement

UnMatched -> “if” “(“ Expression “)” Unmatched’

UnMatched’ -> Statement | Matched “else” UnMatched

AfterIdentifierStmnt -> “=” Expression “;”
| “[“ Expression “]” “=” Expression “;”

Expression -> ExpressionTerminals Expression’

Expression’ -> AfterExpression Expression’ | epsilon

ExpressionTerminals -> <INTEGER_LITERAL>
| “true”
| “false”
| Identifier
| ”this”
| “new” AfterNew
| “!” Expression
| “(“ Expression “)”

AfterNew -> “int” “[“ Expression “]”
| Identifier “(“ “)”

AfterExpression -> (“&&” | “<” | “+” | “-“ | “*”) Expression
| “[“ Expression “]”
| “.” AfterDot

AfterDot -> “length”
| Identifier “(“ ( Expression ( “,” Expression )* )? “)”

Identifier -> <IDENTIFIER>
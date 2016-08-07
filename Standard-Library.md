#lux
###Types
#####AST
The type of AST nodes for Lux syntax.
```
(type: AST
  (Meta Cursor (AST' (Meta Cursor))))
```

#####AST'
```
(type: (AST' w)
  (#BoolS Bool)
  (#IntS Int)
  (#RealS Real)
  (#CharS Char)
  (#TextS Text)
  (#SymbolS Ident)
  (#TagS Ident)
  (#FormS (List (w (AST' w))))
  (#TupleS (List (w (AST' w))))
  (#RecordS (List [(w (AST' w)) (w (AST' w))])))
```

#####Analysis
```
(type: Analysis
  (Meta [Type Cursor] Void))
```

#####Bindings
```
(type: (Bindings k v)
  {#counter Int
   #mappings (List [k v])})
```

#####Bool
```
(type: Bool
  (^ java.lang.Boolean))
```

#####Bottom
The type of things whose type is unknown or undefined.
Useful for expressions that cause errors or other "extraordinary" conditions.
```
(type: Bottom
  (All [a] a))
```

#####Char
```
(type: Char
  (^ java.lang.Character))
```

#####Compiler
Represents the state of the Lux compiler during a run.
It's provided to macros during their invocation, so they can access compiler data.

Caveat emptor: Avoid fiddling with it, unless you know what you're doing.
```
(type: Compiler
  {#info CompilerInfo
   #source Source
   #cursor Cursor
   #modules (List [Text Module])
   #envs (List Scope)
   #type-vars (Bindings Int Type)
   #expected (Maybe Type)
   #seed Int
   #scope-type-vars (List Int)
   #host Void})
```

#####CompilerInfo
```
(type: CompilerInfo
  {#compiler-name Text
   #compiler-version Text
   #compiler-mode CompilerMode})
```

#####CompilerMode
```
(type: CompilerMode
  #Release
  #Debug
  #Eval)
```

#####Cursor
Cursors are for specifying the location of AST nodes in Lux files during compilation.
```
(type: Cursor
  {#module Text
   #line Int
   #column Int})
```

#####DefData
```
(type: DefData
  [Type DefMeta Unit])
```

#####DefMeta
```
(type: DefMeta
  (List [Ident DefMetaValue]))
```

#####DefMetaValue
```
(type: #rec DefMetaValue
  (#BoolM Bool)
  (#IntM Int)
  (#RealM Real)
  (#CharM Char)
  (#TextM Text)
  (#IdentM Ident)
  (#ListM (List DefMetaValue))
  (#DictM (List [Text DefMetaValue])))
```

#####Either
```
(type: (Either l r)
  (#Left l)
  (#Right r))
```

#####Ident
```
(type: Ident
  [Text Text])
```

#####Int
```
(type: Int
  (^ java.lang.Long))
```

#####List
```
(type: (List a)
  #Nil
  (#Cons a (List a)))
```

#####Lux
Computations that can have access to the state of the compiler.
Those computations may also fail, or modify the state of the compiler.
```
(type: (Lux a)
  (-> Compiler (Either Text [Compiler a])))
```

#####Macro
```
(type: Macro
  (-> (List AST) (Lux (List AST))))
```

#####Maybe
```
(type: (Maybe a)
  #None
  (#Some a))
```

#####Meta
The type of things that can have meta-data of arbitrary types.
```
(type: (Meta m v)
  {#meta m
   #datum v})
```

#####Module
```
(type: Module
  {#module-hash Int
   #module-aliases (List [Text Text])
   #defs (List [Text DefData])
   #imports (List Text)
   #tags (List [Text Int (List Ident) Bool Type])
   #types (List [Text (List Ident) Bool Type])})
```

#####Real
```
(type: Real
  (^ java.lang.Double))
```

#####Scope
```
(type: Scope
  {#name (List Text)
   #inner-closures Int
   #locals (Bindings Text Analysis)
   #closure (Bindings Text Analysis)})
```

#####Source
```
(type: Source
  (List (Meta Cursor Text)))
```

#####Text
```
(type: Text
  (^ java.lang.String))
```

#####Top
The type of things whose type doesn't matter.
It can be used to write functions or data-structures that can take, or return anything.
```
(type: Top
  (Ex [a] a))
```

#####Type
This type represents the data-structures that are used to specify types themselves.
```
(type: #rec Type
  (#HostT Text (List Type))
  #VoidT
  #UnitT
  (#SumT Type Type)
  (#ProdT Type Type)
  (#LambdaT Type Type)
  (#BoundT Int)
  (#VarT Int)
  (#ExT Int)
  (#UnivQ (List Type) Type)
  (#ExQ (List Type) Type)
  (#AppT Type Type)
  (#NamedT Ident Type))
```

#####Unit
```
(type: Unit
  Unit)
```

#####Void
```
(type: Void
  Void)
```

###Macros
#####$


#####$_
```
## Right-association for the application of binary functions over variadic arguments.
($_ Text/++ "Hello, " name ".\nHow are you?")

## =>
(Text/++ "Hello, " (Text/++ name ".\nHow are you?"))
```

#####&
```
## Tuple types:
(& Text Int Bool)

## The empty tuple, a.k.a. Unit.
(&)
```

#####'
```
## Quotation as a macro.
(' "YOLO")
```

#####->
```
## Function types:
(-> Int Int Int)

## This is the type of a function that takes 2 Ints and returns an Int.
```

#####:
```
## The type-annotation macro.
(: (List Int) (list 1 2 3))
```

#####:!
```
## The type-coercion macro.
(:! Dinosaur (list 1 2 3))
```

#####::
```
## Allows accessing the value of a structure's member.
(:: Int/Codec@Text encode)

## Also allows using that value as a function.
(:: Int/Codec@Text encode 123)
```

#####?
```
## Allows you to provide a default value that will be used
## if a (Maybe x) value turns out to be #;Some.
(? 20 (#;Some 10)) => 10

(? 20 #;None) => 20
```

#####@doc
```
Creates code documentation, embedding text as comments and properly formatting the forms it's being given.

## For Example:
(@doc
 "Allows arbitrary looping, using the \"recur\" form to re-start the loop.
  Can be used in monadic code to create monadic loops."
 (loop [count 0
        x init]
   (if (< 10 count)
     (recur (inc count) (f x))
     x)))
```

#####@ident
```
## Given a symbol or a tag, gives back a 2 tuple with the prefix and name parts, both as Text.
(@ident #lux;doc)

## =>
["lux" "doc"]
```

#####All
```
## Universal quantification.
(All [a]
  (-> a a))

## A name can be provided, to specify a recursive type.
(All List [a]
  (| Unit
     [a (List a)]))
```

#####Ex
```
## Existential quantification.
(Ex [a]
  [(Codec Text a)
   a])

## A name can be provided, to specify a recursive type.
(Ex Self [a]
  [(Codec Text a)
   a
   (List (Self a))])
```

#####Rec
```
## Parameter-less recursive types.
## A name has to be given to the whole type, to use it within it's body.
(Rec Self
  [Int (List Self)])
```

#####\
```
## Macro-expanding patterns.
## It's a special macro meant to be used with case.
(case (: (List Int) (list 1 2 3))
  (\ (list x y z))
  (#Some ($_ * x y z))

  _
  #None)
```

#####\=>
```
## Multi-level pattern matching.
## Useful in situations where the result of a branch depends on further refinements on the values being matched.
## For example:
(case (split (size static) uri)
  (\=> (#lux;Some[chunk uri']) [(Text/= static chunk) true])
  (match-uri endpoint? parts' uri')

  _
  (#lux;Left(<> "Static part " (%t static) " doesn't match URI: " uri)))

## Short-cuts can be taken when using boolean tests.
## The example above can be rewritten as...
(case (split (size static) uri)
  (\=> (#lux;Some[chunk uri']) (Text/= static chunk))
  (match-uri endpoint? parts' uri')

  _
  (#lux;Left(<> "Static part " (%t static) " doesn't match URI: " uri)))
```

#####\@
```
## Allows you to simultaneously bind and de-structure a value.
(def: (hash (\@ set [a/Hash _]))
  (List/fold (lambda [elem acc] (+ (:: a/Hash hash elem) acc))
             0
             (->List set)))
```

#####\open
```
## Same as the "open" macro, but meant to be used as a pattern-matching macro for generating local bindings.
## Can optionally take a "prefix" text for the generated local bindings.
(def: #export (range (\open) from to)
  (All [a] (-> (Enum a) a a (List a)))
  (range' <= succ from to))
```

#####\or
```
## Or-patterns.
## It's a special macro meant to be used with case.
(type: Weekday
  (| #Monday
     #Tuesday
     #Wednesday
     #Thursday
     #Friday
     #Saturday
     #Sunday))

(def: (weekend? day)
  (-> Weekday Bool)
  (case day
    (\or #Saturday #Sunday)
    true

    _
    false))
```

#####\slots
```
## Allows you to extract record members as local variables with the same names.
## For example:
(let [(\slots [#foo #bar #baz]) quux]
  (f foo bar baz))
```

#####\template
```
## It's similar to do-template, but meant to be used during pattern-matching.
(def: (beta-reduce env type)
  (-> (List Type) Type Type)
  (case type
    (#;HostT name params)
    (#;HostT name (List/map (beta-reduce env) params))

    (	emplate [<tag>]
     (<tag> left right)
     (<tag> (beta-reduce env left) (beta-reduce env right)))
    ([#;SumT] [#;ProdT])

    (	emplate [<tag>]
     (<tag> left right)
     (<tag> (beta-reduce env left) (beta-reduce env right)))
    ([#;LambdaT]
     [#;AppT])

    (	emplate [<tag>]
     (<tag> old-env def)
     (case old-env
       #;Nil
       (<tag> env def)

       _
       type))
    ([#;UnivQ]
     [#;ExQ])

    (#;BoundT idx)
    (? type (list;at idx env))

    (#;NamedT name type)
    (beta-reduce env type)

    _
    type
    ))
```

#####\~
```
## Use global defs with simple values, such as text, int, real, bool and char, in place of literals in patterns.
## The definitions must be properly-qualified (though you may use one of the short-cuts Lux provides).
(def: (empty?' node)
  (All [K V] (-> (Node K V) Bool))
  (case node
    (\~ (#Base lux;clean-bitmap_))
    true

    _
    false))
```

#####^
```
## Macro to treat host-types as Lux-types.
(^ java.lang.Object)

(^ java.util.List [java.lang.Long])
```

#####_$
```
## Left-association for the application of binary functions over variadic arguments.
(_$ Text/++ "Hello, " name ".\nHow are you?")

## =>
(Text/++ (Text/++ "Hello, " name) ".\nHow are you?")
```

#####`
```
## Hygienic quasi-quotation as a macro. Unquote (~) and unquote-splice (~@) must also be used as forms.
## All unprefixed macros will receive their parent module's prefix if imported; otherwise will receive the prefix of the module on which the quasi-quote is being used.
(` (def: (~ name)
     (lambda [(~@ args)]
       (~ body))))
```

#####`'
```
## Unhygienic quasi-quotation as a macro. Unquote (~) and unquote-splice (~@) must also be used as forms.
(`' (def: (~ name)
      (lambda [(~@ args)]
        (~ body))))
```

#####and
```
Short-circuiting "and"
(and true false true) ## => false
```

#####case
```
## The pattern-matching macro.
## Allows the usage of macros within the patterns to provide custom syntax.
(case (: (List Int) (list 1 2 3))
  (#Cons x (#Cons y (#Cons z #Nil)))
  (#Some ($_ * x y z))

  _
  #None)
```

#####comment
```
## Throws away any code given to it.
## Great for commenting out code, while retaining syntax high-lightning and formatting in your text editor.
(comment 1 2 3 4)
```

#####cond
```
## Branching structures with multiple test conditions.
(cond (even? num) "even"
      (odd? num) "odd"
      ## else-branch
      "???")
```

#####def:
```
## Defines global constants/functions.
(def: (rejoin-pair pair)
  (-> [AST AST] (List AST))
  (let [[left right] pair]
    (list left right)))

(def: branching-exponent
  Int
  5)
```

#####do-template
```
## By specifying a pattern (with holes), and the input data to fill those holes, repeats the pattern as many times as necessary.
(do-template [<name> <diff>]
             [(def: #export <name>
                (-> Int Int)
                (+ <diff>))]

             [inc  1]
             [dec -1])
```

#####exec
```
## Sequential execution of expressions (great for side-effects).
(exec
  (log! "#1")
  (log! "#2")
  (log! "#3")
  "YOLO")
```

#####get@
```
## Accesses the value of a record at a given tag.
(get@ #field my-record)

## Can also work with multiple levels of nesting:
(get@ [#foo #bar #baz] my-record)

## And, if only the slot/path is given, generates an
## accessor function:
(let [getter (get@ [#foo #bar #baz])]
  (getter my-record))
```

#####if
```
(if true
  "Oh, yeah!"
  "Aw hell naw!")
```

#####import
```
## Examples
(;import lux
         (lux (control (monad #as M #refer #all))
              (data (text #open ("Text/" Text/Monoid))
                    (list #open ("List/" List/Monad))
                    maybe
                    (ident #open ("Ident/" Ident/Codec@Text)))
              meta
              (meta ast))
         (.. (type #open ("" Type/Eq))))

(;import lux
         (lux (control ["M" monad #*])
              (data [text "Text/" Text/Monoid]
                    [list "List/" List/Monad]
                    maybe
                    [ident "Ident/" Ident/Codec@Text])
              meta
              (meta ast))
         (.. [type "" Type/Eq]))
```

#####lambda
```
## Syntax for creating functions.
## Allows for giving the function itself a name, for the sake of recursion.
(: (All [a b] (-> a b a))
   (lambda [x y] x))

(: (All [a b] (-> a b a))
   (lambda const [x y] x))
```

#####let
```
## Creates local bindings.
## Can (optionally) use pattern-matching macros when binding.
(let [x (foo bar)
      y (baz quux)]
  (op x y))
```

#####let%
```
## Controlled macro-expansion.
## Bind an arbitraty number of ASTs resulting from macro-expansion to local bindings.
## Wherever a binding appears, the bound ASTs will be spliced in there.
(test: "AST operations & structures"
  (let% [<tests> (do-template [<expr> <text> <pattern>]
                   [(compare <pattern> <expr>)
                    (compare <text> (:: AST/Show show <expr>))
                    (compare true (:: AST/Eq = <expr> <expr>))]

                   [(bool true)                             "true"       [["" -1 -1] (#lux;BoolStrue)]]
                   [(bool false)                            "false"      [_ (#lux;BoolSfalse)]]
                   [(int 123)                               "123"        [_ (#lux;IntS123)]]
                   [(real 123.0)                            "123.0"      [_ (#lux;RealS123.0)]]
                   [(char #"\n")                            "#\\"\\n\\"" [_ (#lux;CharS#"\n")]]
                   [(text "\\n")                            "\\"\\n\\""  [_ (#lux;TextS"\\n")]]
                   [(tag ["yolo" "lol"])                    "#yolo;lol"  [_ (#lux;TagS["yolo" "lol"])]]
                   [(symbol ["yolo" "lol"])                 "yolo;lol"   [_ (#lux;SymbolS["yolo" "lol"])]]
                   [(form (list (bool true) (int 123)))     "(true 123)" (\ [_ (#lux;FormS(list [_ (#lux;BoolStrue)] [_ (#lux;IntS123)]))])]
                   [(tuple (list (bool true) (int 123)))    "[true 123]" (\ [_ (#lux;TupleS(list [_ (#lux;BoolStrue)] [_ (#lux;IntS123)]))])]
                   [(record (list [(bool true) (int 123)])) "{true 123}" (\ [_ (#lux;RecordS(list [[_ (#lux;BoolStrue)] [_ (#lux;IntS123)]]))])]
                   [(local-tag "lol")                       "#lol"       [_ (#lux;TagS["" "lol"])]]
                   [(local-symbol "lol")                    "lol"        [_ (#lux;SymbolS["" "lol"])]])]

    (test-all <tests>)))
```

#####list
```
## List-construction macro.
(list 1 2 3)
```

#####list&
```
## List-construction macro, with the last element being a tail-list.
## In other words, this macro prepends elements to another list.
(list& 1 2 3 (list 4 5 6))
```

#####loop
```
## Allows arbitrary looping, using the "recur" form to re-start the loop.
## Can be used in monadic code to create monadic loops.
(loop [count 0
       x init]
  (if (< 10 count)
    (recur (inc count) (f x))
    x))
```

#####macro:
```
(macro: #export (@ident tokens)
  (case tokens
    (\template [<tag>]
     (\ (list [_ (<tag> [prefix name])]))
     (return (list (` [(~ (text$ prefix)) (~ (text$ name))]))))
    ([#;SymbolS] [#;TagS])

    _
    (fail "Wrong syntax for @ident")))
```

#####open
```
## Opens a structure and generates a definition for each of its members (including nested members).
## For example:
(open Int/Number "i:")
## Will generate:
(def: i:+ (:: Int/Number +))
(def: i:- (:: Int/Number -))
(def: i:* (:: Int/Number *))
...
```

#####or
```
Short-circuiting "or"
(or true false true) ## => true
```

#####set@
```
## Sets the value of a record at a given tag.
(set@ #name "Lux" lang)

## Can also work with multiple levels of nesting:
(set@ [#foo #bar #baz] value my-record)

## And, if only the slot/path and (optionally) the value are given, generates a
## mutator function:
(let [setter (set@ [#foo #bar #baz] value)]
  (setter my-record))

(let [setter (set@ [#foo #bar #baz])]
  (setter value my-record))
```

#####sig:
```
## Definition of signatures ala ML.
(sig: #export (Ord a)
  (: (Eq a)
     eq)
  (: (-> a a Bool)
     <)
  (: (-> a a Bool)
     <=)
  (: (-> a a Bool)
     >)
  (: (-> a a Bool)
     >=))
```

#####struct
```
Not meant to be used directly. Prefer "struct:".
```

#####struct:
```
## Definition of structures ala ML.
(struct: #export Int/Ord (Ord Int)
  (def: eq Int/Eq)
  (def: (< test subject)
    (lux;< test subject))
  (def: (<= test subject)
    (or (lux;< test subject)
        (lux;= test subject)))
  (def: (lux;> test subject)
    (lux;> test subject))
  (def: (lux;>= test subject)
    (or (lux;> test subject)
        (lux;= test subject))))
```

#####type
```
## Takes a type expression and returns it's representation as data-structure.
(type (All [a] (Maybe (List a))))
```

#####type:
```
## The type-definition macro.
(type: (List a)
  #Nil
  (#Cons a (List a)))
```

#####update@
```
## Modifies the value of a record at a given tag, based on some function.
(update@ #age inc person)

## Can also work with multiple levels of nesting:
(update@ [#foo #bar #baz] func my-record)

## And, if only the slot/path and (optionally) the value are given, generates a
## mutator function:
(let [updater (update@ [#foo #bar #baz] func)]
  (updater my-record))

(let [updater (update@ [#foo #bar #baz])]
  (updater func my-record))
```

#####|
```
## Variant types:
(| Text Int Bool)

## The empty tuple, a.k.a. Void.
(|)
```

#####|>
```
## Piping macro.
(|> elems (map ->Text) (interpose " ") (fold Text/++ ""))

## =>
(fold Text/++ ""
      (interpose " "
                 (map ->Text elems)))
```

#####|>.
```
## Similar to the piping macro, but rather than taking an initial object to work on, creates a function for taking it.
(|> (map ->Text) (interpose " ") (fold Text/++ ""))
## =>
(lambda [<something>]
  (fold Text/++ ""
         (interpose " "
                    (map ->Text <something>))))
```



###Values
#####(% param subject)
```
Integer remainder.
```
`(-> Int Int Int)`

#####(%. param subject)
```
Real remainder.
```
`(-> Real Real Real)`

#####(* param subject)
```
Integer multiplication.
```
`(-> Int Int Int)`

#####(*. param subject)
```
Real multiplication.
```
`(-> Real Real Real)`

#####(+ param subject)
```
Integer addition.
```
`(-> Int Int Int)`

#####(+. param subject)
```
Real addition.
```
`(-> Real Real Real)`

#####(- param subject)
```
Integer substraction.
```
`(-> Int Int Int)`

#####(-. param subject)
```
Real substraction.
```
`(-> Real Real Real)`

#####(->Int n)
`(-> Real Int)`

#####(->Real n)
`(-> Int Real)`

#####.
```
Function composition.
```
`(All [a b c] (-> (-> b c) (-> a b) a c))`

#####(/ param subject)
```
Integer division.
```
`(-> Int Int Int)`

#####(/. param subject)
```
Real division.
```
`(-> Real Real Real)`

#####(< test subject)
```
Integer less-than.
```
`(-> Int Int Bool)`

#####(<. test subject)
```
Real less-than.
```
`(-> Real Real Bool)`

#####(<= test subject)
```
Integer less-than-equal.
```
`(-> Int Int Bool)`

#####(<=. test subject)
```
Real less-than-equal.
```
`(-> Real Real Bool)`

#####(= test subject)
```
Integer equality.
```
`(-> Int Int Bool)`

#####(=. test subject)
```
Real equality.
```
`(-> Real Real Bool)`

#####(== left right)
```
## Tests whether the 2 values are identical (not just "equal").
## This one should succeed:
(let [value 5]
  (== 5 5))

## This one should fail:
(== 5 (+ 2 3))
```
`(All [a] (-> a a Bool))`

#####(> test subject)
```
Integer greater-than.
```
`(-> Int Int Bool)`

#####(>. test subject)
```
Real greater-than.
```
`(-> Real Real Bool)`

#####(>= test subject)
```
Integer greater-than-equal.
```
`(-> Int Int Bool)`

#####(>=. test subject)
```
Real greater-than-equal.
```
`(-> Real Real Bool)`

#####dec
`(-> Int Int)`

#####(even? n)
`(-> Int Bool)`

#####(id x)
```
Identity function. Does nothing to it's argument and just returns it.
```
`(All [a] (-> a a))`

#####inc
`(-> Int Int)`

#####(max left right)
```
Integer maximum.
```
`(-> Int Int Int)`

#####(max. left right)
```
Real minimum.
```
`(-> Real Real Real)`

#####(min left right)
```
Integer minimum.
```
`(-> Int Int Int)`

#####(min. left right)
```
Real minimum.
```
`(-> Real Real Real)`

#####not
`(-> Bool Bool)`

#####(odd? n)
`(-> Int Bool)`

#lux/cli
###Types
#####CLI
```
(type: (CLI a)
  (-> (lux;List lux;Text) (lux/data/error;Error [(lux;List lux;Text) a])))
```

###Macros
#####program:
```
## Defines the entry-point to a program (similar to the "main" function/method in other programming languages).
## Can take a list of all the input parameters to the program, or can destructure them using CLI-option combinators from the lux/cli module.
(program: all-args
  (do IO/Monad
    [foo init-program
     bar (do-something all-args)]
    (wrap [])))

(program: (name)
  (io (log! (Text/++ "Hello, " name))))

(program: ([config config^])
  (do IO/Monad
    [data (init-program config)]
    (do-something data)))
```

###Structs
#####CLI/Applicative
`(lux/control/applicative;Applicative CLI)`

#####CLI/Functor
`(lux/control/functor;Functor CLI)`

#####CLI/Monad
`(lux/control/monad;Monad CLI)`

###Values
#####(&^ optL optR)
```
Sequencing combinator.
```
`(All [a b] (-> (CLI a) (CLI b) (CLI [a b])))`

#####(*^ opt)
```
0-or-more combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;List a))))`

#####(+^ opt)
```
1-or-more combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;List a))))`

#####(?^ opt)
```
Optionality combinator.
```
`(All [a] (-> (CLI a) (CLI (lux;Maybe a))))`

#####(assert^ test message)
`(-> lux;Bool lux;Text (CLI lux;Unit))`

#####end^
```
Ensures there are no more inputs.
```
`(CLI lux;Unit)`

#####(flag^ names)
```
Checks that a given flag (with multiple possible names) is set.
```
`(-> (lux;List lux;Text) (CLI lux;Bool))`

#####id^
```
Just returns the next input without applying any logic.
```
`(CLI lux;Text)`

#####(not^ opt)
`(All [a] (-> (CLI a) (CLI lux;Unit)))`

#####(option^ names)
```
Checks that a given option (with multiple possible names) has a value.
```
`(-> (lux;List lux;Text) (CLI lux;Text))`

#####(parse^ parser option)
```
Parses the next input with a parsing function.
```
`(All [a] (-> (-> lux;Text (lux/data/error;Error a)) (CLI lux;Text) (CLI a)))`

#####(run opt inputs)
`(All [a] (-> (CLI a) (lux;List lux;Text) (lux/data/error;Error a)))`

#####(|^ optL optR)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (CLI a) (CLI b) (CLI (| a b))))`

#####(||^ pl pr)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (CLI a) (CLI a) (CLI a)))`

#lux/codata/cont
###Types
#####Cont
```
(type: (Cont a)
  (All [b] (-> (-> a b) b)))
```

###Macros
#####...
```
## Delays the evaluation of an expression, by wrapping it in a continuation 'thunk'.
(... (some-computation some-input))
```

###Structs
#####Cont/Applicative
`(lux/control/applicative;Applicative Cont)`

#####Cont/Functor
`(lux/control/functor;Functor Cont)`

#####Cont/Monad
`(lux/control/monad;Monad Cont)`

###Values
#####(call/cc f)
```
Call with current continuation.
```
`(All [a b c] (Cont (-> a (Cont b c)) (Cont a c)))`

#####(run thunk)
```
Forces a continuation thunk to be evaluated.
```
`(All [a] (-> (Cont a) a))`

#lux/codata/env
###Types
#####Env
```
(type: (Env r a)
  (-> r a))
```



###Structs
#####Env/Applicative
`(All [a] (lux/control/applicative;Applicative (Env a)))`

#####Env/Functor
`(All [a] (lux/control/functor;Functor (Env a)))`

#####Env/Monad
`(All [a] (lux/control/monad;Monad (Env a)))`

###Values
#####ask
```
Get the value of the environment.
```
`(All [a] (Env a a))`

#####(local change env-proc)
```
Run computation with a locally-modified environment.
```
`(All [a b] (-> (-> a a) (Env a b) (Env a b)))`

#####(run env env-proc)
`(All [a b] (-> a (Env a b) b))`

#lux/codata/function




###Structs
#####Function/Monoid
`(lux/control/monoid;Monoid (All [a] (-> a a)))`

###Values
#####(const x y)
`(All [a b] (-> a b a))`

#####(flip f)
`(All [a b c] (-> (-> a b c) b a c))`

#lux/codata/io
###Types
#####IO
```
(type: (IO a)
  (-> lux;Void a))
```

###Macros
#####io
```
## Delays the evaluation of an expression, by wrapping it in an IO 'thunk'.
## Great for wrapping side-effecting computations (which won't be performed until the IO is "run").
(io (exec
      (log! msg)
      "Some value..."))
```

###Structs
#####IO/Applicative
`(lux/control/applicative;Applicative IO)`

#####IO/Functor
`(lux/control/functor;Functor IO)`

#####IO/Monad
`(lux/control/monad;Monad IO)`

###Values
#####(run action)
`(All [a] (-> (IO a) a))`

#lux/codata/state
###Types
#####State
```
(type: (State s a)
  (-> s [s a]))
```



###Structs
#####State/Applicative
`(All [a] (lux/control/applicative;Applicative (State a)))`

#####State/Functor
`(All [a] (lux/control/functor;Functor (State a)))`

#####State/Monad
`(All [a] (lux/control/monad;Monad (State a)))`

###Values
#####get
`(All [a] (State a a))`

#####(local change action)
```
Run computation with a locally-modified state.
```
`(All [a b] (-> (-> a a) (State a b) (State a b)))`

#####(put new-state)
`(All [a] (-> a (State a lux;Unit)))`

#####(run state action)
`(All [a b] (-> a (State a b) [a b]))`

#####(update change)
`(All [a] (-> (-> a a) (State a lux;Unit)))`

#####(use user)
```
Run function on current state.
```
`(All [a b] (-> (-> a b) (State a b)))`

#lux/codata/stream
###Types
#####Stream
```
(type: (Stream a)
  (lux/codata/cont;Cont [a (Stream a)]))
```

###Macros
#####\stream&
```
## Allows destructuring of streams in pattern-matching expressions.
## Caveat emptor: Only use it for destructuring, and not for testing values within the streams.
(let [(\stream& x y z _tail) (some-stream-func 1 2 3)]
  (func x y z))
```

###Structs
#####Stream/CoMonad
`(lux/control/comonad;CoMonad Stream)`

#####Stream/Functor
`(lux/control/functor;Functor Stream)`

###Values
#####(at idx s)
`(All [a] (-> lux;Int (Stream a) a))`

#####(cycle xs)
`(All [a] (-> (lux;List a) (lux;Maybe (Stream a))))`

#####(drop det xs)
`(All [a] (-> lux;Int (Stream a) (Stream a)))`

#####(drop-while det xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (Stream a)))`

#####(filter p xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (Stream a)))`

#####(head s)
`(All [a] (-> (Stream a) a))`

#####(iterate f x)
`(All [a] (-> (-> a a) a (Stream a)))`

#####(partition p xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) [(Stream a) (Stream a)]))`

#####(repeat x)
`(All [a] (-> a (Stream a)))`

#####(split det xs)
`(All [a] (-> lux;Int (Stream a) [(lux;List a) (Stream a)]))`

#####(split-with det xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) [(lux;List a) (Stream a)]))`

#####(tail s)
`(All [a] (-> (Stream a) (Stream a)))`

#####(take det xs)
`(All [a] (-> lux;Int (Stream a) (lux;List a)))`

#####(take-while det xs)
`(All [a] (-> (-> a lux;Bool) (Stream a) (lux;List a)))`

#####(unfold step init)
`(All [a b] (-> (-> a [a b]) a (Stream b)))`

#lux/concurrency/actor
###Types
#####Actor
```
(type: (Actor s m)
  {#mailbox (lux/concurrency/stm;Var m)
   #kill-signal (lux/concurrency/async;Async lux;Unit)
   #obituary (lux/concurrency/async;Async [(lux;Maybe lux;Text) s (lux;List m)])})
```

#####Proc
```
(type: (Proc s m)
  {#step (-> (Actor s m) m s (lux/concurrency/async;Async (lux/data/error;Error s)))
   #end (-> (lux;Maybe lux;Text) s (lux/concurrency/async;Async lux;Unit))})
```

###Macros
#####actor:
```
## Allows defining an actor, with a set of methods that can be called on it.
## The methods can return asynchronous outputs.
## The methods can access the actor's state through the *state* variable.
## The methods can also access the actor itself through the *self* variable.
(actor: #export Adder
  Int

  (method: (count! {to-add Int})
    [Int Int]
    (if (>= 0 to-add)
      (do Async/Monad
        [#let [new-state (+ to-add *state*)]]
        (wrap (#lux;Right[new-state [*state* new-state]])))
      (do Async/Monad
        []
        (wrap (#lux;Left"Can't add negative numbers!"))))))
```



###Values
#####(alive? actor)
`(All [a b] (-> (Actor a b) lux;Bool))`

#####(keep-alive init proc)
```
Given initial-state and a procedure, launches and actor that will reboot if it dies of errors.
However, it can still be killed.
```
`(All [a b] (-> a (Proc a b) (lux/codata/io;IO (Actor a b))))`

#####kill
```
Immediately kills the given actor (if it's not already dead).
```
`(All [a b] (-> (Actor a b) (lux/codata/io;IO lux;Bool)))`

#####(send message actor)
`(All [a b] (-> b (Actor a b) (lux/concurrency/async;Async lux;Bool)))`

#####(spawn init [proc on-death])
```
Given a procedure and initial state, launches an actor and returns it.
```
`(All [a b] (-> a (Proc a b) (lux/codata/io;IO (Actor a b))))`

#lux/concurrency/async
###Types
#####Async
Represents values produced by asynchronous computations (unlike IO, which is synchronous).
```
(type: Async
  (All [a] (^ lux.concurrency.async.JvmAsync a)))
```

###Macros
#####async
```
## Makes an uninitialized Async (in this case, of Unit).
(async Unit)
```

###Structs
#####Async/Applicative
`(lux/control/applicative;Applicative Async)`

#####Async/Functor
`(lux/control/functor;Functor Async)`

#####Async/Monad
`(lux/control/monad;Monad Async)`

###Values
#####(&&^ f left right)
```
Merging combinator.
```
`(All [a] (-> (-> a a a) (Async a) (Async a) (Async a)))`

#####(&^ left right)
```
Sequencing combinator.
```
`(All [a b] (-> (Async a) (Async b) (Async [a b])))`

#####concurrency-level
`lux;Int`

#####(delay time value)
```
Delivers a value after a certain period has passed.
```
`(All [a] (-> lux;Int a (Async a)))`

#####(future computation)
```
Runs computation on it's own process and returns an Async that will eventually host it's result.
```
`(All [a] (-> (lux/codata/io;IO a) (Async a)))`

#####(poll async)
```
Checks whether an Async's value has already been resolved.
```
`(All [a] (-> (Async a) (lux;Maybe a)))`

#####(resolve value async)
```
Sets an Async's value if it hasn't been done yet.
```
`(All [a] (-> a (Async a) (lux/codata/io;IO lux;Bool)))`

#####(time-out^ time async)
`(All [a] (-> lux;Int (Async a) (Async (lux;Maybe a))))`

#####(wait time)
`(-> lux;Int (Async lux;Unit))`

#####(|^ left right)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Async a) (Async b) (Async (| a b))))`

#####(||^ left right)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Async a) (Async a) (Async a)))`

#lux/concurrency/frp
###Types
#####Chan
```
(type: (Chan a)
  (lux/concurrency/async;Async (lux;Maybe [a (Chan a)])))
```

###Macros
#####chan
```
## Makes an uninitialized Chan (in this case, of Unit).
(chan Unit)
```

###Structs
#####Chan/Applicative
`(lux/control/applicative;Applicative Chan)`

#####Chan/Functor
`(lux/control/functor;Functor Chan)`

#####Chan/Monad
`(lux/control/monad;Monad Chan)`

###Values
#####(->Chan !x)
`(All [a] (-> (lux/concurrency/async;Async a) (Chan a)))`

#####(->List xs)
`(All [a] (-> (Chan a) (lux/concurrency/async;Async (lux;List a))))`

#####(close chan)
`(All [a] (-> (Chan a) (lux/codata/io;IO lux;Bool)))`

#####(filter p xs)
`(All [a] (-> (-> a lux;Bool) (Chan a) (Chan a)))`

#####(fold f init xs)
`(All [a b] (-> (-> b a (lux/concurrency/async;Async a)) a (Chan b) (lux/concurrency/async;Async a)))`

#####(merge xss)
`(All [a] (-> (lux;List (Chan a)) (Chan a)))`

#####(no-dups eq xs)
```
Multiple consecutive equal values in the input channel will just be single values in the output channel.
```
`(All [a] (-> (lux/control/eq;Eq a) (Chan a) (Chan a)))`

#####(pipe input output)
`(All [a] (-> (Chan a) (Chan a) (lux/concurrency/async;Async lux;Unit)))`

#####(write value chan)
`(All [a] (-> a (Chan a) (lux/codata/io;IO (lux;Maybe (Chan a)))))`

#lux/concurrency/stm
###Types
#####STM
```
(type: (STM a)
  (-> Tx [Tx a]))
```

#####Var
```
(type: Var
  (All [a] (^ lux.concurrency.stm.JvmVar a)))
```

###Macros
#####var


###Structs
#####STM/Applicative
`(lux/control/applicative;Applicative STM)`

#####STM/Functor
`(lux/control/functor;Functor STM)`

#####STM/Monad
`(lux/control/monad;Monad STM)`

###Values
#####(commit stm-proc)
```
Commits a transaction and returns its result (asynchronously).

Note that a transaction may be re-run an indeterminate number of times if other transactions involving the same variables successfully commit first.

For this reason, it's important to note that transactions must be free from side-effects, such as I/O.
```
`(All [a] (-> (STM a) (lux/concurrency/async;Async a)))`

#####(follow id target)
```
Creates a channel (identified by a given text) that will receive all changes to the value of the given var.
```
`(All [a] (-> lux;Text (Var a) (lux/concurrency/frp;Chan a)))`

#####(read var)
`(All [a] (-> (Var a) (STM a)))`

#####(read! var)
```
Reads var immediately, without going through a transaction.
```
`(All [a] (-> (Var a) (lux/codata/io;IO a)))`

#####(swap! f var)
```
Compare-And-Swap (CAS).
```
`(All [a] (-> (-> a a) (Var a) (lux/concurrency/async;Async [a a])))`

#####unfollow
`(All [a] (-> lux;Text (Var a) (lux/codata/io;IO lux;Unit)))`

#####(update f var)
`(All [a] (-> (-> a a) (Var a) (STM [a a])))`

#####(write value var)
`(All [a] (-> a (Var a) (STM lux;Unit)))`

#####(write! value var)
```
Writes value to var immediately, without going through a transaction.
```
`(All [a] (-> a (Var a) (lux/codata/io;IO lux;Unit)))`

#lux/control/applicative
###Types
#####Applicative
```
(sig: (Applicative f)
  (: (lux/control/functor;Functor f)
     functor)
   (: (All [b] (-> a (f a)))
     wrap)
   (: (All [b c] (-> (f (-> a b)) (f a) (f b)))
     apply))
```







#lux/control/bounded
###Types
#####Bounded
```
(sig: (Bounded a)
  (: a
     top)
   (: a
     bottom))
```







#lux/control/codec
###Types
#####Codec
```
(sig: (Codec m a)
  (: (-> a m)
     encode)
   (: (-> m (lux/data/error;Error a))
     decode))
```





###Values
#####(<.> (\open "bc:") (\open "ab:"))
`(All [a b c] (-> (Codec c b) (Codec b a) (Codec c a)))`

#lux/control/comonad
###Types
#####CoMonad
```
(sig: (CoMonad w)
  (: (lux/control/functor;Functor w)
     functor)
   (: (All [b] (-> (w a) a))
     unwrap)
   (: (All [b] (-> (w a) (w (w a))))
     split))
```

###Macros
#####be
```
## A co-monadic parallel to the "do" macro.
(let [square (lambda [n] (* n n))]
  (be Stream/CoMonad
    [inputs (iterate inc 2)]
    (square (head inputs))))
```





#lux/control/enum
###Types
#####Enum
```
(sig: (Enum e)
  (: (lux/control/ord;Ord e)
     ord)
   (: (-> e e)
     succ)
   (: (-> e e)
     pred))
```





###Values
#####(range (\open) from to)
`(All [a] (-> (Enum a) a a (lux;List a)))`

#lux/control/eq
###Types
#####Eq
```
(sig: (Eq a)
  (: (-> a a lux;Bool)
     =))
```







#lux/control/fold
###Types
#####Fold
```
(sig: (Fold F)
  (: (All [b c] (-> (-> b a a) a (F b) a))
     fold))
```







#lux/control/functor
###Types
#####Functor
```
(sig: (Functor f)
  (: (All [b c] (-> (-> a b) (f a) (f b)))
     map))
```







#lux/control/hash
###Types
#####Hash
```
(sig: (Hash a)
  (: (lux/control/eq;Eq a)
     eq)
   (: (-> a lux;Int)
     hash))
```







#lux/control/monad
###Types
#####Monad
```
(sig: (Monad m)
  (: (lux/control/applicative;Applicative m)
     applicative)
   (: (All [b] (-> (m (m a)) (m a)))
     join))
```

###Macros
#####do
```
## Macro for easy concatenation of monadic operations.
(do Maybe/Monad
  [y (f1 x)
   z (f2 z)]
  (wrap (f3 z)))
```



###Values
#####(fold% monad f init xs)
`(All [a b c] (-> (Monad a) (-> c b (a b)) b (lux;List c) (a b)))`

#####(map% monad f xs)
`(All [a b c] (-> (Monad a) (-> b (a c)) (lux;List b) (a (lux;List c))))`

#####(seq% monad xs)
`(All [a b] (-> (Monad a) (lux;List (a b)) (a (lux;List b))))`

#lux/control/monoid
###Types
#####Monoid
```
(sig: (Monoid a)
  (: a
     unit)
   (: (-> a a a)
     ++))
```







#lux/control/number
###Types
#####Number
```
(sig: (Number n)
  (: (lux/control/ord;Ord n)
     ord)
   (: (-> n n n)
     +)
   (: (-> n n n)
     -)
   (: (-> n n n)
     *)
   (: (-> n n n)
     /)
   (: (-> n n n)
     %)
   (: (-> n n)
     negate)
   (: (-> n n)
     signum)
   (: (-> n n)
     abs))
```







#lux/control/ord
###Types
#####Ord
```
(sig: (Ord a)
  (: (lux/control/eq;Eq a)
     eq)
   (: (-> a a lux;Bool)
     <)
   (: (-> a a lux;Bool)
     <=)
   (: (-> a a lux;Bool)
     >)
   (: (-> a a lux;Bool)
     >=))
```





###Values
#####(max ord x y)
`(All [a] (-> (Ord a) a a a))`

#####(min ord x y)
`(All [a] (-> (Ord a) a a a))`

#####(ord eq <)
`(All [a] (-> (lux/control/eq;Eq a) (-> a a lux;Bool) (Ord a)))`

#lux/data/array
###Types
#####Array
```
(type: (Array a)
  (^ #Array a))
```



###Structs
#####(Array/Eq (\open "a:"))
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Array a))))`

#####Array/Fold
`(lux/control/fold;Fold Array)`

#####Array/Functor
`(lux/control/functor;Functor Array)`

#####Array/Monoid
`(All [a] (lux/control/monoid;Monoid (Array a)))`

###Values
#####(->List array)
`(All [a] (-> (Array a) (lux;List a)))`

#####(clone xs)
`(All [a] (-> (Array a) (Array a)))`

#####(copy length src-start src-array dest-start dest-array)
`(All [a] (-> lux;Int lux;Int (Array a) lux;Int (Array a) (Array a)))`

#####(filter p xs)
`(All [a] (-> (-> a lux;Bool) (Array a) (Array a)))`

#####(get i xs)
`(All [a] (-> lux;Int (Array a) (lux;Maybe a)))`

#####(indices array)
```
Produces all the valid indices for a given array.
```
`(All [a] (-> (Array a) (lux;List lux;Int)))`

#####(new size)
`(All [a] (-> lux;Int (Array a)))`

#####(occupied array)
```
Finds out how many cells in an array are occupied.
```
`(All [a] (-> (Array a) lux;Int))`

#####(put i x xs)
`(All [a] (-> lux;Int a (Array a) (Array a)))`

#####(remove i xs)
`(All [a] (-> lux;Int (Array a) (Array a)))`

#####(size xs)
`(All [a] (-> (Array a) lux;Int))`

#####(some f xs)
`(All [a b] (-> (-> a (lux;Maybe b)) (Array a) (lux;Maybe b)))`

#####(some+ f xs)
```
Just like 'some', but with access to the index of each value.
```
`(All [a b] (-> (-> lux;Int a (lux;Maybe b)) (Array a) (lux;Maybe b)))`

#####(vacant array)
```
Finds out how many cells in an array are vacant.
```
`(All [a] (-> (Array a) lux;Int))`

#lux/data/bit






###Values
#####(& param subject)
```
Bit and.
```
`(-> lux;Int lux;Int lux;Int)`

#####(<< param subject)
```
Bit shift-left.
```
`(-> lux;Int lux;Int lux;Int)`

#####(>> param subject)
```
Bit shift-right.
```
`(-> lux;Int lux;Int lux;Int)`

#####(>>> param subject)
```
Bit unsigned-shift-right.
```
`(-> lux;Int lux;Int lux;Int)`

#####(^ param subject)
```
Bit xor.
```
`(-> lux;Int lux;Int lux;Int)`

#####(clear idx input)
```
Clear bit at given index.
```
`(-> lux;Int lux;Int lux;Int)`

#####(count subject)
```
Count the number of 1s in a bit-map.
```
`(-> lux;Int lux;Int)`

#####(flip idx input)
```
Flip bit at given index.
```
`(-> lux;Int lux;Int lux;Int)`

#####(set idx input)
```
Set bit at given index.
```
`(-> lux;Int lux;Int lux;Int)`

#####(set? idx input)
`(-> lux;Int lux;Int lux;Bool)`

#####(| param subject)
```
Bit or.
```
`(-> lux;Int lux;Int lux;Int)`

#####~
```
Bit negation.
```
`(-> lux;Int lux;Int)`

#lux/data/bool




###Structs
#####And/Monoid
`(lux/control/monoid;Monoid lux;Bool)`

#####Bool/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Bool)`

#####Bool/Eq
`(lux/control/eq;Eq lux;Bool)`

#####Or/Monoid
`(lux/control/monoid;Monoid lux;Bool)`

###Values
#####comp
```
Generates the complement of a predicate.
That is a predicate that returns the oposite of the original predicate.
```
`(All [a] (-> (-> a lux;Bool) a lux;Bool))`

#lux/data/char




###Structs
#####Char/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Char)`

#####Char/Eq
`(lux/control/eq;Eq lux;Char)`

#####Char/Hash
`(lux/control/hash;Hash lux;Char)`

#####Char/Ord
`(lux/control/ord;Ord lux;Char)`

###Values
#####(->Text x)
`(-> lux;Char lux;Text)`

#####(space? x)
```
Checks whether the character is white-space.
```
`(-> lux;Char lux;Bool)`

#lux/data/dict
###Types
#####Dict
A dictionary implemented as a Hash-Array Mapped Trie (HAMT).
```
(type: (Dict k v)
  {#hash (lux/control/hash;Hash k)
   #root (Node k v)})
```



###Structs
#####(Dict/Eq v/Eq)
`(All [a b] (-> (lux/control/eq;Eq b) (lux/control/eq;Eq (Dict a b))))`

###Values
#####(contains? key table)
`(All [a b] (-> a (Dict a b) lux;Bool))`

#####empty?
`(All [a b] (-> (Dict a b) lux;Bool))`

#####(entries [K/Hash node])
`(All [a b] (-> (Dict a b) (lux;List [a b])))`

#####(get key [K/Hash node])
`(All [a b] (-> a (Dict a b) (lux;Maybe b)))`

#####keys
`(All [a b] (-> (Dict a b) (lux;List a)))`

#####(merge dict1 dict2)
`(All [a b] (-> (Dict a b) (Dict a b) (Dict a b)))`

#####(merge-with f dict1 dict2)
`(All [a b] (-> (-> b b b) (Dict a b) (Dict a b) (Dict a b)))`

#####(new K/Hash)
`(All [a b] (-> (lux/control/hash;Hash a) (Dict a b)))`

#####(put key val [K/Hash node])
`(All [a b] (-> a b (Dict a b) (Dict a b)))`

#####(put~ key val table)
```
Only puts the KV-pair if the key is not already present.
```
`(All [a b] (-> a b (Dict a b) (Dict a b)))`

#####(re-bind from-key to-key dict)
`(All [a b] (-> a a (Dict a b) (Dict a b)))`

#####(remove key [K/Hash node])
`(All [a b] (-> a (Dict a b) (Dict a b)))`

#####(select keys (\@ old-dict [K/Hash _]))
```
Creates a sub-set of the given dict, with only the specified keys.
```
`(All [a b] (-> (lux;List a) (Dict a b) (Dict a b)))`

#####size
`(All [a b] (-> (Dict a b) lux;Int))`

#####(update key f table)
```
Transforms the value located at key (if available), using the given function.
```
`(All [a b] (-> a (-> b b) (Dict a b) (Dict a b)))`

#####values
`(All [a b] (-> (Dict a b) (lux;List b)))`

#lux/data/error
###Types
#####Error
```
(type: (Error a)
  (lux;Either lux;Text a))
```



###Structs
#####Error/Applicative
`(lux/control/applicative;Applicative Error)`

#####Error/Functor
`(lux/control/functor;Functor Error)`

#####Error/Monad
`(lux/control/monad;Monad Error)`



#lux/data/id
###Types
#####Id
```
(type: (Id a)
  a)
```



###Structs
#####Id/Applicative
`(lux/control/applicative;Applicative Id)`

#####Id/CoMonad
`(lux/control/comonad;CoMonad Id)`

#####Id/Functor
`(lux/control/functor;Functor Id)`

#####Id/Monad
`(lux/control/monad;Monad Id)`



#lux/data/ident




###Structs
#####Ident/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Ident)`

#####Ident/Eq
`(lux/control/eq;Eq lux;Ident)`

#####Ident/Hash
`(lux/control/hash;Hash lux;Ident)`

###Values
#####(module [module name])
`(-> lux;Ident lux;Text)`

#####(name [module name])
`(-> lux;Ident lux;Text)`

#lux/data/list


###Macros
#####zip
```
## Create list zippers with the specified number of input lists.
(def: #export zip2 (zip 2))

(def: #export zip3 (zip 3))

((zip 3) xs ys zs)
```

###Structs
#####List/Applicative
`(lux/control/applicative;Applicative lux;List)`

#####(List/Eq (\open "a:"))
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (lux;List a))))`

#####List/Fold
`(lux/control/fold;Fold lux;List)`

#####List/Functor
`(lux/control/functor;Functor lux;List)`

#####List/Monad
`(lux/control/monad;Monad lux;List)`

#####List/Monoid
`(All [a] (lux/control/monoid;Monoid (lux;List a)))`

###Values
#####(any? p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) lux;Bool))`

#####(as-pairs xs)
`(All [a] (-> (lux;List a) (lux;List [a a])))`

#####(at i xs)
`(All [a] (-> lux;Int (lux;List a) (lux;Maybe a)))`

#####concat
`(All [a] (-> (lux;List (lux;List a)) (lux;List a)))`

#####(drop n xs)
`(All [a] (-> lux;Int (lux;List a) (lux;List a)))`

#####(drop-while p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

#####(empty? xs)
`(All [a] (-> (lux;List a) lux;Bool))`

#####(every? p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) lux;Bool))`

#####(filter p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

#####(head xs)
`(All [a] (-> (lux;List a) (lux;Maybe a)))`

#####(interpose sep xs)
`(All [a] (-> a (lux;List a) (lux;List a)))`

#####(iterate f x)
`(All [a] (-> (-> a (lux;Maybe a)) a (lux;List a)))`

#####(member? eq x xs)
`(All [a] (-> (lux/control/eq;Eq a) a (lux;List a) lux;Bool))`

#####(partition p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) [(lux;List a) (lux;List a)]))`

#####(range from to)
`(-> lux;Int lux;Int (lux;List lux;Int))`

#####(repeat n x)
`(All [a] (-> lux;Int a (lux;List a)))`

#####(reverse xs)
`(All [a] (-> (lux;List a) (lux;List a)))`

#####(size list)
`(All [a] (-> (lux;List a) lux;Int))`

#####(some f xs)
`(All [a b] (-> (-> a (lux;Maybe b)) (lux;List a) (lux;Maybe b)))`

#####(sort < xs)
`(All [a] (-> (-> a a lux;Bool) (lux;List a) (lux;List a)))`

#####(split n xs)
`(All [a] (-> lux;Int (lux;List a) [(lux;List a) (lux;List a)]))`

#####(split-all n xs)
`(All [a] (-> lux;Int (lux;List a) (lux;List (lux;List a))))`

#####(split-with p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) [(lux;List a) (lux;List a)]))`

#####(tail xs)
`(All [a] (-> (lux;List a) (lux;Maybe (lux;List a))))`

#####(take n xs)
`(All [a] (-> lux;Int (lux;List a) (lux;List a)))`

#####(take-while p xs)
`(All [a] (-> (-> a lux;Bool) (lux;List a) (lux;List a)))`

#####zip2
`(All [a b] (-> (lux;List a) (lux;List b) (lux;List [a b])))`

#####zip3
`(All [a b c] (-> (lux;List a) (lux;List b) (lux;List c) (lux;List [a b c])))`

#lux/data/maybe




###Structs
#####Maybe/Applicative
`(lux/control/applicative;Applicative lux;Maybe)`

#####(Maybe/Eq a/Eq)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (lux;Maybe a))))`

#####Maybe/Functor
`(lux/control/functor;Functor lux;Maybe)`

#####Maybe/Monad
`(lux/control/monad;Monad lux;Maybe)`

#####Maybe/Monoid
`(All [a] (lux/control/monoid;Monoid (lux;Maybe a)))`



#lux/data/number


###Macros
#####@bin
```
## Given syntax for a binary number, generates an Int.
(@bin "11001001")
```

#####@hex
```
## Given syntax for a hexadecimal number, generates an Int.
(@hex "deadBEEF")
```

#####@oct
```
## Given syntax for an octal number, generates an Int.
(@oct "0615243")
```

###Structs
#####Int/Bounded
`(lux/control/bounded;Bounded lux;Int)`

#####Int/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Int)`

#####Int/Enum
`(lux/control/enum;Enum lux;Int)`

#####Int/Eq
`(lux/control/eq;Eq lux;Int)`

#####Int/Hash
`(lux/control/hash;Hash lux;Int)`

#####Int/Number
`(lux/control/number;Number lux;Int)`

#####Int/Ord
`(lux/control/ord;Ord lux;Int)`

#####IntAdd/Monoid
`(lux/control/monoid;Monoid lux;Int)`

#####IntMax/Monoid
`(lux/control/monoid;Monoid lux;Int)`

#####IntMin/Monoid
`(lux/control/monoid;Monoid lux;Int)`

#####IntMul/Monoid
`(lux/control/monoid;Monoid lux;Int)`

#####Real/Bounded
`(lux/control/bounded;Bounded lux;Real)`

#####Real/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Real)`

#####Real/Eq
`(lux/control/eq;Eq lux;Real)`

#####Real/Hash
`(lux/control/hash;Hash lux;Real)`

#####Real/Number
`(lux/control/number;Number lux;Real)`

#####Real/Ord
`(lux/control/ord;Ord lux;Real)`

#####RealAdd/Monoid
`(lux/control/monoid;Monoid lux;Real)`

#####RealMax/Monoid
`(lux/control/monoid;Monoid lux;Real)`

#####RealMin/Monoid
`(lux/control/monoid;Monoid lux;Real)`

#####RealMul/Monoid
`(lux/control/monoid;Monoid lux;Real)`

###Values
#####(binary->int repr)
`(-> lux;Text (lux/data/error;Error lux;Int))`

#####(hex->int repr)
`(-> lux;Text (lux/data/error;Error lux;Int))`

#####(int->binary value)
`(-> lux;Int lux;Text)`

#####(int->hex value)
`(-> lux;Int lux;Text)`

#####(int->octal value)
`(-> lux;Int lux;Text)`

#####(octal->int repr)
`(-> lux;Text (lux/data/error;Error lux;Int))`

#lux/data/product






###Values
#####(curry f)
`(All [a b c] (-> (-> [a b] c) a b c))`

#####(left xy)
`(All [a b] (-> [a b] a))`

#####(right xy)
`(All [a b] (-> [a b] b))`

#####(swap xy)
`(All [a b] (-> [a b] [b a]))`

#####(uncurry f)
`(All [a b c] (-> (-> a b c) [a b] c))`

#lux/data/queue
###Types
#####Queue
```
(type: (Queue a)
  {#front (lux;List a)
   #rear (lux;List a)})
```



###Structs
#####(Queue/Eq a/Eq)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Queue a))))`

###Values
#####(->List (\slots [#front #rear]))
`(All [a] (-> (Queue a) (lux;List a)))`

#####(dequeue queue)
`(All [a] (-> (Queue a) (Queue a)))`

#####empty
`Queue`

#####empty?
`(All [a] (-> (Queue a) lux;Bool))`

#####(enqueue val queue)
`(All [a] (-> a (Queue a) (Queue a)))`

#####(enqueued? a/Eq member (\slots [#front #rear]))
`(All [a] (-> (lux/control/eq;Eq a) a (Queue a) lux;Bool))`

#####peek
`(All [a] (-> (Queue a) (lux;Maybe a)))`

#####(size (\slots [#front #rear]))
`(All [a] (-> (Queue a) lux;Int))`

#lux/data/set
###Types
#####Set
```
(type: (Set a)
  (lux/data/dict;Dict a a))
```



###Structs
#####Set/Eq
`(All [a] (lux/control/eq;Eq (Set a)))`

#####Set/Hash
`(All [a] (lux/control/hash;Hash (Set a)))`

###Values
#####->List
`(All [a] (-> (Set a) (lux;List a)))`

#####(->Set a/Hash xs)
`(All [a] (-> (lux/control/hash;Hash a) (lux;List a) (Set a)))`

#####(add elem set)
`(All [a] (-> a (Set a) (Set a)))`

#####(difference subs base)
`(All [a] (-> (Set a) (Set a) (Set a)))`

#####(intersection filter base)
`(All [a] (-> (Set a) (Set a) (Set a)))`

#####member?
`(All [a] (-> a (Set a) lux;Bool))`

#####new
`(All [a] (-> (lux/control/hash;Hash a) (Set a)))`

#####remove
`(All [a] (-> a (Set a) (Set a)))`

#####size
`(All [a] (-> (Set a) lux;Int))`

#####(sub? super sub)
`(All [a] (-> (Set a) (Set a) lux;Bool))`

#####super?
`(All [a] (-> (Set a) (Set a) lux;Bool))`

#####union
`(All [a] (-> (Set a) (Set a) (Set a)))`

#lux/data/sum






###Values
#####(either f g s)
`(All [a b c] (-> (-> a c) (-> b c) (| a b) c))`

#####(left value)
`(All [a b] (-> a (| a b)))`

#####(lefts es)
`(All [a b] (-> (lux;List (| a b)) (lux;List a)))`

#####(partition xs)
`(All [a b] (-> (lux;List (| a b)) [(lux;List a) (lux;List b)]))`

#####(right value)
`(All [a b] (-> b (| a b)))`

#####(rights es)
`(All [a b] (-> (lux;List (| a b)) (lux;List b)))`

#lux/data/text




###Structs
#####Text/Codec@Text
`(lux/control/codec;Codec lux;Text lux;Text)`

#####Text/Eq
`(lux/control/eq;Eq lux;Text)`

#####Text/Hash
`(lux/control/hash;Hash lux;Text)`

#####Text/Monoid
`(lux/control/monoid;Monoid lux;Text)`

#####Text/Ord
`(lux/control/ord;Ord lux;Text)`

###Values
#####(at idx x)
`(-> lux;Int lux;Text (lux;Maybe lux;Char))`

#####concat
`(-> (lux;List lux;Text) lux;Text)`

#####(contains? sub text)
`(-> lux;Text lux;Text lux;Bool)`

#####(empty? text)
`(-> lux;Text lux;Bool)`

#####(enclose [left right] content)
`(-> [lux;Text lux;Text] lux;Text lux;Text)`

#####(enclose' boundary content)
`(-> lux;Text lux;Text lux;Text)`

#####(ends-with? postfix x)
`(-> lux;Text lux;Text lux;Bool)`

#####(index-of pattern x)
`(-> lux;Text lux;Text (lux;Maybe lux;Int))`

#####(index-of' pattern from x)
`(-> lux;Text lux;Int lux;Text (lux;Maybe lux;Int))`

#####(join-with sep texts)
`(-> lux;Text (lux;List lux;Text) lux;Text)`

#####(last-index-of pattern x)
`(-> lux;Text lux;Text (lux;Maybe lux;Int))`

#####(last-index-of' pattern from x)
`(-> lux;Text lux;Int lux;Text (lux;Maybe lux;Int))`

#####(lower-case x)
`(-> lux;Text lux;Text)`

#####(replace pattern value template)
`(-> lux;Text lux;Text lux;Text lux;Text)`

#####(replace-once pattern value template)
`(-> lux;Text lux;Text lux;Text lux;Text)`

#####(size x)
`(-> lux;Text lux;Int)`

#####(split at x)
`(-> lux;Int lux;Text (lux;Maybe [lux;Text lux;Text]))`

#####(split-all-with token sample)
`(-> lux;Text lux;Text (lux;List lux;Text))`

#####split-lines
`(-> lux;Text (lux;List lux;Text))`

#####(split-with token sample)
`(-> lux;Text lux;Text (lux;Maybe [lux;Text lux;Text]))`

#####(starts-with? prefix x)
`(-> lux;Text lux;Text lux;Bool)`

#####(sub from to x)
`(-> lux;Int lux;Int lux;Text (lux;Maybe lux;Text))`

#####(sub' from x)
`(-> lux;Int lux;Text (lux;Maybe lux;Text))`

#####(trim x)
`(-> lux;Text lux;Text)`

#####(upper-case x)
`(-> lux;Text lux;Text)`

#lux/data/text/format


###Macros
#####<>
```
## Text interpolation as a macro.
(<> "Static part " (%t static) " doesn't match URI: " uri)
```



###Values
#####(%b value)
`(-> lux;Bool lux;Text)`

#####(%c value)
`(-> lux;Char lux;Text)`

#####(%i value)
`(-> lux;Int lux;Text)`

#####(%r value)
`(-> lux;Real lux;Text)`

#####(%t value)
`(-> lux;Text lux;Text)`

#lux/data/vector
###Types
#####Vector
```
(type: (Vector a)
  {#level Level
   #size lux;Int
   #root (Node a)
   #tail (Node a)})
```



###Structs
#####(Vector/Eq a/Eq)
`(All [a] (-> (lux/control/eq;Eq a) (lux/control/eq;Eq (Vector a))))`

###Values
#####(->List vec)
`(All [a] (-> (Vector a) (lux;List a)))`

#####(add val vec)
`(All [a] (-> a (Vector a) (Vector a)))`

#####(at idx vec)
`(All [a] (-> Index (Vector a) (lux;Maybe a)))`

#####empty
`Vector`

#####empty?
`(All [a] (-> (Vector a) lux;Bool))`

#####(member? a/Eq val vec)
`(All [a] (-> (lux/control/eq;Eq a) a (Vector a) lux;Bool))`

#####(pop vec)
`(All [a] (-> (Vector a) (Vector a)))`

#####(put idx val vec)
`(All [a] (-> Index a (Vector a) (lux;Maybe (Vector a))))`

#####size
`(All [a] (-> (Vector a) lux;Int))`

#lux/hack


###Macros
#####:!!
```
## Coerces the given expression to the type of whatever is expected.
(: Dinosaur (:!! (list 1 2 3)))
```

#####@
```
## Given some text, appends to it a prefix for identifying where the text comes from.
## For example:
(@ (<> "User: " user-id))

## Would be the same as:
(<> "[the-module,the-line,the-column] " (<> "User: " user-id))
```

#####debug-type-of
```
Logs the type of a local binding or a global def, at compile-time.
```

#####error
```
## Causes an error, with the given error message.
(error "OH NO!")
```

#####type-of
```
Given a local binding or a global def, looks-up and returns it's type.
```

#####undefined
```
## Meant to be used as a stand-in for functions with undefined implementations.
(def: (square x)
  (-> Int Int)
  (undefined))
```



###Values
#####(log! message)
`(-> lux;Text lux;Unit)`

#lux/host
###Types
#####BooleanArray
```
(type: BooleanArray
  (^ [Z))
```

#####ByteArray
```
(type: ByteArray
  (^ [B))
```

#####CharArray
```
(type: CharArray
  (^ [C))
```

#####DoubleArray
```
(type: DoubleArray
  (^ [D))
```

#####FloatArray
```
(type: FloatArray
  (^ [F))
```

#####IntArray
```
(type: IntArray
  (^ [I))
```

#####LongArray
```
(type: LongArray
  (^ [J))
```

#####ShortArray
```
(type: ShortArray
  (^ [S))
```

###Macros
#####!!!
```
## Takes a (Maybe ObjectType) and return a ObjectType.
## A #;None would gets translated in to a (null).
## Takes a (potentially null) object pointer and creates a (Maybe ObjectType) for it.
(!!! (??? (: java.lang.Thread (null))))

## =>
(null)

(!!! (??? "YOLO"))

## =>
## YOLO
```

#####???
```
## Takes a (potentially null) object pointer and creates a (Maybe ObjectType) for it.
(??? (: java.lang.Thread (null)))

## =>
#lux;None

(??? "YOLO")

## =>
(#lux;Some"YOLO")
```

#####@class
```
## Loads the class a a Class object.
(@class java.lang.String)
```

#####array
```
## Create an array of the given type, with the given size.
(array Object 10)
```

#####array-length
```
## Gives the length of an array.
(array-length my-array)
```

#####array-load
```
## Loads an element from an array.
(array-load 10 my-array)
```

#####array-store
```
## Stores an element into an array.
(array-store 10 my-object my-array)
```

#####class:
```
## Allows defining JVM classes in Lux code.
## For example:
(class: #final (JvmAsync A) []

  (#private resolved boolean)
  (#private datum A)
  (#private waitingList (java.util.List lux.Function))

  (#public new [] [] []
           (exec (:= .resolved false)
             (:= .waitingList (ArrayList/:new []))
             []))
  (#public resolve [] [(value A)] boolean
           (let [container (.new! [])]
             (synchronized _jvm_this
               (if .resolved
                 false
                 (exec (:= .datum value)
                   (:= .resolved true)
                   (let [sleepers .waitingList
                         sleepers-count (java.util.List/:size [] sleepers)]
                     (map (lambda [idx]
                            (let [sleeper (java.util.List/:get [(l2i idx)] sleepers)]
                              (Executor.execute [(@runnable (lux.Function.apply [(:! Object value)] sleeper))]
                                executor)))
                          (range 0 (dec (i2l sleepers-count)))))
                   (:= .waitingList (null))
                   true)))))
  (#public poll [] [] A
           .datum)
  (#public wasResolved [] [] boolean
           (synchronized _jvm_this
             .resolved))
  (#public waitOn [] [(callback lux.Function)] void
           (synchronized _jvm_this
             (exec (if .resolved
                     (lux.Function.apply [(:! Object .datum)] callback)
                     (:! Object (java.util.List/:add [callback] .waitingList)))
               [])))
  (#public #static make [A] [(value A)] (lux.concurrency.async.JvmAsync A)
           (let [container (.new! [])]
             (exec (.resolve! (:! (^ lux.concurrency.async.JvmAsync [Unit]) container) [(:! Unit value)])
               container))))

## The vector corresponds to parent interfaces.
## An optional super-class can be specified before the vector. If not specified, java.lang.Object will be assumed.
## Fields and methods defined in the class can be used with special syntax.
## For example:
## .resolved, for accessing the "resolved" field.
## (:= .resolved true) for modifying it.
## (.new! []) for calling the class's constructor.
## (.resolve! container [value]) for calling the "resolve" method.
```

#####do-to
```
## Call a variety of methods on an object; then return the object.
(do-to vreq
  (HttpServerRequest.setExpectMultipart [true])
  (ReadStream.handler [(object [(Handler Buffer)]
                          []
                          ((Handler A) handle [] [(buffer A)] void
                           (lux/codata/io;run(do IO/Monad
                                     [_ (write (Buffer.getBytes [] buffer) body)]
                                     (wrap [])))))])

  (ReadStream.endHandler [[(object [(Handler Void)]
                              []
                              ((Handler A) handle [] [(_ A)] void
                               (exec (do Async/Monad
                                       [#let [_ (lux/codata/io;run(close body))]
                                        response (handler (request$ vreq body))]
                                       (respond! response vreq))
                                 [])))]]))
```

#####instance?
```
## Checks whether an object is an instance of a particular class.
## Caveat emptor: Can't check for polymorphism, so avoid using parameterized classes.
(instance? String "YOLO")
```

#####interface:


#####jvm-import
```
## Allows importing JVM classes, and using them as types.
## Their methods, fields and enum options can also be imported.
## Also, classes which get imported into a module can also be referred-to with their short names in other macros that require JVM classes.
## Examples:
(jvm-import java.lang.Object
  (new [] [])
  (equals [] [Object] boolean)
  (wait [] [int] #io #try void))

## Special options can also be given for the return values.
## #? means that the values will be returned inside a Maybe type. That way, null becomes #;None.
## #try means that the computation might throw an exception, and the return value will be wrapped by the Error type.
## #io means the computation has side effects, and will be wrapped by the IO type.
## These options must show up in the following order [#io #try #?] (although, each option can be used independently).
(jvm-import java.lang.String
  (new [] [(Array byte)])
  (#static valueOf [] [char] String)
  (#static valueOf #as int-valueOf [] [int] String))

(jvm-import #long (java.util.List e)
  (size [] [] int)
  (get [] [int] e))

(jvm-import (java.util.ArrayList a)
  (toArray [T] [(Array T)] (Array T)))

## #long makes it so the class-type that is generated is of the fully-qualified name.
## In this case, it avoids a clash between the java.util.List type, and Lux's own List type.
(jvm-import java.lang.Character$UnicodeScript
  (#enum ARABIC CYRILLIC LATIN))

## All enum options to be imported must be specified.
(jvm-import #long (lux.concurrency.async.JvmAsync A)
  (resolve [] [A] boolean)
  (poll [] [] A)
  (wasResolved [] [] boolean)
  (waitOn [] [lux.Function] void)
  (#static make [A] [A] (JvmAsync A)))

## It should also be noted, the only types that may show up in method arguments or return values may be Java classes, arrays, primitives, void or type-parameters.
## Lux types, such as Maybe can't be named (otherwise, they'd be confused for Java classes).
## Also, the names of the imported members will look like ClassName::MemberName.
## E.g.:
(Object::new [])

(Object::equals [other-object] my-object)

(java.util.List/:size [] my-list)

Character$UnicodeScript::LATIN
```

#####null
```
## Null object pointer.
(null)
```

#####null?
```
## Test for null object pointer.
(null? (null))

## =>
true

(null? "YOLO")

## =>
false
```

#####object
```
## Allows defining anonymous classes.
## The 1st vector corresponds to parent interfaces.
## The 2nd vector corresponds to arguments to the super class constructor.
## An optional super-class can be specified before the 1st vector. If not specified, java.lang.Object will be assumed.
(object [java.lang.Runnable]
  []
  (java.lang.Runnable run [] [] void
                      (exec (do-something some-input)
                        [])))
```

#####synchronized
```
## Evaluates body, while holding a lock on a given object.
(synchronized object-to-be-locked
  (exec (do-something ...)
    (do-something-else ...)
    (finish-the-computation ...)))
```

#####try
```
## Covers the expression in a try-catch block.
## If it succeeds, you get (#;Right result).
## If it fails, you get (#;Left error+stack-traces-as-text).
(try (risky-computation input))
```

#####with-open
```
## Creates a local-binding with the desired resources, and runs the body (assumed to be in the IO type).
## Afterwards, closes all resources (assumed to be subclasses of java.io.Closeable), and returns the value resulting from running the body.
(with-open [my-res1 (res1-constructor ...)
            my-res2 (res1-constructor ...)]
  (do IO/Monad
    [foo (do-something my-res1)
     bar (do-something-else my-res2)]
    (do-one-last-thing foo bar)))
```



###Values
#####(c2b value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Byte
```
`(-> (^ java.lang.Character) (^ java.lang.Byte))`

#####(c2i value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Integer
```
`(-> (^ java.lang.Character) (^ java.lang.Integer))`

#####(c2l value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Long
```
`(-> (^ java.lang.Character) (^ java.lang.Long))`

#####(c2s value)
```
## Type converter.
## From:
java.lang.Character

## To:
java.lang.Short
```
`(-> (^ java.lang.Character) (^ java.lang.Short))`

#####(d2f value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Float
```
`(-> (^ java.lang.Double) (^ java.lang.Float))`

#####(d2i value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Integer
```
`(-> (^ java.lang.Double) (^ java.lang.Integer))`

#####(d2l value)
```
## Type converter.
## From:
java.lang.Double

## To:
java.lang.Long
```
`(-> (^ java.lang.Double) (^ java.lang.Long))`

#####(f2d value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Double
```
`(-> (^ java.lang.Float) (^ java.lang.Double))`

#####(f2i value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Integer
```
`(-> (^ java.lang.Float) (^ java.lang.Integer))`

#####(f2l value)
```
## Type converter.
## From:
java.lang.Float

## To:
java.lang.Long
```
`(-> (^ java.lang.Float) (^ java.lang.Long))`

#####(i2b value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Byte
```
`(-> (^ java.lang.Integer) (^ java.lang.Byte))`

#####(i2c value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Character
```
`(-> (^ java.lang.Integer) (^ java.lang.Character))`

#####(i2d value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Double
```
`(-> (^ java.lang.Integer) (^ java.lang.Double))`

#####(i2f value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Float
```
`(-> (^ java.lang.Integer) (^ java.lang.Float))`

#####(i2l value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Long
```
`(-> (^ java.lang.Integer) (^ java.lang.Long))`

#####(i2s value)
```
## Type converter.
## From:
java.lang.Integer

## To:
java.lang.Short
```
`(-> (^ java.lang.Integer) (^ java.lang.Short))`

#####(l2d value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Double
```
`(-> (^ java.lang.Long) (^ java.lang.Double))`

#####(l2f value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Float
```
`(-> (^ java.lang.Long) (^ java.lang.Float))`

#####(l2i value)
```
## Type converter.
## From:
java.lang.Long

## To:
java.lang.Integer
```
`(-> (^ java.lang.Long) (^ java.lang.Integer))`

#####(throwable->text t)
`(-> (^ java.lang.Throwable) lux;Text)`

#lux/math


###Macros
#####infix




###Values
#####(->degrees n)
`(-> lux;Real lux;Real)`

#####(->radians n)
`(-> lux;Real lux;Real)`

#####(acos n)
`(-> lux;Real lux;Real)`

#####(asin n)
`(-> lux;Real lux;Real)`

#####(atan n)
`(-> lux;Real lux;Real)`

#####(atan2 param subject)
`(-> lux;Real lux;Real lux;Real)`

#####(cbrt n)
`(-> lux;Real lux;Real)`

#####(ceil n)
`(-> lux;Real lux;Int)`

#####(cos n)
`(-> lux;Real lux;Real)`

#####(cosh n)
`(-> lux;Real lux;Real)`

#####e
`lux;Real`

#####(exp n)
`(-> lux;Real lux;Real)`

#####(floor n)
`(-> lux;Real lux;Int)`

#####(gcd a b)
```
Greatest Common Divisor.
```
`(-> lux;Int lux;Int lux;Int)`

#####(lcm x y)
```
Least Common Multiple.
```
`(-> lux;Int lux;Int lux;Int)`

#####(log n)
`(-> lux;Real lux;Real)`

#####pi
`lux;Real`

#####(pow param subject)
`(-> lux;Real lux;Real lux;Real)`

#####(round n)
`(-> lux;Real lux;Int)`

#####(sin n)
`(-> lux;Real lux;Real)`

#####(sinh n)
`(-> lux;Real lux;Real)`

#####(sqrt n)
`(-> lux;Real lux;Real)`

#####(tan n)
`(-> lux;Real lux;Real)`

#####(tanh n)
`(-> lux;Real lux;Real)`

#####tau
`lux;Real`

#lux/meta


###Macros
#####with-gensyms
```
## Creates new symbols and offers them to the body expression.
(syntax: #export (synchronized lock body)
  (with-gensyms [g!lock g!body g!_]
    (wrap (list (` (let [(~ g!lock) (~ lock)
                         (~ g!_) (lux;_jvm_monitorenter(~ g!lock))
                         (~ g!body) (~ body)
                         (~ g!_) (lux;_jvm_monitorexit(~ g!lock))]
                     (~ g!body)))))))
```

###Structs
#####Lux/Applicative
`(lux/control/applicative;Applicative lux;Lux)`

#####Lux/Functor
`(lux/control/functor;Functor lux;Lux)`

#####Lux/Monad
`(lux/control/monad;Monad lux;Lux)`

###Values
#####(def-meta [v-prefix v-name])
`(-> lux;Ident (lux;Lux (lux;Maybe lux;DefData)))`

#####(defs module-name)
`(-> lux;Text (lux;Lux (lux;List [lux;Text lux;DefData])))`

#####(doc meta)
`(-> lux;DefMeta (lux;Maybe lux;Text))`

#####export?
`(-> lux;DefMeta lux;Bool)`

#####(exports module-name)
`(-> lux;Text (lux;Lux (lux;List [lux;Text lux;DefData])))`

#####(fail msg)
`(All [a] (-> lux;Text (lux;Lux a)))`

#####(find-in-defs name)
`(-> lux;Ident lux;Compiler (lux;Maybe lux;Type))`

#####(find-in-env name)
`(-> lux;Text lux;Compiler (lux;Maybe lux;Type))`

#####(find-macro ident)
`(-> lux;Ident (lux;Lux (lux;Maybe lux;Macro)))`

#####(find-module name)
`(-> lux;Text (lux;Lux lux;Module))`

#####(find-type name)
`(-> lux;Ident (lux;Lux lux;Type))`

#####(find-var-type name)
`(-> lux;Ident (lux;Lux lux;Type))`

#####(flag-set? flag-name meta)
`(-> lux;Ident lux;DefMeta lux;Bool)`

#####(func-args meta)
`(-> lux;DefMeta (lux;List lux;Text))`

#####(gensym prefix)
`(-> lux;Text (lux;Lux lux;AST))`

#####(get-bool-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Bool))`

#####(get-char-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Char))`

#####get-cursor
`(lux;Lux lux;Cursor)`

#####(get-dict-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe (lux;List [lux;Text lux;DefMetaValue])))`

#####get-expected-type
`(lux;Lux lux;Type)`

#####(get-ident-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Ident))`

#####(get-int-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Int))`

#####(get-list-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe (lux;List lux;DefMetaValue)))`

#####(get-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;DefMetaValue))`

#####get-module-name
`(lux;Lux lux;Text)`

#####(get-real-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Real))`

#####(get-text-meta tag meta)
`(-> lux;Ident lux;DefMeta (lux;Maybe lux;Text))`

#####hidden?
`(-> lux;DefMeta lux;Bool)`

#####(imported-modules module-name)
`(-> lux;Text (lux;Lux (lux;List lux;Text)))`

#####(macro-expand syntax)
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

#####(macro-expand-1 token)
`(-> lux;AST (lux;Lux lux;AST))`

#####(macro-expand-all syntax)
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

#####(macro-expand-once syntax)
`(-> lux;AST (lux;Lux (lux;List lux;AST)))`

#####macro?
`(-> lux;DefMeta lux;Bool)`

#####(module-exists? module)
`(-> lux;Text (lux;Lux lux;Bool))`

#####modules
`(lux;Lux (lux;List lux;Text))`

#####(normalize ident)
`(-> lux;Ident (lux;Lux lux;Ident))`

#####(run compiler action)
`(All [a] (-> lux;Compiler (lux;Lux a) (lux/data/error;Error a)))`

#####(run' compiler action)
`(All [a] (-> lux;Compiler (lux;Lux a) (lux/data/error;Error [lux;Compiler a])))`

#####sig?
`(-> lux;DefMeta lux;Bool)`

#####struct?
`(-> lux;DefMeta lux;Bool)`

#####(tags-for [module name])
`(-> lux;Ident (lux;Lux (lux;Maybe (lux;List lux;Ident))))`

#####(type-args meta)
`(-> lux;DefMeta (lux;List lux;Text))`

#####type-rec?
`(-> lux;DefMeta lux;Bool)`

#####type?
`(-> lux;DefMeta lux;Bool)`

#####(||^ left right)
`(All [a] (-> (lux;Lux a) (lux;Lux a) (lux;Lux a)))`

#lux/meta/ast




###Structs
#####AST/Eq
`(lux/control/eq;Eq lux;AST)`

###Values
#####(bool x)
`(-> lux;Bool lux;AST)`

#####(char x)
`(-> lux;Char lux;AST)`

#####(encode-ast ast)
`(-> lux;AST lux;Text)`

#####(form x)
`(-> (lux;List lux;AST) lux;AST)`

#####(int x)
`(-> lux;Int lux;AST)`

#####(local-symbol name)
`(-> lux;Text lux;AST)`

#####(local-tag name)
`(-> lux;Text lux;AST)`

#####(real x)
`(-> lux;Real lux;AST)`

#####(record x)
`(-> (lux;List [lux;AST lux;AST]) lux;AST)`

#####(symbol x)
`(-> lux;Ident lux;AST)`

#####(tag x)
`(-> lux;Ident lux;AST)`

#####(text x)
`(-> lux;Text lux;AST)`

#####(tuple x)
`(-> (lux;List lux;AST) lux;AST)`

#lux/meta/poly
###Types
#####Env
```
(type: Env
  (lux/data/dict;Dict lux;Int lux;AST))
```

#####Matcher
```
(type: (Matcher a)
  (-> lux;Type (lux;Lux a)))
```

###Macros
#####derived:


#####poly:




###Values
#####(apply^ :type:)
`(Matcher [lux;Type (lux;List lux;Type)])`

#####(bool^ :type:)
`(Matcher lux;Unit)`

#####(bound^ env :type:)
`(-> Env (Matcher lux;AST))`

#####(char^ :type:)
`(Matcher lux;Unit)`

#####(extend-env type-func type-vars env)
`(-> lux;AST (lux;List lux;AST) Env Env)`

#####(int^ :type:)
`(Matcher lux;Unit)`

#####(list^ :type:)
`(Matcher lux;Type)`

#####(maybe^ :type:)
`(Matcher lux;Type)`

#####(polymorphic^ :type:)
`(Matcher [lux;Int lux;Type])`

#####(prod+^ :type:)
`(Matcher (lux;List lux;Type))`

#####(prod^ :type:)
`(Matcher [lux;Type lux;Type])`

#####(real^ :type:)
`(Matcher lux;Unit)`

#####(record^ :type:)
`(Matcher [(lux;List lux;AST) (lux;List [lux;Ident lux;Type])])`

#####(sum+^ :type:)
`(Matcher (lux;List lux;Type))`

#####(sum^ :type:)
`(Matcher [lux;Type lux;Type])`

#####(tagged^ :type:)
`(Matcher [(lux;List lux;Ident) lux;Type])`

#####(text^ :type:)
`(Matcher lux;Unit)`

#####(tuple^ :type:)
`(Matcher [(lux;List lux;AST) (lux;List lux;Type)])`

#####unit^
`(Matcher lux;Unit)`

#####(variant^ :type:)
`(Matcher [(lux;List lux;AST) (lux;List [lux;Ident lux;Type])])`

#lux/meta/syntax
###Types
#####Syntax
```
(type: (Syntax a)
  (-> (lux;List lux;AST) (lux/data/error;Error [(lux;List lux;AST) a])))
```

###Macros
#####syntax:
```
## A more advanced way to define macros than macro:.
## The inputs to the macro can be parsed in complex ways through the use of syntax parsers.
## The macro body is also (implicitly) run in the Lux/Monad, to save some typing.
## Also, the compiler state can be accessed through the *state* binding.
(syntax: #export (object [#let [imports (class-imports *state*)]]
                   [#let [class-vars (list)]]
                   [super (?^ (super-class-decl^ imports class-vars))]
                   [interfaces (tuple^ (*^ (super-class-decl^ imports class-vars)))]
                   [constructor-args (constructor-args^ imports class-vars)]
                   [methods (*^ (overriden-method-def^ imports))])
  (let [def-code ($_ Text/++ "anon-class:"
                     (spaced (list (super-class-decl$ (? object-super-class super))
                                   (with-brackets (spaced (map super-class-decl$ interfaces)))
                                   (with-brackets (spaced (map constructor-arg$ constructor-args)))
                                   (with-brackets (spaced (map (method-def$ id) methods))))))]
    (wrap (list (` (lux;_lux_proc["jvm" (~ (lux/meta/ast;textdef-code))] []))))))
```

###Structs
#####Syntax/Applicative
`(lux/control/applicative;Applicative Syntax)`

#####Syntax/Functor
`(lux/control/functor;Functor Syntax)`

#####Syntax/Monad
`(lux/control/monad;Monad Syntax)`

###Values
#####(&^ p1 p2)
```
Sequencing combinator.
```
`(All [a b] (-> (Syntax a) (Syntax b) (Syntax [a b])))`

#####(*^ p)
```
0-or-more combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;List a))))`

#####(+^ p)
```
1-or-more combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;List a))))`

#####(?^ p)
```
Optionality combinator.
```
`(All [a] (-> (Syntax a) (Syntax (lux;Maybe a))))`

#####(assert^ v message)
`(-> lux;Bool lux;Text (Syntax lux;Unit))`

#####(at-least^ n p)
`(All [a] (-> lux;Int (Syntax a) (Syntax (lux;List a))))`

#####(at-most^ n p)
`(All [a] (-> lux;Int (Syntax a) (Syntax (lux;List a))))`

#####(between^ from to p)
`(All [a] (-> lux;Int lux;Int (Syntax a) (Syntax (lux;List a))))`

#####(bool!^ v)
`(-> lux;Bool (Syntax lux;Unit))`

#####(bool?^ v)
`(-> lux;Bool (Syntax lux;Bool))`

#####bool^
`(Syntax lux;Bool)`

#####(char!^ v)
`(-> lux;Char (Syntax lux;Unit))`

#####(char?^ v)
`(-> lux;Char (Syntax lux;Bool))`

#####char^
`(Syntax lux;Char)`

#####(default^ value parser)
```
If the given parser fails, returns the default value.
```
`(All [a] (-> a (Syntax a) (Syntax a)))`

#####end!^
```
Ensures there are no more inputs.
```
`(Syntax lux;Unit)`

#####end?^
```
Checks whether there are no more inputs.
```
`(Syntax lux;Bool)`

#####(exactly^ n p)
`(All [a] (-> lux;Int (Syntax a) (Syntax (lux;List a))))`

#####(fail^ message)
`(All [a] (-> lux;Text (Syntax a)))`

#####(form^ p)
`(All [a] (-> (Syntax a) (Syntax a)))`

#####id^
```
Just returns the next input without applying any logic.
```
`(Syntax lux;AST)`

#####(int!^ v)
`(-> lux;Int (Syntax lux;Unit))`

#####(int?^ v)
`(-> lux;Int (Syntax lux;Bool))`

#####int^
`(Syntax lux;Int)`

#####local-symbol^
`(Syntax lux;Text)`

#####local-tag^
`(Syntax lux;Text)`

#####nat^
`(Syntax lux;Int)`

#####(not^ p)
`(All [a] (-> (Syntax a) (Syntax lux;Unit)))`

#####(real!^ v)
`(-> lux;Real (Syntax lux;Unit))`

#####(real?^ v)
`(-> lux;Real (Syntax lux;Bool))`

#####real^
`(Syntax lux;Real)`

#####(record^ p)
`(All [a] (-> (Syntax a) (Syntax a)))`

#####(run p tokens)
`(All [a] (-> (Syntax a) (lux;List lux;AST) (lux/data/error;Error [(lux;List lux;AST) a])))`

#####(sep-by^ sep p)
```
Parsers instances of 'p' that are separated by instances of 'sep'.
```
`(All [a b] (-> (Syntax b) (Syntax a) (Syntax (lux;List a))))`

#####(symbol!^ v)
`(-> lux;Ident (Syntax lux;Unit))`

#####(symbol?^ v)
`(-> lux;Ident (Syntax lux;Bool))`

#####symbol^
`(Syntax lux;Ident)`

#####(tag!^ v)
`(-> lux;Ident (Syntax lux;Unit))`

#####(tag?^ v)
`(-> lux;Ident (Syntax lux;Bool))`

#####tag^
`(Syntax lux;Ident)`

#####(text!^ v)
`(-> lux;Text (Syntax lux;Unit))`

#####(text?^ v)
`(-> lux;Text (Syntax lux;Bool))`

#####text^
`(Syntax lux;Text)`

#####(tuple^ p)
`(All [a] (-> (Syntax a) (Syntax a)))`

#####(|^ p1 p2)
```
Heterogeneous alternative combinator.
```
`(All [a b] (-> (Syntax a) (Syntax b) (Syntax (| a b))))`

#####(||^ pl pr)
```
Homogeneous alternative combinator.
```
`(All [a] (-> (Syntax a) (Syntax a) (Syntax a)))`

#lux/meta/type




###Structs
#####Type/Eq
`(lux/control/eq;Eq lux;Type)`

###Values
#####(->AST type)
`(-> lux;Type lux;AST)`

#####(apply-type type-fun param)
`(-> lux;Type lux;Type (lux;Maybe lux;Type))`

#####(encode-type type)
`(-> lux;Type lux;Text)`

#####(flatten-apply type)
`(-> lux;Type [lux;Type (lux;List lux;Type)])`

#####(flatten-function type)
`(-> lux;Type [lux;Type (lux;List lux;Type)])`

#####(flatten-prod type)
`(-> lux;Type (lux;List lux;Type))`

#####(flatten-sum type)
`(-> lux;Type (lux;List lux;Type))`

#####(un-alias type)
`(-> lux;Type lux;Type)`

#####(un-name type)
`(-> lux;Type lux;Type)`

#lux/pipe


###Macros
#####!>
```
## Loops for pipes.
## Both the testing and calculating steps are pipes and must be given inside tuples.
(|> 1
    (!> [(< 10)]
        [inc]))
```

#####%>
```
## Monadic pipes.
## Each steps in the monadic computation is a pipe and must be given inside a tuple.
(|> 5
    (%> Id/Monad
        [(* 3)]
        [(+ 4)]
        [inc]))
```

#####?>
```
## Branching for pipes.
## Both the tests and the bodies are piped-code, and must be given inside a tuple.
## If a last else-pipe isn't given, the piped-argument will be used instead.
(|> 5
    (?> [even?] [(* 2)]
        [odd?] [(* 3)]
        [(_> -1)]))
```

#####@>
```
## Gives the name '@' to the piped-argument, within the given expression.
(|> 5
    (@> (+ @ @)))
```

#####_>
```
## Ignores the piped argument, and begins a new pipe.
(|> 20
    (* 3)
    (+ 4)
    (_> 0 inc))
```

#####case>
```
## Pattern-matching for pipes.
## The bodies of each branch are NOT pipes; just regular values.
(|> 5
    (case> 0 "zero"
           1 "one"
           2 "two"
           3 "three"
           4 "four"
           5 "five"
           6 "six"
           7 "seven"
           8 "eight"
           9 "nine"
           _ "???"))
```





#lux/test
###Types
#####Test
```
(type: (Test a)
  (lux/concurrency/async;Async (lux/data/error;Error a)))
```

###Macros
#####match
```
## Runs an expression and pattern-matches against it using the given pattern.
## If the pattern-matching succeeds, the test succeeds.
(match 15 (|> 5
              (?> [even?] [(* 2)]
                  [odd?] [(* 3)])))
```

#####match+
```
## Same as "match", but the expression/source is expected to be of type (Test a).
## That is, it's asynchronous and it may fail.
## If, however, it succeeds, it's value will be pattern-matched against.
(match+ 5 (commit (do STM/Monad
                    [_ (write 5 _var)
                     value (read _var)]
                    (wrap (#lux;Rightvalue)))))
```

#####run-tests
```
## Runs all the tests defined on the current module, and in all imported modules.
(run-tests)
```

#####should-fail
```
Verifies that a (Error a) computation fails.
```

#####should-pass
```
Verifies that a (Error a) computation succeeds/passes.
```

#####test-all
```
## Given a sequence of tests, runs them all sequentially, and succeeds if the all succeed.
(test: "lux/pipe exports"
  (test-all (match 1 (|> 20
                         (* 3)
                         (+ 4)
                         (_> 0 inc)))
            (match 10 (|> 5
                          (@> (+ @ @))))
            (match 15 (|> 5
                          (?> [even?] [(* 2)]
                              [odd?] [(* 3)]
                              [(_> -1)])))))
```

#####test:
```
## Macro for definint tests.
(test: "lux/pipe exports"
  (test-all (match 1 (|> 20
                         (* 3)
                         (+ 4)
                         (_> 0 inc)))
            (match 10 (|> 5
                          (@> (+ @ @))))
            (match 15 (|> 5
                          (?> [even?] [(* 2)]
                              [odd?] [(* 3)]
                              [(_> -1)])))))
```

###Structs
#####Test/Applicative
`(lux/control/applicative;Applicative Test)`

#####Test/Functor
`(lux/control/functor;Functor Test)`

#####Test/Monad
`(lux/control/monad;Monad Test)`

###Values
#####(->Test async)
`(All [a] (-> (lux/concurrency/async;Async a) (Test a)))`

#####(assert test message)
`(-> lux;Bool lux;Text (Test lux;Unit))`

#####(fail message)
`(All [a] (-> lux;Text (Test a)))`

#####(is test-result error-message)
`(-> lux;Bool lux;Text (Test lux;Unit))`
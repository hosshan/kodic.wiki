##1 Introduction
  This is Kotlin lang coding styles. And some Android coding style in Kotlin.

###1.1 Difinction
  Kotlin Version: 1.0.0beta1103

##2 Formatting

##3 Naming

##4 Programming Practice

##5.Naming(命名）

###5.1 Package Name(パッケージ名)
Package names are all lowercase, with consecutive words simply concatenated together.
And child package dividing of role.

- lowercase

```example
// Good
com.example.hogefuga

// Bad
com.example.hogeFuga

com.example.hoge_fuga
```

###5.2 Class Name(クラス名)
Class names are written in UpperCamelCase. 

Class names are typically nouns or noun phrases.
Interface and Open Class names may also be nouns or noun phrases, but may sometimes be adjectives or adjective phrases instead.

There are no specific rules or even well­established conventions for naming annotation types and subclass.

Test classes are name starting the name of the class they are testing, and ending with Test.
Activity classes are name starting the name of the class, and ending Activity.
And if "open" sublass are name starting adjective phrases, not "open" subclass are name starting noun phrases.

- UpperCamelCase
- nouns

```example
// Good
Charactor
ImmutableList (this is subclass for list class)
List
Readable
HashText (test class)

// Bad
Move
Is
```

###5.3 Method Name(メソッド名)
Method names are written in lowerCamelCase.

Method names are typically verbs or verb phrases, but return boolean value method are typically "is" + parameter name.

- lowerCamelCase
- verbs

```example
// Good
stop
clickButton

// Bad
carStop(not stating verb)
```

###5.4 Companion-Object Constant field
Constant names use CONSTANT_CASE : all uppercase letters, with words separated by underscores. But what is a constant, exactly?

Every constant is a "companion object constant val field", but not all static final fields are constants.

- CONSTANT_CASE(All upper snake case)

```example
// Constants
companion object {
	constant val NUMBER: Int = 5
	constant val NAMES: ImmutableList<String> = ImmutableList.of("Ed", "Ann")
}
```

###5.5 Companion-Object var field
Non­constant field names (static or otherwise) are written in lowerCamelCase.

###5.6 Parameter names
Parameter names are written in lowerCamelCase.
One­character parameter names should be avoided.

###5.7 Local variable names
Local variable names are written in lowerCamelCase, and can be abbreviated more liberally than other types of names.
However, one­character names should be avoided, except for temporary and looping variables.

###5.8 Type variable names
Each type variable is named in one of two styles:
- A single capital letter, optionally followed by a single numeral (such as E , T , X , T2 )
- A name in the form used for classes, followed by the capital letter T.

```example
// Good
RequestT
FooBarT
```

##Reference

- [Google Java Style](https://google.github.io/styleguide/javaguide.html)

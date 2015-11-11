##1 Introduction
  This is Kotlin lang coding styles. And some Android coding style in Kotlin.

###1.1 Policy
Kotlinのすっきり書ける良さと、Javaの型など抑えるべきところは抑えた、カジュアルな書き方を目指す。

###1.2 Difinction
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

##6 Programming Practices

###6.1 annotation and symbol
When write annotation and symbol your function, non annotation symbol written single line, some annotation written multiline.
Please write third party annotations multiline sepalating.

```example
// Good
@Test    // library 2
@Example // library 1
override private fun actionExample() {
	...
}

// Good
@Someone @Anyone    // library 1 library 1
override private fun actionExample() {
	...
}

// Bad
@Example @Test    // library 1 // library 2
override 
private fun actionExample() {
	...
}
```

###6.2 override always used
A function is marked with the override whenever it is legal.  This includes a class function overriding a superclass function, a class function implementing an interface function, and an interface function respecifying a superinterface function

###6.3 single line return value function
値を返す、一行で書けるような関数の場合、{}を用いずに=を用いて記述する。
また、この時には返り値の型を指定しないようにする。

If single line return value function, using "=".

```example
// Good
fun add(a: Int, b: Int) = a + b

// Bad
fun add(a: Int, b:Int): Int {
	return a+b
}
```

###6.4 when-case return value
whenで、caseによって値を返す場合、{}を用いずに=を用いて記述する。

```example
// Good
val name: String = when(animal) {
	case Cat -> "cat"
	case Dog -> "dog"
	else -> null
}

// Bad
val name: String = when(animal) {
	case Cat -> {
		"cat"
	}
	case Dog -> {
		"dog"
	}
	else -> {
		null
	}
}
```

###6.5 it always used
引数においてitを使用できる際は、必ずitを使用するようにする。

###6.6 nonnull members always used Delegates.notNull
Nullが入ることのない値は、絶対にOptional型にせず。Delegates.notNull()を使用して、必ず型を守る形にする。

##Reference

- [Google Java Style](https://google.github.io/styleguide/javaguide.html)

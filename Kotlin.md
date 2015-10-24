## Kotlin参考ソース
- [公式サイト](https://kotlinlang.org/)
- [Document PDF](https://kotlinlang.org/docs/kotlin-docs.pdf)
- [Source Code](https://github.com/JetBrains/kotlin)
- Kotlin is new Hope
    - [SpeakerDec1](https://realm.io/news/droidcon-michael-pardo-kotlin/)
    - [Presentation2](https://speakerdeck.com/pardom/kotlin-new-hope-in-a-java-6-wasteland)
- [Jet Brains Workshop](https://github.com/JetBrains/workshop-jb)
- [日本語プレゼンテーション](http://sssslide.com/speakerdeck.com/ntaro/xin-yan-yu-kotlindeandroidpuroguramingu-number-droidkaigi)

## 綺麗な内部コード

fのUtil実装。

```
/**
 * Calls the specified function [f] and returns its result.
 */
public inline fun <R> run(f: () -> R): R = f()

/**
 * Calls the specified function [f] with `this` value as its receiver and returns its result.
 */
public inline fun <T, R> T.run(f: T.() -> R): R = f()

/**
 * Calls the specified function [f] with the given [receiver] as its receiver and returns its result.
 */
public inline fun <T, R> with(receiver: T, f: T.() -> R): R = receiver.f()

/**
 * Calls the specified function [f] with `this` value as its receiver and returns `this` value.
 */
public inline fun <T> T.apply(f: T.() -> Unit): T { f(); return this }

/**
 * Calls the specified function [f] with `this` value as its argument and returns its result.
 */
public inline fun <T, R> T.let(f: (T) -> R): R = f(this)
```

[source](https://github.com/JetBrains/kotlin/blob/master/libraries/stdlib/src/kotlin/util/Standard.kt#L47)

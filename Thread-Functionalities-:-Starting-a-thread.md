
**code**
```kotlin
fun main(args: Array<String>) {

    println("<---------------Start of execution--------------->")

    val runnable = Runnable {
        println("Runnable is running in {${Thread.currentThread().name}}")
    }

    val thread = Thread(runnable)
    thread.name = "My-Thread-Name"
    thread.start()

    thread.join()

    println("<---------------End of execution----------------->")
    
}
```

**Output**
```kotlin
<---------------Start of execution--------------->
Runnable is running in {My-Thread-Name}
<---------------End of execution----------------->
```
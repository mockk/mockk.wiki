# MockK development wiki

![Keboard](https://mockk.io/doc/keyboard.jpg)

Fresh development setup
* Clone repo by executing `git clone git@github.com:mockk/mockk.git`
* [Optional] Install [Android SDK](https://developer.android.com/about/versions/11/setup-sdk) and [Android NDK](https://developer.android.com/studio/projects/install-ndk)
* Build project by executing `./gradlew` build or use IntelliJ IDEA integrated tools to build and test

To run all tests, execute:
```sh
./gradlew test
```
or to run a specific test:
```sh
./gradlew :mock-jvm:test --tests "io.mockk.gh*"
```
This will run all tests of project _mock-jvm_ that are in package _io.mockk.gh_
For more rules you can reference [Gradle docs](https://docs.gradle.org/current/userguide/java_testing.html#simple_name_pattern)

## Troubleshooting

With few known approaches troubleshooting may be a lot easier.

### Transformation dumping

To see results of class transformation(and untransformation) add following system variable: 
```
java  -Dio.mockk.classdump.path=some-directory ...
```
After running your code transformed class files should appear in `some-directory`.

### Enabling trace logs

Put `logback-test.xml` in your resources(`test-resources`) folder:

```
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <statusListener class="ch.qos.logback.core.status.NopStatusListener"/>

    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>
                %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
            </Pattern>
        </layout>
    </appender>

    <root level="trace">
        <appender-ref ref="STDOUT"/>
    </root>

</configuration>
```

### Accessing information in IDEA Debugger

#### Mock to stub map

```
((MockKGateway.implementation() as JvmMockKGateway).stubRepo.stubs as JvmWeakConcurrentMap).map
```

This particular gives access to all stubs, but you may access different other objects from `JvmMockKGateway`

#### Proxy maker object

```
(((MockKGateway.implementation() as JvmMockKGateway).mockFactory as JvmMockFactory).proxyMaker as io.mockk.proxy.jvm.ProxyMaker)
```

#### Dispatcher object

```
Class.forName("io.mockk.proxy.jvm.dispatcher.JvmMockKDispatcher").getDeclaredFields()[0].apply{ isAccessible = true }.get(Class.forName("io.mockk.proxy.jvm.dispatcher.JvmMockKDispatcher"))
```

![Handlers in watch](https://mockk.io/wiki/dispatcher-handlers.png)

#### Self call eliminator object

```
(Class.forName("io.mockk.proxy.jvm.advice.SelfCallEliminator").declaredFields[0].apply { isAccessible = true }.get(Class.forName("io.mockk.proxy.jvm.advice.SelfCallEliminator")) as ThreadLocal<*>).get()
```

## Topics

 * Basics
   * [DSL, Gateway & Agent layers 14:13](https://youtu.be/NZnfpeiBDFA)
   * [Mock creation - basic flow 21:14](https://youtu.be/JD1ox-yH73g)
   * [Mock creation - inlining 29:32](https://youtu.be/9rxw6BEWo-4)
   * Mock creation: subclass instrumentation
   * Mock creation: instantiation
   * Mock creation: cancellation
   * (MockK/SpyK creation)
   * mockkObject, mockkStatic, mockkConstructor
   * Mocking by annotation
   * Tests(prinicples & layout)
 * Code transformation
   * ByteBuddy inlining
   * ByteBuddy subclassing
   * DEX Maker inlining
   * DEX Maker subclassing
 * Call recording
   * Recording states
   * Signatures
   * Autohinting
   * Chain detection
 * Verification 
   * verify
   * verifyAll
   * verifyOrder
   * verifySequence
   * verify(timeout=X)


## Main modules

### JVM

 * ***io.mockk:mockk*** (mockk/jvm)<br/>JVM MockK implementation
   * ***io.mockk:mockk-dsl-jvm*** (dsk/jvm)<br/>JVM support functions for DSL
   * ***io.mockk:mockk-common*** (mockk/common)<br/>common MockK implementation
     * ***io.mockk:mockk-dsl*** (dsl/common)<br/>common MockK DSL interface
   * ***io.mockk:mockk-agent-jvm*** (agennt/jvm)<br/>call interception for JVM
     * ***io.mockk:mockk-agent-common*** (agent/common)<br/>common call interception code(Android and JVM)
     * ***io.mockk:mockk-agent-api*** (agent/common)<br/>common API(Android and JVM) for call interception
     * ***org.objenesis:objenesis*** (2.6)<br/>library to instantiate objects
     * ***net.bytebuddy:byte-buddy*** (1.9.3)<br/>library to modify byte-code
     * ***net.bytebuddy:byte-buddy-agent*** (1.9.3)<br/>library to modify byte-code on flight

### Android instrumented tests

 * ***io.mockk:mockk-android*** (mockk/android)<br/>Android implementation is based on JVM(with JVM agent exclusion)
   * ***io.mockk:mockk*** (mockk/jvm)<br/>JVM MockK implementation
     * ***io.mockk:mockk-common*** (mockk/common)<br/>common MockK implementation
       * ***io.mockk:mockk-dsl*** (dsl/common)<br/>common MockK DSL interface
     * ***io.mockk:mockk-dsl-jvm*** (dsl/jvm)<br/>JVM support functions for DSL
   * ***io.mockk:mockk-agent-android*** (agent/android)<br/>call interception for Android (drop-in replacement for mockk-agent-jvm)
     * ***io.mockk:mockk-agent-common*** (agent/common)<br/>common call interception code(Android and JVM)
     * ***io.mockk:mockk-agent-api*** (agent/common)<br/>common API(Android and JVM) for call interception
     * ***org.objenesis:objenesis*** (2.6)<br/>library to instantiate objects
     * ***com.linkedin.dexmaker:dexmaker*** (2.12.1)<br/>library to modify dex-code


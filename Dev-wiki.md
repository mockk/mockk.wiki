## Main modules

### JVM

 * io.mockk:mockk - JVM MockK implementation
   * io.mockk:mockk-dsl-jvm - JVM support functions for DSL
   * io.mockk:mockk-common - common MockK implementation
     * io.mockk:mockk-dsl - common MockK DSL interface
   * io.mockk:mockk-agent-jvm - call interception for JVM
     * io.mockk:mockk-agent-common - common call interception(Android and JVM)
     * io.mockk:mockk-agent-api - common API(Android and JVM) for call interception
     * org.objenesis:objenesis (2.6) - library to instantiate objects
     * net.bytebuddy:byte-buddy (1.9.3) - library to modify byte-code
     * net.bytebuddy:byte-buddy-agent (1.9.3) - library to modify byte-code on flight

### Android instrumented tests

 * io.mockk:mockk-android - Android implementation is based on JVM(with JVM agent exclusion)
   * io.mockk:mockk - JVM MockK implementation
     * io.mockk:mockk-common - common MockK implementation 
       * io.mockk:mockk-dsl - common MockK DSL interface
     * io.mockk:mockk-dsl-jvm - JVM support functions for DSL
   * io.mockk:mockk-agent-android - call interception for Android (drop-in replacement for mockk-agent-jvm)
     * io.mockk:mockk-agent-api - call interception for JVM
     * io.mockk:mockk-agent-common - common API(Android and JVM) for call interception
     * org.objenesis:objenesis (2.6) - library to instantiate objects
     * com.linkedin.dexmaker:dexmaker (2.12.1) - library to modify dex-code

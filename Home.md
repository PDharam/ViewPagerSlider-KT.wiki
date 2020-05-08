Welcome to the ViewPagerSlider-KT wiki!

We used coil library to load images from network.

1.Coil Library Setup.
gradle.build
**Add Dependency: **
implementation("io.coil-kt:coil:0.9.1")

**Add following code snippet: **
compileOptions {
    sourceCompatibility = 1.8
    targetCompatibility = 1.8
}
**for kotlin only**
kotlinOptions {
    jvmTarget = JavaVersion.VERSION_1_8.toString()
}

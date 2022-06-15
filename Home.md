# Auto generate a gradle-plugin properties file on META-INF/gradle-plugins/xxx.properties

## gradle version >7.0 ,setting.gradle
`dependencyResolutionManagement {
    repositories {
        maven { url 'https://jitpack.io' }
}
}`
## gradle version <7.0,bulid.gradle
`allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}`
` compileOnly 'com.github.avans16:AutoGradlePluginProperties:1.0-r1'
  annotationProcessor 'com.github.avans16:AutoGradlePluginProperties:1.0-r1'`



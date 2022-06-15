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

***
* `compileOnly 'com.github.avans16:AutoGradlePluginProperties:1.0-r1'`
*  if is android project
  `annotationProcessor 'com.github.avans16:AutoGradlePluginProperties:1.0-r1'`
*  if language is kotlin
`apply plugin 'kotlin-kapt' and 
 kapt 'com.github.avans16:AutoGradlePluginProperties:1.0-r1'`

**Example**

@AutoPlugin(id = "com.team.android.plugin", value = Plugin.class)

class beanPlugin implements Plugin<Project> {

    public beanPlugin(ToolingModelBuilderRegistry registry) {
        registry.register(new buildmode())
    }

    void apply(Project project) {
        project.tasks.create('myhello', GreetingTask)
    }
}

> Annotation @AutoPlugin has two param 

> @param id ; gradle plugin id,if no set ,use class.binaryName as id     
                                
> @param value; verify class          




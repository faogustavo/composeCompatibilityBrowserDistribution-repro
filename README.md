# composeCompatibilityBrowserDistribution issue reproducer

## What is the problem?

When running the tests task (`./gradlew allTests`), the `composeCompatibilityBrowserDistribution` task fails with
the following error:

```txt
* What went wrong:
Could not determine the dependencies of task ':shared:allTests'.
> Could not create task ':shared:composeCompatibilityBrowserDistribution'.
   > Task with name 'jsBrowserProductionWebpack' not found in project ':shared'.
```

This is caused by the fact that the `composeCompatibilityBrowserDistribution` task uses only the KMP target declaration,
but does not use the `targetKotlinPlatforms` property.

## KMP Project Configuration/Structure:

### Project Source set tree

```
                         ┌────────┐                    
                   ┌─────│ Common │────────────────┐   
                   │     └────────┘                │   
                   ▼                               ▼   
              ┌─────────┐                       ┌─────┐
         ┌────┤ Compose ├───────┐               │ Web │
         │    └─────────┘       │               └──┬──┘
         │                      │                  │   
         ▼                      ▼                  ▼   
     ┌────────┐           ┌───────────┐          ┌────┐
     │ Native │         ┌─│ CommonJVM │─┐        │ JS │
     └───┬────┘         │ └───────────┘ │        └────┘
         │              │               │              
         ▼              ▼               ▼              
     ┌───────┐     ┌─────────┐       ┌─────┐           
   ┌─┤ Apple ├─┐   │ Android │       │ JVM │           
   │ └───────┘ │   └─────────┘       └─────┘           
   ▼           ▼                                       
┌─────┐    ┌──────┐                                    
│ iOS │    │ tvOS │                                    
└─────┘    └──────┘                                    
```

### Configuration

In the shared module, we are using the following configuration:

```kotlin
composeCompiler {
    targetKotlinPlatforms.set(targetKotlinPlatforms.get() - KotlinPlatformType.js)
}

kotlin {
    js {
        nodejs { testTask { useMocha() } }
        binaries.library()

        generateTypeScriptDefinitions()
        useEsModules()

        @OptIn(ExperimentalKotlinGradlePluginApi::class)
        compilerOptions { target.set("es2015") }
    }
}
```

Note that even removing the JS target from the `targetKotlinPlatforms` property, the `composeCompatibilityBrowserDistribution`
task still attempts to link the js webpack task.

The problem was introduced in the following PR: https://github.com/JetBrains/compose-multiplatform/pull/5375

This can be fixed by adding the checks for the target platform in the 
[`Project.registerWebCompatibilityTask`](https://github.com/JetBrains/compose-multiplatform/blob/14bef86f9d1c005209fbc2b7f8ce2ea408de1e38/gradle-plugins/compose/src/main/kotlin/org/jetbrains/compose/web/tasks/WebCompatibilityTask.kt#L122)
function.
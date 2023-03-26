This document can be used as a quick refresher for Hilt.

# What is Hilt ? 

If you don't know what Hilt is, please watch/read the following resources :

[Android : Dependency injection with Hilt](https://developer.android.com/training/dependency-injection/hilt-android)

[Android : Hilt testing guide](https://developer.android.com/training/dependency-injection/hilt-testing) 

[Android Youtube : Hilt testing best practices](https://www.youtube.com/watch?v=oBpBWTb3k2g&ab_channel=AndroidDevelopers)

# Refresher 

## Kotlin Classes setup for Hilt 

You need to tell Hilt that a particular class should be injected with the annotation `@AndroidEntryPoint` then inject a variable with `@Inject`. 

Example : 

```kotlin

@AndroidEntryPoint
class ExampleClass {
    @Inject
    lateinit var myObject : ObjectInterface
    ...
}
```

Hilt will then inject at **build** time into the variable (You don't specify the actual affectation, Hilt will do it for you!). To tell Hilt what to inject into the variable we need to create a 'Hilt Module'

```kotlin 
@Module
@InstallIn(ActivityComponent::class) // Singleton:class is good practice
object ExampleModule {

    @Provides
    fun provideExample() : ObjectInterface{
        return ObjectImplementation()
    }
    
    //You can also use the @Bind instead but it requires an abstract class instead !
}
```

Lastly, when you create the implementation you need to tell Hilt what constructor to be used. Generally, you will follow this pattern with `@Inject`

```kotlin 
class ObjectImplementation @Inject constructor() : ObjectInterface { 
    ///The real implementation
}
```

## Hilt test setup

Now you want to create tests for your application because you are a very good programmer, but you want to inject a mock of your object. We can tell Hilt to inject a fake implementation by creating another 'Hilt Module' in the test folder. 

```kotlin 

@Module
@TestInstallIn(
    components = [ActivityComponent::class],
    replaces = [ExampleModule ::class] // Put your original 'Hilt Module' here !
)
object FakeExampleModule {

    @Provides
    fun provideFakeExample() : ObjectInterface{
        return FakeObjectImplementation()
    }
}

class FakeObjectImplementation @Inject constructor() : ObjectInterface { 
    //fake implementation
}
```

And now that everything is set up, we can write the test class! You just need to tell Hilt that this test class want injection with `@HiltAndroidTest`. Then inside the class, you just have to write a HiltAndroidRule and launch it on setup with `@Before`, it helps Hilt with injection.

```kotlin 
@HiltAndroidTest
class LoginActivityTest {

    @get:Rule(order = 0)
    var rule = HiltAndroidRule(this)

    @get:Rule(order = 1)
    val composeRule = createAndroidComposeRule<ExampleActivity>() // If you are doing UI testing, but now the Activity is injected with the mock !

    @Before
    fun setup() {
        rule.inject()
    }

    @Test
    fun exampleTest() {
        // Your test !
    }

```

## Fixing JaCoCo and Hilt conflict

JaCoCo encounters difficulties in calculating the test coverage when used in conjunction with Hilt framework. This is due to Hilt's generation of new injection files, which JaCoCo is incapable of effectively tracking. Consequently, the resulting report shows 0% test coverage for the class in question.

Nevertheless, a potential solution has been suggested in this [comment](https://github.com/google/dagger/issues/1982#issuecomment-710964631) on the Dagger Github.

tl;dr : 

```kotlin 
@AndroidEntryPoint
class myActivityName : AppCompatActivity() { 
    ...
}
```

&rarr; becomes 

```kotlin 
@AndroidEntryPoint(AppCompatActivity::class)
class myActivityName : Hilt_myActivityName() { 
    ...
}
```


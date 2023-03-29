# What are they
They are the equivalent of fragments for Jetpack Compose. They are not an official feature of Compose, but they will help structure and maintain our project.

The idea is to have a screen template that loads up the bottom navigation and the title bar. You can pass content to the Screen Template, such as `LoginScreen`, `HomeScreen` and such to the screen template, and it will show that screen in between the top and bottom bar.

Here is [some official Jetpack documentation](https://developer.android.com/codelabs/basic-android-kotlin-compose-navigation#0) about this process.

# Example
From the main activity, `HomeScreen` is called. That screen is structured as such :
```java
Screen {
  // Content of the screen
  Column() {
    Text(
      text = "Welcome",
      style = MaterialTheme.typography.titleLarge,
      modifier = Modifier.testTag("welcome"),
    )
```

This is exactly the same as what the `setContent` function would look like with Jetpack Compose, but inside a `Screen` block.

# Migrating from an activity
For the sake of the example we will migrate the class called `LoginActivity`.

## Create the template
Create a new file called `LoginScreen` in the package `ui` that contains the following template :
```java
// imports

@Composable
@Preview("Login Screen")
fun LoginScreen() {
  Screen {
    // Content will go here
  }
}
```

## Move the content
Take everything that was in `setContent` and move it inside of `LoginScreen` as is.

If you had helper functions, add them to a separate file (for example `Login.java`).

# Navigate between screens 
Say you have a button that takes you to another screen (say, RegisterScreen). Since **navigation is not handled by a screen**, you cannot just call something like "showScreen". Here's how we do this.

Change the signature of your composable :
```java
fun LoginScreen(
      onRegisterButtonClicked: () -> Unit = {},
) {
  // code
  Button(
    onClick = onRegisterButtonClicked
  )
}
```

Then in the `Nav` file, add the screen (see examples that exist).

# What about context (for **toasts** for example)
Start your composable by the line :
```java
var context = LocalContext.current
```

Replace all occurences of `this@[...]Activity` (for example `this@LoginActivity`) by `context`.


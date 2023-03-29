# What are they
They are the equivalent of fragments for Jetpack Compose. They are not an official feature of Compose, but they will help structure and maintain our project.

The idea is to have a screen template that loads up the bottom navigation and the title bar. You can pass content to the Screen Template, such as `LoginScreen`, `HomeScreen` and such to the screen template, and it will show that screen in between the top and bottom bar.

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
Create a new file called `LoginScreen` that contains the following template :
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

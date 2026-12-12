# Tip Calc App

A tip and bill-splitting calculator for Android, built with Kotlin and Jetpack Compose.

## Features

- Welcome screen, then a calculator screen (Compose Navigation)
- Enter the bill amount
- Choose the tip percentage with a slider
- Split the bill between a number of people with plus and minus buttons
- Shows the tip amount and the total per person

The calculations are in [`Util.kt`](app/src/main/java/com/example/tipcalcapp/Util/Util.kt).

## Tech

Kotlin, Jetpack Compose, Material 3, Navigation Compose. Minimum Android 7.0 (API 24). No permissions and no internet needed.

## Run it

Open the project in Android Studio, let Gradle sync, and run it on an emulator or device.

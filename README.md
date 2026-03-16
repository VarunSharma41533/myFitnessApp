# myFitnessApp
AI Fitness Coach 🏋️‍♂️
A modern, professional Android application built with Kotlin and Jetpack Compose. The app follows Material 3 design guidelines to provide a clean, fluid, and intuitive user experience for fitness enthusiasts.
📱 Features
Personalized Onboarding: Capture user details (name, age, goal) to tailor the experience.
Home Dashboard: A high-level view of daily stats (calories, steps) and the current workout.
Weekly Workout Plan: Detailed exercise lists organized by day.
Progress Tracking: Visual representation of weekly activity using Material 3 progress indicators.
Diet Suggestions: Sample meal plans with calorie and protein breakdowns.
User Profile: Manage personal info, fitness goals, and account settings.
🛠 Tech Stack
Language: Kotlin
UI Framework: Jetpack Compose (Declarative UI)
Design System: Material 3 (M3)
Architecture: MVVM (Model-View-ViewModel)
Navigation: Navigation Compose
State Management: Compose State & ViewModel
🚀 Getting Started
Follow these steps to run the project in Android Studio:
1. Prerequisites
Android Studio Iguana (or newer)
Minimum SDK: 24
Target SDK: 34
2. Setup Dependencies
Add the following dependencies to your app/build.gradle.kts file:
code
Kotlin
dependencies {
    // Navigation
    implementation("androidx.navigation:navigation-compose:2.7.7")
    
    // ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
    
    // Material Icons Extended
    implementation("androidx.compose.material:material-icons-extended:1.6.3")
}
3. Installation
Create a new Empty Compose Activity project in Android Studio.
Open MainActivity.kt.
Replace the entire content of MainActivity.kt with the code provided in the previous step.
Important: Ensure the package name at the top of the file matches your project's package name.
Click Sync Project with Gradle Files.
Run the app on an emulator or a physical device.
📂 Project Structure (Single File Approach)
To make it easy to run, the project is organized within MainActivity.kt as follows:
Data Models: UserProfile, Exercise, WorkoutDay, Meal.
ViewModel: FitnessViewModel - Manages app state, user profile, and dummy data.
Navigation: MainScaffold - Handles the Bottom Navigation Bar and screen routing.
Screens:
OnboardingScreen
DashboardScreen
WorkoutPlanScreen
ProgressTrackerScreen
DietSuggestionScreen
ProfileScreen
🎨 Design Philosophy
The app uses an Emerald Green (#10B981) primary color palette to evoke health and energy. It utilizes Material 3 Cards with large corner radii and Surface components to create a layered, modern "card-stack" aesthetic.
📝 License
This project is for educational purposes and demonstrates modern Android development patterns.
AI Fitness Coach - Your journey to a healthier life starts here.

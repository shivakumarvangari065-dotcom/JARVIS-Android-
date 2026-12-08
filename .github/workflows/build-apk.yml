name: Build APK
on:
  workflow_dispatch:
  push:
    branches: [main, master]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.10.2
      - name: Unzip project and add missing AndroidX dependency
        run: |
          unzip -q JARVIS_Android_Project.zip
          cd JARVIS_Android_Project
          printf "\ndependencies {\n    implementation 'androidx.core:core-ktx:1.13.1'\n}\n" >> app/build.gradle
      - name: Build debug APK
        working-directory: JARVIS_Android_Project
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: JARVIS-debug-apk
          path: JARVIS_Android_Project/app/build/outputs/apk/debug/app-debug.apk

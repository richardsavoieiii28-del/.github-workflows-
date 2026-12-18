# .github-workflows-
name: Mutation tests
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  pitest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
      - run: chmod +x ./gradlew
      - run: ./gradlew testDebugUnitTest
      - run: ./gradlew pitest
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: pitest-report
          path: app/build/reports/pitest
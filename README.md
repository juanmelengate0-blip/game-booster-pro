# game-booster-proname: Gerar APK
on: workflow_dispatch
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -q GAME_BOOSTER_PRO.zip
      - name: Usar espelho do Maven
        run: |
          cat > GameBoosterPro/settings.gradle.kts <<'EOF'
          val espelho = "https://maven-central.storage-download.googleapis.com/maven2/"
          pluginManagement {
              repositories {
                  google()
                  maven("https://maven-central.storage-download.googleapis.com/maven2/")
                  gradlePluginPortal()
              }
          }
          dependencyResolutionManagement {
              repositories {
                  google()
                  maven(espelho)
              }
          }
          rootProject.name = "GameBoosterPro"
          include(":app")
          EOF
          sed -i '/^val espelho/d; s|maven(espelho)|maven("https://maven-central.storage-download.googleapis.com/maven2/")|' GameBoosterPro/settings.gradle.kts
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"
      - run: gradle assembleDebug
        working-directory: GameBoosterPro
      - run: cp GameBoosterPro/app/build/outputs/apk/debug/app-debug.apk GAME_BOOSTER_PRO.apk
      - uses: actions/upload-artifact@v4
        with:
          name: GAME_BOOSTER_PRO
          path: GAME_BOOSTER_PRO.apk
          

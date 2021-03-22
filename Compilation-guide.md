# Compilation guide

!> When running the compiled code, the application may crash or may not work as expected.

- Clone the repository with [git](https://git-scm.com/downloads) or the new [CLI](https://github.com/cli/cli) tool.

```
gh repo clone KaustubhPatange/XClipper
cd XClipper
```

### Windows

- Install [Visual Studio](https://visualstudio.microsoft.com/vs/).

- Run the following commands.

```
tar -xvzf scripts\csproj.tar.gz
nuget restore XClipper.sln
msbuild XClipper.sln
```

### Android

- Install [Android Studio](https://developer.android.com/studio).

- Create a file at `XClipper.Android/keystore.properties` with the following contents.

```
keyAlias=_enter_alias_
keyPassword=_enter_password_
storePassword=_enter_password_
```

- Add the following property to the `local.properties` file.

```
server_uri=<server-url>
```

- Run the following commands.

```
tar -xvzf scripts\gradle.tar.gz
./gradlew app:assembleDebug
```

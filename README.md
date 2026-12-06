# mirror-plugin

一个通过 Gradle 属性选择 Maven 镜像的 Settings 插件。插件在
`settings.gradle(.kts)` 求值完成后，将选中的镜像插到
`dependencyResolutionManagement.repositories` 的首位。
如果列表中已有相同 URL 的 Maven 仓库，则保留原有顺序。比较 URL 时忽略末尾的斜杠。

## 通过 submodule 使用

在项目根目录添加子模块。

```shell
git submodule add https://github.com/storytellerF/mirror-plugin.git gradle/mirror-plugin
```

克隆已声明该子模块的项目后，在项目根目录运行 `git submodule update --init -- gradle/mirror-plugin`。

在项目的 `settings.gradle.kts` 顶部配置 included build 并应用插件。已有同名代码块时，
将对应的配置合并进去。

```kotlin
pluginManagement {
    includeBuild("gradle/mirror-plugin")
}

plugins {
    id("com.storytellerf.mirror")
}

dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

Groovy DSL 的插件配置如下。

```groovy
pluginManagement {
    includeBuild('gradle/mirror-plugin')
}

plugins {
    id 'com.storytellerf.mirror'
}
```

## 全局配置

在 Gradle 用户目录的 `gradle.properties` 中选择预置镜像。默认文件为
`~/.gradle/gradle.properties`。设置了 `GRADLE_USER_HOME` 时，使用该目录下的文件。

```properties
mavenMirror=aliyun
```

预置名称有 `aliyun`、`tencent` 和 `huawei`，大小写均可。
自定义地址通过 `mavenMirrorUrl` 指定。

```properties
mavenMirrorUrl=https://example.com/repository/maven-public/
```

`mavenMirrorUrl` 去掉首尾空白后有值时，插件会选择该地址，即使 `mavenMirror` 设为 `none`。
未指定自定义地址时，未知的 `mavenMirror` 值会导致构建报错。
要禁用镜像，请清除 `mavenMirrorUrl`，并将 `mavenMirror` 设为 `none` 或清除该属性。

## 仓库作用范围

镜像适用于从 `dependencyResolutionManagement.repositories` 解析的项目依赖。
在 Gradle 默认的 `PREFER_PROJECT` 模式下，项目如果在自己的 `build.gradle(.kts)` 中
声明仓库，就会使用项目级仓库。要优先使用 Settings 中的仓库，可在
`dependencyResolutionManagement` 中将 `repositoriesMode` 设为 `PREFER_SETTINGS`。
参见 [Gradle 仓库模式](https://docs.gradle.org/current/userguide/centralizing_repositories.html#sec:repositories-mode)。

插件仓库仍在 `pluginManagement.repositories` 中配置。

## 本地验证

```shell
./gradlew test
```

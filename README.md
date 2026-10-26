# LibTest

[![](https://jitpack.io/v/liudao01/LibTest.svg)](https://jitpack.io/#liudao01/LibTest)

Android 调试工具库：悬浮窗查看网络请求、收集 Crash、切换服务器 IP。方便开发自查，也适合给后端同事看请求数据。

**最新版本**：点击上方 JitPack 徽章即可查看。当前文档示例使用 `v1.6.3`。

## 效果演示

![demo](demo.gif)

## 功能一览

| 功能 | 说明 |
| --- | --- |
| 网络请求查看 | 悬浮窗展示请求地址、方法、响应等 |
| Crash 收集 | 调试过程中捕获异常信息 |
| IP 切换 | 在多个测试/正式环境地址间快速切换 |

Release 包通过 `mylibrary-no-op` 空实现接入，正式包不会打入调试代码。

---

## 快速接入

### 1. 添加仓库

根目录 `build.gradle`：

```gradle
allprojects {
    repositories {
        // ...
        maven { url 'https://jitpack.io' }
    }
}
```

### 2. 添加依赖

模块 `build.gradle`：

```gradle
dependencies {
    debugImplementation 'com.github.liudao01.LibTest:myLib:v1.6.3'
    releaseImplementation 'com.github.liudao01.LibTest:mylibrary-no-op:v1.6.3'
}
```

若还有自定义 `buildTypes`（如 `dev`、`uat`），对这些变体也使用正式调试库：

```gradle
dependencies {
    debugImplementation 'com.github.liudao01.LibTest:myLib:v1.6.3'
    uatImplementation 'com.github.liudao01.LibTest:myLib:v1.6.3'
    devImplementation 'com.github.liudao01.LibTest:myLib:v1.6.3'
    releaseImplementation 'com.github.liudao01.LibTest:mylibrary-no-op:v1.6.3'
}
```

### 3. Manifest 配置

在 `AndroidManifest.xml` 根节点增加 `tools` 命名空间，并按需处理属性冲突：

```xml
<manifest
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    ...>

    <application
        android:supportsRtl="true"
        tools:replace="android:icon,android:name,android:theme,android:allowBackup,android:supportsRtl,android:label"
        ...>
        ...
    </application>
</manifest>
```

### 4. 悬浮窗权限

在启动页 / 欢迎页申请悬浮窗权限（也可手动开启）：

```java
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
    if (!Settings.canDrawOverlays(this)) {
        Intent intent = new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION);
        intent.setData(Uri.parse("package:" + getPackageName()));
        startActivity(intent);
    }
}
```

> 首次打开若无悬浮窗权限：授权后需完全关闭应用再重新打开，调试工具才会出现。

---

## 初始化

在 `Application` 中初始化（建议仅 Debug 开启）：

```java
if (LogUtil.DEBUG) {
    // 启动调试工具
    TestLibUtil.getInstance().startUtil(this);

    // 可选：初始化 IP 切换列表
    IPinit();
}

private void IPinit() {
    List<IpConfigBeen> list = new ArrayList<>();
    // 参数：地址、名称、是否默认选中
    list.add(new IpConfigBeen("http://xx.xx.xx.227:81", "测试服务器", true));
    list.add(new IpConfigBeen("http://www.xxxxxx.com:8008", "正式接口", false));
    TestLibUtil.getInstance().initIpSwitchs(getApplicationContext(), list);
}
```

获取当前选中的接口前缀：

```java
String baseUrl = TestLibUtil.getInstance().getSwitchs(context);
```

---

## 上报网络请求

### 方式一：OkHttp / Retrofit 拦截器（推荐）

```java
OkHttpClient okHttpClient = new OkHttpClient.Builder()
        .addInterceptor(new ChuckInterceptor(context))
        .addInterceptor(new HttpLoggingInterceptor()
                .setLevel(HttpLoggingInterceptor.Level.BODY))
        // ... 其他拦截器 / 超时配置
        .build();
```

### 方式二：手动上报

```java
HttpTransaction httpBeen = new HttpTransaction();
httpBeen.setMethod(request.method());
httpBeen.setUrl(request.urlString()); // 建议 GET/POST 都拼完整 URL
TestLibUtil.getInstance().sendmessage(httpBeen);
```

---

## 模块说明

| 模块 | 用途 |
| --- | --- |
| `myLib` | Debug 实现：悬浮窗、网络日志、IP 切换、Crash |
| `mylibrary-no-op` | Release 空实现，API 兼容、无调试逻辑 |
| `app` | Demo 示例工程 |

---

## License

自用工具开源分享，按需取用。

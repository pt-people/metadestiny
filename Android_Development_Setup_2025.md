# 2025年Android开发环境安装指南

## 一、Android Studio与Kotlin安装

### 1. 安装Android Studio (Narwhal 2025)
1. 访问[Android Developer官网](https://developer.android.com/studio)下载最新版本的Android Studio
2. 运行安装程序，按照以下步骤操作：
   - 选择安装路径（建议非系统盘，如`D:\Android\Android Studio`）
   - 选择要安装的组件（默认全选即可）
   - 等待安装完成
3. 首次启动配置：
   - 选择"Custom"安装类型
   - 选择Android SDK安装路径（避免中文路径）
   - 接受SDK License协议
   - 等待SDK下载安装完成

### 2. 配置Kotlin环境
Android Studio 2025已内置Kotlin插件，无需额外安装。创建新项目时：
1. 选择"New Project"
2. 选择模板（如"Empty Activity"）
3. 在"Language"下拉菜单中选择"Kotlin"
4. 点击"Finish"完成项目创建

## 二、Unity Engine安装

1. 访问[Unity官网](https://unity3d.com/)下载Unity Hub
2. 安装Unity Hub并运行
3. 登录Unity账号（免费账号即可）
4. 点击"Installs"选项卡，然后点击"Add"
5. 选择最新LTS版本（2024.x或2025.x）
6. 在模块选择中，确保勾选：
   - Android Build Support
   - Android SDK & NDK Tools
   - OpenJDK
7. 点击"Done"开始安装

### 配置Unity与Android Studio集成
1. 打开Unity，进入"Edit > Preferences > External Tools"
2. 确保"Android SDK Location"指向Android Studio的SDK路径
   （通常为`C:\Users\用户名\AppData\Local\Android\Sdk`）
3. 确认"JDK Installed with Unity"已选中

## 三、AI框架安装

### 1. TensorFlow Lite配置
在Android Studio项目中添加TensorFlow Lite支持：
1. 在项目级`build.gradle`中添加：
```gradle
allprojects {
    repositories {
        mavenCentral()
    }
}
```
2. 在模块级`build.gradle`中添加依赖：
```gradle
dependencies {
    implementation 'org.tensorflow:tensorflow-lite:2.16.0'
    implementation 'org.tensorflow:tensorflow-lite-gpu:2.16.0'  // 可选，用于GPU加速
}
```
3. 同步项目

### 2. PyTorch Mobile配置
1. 访问[PyTorch官网](https://pytorch.org/mobile/android/)下载最新的PyTorch Android库
2. 将`.aar`文件复制到项目的`libs`目录
3. 在模块级`build.gradle`中添加：
```gradle
dependencies {
    implementation fileTree(dir: 'libs', include: ['*.aar'])
}
```
4. 同步项目

## 四、Firebase集成

1. 访问[Firebase控制台](https://console.firebase.google.com/)
2. 点击"添加项目"，创建新项目
3. 项目创建后，点击"Android"图标添加应用
4. 输入应用包名（与Android Studio项目包名一致）
5. 下载`google-services.json`文件并复制到Android Studio项目的`app`目录
6. 在项目级`build.gradle`中添加：
```gradle
buildscript {
    dependencies {
        classpath 'com.google.gms:google-services:4.4.1'
    }
}
```
7. 在模块级`build.gradle`底部添加：
```gradle
apply plugin: 'com.google.gms.google-services'
```
8. 添加所需的Firebase依赖（如实时数据库、认证等）：
```gradle
dependencies {
    implementation 'com.google.firebase:firebase-database-ktx:20.3.0'
    implementation 'com.google.firebase:firebase-auth-ktx:22.3.0'
    implementation 'com.google.firebase:firebase-messaging-ktx:23.3.0'
}
```
9. 同步项目

## 五、其他工具配置

### 1. Gradle优化
在`gradle.properties`中添加以下配置以提升构建速度：
```properties
org.gradle.jvmargs=-Xmx4096m -XX:MaxPermSize=1024m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.configureondemand=true
```

### 2. Room数据库配置
在模块级`build.gradle`中添加：
```gradle
dependencies {
    implementation 'androidx.room:room-runtime:2.5.2'
    kapt 'androidx.room:room-compiler:2.5.2'
    implementation 'androidx.room:room-ktx:2.5.2'  // Kotlin扩展
}
```

### 3. Coroutines与Flow
```gradle
dependencies {
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'
    implementation 'androidx.lifecycle:lifecycle-livedata-ktx:2.6.2'
    implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.6.2'
}
```

## 六、测试环境配置

1. 创建Android虚拟设备(AVD)：
   - 打开Android Studio，点击"AVD Manager"
   - 点击"Create Virtual Device"
   - 选择设备型号和系统版本（建议Android 14或更高）
   - 完成创建并启动模拟器

2. 连接物理设备：
   - 启用设备的开发者选项和USB调试
   - 连接设备到电脑，等待驱动安装完成
   - 在Android Studio中点击"Run"按钮测试应用

## 七、性能优化工具

1. 启用Android Studio的Performance Profiler：
   - 点击"View > Tool Windows > Profiler"
   - 运行应用并分析CPU、内存、网络和电池使用情况

2. 配置GPU调试：
   - 打开"File > Settings > Experimental > GPU Debugging"
   - 勾选"Enable GPU Debugging Tools"

## 八、部署流程

1. 生成签名APK：
   - 点击"Build > Generate Signed Bundle / APK"
   - 选择"APK"并点击"Next"
   - 创建或选择密钥库文件
   - 选择构建类型（Release）并点击"Finish"

2. 上传到Google Play Console：
   - 访问[Google Play Console](https://play.google.com/console/)
   - 创建应用并上传APK
   - 填写应用信息并提交审核

这个指南涵盖了你所需的所有开发环境配置。如果在安装过程中遇到问题，可以参考官方文档或搜索相关解决方案。
# A股记事本 APK
方式A（免装环境）：新建 GitHub 仓库，把本目录全部文件上传 → Actions 页 → Build APK → 下载 artifact 里的 app-debug.apk，装到手机即可。
方式B（本机）：装 Node 20 + JDK 17 + Android Studio，然后：
  npm install && npx cap add android && npx cap sync android && cd android && ./gradlew assembleDebug
改了 www/index.html 后重新打包即可。

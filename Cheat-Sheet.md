* Android Debug Build Generation

`Set Java Path location`

`export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_281.jdk/Contents/Home`

`export PATH=$JAVA_HOME/bin:$PATH`

`npm install`

`npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res`

`cd android`

`./gradlew assembleDebug`

* Configuring HTTPS on nginx - http://nginx.org/en/docs/http/configuring_https_servers.html

* **Configuring existing SSL certificate of web for usage into Java spring boot**

`openssl pkcs12 -export -in deccanherald.crt -inkey deccanherald.key -out springbootv1.p12 -name springboot`


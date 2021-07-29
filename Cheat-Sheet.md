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

# Postgres
1. https://www.postgresql.org/download/linux/ubuntu/
1. https://support.plesk.com/hc/en-us/articles/115003321434-How-to-enable-remote-access-to-PostgreSQL-server-on-a-Plesk-server-
1. https://stackoverflow.com/questions/17770329/cannot-connect-to-postgresql-remotely-on-amazon-ec2-instance-using-pgadmin
1. https://stackoverflow.com/questions/42653690/psql-could-not-connect-to-server-no-such-file-or-directory-5432-error
1. https://medium.com/coding-blocks/creating-user-database-and-adding-access-on-postgresql-8bfcd2f4a91e




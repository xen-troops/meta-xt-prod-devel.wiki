1. Make sure that image is built with support for GAPPS: `repo init` was done with `-g all`, and `USE_G_APPS=true` defined during build.
2. Board has to connected to PC by adb, and has connection to internet.
3. On PC open internet browser and go to https://www.google.com/android/uncertified/
4. Log in using credentials obtained from your manager.
5. Follow instructions provided on web-page:
```
adb connect
adb root
adb shell 'sqlite3 /data/data/com.google.android.gsf/databases/gservices.db "select * from main where name = \"android_id\";"'
```
As result you will see string of digits. Enter these digits back into web-page.

Now you are able to add account on board using regular UI: Settings, Add account.
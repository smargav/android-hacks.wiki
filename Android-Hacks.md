Presenting some of the hacks found by me by looking into Android source code. 
Disclaimer: Please note, I am not responsible for any damage to your device. It's a free open code, you are free to try. 


####Permanently disable 'Recents' and Status bar in Android - 4.x and above [root]
Enter these commands from `adb shell`
* Disable Recents/Status bar: `settings put global device_provisioned 0`
* Enable Recents/bar: `settings put global device_provisioned 1`



####Switch between immersive mode [root]
Enter these commands from `adb shell`

* Enable: `settings put global policy_control "immersive.full=*"`
* Disable: `settings put global policy_control ""` [double quotes for empty string]


#### Disable System UI - Status Bar / Navigation Bar

* Disable: service call activity 42 s16 com.android.systemui
* Enable: am startservice -n com.android.systemui/.SystemUIService




####Screen lock timeout [root]
In case you want to the screen lock timeout more than the given default values in the settings app.
Enter these commands from `adb shell`
    
* `settings put secure lock_screen_lock_after_timeout 600000`
[Screen will lock after 60minutes now!]


####Disable home button [root] - for all android versions.
Enter these commands from `adb shell`

* Disable: `settings put secure user_setup_complete 0`
* Enable: `settings put secure user_setup_complete 1`
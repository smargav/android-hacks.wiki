###Permanently disable 'Recents' in Android - 4.x and above [root]### 
    Disable Recents - settings put global device_provisioned 0
    Enable Recents - settings put global device_provisioned 1


###Switch between immersive mode [root]
     To enable immersive mode - settings put global policy_control "immersive.full=*"
     To disable immersive mode - settings put global policy_control "" [double quotes for empty string]

###Screen lock timeout [root]
This is not precisely a hack, it's just a setting in Android to increase the screen lock timeout from the given default values in the settings app.
     
    settings put secure lock_screen_lock_after_timeout 600000
    [Screen will lock after 60minutes now!]

### Disable home button [root] - for all android versions.
    Disable - settings put secure user_setup_complete 0 
    Enable - settings put secure user_setup_complete 1
###Permanently disable 'Recents' in Android - 4.x and above [root]###
     Disable Recents - **settings put global device_provisioned 0**
     Enable Recents - **settings put global device_provisioned 1**


###Switch between immersive mode [root]
     To enable immersive mode - **settings put global policy_control "immersive.full=\*"**
     To disable immersive mode - ** settings put global policy_control "" [double quotes for empty string]**

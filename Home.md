This plugin visually allows to set a signature to any Netbeans Module project using a previously created keystore file. This one can be created in Netbeans with the "Keystores" tool (called "Security manager" in previous versions), which is located in the menu "Tools". This plugin works this way: select the Netbeans module project node in the window "Projects". Once this step is done, then go to menu "Tools" and click on "Sign Netbeans Module" option.

**WARNINGS!!**

1. It is your responsability to assign a valid keystore (if you already have one) and provide the right data (alias and password) to sign your modules. Netbeans already validates that. Therefore, this module will NEVER do it.
2. Module directory validation may not have 100% accuracy, since the checked properties and files can be shared by or added to other project types. My advice: use your common sense and select directories which contain a Netbeans Module.
3. According to signing process documentation, keystore and key password needs to be the same.
# Plugins

## To add a custom plugin:

1. Copy the template (**/plugins/pass_plugin.py**) and create a new plugin file under the plugins directory (say **test_plugin.py**)
2. Add your custom logic in the plugin, and choose if you want to display the result on the terminal, in the HTML report, or both
3. Create a **.yapsy-plugin** file (template available under **/plugins/pass_plugin.yapsy-plugin.disaed**) and add your information. Please ensure that the key **Module** contains the name of the newly created file, without the .py extension (**Module = test_plugin**)
4. Run QARK as usual. The plugin will get picked up and executed, along with other standard checks.



***
**Tip**: To see sample plugins in action, rename the /plugins/*.yapsy-plugin.disabled to /plugins/*.yapsy-plugin 
***

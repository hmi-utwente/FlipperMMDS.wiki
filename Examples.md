# Examples
This document shows a basic example as currently is found on the main branch (but its location is subject to change).

## ExampleManagers
An [example managers project](https://github.com/hmi-utwente/FlipperMMDS/tree/master/ExampleManagers) that shows the all basic features and all used by the MMDS. It is based off an ARIA-VALUSPA project as developed at University of Nottingham by Andry Chowanda and Manon Plagnol.

### Overview
To use FlipperMMDS you can used the pre-compiled sources and the `run.bat` file (no Linux run.sh available yet). The binary and its sources can be found [here](https://github.com/hmi-utwente/FlipperMMDS/releases/tag/v0.0.1).

By default this will load all managers defined in the `config/` folder. Also make sure all custom managers are put `modules/` and their (non-Flipper and non-FlipperMMDS) dependencies in `modules/lib`.

```
<managers>
	<manager id="001" name="IntentManager" interval="50">
		<class classname="eu.aria.dialogue.managers.IntentManager">
			<parameter name="rules_path" path="true" value="../data/rules.xml"/>
			<parameter name="stopwords_path" path="true" value="../data/stopwords.txt"/>
			<parameter name="synonyms_path" path="true" value="../data/synonyms.txt"/>
			<parameter name="pos_model_path" path="true" value="../data/english-left3words-distsim.tagger"/>
		</class>
	</manager>

	<manager id="002" name="BehaviourGenerator" interval="100">
		<behaviours>
			<behaviour classname="eu.aria.dialogue.behaviours.BehaviourToGui" />
                </behaviours>
		<templates>
			<template path="../templates/responses.xml" />		
		</templates>
	</manager>

	<manager id="003" name="GuiManager" interval="50">
		<class classname="eu.aria.dialogue.managers.GuiManager">
		</class>		
	</manager>

	<manager id="004" name="IS Inspector" interval="1000">
		<class classname="eu.aria.dialogue.managers.utils.ISInspector">
		</class>
	</manager>
</managers>
```

### Intent Manager 
The [Intent Manager](https://github.com/hmi-utwente/FlipperMMDS/tree/master/ExampleManagers/ExampleManagers/src/eu/aria/dialogue/managers/IntentManager.java) converts spoken text into a user intent.

In short (we are not too going to deep into the implementation of its functionality), it finds keywords in a sentence, and maps this to a user intent. (This intent is later used by another Manager decide on an agent response.)

### Behaviour Generator

### GUI Manager 
[Intent Manager](https://github.com/hmi-utwente/FlipperMMDS/tree/master/ExampleManagers/ExampleManagers/src/eu/aria/dialogue/managers/GuiManager.java)

### Information State Inspector
[IS Inspector](https://github.com/hmi-utwente/FlipperMMDS/tree/master/ExampleManagers/ExampleManagers/src/eu/aria/dialogue/managers/utils)
### Other Functionality
Some functionality is not described in this example. You can use.... TODO
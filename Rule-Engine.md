The Rules Engine is a flexible system that allows you to customize how the system behaves. It can be thought of as a "cause and effects" engine where Rules define what Actions occur when a given Event happens. The Rules Engine is mostly managed through the [Admin Panel](https://github.com/knetikcloud/knetikcloud/wiki/Using-the-admin-panel), but all elements can also be managed by the API.

The rule engine as a whole is an advanced feature. To get started with it see the Rules Engine > Rules section of the admin and inspect some of the systems rules to see examples. You can also read up on the individual parts below, in particular "Events" for details on how to fire a custom trigger you create in the admin panel.

## Table of Contents 
* [Actions](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Actions)
  * Effects that can be set to occur by rules.
* [Categories](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Categories)
  * For organizing rules.
* [Events](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Events)
  * Actual instance of a trigger occurring.
* [Expressions](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Expressions)
  * Parts of a rule that map data for conditions and actions.
* [Globals](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Globals)
  * Persistent scoped data storage for rules.
* [Rules](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Rules)
  * The main player. Maps actions to run for a trigger.
* [Triggers](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Triggers)
  * Define events that occur in the system and rules can be triggered by.
* [Variables](https://github.com/knetikcloud/knetikcloud/wiki/Rule-Engine-Variables)
  * A list of data types available in the system.
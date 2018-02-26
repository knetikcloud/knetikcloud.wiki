Although KnetikCloud tries to provide a number of default fields for resources, we certainly cannot cover all the needs of all applications. Most clients will want to store resource metadata specific to their context. We provide a powerful framework to allow you to define such data and build dynamic forms on the client through the use of additional properties.

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Additional Property Breakdown](#additional_property_breakdown)
* [Basic Examples](#basic_examples)
  * [Boolean Property Format](#boolean_property_format)
  * [Date Property Format](#date_property_format)
  * [Double Property Format](#double_property_format)
  * [Image Property Format](#image_property_format)
  * [Integer Property Format](#integer_property_format)
  * [List Property Format](#list_property_format)
  * [Map Property Format](#map_property_format)
  * [Long Property Format](#long_property_format)
  * [Text Property Format](#text_property_format)

## <a name="general_walkthrough"></a>General Walkthrough

### <a name="additional_property_breakdown"></a>Additional Property Breakdown

Additional properties let you add extra fields to a resource with some basic validation based on the type of resource you are entering.
 * **Boolean** - Yes or no, on or off.  For our purposes, **true** or **false**
 * **Date** - A unix timestamp.  Ex: 2018-02-26 : 17:26:57 would be entered as **1519666017**.  If wanting to enter a date before 1970, we suggest using a text property instead. 
 * **Double** - A decimal number with extremely high min and max limits.  Ex: **3.14159**
 * **Integer** - A whole number between -2147483647 and 2147483647.  Ex: **12345**
 * **Long** - A whole number between -9223372036854775807 and 9223372036854775807 .  Ex: **4325732573020**.  Note that if you enter a number larger or smaller than this range, it will wrap around.
 * **Text** - A character string.  Ex: **"Hello world!"**

For more additional properties not covered here, please see the [full list](https://sandbox.knetikcloud.com/api.html?ref=Templates_Properties/getTemplatePropertyTypes).

## <a name="basic_examples"></a>Basic Examples

### <a name="boolean_property_format"></a>Boolean Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "boolean",
    		"value": false
    	}
    }
```

### <a name="date_property_format"></a>Date Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "date",
    		"value": 1519663660
    	}
    }
```

### <a name="double_property_format"></a>Double Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "double",
    		"value": 4.123
    	}
    }
```

### <a name="image_property_format"></a>Image Property Format

```javascript
"additional_properties": {
        "customValue": {
            "type": "image",
            "file_type": "png",
            "description": "Google's logo",
            "url": "https://www.google.com/images/branding/googlelogo/1x/googlelogo_color_272x92dp.png"
        }
    }
```

### <a name="integer_property_format"></a>Integer Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "integer",
    		"value": 4
    	}
    }
```

### <a name="list_property_format"></a>List Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "list",
    		"values": [{
                    "type": "text",
                    "value": "test 1"
                },{
                    "type": "text",
                    "value": "test 2"
                },{
                    "type": "integer",
                    "value": 4
                }
            ]
    	}
    }
```

### <a name="map_property_format"></a>Map Property Format

```javascript
"additional_properties": {
        "customValue": {
            "type": "map",
            "map": {
                "customInnerValue1": {
                    "type": "text",
                    "value": "test 1"
                },
                "customInnerValue2": {
                    "type": "text",
                    "value": "test 2"
                }
            }
        }
    }
```

### <a name="long_property_format"></a>Long Property Format

```javascript
"additional_properties": {
    	"customValue": {
    		"type": "long",
    		"value": 4837584385937
    	}
    }
```

### <a name="text_property_format"></a>Text Property Format

```javascript
"additional_properties": {
        "customValue": {
    		"type": "text",
    		"value": "This is my custom text value."
    	}
    }
```




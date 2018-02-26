Although KnetikCloud tries to provide a number of default fields for resources, we certainly cannot cover all the needs of all applications. Most clients will want to store resource metadata specific to their context. We provide a powerful framework to allow you to define such data and build dynamic forms on the client through the use of additional properties.

## Table of Contents 
* [General Walkthrough](#general_walkthrough)
  * [Activity Breakdown](#additional_property_breakdown)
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

* **Files**: A generic type to indicate a property is a file asset so it can be displayed accordingly by the client. It includes common file properties such as size and type.
  * **Images**: simply specifies that the property should be displayed as an image
  * **Videos**: simply specifies that the property should be displayed as an image
  * **Audio**: simply specifies that the property should be displayed as an image
  * **Files Group**: a list of files that are logically related to each other such as multiple resolution for an image
* **Text**: A loose text field that can be used to store anything from a simple word to a structured document. Although we don't recommend using this type to store large values, it can be leverage to store JSON data with a small number of keys
  * **Formatted Text**: A subtype of text that simply marks the value as being formatted. This property doesn't enforce any formatting, it merely gives an indication to the client on how to display the text properly, for example in a WISYWIG editor.
* **Numbers**
* **Booleans**
* **Dates**: Enforces the value of the property to be a Unix Timestamp. useful to display the property as a calendar.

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

The date property will expect unix timestamps.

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




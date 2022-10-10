Embed is a command that allows you to create a custom embed. You can create an embed with a title, description, up to 3 fields, footer and author, toggle timestamp and make it 1 of 3 colors.

## How To Run

Embed has 9 arguments:

* title is the title of the embed
* description is the description of the embed
* color is the side color, as for `V2` there are only 3, default, red and green
* timestamp is if the embed has a timestamp in the footer
* header is the header/author of the embed
* footer is the footer of the embed
* field1, field2 and field3 are the fields of the embed, by uisng | you can do more things, having 2 arguments split by | adds a header and value, add a 3rd and it acts as the inline function.

/embed [title] [description] [color] [timestamp=False] [header=False] [footer=False] [field1=False] [field2=False] [field3=False]

### Basic Embed
* /embed title="This is a title" description="This is a description" color="default" timestamp=True header="This is a header" footer="This is a footer"
```
RAW
---
/embed title:This is a title description:This is a description color:default timestamp:True header:This is a header footer:This is a footer
```

### Field Embeds
* /embed title="Title" description="description" color="default" field1="This is the title|This is the value", field1="This is the title 2|This is the value 2" (Not inline)
* /embed title="Title" description="description" color="default" field1="This is the title|This is the value|true", field1="This is the title 2|This is the value 2|true" (Inline)

```
RAW
---
/embed title:Title description:Description color:default field1:This is the title|This is the value field2:This is the title 2|This is the value 2
/embed title: Title description: Description color: default field1: This is the title|This is the value|true field2: This is the title 2|This is the value 2|true
```

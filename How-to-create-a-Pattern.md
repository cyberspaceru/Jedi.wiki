## Pattern
Pattern - is a text file which represents a Page Object. The structure of the pattern: 


```
********************************** First: Fields definition **********************************
{
  "static_fields": [
    "Page Title",
    "Class Name"
  ],
 
  "table_columns": [
    "Element Name:target:",
    "Type:select:['Button', 'Textarea', 'InputText', 'Link']",
    "Field Name"
  ]
}
```
```
********************************** Second: Code definition **********************************
$code
{
	$declaration {name: 'Java Page Object', type: 'java'}
	$pattern
	{
		@PageTitle("$eval(static['Page Title'])")
		public class $eval(static['Class Name']) {
		
			#startsection
			@FindBy(xpath = "$eval(row['xpath'].replace(/"/g, '\\"'))")
			@ElementTitle("$eval(row['Element Name'])")
			public WebElement $eval(row['Type'].toLowerCase().replace(/[aeiou]/gi, '') + row['Field Name']);
		
			#endsection	
		}
	}
}
$code
{
	$declaration {name: 'C# Page Object', type: 'css'}
	$pattern
	{
		YOUR_CODE
	}
}
```

### Fields defenition
Fields definition - is a text at the start of the pattern. It's including two objects: 

	static_fields - a set of fields which is displaying in the popup and belongs to **the common context**.
	table_columns -

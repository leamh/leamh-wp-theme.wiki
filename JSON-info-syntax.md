# Working With Leamh JSON

Below is a snippet of how the JSON for a particular word is to be structured: 

```json
{
"id":"budh",
"dictionary":" is, copula",
"form":" future tense",
"notes":[
	" the phrase budh leis = “will be his” indicates possession",
	" links Brian, at end of line, with rí; tells us what Briain will be"
]
}
```

Things to note: 
- All attributes except for `id` can be an array
- The order of the items in the array should be the order of that value within the text itself
- If a key is an array, it should be the same length as others used for that word, and the length should be the number of times the word appears within the text
- If there is only one meaning for the word, or it appears only once, leave the attribute as just a string, not an array.


# Expression

To make things Bold, wrap it in double asterisks.
E.g. `**Bold Text Here**` 

To make a passage Italics, wrap it in double underscores.
E.g. `__Italic Text Here__`

To make a passage Underlined, wrap it in double tildes.
E.g. `~~Underlined Text Here~~`

# Empty Entries

In the case of a word that has an array for one of the attributes (notes, e.g.), but one instance of the word does not have a note, place a set of quotes with nothing in them ( `""` ) to indicate that notes should not be displayed for that instance. 
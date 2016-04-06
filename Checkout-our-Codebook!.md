#Project Codebook
Here is where you can find all of the rules governing the markup we use on this project. 

###Rule #1 UNCLEAR TEXT
>Coding text that is unreadable or difficult to transcribe: 
    
Use the `<damage>` element for when some aspect of the text is difficult to read. 
Follow with the `<unclear>` and `<supplied>` in combination and make a reasonable attempt at what text is missing. 
Your reading should sit within the `<unclear><supplied>...your reading...</supplied></unclear>` tag set. 
If you cannot read the text at all still provide the `<damage>` tag and follow it with a self-closing `<unclear/>` leaving out the `<supplied>`. 

Explanation of Attributes:   
  
`<damage>`  
* `@unit` values  
unit="word"  
unit="chars" :arrow_right: *missing "characters" of a word*  
unit="sentence"  
* `@quantity` values  
quantity="#" :arrow_right: *referring to the previously determined unit -- how many units are unclear?*  
* `@agent` values    
agent="blurred" :arrow_right: *poor photographic image quality*  
agent="fold"  
agent="torn"  
  
`<supplied>`  
* `@resp` :arrow_right: *declaration of who is responsible for the interpretation of text*  
resp="#yourInitials" :arrow_right: *the # is a reference indicator to the xml:id that each editor should have in our site index*  
  
>>Example:  
`<damage agent="blurred" unit="word" quantity="9"/><unclear><supplied resp="#rjp">your best guess here to what the text says</supplied></unclear>`  
  
  
###Rule #2 ODD SPELLING
>Coding idiosyncratic and standard spellings:   
  
Use the `<choice>` element for when the author of the text uses an unfamiliar spelling of a word. We do this so we don't think the oddities are typos in the transcription. Follow `<choice>` with `<sic>`, which contains the word as it appears in the original text. Then put `<reg>`, which contains your correction indicating the more modern or known spelling of the word.

Explanation of Attributes:   
  
`<reg>`  
* `@resp` :arrow_right: *declaration of who is responsible for the interpretation of text*  
resp="#yourInitials" :arrow_right: *the `#` is a reference indicator to the xml:id that each editor should have in our site index*  
    
>>Example:  
`At one side of the west wall, separated by a ten-foot pine partition, was the toilet-room containing an iron <choice><sic>zinc</sic><reg resp="#rjp">sink</reg></choice> with one faucet of running water.`  
  
  
###Rule #3  GRAMMATICAL MARKUP
>Word Binding:
  
The only grammatical markup that the project is currently (Spring 2016) using is the processing of possessive adjectives and the associated noun. Each word is wrapped in a `<w>` element, the group of words then sits inside of a `<phr>` element. In order to give context to these groupings we also grab as much of the surrounding text necessary to make sense of who is the agent and object of the grouping and place this inside of a `<seg>` element.
  
Explanation of Attributes:  
`<w>`  
*  `@type` :arrow_right: *declares the type of word  :arrow_right: values can only be `"adj"` for adjective or `"noun"` for noun*  
*  `@subtype` :arrow_right: *on an adjective gets the value `"poss"` for possessive*
`@subtype` :arrow_right: *on a noun only exists when the object of the noun is an indirect reference to something/someone defined in the site index and gets the value `"refTo"` for reference to; otherwise, there is no declaration of this attribute*
*  @ana :arrow_right: *on an adjective indicates what entity from the site index (orgName xml:id, name xml:id, archetype xml:id) holds possession*
@ana :arrow_right: *on a noun only exists when the noun is an indirect or direct reference to something/someone defined in the site index*
  
>>Example:  
` 
  
  
###Rule #4  
>  
  
>>
  


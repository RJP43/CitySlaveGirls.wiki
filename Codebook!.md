#Project Codebook
Here is where you can find all of the rules governing the markup we use on this project. 

###Rule #1
>Coding text that is unreadable or difficult to transcribe: 
    
Use the `<damage>` element for when some aspect of the text is difficult to read. 
Follow with the `<unclear>` and `<supplied>` in combination and make a reasonable attempt at what text is missing. 
Your reading should sit within the `<unclear><supplied>...your reading...</supplied></unclear>` tag set. 
If you cannot read the text at all still provide the `<damage>` tag and follow it with a self-closing `<unclear/>` leaving out the `<supplied>`. 

Explanation of Attributes:   
  
`<damage>`  
* `@unit` values  
unit="word"  
unit="chars" :arrow_right: missing "characters" of a word  
unit="sentence"  
* `@quantity` values  
quantity="#" :arrow_right: referring to the previously determined unit -- how many units are unclear?  
* `@agent` values    
agent="blurred" :arrow_right: poor photographic image quality  
agent="fold"  
agent="torn"  
  
`<supplied>`  
* `@resp` :arrow_right: declaration of who is responsible for the interpretation of text  
resp="#yourInitials" :arrow_right: the hash tag is a reference indicator to the xml:id that each editor should have in the site index  
  
>>Example:  
`<damage agent="blurred" unit="word" quantity="9"/><unclear><supplied resp="#rjp">your best guess here to what the text says</supplied></unclear>`  
  
  
###Rule #2  
>Coding idiosyncratic and standard spellings:   
  
>>Example:  
`At one side of the west wall, separated by a ten-foot pine partition, was the toilet-room containing an iron <choice><sic>zinc</sic><reg resp="#rjp">sink</reg></choice> with one faucet of running water.`  
  
  
###Rule #3  
>  
  
>>Example:  
`A <seg>pale-faced <w type="noun" ana="#workingGirl">Hannah</w> refused to stitch the dress. The lazy <w type="noun" ana="#foreperson">foreman</w> yelled at her, "You are <seg><w type="adj" subtype="poss" ana="#foreperson">my</w <w type="adj" ana="lazy">laziest</w> <w type="noun" ana="#workingGirl">stitcher</w></seg>".`  
  
  
###Rule #4  
>  
  
>>
  


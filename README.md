You can localize these four mods by translating files shared here.

Red: https://steamcommunity.com/sharedfiles/filedetails/?id=3032112884

Green: https://steamcommunity.com/sharedfiles/filedetails/?id=3219969350

Blue: https://steamcommunity.com/sharedfiles/filedetails/?id=2970853759

Purple: https://steamcommunity.com/sharedfiles/filedetails/?id=3342218134


# Card-Strings.json

Card-Strings.json stores information about card titles and descriptions. A typical card looks like this:

```
"kobeBlue:Foo": {
  "NAME": "Foo",
  "DESCRIPTION": "Do something.",
  "UPGRADE_DESCRIPTION": "Do something twice.",
  "EXTENDED_DESCRIPTION": ["Additional text 1", "Additional text 2"]
},
```

In order to translate a card, you need to translate every *** below.

```
"kobeBlue:Foo": {
  "NAME": "***",
  "DESCRIPTION": "***",
  "UPGRADE_DESCRIPTION": "***",
  "EXTENDED_DESCRIPTION": ["***", "***"]
},
```

EXTENDED_DESCRIPTION contains any additional text for non-standard use. Use cases include the hint message for Fathom, the block amount preview for Ward, and the "I can't play this" speech bubble for Decoy.


## Symbols
  Below are the special symbols used in card descriptions. Most symbols require a space before and after it to work.

  ```
    [R] [G] [B] [W]: Red / Green / Blue / Purple Energy symbols. Each one of these will be replaced with a single energy symbol.
  
    !D!: Damage value. The game applies all damage modifiers to the base damage and inserts the final value in here.
    
    !B!: Block value.

    !M!: Miscellaneous numerical value, such as debuff duration and draw count
    
    !kobeBlue:SecondMagic!: Same as above. Used when a card requires two types of special values.
    
    *: Manual word highlight. A word prefixed with an asterisk will be colored yellow. Keywords are highlighted automatically, so this is mainly for created cards like Shivs.

    NL: Manual line break. These are optional and you can add/remove/relocate them as needed. Note that the game can handle long texts on its own, so you're only going to do that to fix awkward line breaks.
```

## Base Game Keywords
Base game keywords like Strength and Evoke are only recognized by the game when formatted properly; each keyword must be capitalized, and must be separated from the rest of the text with spaces, even in languages that normally do not use spaces.

If a keyword consists of two words in your language, replace the space with \u00A0, so "Translated Keyword" keyword will be Translated\u00A0Keyword.

# Keyword-Strings.json

Modded keywords are defined in Keyword-String.json and work differently from base game keywords. The English version of this mod series uses two modded keywords (Deck and Common) only because the text box was too small. It's completely fine to leave this file empty if you can explain those cards within their text boxes. You can also create your own keywords if you need to.

I actually know very little about how this work, so I'm just quoting the [template mod](https://github.com/Gremious/StS-DefaultModBase/blob/master/theDefault/src/main/java/theDefault/DefaultMod.java) I used. [This page](https://github.com/Gremious/StS-DefaultModBase/blob/master/theDefault/src/main/resources/theDefaultResources/localization/eng/DefaultMod-Keyword-Strings.json) might be helpful as well.

> Keywords on cards are supposed to be Capitalized, while in Keyword-String.json they're lowercase
> Multiword keywords on cards are done With_Underscores
> If you're using multiword keywords, the first element in your NAMES array in your keywords-strings.json has to be the same as the PROPER_NAME.
> That is, in Card-Strings.json you would have #yA_Long_Keyword (#y highlights the keyword in yellow).
> In Keyword-Strings.json you would have PROPER_NAME as A Long Keyword and the first element in NAMES be a long keyword, and the second element be a_long_keyword


# Power-Strings.json

Internally, buffs and debuffs are called Powers (not to be confused with the card type). Power-Strings.json describes what to show on modded power tooltips. Each tooltip consists of multiple strings so the game can deal with plurals, and insert/update numbers when the power is applied/stacked. Since the order of those numbers is immutable, you will need to adapt your translation to fit the English format.

## Symbols
Power tooltips use different symbols from card descriptions:

```
#y: A word prefixed with #y is colored yellow. Mainly for keywords.

#b: Colors a word blue. Often placed at the end of a string so the number that follows becomes blue.
```


# Applying Localization

You can apply your localization locally. Locate the directory StS is installed to by right clicking your Steam library > Manage > Browse Local Files, then place all three files for the mod you're localizing in ```...\Steam\steamapps\workshop\content\[modID]\[language]``` folder. Files must be UTF-8 encoded.

Language code:
```
  German: deu
  Dutch: dut
  English: eng
  Esperanto: epo
  Finnish: fin
  French: fra
  Greek: gre
  Indonesian: ind
  Italian: ita
  Japanese: jpn (Try jpn2 if jpn doesn't work)
  Korean: kor
  Norwegian: nor
  Polish: pol
  Portuguese (Brazil): ptb
  Russian: rus
  Spanish: spa
  Croatian: srb
  Serbian: srp
  Thai: tha
  Turkish: tur
  Ukrainian: ukr
  Vietnamese: vie
  Chinese (Simplified): zhs
  Chinese (Traditional): zht
```


# Sharing Localization

Publish your language files and notify me via the workshop page. I'll add your files to the main mod.


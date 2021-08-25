Need help? Visit our discord! [http://discord.skerritt.blog](http://discord.skerritt.blog)
# Adding Regex
1. Visit our regex file [here](https://github.com/bee-san/pyWhat/blob/main/pywhat/Data/regex.json)
2.  Add your Regex. Some notes on what the keys mean:

* name (string): The name of the regex, I.E. IPv4 Address.

* Regex (string): the regex itself. The regex should be in `^(your regex)$` format.

plural_name (boolean): if the name has to be plural (latitude & longitude coordinates) please set this to True.

* Description (string):  If the name is confusing, please add a description. "Social Security Number" -- the description would be a Wikipedia link explaining it's an American thing. Please do not include a description if the name is _not_ confusing.

* URL (string): If there is a way to analyse the text online, put it here. An example is Latitude & Longitude coordinates with a URL linking to Google Maps. So it'd do `maps.google.com/place/`. This way it takes you directly there. Not all regex have URls. 

* rarity (Float between 0.0 and 1.0): How unlikely is it to be a false-positive? 1 for very unlikely, 0 for very likely. ❗ Please place your regex in the file in the order of rarity from smallest to largest. So rarity of 0 will go at the bottom, rarity of 1 will go at the top.

* Tags (List of strings): A list of tags for the regex. If we already have a similar regex, please use those tags.

3. Write tests!
* Write tests here:
https://github.com/bee-san/pyWhat/blob/main/tests/test_regex_identifier.py
and here:
https://github.com/bee-san/pyWhat/blob/main/tests/test_click.py which uses this file: https://github.com/bee-san/pyWhat/blob/main/fixtures/file

Just copy and paste the other tests, but replace the:
* Name
* Inputted text

It's important we properly test our code :-)

# Additional stuff

## Subcategories

PyWhat can not only identify information but also identify something in the already identified text. Let us use the international phone number as an example. We have a number like `+1-202-555-0156`, What identifies this text as a phone number, and it also identifies the country of that number:
![](https://github.com/bee-san/pyWhat/blob/main/images/subcategories.png)

This is done by using subcategories.

Here is how the phone number's regex looks like:
```json
{
   "Name": "Phone Number",
   "Regex": "^(\\s*(?:\\+?(\\d{1,3}))?[-. (]*(\\d{3})[-. )]*(\\d{3})[-. ]*(\\d{4})(?: *x(\\d+))?\\s*)$",
   "plural_name": false,
   "Description": null,
   "Rarity": 0.5,
   "URL": null,
   "Tags": [
      "Identifiers",
      "Credentials",
      "Phone Number"
   ],
   "Children": {
      "path": "phone_codes.json",
      "entry": "Location(s): ",
      "method": "hashmap"
   }
},
```

Note the "Children" part of it - it has all the information required:

`"entry"` - specifies what string will appear in the description.

`"path"` - path to a subcategories file that is in the `Data` directory. The file should look like this:
```json
{
   "+93": "Afghanistan",
   "+358": "Finland",
   ...
}
```
This file contains elements in a `first:second` format.

`"deletion_pattern"` - it is optional and specifies the regex pattern that will be applied to the identified information before searching for subcategories.
For example, the MasterCard number can be without spaces (like 5409010000000004) or with (like 5409 0100 0000 0004). By using `"deletion_pattern": "\\s"`  the whitespace is removed, so the subcategory checks will run on a string like `5409010000000004` even if it was `5409 0100 0000 0004` before.

`"method"` - can be "regex", "startswith" or "hashmap"
* `"regex"` - `first` is a regex. If the regex matches on a string, the `second` will be included in the description
* `"startswith"` - if string starts with `first`, `second` will be included in the description
* `"hashmap"` - Optimized version of `startswith` that uses hashmaps.

Take a loook at [regex.json file](https://github.com/bee-san/pyWhat/blob/main/pywhat/Data/regex.json) for more examples.
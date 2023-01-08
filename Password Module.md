# Import the Module

```
from Technology import password
```

# Classes

This module is used for cryptographic algorithms

## Dictionary

This class is used to generate encrypted dictionaries

### Caesar
```
Caesar(self, Offset:int, Uppercase=True, Lowercase=False, Number=False, Self_String=None) -> dict
```

This class is used to generate a dictionary of Caesar passwords

**Parameter_Role**
- Offset: Sets the number of character offset bits
- Uppercase: Enables/disables uppercase letters
- Lowercase: Enables/disables lowercase letters
- Number: Enable/disable numbers
- Self_String: Enter your own custom string to generate a dictionary.

**FAQ**
1. When Self_String is enabled, the bool types of Uppercase, Lowercase, and Number will be ignored, and the dictionary will be generated directly using Self_String for the value, so the three ignored data set at this time will be invalid
2. The offset parameter cannot exceed the number of strings to be generated as a dictionary, otherwise it will self-explode
3. You cannot set Uppercase, Lowercase and Number at the same time without setting Self_String, that is, there is no string to generate, otherwise it will explode.

## Encrypt

This class is used to encrypt plaintext

### Caesar
```
Caesar(self, Text:str, Dictionary:dict, Mode="Strict", Add_Ignore=True) -> str
```

This function can encrypt the name using the Caesar password, but do not use this password to show that Caesar is no longer secure

**Parameter_Role**
- Text: Text that needs to be encrypted
- Dictionary: Dictionary required for encryption(can be generated using the Dictionary object)
- Mode: Encrypted mode, You can view all modes in the Mode property of the object.
- Add_Ignore: Add characters that need to be ignored in the dictionary, these characters will be preserved, and you can modify the value of Ignore to change them

**Mode_List**
- Strict: Include all the characters in plaintext in the dictionary, if they do not, they will self-detonate.
- Ignore: Ignore and discard all characters that are not included in the dictionary.
- Retain: Keep undefined characters (undefined characters are automatically added to the dictionary)
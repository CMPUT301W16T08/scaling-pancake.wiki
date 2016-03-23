Description of changes made during the code refactoring lab.

REFACTORING: 

1. Variable 'instrument' at line 656 is never used in Controller.java
- Removed line 656
-Addressing this got rid of bloat, removed unecessary code

2.  Problem synopsis      [I18N] Hardcoded string "Nothing to show.", should use @string resource (at line 64)  in InstrumentList

3. Removed unecessary semicolons

4. Local variable 'string' is redundant at line 93 of Serializer
Makes code easier to read; doesn't give the impression that the string is
being used or changed before being returned.

5. Fixed unused imports - removes bloat from the code, make the app/gradle run faster
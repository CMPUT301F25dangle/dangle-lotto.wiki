# Welcome gamers

## Coding Conventions
- descriptive variable/method/class names
- variable names in camelCase
- booleasn should start with is/has/can
- function/method names also in camelCase
- each function should have a header that explains it's role, arguments, and return values
- constants in ALL_CAPS_WITH_UNDERSCORES
- class names in PascalCase
- XML id's and resource names in snake_case
- Activities/Fragments should match their xml file names
- Other files should follow PascalCase with the class name as the file name

# Examples

In terms of naming, it's fine if you are doing something like `for x in...` or have some tempoary variables that don't have descriptive names (tho should be labelled as temp or sum). Anything important should be properly named.
```java
Examples for camelCase:

int countChars;
boolean isToggleable; // booleans should start with is/has/can 
public int calcScore(args);

Examples for constants:
private static final int MAX_USER_COUNT = 100;
private static final String BASE_URL = "https://api.example.com/";

Examples for PascalCase:
public class UserProfileActivity {}
public interface OnItemClickListener {}

Examples for XML id's:
android:id="@+id/login_button"
<string name="app_name">My App</string>
<color name="primary_color">#6200EE</color>

Examples for File Names:
MainActivity.java -> activity_main.xml
UserProfileFragment.java -> fragment_user_profile.xml
CustomArrayAdapter.java -> should contain a class definition CustomArrayAdapter
```

Here is a template for the header of the **function** and an example for where to put it:
```
/**
 * Brief one-line summary of what the method does.
 *
 * <p>Optional: Longer description of behavior, edge cases, or context.
 *
 * @param paramName  Description of the parameter (what it represents, valid ranges, etc.)
 * @param anotherParam  Description of another parameter
 * @return Description of what this method returns (and when)
 * @throws ExceptionType  Description of conditions that cause this exception (if any)
 */
```

```
/**
 * Calculates the average score from a list of user scores.
 *
 * <p>If the list is empty, this method returns 0.0 instead of throwing an error.
 *
 * @param scores A list of integer scores (each between 0 and 100).
 * @return The average score as a double (0.0 if the list is empty).
 */
public double calculateAverage(List<Integer> scores) {
    if (scores == null || scores.isEmpty()) {
        return 0.0;
    }

    int sum = 0;
    for (int score : scores) {
        sum += score;
    }

    return (double) sum / scores.size();
}
```

And this is the template to put at the top of each **class definition**:
```
/**
 * [ClassName] — short one-line summary of the class purpose.
 *
 * <p>Longer description (optional): Explain what this class represents, 
 * its main responsibilities, and how it fits into the overall app structure.
 *
 * <p>Usage example (optional):
 * <pre>
 *     ExampleClass example = new ExampleClass(context);
 *     example.doSomething();
 * </pre>
 *
 * @author Your Name
 * @version 1.0
 * @since 2025-10-07
 */
```
If you would like to be super thorough, you can also add @see and @module tags:
- @see references related modules/documentation
- @module is simply what feature or module the class is a part of
```
@see RegisterActivity
@see AuthManager
@module Authentication
```

Peakaboo's style guideline is a _guideline_. It exists to describe a set of best practices to produce code which is readable, reliable, and consistent with Peakaboo's existing code base. Rigid adherence to the style is preferred but not required. Large and consistent departures may raise some eyebrows.

## Code Formatting

### Variable Names
Variable names should be non-cryptic. 

```diff
- List<String> list;
+ List<String> usernames;
```
Note that non-cryptic is not the same as long. Some times a single letter variable really is the right balance between descriptive code and readable code.
```diff
- for (int yDimensionCounter = 0; yDimensionCounter < yDimensionSize; yDimensionCounter++) {
-     for (int xDimensionCounter = 0; xDimensionCounter < xDimensionSize; xDimensionCounter++) {
-         gridCellFunction(xDimensionCounter, yDimensionCounter);
-     }
- }
+ for (int y = 0; y < height; y++) {
+     for (int x = 0; x < width; x++) {
+         gridCellFunction(x, y);
+     }
+ }
```

### All if/else, for, do/while Statements Have Braces
```diff
- if (condition)
-     statement;
+ if (condition) {
+     statement;
+ }
```

### Short If Statements
Short if statements can go on one line if it improves readability, but it must include braces.
```diff
+ if (empty) { return; }
```

### Opening braces
Opening braces go on the same line as the preceding statement or condition.
```diff
- for (var item : list) 
- {
+ for (var item : list) {
    item.action();
}
```

### Line Length

Don't be overly concerned about line length. Try to keep most lines below 120, but code readability is more important.

## File Organization

### No Wildcard Imports.
Don't use wildcard imports. A good IDE makes this a non-issue.
```diff
- import foo.*;
+ import foo.bar;
+ import foo.baz;
```

### Class Ordering
Generally, a class should contain, in order:
* Fields
* Constructors
* Methods


### Class Definitions
Most files should only have one class and should not exceed 1000 lines. No files should contain more than a few supporting classses.

## Comments

### Comments should explain why not what
Comments should document why things are being done the way they are, rather than what's being done.
```diff
- //looping over the elements
+ //can't use an iterator here because of concurrent modification
for (int i = 0; i < list.size(); i++) { ...
```
### Comments should explain complex or non-obvious solutions
Sometimes complicated code reflects a complicated problem. Sometimes a quirk of the language (or the existing code) makes the obvious solution impractical. In those cases, use comments to describe the problem and the solution. Try to include both what is being done _and_ why it's being done that way.

### Comments should go above rather than to the right of code
```diff
- doThing(); //Explanation
+ //Explanation
+ doThing();
```
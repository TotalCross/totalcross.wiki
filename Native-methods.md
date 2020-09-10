# Table of contents
- [TotalCross & native methods](#)
- [Syntax](#syntax)
  - [Java level](#java-level)
  - [C level](#c-level)
      - [Arguments](#arguments)
      - [Return](#return)
- [Calling native methods](#)
- [Writing your native methods](#)

***

# Syntax
TotalCross has a certain syntax for native methods to be written

## Java level

The Java method can be either marked as native or have a Java implementation and the annotation 
```java
@ReplacedByNativeOnDeploy
static String getMyString() {

...

```

the annotation exists so we can provide a java implementation when running on the `Launcher`, using the JDK itself, and a native implementation when running on the device, without resorting to template methods, polymorphism or whatever.

## C level
The syntax of the C function that is mapped to the java method is the following:
```html
<first-letter-of-each-package-in-lowercase><camel-case-characters-of-class>_<method-name>_<first-letter-of-each-type-argument>(NMParams p)
```

for example:

```java
package totalcross.ui.image;

...

public class Image {

...

  @ReplacedByNativeOnDeploy
  final public void applyColor(int color) {

...

```

becomes:

```c
tuiI_applyColor_i(NMParams p);
```

### Arguments
There are some details about method arguments:
| Type | Variable notation | Array notation |
|--|--|--|
|int| i | I |
|long| l | L | 
|char| c | C |
|double| d | D |
|boolean| z | Z |
|byte| b | B|
|String| s | S |
|Object| o | O |

Therefore:
- Upper case for arrays;
- Functions without arguments doesn't need the last `_` term;
- TotalCross don't support native float, but you can workaround with double;
- Methods with `f` like `tsC_getBreakPos_fsiib`:
   ```java
   getBreakPos(FontMetrics fm, StringBuffer sb, int start, int width, boolean doWordWrap)
   ```
   are just object references;
- The class name is formed by camel case, so `NotificationManager` becomes `NM`, `NativeDB` becomes `NDB`, etc.

### Implementation


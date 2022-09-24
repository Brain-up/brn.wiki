Set Kotlin code style (https://kotlinlang.org/docs/reference/coding-conventions.html):
1. To configure the IntelliJ formatter according to this style guide, please install Kotlin plugin version 1.2.20 or newer, go to Settings | Editor | Code Style | Kotlin, click on "Set from…"link in the upper right corner, and select "Predefined style / Kotlin style guide" from the menu.

To verify that your code is formatted according to the style guide, go to the inspection settings and enable the "Kotlin | Style issues | File is not formatted according to project settings" inspection. Additional inspections that verify other issues described in the style guide (such as naming conventions) are enabled by default.

then set Use single name import

           Always Use Ctrl+Alt+l after change classes before commit!

2. use $gradlew ktlint to check code style - if this task failed - there is report in build\reports\ktlint where you can find what is wrong and fix it manually or you can use $gradlew ktlintFormat to fix it automatically
if $gradlew ktlint task is failed - build project would be also failed so you need to fix code style in any cases

3. **we do not use extra brackets {} in single line after condition**
> if (true)
>  println("not use brackets {} if it is a single line after condition")

4. lets not use extra lines between code lines - fun would be shoter and more readable. 
use it in very random cases, when you really have to mark different semantic code blocks - but remember, that you can separate semantic code blocks in different funs, as uncle Bob says. let's follow his approach and make code cleaner, shorter and readable. 
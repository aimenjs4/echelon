# echelon

A terminal toolbox I wrote in Java while learning the basics. It starts with a menu that has three tools:

- Recordbook lets you write one line about your day. Entries are saved to `day_answer.csv`, and you can add, edit, search and list them.
- Calculator does + - * / with two numbers.
- Monkeytype reads your typing test results from `results.csv` (date, WPM, accuracy) and draws them as a chart right in the terminal.

At the prompt, type the tool's name (for example `recordbook`), or `exit` to quit.

## Run it

You need a JDK. The chart uses the ascii-data library, whose jar is included in the repo.

```
javac -cp ascii-data-1.4.0.jar -d out src/Main.java
java -cp out:ascii-data-1.4.0.jar Main
```

On Windows, use `;` instead of `:` in the classpath.

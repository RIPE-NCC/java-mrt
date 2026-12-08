java-mrt
========

Java library to parse the binary MRT format.

This library is released under LGPL license. Read LICENSE.txt.

## Releasing
Do not touch anything in `pom.xml`, do not update versions.

1. Commit and push all the changes.
2. `mvn release:clean release:prepare`
   - answer all the questions (just hit `return`)
3. `mvn release:perform`
4. Check that new version was released on Nexus
5. Check that new tag was set in Github
6. Make a new release via Github interface using latest tag.

## Code style

The Java sources are formatted by the Eclipse formatter with the profile `eclipse-formatter.xml`: four spaces, lines of
at most 120 characters. Maven has to run on Java 17 or newer for this.

Let Git format the files of each commit, once per clone:

```sh
$ git config core.hooksPath .githooks
```

The hook `.githooks/pre-commit` formats the staged Java files and stages the result; it takes about a second. To
format or to check the whole project:

```sh
$ mvn -N spotless:apply
$ mvn -N spotless:check
```

Code between `// @formatter:off` and `// @formatter:on` is not touched, which is meant for tables laid out by hand.
An editor that uses the Eclipse formatter (jdtls, or IntelliJ with the plugin "Adapter for Eclipse Code Formatter")
can import the profile and then formats the same way.

`git blame` skips the commit that reformatted the sources once a clone is told to:

```sh
$ git config blame.ignoreRevsFile .git-blame-ignore-revs
```

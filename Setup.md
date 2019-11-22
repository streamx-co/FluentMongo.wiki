## Add the following dependency to your project:

  [![Maven Central](https://img.shields.io/maven-central/v/co.streamx.fluent/fluent-mongo?label=fluent-mongo)](https://search.maven.org/search?q=g:%22co.streamx.fluent%22%20AND%20a:%22fluent-mongo%22)
  (click the badge for details)

## Static Imports

*(FluentMongo maps official Mongo driver static functions, e.g. `all`, `exists`, etc. Importing them with static import makes the code look more concise)*

**IJ users**: to lookup for the static functions like `all` press *Ctrl+Alt+Space* and then *Alt+Enter* to add it with static import.

**Eclipse users**: edit your *Java > Editor > Content Assist > Favorites* preferences and add the following static imports:

* co.streamx.fluent.mongo.grammar.FluentFilters
* co.streamx.fluent.mongo.grammar.FluentIndexes
* co.streamx.fluent.mongo.grammar.FluentProjections
* co.streamx.fluent.mongo.grammar.FluentSorts
* co.streamx.fluent.mongo.grammar.FluentUpdates

<!--
  IJ users: edit your *Editor > Code Style > Java > Imports* settings. Ensure 'Static' is checked for your imports.
    > IJ users may add only co.streamx.fluent.SQL.SQL package and check the 'With Subpackages
-->

## [Lombok](https://projectlombok.org)

Follow the link above and proceed with provided install instructions.
Though not strictly required, greatly helps by removing the [boilerplate code](https://en.wikipedia.org/wiki/Boilerplate_code) needed for entity declarations. Throughout this book all the entities will be declared with the help of lombok.

## Method Coloring

For better readability it's possible to change coloring for Mongo mapped methods in IDE (`all`, `exists`, etc). Try `RGB: 0,64,128` without *Italic* effect.

**Eclipse users**: Java > Editor > Syntax Coloring. Expand Java and change coloring for <u>*Static Method Invocations*</u> and <u>*Abstract Method Invocations*</u>.

**IJ users**: Editor > Color Scheme > Java. Expand Methods and change Foreground for <u>*Static imported method call*</u> and <u>*Abstract method*</u>.

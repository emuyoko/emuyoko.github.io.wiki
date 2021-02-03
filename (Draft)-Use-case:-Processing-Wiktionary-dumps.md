※ GitHubの Wikiのかきかたを勉強中。
画像どうやって貼るには、リポジトリにコミットするか ダミー issue をつくってアップロードするしかないらしい。めんどくさすぎる。

# Introduction

En-Wiktionary data looks attractive when I want to have dictionary data in my private database.
Because it has a large number of vocabulary and their inflection tables are well maintained.
Moreover, even the dump data is provided.

The page data in the dump is described in wiki text format.
In addition, an inflection table is not described as a large wiki table, there is an only short template command.
For example, a 19-by-3 table is represented by `{{ru-conj|impf|1a+p|чита́ть}}` .

Wiktionary uses a complex combination of Wiki templates and Lua modules to generate wiki text (including HTML fragments).
So many templates and modules have been created for each language and part of speech.

How can I quickly convert the template to HTML? The easiest way is to use bliki-wikipedia-parser.

# How to get started

["Mediawiki2HTML" page](https://github.com/axkr/info.bliki.wikipedia_parser/wiki/Mediawiki2HTML) and
["ScribuntoLuaEngineIntegrationTest" test class](https://github.com/axkr/info.bliki.wikipedia_parser/blob/master/bliki-core/src/test/java/info/bliki/extensions/scribunto/engine/lua/ScribuntoLuaEngineIntegrationTest.java) are useful.
The following steps are just a practical example.

**First, get the Wiktionary dumps and extract the necessary data.**

Extract the data of the word page of interest. It also extract all dependent templates and modules.

I used CirrusSearch dumps. See "Appendix: How to use CirrusSearch dumps" section for details.

**Then, convert Wiki text to HTML using bliki-wikipedia-parser.**

```java
public String convertWikiToHtml(String pageName, String wikiText) {
  WikiModel wikiModel = new WikiTestModel(Locale.ENGLISH,
            "http://www.bliki.info/wiki/${image}",
            "http://www.bliki.info/wiki/${title}",
            "wiktionaryTestModel");
  wikiModel.setUp();

  wikiModel.addTemplateFunction("#tag:templateStyles", new AbstractTemplateFunction() {
    @Override
    public String parseFunction(List<String> parts, IWikiModel model, char[] src,
        int beginIndex, int endIndex, boolean isSubst) throws IOException {
      return ""; // ignore "TemplateStyles" module.
    }
  });

  wikiModel.setPageName(pageName);
  return wikiModel.render(new HTMLConverter(), wikiText);
}
```

This is all the code of the HTML generator.
["WikiTestModel" test class](https://github.com/axkr/info.bliki.wikipedia_parser/blob/master/bliki-core/src/test/java/info/bliki/wiki/filter/WikiTestModel.java) can be used as it is.

Dependent templates and modules are placed in the resource directory.
See the integration test for more information on [placement layouts and filename conventions](https://github.com/axkr/info.bliki.wikipedia_parser/tree/master/bliki-core/src/test/resources/wiktionaryTestModel).

**Finally, parse the HTML to create the data for the dictionary.**

This is not a task of bliki-wikipedia-parser, my own task. It's still under construction.

# What to do next

Now one or some word page has been analysed successfully. The remaining issues for further analysis are follows.

- en-Wiktionary has over 6M pages, over 30k templates, over 50k modules, over 3k redirect pages.
It is hard to store as a file per page.
- Page names (including templates and modules) contain non-ASCII characters in various languages.
It is inconvenient as a file name.
- Wiktionary is not only in English edition. They seem to use different templates and modules than en-Wiktionary.
The namespace localization is also needed.

# Appendix: How to use CirrusSearch dumps

I recommend CirrusSearch dumps over (commonly used) multistream-bzip2 XML dumps. Because of the following reasons:

- The data of one word page fits on one line. The below shell command provides the complete data for the required page. 
`zgrep 'title=\"(JSON-encoded page name)\"' enwiktionary-YYYYMMDD-cirrussearch-content.json.gz`
- Similarly, templates and modules are stored in `enwikitionary-YYYYMMDD-cirrussearch-general.json.gz` .
- Every line has the "template" section. It is the complete list of templates and modules that the page depends on.

The official description of CirrusSearch dump format is https://meta.wikimedia.org/wiki/Data_dumps/Misc_dumps_format#Cirrus_search_index_dumps .

CirrusSearch dumps can be downloaded from https://dumps.wikimedia.org/other/cirrussearch/ .

CirrusSearch dumps are an easy-to-use format, but it has some pitfalls.

- The "title" section does not contain the namespace prefix.
  For example, to find the "Template:link" page, search for "namespace": 10 and "title": "link".
- The contents of the redirect pages are not included.
  Instead, those page names are listed in the "redirect" section of the destination page.
  For example, the "redirect" section of "Template:link" is `"redirect":[{"namespace":10,"title":"l"},{"namespace":10,"title":"L"}]` .
- Therefore, you should remember to add those redirect pages to bliki-wikipedia-parser resources folder.
  For example, create files `templates/l` and `templates/L` whose content is only `#REDIRECT [[Template:link]]` .

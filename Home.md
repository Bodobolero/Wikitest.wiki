Welcome to the Wikitest wiki!

## This wiki uses JohnnyDecimal structure

What is JohnnyDecimal https://johnnydecimal.com/

How to generate a category hierarchy https://johnny-decimal-generator.netlify.app/ 

## Github markdown

This wiki uses [Github markdown syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

Example of an internal link (link to another page in this wiki):

[13.01 Generate SQL for natural language question](13.01-Generate-SQL-for-natural-language-question)

[You can also use a different page title for the linked content](13.01-Generate-SQL-for-natural-language-question)

## Contributing

Before you can contribute you must be added by me as a collaborator to the wiki GitHub repository - open an issue or ping me if you want to collaborate.

Once you are a collaborator you can directly edit **existing pages** on github.com

To change the JohnnyDecimal category hierarchy or add new pages, clone the wiki's GitHub repo and edit locally, then push back to GitHub repo.

You can clone it like this in the MacOs Terminal command line

```git clone git@github.com:Bodobolero/Wikitest.wiki.git```

## Adding a new category (in your local repo clone)

To add a new category into the JohnnyDecimal system just edit

_Sidebar.md

## Adding a new page to a category (in your local repo clone)

To add a new page to the wiki, e.g. a new leader page under category “Leadership” called "21.01 Elon Musk"

This is the first document in Category 21 "Leadership". Thus it is 21.01 according to Johnny Decimal.

Create directory structure for “Leadership” because this is the first page in this category

```mkdir -p 20-29-Team-and-human-resources/21-Leadership```

**Important: in the directory names replace all spaces in the categories by dashes, otherwise your markdown files in the directory will NOT show up in the wiki.**

Create the markdown file in the editor of your choice

```code 20-29-Team-and-human-resources/21-Leadership/21.01-Elon-Musk.md```

**Important: again replace spaces in the topic title by dashes or your page will not be visible.**

Add the content to the markdown file and commit to github.

Edit the _Sidebar.md and link your new page in the correct category:

```
* 20-29 Team and human resources
  * 21 Leadership
    * [21.01 Elon Musk](21.01-Elon-Musk)
```



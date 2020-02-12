To get started with translating "Around DH 2020", first drop Quinn a note at qad@stanford.edu to make sure there's no one duplicating the same work.

1. Add a new folder to the root directory with the standard [two-letter abbreviation for your language](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).
2. In the root directory, edit *_config.yml* There's a section of language-specific text blurbs. For each text blurb, add the two-letter language code for your language with two spaces of indentation, then a colon, then the translation. For instance: 

<pre>footer:
  en: 'A project of <a href="http://www.globaloutlookdh.org/">Global Outlook::DH</a>.'
  es: 'Un proyecto de <a href="http://www.globaloutlookdh.org/">Global Outlook::DH</a>.</pre>
*_config.yml* has to be updated for the translation to show up.

3. Copy over the current contents of the *en* directory into the folder for the language you're adding.
* For each page (the pages in the root of your language's folder, and the pages in the *_posts* folder), replace *en* in `lang: en` in the frontmatter to the page with the two-letter code for your language.
* You should set a custom permalink for each post, e.g. replacing `permalink: /en/kuronet` with `permalink: /es/kuronet`. You can also set a custom permalink for the about page (*about.md*), by adding, for instance, `permalink: /es/sobre-el-proyecto`.

4. Translate the text in *about.md*, *index.html*, and the contents of the *_posts* folder. (*index.html* is the most important to make the site work, then *about.md*, then any number of entries in *_posts*.) Be sure to add yourself as a co-author on all of the posts you translate!

If you run into problems, please get in touch with Quinn at qad@stanford.edu!
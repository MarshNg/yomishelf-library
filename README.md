# YomiShelf library

The free books of YomiShelf, a reading add-on for Anki that works with [YomiLens](https://ankiweb.net/shared/info/1807906393).

You don't need to download anything here. In YomiShelf, open **Library > Explore** and click a book: YomiShelf takes that one book out of `yomishelf-books-4.zip`. To use the books in another reader, download the zip file: it holds 247 EPUB files.

- 66 Japanese books, about JLPT N5 to N1
- 88 Chinese books, about HSK 1 to 6+, and classics
- 93 English books, about CEFR A1 to C2: picture stories, fables, folk tales, novels with a kind lesson, and classics of wisdom, history, politics and economics

## Sources and licences

The last page of each book names its author, translator, illustrator, source and licence.

- [African Storybook](https://www.africanstorybook.org), in the versions of [Global Storybooks](https://global-asp.github.io), and [LIDA Stories](https://lidastories.net): Creative Commons Attribution (CC BY)
- [Standard Ebooks](https://standardebooks.org) (CC0) and [GITenberg](https://github.com/GITenberg): texts in the public domain in the United States
- [Aozora Bunko](https://www.aozora.gr.jp), [chinese-poetry](https://github.com/chinese-poetry/chinese-poetry), and works of 朱自清: public domain texts
- [正見網 Zhengjian.org](https://www.zhengjian.org): 正見網版權所有 ©1999-2026 ZHENGJIAN.ORG 轉載請註明出處 (reprinting is allowed when the source is named). Author, date, and a link to the original are under each story. Translations are not included: the add-on fetches them from chanhkien.org, zhengjian.or.kr and pureinsight.org when a reader asks for them.

`screenshots/` holds the pictures of the add-on's page on AnkiWeb.

## For developers

The add-on reads single books with HTTP Range requests and checks them by SHA-256. A published pack never changes; new books come in a pack with a new number. `yomishelf-books-2.zip` and `yomishelf-books-3.zip` stay for earlier versions of the add-on.

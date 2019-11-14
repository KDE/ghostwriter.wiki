I occasionally get asked why *ghostwriter* doesn't do [WYSIWYG](https://en.wikipedia.org/wiki/WYSIWYG) the way some other Markdown editors do like *Typora* or *Abricotine*.  I'm going to answer this question here comprehensively, and hopefully once and for all.

First, *ghostwriter* has several "requirements" I made for it, as follows:

1. It needs to be fast on large documents (100,000+ words).
2. It needs to support popular Markdown processors.

Requirement #2 includes allowing the user to use Pandoc and MultiMarkdown.  This requirement seeks to avoid "vendor lock-in", so that users are not trapped in some homegrown, quirky Markdown flavor--which, of course, would end up being *my* homegrown, quirky Markdown flavor.  This requirement also ensures that many export options are available, particularly with Pandoc.

There are multiple solutions for implementing both syntax highlighting and WYSIWYG in a Markdown editor, and some are faster than others.  I will explore some solutions below, and examine how they meet / do not meet *ghostwriter*'s two highest-priority requirements.

# Potential Solutions

## Solution #1

In many of the simplest editors, the text from the document is parsed through a Markdown processor every time a letter is typed.  For small documents, such as a blog post, the user does not typically notice a performance drop.  For large documents, however, such as a dissertation or a novel, the user will experience freezing each time he or she types a letter.  Unfortunately, the vast majority of Markdown editors (though some quite beautiful in many ways) are engineered in this fashion and do not have large documents in mind.

## Solution #2

Many editors, such as *Typora*, roll their own Markdown parser implementation under the hood.  Parser state is stored in an HTML DOM tree with each node (or even with each line in a plain text file).  This way, when a user types a character, only the paragraph in the node or editor line is parsed, since the parser has the context of all the previous text.  This technique avoids having to parse the entire document in order to update the syntax highlighting or the WYSIWYG elements for the new character that was entered.

This is the most ideal solution to keep *ghostwriter*'s performance top-notch.  However, this solution violates requirement #2.  The user will be locked into *ghostwriter*'s own Markdown flavor implementation, sharply limiting the number of export options.  Worse yet, a custom Markdown flavor might cause compatibility issues with existing documents made for other Markdown processors, such as Pandoc.

Although *Typora* has recently added Pandoc support, you will note that the Pandoc support is only for *exporting* documents to other file formats with Pandoc.  *Typora* does not render its WYSIWIG with Pandoc.  That means that what you see in *Typora*'s editor is not necessarily what you will get once you export.  There may be stark compatibility issues between the two flavors.

To date, Markdown processors such as Pandoc and MultiMarkdown simply do not provide an API for retrieving and passing in parser state with text.  Hence, to have an accurate preview (or WYSIWYG view) of your text with Pandoc, *Typora* would have to pass the entire document into Pandoc each time a character is typed, which leads us back to the less-than-optimal solution #1 above.

Finally, I can't stress how difficult it is to roll your own Markdown processor.  Thus far, *ghostwriter* "cheats" in its syntax highlighting and does not accurately render nested lists/code blocks/block quotes.  Read the [CommonMark specification](https://spec.commonmark.org/), and you will begin to appreciate how much work it is to implement a solid Markdown parser.

## Solution #3

I have chosen to have *ghostwriter* wait for the user to stop typing before updating the live HTML preview.  This way, the entire document can be fed into the chosen Markdown processor without the application freezing after entering every single letter.  For most cases, this should hide the "freeze" effect of large documents.  This solution is not perfect, but it fulfills both requirements.

# Odds and Ends

You will notice that none of the above proposed solutions have anything to do with Qt or its limitations.  Right now, *ghostwriter* uses QPlainTextEdit as its editor simply because it has the best performance for large documents.  However, QTextEdit also has relatively fast performance in most cases.

The reason I cannot switch to it, however, is because of the corner cases.  In particular, adding a word to the dictionary and updating the live spell check underlining in QTextEdit causes a 30-second freeze on large documents, as does changing the color scheme.

*FocusWriter* works around the add-word-to-dictionary issue by setting a recurring timer and slowing updating the highlighting for the misspelled words a few lines at a time.  For theme updates, however, this workaround is less than ideal and results in 30 seconds (or more!) of half-baked text coloring.  Even if there were reasonable workarounds to these limitations, there is no point in making the switch, simply because of the limitations to the above solutions, with the notable exception of right-to-left languages, as sadly QPlainTextEdit only implements that feature halfway.

Finally, I don't see the point of WYSIWYG for Markdown.  Sure, it saves some horizontal space not having to have a live preview window.  However, the reason I stopped using *LibreOffice Writer* for my writing is because I wanted to make sure the formatting was consistent and thus more searchable.  With Markdown, I can see the formatting and search for formatted text without any surprises.  I can also know that when I covert to another format, it will be what I expect.  Best of all, working with plain text is simply fast.  I can finally write a 500,000 word epic document without having to split the document into chunks to avoid freezes.

I personally feel that using a proper rich text editor for WYSIWYG makes the most sense, and I can't recommend *FocusWriter* highly enough.  Thankfully, there are now a multitude of Markdown editors out there, and you can choose the one that's right for you.
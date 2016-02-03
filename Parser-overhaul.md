The first parser I wrote was a quick proof of concept. The second parser tried to bring structure, but wasn’t much better than the first, and introduced new bugs. It’s time to implement a proper parser.

The goals of writing this parser are the following:

* Write a parser that is strict. Any unhandled case should cause an error.
* Write a parser that is well-tested. It currently is barely tested (and the tests even fail).
* Specify the language more formally.

Things we’d like to have:

* a fast parser
* nice error reporting

## Handling indentation

D★Mark is an indentation-based language. Indentation-based languages are trickier to parser with traditional tools, and so I’d like to hand-write a parser. Given the simplicity of the language, this should not be too hard, and will make it easier to do good error reporting.

One aspect of D★Mark that makes parsing a little tricky is that elements can have an apparent indentation that does not match the real indentation. This is especially apparent in code listings:

    para. Here is some code.
    listing.
      def greet
        puts 'Hi!'
      end

This is parsed as follows:

    element(para,
      text("Here is some code."))
    element(listing,
      text("def greet\n  puts 'Hi!'\nend"))

The fourth line (with the `puts`) is not indented more than the others; it’s part of the same element, but its contents start with two extra spaces.

The following example illustrates a similar problem:

    para.
      Here is some code:
      listing.
        def greet
          puts 'Hi!'
        end
      Isn’t that code beautiful?

This is parsed to the following:

    element(para,
      text("Here is some code:"),
      element(listing,
        text("def greet\n  puts 'Hi!'\nend")),
      text("Isn’t that code beautiful?"))

This is a paragraph, containing the text “Here is some code:”, a `listing` element, and more text. The “Isn’t…” is part of the `para` element, rather than the `listing` element, because its indentation is not enough to put it inside the `listing` element.

This has some ambiguity, however: any of the lines `def`, `puts` and `end` could be considered to be outside of the `listing` element, because they are insufficiently indented, but have extra spaces at the beginning. In other words, it could be parsed to the following:

    element(para,
      text("Here is some code:"),
      element(listing,
        text("def greet\n  puts 'Hi!'")),
      text("  end\nIsn’t that code beautiful?"))

I’ve decided to resolve this ambiguity by include lines in the open element greedily, and only assigning lines to lesser-indented elements when the indentation is not enough to include them.

### Technique

**Brainstorming only for now!**

* Have at least one line on the stack at all times. When moving to a more indented line, push onto a stack. Have a stack listener that generates the tree automatically.

* Require two spaces for indentation. No exceptions.

* Require a line to be indented two spaces more than the previous line, exactly the same, or less. The following example would be a single `p` element with the content "  p. foo":

        p.
            p. foo
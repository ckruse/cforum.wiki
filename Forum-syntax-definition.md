The syntax of the Classic Forum is basically a BB dialect. It consists of tags and empty tags. Each tag may have parameters and (exactly one) argument. Empty tags have to have at least one named argument or one unnamed argument. A named argument is something in the form `[tag param1=value param2=value]`. An unnamed argument is just a value after the tag with an equal sign before it: `[tag=value]`

## Examples


### empty tags

    [url=http://example.org/]
    [remote-signature href=http://example.org/cgi-bin/sig.pl]

### block tags

    [code]
    some code
    [/code]

    [code lang=perl]
    my $x = 10;
    [/code]

    [url=http://example.org/]Just an example[/url]


## A list of tags

### `[url]`

Generates a link. The Tag consists of two forms: empty and block. It has one unnamed argument and the optional content of the block is the content of the link; if no content is given, the URL is used as link content.

### `[img]`

Generates an img tag. It has an unnamed argument and may optionally use the block form; in this case the content is the content for the `alt` attribute. If no content is given, the content of the `alt` attribute is empty.

### `[code]`

Generates a <code> tag. Exists only in block mode. Optionally one unnamed argument defining the language.

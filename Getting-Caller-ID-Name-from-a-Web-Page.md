Getting Caller ID Names (CNAM) from the internet is a pain in the but and worse, seems to require a fair bit of maintenance as web pages change their outputs.  Enough people ask about how to create/debug/understand web lookup sources that this page was created to give them a push in the right direction.

## Big Picture
Individual lookup sources for Superfecta 2.x are stored in the folder `/var/www/html/admin/modules/superfecta/bin/` in individual PHP files.  Even with a vague understanding of programming languages, when you look thru one of these files you will get a sense of what is being accomplished.  For web lookups there are two main parts, getting the contents of a URL and searching through those contents for the CNAM.  The phone number variable is available in the PHP code as the variable `$thenumber` and when found you set the CNAM to the variable `$name`.

### get_url_contents
Somewhere in the code you will see a line similar to this:
`$url = "<url that searches somewhere for something>";`
A simple site may permit direct searching a URL of the form
`$url = "http://numberlooker.com/search?$thenumber";`
Here is a complex example of a URL where we are searching an Australian site with google and the phone number is broken up into smaller parts called $num1, $num2 and $num3:
`http://www.google.com/search?num=30&hl=en&lr=&safe=off&as_qdr=all&q=%22".$num1."+".$num2."+".$num3."%22+site%3Awww.yellowpages.com.au+-site%3Awww.yellowpages.com.au%2Fsearch&btnG=Search`
There then follows the actual url capture which is done by the function `get_url_contents` which may look something like this:
`$value = get_url_contents($url);
During development, I will add the following lines immediately after get_url_contensts line, which will dump the url contents into a text file which I can then examine, copy/paste etc:
```php
$myFile = "/var/www/html/admin/modules/superfecta/bin/superfecta.txt";
$fh = fopen($myFile, 'w') or die("can't open file");
fwrite($fh, $value);
fclose($fh);
```
### Searching through the url contents

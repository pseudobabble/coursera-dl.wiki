Logging in seems to be broken but the script still works if you use the CAUTH cookie from your browser.

Just log in to the website as usual and look for the CAUTH cookie in your browser's cookie storage, and then pass its value to the script with the -ca parameter (you can leave out the -u and -p parameters)


-----------------

In the file '....\appdata\local\programs\python\python39\lib\site-packages\coursera\utils.py'
You need to comment out the line

from six.moves import html_parser

by just putting an # before it so it looks like

# from six.moves import html_parser

and add

import sys
if sys.version_info[0] >= 3:
   import html
else:
   from six.moves import html_parser
   html = html_parser.HTMLParser()

immediately below it.

Then you need to comment out any occurrence of

h = html_parser.HTMLParser()

again by putting an # in front of it, so it looks like

# h = html_parser.HTMLParser()

and put

h = html

immediately below it. I had to do it twice in the utils.py file.
this will solve the problem, it worked for me :)
***

####Example using bash:

#####Create a named pipe:

`mkfifo pipen2mal4s`

#####Start mal4s tailing the named pipe:

`tail -Ff pipen2mal4s |mal4s --load-config dissect.conf`

#####Periodically send data to the named pipe:

Open a new terminal window.

`head test.mal4s >> pipen2mal4s`

You should see the mal4s window and ten items form. 

mal4s will continue waiting for more input.

######Adds ten more items to the test display:

`head -n20 test.mal4s|tail >> pipen2mal4s`

######Delete the first ten items:

`head -n10 test.mal4s|tail|sed 's/|A|/|D|/g' >> pipen2mal4s`

######Modify the color of selected items:

`head -n10 test.mal4s|tail -n5|sed 's/|A|/|M|/g'|cut -d"|" -f1-4|sed 's/$/\|990000/' >> pipen2mal4s`

####Adding, Modifying and Deleting Displayed Items

mal4s input format has a column that indicates if the line is to be Added, Modified, or Deleted. 

Typically your lines are going to include the |A| for Add. 

If you want to change the color or other data for that item in a subsequent line, use |M| for Modify instead of the |A|.

To make items disappear from the display, repeat the same line you originally Added, substituting a |D| in place of the |A|. 


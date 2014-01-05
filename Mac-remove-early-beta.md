####UPDATE: The Formula we submitted to Homebrew was approved.  You can now remove the Tap with `brew untap zlightning/mal4s` if you were using our temporary Tap.

***
######Already have mal4s and want to re-compile latest version?

Remove your existing install, then remove the old Formula:

`brew remove --force mal4s` 

`rm  /usr/local/Library/Formula/mal4s.rb`

`brew update&&brew doctor`

Now you can follow the usual instructions for new installs which is simply:

`brew -v install --fresh mal4s`
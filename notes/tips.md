generally you should check over all of your shell functions, init-files, etc.
find anything being sourced from anywhere other than /etc/
vet and add it to /etc if acceptable/desired
then use delete previously sourced files
Then use whichever method your distribution provides
To never install the other files again
For extra points use an extraction hook and hash the file to check if theres anything new/different that you actually DO want

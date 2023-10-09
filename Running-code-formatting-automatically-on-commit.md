* Install the dotnet format tool by running the `dotnet tool install --global dotnet-format` in a terminal.
* Add a new file in `.git/hooks` called `pre-commit`, and add the following to the file 
```
#!/bin/sh
LC_ALL=C
# Select files to format
FILES=$(git diff --cached --name-only --diff-filter=ACM "*.cs" | sed 's| |\\ |g')
[ -z "$FILES" ] && exit 0

# Format all selected files
echo "$FILES" | cat | xargs | sed -e 's/ /,/g' | xargs dotnet format --include

# Add back the modified files to staging
echo "$FILES" | xargs git add

exit 0
```

![image](https://github.com/ITU-BDSA23-GROUP21/Chirp/assets/56914972/be79696e-96b7-4f0b-9e91-d92b1150c9e8)
If you get the warning above on commit, navigate to the `pre-commit` file in a terminal, and run the command `chmod +x pre-commit`


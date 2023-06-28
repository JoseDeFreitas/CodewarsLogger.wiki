## “Expected browser binary location, but unable to find binary in default location”

When you have the Firefox browser installed in an unusual directory (that is, not the default directory) or when you don't have Firefox installed, this error message will show up. If you don't have Firefox installed, do it; if it's already installed, you need to change the code of the program (by downloading it and changing it by yourself) so it can detect where is the Firefox driver. You can read [this StackOverflow answer](https://stackoverflow.com/a/65322308/13414692) for more information.

## Git-related errors

The following are errors that may arise if you try to stage, commit, and push the content of the "Katas" folder to a Git repository. As said in the [README.md](https://github.com/JoseDeFreitas/CodewarsLogger/blob/main/README.md) file, **it's discouraged to put your Codewars solutions publicly available**; however, I will keep this section for anyone who is interested.

### “Filename too long” when running `git add`

This problem happens only to Windows users. What happens is that Git on Windows has a limit of 260 characters, whereas Git by itself has a limit of 4096 characters. To fix this problem, you need to run this command: `git config --global core.longpaths true`.

Starting in Windows 10 version 1607, there are no limitations, but you need to configure your system manually to adapt to this behaviour. The way you do it is through a registry key, in the path `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem`. Change the value of the key `LongPathsEnabled` from `0` to `1`.

The source information comes from a [Stack Overflow answer](https://stackoverflow.com/a/22575737).

### “LF will be replaced with CRLF” warning

Another problem that happens on Windows machines. This warning happens because Git wants to tell you that your file will lose its unix-style LF (if `autocrlf` is set to `true`) or your windows-style CRLF (if `autocrlf` is set to `input`) after committing.

To force Git not to change the line endings, run this command: `git config --global core.autocrlf false`. The program compares the upcoming file content just pulled from Codewars with the corresponding file that is already in your working directory; however, when Git changes the line endings, it does so only in the Git history (thus in GitHub). So, the program should work as intended (detecting that a file already exists, and its content is the same) if you don't touch this configuration. Nevertheless, you can change this option to avoid any issue.

If you just want to hide the warnings (that may bother you, especially if you're adding a lot of files), run the command `git config --global core.safecrlf false` (this doesn't change the function, just hides the warnings).

For a detailed explanation, read this [Stack Overflow answer](https://stackoverflow.com/a/20653073).
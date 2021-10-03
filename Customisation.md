## Repository

You can customise the repository structure in many ways. By default, the repository will have a main `README.md` file, an `INDEX.md` file (if you decide to create one), and a folder called `Katas`, the one that will contain all the solutions to the code-challenges. The program creates one folder for every kata completed, and inside that kata a `README.md` file will be created, along with all the code files in the programming languages you completed the code.

If you want to change the main folder or the name of the index file, just go to the lines [65](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/fd801648f980757c2c29f3f8a53aa7a8f391ac47/CodewarsGitHubLogger/Program.cs#L65) and [89](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/fd801648f980757c2c29f3f8a53aa7a8f391ac47/CodewarsGitHubLogger/Program.cs#L89) (for the folder) and the line [270](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/fd801648f980757c2c29f3f8a53aa7a8f391ac47/CodewarsGitHubLogger/Program.cs#L270) (for the index file). If you want to change the structure in a deeper level, you must know how to program in C#. Do any changes you want, and **remember that I'm not responsible for the changes you made in your repository**.

The `.github` folder can be deleted, because it's not useful for you to have it (it contains issue templates and a `FUNDING.yml` file).

The folder of the program (`CodewarsGitHubLogger`) may bother you. If so, you just need to append the line `/CodewarsGitHubLogger` to the `.gitignore` file. With this, GitHub will hide this folder and only show it in your local copy of the repository. As the program is intended to run locally, there's no issue with this. If you're having problems with this, [this Stack Overflow answer](https://stackoverflow.com/a/25436481) may be useful.

Alternatively, and if you want to keep the folder of the program visible, you can create a file in the root directory called `.gitattributes`. In that file, add the following line: `CodewarsGitHubLogger/** linguist-vendored`. What this file does is simple: treats the whole `CodewarsGitHubLogger` folder as “invisible”; that is, the C# code statistics won't show up in the repository “Languages” section, but the folder will be seen by Git and showed up by GitHub.

Of course, you can change the `README.md` root file. You explain that the repository contains all the code-challenges you've completed, your social media, etc.

## Program

If you know C#, you can change any logic you want. For example, you can change the kata folder name to be the actual name of the kata, instead of the slug (the program takes care of invalid folder/file names). The line [87](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/fd801648f980757c2c29f3f8a53aa7a8f391ac47/CodewarsGitHubLogger/Program.cs#L87) is the one that defines this.

As the katas are set above classes that represent the structure of a kata, you can easily include more information, such as the score. In the [Codewars API page](https://dev.codewars.com), you can see how the [kata object](https://dev.codewars.com/#get-code-challenge) is structured.

If you don't want to pass the values as arguments, you can create an `.env` file and store the values as environment variables. Be careful with this: **ignore the file, so Git won't read it, thus GitHub will not show it**. This is important because, otherwise, your credentials will be visible in your repository. Read the “Privacy” page for more information about this.

To try new methods or the current ones, you can add lines of code to log data to the console, so you can keep track of what's happening.

The program uses the Firefox driver ([geckodriver](https://github.com/mozilla/geckodriver)), but you can use the Google Chrome drive or other one you desire. To open a connection with the server, the [Selenium](https://www.nuget.org/packages/Selenium.WebDriver) NuGet package is used. Head to the [Selenium documentation](https://www.selenium.dev/documentation/) for more information. Related to this, you may have noticed that the driver runs headless (in a background process). To see the actual behaviour (how the program goes to every URL) remove the `--headless` flag from the Firefox driver options (line [43](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/fd801648f980757c2c29f3f8a53aa7a8f391ac47/CodewarsGitHubLogger/Program.cs#L43)).
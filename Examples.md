## Use Codewars credentials instead of GitHub's

## Create all files in a different directory

The program uses relative paths, so you won't have to modify a lot of code lines. Remember that paths differ between operating systems, so look for the system you use and change the path syntax accordingly.

This example shows how to add all the files to a different folder, instead of creating them in the root where the program is. This way, you won't need to create a `.gitignore` file, as the program folder will be in another place in your machine.

Add a new field (in the `Program` class) like this:

```cs
static string NAME_OF_THE_FIELD = "YOUR_PATH";
```

For example:


```cs
static string alternativeDirectory = "C:/Users/Me/Documents/Repositories/codewars-solutions";
```

After that, just include that field in the strings that define paths (such as the path of the main folder or the path of the INDEX.md file). The program uses string interpolation, so you can do something like:

```cs
string mainFolderPath = $"{alternativeDirectory}/Katas";
```

Or use [`Path.Combine`](https://docs.microsoft.com/en-us/dotnet/api/system.io.path.combine?view=net-5.0):

```cs
string mainFolderPath = Path.Combine(alternativeDirectory, "Katas");
```
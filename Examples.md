## Use Codewars credentials instead of GitHub's

If you registered into Codewars without using the GitHub OAuth option, the program won't work because it will try to log in with the method you can't access with. You can change this behaviour easily by changing a small portion of the code, and instead of passing the GitHub username and password as arguments, you will only pass your email address and Codewars password (along with your Codewars username).

Change the `SignInToCodewars` method to make it look like this:

```cs
static void SignInToCodewars(IWebDriver driver, string email, string codewarsPassword)
{
    try
    {
        driver.Navigate().GoToUrl(@"https://www.codewars.com/users/sign_in");
    }
    catch (TimeoutException exception)
    {
        Console.WriteLine(exception);
        Environment.Exit(2);
    }

    IWebElement siginForm = driver.FindElement(By.Id("new_user"));

    driver.FindElement(By.Id("user_email")).SendKeys(email);
    driver.FindElement(By.Id("user_password")).SendKeys(codewarsPassword);
    driver.FindElements(By.TagName("button"))[1].Click();
    driver.FindElement(By.Name("commit")).Click();
}
```

You also need to change the argument values defined in the first try-catch block of the `Main` method (from [line 57](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/8310ecacc5888e35c04ec497c8413ce63c0fb774/CodewarsGitHubLogger/Program.cs#L57) to [line 62](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/8310ecacc5888e35c04ec497c8413ce63c0fb774/CodewarsGitHubLogger/Program.cs#L62)). Make that try block look like this:

```cs
try
{
    codewarsUsername = args[0];
    email = args[1];
    codewarsPassword = args[2];
}
```

Finally, in the line where the `SignInToCodewars` method is called ([line 75](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/blob/8310ecacc5888e35c04ec497c8413ce63c0fb774/CodewarsGitHubLogger/Program.cs#L75)), you must replace the arguments, so the call looks like this:

```cs
SignInToCodewars(driver, email, codewarsPassword);
```

Now, when you run the program, instead of doing it as shown in the fifth step of the [instructions](https://github.com/JoseDeFreitas/CodewarsGitHubLogger#all-in-one-method), you must do: `dotnet run -- YOUR_CODEWARS_USERNAME YOUR_EMAIL YOUR_CODEWARS_PASSWORD`.

If you have any problem, [open an issue](https://github.com/JoseDeFreitas/CodewarsGitHubLogger/issues/new/choose).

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

Or use [`Path.Combine`](https://docs.microsoft.com/en-us/dotnet/api/system.io.path.combine?view=net-5.0) (this is a good option if you don't know how your OS handles system paths, because this method is relative):

```cs
string mainFolderPath = Path.Combine(alternativeDirectory, "Katas");
```
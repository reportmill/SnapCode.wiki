SnapCode accepts launch arguments either in a browser URL or on the command line ([best with JBang](https://www.jbang.dev))
to easily open Java files and projects.

## Open any Java file or project on the web

You can easily open a Java file or project using the `open:` option with a URL or file path to the file. You can do this from a
URL in a browser or the command line with JBang. The URL can also just be a simple file path, if opening a local file.

| Launch Source | Example |
| ----          | ---- |
| Browser URL   | `https://reportmill.com/SnapCode/app#open:[URL]` |
| JBang Command | `jbang snapcode@reportmill open:[URL]` |

Here are some examples (add one of the prefixes above to run):

| Launch Action | Example |
| ----          | ---- |
| Open web file | `open:https://reportmill.com/SnapCode/Samples/Charting/Charting.jepl` |
| Open project Zip file | `open:https://reportmill.com/SnapCode/Samples/Tetris/Tetris.zip` |
| Open local file | `open:/your-file-path/SomeFile.java` |

## Open raw Java code

You can open raw Java code using the `java:` or `jepl:` prefix, but it has to be LZW encoded. The `jepl:` prefix is for code
snippets (Java REPL) that run code snippets instead of full classes. The best way to get this URL is to use the Tools -> Copy Web Link
menu item. After that, it's best to run it through a [link shortener](https://tinyurl.com).

Here is an example of Hello World:

[https://reportmill.com/SnapCode/app/#Jepl:JIeQdADgTglgdgFwDZwBQCIASBTJSD2ABAOr5RIAm6AlANxA](https://reportmill.com/SnapCode/app/#Jepl:JIeQdADgTglgdgFwDZwBQCIASBTJSD2ABAOr5RIAm6AlANxA)

<a href="https://github.com/user-attachments/assets/060c61fd-a02e-45e6-aff2-4bcf52eab7ab" align="center">
<img width="600" height="260" alt="CopyWebLink" src="https://github.com/user-attachments/assets/060c61fd-a02e-45e6-aff2-4bcf52eab7ab" />
<p>Copy URL with Tools -> Copy Web Link menu</p>
</a>

## Open GitHub project as plain Zip or full clone

You can open a GitHub project just by appending the repository URL with the `.zip` or `.git` extension. Using the zip extension
allows you to share the project without creating a whole local clone. Here is an example:

[https://reportmill.com/SnapCode/app/#open:https://github.com/reportmill/Snaptris.zip](https://reportmill.com/SnapCode/app/#open:https://github.com/reportmill/Snaptris.zip)

## Open SnapCloud project or file

If your project is saved to SnapCloud, you can shorten the URL by just using the `snapcloud` prefix and the path to the project.
This URL is easy to get from the SnapCloud page in SnapCode. Here is a link to open an Astroids demo:

```jbang snapcode@reportmill snapcloud:/com/reportmill/jeff/Asteroids```

You can also open a specific file by appending the file name after a hash ('#') char. Here is an example of opening Day3.java from
an "Advent of Code" project on SnapCloud:

[https://reportmill.com/SnapCode/app/#snapcloud:/com/reportmill/jeff/AdventOfCode#Day3.java](https://reportmill.com/SnapCode/app/#snapcloud:/com/reportmill/jeff/AdventOfCode#Day3.java)

## Coming Soon

Soon SnapCode will support additional prefixes, `github:` and `gist:` to simplify references to GitHub resources.

```jbang snapcode@reportmill github:/reportmill/Snaptris.zip```

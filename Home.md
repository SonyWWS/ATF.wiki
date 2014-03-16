<a href="Home_j"><img src="images/view_in_jp.gif"/></a>

== Introduction ==

The Authoring Tools Framework (ATF) is a collection of C#/.NET components for building game development tools on Windows. ATF has been used as the basis for sound modeling and audio bank tools, level editors, character animation blending tools, scripting language debuggers and timeline/sequence tools. See our list of adopters and screenshot gallery. For more information about ATF:

* Wiki-based documentation: [[ATF Programmer's Guide]].
* PDF documentation files: [[ATF Documentation]].
* A description of our sample projects: [[ATF Code Samples]].
* The list of key technologies and the sample apps that demonstrate them: [[ATF Technology and Sample App Matrix]].

[[images/LBP_PSP_2.png]]
The LittleBigPlanet Level Editor shown here was developed by Cambridge Studio using ATF. For other applications like this, see the [[ATF Gallery]].

== Downloading ATF ==

=== GitHub ===
ATF is an open source project on GitHub. The ATF GitHub repository contains the latest public release.

=== ZIP file ===
For Sony employees and contractors, current and past versions are available as ZIP files.

=== Package Manager ===
For Sony employees and contractors, the Package Manager is a good way to get updates, since it can update multiple components of the WWS SDK together, taking into account dependencies.

# Download the Package Manager
# Place the <code>wwspm.exe</code> file at the root of your WWS SDK folder.
# Run the following command from your WWS SDK root folder:

```
> wwspm install wws_atf
```

Or, if you are updating an existing installation:

```
> wwspm update wws_atf
```

== Directory Contents ==

The ATF release package contains the following subdirectories:

* <code>DevTools</code>: Tools to help our clients set-up, port, and manage their ATF projects.
* <code>Docs</code>: ATF Documentation including programmer and reference documentation.
* <code>Framework</code>: Reusable .NET components, written in C#, for building your applications. Clients should avoid modifying this code.
* <code>Samples</code>: Code for sample applications that demonstrate various aspects of the ATF and its features. Clients are encouraged to start with a sample app and then modify it.
* <code>Test</code>: Unit tests and Everything.sln, which is our one solution file that references all source code in an ATF distribution.
* <code>ThirdParty</code>: pre-compiled managed and unmanaged dlls that are licensed to be used by ATF.

== Building ATF ==

The ATF source is organized into a set of Visual Studio solution and project files. The main solution files are:

* <code>\Samples\Samples.sln</code>: includes all of the ATF 3 samples and framework.
* <code>\Test\Everything.sln</code>: includes ATF 3 and ATF 2 framework and samples, as well as unit tests and development tools.

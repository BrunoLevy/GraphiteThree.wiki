# Graphite installation on Windows

- Download `.zip` package [here](https://brunolevy.github.io/GraphiteThree/Releases/Windows/index.html)
- Uncompress the archive where you want
- Click on `graphite.bat` to start it

**Note 1** The first time you start Graphite, Windows will complain with a (rather frightening message)
that the binary is not signed with a trusted certificate. You can safely ignore this message and execute Graphite.

- *Why is this so ?* Signing application requires to pay a signing authority and means additional complexity in
the build system, which we did not want to do.

**Note 2** There is nothing to "install", Graphite runs from the files extracted from the `.zip` files, and does
not touch the registry or whatever else in the system. If you want an icon on the desktop, you may create a shortcut to
`graphite.bat` or to `GraphiteThree/bin/win64/graphite.exe`.
##osi.cmdLine

The full program command line string, untouched. Same as calling GetCommandLine() under Windows, but on the other systems, it is not that easy to get, therefore this was placed in osinteraction.

##osi.argc and **osi.argv

Basically cloning the `main(int argc, char **argv)` parameters. Under windows, the main function transforms into `WinMain(blabla wayDifferentParameters)`, therefore, your program can't rely on the `main(argc, **argv)` parameters. Using the `osi.argc` and `**osi.argv`, ensures that your program will work the same way on all systems.
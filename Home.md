# Detailed installation instructions

## Finding your Command Line application

**This page is for those having trouble installing `streamrip` using the instructions on the main page**

To begin, you'll need to get familiar with the command line. The command line is an application that allows you to send commands directly to the operating system without a Graphical User Interface, that is, any application that has elements beside text. To begin, find the Command Line application for your Operating System.

On **macOS** press ⌘-space to activate spotlight, and type in `Terminal`. Select the app with a black icon containing `>_`.

On **Windows**, use the type `cmd` into the Start Menu and open the Command Prompt.

You should see an application that only contains text pop up. It may look intimidating at first, but it will get much easier as you get more familiar with it. 

## Installing Python and adding it to your `PATH`

To start using streamrip, you need to install `Python` which is an *interpreter*. This essentially takes the source code of streamrip and translates it into instructions that your computer can process. It is necessary to run the `rip` program. You can find copies copies of Python [here](https://www.python.org/downloads/) that you can download. **You must download a version greater than or equal to `3.8`.**

After you have downloaded the file, opened it, and followed the on-screen instructions, verify that Python has been properly installed by typing the following in your Command Line, and pressing enter:

```bash
python3 --version
```
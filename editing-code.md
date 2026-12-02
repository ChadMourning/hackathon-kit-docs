# Getting your code onto the Pi

Your code runs **on the Pi**, because that is where the sensors are physically
attached and where the libraries are installed. So the question is only how
your editing gets there.

**There is nothing to compile, and nothing to cross-compile.** It is all
Python: you edit a text file, you run it, it runs. The Pi is an ARM machine and
your laptop probably is not, but that only matters to compiled programs, and
you are not writing one. The ARM-specific libraries are already installed on
the image.

Pick one of these four and stick to it for the day.

## 1. Just use the editor on the Pi

Zero setup. Nothing to install, nothing to sync, nothing that can be out of
step. Type into the same terminal you logged in with:

```bash
nano my_project.py        # Ctrl-O saves, Ctrl-X exits
python3 my_project.py
```

This is what most teams end up doing, and for a few hours it is genuinely
fine. If you have never used `nano`, the commands are printed along the bottom
of the screen.

**Start here.** You can always move to one of the others later, and you will
have lost nothing.

## 2. Drive the Pi from VS Code on your laptop

The best experience if you want your own editor, and worth ten minutes to set
up if you expect to write more than a page of code.

**What it actually does**, because the name "Remote-SSH" undersells it: VS Code
installs a small helper program onto the Pi over your SSH connection, then runs
*its own editor interface on your laptop* against *files on the Pi*. The file
tree in the sidebar is the Pi's. The built-in terminal is a terminal on the Pi.
Save, and the file is written on the Pi -- there is no copying step and no
second copy to drift out of date. It feels exactly like editing locally, and
nothing is actually local.

To set it up: install the **Remote - SSH** extension, press `F1`, choose
*Remote-SSH: Connect to Host*, and enter `hack@` and the address from your
kit's screen. Then *File > Open Folder* and pick `hackathon-kit`.

Two things to know before you commit to it:

- **The first connection downloads about 50 MB onto the Pi**, so it needs
  working internet on the kit and a minute or two of patience. It is cached
  afterwards.
- **Your Pi has 1 GB of memory.** That is enough for editing project files and
  not much more. If things get slow, close extra editor windows and the
  extensions you are not using.

If the first connection fails or hangs, do not spend the hackathon on it. Go
back to option 1 and build something.

## 3. Edit on your laptop, copy with `scp`

For an editor you like that cannot work over SSH. You edit locally and push
each time you want to run.

```powershell
scp my_project.py hack@10.235.18.25:~/hackathon-kit/
```

There is a two-line helper that copies a whole folder:

```powershell
.\tools\push.ps1 -Target hack@10.235.18.25
```

`scp` is built into Windows 10 and 11, macOS and Linux -- nothing to install.

**The trap in this one is the one to watch:** there are now two copies of your
code, and the Pi runs the one you remembered to copy. Every team that loses an
hour to "but I fixed that" lost it here. Push before you run, every time.

## 4. Use git, if your team already does

The Pi can reach GitHub, so the repository works as the path between you:
push from your laptop, pull on the Pi.

```bash
# on the Pi
git pull
python3 my_project.py
```

This is a good choice if your team already works this way and wants the history.
It is a poor choice if you are learning git today -- a commit, a push and a pull
between every test run is slow at hackathon pace, and the day is short.

## Which to pick

| You want | Use |
| --- | --- |
| To start writing code in the next minute | 1, `nano` |
| Your own editor, properly | 2, VS Code Remote-SSH |
| Your own editor, with no server install | 3, `scp` |
| History, and your team already uses git | 4, git |

## The rule that applies to all of them

**One copy of the truth.** Whichever you choose, know which copy of the file is
the one that runs, and do not edit the other one. Mixing options 1 and 3 in the
same afternoon -- editing on the Pi with `nano`, then copying an older laptop
copy over the top of it -- is the single easiest way to lose work in this setup.

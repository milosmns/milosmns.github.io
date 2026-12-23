---
layout: post
title: Ubuntu · Running Shell files (.sh)
description: Make a .sh file executable and run it from Ubuntu's Terminal, with guidance for paths, permissions, sudo, and common execution errors.
date: 2015-07-28 15:00:00 +0100
image: '/images/posts/ubuntu.jpg'
tags: [linux, ubuntu, terminal, how-to]
featured: false
---

_Note: This was tested on 12.04, but should work for later versions as well._

Open the Terminal and make sure you know your script's name and location. Let's assume the file is `filename.sh` and it's in your current directory.

Remember, you can change the directory using the `cd` command. `cd myfolder` would get you into the `myfolder` directory.  
You can check your current directory using the `pwd` command, and list all files inside it using the `ls` command.

Your shell script may not have execute permissions yet. Making it executable is safe even if it already is:

```bash
chmod +x filename.sh
```

Or, if you need administrator privileges to change its permissions, prefix the command with `sudo`:

```bash
sudo chmod +x filename.sh
```

Now the script can be run from the file manager or the Terminal. To run it from the Terminal, use:

```bash
sh filename.sh
```

Or run it directly using the current-directory prefix (`./`), which respects the script's `#!/...` shebang line:

```bash
./filename.sh
```

If the script fails due to missing permissions, run it again with `sudo` in front.

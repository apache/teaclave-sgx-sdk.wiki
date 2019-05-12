This is my personal setup and contains some IP/path/usernames. Please tweak them in your environment.

![Finally](https://dingelish.com/vscode-dev.png)

# Solution overview
1. Use Visual Code Insider and the [Remote - SSH](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh) plugin to establish a vscode-ssh session.
2. Tweak a project with a new `Cargo.toml` workspace and all `Makefile`s. This enables `rls`.
3. Tweak the build options for compiling in debug mode.
4. Use [Native Debug](https://marketplace.visualstudio.com/items?itemName=webfreak.debug) plugin for graphic debugging.

# Prerequisites

* Visual Code Insider installed on your machine. OS is flexible.
* Remote Linux supports Intel SGX, with SSH service started.
* Remote Linux **could** be the same machine. Just ignore the `vscode-ssh` plugin mentioned in this wiki page and you'll be fine.

My personal setup is:
* Macbook. MacOS 10.14.4 + VSCode Insider.
* Remote desktop PC running Ubuntu Linux 18.04. Intel SGX v2.5.

# Known bugs
* `sgx-gdb` throws Python exception on `gdb` > 7.12 on every ocall. As of 05-12-2019, `sgx-gdb` cannot support gdb 8.


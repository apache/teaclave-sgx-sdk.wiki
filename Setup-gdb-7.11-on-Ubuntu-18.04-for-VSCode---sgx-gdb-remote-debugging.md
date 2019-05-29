This instruction is provided by @akoskinas. Thanks!

A short description of the process needed in order to use GDB to remotely debug a Rust SGX enclave with sgx gdb in Ubuntu 18.04:

1. Make sure that the package libsgx-enclave-common-dbgsym_${version}-${revision}_amd64.ddeb is installed, as described here: https://github.com/intel/linux-sgx#build-the-intelr-sgx-psw-installer . The  package can also be found here: https://download.01.org/intel-sgx/linux-2.5/ubuntu18.04-server/ 

2. Make sure to set up the needed environment variables before compiling your code. To do so, run:
```
  $ source ${sgx-sdk-install-path}/environment  
```
3. As documented here : https://github.com/baidu/rust-sgx-sdk/wiki/Debugging-a-local-Rust-SGX-enclave-in-docker-with-sgx-gdb#before-start , an older version of GDB debugger has to be utilized for debugging.  The steps to use gdb-7.11.1 are 

- get the source code of version 7.11.1 :
```
wget "http://ftp.gnu.org/gnu/gdb/gdb-7.11.1.tar.gz" 
```

- extract
```
tar -xvzf gdb-7.11.1.tar.gz 
```

- configure the build: because python scripts will be given as input to the GDB, a python interpreter has to be configured at this step. To do so the option "with-python" shall be used, followed by the path to the desired python version
```

cd gdb-7.11.1
./configure --with-python=/usr/bin/python3
```

- build: in order for building to complete the following changes are required to solve a type conflict - building takes ~3mins :

In file: ~/gdb-7.11.1/gdb/amd64-linux-nat.c:248 --> delete word "const"
in file: ~/gdb-7.11.1/gdb/gdbserver/linux-x86-low.c:239:1 --> delete word "const"
```
make
```

- Two options are available to complete installation:

If GDB 7.11.1 is desired to be located in /usr/bin/gdb then execute:

```
sudo make install
```
If GDB 7.11.1 is desired to be located in a different location, two symbolic links are needed, which can be created with the following commands:
```

 ln -s /usr/local/bin/gdb ~/gdb-7.11.1/gdb/gdb
 ln -s /usr/share/gdb/python ~/gdb-7.11.1/gdb/data-directory/python
```
4. Up until now, local debugging should be successful. The final step is to use VS Code, by following the steps described here: https://github.com/baidu/rust-sgx-sdk/wiki/Use-VSCode---rls---rust-analysis---sgx-gdb-for-graphic-developing-(not-in-docker) 
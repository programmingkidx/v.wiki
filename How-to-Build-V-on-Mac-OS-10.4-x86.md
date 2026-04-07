<u>Install clang 3.8</u>
- V requires a C compiler that supports the C11 standard. Mac OS 10.4's default compiler gcc 4.0 does not support this standard so it can not be used.
- [Clang 3.8 installer download](https://www.mediafire.com/file/hydj03sfm98y6bp/clang-3.8_x86.dmg/file)
- Notes: path to this compiler will be: /opt/local/bin/clang-mp-3.8


<u>Install git</u>
- When building V the build system will try to download additional software. It will use git to download this software.
- [Git 2.26 installer download](https://www.mediafire.com/file/rfjfmovgbt2uolh/git-2.26.2_Mac_OS_10.4_x86.dmg/file)
- Notes: path to git will be: /opt/local/bin/git


<u>Set PATH variable</u>
- Run this command to open the file: open ~/.bash\_profile
- Add /opt/local/bin to your PATH variable by adding this line "PATH=/opt/local/bin:$PATH" to your ~/.bash\_profile file.
- Restart your terminal to use the new value.


<u>Build libgc</u>
- This is the garbage collector software.
- Note: these directions are based on commit 946696b9b16580fcece3bc4d640f35afc139426d.
- Directions:
1) Pick a folder to store the source code.
2) Run command: git clone [https://github.com/ivmai/bdwgc](https://github.com/ivmai/bdwgc)
3) Run command: cd bdwgc
4) Run command: git clone [https://github.com/bdwgc/libatomic\_ops](https://github.com/bdwgc/libatomic_ops)
5) Run command: ./autogen.sh
6) Run command: CC=clang-mp-3.8 CXX=clang++-mp-3.8 ./configure --disable-shared --enable-atic && make
7) Run command: mv .libs/libgc.a ./libgc.a<br>Note: This will place the libgc.a file in the bdwgc folder.

 
<u>Download the v source code</u>
- Choose a folder to store the v git repo and cd to it.
- Run command: git clone --depth=1 [https://github.com/vlang/v](https://github.com/vlang/v)
- Note: these directions are based on commit 0c3183c55b39534f9bb0d2f796bb575d39c9d229.


<u>Build v</u>
1) cd to the v folder if not already there.
2) Apply these patches:<br>
Run command: patch -p1 \<
[Add-Macports-legacy-software-options-to-builder-v2.patch](https://github.com/user-attachments/files/26555055/Add-Macports-legacy-software-options-to-builder-v2.patch)<br>
Run command: patch -p1 \< [Simplify-linking-with-libgc.patch](https://github.com/user-attachments/files/26555052/Simplify-linking-with-libgc.patch)<br>


3) Run command: `CC=clang-mp-3.8 LEGACYREPO=https://github.com/programmingkidx/macports-legacy-support make -j`
<br>Ignore the error message about missing the file libgc.a or a message mentioning gcc-4.0.1.
4) Copy the file bdwgc/libgc.a to the folder v/thirdparty/tcc/lib/.


<u>Run v</u>
1) Run command: `export VFLAGS="-cc clang-mp-3.8"`
<br>– Note: this sets the environmental variable VFLAGS to have v use clang-mp-3.8
<br>- It is suggested that this line be added to the .bash_profile file in your home folder.
2) Run command: `./v`
<br>- You should see this if v is running correctly:
<img width="503" height="364" alt="v_in_terminal" src="https://github.com/user-attachments/assets/53328488-ad6e-4316-b22d-bb2f988bfa5c" />



Issues

- If you see this error message:

`================== C compilation error (from cc): ==============`
` ` 
`cc: i686-apple-darwin8-gcc-4.0.1: @/private/tmp/v\_501/program.01KN4GQ2DXRMN596X1AEB49S7T.tmp.c.rsp: No such file or directory`
`cc: i686-apple-darwin8-gcc-4.0.1: no input files`


This means v is trying to use /usr/bin/cc. Since this points to a version of gcc that does not support C11, it can't be used.<br>
The fix for this issue is to use the VFLAGS environmental variable to use clang-mp-3.8.<br> 
Exit v. Then run this command: `export VFLAGS="-cc clang-mp-3.8"` <br>
Then start v again. The error should be gone one.<br>


Last updated: 4-5-2026

```sh
3kjS@htb[/htb]$ nano notes.txt
```
#### Nano Editor

![](Screenshot%202026-10-08%20at%2009.08.50.png)

![](Screenshot%202026-10-08%20at%2009.09.01.png)

To jump to the next match with the cursor, we press `[CTRL + W]` again and confirm with `[ENTER]` without any additional information.

![](Screenshot%202026-10-08%20at%2009.09.12.png)

Now we can save the file by pressing `[CTRL + O]` and confirm the file name with `[ENTER]`.

![](Screenshot%202026-10-08%20at%2009.09.23.png)

After we have saved the file, we can leave the editor with `[CTRL + X]`.
#### Back on the Shell

```sh
3kjS@htb[/htb]$ cat notes.txt

Here we can type everything we want and make our notes.
```
## VIM
#### Vim

```sh
3kjS@htb[/htb]$ vim
```

|**Mode**|**Description**|
|---|---|
|`Normal`|In normal mode, all inputs are considered as editor commands. So there is no insertion of the entered characters into the editor buffer, as is the case with most other editors. After starting the editor, we are usually in the normal mode.|
|`Insert`|With a few exceptions, all entered characters are inserted into the buffer.|
|`Visual`|The visual mode is used to mark a contiguous part of the text, which will be visually highlighted. By positioning the cursor, we change the selected area. The highlighted area can then be edited in various ways, such as deleting, copying, or replacing it.|
|`Command`|It allows us to enter single-line commands at the bottom of the editor. This can be used for sorting, replacing text sections, or deleting them, for example.|
|`Replace`|In replace mode, the newly entered text will overwrite existing text characters unless there are no more old characters at the current cursor position. Then the newly entered text will be added.|
|`Ex`|Emulates the behavior of the text editor [Ex](https://man7.org/linux/man-pages/man1/ex.1p.html), one of the predecessors of `Vim`. Provides a mode where we can execute multiple commands sequentially without returning to Normal mode after each command.|
When we have the Vim editor open, we can go into command mode by typing "`:`" and then typing "`q`" to close Vim.

![](Screenshot%202026-10-08%20at%2009.12.46.png)
#### VimTutor

```sh
3kjS@htb[/htb]$ vimtutor
```

![](Screenshot%202026-10-08%20at%2009.13.10.png)
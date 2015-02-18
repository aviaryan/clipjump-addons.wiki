Using Copy2Channel Plugin , you can bypass the current active channel and copy the contents to any other predefined channel. 

```
[copy_to_3]
bind = Ctrl+Shift+C
run = API.runPlugin( copy2channel.ahk, 3, 0 )
```
Here the second param 3 in API.runPlugin() is the channel number (it can be name) to copy to.
The third param 0 is for copy, change it to 1 for cut.

[Download](https://github.com/aviaryan/clipjump-addons/blob/master/plugins/others/copy2channel.ahk)
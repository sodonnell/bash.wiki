I recently re-installed Ubuntu on my ASUS Desktop at home, and immediately installed the i3 window manager. The i3 WM doesn't exactly provide a simple menu and gui option like the default Ubuntu WM, but that is kind of the point of using it.

After configuring i3 on a single display, I then connected and configured my 2nd (dual) display monitor. 

However, the position was wrong, as it required me to move my mouse all the way to the right, in order to get to the left display. I decided to fix this from the command-line. Here's how...

## List of Video Graphics Adapters 

_This command is here for no related reason other than to show me which video card I currently have on this machine._

```
$ lspci | grep -i vga
01:00.0 VGA compatible controller: NVIDIA Corporation GM204 [GeForce GTX 970] (rev a1)
```

## List of connected displays

First, I needed to determine the identifier of the display ports that I have my monitor(s) connected to.

```
$ xrandr | grep connected
DVI-I-1 disconnected primary (normal left inverted right x axis y axis)
DP-1 disconnected (normal left inverted right x axis y axis)
DP-2 disconnected (normal left inverted right x axis y axis)
DP-3 connected 1920x1080+0+0 (normal left inverted right x axis y axis) 527mm x 296mm
HDMI-1 connected 1920x1080+1920+0 (normal left inverted right x axis y axis) 527mm x 296mm
```

As you can see, I currently have (1) monitor connected via HDMI, and (1) monitor connected via DisplayPort, to my NVidia GeForce GTX 970 video adapter.

* DP-3 is the monitor on my right.
* HDMI-1  is the monitor on my left.
* By default, xrandr positioned them exactly the opposite of their physical positioning.

## Switch Display Position from left to right.

```
$ xrandr --output DP-3 --right-of HDMI-1
```

## Switch Display Position from right to left.
```
$ xrandr --output HDMI-1 --left-of DP-3
```
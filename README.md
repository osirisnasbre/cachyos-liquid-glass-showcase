[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for CachyOS

I customized a KDE Plasma 6.8 desktop on Wayland around two everyday tasks. I wanted to inspect a sudden change in system performance while the relevant data was still on screen, and adjust the desktop without opening a collection of settings windows.

## Reading a spike after it happens

Each of the three desktop widgets keeps the last minute of activity. Hover over a graph to inspect a reading, click to pin it and press **Escape** to return to live data. While a sample is pinned, the average and peak use the visible history up to that point.

| Widget | What to look for |
| --- | --- |
| Performance | Compare CPU, GPU and RAM on the same 0–100% scale. |
| Disks | Match a volume to its physical device and distinguish reads from writes by line style. |
| System | Check network throughput, gateway latency and packet loss alongside separate CPU and memory rankings. |

For example, after copying a large folder, pin the busiest part of the disk graph. The solid line shows reads and the dashed line shows writes. Keeping the two distinguishable by shape leaves color available for resource pressure. Percentage indicators move from blue through yellow and orange to red above 90%.

The widgets resize with their containers. A shader refracts the active wallpaper and softens bright patches behind numbers and fine graph lines. Python collects measurements and QML presents them. Power readings cover the components with available sensors, so their sum can differ from the power drawn at the wall.

## Controls and applications

The top panel groups the launcher, tray, clock and notifications. In the Control Center, I can rearrange the controls, set brightness per monitor, manage MPRIS playback and start a screenshot or recording through Spectacle. The controls and monitors have separate installers, so either can be used independently.

Dolphin extends the palette to folders and storage indicators. Konsole uses a translucent terminal profile. Kvantum provides application styling and KWin handles window effects.

The Control Center also includes a shortcut to [Standby Clock](https://github.com/osirisnasbre/standby-clock-showcase), which is installed separately.

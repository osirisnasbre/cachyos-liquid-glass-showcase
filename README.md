[Portfolio](https://github.com/osirisnasbre)  /  [Themes](https://github.com/users/osirisnasbre/projects/6)

# Liquid Glass for CachyOS

I built this workspace for CachyOS with KDE Plasma 6.8 on Wayland. It brings together a transparent top panel, a dock, a configurable Control Center and three desktop monitors. The design extends into Dolphin, Konsole and the window decorations, with a common palette for surfaces that need to look related without obscuring the work inside them.

Two everyday questions guided the project. When a computer briefly slows down, can I still see what was happening after it recovers? When I need to change the brightness of one display or start a recording, how much of the task in front of me do I have to put aside?

<table>
<tr>
<td width="33%" valign="top"><strong>Environment</strong><br>CachyOS and Plasma 6</td>
<td width="33%" valign="top"><strong>Focus</strong><br>Desktop customization</td>
<td width="33%" valign="top"><strong>Highlight</strong><br>System monitors</td>
</tr>
</table>

<details>
<summary><strong>Contents</strong></summary>

1. [Implementation](#implementation)
1. [Panel and calendar](#panel-and-calendar)
1. [Reading a spike after it happens](#reading-a-spike-after-it-happens)
1. [Three ways to investigate a slow desktop](#three-ways-to-investigate-a-slow-desktop)
1. [How a volume gets its drive label](#how-a-volume-gets-its-drive-label)
1. [Making the wallpaper work behind data](#making-the-wallpaper-work-behind-data)
1. [Working from the top panel](#working-from-the-top-panel)
1. [Application styling and scope](#application-styling-and-scope)

</details>

## Implementation

| Technology | Role |
| --- | --- |
| QML | Draws Plasma controls and monitor graphs. |
| JavaScript | Places tiles on the Control Center grid. |
| Python | Collects system and disk metrics. |
| GLSL | Shades glass surfaces. |
| Bash | Installs desktop components. |

## Panel and calendar

<p align="center">
  <img src="assets/previews/panel.png" alt="Plasma tray icons, weekday and clock on the translucent top panel"><br>
  <img src="assets/previews/calendario.png" alt="December calendar with a highlighted day, month controls and translucent rounded edges">
</p>

The panel keeps the weekday and time in a single line. Opening the calendar gives the dates a darker surface so the wallpaper stays visible without obscuring the numbers.

## Reading a spike after it happens

The three monitors keep the most recent minute of activity. That is enough history to look back at a short disturbance without opening a separate monitoring application in advance. The graphs share an interaction model. Hover over a line to inspect the reading at a particular time, click to pin the selection and use **Escape** or the return-to-live control when finished.

Pinning changes the meaning of the summary. Imagine a large file copy that begins halfway across the visible disk graph. If I select a point just before the copy, I want the average to describe the quieter period leading up to that moment. Including the later burst would make the earlier workload appear heavier than it was. The average and peak therefore use the visible samples up to the selected point.

A dash marks an unavailable reading. This matters on machines with different graphics drivers and storage devices. A fan speed of zero and a fan speed the driver cannot report lead to different conclusions.

| Monitor | First question to ask | Where to look next |
| --- | --- | --- |
| Performance | Which resource is busiest? | Logical CPUs, graphics memory and swap |
| Disks | Which device is transferring data? | Read and write rates, volume mapping and device health |
| System | What else changed at the same time? | Process rankings, network conditions and resource pressure |

### Performance

![Performance widget showing CPU threads, GPU load and memory use over the same minute](assets/previews/performance.png)

CPU, GPU and RAM share a scale from zero to one hundred percent. A graph with its own automatic range can make a small fluctuation fill an entire panel. Here the height of the line stays comparable as the workload changes. The lower section adds the detail needed to investigate a reading, including individual logical CPUs, frequencies, temperatures, graphics memory use and the composition of system memory.

The percentage colors follow a common progression across the desktop monitors. Blue covers readings through 70 percent. The display moves to yellow above 70, orange above 80 and red above 90. I use the colors to find a reading worth inspecting. A nearly full disk and a GPU running at high utilization can share a color while calling for very different decisions.

### Disks

A file manager usually starts with the mounted volume. When investigating a transfer, I also want to know which physical device carries that volume. The disk monitor places the two views together. It shows occupied and free space and separates the device's reads and writes using a solid line for reads and a dashed line for writes.

Consider copying a directory between two volumes. The names of the volumes alone can suggest that two drives are involved. The mapping lets me check whether both volumes actually share one device. I can pin the transfer, compare the read and write curves and examine the current or selected rate alongside its average and peak.

Where the device exposes them, temperature, SMART health, wear and operating hours add longer-term context. Those figures answer different questions from the transfer graph. A busy minute gives little information about how much wear a device has accumulated.

### System

The System widget puts network throughput beside gateway latency, packet loss and separate rankings for CPU and memory use. Each ranking shows six processes belonging to the user. Hovering over a shortened entry reveals its full name and process ID, which helps distinguish several instances of the same application.

Linux Pressure Stall Information adds a useful distinction between work and waiting. A CPU pressure reading of three percent means that, over the smoothed ten-second interval, at least one task spent that share of time waiting for CPU availability. The total CPU utilization figure lives in Performance. Comparing them helps explain how a workload can feel uneven even when the overall utilization graph looks modest.

The energy section reports CPU and GPU power in watts, with averages and peaks where the hardware provides them. It can also show a power profile and battery information. Adding component readings leaves out equipment and conversion losses outside those sensors, so I keep that number separate from an estimate of total wall power.

## Three ways to investigate a slow desktop

### When the total hides one busy thread

Imagine an application taking several seconds to prepare a preview. On a machine with eight logical CPUs, a single thread using one logical CPU continuously can account for roughly one eighth of the total processing capacity shown on a simple utilization graph. At that scale it can be hard to see why the application feels busy. Looking at the individual CPU readings gives the workload a different shape.

I would first locate the delay in the minute of history and compare the nearby CPU, GPU and memory curves. Then I would repeat the action with the logical CPUs visible and look for one or two much busier entries. A thread can move between CPUs, so the interesting clue is the concentration of work during the delay. The identity of the busiest logical CPU can change between observations.

The System widget gives me another way to narrow the search. A process can sit high in the memory ranking through the whole session and barely appear among the leading CPU users during the delay. Comparing the two lists keeps a familiar application with a large memory footprint from attracting attention by default. If several entries have the same short name, the full name and process ID help me decide which one to investigate further.

Pressure adds a time dimension. A sustained CPU load with very little pressure suggests a different follow-up from an uneven workload where tasks frequently wait to run. The pressure value already summarizes a short period, so I would expect it to respond differently from a single utilization sample. The graphs establish when to look. A profiler would still be needed to establish which operation inside the application caused the delay.

### When a copy finishes in bursts

Suppose a transfer runs quickly for a few seconds, pauses and then resumes. I can select a point near the end of the first burst to compare its peak with the average so far. Moving the selection past the quiet interval includes the pause in the average. If no later sample exceeds the first peak, the peak stays put while the average falls. Those two observations say more about the experience of the transfer than a single maximum speed.

For a deliberately simple example, take four equally spaced write samples of 20, 20, 100 and 0 megabytes per second. At the second sample the average and peak both read 20. At the third the average rises to about 46.7 and the peak reaches 100. At the fourth the average drops to 35 and the peak remains 100. The final zero describes the moment I selected. It says little about the amount of activity immediately before it.

The disk graph measures activity at a device. The file manager can describe progress at a different point in the transfer. Data can spend time in memory before the system writes it out, and another application can use the same disk during the copy. I treat a difference between the file manager and the graph as a reason to look at the device mapping and the timing of the writes. Assigning every byte on the graph to the visible copy would overstate what the widget knows.

### When a download stalls

The network section combines traffic rate with a check of the route to the local gateway. Imagine the traffic line dropping while the gateway still responds promptly and packet loss stays low. The local check has covered only the stretch between this machine and the gateway. A remote server, the wider connection or an application waiting for storage can still explain the pause.

I would look at the disk graph during the same interval. A download that alternates between network transfers and unpacking files can produce alternating bursts of network traffic, CPU activity and writes. Seeing that pattern gives me a concrete next step. I can repeat the download with the application's own progress view visible and compare its reported stages with the three graphs.

A rise in gateway latency alongside packet loss leads to a different question. I would check whether other devices on the same network see a similar change and whether the desktop was busy enough to delay local work. The link to the gateway is useful precisely because its scope is small. It gives me a nearby reference point even when the remote service changes.

## How a volume gets its drive label

The disk widget starts from mounted filesystems. The collector reads the mount information the current process can see, identifies local device sources and leaves out the dedicated boot and EFI mount points. It resolves device aliases before deciding which entries represent the same source. This matters on a desktop where the same storage can appear under several paths.

For a source with several candidates, the root mount takes priority. The collector also considers whether an entry represents the root of its filesystem and how long the mount path is. These rules give the display a consistent representative when a system exposes several views of the same storage. They explain why a file manager can show more places than the widget lists as volumes.

### Following partitions and stacked devices

A simple partition leads back to its parent drive. Other block devices can sit on top of several lower devices. The collector follows those relationships through the kernel's device information, keeping track of the nodes it has already visited. Reaching the same physical drive through two paths therefore produces one entry for that drive.

Btrfs adds another case. A mounted filesystem can have several member devices even when the source shown for the mount names just one of them. The collector checks the membership information under the Btrfs filesystem tree and follows the matching set of devices. Where several drives contribute, their model names can appear together. If the collector cannot resolve a physical model, the device name or original source still gives the volume a usable identity.

### Why the free-space numbers can look surprising

The collector distinguishes blocks that are free on the filesystem from blocks available to the current user. It calculates used space from the total block count and the free block count. For available space it uses the count the filesystem reports as available to an ordinary user. The occupancy percentage compares used space with the sum of used and available space.

Consider a hypothetical volume with 100 units of capacity, 20 units free and only 15 of those available to the user. The calculation gives 80 units used and 15 available. Dividing 80 by 95 produces about 84.2 percent. A calculation based on total capacity alone would give 80 percent. The difference matters when planning a copy that has to fit in the space the current account can actually use.

## Making the wallpaper work behind data

A background that looks good behind a large clock can make a thin graph almost disappear. The glass shader refracts the active wallpaper and softens particularly bright regions behind the widgets. Thin dividers separate readings without covering the whole surface with opaque panels. Python collects the measurements, while QML arranges the readings and handles interaction as each widget changes size.

The launcher uses a related treatment. A dark layer at 16 percent opacity sits behind the search field, names and icons. The goal is to keep the text readable even when the launcher opens over a bright region of the desktop.

### Different glass for the desktop and the dock

An idle desktop gives a monitor a relatively stable background. A dock can have a file manager, a browser or a changing image behind it. Sampling only the wallpaper in the latter case would show a piece of the desktop through an application that ought to cover it. The bottom dock uses its KWin integration to refract the background actually present behind the panel.

The dock combines a dark layer at 20 percent opacity with zero blur in its own effect. Refraction changes where parts of the background appear, while the dark layer adjusts how strongly they compete with the icons. Keeping those controls separate lets the dock retain detail from the window underneath and still give a light icon a readable edge. The launcher uses a lighter treatment because it has a different balance of text, icons and empty space.

The Control Center also needs to know what lies behind it when it opens over a window. Its integration uses window and desktop surfaces supplied by KWin through PipeWire. The processing happens locally while the popup is open. This is a separate job from recording a screen through Spectacle. A user can open the controls simply to change the brightness and still see the current desktop reflected in the material.

A useful visual check is to place a window half over a bright wallpaper and open the controls across the boundary. The change in background should make sense on both sides. I would then move the window away and check a thin divider, a control label and the edge of the popup. Each reveals a different failure, from losing contrast on a light patch to displaying an outdated view of what sits underneath.

## Working from the top panel

The transparent panel collects the launcher, system tray, clock and notifications. A small area at the right edge reveals the desktop, which gives me quick access to the monitors. The clock opens an expanded calendar. I can select or type a year directly rather than stepping through one month at a time.

The Control Center has separate controls for rearranging its contents and adjusting the size and placement of the panel itself. I can keep per-monitor brightness and MPRIS playback near the top, check Bluetooth and network information, or start a screenshot or recording through Spectacle. A timer, stopwatch and unit converter handle smaller tasks. The converter expands directly under its control so the selected quantity and units stay together.

The shortcut for [Standby Clock](https://github.com/osirisnasbre/standby-clock-showcase) opens a separate project. Its multi-monitor display and idle service have their own installation and lifecycle.

### Setting up for a recording

For a recording session, I want the controls for capture, brightness and media close together. In the editing view, **Organizar** lets me drag the controls into that order and **Concluir** confirms the arrangement. **Ajustar** changes the position and dimensions of the whole panel. I can move a frequently used action closer to the pointer without changing the width of the panel, or widen the panel while preserving the order I already know.

Before capturing a desktop, I can choose the brightness of each monitor, pause a playing track through the media control and use the notification bell to reach Do Not Disturb. Spectacle provides capture and recording. The tray still has its own arrow for hidden icons, so moving a control into the popup leaves the tray available for applications that need it.

The timer separates configuration from the action I repeat. Clicking its title opens or closes the settings. Clicking its icon starts or pauses the countdown. Once the duration is set, I can reuse the same control without opening a form every time. The same attention to placement shows up in the converter. Opening it keeps the units near the control that selected the task, which helps when switching back and forth between quantities.

### Looking up a date while working

The top clock uses Portuguese text and a twelve-hour display with AM and PM. Both the compact calendar and the clock lead to the expanded calendar. When I need to check a date several years away, I can select the year and type it directly. Looking up the weekday of an old document then takes roughly the same interaction as checking a date next month.

The panel also has shortcuts to KCalc and the Flatpak edition of GNOME Clocks. These are useful boundaries for the project. A quick conversion fits inside the Control Center, while a calculation that needs a dedicated application can move into its own window. The shortcuts depend on the corresponding applications being present in the session.

## Application styling and scope

Dolphin uses the shared colors for folder artwork, the status bar and capacity indicators. Konsole combines transparency with a JetBrains Mono profile and fish. Kvantum styles application surfaces, Aurorae provides window decorations and KWin handles blur. The shared base uses neutral gray at low opacity so the wallpaper can change without forcing every application into the same strong tint.

### Icons across the shell and file manager

The icon collection includes 97 application images at 512 by 512 pixels and 61 vector folder icons. An application launcher and a folder inside Dolphin face different sizing demands. A large application image can supply several launcher sizes, while the vector folders keep their outlines as the file manager changes its zoom level. The collection also covers AppImages, executable files and the Equibop tray icons.

The installer maps local launchers and supplies resources for the user's WhiteSur-dark, WhiteSur and hicolor themes. When an icon looks different in the launcher and on the desktop, I would check which icon name each entry requests and which theme supplies it. A tray icon deserves a separate check because the application can use different artwork there. Looking at those locations together catches inconsistencies that a gallery of the source images cannot show.

### Choosing which parts to install

A small installation can begin with just one desktop monitor. Someone interested in the storage mapping can add Disks on its own and leave the existing panel and application themes in place. The monitor package includes the compiled shader. Once the widget is on the desktop, resizing it and inspecting a recent transfer gives a useful first check of both the visual layer and the collector.

The shell and application themes can also be selected independently. For example, changing the file manager and terminal together gives a good view of the shared neutral palette while leaving the panel layout alone. Adding the Control Center later introduces the separate KWin integration. I would check its placement next to the tray and open it over a window before changing the desktop artwork. That sequence makes it easier to tell which component is responsible if a surface fails to appear.

The controls and monitors have separate installers. The shell changes deserve extra care because installation can replace local Plasma customizations. The project also includes landscape, portrait and lock-screen artwork. I previewed the login presentation in a nested Wayland environment without connecting it to authentication. That check covers the appearance of the greeter, leaving the actual login path outside the scope of the preview.

# Frequently Asked Questions

### How is this mod different from [TWP](https://github.com/Nazfib/TransferWindowPlanner)/[TWP2](https://github.com/Nazfib/TransferWindowPlanner2)?

There is no overlap between TIP and TWP/TWP2, and I recommend that both TIP and TWP2 are installed, as together they will fill most of your transfer needs. TIP handles the transfer to a satellite that is orbiting around the celestial body on which you are currently on, while TWP/TWP2 handles the transfer to a satellite that is orbiting the parent body of the celestial body on which you are currently on. For example, when you're sitting on Earth, TIP will handle the transfer to a satellite in orbit of Earth, and TWP/TWP2 will handle the transfer to a satellite in orbit of the Sun.

### How is this mod different from [Astrogator](https://github.com/HebaruSan/Astrogator)?

Personally, I've never been a big fan of Astrogator. It seems to be consistently lacking on customization, information to tell you what to do, and visualizations of your maneuvers. For interplanetary trajectories, I would recommend TWP2 as mentioned above, and for maneuvers within the same SOI I would (obviously) recommend TIP.

### What does changing the reference time do?

The reference time switches numerous different mechanics between using the Launch Now window, the Next Launch Window, and the Extra Launch Window. These mechanics include:

* The delta-V
* The launch inclination/azimuth
* The parking orbit in the map view
  * The phasing angle in the map view
* The transfer orbit in the map view
* The maximum flight time

### Why doesn't my target launch azimuth/inclination match the next window azimuth/inclination?

Usually, it is possible to launch into your target launch azimuth/inclination twice a day, but if the absolute value of your latitude is lower than the inclination of your target, this is not always true. If you turn on the "Find the Global Minimum error instead of the Local Minimum..." setting, it will instead find the next window that is as close as possible to your target launch azimuth/inclination. Keep in mind that depending on how close you are to the equator, this launch time could be several weeks away.
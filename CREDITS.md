# Credits

- Mesa and Freedreno contributors for Turnip.
- MaxsTechReview and [WinNative-Emu/Drivers](https://github.com/WinNative-Emu/Drivers) for mesh shader and WaveSize(32) emulation, A8xx hang fixes and the Android GPU recipe.
- whitebelyash for the A8xx Gen8 hardware work and concurrent binning workaround.
- DVD (DiskDVD) for the Gen8 IR3 profile helpers and the earlier A825 cache configuration.
- Artem Peshkov for the updated A825 GPU profile ([Mesa MR !46716](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/46716)) and the experimental RE Engine AtomicInt64/geometry workarounds for A6xx/A7xx gen1.
- Danylo Piliaiev for the A7xx gen1 / A725 fixes ([Mesa MR !45752](https://gitlab.freedesktop.org/mesa/mesa/-/merge_requests/45752)).
- Droid-Deck/Drivers for A8xx KGSL aliases, misakayuuki for the CAT4 workaround, for Android gralloc and UBWC, for memory accounting, and for the A8xx SP hysteresis and GMEM autotune bandwidth scripts. [Droid-Deck/Drivers](https://github.com/Droid-Deck/Drivers)
- Vauzi-17 for the [Turnip-Z mutable UBWC port](https://github.com/Vauzi-17/710/commit/a95571fa8a80968c79f2dbe8b13f224b6a1bf7c3) and A8xx resolve, SP hysteresis and LRZ register work.
- VoltrexKeyva for identifying the [A830 predicate bug](https://github.com/StevenMXZ/Adreno-Tools-Drivers/pull/1).
- The412Banner for rebasing Max's mesh shader patches 0002 and 0003 onto current Mesa ([Banners-Turnip a8xx-winnative](https://github.com/The412Banner/Banners-Turnip/tree/main/patches/a8xx-winnative)), for documenting the A740 UBWC hint, demonstrating A8xx feature gating in Banners-Turnip, and finding the KGSL zero-timeout stall fixed in the Mesa base. and for SSBO emulation fixes for MIO: Memories in Orbit and UNCHARTED: Legacy of Thieves Collection. [A740 fix](https://github.com/The412Banner/Banners-Turnip/commit/3a83927f3dbe3c46cd55100963a33a199c0f1b50) · [One](https://github.com/The412Banner/Banners-Turnip/tree/3e058f6/patches/one) · [Mesa fix](https://gitlab.freedesktop.org/mesa/mesa/-/commit/e984ef29)
  . [MIO](https://github.com/The412Banner/Banners-Turnip/commit/22ed1e9e90ecd55d9d5cf6645043aa2497b87ed1) · [UNCHARTED](https://github.com/The412Banner/Banners-Turnip/commit/6b6cf2875b598ded02ba8a8656bff0861343c98a)

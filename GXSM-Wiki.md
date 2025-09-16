GXSM is the Gnome X Scanning Microscopy project, it is a bit more than just a piece of software (the GXSM itself), there is full hardware support for DSP cards including open source DSP software and a growing set of SPM related electronics. And it is not limited to SPM at all, it provides generic multidimensional image and data movie processing.

This is the official web site of the GXSM. It contains information about downloading, installing, using, and enhancing it. We try to provide as much information about the GXSM community and related projects as possible. Hopefully you will find what you need here, and if not feel free to ask for [online support](http://sourceforge.net/support/getsupport.php?group_id=12992). In spirit of [The GIMP](http://www.gimp.org/): Grab a properly chilled beverage and enjoy.

The GXSM software is a powerful graphical interface for any kind of 2D and up to 4D (timed and multilayered 2D mode) data acquisition methods, but especially designed for [SPM](http://localhost/?content=reffragment#spm) and [SPA-LEED](http://localhost/?content=reffragment#spaleed), which are used in surface science. It includes methods for 2D data (of various types: byte, short, long, double) visualization and manipulation. It can be used for STM, AFM, SNOM, SPA-LEED, but is by far not limited to those! Especially in standalone mode it can perform many SPM typical image manipulations and analysis tasks. Latest additions enables full support of handling and on-the-fly viewing image sequences and arbitrary profiling in 4 dimensions:


***


# The GXSM project is a complete open source software solution for

* all SPM needs: STM, AFM, SNOM, SARLS... (and SPA-LEED**), new: PAC/PLL for direct tuning fork/qPlus (TM) sensor support.
* complete SPM hardware: offering leading Digital Signal Processing (DSP+FPGA+Analog-IO) technology (real time multitask statemachine) for feedback, scanning, vector probing and multi channel data acquisition.
* close but independent collaboration with a small Canadian company[ SoftdB, see SPM products](http://www.softdb.com/spm-products.php) making dedicated SPM hardware available worldwide to our open source SPM / GXSM community!
* GXSM core independent Plug-in hardware interface "HwI" allows to add support for any hardware without touching the GXSM core.
* 2d..4-dimensional data acquisition and visualization: Profile, Image and 3D rendered views.
* On-the-fly, i.e. while scanning, Vector-Probe (any kind of spectroscopy or manipulation), automatic gridded probing.
* Event management: User triggered events like bias change, probe, etc. are attached by coordinate and time to the scan data.
* 2d, 3d or 4-dimensional image data processing, timed and layered data handling.
* Plug-in interface for data processing, machine control and GXSM core independent hardware support and any kind of user extensions.
* Im-/Export plug-ins for many commercial SPM software (and some other) data formats.
* [Python](http://www.python.org/) script language interface and console for advanced automatizing.


***

# GXSM major milestone news feed
**... 2016 Update - The all new GUI for Gxsm-3.0 is finally here!**

    all new Gtk-3.0 (gtk 3.22 and later) GUI. Much more new beyond the modern new look and new control/icon sceme, from a total overhaul of GUI functionalities enforced by the new gtk3 generation, new background rendering, new cairo graphics,..:
    now using dconf for dynamic and life user parameter storage and retrieval. Make use of latest glib technology using highly optimized data GVariant data structures.
    support for MK2 and Mk3-PLL-A810 based hardware. All new HwI GUI and still progressing. At this time 100% compatible with previous gxsm DSP code, can use either version and "hot" switch!
    all new graphics, image and profile, etc. -view rendering via the Cairo backend. SVG/PDF output rendering ready.
    updated GUI and overhauled python console. Attention: some gxsm.py-remote-commands have changed!
    new DSP Control GUI simplification mode in "non-config" state hiding non frequently used settings with a simple click.
    currently after several month of intense beta-tesing at laboratory conditions and production use we have decided to release this new version. Operating a Createc Low-Temperature STM and AFM at 5K. Demonstarted excellent sub moelcular resolution in force mapping mode (Tuning-Fork) using the MK3-A810-PLL.
    Notes: OpenGL 3D view is not functional and is pending a total port to GL3.1 and later due to non backwards compatibilities. The same is true for Gxsm2 at this time. And please keep an eye on the SourceForge Gxsm Project discussion forums for latest updates, infos and reports. Please contact us and also report any ideas and issue you may find! Thank you.

**... 2014 Update - MK3-PLL "Signal Master":**

    While the robust Model-MK2-A810 is still main stream the more powerful[ "SignalRanger Mark 3" (Model MK3-PLL) ](http://www.softdb.com/dsp-products-SPM-open-source-controller.php)is maturing with new powerful features. Now for a while in day by day lab operation and data production.
    New: Digital hot-pluggable signals: Total configuration freedom of real time digital signal processing modules, in- and outputs, complex signal mixing capabilities and more.
    All new python support utility classes and powerful life signal monitoring, scope views, meters to visualize signals and more. Also new PLL tuning utilities included.
    The SoftdB provided and GXSM dedicated high precision high voltage amplifier ["Smart Piezo Drive"](http://www.softdb.com/dsp-products-MK3-HV1.php) is now fully digitally communicating with Gxsm and SPM-DSP via a USB link. No external analog connection any more required for offset, freeing up outputs of the SPM controller! Smooth glitch free gain and filter adjustments, digital monitoring of the actual HV outputs and more!
    The GXSM team was present at ICN+T 2014 in Vail, CO -- please review our poster here on right.

**... 2012 Looking into a Bright Future for the Project - beginning of Model MK3-PLL support:**

    The more powerful "SignalRanger Mark 3" (Model MK3-PLL) what includes the same (but for the PLL with a highly stabilized reference frequency) well established and lab proven[ "Analog-810" (SR2-A810-V2) (by SoftdB)](http://www.softdb.com/dsp-products-SPM-open-source-controller.php) was evaluated and DSP code porting is finished.
    Together with a frequency stabilized A810 version this MK3 based system allows running a novel digital PLL algorithm, very suitable for tuning fork/qPlus (TM) sensor based AFM systems -- a standaloone MK3 based PLL is now availabel via[ SoftdB, see SMP products](http://www.softdb.com/spm-products.php).
    Also is the SoftdB team is now providing a standalone but GXSM dedicated high precision high voltage amplifier ["Smart Piezo Drive"](http://www.softdb.com/dsp-products-MK3-HV1.php)!
    The GXSM team was present at NC-AFM 2011 in Lindau with this poster you can review here on right.

**New (introduced in 2009, and still up-to-date) and SPM dedicated Analog-IO: the SR2-A810 is ready for GXSM!**

    Full support of the "SignalRanger Mark 2 (Model MK2-A810) with Analog-810" (SR-A810-V2) (designed by [SoftdB](http://www.softdb.com/dsp-products-SPM-open-source-controller.php) with input of the GXSM SPM team) by GXSM -- real world laboratory tested!
    Linux kernel module and DSP software support via the related [SRanger projekt](http://sranger.sourceforge.net/).
    Complete GXSM functionvaility known by the previous SRanger is available, just at higher performance.
    The new SR2-A810 is available here, also SPM-Lab-ready "SPM Open Source Controller: Model MK2-A810" for plug-in for your 19" rack: [Check it out here at Soft-dB](http://www.softdb.com/dsp-products-SPM-open-source-controller.php).
    In brief: USB-2.0, 300MHz DSP, Spartan FPGA + SPM dedicated 8x in and 8x out 16-bit analog at up to 150kHz and digital IO module including a two channel counter functionality ([Specsheet and SR2_Analog_810_UsersManual.pdf](http://www.softdb.com/_files/_dsp_division/Specsheet%20SPM%20Controller.pdf))
    DSP real time data pre and post processing: signal recovery and resolution beyond the native 16bit on all input channels only depending on current bandwidth or scan speed via automatic and real time resolution adjustement only limited by statistical noise. At typically conditions you can get up to 22bits. All XYZ scan and Offset outputs are DSP level resolution enhanced via a special algorithm and archive full 19bits at effective 20kHz bandwidth for scan signals -- however, the loop delay is not affected as sampling in/out is alwasy at 150kHz.
    All DSP level scan signal calculations, vector transformations, etc. are at 32bit resolution (fixed point and fractional calculus).

2ML Ge on Si 100, filled states, U=-2V, I=1nA An example: The STM Image at the left shows an atomically resolved surface of a with about 2 Monolayers of Germanium covered Silicon 100 crystal surface. Brighter means the "atoms" are at a higher layer. The structure made of overlapping "balls" looking like a mesh represents the local density of states -- or just density of the electrons seen by the STM tip at the surface. The maxima can be interpreted as the positions of the atoms of the top layer...

GXSM is powerful, it is easy to extend via plug-ins, it is unlimited in data size and it is a free and open source software hosted by [SourceForge](http://sourceforge.net/)! The recent version (Gxsm-2.0 CVS branch) is based on the Linux (i386 and ppc) Gtk+/Gnome-2 development environment. But it is a multi-platform system and is running on Darwin/Mac OS X + Fink (minimal requirements are gtk2/gnome2.6) systems as well.

***


# About GXSM

The GXSM program and project is originated at the [Institut für Festkörperphysik (Solid State Physics) University of Hannover, Germany](http://www.fkp.uni-hannover.de/de) and is currently maintained by then [GXSM developers team](http://sourceforge.net/project/memberlist.php?group_id=12992), [click here to view institutes using GXSM.](http://localhost/?content=communitysection)

GXSM is licensed under the terms of the[ GNU General Public License (GPL)](http://www.gnu.org/copyleft/gpl.html).

We appreciate any help and sponsoring this non profit project.
Thanks, the GXSM Team.
Please cite this article if you are using GXSM

1. A paper on GXSM can be found in Review of Scientific Instruments. Please cite the paper in all publications that contain data acquired or images treated with GXSM:
1. P. Zahl, M. Bierkandt, S. Schröder, and A. Klust, Rev. Sci. Instr. 74 (2003) 1222.
1. P. Zahl, T. Wagner, R. Möller and A. Klust, "Open source scanning probe microscopy control software package Gxsm", J. Vac. Sci. Technol. B 28 (2010). [Read now: Link to this article](http://link.aip.org/link/?JVB/28/C4E39).


***


And please also let the GXSM community know about your publications/presentations, including any GXSM acquired or treatet data! Please cite us, thank you.

** SPA-LEED: historical support. Latest hardware is even more dedicated with dual high speed counter support, but software plugins currently are not main stream optimized for SPA-LEED control, however, it is capable to do so.
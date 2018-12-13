# Introduction

Mario is very clear on what he considers the best platform to run PTB, Linux as the OS and AMD GPUs for hardware. This is just a collection of notes on what I ([iandol](https://github.com/iandol)) needed to do to get Ubuntu (which is the Linux distribution most commonly used for PTBwork), and a Polaris 11 class card ([Radeon Pro WX4100](http://www.amd.com/en-us/products/graphics/workstation/firepro-3d/wx4100)) working reliably with a Dual-head set up. I am not a Linux expert so some things that may be obvious to others were not to me.

**WARNING**: there is a current compatibility issue between recent MESA updates in 16.04 and 18.04 with old bugs in a library that MATLAB uses, see the solution involving an updated `libjogl2-java` here: [Psychtoolbox discussion](https://groups.yahoo.com/neo/groups/psychtoolbox/conversations/topics/22674) & [Mathworks answers](https://uk.mathworks.com/matlabcentral/answers/377644-hardware-opengl-failure-on-ubuntu-16-04-3-can-not-initialize-shared-resources#answer_304403). Mathworks are aware of the problem but have not guaranteed a fix yet.

# Drivers

There are 2 types of drivers on Ubuntu, closed source proprietary drivers directly from AMD ([AMDGPU-Pro](http://support.amd.com/en-us/download/workstation?os=Linux+x86_64#pro-driver)), or an open-source driver stack (MESA/Gallium). Mario *strongly recommends* to use the open-source drivers unless there is a good reason otherwise. He contributes [directly to the MESA drivers](https://cgit.freedesktop.org/mesa/mesa/log/?qt=author&q=Mario+Kleiner) and he can fix PTB bugs directly, something just not possible with proprietary drivers or other operating systems.  

Ubuntu comes with particular versions of the open-source drivers, and each new version of Ubuntu will come with an updated kernel and driver stack. These drivers are often one or two versions behind the latest stable release. But nevertheless, as the link to Mario's commits suggests, the default versions have no current issues with PTB. If you do want to update the driver stack to the [latest stable](https://launchpad.net/~paulo-miguel-dias/+archive/ubuntu/pkppa), or latest [dev versions](https://launchpad.net/~paulo-miguel-dias/+archive/ubuntu/mesa), then there are PPA repositories you can add to your update system to update/downgrade the driver stacks as necessary. This works amazingly well, you can test out the latest stable version for example like so (but see *problems* below):

```shell
sudo add-apt-repository ppa:paulo-miguel-dias/pkppa
sudo apt-get update
```

Then if you want to downgrade back to the Ubuntu version:

```shell
sudo apt-get install ppa-purge
sudo ppa-purge ppa:paulo-miguel-dias/pkppa
```

**_In general Mario recommends you should just stick to the default Ubuntu version of the open source drivers_**. 

Parts of the driver stack depend on support from the kernel, and it is possible to upgrade the kernel to improve the open-source driver functionality, but again this is not a necessity for PTB unless you are really trying to push performance. Regarding performance, [Phoronix](http://phoronix.com/scan.php?page=home) is an excellent site detailing the latest drivers, kernels and more for Linux systems.  

# Other packages to make sure you install and things to check

I prefer to install PTB myself from the Github repository, once cloned (you can shallow clone to save space and time: `git clone --depth 1`), I run `SetupPsychtoolbox.m` directly to make sure the paths etc. are correct. There are some dependencies you must make sure you install if you use a normal Ubuntu install: `freeglut3`,`libusb-1.0`,`libdc1394` & `libraw1394` (they may have subtly different names like `libusb-1.0-0` but you can search form them using `> apt search name`) You need to check all the `gstreamer` plugins are also installed, but they seem to be in modern ubuntu releases at least. 

Importantly, MATLAB releases older than **2018a** will crash when you try to use the open-source drivers as they bundles old system libraries. You can use the following command to fix this:

```shell
sudo apt-get install matlab-support
```

To get the dual-head working, you need to use Mario's PTB helpers:

* `XOrgConfCreator` will ask you a series of questions and build an xorg.conf file to configure your system. 
* `XOrgConfSelector` will allow you to select/remove the xorg.conf settings you generated with `XOrgConfCreator`

This really works better if you can use direct DisplayPort connections, but I did get this working with head0 to a DP⇨DVI LCD and head1 to a DP⇨VGA splitter, Ubuntu could correctly read the EDIDs and give me the correct resolution and refresh rate options. 

# Problems

I have one remaining problem, which is that if I use OpenGL blending, on PTB Screen closing the MATLAB command window can exhibit visual drawing artefacts. This requires entering a few returns, and possibly undock/redock the command window. Everything otherwise is fully functional. If you try to use a newer MESA (current stable), sometimes it causes MATLAB to fail to draw its own graphics (`plot` etc.).
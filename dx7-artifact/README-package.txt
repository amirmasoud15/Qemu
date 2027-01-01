DirectDraw and Direct3D 7 for PocketNT -- drawn by the phone's GPU
==================================================================

WHY IT WAS NEEDED
  driver/umd/d3d9.cpp sends every display-driver request for an interface older than Direct3D 9 to
  d3d10warp.dll, so DirectDraw and DX7-era programs drew on the processor even where the phone's GPU
  was up. driver/dx7 is our own library for them: it answers the interfaces of 1996 to 2002 and asks
  Direct3D 9 -- which is on the GPU -- for what to draw with.

THE ROUTE, AND HOW IT IS KNOWN TO BE THE GPU
  game -> pntddraw.dll -> host9.cpp: Direct3DCreate9 -> d3d9.dll -> OpenAdapter(version 9)
       -> pntd3d.dll -> ring and arenas -> pntgpu -> the phone's Vulkan driver
  The bail to d3d10warp.dll is taken only for interface versions other than 9, which this library
  never asks for. Two things make that claim checkable rather than assumed:
    * card_adapter() asks every adapter what it is, instead of trusting the first in the list.
    * An adapter is called a card only when D3DDEVTYPE_HAL answers AND the adapter is not Microsoft's
      own (vendor 0x1414, "warp" in the driver name) -- WARP answers the first half too.
  So D3DDEVCAPS_HWRASTERIZATION, DDCAPS_3D and the names EnumDevices gives ("Direct3D HAL", "Direct3D
  RGB Software Emulation") say what the hardware is.
    POCKETNT_DX7_LOG=1        names the adapter chosen, with its driver and vendor
    POCKETNT_DX7=require-gpu  refuse a program rather than draw it on the processor: no reference
                              rasteriser device, and no software adapter offered
  Not done anywhere: it has not been run on a phone. No device was attached where this was built.

WHAT IS HERE
  pocketnt-dx7.patch   the commits together. Against upstream bca8a49:
                         git am < pocketnt-dx7.patch
                       In a shallow clone git am may fail for want of the blobs it compares against:
                       git fetch --unshallow first, or place driver/dx7 by hand.
  driver/dx7/          bridge.hpp, host9.cpp, ddraw.cpp, d3d7.cpp, dx7.hpp, pntddraw.def
  tests/draw7/         draw7.cpp, dd7.cpp and draw7.cmd -- the source of both tests
  bin32/               the x86 tests, with pntddraw32.dll beside them under the name ddraw.dll
  bin64/               the x64 test, with pntddraw64.dll beside it the same way
  *.cmd                test32.cmd, test64.cmd, install-dx7.cmd, remove-dx7.cmd, where-dx7.cmd
  dll/                 the built libraries, for Windows\System32 and SysWOW64:
                         pntddraw.dll   ARM64 programs  (machine 0xaa64)
                         pntddraw64.dll x64 programs    (machine 0x8664)
                         pntddraw32.dll 32-bit programs (machine 0x14c)
                       The 32-bit one exports DirectDrawCreate and DirectDrawCreate@12 both, since an
                       old program may be linked to ask for either spelling.

BUILD
  cd PocketNT && scripts/build_driver.sh
  or one library alone (without -ld3d9: the library is asked for at the moment it is wanted, so a
  machine with no d3d9.dll says so in the log instead of failing where nothing points at it):
  zig c++ -target x86_64-windows-gnu -std=c++20 -O2 -s -fno-exceptions -fno-rtti -shared -Wall \
      -o pntddraw64.dll driver/dx7/host9.cpp driver/dx7/ddraw.cpp driver/dx7/d3d7.cpp \
      driver/dx7/pntddraw.def -lgdi32 -luser32 -lkernel32 -lntdll

HOW TO RUN IT ON A PHONE -- and how to know it really ran
  Two ways, and the tests say which one worked, because the first line of each report names the file
  that answered. Trust that line and nothing else: a run that ends with Windows' own library is a run of
  Microsoft's processor renderer, however good it looks.
  1. Nothing in C:\Windows is touched. dll\pntddraw32.dll is copied beside the 32-bit tests as ddraw.dll,
     and the 64-bit one beside the 64-bit test, in bin32\ and bin64\:
        test32.cmd      test64.cmd
     This works only where the loader takes the program's own folder. Where it does not, the report says
     so -- one phone said C:\Windows\SYSTEM32\ddraw.dll, Windows' own, with
     "Direct3DCreate7 in it: no, this is Windows' own" after it. Then use the second way:
  2. install-dx7.cmd puts them in the system folders instead, after saving each original as
     ddraw.dll.win. It prints, and writes to install-dx7.txt, the sizes now in place: 295424 is ours for
     32-bit programs, 307712 ours for 64-bit, and Windows' own are much bigger. If the sizes are ours and
     the report still names System32, the loader is choosing by processor the way it always has; run
     where-dx7.cmd and send where-dx7.txt, which says what is in which folder and what SystemRoot is.
  remove-dx7.cmd puts Windows back.
  A PocketNT built from the patch needs neither: the kernel sends whoever asks for ddraw.dll, d3d7.dll,
  dxapi.dll, d3dimm.dll or d3dim.dll to pntddraw.dll by itself (kernel/src/fs.cpp).

THE TEST
  scripts/build_driver.sh && scripts/test_device.sh draw7
  What it prints, and what to read in it (bin/draw7.exe is this program, already built for x86
  programs and for x64 ones as draw7-64.exe):
    a device is offered: Direct3D HAL, by the GPU
    the device asked for is Direct3D HAL, by the GPU
    Direct3D 7: 1280x720, tile ff0000 and 00ff00, triangle ff0000
      at the display's pace: yes
  "by the GPU" is the driver's own answer from the adapter; the tile colors say a texture went to the
  card and came back through the pipeline; the pace line is the frame count.

WHAT THE LOG ADDS SINCE THE FIRST PHONE RUN
  A phone run had dd7.exe showing all of its picture and draw7.exe ending at once -- DirectDraw works,
  something after it does not. So device() and reset() now ask in steps and write down which one was
  refused, instead of failing on the first (8876086c is D3DERR_INVALIDCALL, as an example):
    no device as the program asked: 8876086c
    no device without waiting for the display: 8876086c
    no device on the screen as it is, full screen: 00000000      <- the one taken
    a device is made: 720 x 1280, 1 of them behind each other
  Full screen is tried before a window on purpose: a program that took the screen to itself is refused a
  windowed device by most runtimes, which is what the first build here tripped over. The size written
  down is the one the card agreed to, read back from the back buffer, not the one asked for.

NOT DONE, AND SAID SO RATHER THAN FAILING QUIETLY
  A blt that rotates, mirrors or writes with a ROP is a plain copy. A colour key on the destination of
  a blt is left out. Overlays are drawn onto the primary. Vertices in separate runs
  (DrawPrimitiveStrided) are refused. Mipmaps are not offered as a capability. DirectSound, DirectInput
  and what else a game wants beside drawing are not this library's business.

VERIFIED
  3 sources x 3 processors compile with no errors and no warnings under -Wall; the three libraries
  link and export the names both ways; the test compiles and links as x86 and x86_64;
  a device log from a Poco X3 Pro on 0.6.2 confirms the diagnosis: Microsoft's SysWOW64\ddraw.dll
  mapped and then d3d10warp.dll, while [gpu] said Adreno (TM) 640, vendor 5143, Vulkan 1.1.128 --
  the phone's GPU is offered to 32-bit programs since 0.6.0, so there is one for this library to
  reach. No run with ours loaded yet, which is the next thing to have.

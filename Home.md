# ReactOS on Xbox notes

These are my quick notes from memory and what I had laying around on my machine when I was working on this last. There will be issues along the way :). The last time I was working on this it managed to get to the end of freeldr (graphical loading screen loader etc) in XQEMU.

My goal is not so much to run a complete ReactOS desktop on Xbox (though it is possible!), but rather to leverage the ReactOS kernel to replace the original MS kernel for use specifically with XQEMU (and strip everything else away). There is a lot of work to do here in (a) getting ReactOS working again on Xbox and (b) making it so ReactOS's kernel can replace the original MS kernel.

This work requires a motivated individual who wants to dig into the architecture of things at the lowest levels. Fortunately ReactOS is participating in the 2019 Google Summer of Code, and both (a) and (b) are project goals! Learn more [here](https://reactos.org/wiki/Google_Summer_of_Code_2019) and get involved!

## Getting started

Clone the repo:

	git clone -b xbox https://github.com/mborgerson/reactos

Download and extract RosBE (ReactOS Build Env):

	wget https://svn.reactos.org/amine/RosBEBinFull.tar.gz -O RosBE.tar.gz
	tar -xzf RosBE.tar.gz

Create a simple build script:

	echo 'mkdir -p ../Build && cd ../Build && ../reactos/configure.sh -DSARCH=xbox \
	-DOPTIMIZE=0 -DGDB=TRUE -DCMAKE_BUILD_TYPE=Debug -DSEPARATE_DBG=TRUE && \
	cd reactos && ninja -k 0 && ninja livecd' > tmp_file

Notice that I've enabled debug here. You can debug ReactOS via GDB inside XQEMU ;).

Finally, build using RosBE:

	./RosBEBinFull/RosBE.sh < tmp_file

This builds *everything* at the moment, but it only takes a few minutes or less to complete (on my machine). Subsequent (incremental) builds are very fast as well.

Now how do you launch the thing? Good question.

Because my aim is to create a FOSS MS kernel replacement, I launched freeldr using my simple bootloader at https://github.com/mborgerson/xqemu-kernel/tree/pe. The reason I did it this way is that eventually, all we really need is a single ROM image that bootstraps the system and loads the ntoskrnl derivative which is functionally equivalent to the MS kernel.

You can continue down this path: bake your freeldr exe into the rom image and have it jump into the PE appropriately. Or, if you wish, you can fix stock cromwell to have it load ReactOS more conventionally. Obviously, there is still quite a bit of work to do here.
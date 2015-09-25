**DO NOT EDIT:** This page has been migrated to Confluence:
https://openxt.atlassian.net/wiki/display/BS/Build+Steps

The main build script in the [OpenXT](https://github.com/OpenXT/openxt) repo is [do_build.sh](https://github.com/OpenXT/openxt/blob/master/do_build.sh). This script is written to execute a series of build STEPS that in the end result in an ISO file that is the OpenXT installer. By default <code>do_build.sh</code> will execute a default set of STEPS that are defined within the script.

If you want to override this variable you can do so by redefining it on the <code>.config</code> file at the root of your build script directory. You can also execute a single or series of build steps using <code>do_build.sh</code> directly on the command line:

    do_build.sh -s step1,step2,step3

The rest of this page documents the steps that <code>do_build.sh</code> can execute.

<h2>Required Steps</h2>
<dl>
  <dt>setupoe</dt>
  <dd>Clones all of the git repos needed to build OpenXT and processes .config to make OE's local.conf.</dd>
  <dt>initramfs</dt>
  <dd>The initial ram file system of OpenXT.  This contains all the device drivers necessary to mount the actual file system.</dd>
  <dt>stubinitramfs</dt>
  <dd>The initramfs of the stub domains in which VMs run.</dd>
  <dt>dom0</dt>
  <dd>OpenXT control domain.</dd>
  <dt>uivm</dt>
  <dd>OpenXT service VM that runs the user interface.</dd>
  <dt>ndvm</dt>
  <dd>OpenXT service VM that runs the networking domain.</dd>
  <dt>syncvm</dt>
  <dd>OpenXT synchronizer service VM, responsible for remote image/policy management.</dd>
  <dt>sysroot</dt>
  <dd>TODO</dd>
  <dt>syncui</dt>
  <dd>OpenXT synchronizer UI.</dd>
  <dt>installer</dt>
  <dd>OpenXT installer.</dd>
  <dt>installer2</dt>
  <dd>OpenXT installer program.</dd>
  <dt>ship</dt>
  <dd>Pull everything together and create the ISOs and other packages.</dd>
</dl>
<h2>Optional Steps</h2>
<dl>
  <dt>copy</dt>
  <dd>Copy the build out to a central location.  This is really only used in automated build scenarios.  The default location is /master unless the build script is passed a -d option.  e.g. do_build.sh -d "~/some_path".</dd>
  <dt>xctools</dt>
  <dd>Pulls together the various xen tools into an ISO.  Requires "WIN_BUILD_OUTPUT" to be specified in .config or the path passed to do_build.sh via the -w switch.  Calls debian step, thus requiring "rpm" package (apt-get install rpm). xc-tools.iso will be created in the "./build-output/openxt-dev--master/raw" directory.</dd>
  <dt>debian</dt>
  <dd>Builds the Debian, Ubuntu, CentOS, and RedHat tools.  Requires "rpm" package to be installed (apt-get install rpm).  Called by xctools step.</dd>
  <dt>source</dt>
  <dd>TODO</dd>
  <dt>sdk</dt>
  <dd>TODO</dd>
  <dt>license</dt>
  <dd>TODO</dd>
  <dt>sourceinfo</dt>
  <dd>TODO</dd>
  <dt>extra_pkgs</dt>
  <dd>Builds a bunch of extra OpenEmbedded packages, that will be installable separately.</dd>
  <dt>packages_tree</dt>
  <dd>Adds the built packages to an OpenEmbedded repository pool, that uses hardlinks to save disk space.</dd>
  <dt>sync_cache_back</dt>
  <dd>TODO<dd>
  <dt>sync_cache</dt>
  <dd>TODO<dd>
  <dt>dom0cp</dt>
  <dd>TODO<dd>
  <dt>sysrootcp</dt>
  <dd>TODO<dd>
  <dt>installercp</dt>
  <dd>TODO<dd>
  <dt>installer2cp</dt>
  <dd>TODO<dd>
  <dt>nilfvm</dt>
  <dd>TODO<dd>
  <dt>vpnvm</dt>
  <dd>TODO<dd>
  <dt>syncui</dt>
  <dd>TODO<dd>
  <dt>uivmcp</dt>
  <dd>TODO<dd>
  <dt>ndvmcp</dt>
  <dd>TODO<dd>
  <dt>vpnvmcp</dt>
  <dd>TODO<dd>
  <dt>syncvmcp</dt>
  <dd>TODO<dd>
  <dt>syncuicp</dt>
  <dd>TODO<dd>
  <dt>oldxctools</dt>
  <dd>TODO<dd>
  <dt>debian_repo_xctools</dt>
  <dd>TODO<dd>
  <dt>debian_repo_xctools_copy</dt>
  <dd>TODO<dd>
  <dt>sourcecp</dt>
  <dd>TODO<dd>
  <dt>sim</dt>
  <dd>TODO<dd>
  <dt>cleanup</dt>
  <dd>TODO<dd>
  <dt>rmoutput</dt>
  <dd>TODO<dd>
  <dt>wait</dt>
  <dd>TODO<dd>
</dl>

<h2>Minimum Required Steps</h2>
To create a minimum build the easiest way to specify the steps across multiple builds is to use the line below in your .config file.

    STEPS="initramfs,stubinitramfs,dom0,uivm,ndvm,syncvm,installer,installer2,ship"
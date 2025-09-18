<section id="introduction">
    		<img src="https://github.com/NachtsternBuild/fastboot-assistant/blob/main/images/sweet_unix.png" alt="Fastboot Assistant Logo" />
    		<h1>Fastboot Assistant – Startup</h1>
      		<p>Fastboot-Assistant is the tool that facilitates the flashing of GSIs, Custom ROMs and other system images on Android devices. This is an application for Android enthusiasts and developers, power users, IT support and repair services, community-based developers and users with an interest in Custom ROMs or GSIs.</p>
      		<h3>The Fastboot Assistant is intended for the following purposes:</h3>
			<ul>
				<li>Firmware and custom ROM installation</li>
				<li>System management and recovery</li>
				<li>Data and system backup</li>
				<li>Device repair and recovery after system failures</li>
			</ul>
			<h3>With the following functions:</h3>
			<ul>
				<li>Checking the ADB/fastboot connection</li>
				<li>Check whether the bootloader of the device is unlocked.</li>
				<li>Booting in fastboot mode.</li>
				<li>Reboot from fastboot mode.</li>
				<li>Reboot into download mode.</li>
				<li>Reboot into recovery mode.</li>
				<li>Locking and unlocking the bootloader.</li>
				<li>Deleting the user data.</li>
				<li>Backing up the entire system (only for users with root access to the system) or Open Android Backup to back up the user data.</li>
				<li>Renaming files and unpacking images (recovery.img, boot.img, vendor.img, system.img, payload.zip) and unpacking (only with xz compressed files)</li>
				<li>Flashing recovery.img, boot.img, init_boot.img, vendor_boot.img, vendor.img, system.img, vbmeta.img, dtbo.img, userdata.img, metadata.img, preloader.img,
preloader.bin, super.img and many others.</li>
				<li>Flashing the system.img into the inactive slot.</li>
				<li>Flashing of all images in a folder.</li>
				<li>Retrieving device information.</li>
				<li>Some instructions for the fastboot and flashing images.</li>
				<li>Setting the active slot (a/b devices only).</li>
				<li>Changing/removing and creating the boot/vendor/system partition</li>
			</ul>
    	</section>
<section id="installation">
      		<h2>Installation</h2>
      		<h3>Linux (Debian/Ubuntu)</h3>
      		<p>Install the .deb package as follows:</p>
      		<pre><code>sudo apt install /path/to/fastboot-assistant.deb</code></pre>
			
			<h3>Linux (Ubuntu)</h3>
			<p><strong>This method only works for the following OS:</strong></p>
			<ul>
				<li>Ubuntu 24.04 Noble Numbat</li>
				<li>Ubuntu 24.10 Oracular Oriole</li>
				<li>Ubuntu 25.04 Plucky Puffin</li>
			</ul> 
			<p>Add the PPA to your device:
			<pre><code>sudo add-apt-repository ppa:nachtstern12/fastboot-assistant</code></pre>
			<pre><code>sudo apt update</code></pre>
			</p>
			<p>Now install the package via APT:
			<pre><code>sudo apt install fastboot-assistant</code></pre>
			</p>
			
			<h3>Other Linux</h3>
			<p>Install it from the Snap Store or with:
			<pre><code>sudo snap install fastboot-assistant</code></pre>
			</p>

      		<h3>Windows (WSL)</h3>
      		<ol>
        		<li>Install ADB and Fastboot (e.g. from Google or SDK Platform Tools).</li>
        		<li>Unzip the <code>fastboot-assistant.zip</code> into a directory of your choice.</li>
        		<li>Execute <code>Enable_WSL.bat</code> with administrator rights.</li>
        		<li>Restart the PC and execute <code>WSL_install.bat</code>.</li>
        		<li>Set up the Ubuntu subsystem (note the user name).</li>
        		<li>Update the subsystem with:
        		<pre><code>sudo apt update && sudo apt distro-upgrade</code></pre></li>
        		<li>Install the package via WSL:
          		<pre><code>sudo apt install /mnt/c/Path/to/fastboot-assistant.deb</code></pre></li>
      		</ol>
    	</section>
<section id="uninstallation">
      		<h2>Uninstallation</h2>
      			<p>To remove the Fastboot Assistant:</p>
      			<pre><code>sudo apt remove fastboot-assistant && sudo apt autoremove</code></pre>
      			<pre><code>sudo snap remove fastboot-assistant</code></pre>
      			<pre><code>sudo dpkg -r --force-all fastboot-assistant</code></pre>
    	</section>
<section id="notes">
      		<h2>Notes</h2>
      		<ul>
        		<li>Use at your own risk.</li>
        		<li>Back up all important data before each flash process.</li>
        		<li>Samsung devices: Use <strong>Odin/Heimdall</strong>, not Fastboot.</li>
        		<li>Mainly developed for Debian/Ubuntu. Other systems require customization.</li>
        		<li>Only suitable for devices with an open bootloader.</li>
      		</ul>
    	</section>
    	
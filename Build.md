<section id="build">
      		<h2>Build on Linux</h2>
      		<ol>
        		<li>Install dependencies:
          		<pre><code>sudo apt update && sudo apt install gcc libgtk-4-dev adb fastboot desktop-file-utils make dpkg-dev debhelper ccache libsecret-1-dev build-essential libadwaita-1-dev rsync git</code></pre></li>
        		<li>Download the source code:
          		<pre><code>git clone https://github.com/NachtsternBuild/fastboot-assistant.git</code></pre></li>
          		<li>For the Snap build you need this tools: <code>qtbase5-dev, qtchooser, qt5-qmake, qtbase5-dev-tools, snapcraft, lxd</code>
          		<pre><code>sudo apt update && sudo apt install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools</code></pre>
          		<pre><code>sudo snap install snapcraft --classic</code></pre>
          		<pre><code>sudo snap install lxd</code></pre>
          		<pre><code>sudo usermod -a -G lxd $USER</code></pre>
          		<pre><code>sudo reboot</code></pre>
          		<pre><code>lxd init --minimal</pre></code>
          		</li>
          		<li>Edit the source code with an editor of your choice according to your requirements. <strong>Note that the Makefile must also be changed if you change the name.</strong></li>
        		<li>Change to the directory Applications:
          		<pre><code>cd ~/fastboot-assistant/Anwendung</code></pre></li>
        		<li>Start the Build-Skript:
          		<pre><code>bash Build/build-fastboot-assistant.sh</code></pre></li>
      		</ol>
      		<p>The project can be built for the following operating systems:</p>
      		<ul>
      			<li>Linux</li>
      			<li>Windows (WSL)</li>
			</ul>
			<p>The following package types are available for Linux:</p>
			<ul>
				<li>Debian package</li>
				<li>Snap</li>
			</ul>
			<p>For Windows, a zip file is packed which contains the Debian package included for the WSL.</p>
			<p><strong>Note:</strong> Building the WSL package only works on Debian/Ubuntu systems, as the build script automatically builds a Debian package.</p>
      		
    	</section>
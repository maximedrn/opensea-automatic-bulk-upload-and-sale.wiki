<br />
<p align="center">

<a href="https://ibb.co/p1qzDtv">
<img src="https://i.ibb.co/VL6Sy7W/python-classic-modified.png" alt="Python illustration">
</a>

</p>

<hr />

<h2>Installation of Python</h2>

<ul>

<li>Go to the official website of the <a href="https://www.python.org/downloads">Python Software Foundation</a> and <strong>download a recent version of Python</strong>, <strong>version 3.9.11</strong> is recommended.
<br><i>Make sure you <strong>add Python in path by checking the checkbox</strong> when you run the installation.</i></li>

<li>In order to verify that Python is properly installed, open as administrator a command prompt <i>(equivalent to Terminal on Linux and MacOS)</i> and type one of the following commands:<br /><br />
<pre><code>python --version</code></pre>
<pre><code>python3 --version</code></pre>
</li>

<li>Then, in the same command prompt, make sure that the <strong>pip module is installed</strong> with Python by typing one of these commands:<br /><br />
<pre><code>pip --version</code></pre>
<pre><code>pip3 --version</code></pre>
<pre><code>python -m pip --version</code></pre>
<pre><code>python3 -m pip --version</code></pre>
If the pip module is not installed, follow this <a href="https://pip.pypa.io/en/stable/installation/">tutorial</a> that explains how to install it.</li>

</ul>

<br />
<h2>Installation and configuration of the bot</h2>

<ul>

<li><a href="https://github.com/maximedrn/opensea-automatic-bulk-upload-and-sale/archive/refs/heads/master.zip"><strong>Download this repository</strong></a>, or clone it by typing this command in your command prompt (it requires <a href="https://git-scm.com/downloads">Git</a>):<br /><br />
<pre><code>git clone https://github.com/maximedrn/opensea-automatic-bulk-upload-and-sale.git</code></pre></li>

<li><strong>Extract the repository</strong> folder from the ZIP file, you should have a folder named <code>opensea-automatic-bulk-upload-and-sale-master/</code>.</li>

<li><strong>Open a command prompt as administrator</strong> and type this command <i>(change the path with your own)</i>:<br /><br />
<pre><code>cd "path/to/opensea-automatic-bulk-upload-and-sale/"</code></pre>
<i>Example for the path: <code>"C:/Users/Administrator/Desktop/opensea-automatic-bulk-upload-and-sale/"</code></i></li>
</li>

<li>Then, in the same command prompt, <strong>type one of these commands</strong> <i>(may require the <code>sudo</code> command on macOS and Linux)</i>:<br /><br />
<pre><code>pip install -r requirements.txt</code></pre>
<pre><code>pip3 install -r requirements.txt</code></pre>
<pre><code>python -m pip install -r requirements.txt</code></pre>
<pre><code>python3 -m pip install -r requirements.txt</code></pre>
<pre><code>py -m pip install -r requirements.txt</code></pre>
</li>

<li><strong>Download and install</strong> <a href="https://www.google.com/intl/en_en/chrome/">Google Chrome</a> and/or <a href="https://www.mozilla.org/en-US/firefox/new/">Mozilla Firefox</a>.

</ul>


Now, Python and the bot are installed and configured. All you have to do is <a href="Creation-of-the-metadata-file">create your metadata file</a> or before that, <a href="">install and configure the reCAPTCHA solver with Yolov5x6</a> <i><strong>(not recommended for beginners - other reCAPTCHA solver services are available)</strong></i>.
<h1 data-start="239" data-end="291">MongoDB Manual Setup on macOS (Apple Silicon / M1)</h1>
<p data-start="293" data-end="506">This guide explains how to <strong data-start="320" data-end="348">manually install MongoDB</strong> on macOS using the official <strong data-start="377" data-end="395">MongoDB binary</strong>, configure it properly, run it permanently, and connect using <strong data-start="458" data-end="483">MongoDB Compass (GUI)</strong> and <strong data-start="488" data-end="505">mongosh (CLI)</strong>.</p>
<hr data-start="508" data-end="511">
<h2 data-start="513" data-end="538">System Requirements</h2>
<ul data-start="539" data-end="619">
<li data-start="539" data-end="579">
<p data-start="541" data-end="579">macOS (Apple Silicon / ARM64 – M1, M2)</p>
</li>
<li data-start="580" data-end="597">
<p data-start="582" data-end="597">Terminal access</p>
</li>
<li data-start="598" data-end="619">
<p data-start="600" data-end="619">Internet connection</p>
</li>
</ul>
<hr data-start="621" data-end="624">
<h2 data-start="626" data-end="664">1️⃣ Download MongoDB Binary (ARM64)</h2>
<p data-start="666" data-end="719">Download the official MongoDB binary for macOS ARM64:</p>
<pre class="overflow-visible! px-0!" data-start="721" data-end="801"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>curl -O https://fastdl.mongodb.org/osx/mongodb-macos-arm64-8.2.4.tgz
</span></span></code></div></div></pre>
<p data-start="803" data-end="864">Or download manually from browser and place it in <code data-start="853" data-end="863">Desktop/</code>.</p>
<hr data-start="866" data-end="869">
<h2 data-start="871" data-end="905">2️⃣ Extract the MongoDB Archive</h2>
<p data-start="907" data-end="964">Navigate to the directory containing the downloaded file:</p>
<pre class="overflow-visible! px-0!" data-start="966" data-end="990"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> ~/Desktop
</span></span></code></div></div></pre>
<p data-start="992" data-end="1012">Extract the archive:</p>
<pre class="overflow-visible! px-0!" data-start="1014" data-end="1065"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>tar -zxvf mongodb-macos-arm64-8.2.4.tgz
</span></span></code></div></div></pre>
<p data-start="1067" data-end="1094">This creates a folder like:</p>
<pre class="overflow-visible! px-0!" data-start="1096" data-end="1133"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>mongodb-macos-aarch64</span><span><span class="hljs-comment">--8.2.4/</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1135" data-end="1138">
<h2 data-start="1140" data-end="1175">3️⃣ Add MongoDB Binaries to PATH</h2>
<p data-start="1177" data-end="1242">Copy MongoDB binaries to a directory already in your system PATH:</p>
<pre class="overflow-visible! px-0!" data-start="1244" data-end="1314"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> </span><span><span class="hljs-built_in">cp</span></span><span> mongodb-macos-aarch64--8.2.4/bin/* /usr/local/bin/
</span></span></code></div></div></pre>
<p data-start="1316" data-end="1336">Verify installation:</p>
<pre class="overflow-visible! px-0!" data-start="1338" data-end="1366"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mongod --version
</span></span></code></div></div></pre>
<p data-start="1368" data-end="1384">Expected output:</p>
<pre class="overflow-visible! px-0!" data-start="1385" data-end="1410"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attribute">db</span></span><span> version v8.</span><span><span class="hljs-number">2</span></span><span>.</span><span><span class="hljs-number">4</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1412" data-end="1415">
<h2 data-start="1417" data-end="1453">4️⃣ Create MongoDB Data Directory</h2>
<p data-start="1455" data-end="1537">macOS does <strong data-start="1466" data-end="1473">not</strong> allow <code data-start="1480" data-end="1490">/data/db</code>, so we use a directory inside the home folder.</p>
<pre class="overflow-visible! px-0!" data-start="1539" data-end="1574"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">mkdir</span></span><span> -p ~/mongodb-data
</span></span></code></div></div></pre>
<p data-start="1576" data-end="1627">This directory permanently stores all MongoDB data.</p>
<hr data-start="1629" data-end="1632">
<h2 data-start="1634" data-end="1674">5️⃣ Create MongoDB Configuration File</h2>
<p data-start="1676" data-end="1699">Create the config file:</p>
<pre class="overflow-visible! px-0!" data-start="1701" data-end="1744"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>nano /Users/anandhu/mongod.conf
</span></span></code></div></div></pre>
<p data-start="1746" data-end="1786">Paste the following content <strong data-start="1774" data-end="1785">exactly</strong>:</p>
<pre class="overflow-visible! px-0!" data-start="1788" data-end="1983"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-yaml"><span><span><span class="hljs-attr">storage:</span></span><span>
  </span><span><span class="hljs-attr">dbPath:</span></span><span> </span><span><span class="hljs-string">/Users/anandhu/mongodb-data</span></span><span>

</span><span><span class="hljs-attr">systemLog:</span></span><span>
  </span><span><span class="hljs-attr">destination:</span></span><span> </span><span><span class="hljs-string">file</span></span><span>
  </span><span><span class="hljs-attr">path:</span></span><span> </span><span><span class="hljs-string">/Users/anandhu/mongodb-data/mongod.log</span></span><span>
  </span><span><span class="hljs-attr">logAppend:</span></span><span> </span><span><span class="hljs-literal">true</span></span><span>

</span><span><span class="hljs-attr">net:</span></span><span>
  </span><span><span class="hljs-attr">bindIp:</span></span><span> </span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>
  </span><span><span class="hljs-attr">port:</span></span><span> </span><span><span class="hljs-number">27017</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1985" data-end="1999">Save and exit:</p>
<ul data-start="2000" data-end="2033">
<li data-start="2000" data-end="2020">
<p data-start="2002" data-end="2020"><code data-start="2002" data-end="2012">CTRL + O</code> → Enter</p>
</li>
<li data-start="2021" data-end="2033">
<p data-start="2023" data-end="2033"><code data-start="2023" data-end="2033">CTRL + X</code></p>
</li>
</ul>
<hr data-start="2035" data-end="2038">
<h2 data-start="2040" data-end="2078">6️⃣ Start MongoDB Using Config File</h2>
<p data-start="2080" data-end="2092">Run MongoDB:</p>
<pre class="overflow-visible! px-0!" data-start="2094" data-end="2148"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mongod --config /Users/anandhu/mongod.conf
</span></span></code></div></div></pre>
<p data-start="2150" data-end="2178">If successful, you will see:</p>
<pre class="overflow-visible! px-0!" data-start="2180" data-end="2211"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Waiting </span><span><span class="hljs-keyword">for</span></span><span> </span><span><span class="hljs-title class_">connections</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2213" data-end="2254">➡️ MongoDB backend server is now running.</p>
<hr data-start="2256" data-end="2259">
<h2 data-start="2261" data-end="2299">7️⃣ Install MongoDB Shell (mongosh)</h2>
<p data-start="2301" data-end="2334">Install <code data-start="2309" data-end="2318">mongosh</code> using Homebrew:</p>
<pre class="overflow-visible! px-0!" data-start="2336" data-end="2368"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>brew install mongosh
</span></span></code></div></div></pre>
<p data-start="2370" data-end="2377">Verify:</p>
<pre class="overflow-visible! px-0!" data-start="2379" data-end="2408"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mongosh --version
</span></span></code></div></div></pre>
<p data-start="2410" data-end="2429">Connect to MongoDB:</p>
<pre class="overflow-visible! px-0!" data-start="2431" data-end="2450"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mongosh
</span></span></code></div></div></pre>
<p data-start="2452" data-end="2468">Expected prompt:</p>
<pre class="overflow-visible! px-0!" data-start="2469" data-end="2482"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">test</span></span><span>&gt;
</span></span></code></div></div></pre>
<hr data-start="2484" data-end="2487">
<h2 data-start="2489" data-end="2525">8️⃣ Install MongoDB Compass (GUI)</h2>
<h3 data-start="2527" data-end="2569">Option A: Using Homebrew (Recommended)</h3>
<pre class="overflow-visible! px-0!" data-start="2571" data-end="2618"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>brew install --cask mongodb-compass
</span></span></code></div></div></pre>
<h3 data-start="2620" data-end="2648">Option B: Manual Install</h3>
<ol data-start="2649" data-end="2782">
<li data-start="2649" data-end="2719">
<p data-start="2652" data-end="2719">Download MongoDB Compass (Apple Silicon) from MongoDB official site</p>
</li>
<li data-start="2720" data-end="2734">
<p data-start="2723" data-end="2734">Open <code data-start="2728" data-end="2734">.dmg</code></p>
</li>
<li data-start="2735" data-end="2782">
<p data-start="2738" data-end="2782">Drag <strong data-start="2743" data-end="2762">MongoDB Compass</strong> to <strong data-start="2766" data-end="2782">Applications</strong></p>
</li>
</ol>
<hr data-start="2784" data-end="2787">
<h2 data-start="2789" data-end="2836">9️⃣ Connect MongoDB Compass to Local MongoDB</h2>
<ol data-start="2838" data-end="2891">
<li data-start="2838" data-end="2865">
<p data-start="2841" data-end="2865">Open <strong data-start="2846" data-end="2865">MongoDB Compass</strong></p>
</li>
<li data-start="2866" data-end="2891">
<p data-start="2869" data-end="2891">Use connection string:</p>
</li>
</ol>
<pre class="overflow-visible! px-0!" data-start="2893" data-end="2926"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>mongodb:</span><span><span class="hljs-comment">//127.0.0.1:27017</span></span><span>
</span></span></code></div></div></pre>
<ol start="3" data-start="2928" data-end="2948">
<li data-start="2928" data-end="2948">
<p data-start="2931" data-end="2948">Click <strong data-start="2937" data-end="2948">Connect</strong></p>
</li>
</ol>
<p data-start="2950" data-end="2983">You should see default databases:</p>
<ul data-start="2984" data-end="3014">
<li data-start="2984" data-end="2993">
<p data-start="2986" data-end="2993"><code data-start="2986" data-end="2993">admin</code></p>
</li>
<li data-start="2994" data-end="3004">
<p data-start="2996" data-end="3004"><code data-start="2996" data-end="3004">config</code></p>
</li>
<li data-start="3005" data-end="3014">
<p data-start="3007" data-end="3014"><code data-start="3007" data-end="3014">local</code></p>
</li>
</ul>
<hr data-start="3016" data-end="3019">
<h2 data-start="3021" data-end="3057">🔍 How This Setup Works (Backend)</h2>
<pre class="overflow-visible! px-0!" data-start="3059" data-end="3233"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>MongoDB Compass / mongosh
        ↓
TCP </span><span><span class="hljs-keyword">Connection</span></span><span> (</span><span><span class="hljs-number">127.0</span></span><span><span class="hljs-number">.0</span></span><span><span class="hljs-number">.1</span></span><span>:</span><span><span class="hljs-number">27017</span></span><span>)
        ↓
mongod </span><span><span class="hljs-keyword">server</span></span><span>
        ↓
WiredTiger </span><span><span class="hljs-keyword">Storage</span></span><span> Engine
        ↓
/Users/anandhu/mongodb-data
</span></span></code></div></div></pre>
<ul data-start="3235" data-end="3397">
<li data-start="3235" data-end="3280">
<p data-start="3237" data-end="3280"><code data-start="3237" data-end="3250">mongod.conf</code> controls <strong data-start="3260" data-end="3280">how MongoDB runs</strong></p>
</li>
<li data-start="3281" data-end="3325">
<p data-start="3283" data-end="3325"><code data-start="3283" data-end="3291">mongod</code> is the <strong data-start="3299" data-end="3325">actual database server</strong></p>
</li>
<li data-start="3326" data-end="3362">
<p data-start="3328" data-end="3362">Data is stored permanently on disk</p>
</li>
<li data-start="3363" data-end="3397">
<p data-start="3365" data-end="3397">Compass is only a <strong data-start="3383" data-end="3397">client GUI</strong></p>
</li>
</ul>
<hr data-start="3399" data-end="3402">
<h2 data-start="3404" data-end="3431">🧪 Test Data Persistence</h2>
<p data-start="3433" data-end="3457">In Compass or <code data-start="3447" data-end="3456">mongosh</code>:</p>
<pre class="overflow-visible! px-0!" data-start="3459" data-end="3536"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-js"><span><span>use testdb
db.</span><span><span class="hljs-property">users</span></span><span>.</span><span><span class="hljs-title function_">insertOne</span></span><span>({ </span><span><span class="hljs-attr">name</span></span><span>: </span><span><span class="hljs-string">"Anandhu"</span></span><span>, </span><span><span class="hljs-attr">permanent</span></span><span>: </span><span><span class="hljs-literal">true</span></span><span> })
</span></span></code></div></div></pre>
<p data-start="3538" data-end="3554">Restart MongoDB:</p>
<pre class="overflow-visible! px-0!" data-start="3556" data-end="3610"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>mongod --config /Users/anandhu/mongod.conf
</span></span></code></div></div></pre>
<p data-start="3612" data-end="3635">Data will still exist ✅</p>
<hr data-start="3637" data-end="3640">
<h2 data-start="3642" data-end="3660">🛑 Stop MongoDB</h2>
<p data-start="3662" data-end="3668">Press:</p>
<pre class="overflow-visible! px-0!" data-start="3669" data-end="3685"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-built_in">CTRL</span></span><span> + C
</span></span></code></div></div></pre>
<hr data-start="3687" data-end="3690">
<h2 data-start="3692" data-end="3721">📂 Important Paths Summary</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Purpose | Path
-- | --
MongoDB Binary | /usr/local/bin/mongod
Config File | /Users/anandhu/mongod.conf
Data Directory | /Users/anandhu/mongodb-data
Log File | /Users/anandhu/mongodb-data/mongod.log

</div></div>
<hr data-start="3958" data-end="3961">
<h2 data-start="3963" data-end="3978">✅ Conclusion</h2>
<ul data-start="3980" data-end="4194">
<li data-start="3980" data-end="4015">
<p data-start="3982" data-end="4015">MongoDB is installed <strong data-start="4003" data-end="4015">manually</strong></p>
</li>
<li data-start="4016" data-end="4063">
<p data-start="4018" data-end="4063">Configuration is <strong data-start="4035" data-end="4063">explicit and transparent</strong></p>
</li>
<li data-start="4064" data-end="4088">
<p data-start="4066" data-end="4088">Data is <strong data-start="4074" data-end="4088">persistent</strong></p>
</li>
<li data-start="4089" data-end="4132">
<p data-start="4091" data-end="4132">GUI (Compass) and CLI (mongosh) both work</p>
</li>
<li data-start="4133" data-end="4194">
<p data-start="4135" data-end="4194">Suitable for learning, development, and debugging internals</p></li></ul>
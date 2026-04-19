<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Usage</h1>
<h2>Running it</h2>
<h3>Easiest — double-click the .exe</h3>
<ol>
<li>Download <code>CaptainsChest-v*.zip</code> from the <a href="https://github.com/1r0nch3f/Windrose-Captain-Chest/releases/latest">latest release</a></li>
<li>Extract anywhere (right-click → Extract All)</li>
<li>Double-click <code>CaptainsChest.exe</code></li>
</ol>
<p>On the <strong>first run</strong>, Windows will show a couple of prompts. These are normal for unsigned community tools:</p>
<ol>
<li><strong>SmartScreen</strong>: "Windows protected your PC" → click <strong>More info</strong> → <strong>Run anyway</strong></li>
<li><strong>UAC</strong>: "Do you want to allow this app to make changes?" → <strong>Yes</strong> (admin is needed for full firewall and event log access)</li>
</ol>
<p>You'll see the ASCII banner, then a menu.</p>
<h3>Alternative — run the .ps1 directly</h3>
<p>If you'd rather skip the compiled exe and run the PowerShell script yourself:</p>
<pre><code class="language-powershell">powershell -ExecutionPolicy Bypass -File .\CaptainsChest.ps1
</code></pre>
<p>The source script is in the same zip as the exe. Feel free to open it in Notepad and read every line before running — that's the point of shipping both.</p>
<h2>Picking a mode</h2>
<p>When you run the Chest you'll be asked:</p>
<pre><code>Chart yer course, Captain:
  1. Full voyage  - ship, shore, and sound out a distant port
  2. Quick sweep  - ship info and a quick port test
  3. Stay ashore  - ship and shore only, no remote soundings
</code></pre>
<p>Here's what each one does and when to pick it:</p>
<h3>Mode 1 — Full voyage</h3>
<p><strong>Time: ~45-90 seconds</strong></p>
<p>Does everything: hardware check, Seaworthy spec comparison, local network, public IP, game install detection, file salvage, firewall check, process list, crash log scan, baseline connectivity tests (Steam/Cloudflare/Google), <strong>plus a remote server test</strong> — it'll ask for an IP or hostname and a port, then ping it, TCP test it, probe the Windrose port presets, and tracert to it.</p>
<p><strong>Pick this when:</strong> you're troubleshooting a connection issue to a specific server and need the full picture.</p>
<h3>Mode 2 — Quick sweep</h3>
<p><strong>Time: ~20-30 seconds</strong></p>
<p>Everything from Mode 1 <em>except</em> baseline tests, port preset scanning, and tracert. Just runs a single TCP port test against the IP/port you provide.</p>
<p><strong>Pick this when:</strong> you know your own network and the target server are generally fine, and just want to verify you can hit a specific port without waiting for the slower tests.</p>
<h3>Mode 3 — Stay ashore</h3>
<p><strong>Time: ~15-25 seconds</strong></p>
<p>No remote testing at all. Hardware, local network, game detection, firewall, processes, crashes — then stops. Doesn't ask for a server IP.</p>
<p><strong>Pick this when:</strong> you want the hardware and spec report but don't care about network diagnostics. Also the right choice if you're testing the tool itself.</p>
<h2>Running without prompts (scripted)</h2>
<p>All three modes accept command-line parameters so you can run without any interaction:</p>
<pre><code class="language-powershell">.\CaptainsChest.exe -Mode Full -ServerIP 1.2.3.4 -ServerPort 7777 -NoPause
.\CaptainsChest.exe -Mode LocalOnly -NoPause
.\CaptainsChest.exe -Mode Full -ServerIP crew.example.com -SkipTraceRoute -NoPause -Redact
</code></pre>
<h3>Full parameter list</h3>

Parameter | What it does | Default
-- | -- | --
-OutputPath | Where to put the report folder | Desktop\WindroseCaptainChest
-ServerIP | Server to test (IP or hostname) | prompted
-ServerPort | Port to test | 7777
-Mode | Full, Quick, or LocalOnly | prompted
-SkipTraceRoute | Skip tracert to save ~30 seconds | off
-SkipNetworkTests | Skip all remote tests including public IP | off
-NoPause | Don't wait for Enter at the end | off
-Redact | Auto-create redacted copy without prompting | off
-NoRedactPrompt | Skip the redacted prompt entirely | off


<h2>After the run — the redacted version</h2>
<p>At the end of every run, you'll be asked:</p>
<pre><code>Create redacted copy? (Y/n)
</code></pre>
<p>Say <strong>yes</strong>. The Chest will generate two extra files — <code>CaptainsLog_REDACTED.txt</code> and <code>CaptainsLog_REDACTED.md</code> — with personal data replaced by <code>&lt;REDACTED_*&gt;</code> placeholders while keeping all the diagnostic data.</p>
<p><strong>When asking for help in Discord or forums, post the redacted version.</strong> It hides your hostname, username, public IP, MAC addresses, and file paths — while keeping everything a helper actually needs to diagnose your issue.</p>
<h3>What's redacted</h3>
<p>Hostname, username (even inside file paths), public IPv4/IPv6 addresses, MAC addresses, DHCPv6 DUID, local host IPs (keeps network shape like <code>192.168.1.&lt;REDACTED_HOST&gt;</code> so gateway structure is still visible), DHCP lease timestamps, user profile paths.</p>
<h3>What stays (because it's diagnostically important)</h3>
<p>OS version, hardware details, Seaworthy findings, GPU driver versions, port test results, firewall states, Steam/Windrose process names, VC++ runtime list, install drive layout (so helpers can see "ah, their install is on F: which is an SSD"), well-known public DNS servers (1.1.1.1, 8.8.8.8).</p>
<p>Always glance at the redacted file in Notepad before posting. Regex scrubbing is good but not perfect.</p>
<h2>Where the output goes</h2>
<p>Every run creates a timestamped folder at:</p>
<pre><code>%USERPROFILE%\Desktop\WindroseCaptainChest\yyyy-MM-dd_HH-mm-ss\
</code></pre>
<p>The folder is also zipped next to itself. For Discord, either:</p>
<ul>
<li>Drop the zip into a <code>#tech-support</code> channel, OR</li>
<li>Copy-paste the contents of <code>CaptainsLog_REDACTED.md</code> directly into chat</li>
</ul></body></html><!--EndFragment-->
</body>
</html># 🧭 Usage

## Running it

### Easiest — double-click the .exe

1. Download `CaptainsChest-v*.zip` from the [[latest release](https://github.com/1r0nch3f/Windrose-Captain-Chest/releases/latest)](https://github.com/1r0nch3f/Windrose-Captain-Chest/releases/latest)
2. Extract anywhere (right-click → Extract All)
3. Double-click `CaptainsChest.exe`

On the **first run**, Windows will show a couple of prompts. These are normal for unsigned community tools:

1. **SmartScreen**: "Windows protected your PC" → click **More info** → **Run anyway**
2. **UAC**: "Do you want to allow this app to make changes?" → **Yes** (admin is needed for full firewall and event log access)

You'll see the ASCII banner, then a menu.

### Alternative — run the .ps1 directly

If you'd rather skip the compiled exe and run the PowerShell script yourself:

```powershell
powershell -ExecutionPolicy Bypass -File .\CaptainsChest.ps1
```

The source script is in the same zip as the exe. Feel free to open it in Notepad and read every line before running — that's the point of shipping both.

## Picking a mode

When you run the Chest you'll be asked:

```
Chart yer course, Captain:
  1. Full voyage  - ship, shore, and sound out a distant port
  2. Quick sweep  - ship info and a quick port test
  3. Stay ashore  - ship and shore only, no remote soundings
```

Here's what each one does and when to pick it:

### Mode 1 — Full voyage
**Time: ~45-90 seconds**

Does everything: hardware check, Seaworthy spec comparison, local network, public IP, game install detection, file salvage, firewall check, process list, crash log scan, baseline connectivity tests (Steam/Cloudflare/Google), **plus a remote server test** — it'll ask for an IP or hostname and a port, then ping it, TCP test it, probe the Windrose port presets, and tracert to it.

**Pick this when:** you're troubleshooting a connection issue to a specific server and need the full picture.

### Mode 2 — Quick sweep
**Time: ~20-30 seconds**

Everything from Mode 1 *except* baseline tests, port preset scanning, and tracert. Just runs a single TCP port test against the IP/port you provide.

**Pick this when:** you know your own network and the target server are generally fine, and just want to verify you can hit a specific port without waiting for the slower tests.

### Mode 3 — Stay ashore
**Time: ~15-25 seconds**

No remote testing at all. Hardware, local network, game detection, firewall, processes, crashes — then stops. Doesn't ask for a server IP.

**Pick this when:** you want the hardware and spec report but don't care about network diagnostics. Also the right choice if you're testing the tool itself.

## Running without prompts (scripted)

All three modes accept command-line parameters so you can run without any interaction:

```powershell
.\CaptainsChest.exe -Mode Full -ServerIP 1.2.3.4 -ServerPort 7777 -NoPause
.\CaptainsChest.exe -Mode LocalOnly -NoPause
.\CaptainsChest.exe -Mode Full -ServerIP crew.example.com -SkipTraceRoute -NoPause -Redact
```

### Full parameter list

| Parameter | What it does | Default |
|---|---|---|
| `-OutputPath` | Where to put the report folder | `Desktop\WindroseCaptainChest` |
| `-ServerIP` | Server to test (IP or hostname) | prompted |
| `-ServerPort` | Port to test | `7777` |
| `-Mode` | `Full`, `Quick`, or `LocalOnly` | prompted |
| `-SkipTraceRoute` | Skip tracert to save ~30 seconds | off |
| `-SkipNetworkTests` | Skip all remote tests including public IP | off |
| `-NoPause` | Don't wait for Enter at the end | off |
| `-Redact` | Auto-create redacted copy without prompting | off |
| `-NoRedactPrompt` | Skip the redacted prompt entirely | off |

## After the run — the redacted version

At the end of every run, you'll be asked:

```
Create redacted copy? (Y/n)
```

Say **yes**. The Chest will generate two extra files — `CaptainsLog_REDACTED.txt` and `CaptainsLog_REDACTED.md` — with personal data replaced by `<REDACTED_*>` placeholders while keeping all the diagnostic data.

**When asking for help in Discord or forums, post the redacted version.** It hides your hostname, username, public IP, MAC addresses, and file paths — while keeping everything a helper actually needs to diagnose your issue.

### What's redacted

Hostname, username (even inside file paths), public IPv4/IPv6 addresses, MAC addresses, DHCPv6 DUID, local host IPs (keeps network shape like `192.168.1.<REDACTED_HOST>` so gateway structure is still visible), DHCP lease timestamps, user profile paths.

### What stays (because it's diagnostically important)

OS version, hardware details, Seaworthy findings, GPU driver versions, port test results, firewall states, Steam/Windrose process names, VC++ runtime list, install drive layout (so helpers can see "ah, their install is on F: which is an SSD"), well-known public DNS servers (1.1.1.1, 8.8.8.8).

Always glance at the redacted file in Notepad before posting. Regex scrubbing is good but not perfect.

## Where the output goes

Every run creates a timestamped folder at:

```
%USERPROFILE%\Desktop\WindroseCaptainChest\yyyy-MM-dd_HH-mm-ss\
```

The folder is also zipped next to itself. For Discord, either:
- Drop the zip into a `#tech-support` channel, OR
- Copy-paste the contents of `CaptainsLog_REDACTED.md` directly into chat
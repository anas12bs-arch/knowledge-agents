---
title: "Undocumented credits Easter egg in Windows NT 4.0's AVI driver (mciavi32.dll)"
url: "https://news.ycombinator.com/item?id=50983558"
source: "hackernews"
category: "news"
tags: ["hackernews", "tech-news"]
date: "2026-12-21T02:46:20Z"
metadata:
  score: "48"
---

# Undocumented credits Easter egg in Windows NT 4.0's AVI driver (mciavi32.dll)

> Source: hackernews | Category: news | 2026-12-21T02:46:20Z

Score: 48 | Comments: 6

Windows NT 4.0&#x27;s AVI playback driver, mciavi32.dll (the Video for Windows MCI driver that powers mplay32.exe and basically anything else that plays AVI through MCI), has a hidden credits screen. I couldn&#x27;t find this documented on standard Easter egg indexes.<p>See it in action (GIF): https:&#x2F;&#x2F;i.imgur.com&#x2F;lMyhlc7.gif<p>To trigger it, play an AVI file in MCI&#x27;s default playback window (e.g., mplay32.exe, File&gt;Open&gt;[Whatever file, WINNT\clock.avi will suffice]). Then, left-click the viewport 8 times, grouped 2-4-2:<p>click click ... click click click click ... click click<p>Clicks within a group must be under 300ms apart, and the two pauses must be between 500ms and 1500ms. This spells out &quot;AVI&quot; (.- ...- ..) in morse code. Only the gaps are timed, so the dots and dashes don&#x27;t matter.<p>The video stops, then the credits scroll up over a black background with rainbow-coloured text.<p>Tested on Windows NT 4.0 Build 1381, service pack 6.<p>mciavi32.dll 4.00, linked 1999-02-23, 90,896 bytes
SHA-256 92f7c51a42b9c5b2dd478de6737c3d6093e96f4cec33653df50a629732c2c1c1
Resource MMSCR&#x2F;MMS is 1,100 bytes in the build I have
Arrays are at file offsets 0x108C0 &#x2F; 0x108E0
Click check is at file offset 0xCB1E (VA 0x7641CB1E)<p>To test this on your own copy:<p>1. Locate the DLL. On an installed system, it&#x27;s %SystemRoot%\system32\MCIAVI32.DLL. On the install CD, it&#x27;s compressed as \I386\MCIAVI32.DL_ (use command &quot;expand MCIAVI32.DL_ mciavi32.dll&quot; to decompress).<p>2. Check the resource (no disassembler needed). The credits sit in a custom resource of type &quot;MMSCR&quot;, name &quot;MMS&quot;, XOR-encrypted with a running key, 0x80 | (i &amp; 0x7f). With Python and pefile (pip install pefile):<p><pre><code>   python -c &quot;import pefile,sys;p=pefile.PE(sys.argv[1]);t=[e for e in p.DIRECTORY_ENTRY_RESOURCE.entries if str(e.name)==&#x27;MMSCR&#x27;][0];l=t.directory.entries[0].directory.entries[0].data.struct;d=p.get_data(l.OffsetToData,l.Size);print(bytes(b^(128|i&amp;127) for i,b in enumerate(d)).split(b&#x27;@&#x27;)[0].decode(&#x27;latin1&#x27;))&quot; MCIAVI32.DLL

   If you don&#x27;t have the pefile, extract it with a tool like Resource Hacker as MMS.bin instead and run:

   python -c &quot;import sys;print(bytes(b^(128|i&amp;127) for i,b in enumerate(open(sys.argv[1],&#x27;rb&#x27;).read())).split(b&#x27;@&#x27;)[0].decode(&#x27;latin1&#x27;))&quot; MMS.bin
</code></pre>
3. The click gaps are defined in two arrays of seven DWORDs in .data. 300,1500,300,300,300,1500,300 (upper) and 0,500,0,0,0,500,0 (lower). The WM_LBUTTONDOWN case of the playback window&#x27;s procedure calls timeGetTime, checks the gap against both arrays, counts to 7, stops playback, and calls the routine that loads L&quot;MMSCR&quot;.<p>If anyone has seen this before, let me know in the comments.

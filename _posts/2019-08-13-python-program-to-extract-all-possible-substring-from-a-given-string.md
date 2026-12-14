---
layout: post
title: "Python program to extract all possible Substring from a given String"
date: 2019-08-13T00:23:00.001+05:30
tags:
  - "python"
  - "python programming"
---

<br />
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly --><!-- HTML generated using hilite.me -->
<div style="background: #ffffff; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
<table><tbody>
<tr><td><pre style="line-height: 125%; margin: 0;"> 1
 2
 3
 4
 5
 6
 7
 8
 9
10</pre>
</td><td><pre style="line-height: 125%; margin: 0;">s<span style="color: #333333;">=</span><span style="color: #007020;">input</span>("Enter the String-&gt;")
subs<span style="color: #333333;">=</span>[]
<span style="color: #008800; font-weight: bold;">for</span> i <span style="color: black; font-weight: bold;">in</span> <span style="color: #007020;">range</span>(<span style="color: #0000dd; font-weight: bold;">1</span>,<span style="color: #007020;">len</span>(s)<span style="color: #333333;">+</span><span style="color: #0000dd; font-weight: bold;">1</span>):
    <span style="color: #008800; font-weight: bold;">for</span> k <span style="color: black; font-weight: bold;">in</span> <span style="color: #007020;">range</span>(<span style="color: #0000dd; font-weight: bold;">1</span>,i<span style="color: #333333;">+</span><span style="color: #0000dd; font-weight: bold;">1</span>):
        j<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">0</span>
        <span style="color: #008800; font-weight: bold;">while</span> (j<span style="color: #333333;">+</span>k)<span style="color: #333333;">&lt;=</span><span style="color: #007020;">len</span>(s):
            <span style="color: #008800; font-weight: bold;">if</span> s[j:k<span style="color: #333333;">+</span>j] <span style="color: black; font-weight: bold;">not</span> <span style="color: black; font-weight: bold;">in</span> subs:
                subs<span style="color: #333333;">.</span>append(s[j:k<span style="color: #333333;">+</span>j])
            j<span style="color: #333333;">+=</span><span style="color: #0000dd; font-weight: bold;">1</span>
<span style="color: #008800; font-weight: bold;">print</span>(subs)
</pre>
</td></tr>
</tbody></table>
</div>
<br />
<br />
Input: vastgk<br />
Output:&nbsp;['v', 'a', 's', 't', 'g', 'k', 'va', 'as', 'st', 'tg', 'gk', 'vas', 'ast', 'stg', 'tgk', 'vast', 'astg', 'stgk', 'vastg', 'astgk', 'vastgk']<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

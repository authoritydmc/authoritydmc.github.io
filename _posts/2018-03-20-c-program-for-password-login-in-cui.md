---
layout: post
title: "C Program for Password Login IN CUI"
date: 2018-03-20T22:01:00.000+05:30
tags:
  - "beginner programming"
  - "c"
  - "Programming(html"
---

<!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><table><tr><td><pre style="margin: 0; line-height: 125%"> 1
 2
 3
 4
 5
 6
 7
 8
 9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #557799">#include &lt;stdio.h&gt;</span>
<span style="color: #333399; font-weight: bold">char</span> str;
<span style="color: #333399; font-weight: bold">char</span> passwd[<span style="color: #0000DD; font-weight: bold">100</span>];
<span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">main</span>()
{

    <span style="color: #333399; font-weight: bold">int</span> i<span style="color: #333333">=</span><span style="color: #0000DD; font-weight: bold">0</span>,j;
    printf(<span style="background-color: #fff0f0">&quot;Enter the text now </span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">&quot;</span>);
            <span style="color: #008800; font-weight: bold">while</span>((str<span style="color: #333333">=</span>getch())<span style="color: #333333">!=</span><span style="color: #0044DD">&#39;\r&#39;</span>)
            {
                    <span style="color: #008800; font-weight: bold">if</span> (str<span style="color: #333333">==</span><span style="color: #0044DD">&#39;\b&#39;</span>){ <span style="color: #888888">// if a backspace key is used then go back</span>
                    printf(<span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\b</span><span style="background-color: #fff0f0"> </span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\b</span><span style="background-color: #fff0f0">&quot;</span>);
                    i<span style="color: #333333">--</span>;
                }
            <span style="color: #008800; font-weight: bold">else</span>{
                    passwd[i<span style="color: #333333">++</span>]<span style="color: #333333">=</span>str;
                    printf(<span style="background-color: #fff0f0">&quot;*&quot;</span>); <span style="color: #888888">// hide the password</span>
                }
            }


    printf(<span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">Finished &quot;</span>);

    printf(<span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">Your password is -&gt;&quot;</span>);
    <span style="color: #008800; font-weight: bold">for</span>( j<span style="color: #333333">=</span><span style="color: #0000DD; font-weight: bold">0</span>;j<span style="color: #333333">&lt;</span>i;j<span style="color: #333333">++</span>)
        printf(<span style="background-color: #fff0f0">&quot;%c&quot;</span>,passwd[j]);
    getch();
}
</pre></td></tr></table></div>
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

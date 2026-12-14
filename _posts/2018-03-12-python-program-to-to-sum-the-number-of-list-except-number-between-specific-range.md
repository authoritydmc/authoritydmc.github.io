---
layout: post
title: "python program to to sum the number of list except number between specific range"
date: 2018-03-12T19:51:00.000+05:30
tags:
  - "python programming"
---

<br />
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<!-- HTML generated using hilite.me --><div style="background: #f0f0f0; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><table><tr><td><pre style="margin: 0; line-height: 125%"> 1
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
18</pre></td><td><pre style="margin: 0; line-height: 125%">lst<span style="color: #666666">=</span><span style="color: #007020">list</span>(<span style="color: #007020">map</span>(<span style="color: #007020">int</span>,<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter number seperated by space &quot;</span>)<span style="color: #666666">.</span>split()))
s<span style="color: #666666">=</span><span style="color: #40a070">0</span>
<span style="color: #007020; font-weight: bold">try</span>:
    in6<span style="color: #666666">=</span>lst<span style="color: #666666">.</span>index(<span style="color: #40a070">6</span>)
    in7<span style="color: #666666">=</span>lst<span style="color: #666666">.</span>index(<span style="color: #40a070">7</span>)
<span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
    in6<span style="color: #666666">=</span><span style="color: #40a070">1</span>;in7<span style="color: #666666">=</span><span style="color: #40a070">0</span>
    
<span style="color: #007020; font-weight: bold">if</span> in6<span style="color: #666666">&lt;</span>in7:
    
    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span> (in6):
        s<span style="color: #666666">+=</span>lst[i]
    <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span> ((in7<span style="color: #666666">+</span><span style="color: #40a070">1</span>),<span style="color: #007020">len</span>(lst)):
        s<span style="color: #666666">+=</span>lst[j]
<span style="color: #007020; font-weight: bold">else</span> :
    s<span style="color: #666666">=</span><span style="color: #007020">sum</span>(lst)
<span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;sum=&quot;</span>,s)        
        
</pre></td></tr></table></div>

<br />
<script src="//onlinegdb.com/embed/js/H1fqab4tz?theme=dark"></script>
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

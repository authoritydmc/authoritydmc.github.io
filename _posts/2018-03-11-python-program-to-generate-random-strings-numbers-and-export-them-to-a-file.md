---
layout: post
title: "python program to generate random strings,numbers and export them to a file"
date: 2018-03-11T16:57:00.000+05:30
tags:
  - "python programming"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<!-- HTML generated using hilite.me --><br />
<div style="background: #f0f0f0; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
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
28</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #60a0b0; font-style: italic;">#!/usr/bin/env python3</span>
<span style="color: #60a0b0; font-style: italic;"># -*- coding: utf-8 -*-</span>
<span style="color: #4070a0; font-style: italic;">"""</span>
<span style="color: #4070a0; font-style: italic;">Created on Sun Mar 11 16:03:44 2018</span>

<span style="color: #4070a0; font-style: italic;">@author: beast</span>
<span style="color: #4070a0; font-style: italic;">"""</span>
<span style="color: #007020; font-weight: bold;">from</span> <span style="color: #0e84b5; font-weight: bold;">random</span> <span style="color: #007020; font-weight: bold;">import</span> <span style="color: #666666;">*</span>
file_limit<span style="color: #666666;">=</span><span style="color: #40a070;">50000</span> <span style="color: #60a0b0; font-style: italic;">#a file with (size) number of characters </span>

<span style="color: #007020; font-weight: bold;">with</span> <span style="color: #007020;">open</span> (<span style="color: #4070a0;">"random.txt"</span>,<span style="color: #4070a0;">"w"</span>) <span style="color: #007020; font-weight: bold;">as</span> <span style="color: #007020;">file</span> :
    <span style="color: #007020; font-weight: bold;">for</span> i <span style="color: #007020; font-weight: bold;">in</span> <span style="color: #007020;">range</span> (file_limit):   
        start<span style="color: #666666;">=</span>choice([<span style="color: #40a070;">48</span>,<span style="color: #40a070;">65</span>,<span style="color: #40a070;">97</span>]) <span style="color: #60a0b0; font-style: italic;">#make choice among three group i.e whether new character should be a digit ,uppercase or lowercase character </span>
        end<span style="color: #666666;">=</span><span style="color: #40a070;">0</span> <span style="color: #60a0b0; font-style: italic;">#initialize end with 0</span>
        <span style="color: #007020; font-weight: bold;">if</span> start<span style="color: #666666;">==</span><span style="color: #40a070;">48</span>:end<span style="color: #666666;">=</span><span style="color: #40a070;">58</span> <span style="color: #60a0b0; font-style: italic;"># deicde end point </span>
        <span style="color: #007020; font-weight: bold;">elif</span> start<span style="color: #666666;">==</span><span style="color: #40a070;">65</span>:end<span style="color: #666666;">=</span><span style="color: #40a070;">91</span>
        <span style="color: #007020; font-weight: bold;">else</span>:end<span style="color: #666666;">=</span><span style="color: #40a070;">123</span>
        
        breakrnd<span style="color: #666666;">=</span>randint(<span style="color: #40a070;">0</span>,<span style="color: #40a070;">2</span>)
        breakrnd2<span style="color: #666666;">=</span>randint(<span style="color: #40a070;">0</span>,<span style="color: #40a070;">2</span>)
        breakrnd3<span style="color: #666666;">=</span>randint(<span style="color: #40a070;">0</span>,<span style="color: #40a070;">2</span>)
        breakrnd4<span style="color: #666666;">=</span>randint(<span style="color: #40a070;">0</span>,<span style="color: #40a070;">2</span>)
        rand<span style="color: #666666;">=</span>randrange(start,end)<span style="color: #60a0b0; font-style: italic;">#now select any character from given range  </span>
        <span style="color: #007020;">file</span><span style="color: #666666;">.</span>write(<span style="color: #4070a0;">"{0:c}"</span><span style="color: #666666;">.</span>format(rand)) <span style="color: #60a0b0; font-style: italic;"># writing character obtained from ascii code ...</span>
        <span style="color: #007020; font-weight: bold;">if</span> breakrnd<span style="color: #666666;">*</span>breakrnd2<span style="color: #666666;">*</span>breakrnd3<span style="color: #666666;">*</span>breakrnd4<span style="color: #666666;">==</span><span style="color: #40a070;">1</span> : <span style="color: #60a0b0; font-style: italic;"># random places inserting breaks eg a new line or etc</span>
            brk<span style="color: #666666;">=</span>choice([<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">"</span>,<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\t</span><span style="color: #4070a0;">"</span>,<span style="color: #4070a0;">" "</span>])
            <span style="color: #007020;">file</span><span style="color: #666666;">.</span>write(brk)
          
</pre>
</td></tr>
</tbody></table>
</div>
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

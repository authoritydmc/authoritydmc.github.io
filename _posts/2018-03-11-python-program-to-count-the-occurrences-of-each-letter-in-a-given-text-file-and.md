---
layout: post
title: "Python Program to Count the Occurrences of Each letter in a Given text file and write output to a file"
date: 2018-03-11T18:07:00.000+05:30
tags:
  - "python programming"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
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
<span style="color: #4070a0; font-style: italic;">Created on Sun Mar 11 16:59:37 2018</span>

<span style="color: #4070a0; font-style: italic;">@author: beast</span>

<span style="color: #4070a0; font-style: italic;">"""</span>
total<span style="color: #666666;">=</span><span style="color: #40a070;">0</span>
file_name<span style="color: #666666;">=</span><span style="color: #4070a0;">"random.txt"</span> <span style="color: #60a0b0; font-style: italic;">#text filename of which letter frequency has to be obtained</span>
alphabet <span style="color: #666666;">=</span> <span style="color: #4070a0;">"abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"</span> <span style="color: #60a0b0; font-style: italic;"># a simple string containing letter which frequency has to be calculated </span>
freq_dict <span style="color: #666666;">=</span> { letter : <span style="color: #40a070;">0</span> <span style="color: #007020; font-weight: bold;">for</span> letter <span style="color: #007020; font-weight: bold;">in</span> alphabet } <span style="color: #60a0b0; font-style: italic;"># dict comprehesnion and initialization all key with 0</span>
s<span style="color: #666666;">=</span><span style="color: #007020;">open</span>(file_name,<span style="color: #4070a0;">"r"</span>)
<span style="color: #007020;">str</span><span style="color: #666666;">=</span>s<span style="color: #666666;">.</span>read() <span style="color: #60a0b0; font-style: italic;"># get all the content </span>
<span style="color: #007020; font-weight: bold;">for</span> letter <span style="color: #007020; font-weight: bold;">in</span> <span style="color: #007020;">str</span>: <span style="color: #60a0b0; font-style: italic;"># getting each character </span>
   <span style="color: #007020; font-weight: bold;">if</span> letter <span style="color: #007020; font-weight: bold;">in</span> alphabet: <span style="color: #60a0b0; font-style: italic;">#if it belong to alphabet group then only count </span>
       freq_dict[letter] <span style="color: #666666;">+=</span> <span style="color: #40a070;">1</span>
       total<span style="color: #666666;">+=</span><span style="color: #40a070;">1</span> <span style="color: #60a0b0; font-style: italic;"># increase the count </span>
s<span style="color: #666666;">.</span>close()       <span style="color: #60a0b0; font-style: italic;"># close reading of input file </span>
output<span style="color: #666666;">=</span><span style="color: #007020;">open</span>(<span style="color: #4070a0;">"Letter_frquency_outpput_generated.txt"</span>,<span style="color: #4070a0;">"w"</span>) <span style="color: #60a0b0; font-style: italic;">#creeate a file to store the result</span>
<span style="color: #007020; font-weight: bold;">for</span> letter <span style="color: #007020; font-weight: bold;">in</span> alphabet: 
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"{} frequency ={:&gt;5} </span><span style="color: #4070a0; font-weight: bold;">\t</span><span style="color: #4070a0;"> percentage ={:.4f} %"</span><span style="color: #666666;">.</span>format(letter,freq_dict[letter],(freq_dict[letter]<span style="color: #666666;">/</span>total)<span style="color: #666666;">*</span><span style="color: #40a070;">100</span>))
    output<span style="color: #666666;">.</span>write(<span style="color: #4070a0;">"{} frequency ={:&gt;5} </span><span style="color: #4070a0; font-weight: bold;">\t</span><span style="color: #4070a0;"> percentage ={:.4f} %"</span><span style="color: #666666;">.</span>format(letter,freq_dict[letter],(freq_dict[letter]<span style="color: #666666;">/</span>total)<span style="color: #666666;">*</span><span style="color: #40a070;">100</span>))
    
    
output<span style="color: #666666;">.</span>close()    <span style="color: #60a0b0; font-style: italic;">#done writing to the file ...bingo </span>
 
    
</pre>
</td></tr>
</tbody></table>
</div>
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

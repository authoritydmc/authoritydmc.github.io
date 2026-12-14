---
layout: post
title: "python program get union of two list (program to get A union B ) list method ."
date: 2018-03-16T18:41:00.000+05:30
tags:
  - "python programming"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<!-- HTML generated using hilite.me --><br />
<div style="background: #f0f0f0; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
<br />
<table><tbody>
<tr><td><pre style="line-height: 125%; margin: 0;"></pre>
<pre style="line-height: 125%; margin: 0;"> 1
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
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #60a0b0; font-style: italic;">#!/usr/bin/env python3</span>
<span style="color: #60a0b0; font-style: italic;"># -*- coding: utf-8 -*-</span>
<span style="color: #4070a0; font-style: italic;">"""</span>
<span style="color: #4070a0; font-style: italic;">Created on Fri Mar 16 17:08:52 2018</span>

<span style="color: #4070a0; font-style: italic;">@author: beast</span>
<span style="color: #4070a0; font-style: italic;">"""</span>
<span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">version1</span>():
    
    a<span style="color: #666666;">=</span>[<span style="color: #4070a0;">'a'</span>,<span style="color: #4070a0;">'b'</span>,<span style="color: #4070a0;">'c'</span>,<span style="color: #4070a0;">'d'</span>,<span style="color: #4070a0;">'e'</span>] <span style="color: #60a0b0; font-style: italic;"># list 1 </span>
    b<span style="color: #666666;">=</span>[<span style="color: #4070a0;">'a'</span>,<span style="color: #4070a0;">'b'</span>,<span style="color: #4070a0;">'c'</span>,<span style="color: #4070a0;">'d'</span>,<span style="color: #4070a0;">'e'</span>,<span style="color: #4070a0;">'f'</span>,<span style="color: #4070a0;">'g'</span>,<span style="color: #4070a0;">'h'</span>] <span style="color: #60a0b0; font-style: italic;"># list 2</span>
    c<span style="color: #666666;">=</span>[k <span style="color: #007020; font-weight: bold;">for</span> k <span style="color: #007020; font-weight: bold;">in</span> (a)<span style="color: #007020; font-weight: bold;">if</span> (k <span style="color: #007020; font-weight: bold;">in</span> (a) <span style="color: #007020; font-weight: bold;">and</span> k <span style="color: #007020; font-weight: bold;">not</span> <span style="color: #007020; font-weight: bold;">in</span> (b))] <span style="color: #60a0b0; font-style: italic;"># include unique item from list 1 : items are (list1-list2)(set thoery)</span>
    d<span style="color: #666666;">=</span>[l <span style="color: #007020; font-weight: bold;">for</span> l <span style="color: #007020; font-weight: bold;">in</span> (b) <span style="color: #007020; font-weight: bold;">if</span> l <span style="color: #007020; font-weight: bold;">in</span> (a ) <span style="color: #007020; font-weight: bold;">and</span> l <span style="color: #007020; font-weight: bold;">in</span> (b) <span style="color: #007020; font-weight: bold;">or</span> (l <span style="color: #007020; font-weight: bold;">not</span> <span style="color: #007020; font-weight: bold;">in</span> (a) <span style="color: #007020; font-weight: bold;">and</span> l <span style="color: #007020; font-weight: bold;">in</span> (b))] <span style="color: #60a0b0; font-style: italic;">#include all the comman from list 1 and unique from list 2 </span>
    lst<span style="color: #666666;">=</span>c<span style="color: #666666;">+</span>d <span style="color: #60a0b0; font-style: italic;"># append above two comprehensed list to get union of list1 U list2</span>
    lst<span style="color: #666666;">.</span>sort() <span style="color: #60a0b0; font-style: italic;"># not neccessay but makes list easy to understand (sorting in ascending order )</span>
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">a="</span>,a)
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">b="</span>,b)
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">union="</span>,lst)
    <span style="color: #007020; font-weight: bold;">return</span> lst <span style="color: #60a0b0; font-style: italic;"># make it easy to import and use e.g import union_beast.py and then call union_beast.version1() it will return this union of list </span>
    
<span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">version2</span>():

    a<span style="color: #666666;">=</span>[<span style="color: #4070a0;">'a'</span>,<span style="color: #4070a0;">'b'</span>,<span style="color: #4070a0;">'c'</span>,<span style="color: #4070a0;">'d'</span>,<span style="color: #4070a0;">'e'</span>] <span style="color: #60a0b0; font-style: italic;"># list 1 </span>
    b<span style="color: #666666;">=</span>[<span style="color: #4070a0;">'d'</span>,<span style="color: #4070a0;">'e'</span>,<span style="color: #4070a0;">'f'</span>,<span style="color: #4070a0;">'g'</span>,<span style="color: #4070a0;">'h'</span>] <span style="color: #60a0b0; font-style: italic;"># list 2</span>
    c<span style="color: #666666;">=</span>[]
    <span style="color: #007020; font-weight: bold;">for</span> k <span style="color: #007020; font-weight: bold;">in</span> <span style="color: #007020;">range</span> (<span style="color: #007020;">max</span>(<span style="color: #007020;">len</span>(a),<span style="color: #007020;">len</span>(b))):<span style="color: #60a0b0; font-style: italic;"># max return maximum number among two or more number so we iterate over max of length of both the list </span>
        <span style="color: #007020; font-weight: bold;">if</span> k <span style="color: #666666;">&lt;</span><span style="color: #007020;">len</span>(a) <span style="color: #007020; font-weight: bold;">and</span> a[k] <span style="color: #007020; font-weight: bold;">not</span> <span style="color: #007020; font-weight: bold;">in</span> (b) : <span style="color: #60a0b0; font-style: italic;"># if length of a is greater than current indexing and  element at kth index is not present in list b (ie get List1-list 2 item) </span>
            c<span style="color: #666666;">.</span>append(a[k]) <span style="color: #60a0b0; font-style: italic;"># if item is unique to list  1 then append to result list (here c)</span>
        <span style="color: #007020; font-weight: bold;">if</span>  k <span style="color: #666666;">&lt;</span><span style="color: #007020;">len</span>(b) <span style="color: #007020; font-weight: bold;">and</span> b[k] <span style="color: #007020; font-weight: bold;">not</span> <span style="color: #007020; font-weight: bold;">in</span> (a) :<span style="color: #60a0b0; font-style: italic;"># same as above logic but here we get item unique to list 2 (here list b)</span>
            c<span style="color: #666666;">.</span>append(b[k]) <span style="color: #60a0b0; font-style: italic;"># same append to result list (here c)</span>
        <span style="color: #007020; font-weight: bold;">if</span> k <span style="color: #666666;">&lt;</span><span style="color: #007020;">len</span>(b) <span style="color: #007020; font-weight: bold;">and</span> b[k] <span style="color: #007020; font-weight: bold;">in</span> (a) : <span style="color: #60a0b0; font-style: italic;"># now add the comman item to list (this is vital step as we only add only one instance of item that are both present in list 1 and list 2) eg if 2 is present in list 1 and list 2 we add only one 2 to result list </span>
            c<span style="color: #666666;">.</span>append(b[k]) <span style="color: #60a0b0; font-style: italic;"># append to result list (here c)</span>
    c<span style="color: #666666;">.</span>sort()        <span style="color: #60a0b0; font-style: italic;"># not neccessary but make the result more eye catchy </span>
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">a="</span>,a) <span style="color: #60a0b0; font-style: italic;">#print list 1 </span>
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">b="</span>,b)<span style="color: #60a0b0; font-style: italic;">#print list 2 </span>
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">union="</span>,c) <span style="color: #60a0b0; font-style: italic;">#print the result </span>
    
<span style="color: #007020; font-weight: bold;">if</span> __name__<span style="color: #666666;">==</span><span style="color: #4070a0;">"__main__"</span>: <span style="color: #60a0b0; font-style: italic;"># used to run the function via main loading ...i.e if the module is not imported </span>
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">----------by version 1------------</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">"</span>)
    version1()
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\n</span><span style="color: #4070a0;">------------by version 2------------"</span>)
    version2() 
    
</pre>
</td></tr>
</tbody></table>
</div>
NOTE: you can use [list].append([item]) function to take user input to list and then get the union operator<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

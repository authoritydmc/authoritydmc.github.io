---
layout: post
title: "python program to take nested list input ...(nested list addition ,substraction etc)"
date: 2018-03-14T21:48:00.000+05:30
tags:
  - "python programming"
---

<script async src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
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
40</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/env python3</span>
<span style="color: #60a0b0; font-style: italic"># -*- coding: utf-8 -*-</span>
<span style="color: #4070a0; font-style: italic">&quot;&quot;&quot;</span>
<span style="color: #4070a0; font-style: italic">Created on Tue Mar 13 14:25:56 2018</span>

<span style="color: #4070a0; font-style: italic">@author: beast</span>
<span style="color: #4070a0; font-style: italic">Note this program is for holding int value to list only &quot;&quot;&quot;</span>
<span style="color: #007020; font-weight: bold">def</span> <span style="color: #06287e">inmatrix</span>():
    matrixA<span style="color: #666666">=</span><span style="color: #007020">list</span>() <span style="color: #60a0b0; font-style: italic"># intialize matrix as empty list</span>
   
    
    <span style="color: #007020; font-weight: bold">try</span>:
        row,col<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(j) <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> (<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the row and col &quot;</span>)<span style="color: #666666">.</span>split())]
        <span style="color: #007020; font-weight: bold">print</span>(row,col)
        inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span>
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;Please Enter row and col seperated by space eg: 2 2&quot;</span>) 
            inmatrix()
    
    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(row):
        <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(col):
            inp<span style="color: #666666">+=</span>((<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the number---&gt;&quot;</span>))<span style="color: #666666">+</span><span style="color: #4070a0">&quot;,&quot;</span>)
        <span style="color: #007020; font-weight: bold">try</span>:
            lst<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(a) <span style="color: #007020; font-weight: bold">for</span> a <span style="color: #007020; font-weight: bold">in</span> inp<span style="color: #666666">.</span>split(<span style="color: #4070a0">&quot;,&quot;</span>) <span style="color: #007020; font-weight: bold">if</span> a<span style="color: #666666">!=</span><span style="color: #4070a0">&quot;&quot;</span>]<span style="color: #60a0b0; font-style: italic">#delete int for making it to hold any data </span>
            <span style="color: #60a0b0; font-style: italic"># create a list using input row string </span>
            matrixA<span style="color: #666666">.</span>append(lst) <span style="color: #60a0b0; font-style: italic">#add the row wise data </span>
            inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span> <span style="color: #60a0b0; font-style: italic">#after eacch row input reset inp to get next input </span>
        <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Enter Integer Only as list input</span><span style="color: #4070a0; font-weight: bold">\n\a</span><span style="color: #4070a0">------ Restarting ---</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
            inmatrix()
    <span style="color: #007020; font-weight: bold">return</span> matrixA
<span style="color: #60a0b0; font-style: italic">#    print(matrixA)     </span>

    
<span style="color: #007020; font-weight: bold">if</span> __name__<span style="color: #666666">==</span><span style="color: #4070a0">&quot;__main__&quot;</span>:
    <span style="color: #007020; font-weight: bold">try</span>:
        <span style="color: #007020; font-weight: bold">print</span>(inmatrix())   
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">Exception</span>:
        <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Give Correct Input</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
        inmatrix()
</pre></td></tr></table></div>


<p> this below code is alternate version for accepting anything(character as nested list input )..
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
40</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/env python3</span>
<span style="color: #60a0b0; font-style: italic"># -*- coding: utf-8 -*-</span>
<span style="color: #4070a0; font-style: italic">&quot;&quot;&quot;</span>
<span style="color: #4070a0; font-style: italic">Created on Tue Mar 13 14:25:56 2018</span>

<span style="color: #4070a0; font-style: italic">@author: beast</span>
<span style="color: #4070a0; font-style: italic">Note this program is for holding int value to list only &quot;&quot;&quot;</span>
<span style="color: #007020; font-weight: bold">def</span> <span style="color: #06287e">inmatrix</span>():
    matrixA<span style="color: #666666">=</span><span style="color: #007020">list</span>() <span style="color: #60a0b0; font-style: italic"># intialize matrix as empty list</span>
   
    
    <span style="color: #007020; font-weight: bold">try</span>:
        row,col<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(j) <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> (<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the row and col &quot;</span>)<span style="color: #666666">.</span>split())]
        <span style="color: #007020; font-weight: bold">print</span>(row,col)
        inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span>
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;Please Enter row and col seperated by space eg: 2 2&quot;</span>) 
            inmatrix()
    
    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(row):
        <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(col):
            inp<span style="color: #666666">+=</span>((<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the number---&gt;&quot;</span>))<span style="color: #666666">+</span><span style="color: #4070a0">&quot;,&quot;</span>)
        <span style="color: #007020; font-weight: bold">try</span>:
            lst<span style="color: #666666">=</span>[a <span style="color: #007020; font-weight: bold">for</span> a <span style="color: #007020; font-weight: bold">in</span> inp<span style="color: #666666">.</span>split(<span style="color: #4070a0">&quot;,&quot;</span>) <span style="color: #007020; font-weight: bold">if</span> a<span style="color: #666666">!=</span><span style="color: #4070a0">&quot;&quot;</span>]<span style="color: #60a0b0; font-style: italic">#delete int for making it to hold any data </span>
            <span style="color: #60a0b0; font-style: italic"># create a list using input row string </span>
            matrixA<span style="color: #666666">.</span>append(lst) <span style="color: #60a0b0; font-style: italic">#add the row wise data </span>
            inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span> <span style="color: #60a0b0; font-style: italic">#after eacch row input reset inp to get next input </span>
        <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">Exception</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">--AN ERROR occured while taking input to list,please try again</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
            inmatrix()
    <span style="color: #007020; font-weight: bold">return</span> matrixA
<span style="color: #60a0b0; font-style: italic">#    print(matrixA)     </span>

    
<span style="color: #007020; font-weight: bold">if</span> __name__<span style="color: #666666">==</span><span style="color: #4070a0">&quot;__main__&quot;</span>:
    <span style="color: #007020; font-weight: bold">try</span>:
        <span style="color: #007020; font-weight: bold">print</span>(inmatrix())   
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">Exception</span>:
        <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Give Correct Input</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
        inmatrix()
</pre></td></tr></table></div>

<ins class="adsbygoogle"
style="display:block"
data-ad-client="ca-pub-9739122904874887"
data-ad-slot="6320804655"
data-ad-format="link"></ins>
<script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

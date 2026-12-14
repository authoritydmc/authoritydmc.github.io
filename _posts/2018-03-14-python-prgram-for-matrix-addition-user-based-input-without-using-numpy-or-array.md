---
layout: post
title: "python prgram for matrix addition (user based input )without using numpy or array"
date: 2018-03-14T21:48:00.003+05:30
tags:
  - "python programming"
---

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
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #60a0b0; font-style: italic">#!/usr/bin/env python3</span>
<span style="color: #60a0b0; font-style: italic"># -*- coding: utf-8 -*-</span>
<span style="color: #4070a0; font-style: italic">&quot;&quot;&quot;</span>
<span style="color: #4070a0; font-style: italic">Created on Tue Mar 13 14:25:56 2018</span>

<span style="color: #4070a0; font-style: italic">@author: beast</span>
<span style="color: #4070a0; font-style: italic">Note this program is for holding int value to list only &quot;&quot;&quot;</span>
<span style="color: #007020; font-weight: bold">def</span> <span style="color: #06287e">addmatrix</span>():
    matrixA<span style="color: #666666">=</span><span style="color: #007020">list</span>() <span style="color: #60a0b0; font-style: italic"># intialize matrix as empty list</span>
    matrixB<span style="color: #666666">=</span><span style="color: #007020">list</span>() <span style="color: #60a0b0; font-style: italic">#intialize matrix as empty </span>
    matrixS<span style="color: #666666">=</span><span style="color: #007020">list</span>() <span style="color: #60a0b0; font-style: italic">#store the sum </span>
    
    <span style="color: #007020; font-weight: bold">try</span>:
        row,col<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(j) <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> (<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the row and col &quot;</span>)<span style="color: #666666">.</span>split())]
        <span style="color: #007020; font-weight: bold">print</span>(row,col)
        inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span>
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;Please Enter row and col seperated by space eg: 2 2&quot;</span>) 
            inmatrix()
    
    <span style="color: #007020; font-weight: bold">for</span> i <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(row):
        <span style="color: #007020; font-weight: bold">for</span> j <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(col):
                inp<span style="color: #666666">+=</span>((<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the number for matrix A[</span><span style="color: #70a0d0; font-style: italic">%d</span><span style="color: #4070a0">][</span><span style="color: #70a0d0; font-style: italic">%d</span><span style="color: #4070a0">}---&gt;&quot;</span><span style="color: #666666">%</span>(i,j)))<span style="color: #666666">+</span><span style="color: #4070a0">&quot;,&quot;</span>)
        <span style="color: #007020; font-weight: bold">try</span>:
            lst<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(a) <span style="color: #007020; font-weight: bold">for</span> a <span style="color: #007020; font-weight: bold">in</span> inp<span style="color: #666666">.</span>split(<span style="color: #4070a0">&quot;,&quot;</span>) <span style="color: #007020; font-weight: bold">if</span> a<span style="color: #666666">!=</span><span style="color: #4070a0">&quot;&quot;</span>]<span style="color: #60a0b0; font-style: italic">#delete int for making it to hold any data </span>
            <span style="color: #60a0b0; font-style: italic"># create a list using input row string </span>
            matrixA<span style="color: #666666">.</span>append(lst) <span style="color: #60a0b0; font-style: italic">#add the row wise data </span>
            inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span> <span style="color: #60a0b0; font-style: italic">#after eacch row input reset inp to get next input </span>
        <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Enter Integer Only as list input</span><span style="color: #4070a0; font-weight: bold">\n\a</span><span style="color: #4070a0">------ Restarting ---</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
            addmatrix()
       
            
<span style="color: #60a0b0; font-style: italic">#        &quot;&quot;&quot;now matrix B input ----&quot;&quot;&quot;</span>
    <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">____________________</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
    <span style="color: #007020; font-weight: bold">for</span> k <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(row):
        <span style="color: #007020; font-weight: bold">for</span> l <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(col):
                inp<span style="color: #666666">+=</span>(<span style="color: #007020">input</span>(<span style="color: #4070a0">&quot;Enter the number for matrix B[</span><span style="color: #70a0d0; font-style: italic">%d</span><span style="color: #4070a0">][</span><span style="color: #70a0d0; font-style: italic">%d</span><span style="color: #4070a0">}---&gt;&quot;</span><span style="color: #666666">%</span>(k,l))<span style="color: #666666">+</span><span style="color: #4070a0">&quot;,&quot;</span>)
        <span style="color: #007020; font-weight: bold">try</span>:
            lst<span style="color: #666666">=</span>[<span style="color: #007020">int</span>(a) <span style="color: #007020; font-weight: bold">for</span> a <span style="color: #007020; font-weight: bold">in</span> inp<span style="color: #666666">.</span>split(<span style="color: #4070a0">&quot;,&quot;</span>) <span style="color: #007020; font-weight: bold">if</span> a<span style="color: #666666">!=</span><span style="color: #4070a0">&quot;&quot;</span>]<span style="color: #60a0b0; font-style: italic">#delete int for making it to hold any data </span>
            <span style="color: #60a0b0; font-style: italic"># create a list using input row string </span>
            matrixB<span style="color: #666666">.</span>append(lst) <span style="color: #60a0b0; font-style: italic">#add the row wise data </span>
            inp<span style="color: #666666">=</span><span style="color: #4070a0">&quot;&quot;</span> <span style="color: #60a0b0; font-style: italic">#after eacch row input reset inp to get next input </span>
        <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">ValueError</span>:
            <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Enter Integer Only as list input</span><span style="color: #4070a0; font-weight: bold">\n\a</span><span style="color: #4070a0">------ Restarting ---</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
            addmatrix()
    <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">------------</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">matrix A--&gt;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>,matrixA) 
    <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">matrix B--&gt;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>,matrixB) 
        
    <span style="color: #007020; font-weight: bold">for</span> m <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(row):
        temp<span style="color: #666666">=</span><span style="color: #007020">list</span>()
        <span style="color: #007020; font-weight: bold">for</span> n <span style="color: #007020; font-weight: bold">in</span> <span style="color: #007020">range</span>(col):
             temp<span style="color: #666666">.</span>append(matrixA[m][n]<span style="color: #666666">+</span>matrixB[m][n])
          
        matrixS<span style="color: #666666">.</span>append(temp) <span style="color: #60a0b0; font-style: italic"># add the result rowwise as a list </span>
    <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">-----------result----------</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
    
<span style="color: #60a0b0; font-style: italic">#    print(matrixS)        </span>
    <span style="color: #007020; font-weight: bold">return</span> matrixS
    

    
<span style="color: #007020; font-weight: bold">if</span> __name__<span style="color: #666666">==</span><span style="color: #4070a0">&quot;__main__&quot;</span>:
    <span style="color: #007020; font-weight: bold">try</span>:
        <span style="color: #007020; font-weight: bold">print</span>(addmatrix())   
    <span style="color: #007020; font-weight: bold">except</span> <span style="color: #007020">Exception</span>:
        <span style="color: #007020; font-weight: bold">print</span>(<span style="color: #4070a0">&quot;please Give Correct Input</span><span style="color: #4070a0; font-weight: bold">\n</span><span style="color: #4070a0">&quot;</span>)
        addmatrix()
</pre></td></tr></table></div>

<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

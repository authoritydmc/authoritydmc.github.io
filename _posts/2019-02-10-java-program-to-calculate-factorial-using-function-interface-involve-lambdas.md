---
layout: post
title: "JAVA program to Calculate Factorial using Function Interface (involve lambdas )"
date: 2019-02-10T11:07:00.003+05:30
tags:
  - "java"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly --><!-- HTML generated using hilite.me -->
<br />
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
24</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #008800; font-weight: bold;">import</span> <span style="color: #0e84b5; font-weight: bold;">java.util.Scanner</span><span style="color: #333333;">;</span>
<span style="color: #008800; font-weight: bold;">import</span> <span style="color: #0e84b5; font-weight: bold;">java.util.function.Function</span><span style="color: #333333;">;</span>

<span style="color: #008800; font-weight: bold;">public</span> <span style="color: #008800; font-weight: bold;">class</span> <span style="color: #bb0066; font-weight: bold;">fact</span> <span style="color: #333333;">{</span>


    <span style="color: #008800; font-weight: bold;">public</span> <span style="color: #008800; font-weight: bold;">static</span> <span style="color: #333399; font-weight: bold;">void</span> <span style="color: #0066bb; font-weight: bold;">main</span><span style="color: #333333;">(</span>String<span style="color: #333333;">[]</span> args<span style="color: #333333;">)</span> <span style="color: #333333;">{</span>


        Function<span style="color: #333333;">&lt;</span>Integer <span style="color: #333333;">,</span>String <span style="color: #333333;">&gt;</span> fact<span style="color: #333333;">=(</span>n<span style="color: #333333;">)-&gt;</span>
        <span style="color: #333333;">{</span>String res<span style="color: #333333;">=</span><span style="background-color: #fff0f0;">"Factorial of "</span><span style="color: #333333;">+</span>n<span style="color: #333333;">+</span><span style="background-color: #fff0f0;">" is="</span><span style="color: #333333;">;</span>
       <span style="color: #333399; font-weight: bold;">double</span>  a<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">1</span><span style="color: #333333;">;</span>
        <span style="color: #008800; font-weight: bold;">for</span> <span style="color: #333333;">(</span><span style="color: #333399; font-weight: bold;">int</span> i<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">1</span><span style="color: #333333;">;</span>i<span style="color: #333333;">&lt;=</span>n<span style="color: #333333;">;</span>i<span style="color: #333333;">++)</span>
            a<span style="color: #333333;">*=</span>i<span style="color: #333333;">;</span>
          <span style="color: #008800; font-weight: bold;">return</span> res<span style="color: #333333;">+</span>a<span style="color: #333333;">;</span>
        <span style="color: #333333;">};</span>

        Scanner in<span style="color: #333333;">=</span><span style="color: #008800; font-weight: bold;">new</span> Scanner<span style="color: #333333;">(</span>System<span style="color: #333333;">.</span><span style="color: #0000cc;">in</span><span style="color: #333333;">);</span>
        System<span style="color: #333333;">.</span><span style="color: #0000cc;">out</span><span style="color: #333333;">.</span><span style="color: #0000cc;">print</span><span style="color: #333333;">(</span><span style="background-color: #fff0f0;">"Enter the number :"</span><span style="color: #333333;">);</span>
        <span style="color: #333399; font-weight: bold;">int</span> num<span style="color: #333333;">=</span>in<span style="color: #333333;">.</span><span style="color: #0000cc;">nextInt</span><span style="color: #333333;">();</span>
        System<span style="color: #333333;">.</span><span style="color: #0000cc;">out</span><span style="color: #333333;">.</span><span style="color: #0000cc;">println</span><span style="color: #333333;">(</span>fact<span style="color: #333333;">.</span><span style="color: #0000cc;">apply</span><span style="color: #333333;">(</span>num<span style="color: #333333;">));</span>

    <span style="color: #333333;">}</span>
<span style="color: #333333;">}</span>
</pre>
</td></tr>
</tbody></table>
</div>
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

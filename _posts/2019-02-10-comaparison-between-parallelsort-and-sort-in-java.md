---
layout: post
title: "Comaparison between ParallelSort and Sort in JAVA"
date: 2019-02-10T14:44:00.000+05:30
tags:
  - "beginner programming"
  - "java"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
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
43</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">java.util.ArrayList</span><span style="color: #333333">;</span>
<span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">java.util.Arrays</span><span style="color: #333333">;</span>
<span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">java.util.Random</span><span style="color: #333333">;</span>

<span style="color: #008800; font-weight: bold">public</span> <span style="color: #008800; font-weight: bold">class</span> <span style="color: #BB0066; font-weight: bold">sortvsparllelsort</span> <span style="color: #333333">{</span>
    <span style="color: #008800; font-weight: bold">public</span> <span style="color: #008800; font-weight: bold">static</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">main</span><span style="color: #333333">(</span>String<span style="color: #333333">[]</span> args<span style="color: #333333">)</span> <span style="color: #333333">{</span>
        Random random<span style="color: #333333">=</span><span style="color: #008800; font-weight: bold">new</span> Random<span style="color: #333333">();</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Comparison between Sort and Parallel Sort&quot;</span><span style="color: #333333">);</span>
      ArrayList<span style="color: #333333">&lt;</span>Integer<span style="color: #333333">&gt;</span> arraylist<span style="color: #333333">=</span><span style="color: #008800; font-weight: bold">new</span> ArrayList<span style="color: #333333">&lt;&gt;();</span>
        <span style="color: #008800; font-weight: bold">for</span> <span style="color: #333333">(</span><span style="color: #333399; font-weight: bold">long</span> i<span style="color: #333333">=</span><span style="color: #0000DD; font-weight: bold">1</span><span style="color: #333333">;</span>i<span style="color: #333333">&lt;</span><span style="color: #0000DD; font-weight: bold">10000000L</span><span style="color: #333333">;</span>i<span style="color: #333333">++)</span>
        <span style="color: #333333">{</span>arraylist<span style="color: #333333">.</span><span style="color: #0000CC">add</span><span style="color: #333333">(</span>random<span style="color: #333333">.</span><span style="color: #0000CC">nextInt</span><span style="color: #333333">(</span><span style="color: #0000DD; font-weight: bold">900</span><span style="color: #333333">));</span>

        <span style="color: #333333">}</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;ArrayList has been initialised&quot;</span><span style="color: #333333">);</span>
        Integer a<span style="color: #333333">[]=</span><span style="color: #008800; font-weight: bold">new</span> Integer<span style="color: #333333">[</span>arraylist<span style="color: #333333">.</span><span style="color: #0000CC">size</span><span style="color: #333333">()];</span>
        Integer b<span style="color: #333333">[]=</span><span style="color: #008800; font-weight: bold">new</span> Integer<span style="color: #333333">[</span>arraylist<span style="color: #333333">.</span><span style="color: #0000CC">size</span><span style="color: #333333">()];</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Both normal arrays are initialised&quot;</span><span style="color: #333333">);</span>
   a<span style="color: #333333">=</span> arraylist<span style="color: #333333">.</span><span style="color: #0000CC">toArray</span><span style="color: #333333">(</span>a<span style="color: #333333">);</span>
   b<span style="color: #333333">=</span>Arrays<span style="color: #333333">.</span><span style="color: #0000CC">copyOf</span><span style="color: #333333">(</span>a<span style="color: #333333">,</span>a<span style="color: #333333">.</span><span style="color: #0000CC">length</span><span style="color: #333333">);</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;comparison starting &quot;</span><span style="color: #333333">);</span>
        <span style="color: #333399; font-weight: bold">double</span> start<span style="color: #333333">,</span>end<span style="color: #333333">,</span>sorttime<span style="color: #333333">,</span>parallelsorttime<span style="color: #333333">;</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">print</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Time taken by Sort method=&quot;</span><span style="color: #333333">);</span>
        start<span style="color: #333333">=</span>System<span style="color: #333333">.</span><span style="color: #0000CC">nanoTime</span><span style="color: #333333">();</span>
        Arrays<span style="color: #333333">.</span><span style="color: #0000CC">sort</span><span style="color: #333333">(</span>a<span style="color: #333333">);</span>
        end<span style="color: #333333">=</span>System<span style="color: #333333">.</span><span style="color: #0000CC">nanoTime</span><span style="color: #333333">();</span>
        sorttime<span style="color: #333333">=(</span>end<span style="color: #333333">-</span>start<span style="color: #333333">)/(</span>Math<span style="color: #333333">.</span><span style="color: #0000CC">pow</span><span style="color: #333333">(</span><span style="color: #0000DD; font-weight: bold">10</span><span style="color: #333333">,</span><span style="color: #0000DD; font-weight: bold">9</span><span style="color: #333333">));</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span> sorttime <span style="color: #333333">+</span><span style="background-color: #fff0f0">&quot; Seconds&quot;</span><span style="color: #333333">);</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">print</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Time taken by parallel sort =&quot;</span><span style="color: #333333">);</span>
        start<span style="color: #333333">=</span>System<span style="color: #333333">.</span><span style="color: #0000CC">nanoTime</span><span style="color: #333333">();</span>
        Arrays<span style="color: #333333">.</span><span style="color: #0000CC">parallelSort</span><span style="color: #333333">(</span>b<span style="color: #333333">);</span>
        end<span style="color: #333333">=</span>System<span style="color: #333333">.</span><span style="color: #0000CC">nanoTime</span><span style="color: #333333">();</span>
        parallelsorttime<span style="color: #333333">=(</span>end<span style="color: #333333">-</span>start<span style="color: #333333">)/(</span>Math<span style="color: #333333">.</span><span style="color: #0000CC">pow</span><span style="color: #333333">(</span><span style="color: #0000DD; font-weight: bold">10</span><span style="color: #333333">,</span><span style="color: #0000DD; font-weight: bold">9</span><span style="color: #333333">)</span> <span style="color: #333333">);</span>

        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span>parallelsorttime <span style="color: #333333">+</span><span style="background-color: #fff0f0">&quot; Seconds&quot;</span><span style="color: #333333">);</span>
      String verdict<span style="color: #333333">=</span><span style="background-color: #fff0f0">&quot;&quot;</span><span style="color: #333333">;</span>
      verdict<span style="color: #333333">=</span>sorttime<span style="color: #333333">&gt;</span>parallelsorttime<span style="color: #333333">?</span><span style="background-color: #fff0f0">&quot;ParallelSort &quot;</span><span style="color: #333333">:</span><span style="background-color: #fff0f0">&quot;Sort &quot;</span><span style="color: #333333">;</span>
      verdict<span style="color: #333333">+=</span><span style="background-color: #fff0f0">&quot; IS BETTER than &quot;</span><span style="color: #333333">;</span>
      verdict<span style="color: #333333">+=</span>sorttime<span style="color: #333333">&gt;</span>parallelsorttime<span style="color: #333333">?</span><span style="background-color: #fff0f0">&quot;Sort &quot;</span><span style="color: #333333">:</span><span style="background-color: #fff0f0">&quot;ParallelSort&quot;</span><span style="color: #333333">;</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span>verdict<span style="color: #333333">.</span><span style="color: #0000CC">trim</span><span style="color: #333333">());</span>


    <span style="color: #333333">}</span>
<span style="color: #333333">}</span>
</pre></td></tr></table></div>

<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

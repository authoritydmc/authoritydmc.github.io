---
layout: post
title: "C++ Program to Find HCF and LCM among 4 numbers (Easiest Logic)"
date: 2018-09-12T20:30:00.000+05:30
tags:
  - "beginner programming"
  - "c++"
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
40</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #557799">#include &lt;iostream&gt;</span>
<span style="color: #557799">#include &lt;math.h&gt;</span>
<span style="color: #008800; font-weight: bold">using</span> <span style="color: #008800; font-weight: bold">namespace</span> std;
<span style="color: #333399; font-weight: bold">int</span> <span style="color: #0066BB; font-weight: bold">main</span> ()
{

    <span style="color: #333399; font-weight: bold">int</span> a,b,c,d,i,j,minimum;
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;Enter the all four number &quot;</span>;
    cin<span style="color: #333333">&gt;&gt;</span>a<span style="color: #333333">&gt;&gt;</span>b<span style="color: #333333">&gt;&gt;</span>c<span style="color: #333333">&gt;&gt;</span>d;
    <span style="color: #008800; font-weight: bold">if</span>(a<span style="color: #333333">&lt;</span>b<span style="color: #333333">&amp;&amp;</span>a<span style="color: #333333">&lt;</span>c<span style="color: #333333">&amp;&amp;</span>a<span style="color: #333333">&lt;</span>d)
        minimum<span style="color: #333333">=</span>a;
    <span style="color: #008800; font-weight: bold">else</span> <span style="color: #008800; font-weight: bold">if</span> (b<span style="color: #333333">&lt;</span>c<span style="color: #333333">&amp;&amp;</span>b<span style="color: #333333">&lt;</span>d)
        minimum<span style="color: #333333">=</span>b;
    <span style="color: #008800; font-weight: bold">else</span> <span style="color: #008800; font-weight: bold">if</span> (c<span style="color: #333333">&lt;</span>d) minimum<span style="color: #333333">=</span>c;
    <span style="color: #008800; font-weight: bold">else</span>
        minimum<span style="color: #333333">=</span>d;
        <span style="color: #008800; font-weight: bold">for</span>(j<span style="color: #333333">=</span>minimum;;<span style="color: #333333">--</span>j)
    {

       <span style="color: #008800; font-weight: bold">if</span>(a<span style="color: #333333">%</span>j<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span> <span style="color: #333333">&amp;&amp;</span> b<span style="color: #333333">%</span>j<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span> <span style="color: #333333">&amp;&amp;</span> c<span style="color: #333333">%</span>j<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span><span style="color: #333333">&amp;&amp;</span> d<span style="color: #333333">%</span>j<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span>)
           {
              <span style="color: #008800; font-weight: bold">break</span>;

           }
    }

    <span style="color: #008800; font-weight: bold">for</span>(i<span style="color: #333333">=</span><span style="color: #0000DD; font-weight: bold">1</span>;;i<span style="color: #333333">++</span>)
    {

        <span style="color: #008800; font-weight: bold">if</span>(i<span style="color: #333333">%</span>a<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span> <span style="color: #333333">&amp;&amp;</span> i<span style="color: #333333">%</span>b<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span> <span style="color: #333333">&amp;&amp;</span>i<span style="color: #333333">%</span>c<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span><span style="color: #333333">&amp;&amp;</span> i<span style="color: #333333">%</span>d<span style="color: #333333">==</span><span style="color: #0000DD; font-weight: bold">0</span>)
            <span style="color: #008800; font-weight: bold">break</span>;

    }


    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;Lowest Common factor=&gt;&quot;</span><span style="color: #333333">&lt;&lt;</span>i<span style="color: #333333">&lt;&lt;</span>endl;
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;Highest Common Factor=&quot;</span><span style="color: #333333">&lt;&lt;</span>j;


}
</pre></td></tr></table></div>
<br />
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

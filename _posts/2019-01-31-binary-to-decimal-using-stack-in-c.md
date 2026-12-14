---
layout: post
title: "Binary to Decimal using Stack in C"
date: 2019-01-31T12:12:00.000+05:30
tags:
  - "c"
---

<div style="background: #ffffff; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
CODE</div>
<!-- HTML generated using hilite.me --><br />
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
52</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #557799;">#include &lt;stdio.h&gt;</span>
<span style="color: #557799;">#include &lt;stdlib.h&gt;</span>
<span style="color: #557799;">#define SIZE 8</span>
<span style="color: #333399; font-weight: bold;">int</span> STACK[SIZE],TOP<span style="color: #333333;">=-</span><span style="color: #0000dd; font-weight: bold;">1</span>;
<span style="color: #333399; font-weight: bold;">int</span> <span style="color: #0066bb; font-weight: bold;">power</span>(<span style="color: #333399; font-weight: bold;">int</span> i)
{
    <span style="color: #333399; font-weight: bold;">int</span> res<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">1</span>;
    <span style="color: #008800; font-weight: bold;">while</span>(i<span style="color: #333333;">--</span>)
    {
        res<span style="color: #333333;">=</span>res<span style="color: #333333;">*</span><span style="color: #0000dd; font-weight: bold;">2</span>;
        
    }
    
    <span style="color: #008800; font-weight: bold;">return</span> res;
}
<span style="color: #333399; font-weight: bold;">void</span> <span style="color: #0066bb; font-weight: bold;">push</span>(<span style="color: #333399; font-weight: bold;">int</span> n)
{
 <span style="color: #008800; font-weight: bold;">if</span> (TOP<span style="color: #333333;">==</span>SIZE) 
 printf(<span style="background-color: #fff0f0;">"OVerflow"</span>);
 <span style="color: #008800; font-weight: bold;">else</span>
 STACK[<span style="color: #333333;">++</span>TOP]<span style="color: #333333;">=</span>n;
}
<span style="color: #333399; font-weight: bold;">int</span> <span style="color: #0066bb; font-weight: bold;">pop</span>()
{
 <span style="color: #008800; font-weight: bold;">if</span> (TOP<span style="color: #333333;">==-</span><span style="color: #0000dd; font-weight: bold;">1</span>) <span style="color: #008800; font-weight: bold;">return</span> <span style="color: #333333;">-</span><span style="color: #0000dd; font-weight: bold;">1</span>;
 <span style="color: #008800; font-weight: bold;">else</span>
  <span style="color: #008800; font-weight: bold;">return</span> STACK[TOP<span style="color: #333333;">--</span>];
}
<span style="color: #333399; font-weight: bold;">void</span> <span style="color: #0066bb; font-weight: bold;">main</span>()
{
 <span style="color: #333399; font-weight: bold;">int</span> num,i<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">0</span>,arr[SIZE],j,res<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">0</span>,temp;
 printf(<span style="background-color: #fff0f0;">"Enter the number"</span>);
 scanf(<span style="background-color: #fff0f0;">"%d"</span>,<span style="color: #333333;">&amp;</span>num);
printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">Entered number=%d</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>,num);
 <span style="color: #008800; font-weight: bold;">while</span>(num)
 {
 arr[i<span style="color: #333333;">++</span>]<span style="color: #333333;">=</span>num<span style="color: #333333;">%</span><span style="color: #0000dd; font-weight: bold;">10</span>;
 num<span style="color: #333333;">/=</span><span style="color: #0000dd; font-weight: bold;">10</span>;
 }

 <span style="color: #008800; font-weight: bold;">for</span>(j<span style="color: #333333;">=</span>i<span style="color: #333333;">-</span><span style="color: #0000dd; font-weight: bold;">1</span>;j<span style="color: #333333;">&gt;=</span><span style="color: #0000dd; font-weight: bold;">0</span>;j<span style="color: #333333;">--</span>)
 push(arr[j]);


 <span style="color: #008800; font-weight: bold;">for</span>(j<span style="color: #333333;">=</span><span style="color: #0000dd; font-weight: bold;">0</span>;j<span style="color: #333333;">&lt;</span>i;j<span style="color: #333333;">++</span>)
 {
 res<span style="color: #333333;">=</span>res<span style="color: #333333;">+</span>(pop()<span style="color: #333333;">*</span>power(j));
 }

 printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">Result=%d"</span>,res);
 getchar();
}
</pre>
</td></tr>
</tbody></table>
</div>
<div style="background: #ffffff; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
link here&nbsp;<span style="font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-size: 20px; text-align: center;"><a href="http://tpcg.io/uOGsXY">http://tpcg.io/uOGsXY</a></span></div>
<div>
<span style="font-family: &quot;Open Sans&quot;, Arial, sans-serif; font-size: 20px; text-align: center;"><br /></span></div>
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

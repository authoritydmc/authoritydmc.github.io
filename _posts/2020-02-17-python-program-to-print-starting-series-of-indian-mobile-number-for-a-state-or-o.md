---
layout: post
title: "python program to Print Starting Series OF Indian Mobile Number for a State or operator or both"
date: 2020-02-17T16:51:00.003+05:30
tags:
  - "python"
  - "python programming"
---

<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- Frrb btee -->
<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-9739122904874887"
     data-ad-slot="1720068799"
     data-ad-format="auto"
     data-full-width-responsive="true"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script><!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">requests</span>
<span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">urllib.request</span>
<span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">time</span>
<span style="color: #008800; font-weight: bold">from</span> <span style="color: #0e84b5; font-weight: bold">bs4</span> <span style="color: #008800; font-weight: bold">import</span> BeautifulSoup <span style="color: #008800; font-weight: bold">as</span> bs
<span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">re</span>
url <span style="color: #333333">=</span><span style="background-color: #fff0f0">&#39; https://en.wikipedia.org/wiki/Mobile_telephone_numbering_in_India&#39;</span>
state_to_extract<span style="color: #333333">=</span><span style="background-color: #fff0f0">&quot;UE&quot;</span> <span style="color: #888888">#if set to None all state is considered</span>
telecom_to_extracted<span style="color: #333333">=</span><span style="color: #007020">None</span> <span style="color: #888888">#if set to none all operator from particular city is extracted</span>


response <span style="color: #333333">=</span> requests<span style="color: #333333">.</span>get(url)
<span style="color: #008800; font-weight: bold">print</span>(response)
soup <span style="color: #333333">=</span> bs(response<span style="color: #333333">.</span>text,<span style="background-color: #fff0f0">&quot;html.parser&quot;</span>)
one_a_tag <span style="color: #333333">=</span> soup<span style="color: #333333">.</span>findAll(<span style="background-color: #fff0f0">&#39;tr&#39;</span>)[<span style="color: #0000DD; font-weight: bold">35</span>:]
lst<span style="color: #333333">=</span>[]

<span style="color: #008800; font-weight: bold">for</span> k <span style="color: #000000; font-weight: bold">in</span> one_a_tag:
 s<span style="color: #333333">=</span>k<span style="color: #333333">.</span>findAll(<span style="background-color: #fff0f0">&#39;td&#39;</span>)
 limit<span style="color: #333333">=</span><span style="color: #007020">len</span>(s)
 i<span style="color: #333333">=</span><span style="color: #0000DD; font-weight: bold">0</span>
 <span style="color: #008800; font-weight: bold">while</span> <span style="color: #007020">True</span>:
  <span style="color: #008800; font-weight: bold">if</span> i<span style="color: #333333">==</span>limit:
   <span style="color: #008800; font-weight: bold">break</span>
  
  no<span style="color: #333333">=</span>s[i]<span style="color: #333333">.</span>text
  i<span style="color: #333333">+=</span><span style="color: #0000DD; font-weight: bold">1</span>
  <span style="color: #008800; font-weight: bold">if</span> i<span style="color: #333333">==</span>limit:
   <span style="color: #008800; font-weight: bold">break</span>
  operator<span style="color: #333333">=</span>s[i]<span style="color: #333333">.</span>text
  i<span style="color: #333333">+=</span><span style="color: #0000DD; font-weight: bold">1</span>
  <span style="color: #008800; font-weight: bold">if</span> i<span style="color: #333333">==</span>limit:
   <span style="color: #008800; font-weight: bold">break</span>
  state<span style="color: #333333">=</span>s[i]<span style="color: #333333">.</span>text
  i<span style="color: #333333">+=</span><span style="color: #0000DD; font-weight: bold">1</span>
  <span style="color: #008800; font-weight: bold">if</span> i<span style="color: #333333">==</span>limit:
   <span style="color: #008800; font-weight: bold">break</span>
  res<span style="color: #333333">=</span>f<span style="background-color: #fff0f0">&quot;{no} {operator} {state}&quot;</span>
  <span style="color: #008800; font-weight: bold">if</span> state_to_extract <span style="color: #000000; font-weight: bold">is</span>  <span style="color: #007020">None</span> :
   <span style="color: #008800; font-weight: bold">if</span> telecom_to_extracted <span style="color: #000000; font-weight: bold">is</span> <span style="color: #007020">None</span>:
    lst<span style="color: #333333">.</span>append(no)
   <span style="color: #008800; font-weight: bold">elif</span> telecom_to_extracted <span style="color: #000000; font-weight: bold">in</span> res:
     lst<span style="color: #333333">.</span>append(no)
   <span style="color: #008800; font-weight: bold">else</span>:
    <span style="color: #008800; font-weight: bold">print</span>(<span style="background-color: #fff0f0">&quot;please specify either state or operator or both&quot;</span>)
    <span style="color: #007020">input</span>()
    <span style="color: #008800; font-weight: bold">break</span>
  <span style="color: #008800; font-weight: bold">elif</span> state_to_extract <span style="color: #000000; font-weight: bold">in</span> res:
   <span style="color: #008800; font-weight: bold">if</span> telecom_to_extracted <span style="color: #000000; font-weight: bold">is</span> <span style="color: #007020">None</span>:
    lst<span style="color: #333333">.</span>append(no)
   <span style="color: #008800; font-weight: bold">elif</span> telecom_to_extracted <span style="color: #000000; font-weight: bold">in</span> res :
     lst<span style="color: #333333">.</span>append(no) <span style="color: #888888">#inteded operator of intended state found</span>
   <span style="color: #008800; font-weight: bold">else</span>:
    <span style="color: #008800; font-weight: bold">pass</span>
    <span style="color: #888888">#currently not the intended operator</span>

  <span style="color: #008800; font-weight: bold">else</span>:
   <span style="color: #008800; font-weight: bold">pass</span>
   <span style="color: #888888">#currently not the desired State...</span>

  <span style="color: #008800; font-weight: bold">print</span>(res)

  <span style="color: #008800; font-weight: bold">print</span>(<span style="background-color: #fff0f0">&quot;-&quot;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">20</span>)
<span style="color: #008800; font-weight: bold">print</span>(lst)
stateName<span style="color: #333333">=</span><span style="background-color: #fff0f0">&quot;india&quot;</span> <span style="color: #008800; font-weight: bold">if</span> state_to_extract<span style="color: #333333">==</span><span style="color: #007020">None</span> <span style="color: #008800; font-weight: bold">else</span> state_to_extract
opName<span style="color: #333333">=</span><span style="background-color: #fff0f0">&quot;all_operator&quot;</span> <span style="color: #008800; font-weight: bold">if</span> telecom_to_extracted<span style="color: #333333">==</span><span style="color: #007020">None</span> <span style="color: #008800; font-weight: bold">else</span> telecom_to_extracted
filename<span style="color: #333333">=</span>f<span style="background-color: #fff0f0">&quot;{stateName}__{opName}.txt&quot;</span>
<span style="color: #008800; font-weight: bold">with</span> <span style="color: #007020">open</span>(filename,<span style="background-color: #fff0f0">&quot;w&quot;</span>) <span style="color: #008800; font-weight: bold">as</span> f:
 <span style="color: #008800; font-weight: bold">for</span> z <span style="color: #000000; font-weight: bold">in</span> lst:

  <span style="color: #008800; font-weight: bold">print</span>(f<span style="background-color: #fff0f0">&quot;writing {z} to file&quot;</span>)
  f<span style="color: #333333">.</span>write(z)
  f<span style="color: #333333">.</span>write(<span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">&quot;</span>)



 
</pre></div>

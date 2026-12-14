---
layout: post
title: "A simple OOP based python BANK account program"
date: 2018-03-23T15:55:00.000+05:30
tags:
  - "python programming"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br /><!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><pre style="margin: 0; line-height: 125%"><span style="color: #008800; font-weight: bold">from</span> <span style="color: #0e84b5; font-weight: bold">time</span> <span style="color: #008800; font-weight: bold">import</span> gmtime, strftime


<span style="color: #008800; font-weight: bold">class</span> <span style="color: #BB0066; font-weight: bold">Accounts</span>:
    <span style="color: #007020">type</span><span style="color: #333333">=</span><span style="background-color: #fff0f0">&#39;VERSION 1.0&#39;</span>
    <span style="color: #008800; font-weight: bold">def</span> <span style="color: #0066BB; font-weight: bold">__init__</span>(<span style="color: #007020">self</span>,name,balance):
        <span style="color: #007020">self</span><span style="color: #333333">.</span>name<span style="color: #333333">=</span>name
        <span style="color: #007020">self</span><span style="color: #333333">.</span>transtime<span style="color: #333333">=</span>[]
        <span style="color: #007020">self</span><span style="color: #333333">.</span>trans<span style="color: #333333">=</span>[]
        <span style="color: #007020">self</span><span style="color: #333333">.</span>trantype<span style="color: #333333">=</span>[]
        <span style="color: #007020">self</span><span style="color: #333333">.</span>balance<span style="color: #333333">=</span>balance
        <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Account Created for &quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>name,<span style="background-color: #fff0f0">&quot;With Opening balance =&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>balance

   
    <span style="color: #008800; font-weight: bold">def</span> <span style="color: #0066BB; font-weight: bold">withdraw</span>(<span style="color: #007020">self</span>,amount):
        <span style="color: #008800; font-weight: bold">if</span> <span style="color: #007020">self</span><span style="color: #333333">.</span>balance<span style="color: #333333">-</span>amount<span style="color: #333333">&gt;</span><span style="color: #0000DD; font-weight: bold">0</span>:
            <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Amount withdrawn=&quot;</span>,amount
            <span style="color: #007020">self</span><span style="color: #333333">.</span>balance<span style="color: #333333">-=</span>amount
            <span style="color: #007020">self</span><span style="color: #333333">.</span>trans<span style="color: #333333">.</span>append(amount)
            <span style="color: #007020">self</span><span style="color: #333333">.</span>trantype<span style="color: #333333">.</span>append(<span style="background-color: #fff0f0">&quot;Withdraw&quot;</span>)
            <span style="color: #007020">self</span><span style="color: #333333">.</span>transtime<span style="color: #333333">.</span>append(<span style="color: #007020">str</span>(strftime(<span style="background-color: #fff0f0">&quot;%a, </span><span style="background-color: #eeeeee">%d</span><span style="background-color: #fff0f0"> %b %Y %H:%M:%S &quot;</span>, gmtime())))
            

        <span style="color: #008800; font-weight: bold">else</span> :
            <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;InSufficient balance&quot;</span>

    <span style="color: #008800; font-weight: bold">def</span> <span style="color: #0066BB; font-weight: bold">deposit</span>(<span style="color: #007020">self</span>,amount):
        <span style="color: #008800; font-weight: bold">if</span> amount<span style="color: #333333">&gt;</span><span style="color: #0000DD; font-weight: bold">0</span>:
            <span style="color: #007020">self</span><span style="color: #333333">.</span>balance<span style="color: #333333">+=</span>amount
            <span style="color: #007020">self</span><span style="color: #333333">.</span>trans<span style="color: #333333">.</span>append(amount)
            <span style="color: #007020">self</span><span style="color: #333333">.</span>trantype<span style="color: #333333">.</span>append(<span style="background-color: #fff0f0">&quot;Deposit&quot;</span>)
            <span style="color: #007020">self</span><span style="color: #333333">.</span>transtime<span style="color: #333333">.</span>append(<span style="color: #007020">str</span>(strftime(<span style="background-color: #fff0f0">&quot;%a, </span><span style="background-color: #eeeeee">%d</span><span style="background-color: #fff0f0"> %b %Y %H:%M:%S &quot;</span>, gmtime())))
        <span style="color: #008800; font-weight: bold">else</span> :
            <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Invalid amount &quot;</span>

    <span style="color: #008800; font-weight: bold">def</span> <span style="color: #0066BB; font-weight: bold">showbal</span>(<span style="color: #007020">self</span>):
        <span style="color: #008800; font-weight: bold">print</span><span style="background-color: #fff0f0">&#39;*&#39;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">50</span>
        <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Account of =&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>name
        <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Account balance=&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>balance
        <span style="color: #008800; font-weight: bold">print</span><span style="background-color: #fff0f0">&#39;*&#39;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">50</span>
    <span style="color: #008800; font-weight: bold">def</span> <span style="color: #0066BB; font-weight: bold">transactions</span>(<span style="color: #007020">self</span>):
        <span style="color: #008800; font-weight: bold">print</span><span style="background-color: #fff0f0">&#39;*&#39;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">50</span>
        <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;Account of =&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>name
        <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&#39;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\t</span><span style="background-color: #fff0f0">AMOUNT</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\t\t</span><span style="background-color: #fff0f0">TYPE</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\t</span><span style="background-color: #fff0f0">TIME&#39;</span>
        <span style="color: #008800; font-weight: bold">for</span> i <span style="color: #000000; font-weight: bold">in</span> <span style="color: #007020">range</span> (<span style="color: #007020">len</span>(<span style="color: #007020">self</span><span style="color: #333333">.</span>trans)):
                 <span style="color: #008800; font-weight: bold">print</span><span style="background-color: #fff0f0">&#39;-&#39;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">80</span>
                 <span style="color: #008800; font-weight: bold">print</span> <span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\t</span><span style="background-color: #fff0f0">&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>trans[i],<span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\t\t</span><span style="background-color: #fff0f0">&quot;</span>,<span style="color: #007020">self</span><span style="color: #333333">.</span>trantype[i],<span style="color: #007020">self</span><span style="color: #333333">.</span>transtime[i]
                 <span style="color: #008800; font-weight: bold">print</span><span style="background-color: #fff0f0">&#39;-&#39;</span><span style="color: #333333">*</span><span style="color: #0000DD; font-weight: bold">80</span>
             

<span style="color: #008800; font-weight: bold">print</span> (<span style="background-color: #fff0f0">&quot;Entering in Program&quot;</span>)
raj<span style="color: #333333">=</span>Accounts(<span style="background-color: #fff0f0">&quot;Raj Dubey&quot;</span>,<span style="color: #0000DD; font-weight: bold">100</span>)
raj<span style="color: #333333">.</span>showbal()
raj<span style="color: #333333">.</span>deposit(<span style="color: #0000DD; font-weight: bold">3000</span>)
raj<span style="color: #333333">.</span>showbal()
raj<span style="color: #333333">.</span>withdraw(<span style="color: #0000DD; font-weight: bold">1200</span>)
raj<span style="color: #333333">.</span>showbal()
raj<span style="color: #333333">.</span>deposit(<span style="color: #0000DD; font-weight: bold">564</span>)
raj<span style="color: #333333">.</span>showbal()
raj<span style="color: #333333">.</span>transactions()
mansur<span style="color: #333333">=</span>Accounts(<span style="background-color: #fff0f0">&quot;Mansur Alam&quot;</span>,<span style="color: #0000DD; font-weight: bold">1</span>)
mansur<span style="color: #333333">.</span>showbal()
mansur<span style="color: #333333">.</span>deposit(<span style="color: #0000DD; font-weight: bold">3000</span>)
mansur<span style="color: #333333">.</span>withdraw(<span style="color: #0000DD; font-weight: bold">564</span>)
mansur<span style="color: #333333">.</span>transactions()
</pre></div>

<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

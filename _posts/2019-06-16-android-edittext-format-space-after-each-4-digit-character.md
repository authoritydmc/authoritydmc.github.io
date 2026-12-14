---
layout: post
title: "Android :Edittext Format space after Each 4 digit/Character"
date: 2019-06-16T00:51:00.001+05:30
---

<!-- HTML generated using hilite.me --><br />
<div style="background: #f0f0f0; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
Replace EditText with your EditText Variable<br />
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
45</pre>
</td><td><pre style="line-height: 125%; margin: 0;">EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">addTextChangedListener</span><span style="color: #666666;">(</span><span style="color: #007020; font-weight: bold;">new</span> TextWatcher<span style="color: #666666;">()</span> <span style="color: #666666;">{</span>

   
                    <span style="color: #902000;">byte</span> count1 <span style="color: #666666;">=</span> <span style="color: #40a070;">0</span><span style="color: #666666;">;</span>
                    <span style="color: #902000;">byte</span> count2 <span style="color: #666666;">=</span> <span style="color: #40a070;">0</span><span style="color: #666666;">;</span>
                    <span style="color: #555555; font-weight: bold;">@Override</span>
                    <span style="color: #007020; font-weight: bold;">public</span> <span style="color: #902000;">void</span> <span style="color: #06287e;">beforeTextChanged</span><span style="color: #666666;">(</span>CharSequence s<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> start<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> count<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> after<span style="color: #666666;">)</span> <span style="color: #666666;">{</span>
                        count1 <span style="color: #666666;">=</span> <span style="color: #666666;">(</span><span style="color: #902000;">byte</span><span style="color: #666666;">)</span>s<span style="color: #666666;">.</span><span style="color: #4070a0;">length</span><span style="color: #666666;">();</span>


                    <span style="color: #666666;">}</span>

                    <span style="color: #555555; font-weight: bold;">@Override</span>
                    <span style="color: #007020; font-weight: bold;">public</span> <span style="color: #902000;">void</span> <span style="color: #06287e;">onTextChanged</span><span style="color: #666666;">(</span>CharSequence s<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> start<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> before<span style="color: #666666;">,</span> <span style="color: #902000;">int</span> count<span style="color: #666666;">)</span> <span style="color: #666666;">{</span>
                        count2 <span style="color: #666666;">=</span> <span style="color: #666666;">(</span><span style="color: #902000;">byte</span><span style="color: #666666;">)</span>s<span style="color: #666666;">.</span><span style="color: #4070a0;">length</span><span style="color: #666666;">();</span>
                    <span style="color: #666666;">}</span>

                    <span style="color: #555555; font-weight: bold;">@Override</span>
                    <span style="color: #007020; font-weight: bold;">public</span> <span style="color: #902000;">void</span> <span style="color: #06287e;">afterTextChanged</span><span style="color: #666666;">(</span>Editable s<span style="color: #666666;">)</span> <span style="color: #666666;">{</span>
                   

                            String initial <span style="color: #666666;">=</span> EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">getText</span><span style="color: #666666;">().</span><span style="color: #4070a0;">toString</span><span style="color: #666666;">();</span> 

                            String formatted <span style="color: #666666;">=</span> <span style="color: #4070a0;">""</span><span style="color: #666666;">;</span>
                            String preFormat <span style="color: #666666;">=</span> initial<span style="color: #666666;">.</span><span style="color: #4070a0;">replaceAll</span><span style="color: #666666;">(</span><span style="color: #4070a0;">"-"</span><span style="color: #666666;">,</span> <span style="color: #4070a0;">""</span><span style="color: #666666;">);</span>

                            <span style="color: #007020; font-weight: bold;">if</span> <span style="color: #666666;">(</span>preFormat<span style="color: #666666;">.</span><span style="color: #4070a0;">length</span><span style="color: #666666;">()</span> <span style="color: #666666;">%</span> <span style="color: #40a070;">4</span> <span style="color: #666666;">==</span> <span style="color: #40a070;">0</span> <span style="color: #666666;">&amp;&amp;</span> <span style="color: #666666;">(</span>count2 <span style="color: #666666;">-</span> count1 <span style="color: #666666;">&gt;</span> <span style="color: #40a070;">0</span><span style="color: #666666;">))</span> <span style="color: #666666;">{</span>

                                <span style="color: #007020; font-weight: bold;">for</span> <span style="color: #666666;">(</span><span style="color: #902000;">int</span> i <span style="color: #666666;">=</span> <span style="color: #40a070;">0</span><span style="color: #666666;">;</span> i <span style="color: #666666;">&lt;</span> preFormat<span style="color: #666666;">.</span><span style="color: #4070a0;">length</span><span style="color: #666666;">();</span> i<span style="color: #666666;">++)</span> <span style="color: #666666;">{</span>
                                    formatted <span style="color: #666666;">+=</span> preFormat<span style="color: #666666;">.</span><span style="color: #4070a0;">charAt</span><span style="color: #666666;">(</span>i<span style="color: #666666;">);</span>
                                <span style="color: #007020; font-weight: bold;">if</span> <span style="color: #666666;">(((</span>i <span style="color: #666666;">+</span> <span style="color: #40a070;">1</span><span style="color: #666666;">)</span> <span style="color: #666666;">%</span> <span style="color: #40a070;">4</span><span style="color: #666666;">)</span> <span style="color: #666666;">==</span> <span style="color: #40a070;">0</span><span style="color: #666666;">)</span>
                                        formatted <span style="color: #666666;">+=</span> <span style="color: #4070a0;">"-"</span><span style="color: #666666;">;</span>


                                <span style="color: #666666;">}</span>
                               EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">removeTextChangedListener</span><span style="color: #666666;">(</span><span style="color: #007020; font-weight: bold;">this</span><span style="color: #666666;">);</span>
                                EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">setText</span><span style="color: #666666;">(</span>formatted<span style="color: #666666;">);</span>
                                EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">setSelection</span><span style="color: #666666;">(</span>formatted<span style="color: #666666;">.</span><span style="color: #4070a0;">length</span><span style="color: #666666;">());</span>
                                EditText<span style="color: #666666;">.</span><span style="color: #4070a0;">addTextChangedListener</span><span style="color: #666666;">(</span><span style="color: #007020; font-weight: bold;">this</span><span style="color: #666666;">);</span>


                            <span style="color: #666666;">}</span>
                        
                    <span style="color: #666666;">}</span>
                <span style="color: #666666;">});</span>
</pre>
</td></tr>
</tbody></table>
</div>

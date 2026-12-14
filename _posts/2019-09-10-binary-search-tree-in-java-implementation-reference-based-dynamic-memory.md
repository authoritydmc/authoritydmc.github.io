---
layout: post
title: "Binary Search Tree in Java implementation (reference based, dynamic memory)"
date: 2019-09-10T11:56:00.000+05:30
tags:
  - "beginner programming"
  - "java"
  - "Programming"
---

<!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><table><tr><td><pre style="margin: 0; line-height: 125%">  1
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
 68
 69
 70
 71
 72
 73
 74
 75
 76
 77
 78
 79
 80
 81
 82
 83
 84
 85
 86
 87
 88
 89
 90
 91
 92
 93
 94
 95
 96
 97
 98
 99
100
101
102
103
104
105
106
107
108
109
110
111
112
113
114
115
116
117
118
119
120
121
122
123
124</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #008800; font-weight: bold">import</span> <span style="color: #0e84b5; font-weight: bold">java.util.Scanner</span><span style="color: #333333">;</span>
 <span style="color: #008800; font-weight: bold">class</span> <span style="color: #BB0066; font-weight: bold">BST</span> <span style="color: #333333">{</span>
    <span style="color: #008800; font-weight: bold">static</span> BST<span style="color: #333333">.</span><span style="color: #0000CC">Node</span> root <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">;</span>
    <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">insert</span><span style="color: #333333">(</span><span style="color: #333399; font-weight: bold">int</span> num<span style="color: #333333">)</span> <span style="color: #333333">{</span>
        <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>root <span style="color: #333333">==</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span> <span style="color: #333333">{</span>
            root <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">new</span> BST<span style="color: #333333">.</span><span style="color: #0000CC">Node</span><span style="color: #333333">(</span>num<span style="color: #333333">);</span>
        <span style="color: #333333">}</span> <span style="color: #008800; font-weight: bold">else</span> <span style="color: #333333">{</span><span style="color: #888888">// root node is not empty</span>
            BST<span style="color: #333333">.</span><span style="color: #0000CC">Node</span> temp <span style="color: #333333">=</span> root<span style="color: #333333">;</span>
            <span style="color: #008800; font-weight: bold">while</span> <span style="color: #333333">(</span>temp <span style="color: #333333">!=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span> <span style="color: #333333">{</span>

                <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>num <span style="color: #333333">&lt;=</span> temp<span style="color: #333333">.</span><span style="color: #0000CC">getVal</span><span style="color: #333333">())</span> <span style="color: #333333">{</span>
                    <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>temp<span style="color: #333333">.</span><span style="color: #0000CC">getLeft</span><span style="color: #333333">()</span> <span style="color: #333333">!=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span>
                        temp <span style="color: #333333">=</span> temp<span style="color: #333333">.</span><span style="color: #0000CC">getLeft</span><span style="color: #333333">();</span>
                    <span style="color: #008800; font-weight: bold">else</span> <span style="color: #333333">{</span>
                        temp<span style="color: #333333">.</span><span style="color: #0000CC">setLeft</span><span style="color: #333333">(</span><span style="color: #008800; font-weight: bold">new</span> Node<span style="color: #333333">(</span>num<span style="color: #333333">));</span>
                        <span style="color: #008800; font-weight: bold">break</span><span style="color: #333333">;</span>
                    <span style="color: #333333">}</span>
                <span style="color: #333333">}</span> <span style="color: #008800; font-weight: bold">else</span> <span style="color: #333333">{</span>
                    <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>temp<span style="color: #333333">.</span><span style="color: #0000CC">getRight</span><span style="color: #333333">()</span> <span style="color: #333333">!=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span>
                        temp <span style="color: #333333">=</span> temp<span style="color: #333333">.</span><span style="color: #0000CC">getRight</span><span style="color: #333333">();</span>
                    <span style="color: #008800; font-weight: bold">else</span> <span style="color: #333333">{</span>


                        temp<span style="color: #333333">.</span><span style="color: #0000CC">setRight</span><span style="color: #333333">(</span><span style="color: #008800; font-weight: bold">new</span> Node<span style="color: #333333">(</span>num<span style="color: #333333">));</span>
                        <span style="color: #008800; font-weight: bold">break</span><span style="color: #333333">;</span>
                    <span style="color: #333333">}</span>

                <span style="color: #333333">}</span>

            <span style="color: #333333">}</span>


        <span style="color: #333333">}</span>
    <span style="color: #333333">}</span>

    <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">search</span><span style="color: #333333">(</span><span style="color: #333399; font-weight: bold">int</span> num<span style="color: #333333">,</span> Node root<span style="color: #333333">)</span> <span style="color: #333333">{</span>
        <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>root <span style="color: #333333">==</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span> <span style="color: #333333">{</span>
            System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Number is not present &quot;</span><span style="color: #333333">);</span>
            <span style="color: #008800; font-weight: bold">return</span><span style="color: #333333">;</span>
        <span style="color: #333333">}</span>
        <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>root<span style="color: #333333">.</span><span style="color: #0000CC">getVal</span><span style="color: #333333">()</span> <span style="color: #333333">==</span> num<span style="color: #333333">)</span> <span style="color: #333333">{</span>
            System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Number is present &quot;</span><span style="color: #333333">);</span>
        <span style="color: #333333">}</span> <span style="color: #008800; font-weight: bold">else</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>num <span style="color: #333333">&lt;</span> root<span style="color: #333333">.</span><span style="color: #0000CC">getVal</span><span style="color: #333333">())</span> search<span style="color: #333333">(</span>num<span style="color: #333333">,</span> root<span style="color: #333333">.</span><span style="color: #0000CC">getLeft</span><span style="color: #333333">());</span>
            <span style="color: #008800; font-weight: bold">else</span> <span style="color: #0066BB; font-weight: bold">search</span><span style="color: #333333">(</span>num<span style="color: #333333">,</span> root<span style="color: #333333">.</span><span style="color: #0000CC">getRight</span><span style="color: #333333">());</span>
        <span style="color: #333333">}</span>


    <span style="color: #333333">}</span>

    <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">display</span><span style="color: #333333">(</span>Node root<span style="color: #333333">)</span> <span style="color: #333333">{</span>
        <span style="color: #008800; font-weight: bold">if</span> <span style="color: #333333">(</span>root <span style="color: #333333">==</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">)</span>
            <span style="color: #008800; font-weight: bold">return</span><span style="color: #333333">;</span>
        display<span style="color: #333333">(</span>root<span style="color: #333333">.</span><span style="color: #0000CC">getLeft</span><span style="color: #333333">());</span>
        System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">println</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot; &quot;</span> <span style="color: #333333">+</span> root<span style="color: #333333">.</span><span style="color: #0000CC">getVal</span><span style="color: #333333">()</span> <span style="color: #333333">+</span> <span style="background-color: #fff0f0">&quot; &quot;</span><span style="color: #333333">);</span>
        display<span style="color: #333333">(</span>root<span style="color: #333333">.</span><span style="color: #0000CC">getRight</span><span style="color: #333333">());</span>

    <span style="color: #333333">}</span>

    <span style="color: #008800; font-weight: bold">public</span> <span style="color: #008800; font-weight: bold">static</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">main</span><span style="color: #333333">(</span>String<span style="color: #333333">[]</span> args<span style="color: #333333">)</span> <span style="color: #333333">{</span>
        BST bst<span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">new</span> BST<span style="color: #333333">();</span>
        <span style="color: #333399; font-weight: bold">byte</span> choice <span style="color: #333333">=</span> <span style="color: #0000DD; font-weight: bold">0</span><span style="color: #333333">;</span>
        <span style="color: #008800; font-weight: bold">while</span> <span style="color: #333333">(</span>choice <span style="color: #333333">!=</span> <span style="color: #0000DD; font-weight: bold">4</span><span style="color: #333333">)</span> <span style="color: #333333">{</span>
            <span style="color: #333399; font-weight: bold">int</span> num<span style="color: #333333">;</span>

            Scanner in <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">new</span> Scanner<span style="color: #333333">(</span>System<span style="color: #333333">.</span><span style="color: #0000CC">in</span><span style="color: #333333">);</span>
            System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">print</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;\nPress \n1 to insert \n2. To search \n3. Display \n4 to exit-&gt;&quot;</span><span style="color: #333333">);</span>
            choice <span style="color: #333333">=</span> in<span style="color: #333333">.</span><span style="color: #0000CC">nextByte</span><span style="color: #333333">();</span>
            <span style="color: #008800; font-weight: bold">switch</span> <span style="color: #333333">(</span>choice<span style="color: #333333">)</span> <span style="color: #333333">{</span>
                <span style="color: #008800; font-weight: bold">case</span> <span style="color: #0000DD; font-weight: bold">1</span><span style="color: #333333">:</span>
                    System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">print</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Enter the number -&gt;&quot;</span><span style="color: #333333">);</span>
                    num <span style="color: #333333">=</span> in<span style="color: #333333">.</span><span style="color: #0000CC">nextInt</span><span style="color: #333333">();</span>
                    bst<span style="color: #333333">.</span><span style="color: #0000CC">insert</span><span style="color: #333333">(</span>num<span style="color: #333333">);</span>
                    <span style="color: #008800; font-weight: bold">break</span><span style="color: #333333">;</span>
                <span style="color: #008800; font-weight: bold">case</span> <span style="color: #0000DD; font-weight: bold">2</span><span style="color: #333333">:</span>
                    System<span style="color: #333333">.</span><span style="color: #0000CC">out</span><span style="color: #333333">.</span><span style="color: #0000CC">print</span><span style="color: #333333">(</span><span style="background-color: #fff0f0">&quot;Enter the Number &quot;</span><span style="color: #333333">);</span>
                    num <span style="color: #333333">=</span> in<span style="color: #333333">.</span><span style="color: #0000CC">nextInt</span><span style="color: #333333">();</span>
                    bst<span style="color: #333333">.</span><span style="color: #0000CC">search</span><span style="color: #333333">(</span>num<span style="color: #333333">,</span> root<span style="color: #333333">);</span>
                    <span style="color: #008800; font-weight: bold">break</span><span style="color: #333333">;</span>
                <span style="color: #008800; font-weight: bold">case</span> <span style="color: #0000DD; font-weight: bold">3</span><span style="color: #333333">:</span>
                    bst<span style="color: #333333">.</span><span style="color: #0000CC">display</span><span style="color: #333333">(</span>root<span style="color: #333333">);</span>


            <span style="color: #333333">}</span>

        <span style="color: #333333">}</span>

    <span style="color: #333333">}</span>

    <span style="color: #008800; font-weight: bold">private</span> <span style="color: #008800; font-weight: bold">static</span> <span style="color: #008800; font-weight: bold">class</span> <span style="color: #BB0066; font-weight: bold">Node</span> <span style="color: #333333">{</span>
        <span style="color: #008800; font-weight: bold">private</span> <span style="color: #333399; font-weight: bold">int</span> val<span style="color: #333333">;</span>
        <span style="color: #008800; font-weight: bold">private</span> Node left <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">;</span>
        <span style="color: #008800; font-weight: bold">private</span> Node right <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">null</span><span style="color: #333333">;</span>

        <span style="color: #008800; font-weight: bold">public</span> <span style="color: #0066BB; font-weight: bold">Node</span><span style="color: #333333">(</span><span style="color: #333399; font-weight: bold">int</span> i<span style="color: #333333">)</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">this</span><span style="color: #333333">.</span><span style="color: #0000CC">val</span> <span style="color: #333333">=</span> i<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">int</span> <span style="color: #0066BB; font-weight: bold">getVal</span><span style="color: #333333">()</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">return</span> val<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">setVal</span><span style="color: #333333">(</span><span style="color: #333399; font-weight: bold">int</span> val<span style="color: #333333">)</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">this</span><span style="color: #333333">.</span><span style="color: #0000CC">val</span> <span style="color: #333333">=</span> val<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> Node <span style="color: #0066BB; font-weight: bold">getLeft</span><span style="color: #333333">()</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">return</span> left<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">setLeft</span><span style="color: #333333">(</span>Node left<span style="color: #333333">)</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">this</span><span style="color: #333333">.</span><span style="color: #0000CC">left</span> <span style="color: #333333">=</span> left<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> Node <span style="color: #0066BB; font-weight: bold">getRight</span><span style="color: #333333">()</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">return</span> right<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

        <span style="color: #008800; font-weight: bold">public</span> <span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">setRight</span><span style="color: #333333">(</span>Node right<span style="color: #333333">)</span> <span style="color: #333333">{</span>
            <span style="color: #008800; font-weight: bold">this</span><span style="color: #333333">.</span><span style="color: #0000CC">right</span> <span style="color: #333333">=</span> right<span style="color: #333333">;</span>
        <span style="color: #333333">}</span>

    <span style="color: #333333">}</span>
<span style="color: #333333">}</span>
</pre></td></tr></table></div>
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<script src="//onlinegdb.com/embed/js/BkPbfp48r?theme=dark"></script>
<!-- Frrb btee -->
<ins class="adsbygoogle"
     style="display:block"
     data-ad-client="ca-pub-9739122904874887"
     data-ad-slot="1720068799"
     data-ad-format="auto"
     data-full-width-responsive="true"></ins>
<script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>

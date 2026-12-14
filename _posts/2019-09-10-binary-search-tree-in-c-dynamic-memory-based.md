---
layout: post
title: "Binary Search Tree in C++( dynamic memory based )"
date: 2019-09-10T11:48:00.001+05:30
tags:
  - "beginner programming"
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
124
125
126
127
128</pre></td><td><pre style="margin: 0; line-height: 125%"><span style="color: #557799">#include&lt;bits/stdc++.h&gt;</span>
<span style="color: #008800; font-weight: bold">using</span> <span style="color: #008800; font-weight: bold">namespace</span> std;
<span style="color: #008800; font-weight: bold">struct</span> bst
{
    <span style="color: #333399; font-weight: bold">int</span> val;
    bst <span style="color: #333333">*</span>left,<span style="color: #333333">*</span>right;

};
bst <span style="color: #333333">*</span>root<span style="color: #333333">=</span>nullptr;
<span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">srch</span>(<span style="color: #333399; font-weight: bold">int</span> num,bst <span style="color: #333333">*</span> head)
{<span style="color: #008800; font-weight: bold">if</span> (head<span style="color: #333333">==</span>nullptr){
cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">Number is not present</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\a</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #333333">&lt;&lt;</span>endl;
<span style="color: #008800; font-weight: bold">return</span>;
}
<span style="color: #008800; font-weight: bold">if</span> (head<span style="color: #333333">-&gt;</span>val<span style="color: #333333">==</span>num)
{
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">Number is present</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\a</span><span style="background-color: #fff0f0">&quot;</span>;
    <span style="color: #008800; font-weight: bold">return</span>;
}

<span style="color: #008800; font-weight: bold">else</span>
{

    <span style="color: #008800; font-weight: bold">if</span>(num<span style="color: #333333">&lt;</span>head<span style="color: #333333">-&gt;</span>val) srch(num,head<span style="color: #333333">-&gt;</span>left);
    <span style="color: #008800; font-weight: bold">else</span> srch(num,head<span style="color: #333333">-&gt;</span>right);
}


}
<span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">insrt</span>(<span style="color: #333399; font-weight: bold">int</span> num)
{
     bst <span style="color: #333333">*</span>node<span style="color: #333333">=</span><span style="color: #008800; font-weight: bold">new</span> bst;
    node<span style="color: #333333">-&gt;</span>val<span style="color: #333333">=</span>num;
    node<span style="color: #333333">-&gt;</span>left<span style="color: #333333">=</span>node<span style="color: #333333">-&gt;</span>right<span style="color: #333333">=</span>nullptr;
<span style="color: #008800; font-weight: bold">if</span>(root<span style="color: #333333">==</span>nullptr)
{

    root<span style="color: #333333">=</span>node;

}<span style="color: #008800; font-weight: bold">else</span>
{bst <span style="color: #333333">*</span> temp<span style="color: #333333">=</span>root;
<span style="color: #008800; font-weight: bold">while</span>(temp<span style="color: #333333">!=</span>nullptr)
{
    <span style="color: #008800; font-weight: bold">if</span>(num<span style="color: #333333">&lt;=</span>temp<span style="color: #333333">-&gt;</span>val)
    {<span style="color: #888888">// to the left</span>

        <span style="color: #008800; font-weight: bold">if</span> (temp<span style="color: #333333">-&gt;</span>left<span style="color: #333333">!=</span>nullptr)
            temp<span style="color: #333333">=</span>temp<span style="color: #333333">-&gt;</span>left;

         <span style="color: #008800; font-weight: bold">else</span>   {temp<span style="color: #333333">-&gt;</span>left<span style="color: #333333">=</span>node;
         <span style="color: #008800; font-weight: bold">return</span>;
         }


    }<span style="color: #008800; font-weight: bold">else</span>
    {<span style="color: #888888">// goto r1111ight</span>
        <span style="color: #008800; font-weight: bold">if</span>(temp<span style="color: #333333">-&gt;</span>right<span style="color: #333333">!=</span>nullptr)
        {

            temp<span style="color: #333333">=</span>temp<span style="color: #333333">-&gt;</span>right;
        }<span style="color: #008800; font-weight: bold">else</span>
        {
           temp<span style="color: #333333">-&gt;</span>right<span style="color: #333333">=</span>node;
           <span style="color: #008800; font-weight: bold">return</span>;

        }

    }



}


}

}
<span style="color: #333399; font-weight: bold">void</span> <span style="color: #0066BB; font-weight: bold">display</span>(bst <span style="color: #333333">*</span> head)
{<span style="color: #008800; font-weight: bold">if</span>(head<span style="color: #333333">==</span>nullptr)
<span style="color: #008800; font-weight: bold">return</span>;
display(head<span style="color: #333333">-&gt;</span>left);
cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot; &quot;</span><span style="color: #333333">&lt;&lt;</span>head<span style="color: #333333">-&gt;</span>val<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot; &quot;</span>;
display(head<span style="color: #333333">-&gt;</span>right);


}
<span style="color: #333399; font-weight: bold">int</span> <span style="color: #0066BB; font-weight: bold">main</span>()
{
<span style="color: #333399; font-weight: bold">char</span> ch;
   <span style="color: #008800; font-weight: bold">do</span>
    {
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">Press</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">1 To insert</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">2. to display </span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0"> 3. to search</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">q to exit---&gt;&quot;</span>;
    ch<span style="color: #333333">=</span>getchar();
    <span style="color: #008800; font-weight: bold">if</span>(ch<span style="color: #333333">==</span><span style="color: #0044DD">&#39;1&#39;</span>)
    {<span style="color: #333399; font-weight: bold">int</span> i;
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">enter number to insert--&gt;&quot;</span>;
    cin<span style="color: #333333">&gt;&gt;</span>i;
        insrt(i);
       cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\t</span><span style="background-color: #fff0f0">display</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\n</span><span style="background-color: #fff0f0">&quot;</span>;
        display(root);
        cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\n</span><span style="background-color: #fff0f0">&quot;</span>;
    }

    <span style="color: #008800; font-weight: bold">if</span> (ch<span style="color: #333333">==</span><span style="color: #0044DD">&#39;2&#39;</span>)


    {cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\t</span><span style="background-color: #fff0f0">display</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\n</span><span style="background-color: #fff0f0">&quot;</span>;
        display(root);
        cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">_________________________</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n\n</span><span style="background-color: #fff0f0">&quot;</span>;

    }

    <span style="color: #008800; font-weight: bold">if</span>(ch<span style="color: #333333">==</span><span style="color: #0044DD">&#39;3&#39;</span>)
    {
        <span style="color: #333399; font-weight: bold">int</span> i;
        cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot;</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">NUMBER TO SEARCH--&gt;&quot;</span>;
        cin<span style="color: #333333">&gt;&gt;</span>i;
        srch(i,root);

    }fflush(stdin);
    cout<span style="color: #333333">&lt;&lt;</span><span style="background-color: #fff0f0">&quot; </span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">press Enter key to continue</span><span style="color: #666666; font-weight: bold; background-color: #fff0f0">\n</span><span style="background-color: #fff0f0">&quot;</span>;

    getchar();
    }<span style="color: #008800; font-weight: bold">while</span>
    (ch<span style="color: #333333">!=</span><span style="color: #0044DD">&#39;q&#39;</span>);


}
</pre></td></tr></table></div>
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
</script><script src="//onlinegdb.com/embed/js/rJRZlT4US?theme=dark"></script>

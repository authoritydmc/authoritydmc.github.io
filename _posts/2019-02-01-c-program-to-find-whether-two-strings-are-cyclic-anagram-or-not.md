---
layout: post
title: "C program to find whether two Strings are cyclic Anagram or not"
date: 2019-02-01T13:13:00.003+05:30
tags:
  - "beginner programming"
  - "c"
  - "Programming"
---

Example 1.first String: abcd<br />
<div>
&nbsp;second string:dabc&nbsp;</div>
<div>
output:They are cyclic anagram</div>
<div>
2.</div>
<div>
&nbsp;first String: abcd<br />
<div>
&nbsp;second string:dcab</div>
<div>
output:They are not&nbsp; cyclic anagram</div>
</div>
<div>
CODE:<br />
<br /></div>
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
63</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #557799;">#</span>include<string .h=""></string></pre>
<pre style="line-height: 125%; margin: 0;"><span style="background-color: #ffaaaa; color: red;">#</span>include<stdio .h="">

    <span style="color: #333399; font-weight: bold;">int</span> main() {

        <span style="color: #333399; font-weight: bold;">char</span> s[<span style="color: #0000dd; font-weight: bold;">100</span>], b[<span style="color: #0000dd; font-weight: bold;">100</span>], temp;

        <span style="color: #333399; font-weight: bold;">int</span> n, len, i;

        printf(<span style="background-color: #fff0f0;">"Enter the String</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>);
        scanf(<span style="background-color: #fff0f0;">"%s"</span>, s);
        printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">Entered String=%s"</span>, s);
        printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">Enter String to be matched-&gt;"</span>);
        scanf(<span style="background-color: #fff0f0;">"%s"</span>, b);
        printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">Entered String to be matched-&gt;%s"</span>, b);
        len <span style="color: #333333;">=</span> strlen(s);
        <span style="color: #008800; font-weight: bold;">if</span> (len <span style="color: #333333;">!=</span> strlen(b)) {
            printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">they are not cyclic anagram</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>);
            getchar();
            <span style="color: #008800; font-weight: bold;">return</span> <span style="color: #0000dd; font-weight: bold;">0</span>;
        }

        <span style="color: #008800; font-weight: bold;">if</span> (strcmp(s, b) <span style="color: #333333;">==</span> <span style="color: #0000dd; font-weight: bold;">0</span>) {
            printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">They are cyclic anagram</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>);
            getchar();
            <span style="color: #008800; font-weight: bold;">return</span> <span style="color: #0000dd; font-weight: bold;">0</span>;
        }

        <span style="color: #008800; font-weight: bold;">for</span> (i <span style="color: #333333;">=</span> <span style="color: #0000dd; font-weight: bold;">0</span>; i <span style="color: #333333;">&lt;</span> len; i<span style="color: #333333;">++</span>) {

            temp <span style="color: #333333;">=</span> b[len <span style="color: #333333;">-</span> <span style="color: #0000dd; font-weight: bold;">1</span>];

            <span style="color: #008800; font-weight: bold;">for</span> (n <span style="color: #333333;">=</span> len <span style="color: #333333;">-</span> <span style="color: #0000dd; font-weight: bold;">1</span>; n <span style="color: #333333;">&gt;=</span> <span style="color: #0000dd; font-weight: bold;">0</span>; n<span style="color: #333333;">--</span>)

            {

                b[n] <span style="color: #333333;">=</span> b[n <span style="color: #333333;">-</span> <span style="color: #0000dd; font-weight: bold;">1</span>];

            }

            b[<span style="color: #0000dd; font-weight: bold;">0</span>] <span style="color: #333333;">=</span> temp;

            <span style="color: #008800; font-weight: bold;">if</span> (strcmp(s, b) <span style="color: #333333;">==</span> <span style="color: #0000dd; font-weight: bold;">0</span>)

            {

                printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">they are cyclic anagram</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>);

                getchar();

                <span style="color: #008800; font-weight: bold;">return</span> <span style="color: #0000dd; font-weight: bold;">0</span>;

            }

        }

        printf(<span style="background-color: #fff0f0;">"</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">They are not cyclic anagram ....</span><span style="background-color: #fff0f0; color: #666666; font-weight: bold;">\n</span><span style="background-color: #fff0f0;">"</span>);

        getchar();

        <span style="color: #008800; font-weight: bold;">return</span> <span style="color: #0000dd; font-weight: bold;">0</span>;

    }
</stdio></pre>
</td></tr>
</tbody></table>
</div>
<div>
<br /></div>
<div>
EXECUTE:<a href="https://onlinegdb.com/By1NwObNE">https://onlinegdb.com/By1NwObNE</a></div>
<script src="//onlinegdb.com/embed/js/By1NwObNE?theme=dark"></script>

<br />
<div>
<br /></div>

---
layout: post
title: "bank account simple project on python ."
date: 2018-03-19T00:12:00.001+05:30
tags:
  - "python programming"
---

<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<!-- HTML generated using hilite.me --><br />
<div style="background: #f0f0f0; border-width: 0.1em 0.1em 0.1em 0.8em; border: solid gray; overflow: auto; padding: 0.2em 0.6em; width: auto;">
<table><tbody>
<tr><td><pre style="line-height: 125%; margin: 0;">  1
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
128
129
130
131
132
133
134
135
136
137
138
139
140
141
142
143</pre>
</td><td><pre style="line-height: 125%; margin: 0;"><span style="color: #007020; font-weight: bold;">import</span> <span style="color: #0e84b5; font-weight: bold;">pickle</span>

accounts<span style="color: #666666;">=</span><span style="color: #007020;">dict</span>()
<span style="color: #007020; font-weight: bold;">class</span> <span style="color: #0e84b5; font-weight: bold;">Account</span>:
    <span style="color: #4070a0; font-style: italic;">"""SImple bank account """</span>

    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">__init__</span>(<span style="color: #007020;">self</span>,name,balance):
        <span style="color: #007020;">self</span><span style="color: #666666;">.</span>name<span style="color: #666666;">=</span>name
        <span style="color: #007020;">self</span><span style="color: #666666;">.</span>balance<span style="color: #666666;">=</span>balance

    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">getname</span>(<span style="color: #007020;">self</span>):
        <span style="color: #007020; font-weight: bold;">return</span> <span style="color: #007020;">self</span><span style="color: #666666;">.</span>name



    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">deposit</span>(<span style="color: #007020;">self</span>,amount):
        <span style="color: #007020; font-weight: bold;">if</span> amount<span style="color: #666666;">&gt;</span><span style="color: #40a070;">0</span>:
            <span style="color: #007020;">self</span><span style="color: #666666;">.</span>balance<span style="color: #666666;">+=</span>amount
    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">withdraw</span>(<span style="color: #007020;">self</span>,amount):
        <span style="color: #007020; font-weight: bold;">try</span>:
            <span style="color: #007020; font-weight: bold;">assert</span> (amount<span style="color: #666666;">&gt;</span><span style="color: #40a070;">0</span>)
        <span style="color: #007020; font-weight: bold;">except</span>:
            <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"NO negative amount could be withdrawn"</span>)
        <span style="color: #007020; font-weight: bold;">try</span>:
            <span style="color: #007020; font-weight: bold;">assert</span> (balance<span style="color: #666666;">-</span>amount<span style="color: #666666;">&gt;</span><span style="color: #40a070;">0</span>)
        <span style="color: #007020; font-weight: bold;">except</span> :
            <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"maximum balance that could be withdrawn ="</span>,balance)
        balance<span style="color: #666666;">-=</span>amount
    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">showbalance</span>(<span style="color: #007020;">self</span>):
        <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"*"</span><span style="color: #666666;">*</span><span style="color: #40a070;">80</span>,<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n\t\t</span><span style="color: #4070a0;">Current Balance-&gt;"</span>,<span style="color: #007020;">self</span><span style="color: #666666;">.</span>balance,<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\b\n</span><span style="color: #4070a0;">"</span>,<span style="color: #4070a0;">"*"</span><span style="color: #666666;">*</span><span style="color: #40a070;">79</span>)
        <span style="color: #007020; font-weight: bold;">return</span> <span style="color: #007020;">self</span><span style="color: #666666;">.</span>balance

    <span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">getbalance</span>(<span style="color: #007020;">self</span>):
        <span style="color: #007020; font-weight: bold;">return</span>  <span style="color: #007020;">self</span><span style="color: #666666;">.</span>balance


<span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">new</span>():
    <span style="color: #007020; font-weight: bold;">while</span> <span style="color: #007020;">True</span>:
        name<span style="color: #666666;">=</span><span style="color: #4070a0;">''</span>
        <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">1.to Add an Account </span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">2.Deposit</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">3.Withdraw</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">4.View Balance</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">5.View All Accounts Currenty Available </span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">6.Exit   </span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;"> S or s to save "</span>)
        choice<span style="color: #666666;">=</span><span style="color: #007020;">input</span>()
        <span style="color: #007020; font-weight: bold;">if</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'1'</span>:
            name<span style="color: #666666;">=</span><span style="color: #007020;">input</span>(<span style="color: #4070a0;">"Enter name-&gt;"</span>)
            temp<span style="color: #666666;">=</span>Account(name,<span style="color: #40a070;">0.0</span>)
            accounts[name]<span style="color: #666666;">=</span>temp

        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'2'</span>:
            <span style="color: #007020; font-weight: bold;">if</span> name<span style="color: #666666;">==</span><span style="color: #4070a0;">''</span>:
                name<span style="color: #666666;">=</span><span style="color: #007020;">input</span>(<span style="color: #4070a0;">"Enter Name:-&gt;"</span>)
            <span style="color: #007020; font-weight: bold;">if</span> name <span style="color: #007020; font-weight: bold;">in</span> accounts<span style="color: #666666;">.</span>keys():
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"how much to add"</span>)
                amount<span style="color: #666666;">=</span><span style="color: #007020;">float</span>(<span style="color: #007020;">input</span>())
                <span style="color: #007020; font-weight: bold;">if</span> name <span style="color: #007020; font-weight: bold;">in</span> accounts:
                    temp<span style="color: #666666;">=</span>accounts[name]
                    temp<span style="color: #666666;">.</span>deposit(amount)
                <span style="color: #007020; font-weight: bold;">else</span>:
                    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'Error Account Do not exist '</span>)

        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'3'</span>:
            <span style="color: #007020; font-weight: bold;">if</span> name<span style="color: #666666;">==</span><span style="color: #4070a0;">''</span>:
                name<span style="color: #666666;">=</span><span style="color: #007020;">input</span>(<span style="color: #4070a0;">"Enter Name:-&gt;"</span>)
            <span style="color: #007020; font-weight: bold;">if</span> name <span style="color: #007020; font-weight: bold;">in</span> accounts<span style="color: #666666;">.</span>keys():
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"how much to Withdraw"</span>)
                amount<span style="color: #666666;">=</span><span style="color: #007020;">float</span>(<span style="color: #007020;">input</span>())
                <span style="color: #007020; font-weight: bold;">if</span> name <span style="color: #007020; font-weight: bold;">in</span> accounts:
                    temp<span style="color: #666666;">=</span>accounts[name]
                    temp<span style="color: #666666;">.</span>withdraw(amount)
                <span style="color: #007020; font-weight: bold;">else</span>:
                    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'Error Account Do not exist '</span>)
        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'4'</span>:
            <span style="color: #007020; font-weight: bold;">if</span> name<span style="color: #666666;">==</span><span style="color: #4070a0;">''</span>:
                name<span style="color: #666666;">=</span><span style="color: #007020;">input</span>(<span style="color: #4070a0;">"Enter Name:-&gt;"</span>)

            <span style="color: #007020; font-weight: bold;">if</span> name <span style="color: #007020; font-weight: bold;">in</span> accounts:
                temp<span style="color: #666666;">=</span>accounts[name]
                temp<span style="color: #666666;">.</span>showbalance()
            <span style="color: #007020; font-weight: bold;">else</span> :
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'Error Account Do not exist '</span>)
        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'6'</span>:
            <span style="color: #007020; font-weight: bold;">break</span>
        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'121'</span>:
            <span style="color: #007020; font-weight: bold;">print</span>(accounts)
        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'5'</span>:
            <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'*'</span><span style="color: #666666;">*</span><span style="color: #40a070;">120</span>)
            <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'</span><span style="color: #4070a0; font-weight: bold;">\n\t</span><span style="color: #4070a0;">Name</span><span style="color: #4070a0; font-weight: bold;">\t\t\t\t\t</span><span style="color: #4070a0;">Balance'</span>)
            <span style="color: #007020; font-weight: bold;">for</span> key <span style="color: #007020; font-weight: bold;">in</span> accounts<span style="color: #666666;">.</span>keys():
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'-'</span> <span style="color: #666666;">*</span> <span style="color: #40a070;">80</span>)
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'</span><span style="color: #4070a0; font-weight: bold;">\t</span><span style="color: #4070a0;">'</span>,key,<span style="color: #4070a0;">'</span><span style="color: #4070a0; font-weight: bold;">\t\t\t\t\t</span><span style="color: #4070a0;">'</span>,accounts[key]<span style="color: #666666;">.</span>getbalance())
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'-'</span> <span style="color: #666666;">*</span> <span style="color: #40a070;">80</span>)

            <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'*'</span> <span style="color: #666666;">*</span> <span style="color: #40a070;">120</span>)
        <span style="color: #007020; font-weight: bold;">elif</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'s'</span> <span style="color: #007020; font-weight: bold;">or</span> <span style="color: #4070a0;">'S'</span>:
            pic_file <span style="color: #666666;">=</span> <span style="color: #007020;">open</span>(<span style="color: #4070a0;">'account_dump'</span>, <span style="color: #4070a0;">'ab'</span>)
            key_file <span style="color: #666666;">=</span> <span style="color: #007020;">open</span>(<span style="color: #4070a0;">'keydump'</span>, <span style="color: #4070a0;">'wb'</span>)
            pickle<span style="color: #666666;">.</span>dump(accounts, key_file)
            key_file<span style="color: #666666;">.</span>close()
            <span style="color: #007020; font-weight: bold;">for</span> key <span style="color: #007020; font-weight: bold;">in</span> accounts<span style="color: #666666;">.</span>keys():
                temp <span style="color: #666666;">=</span> accounts[key]
                <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"temp being dumped"</span>, temp)
                temp<span style="color: #666666;">.</span>showbalance()
                pickle<span style="color: #666666;">.</span>dump(temp, pic_file, protocol<span style="color: #666666;">=</span>pickle<span style="color: #666666;">.</span>HIGHEST_PROTOCOL)
                pickle<span style="color: #666666;">.</span>dump(temp<span style="color: #666666;">.</span>balance, pic_file, protocol<span style="color: #666666;">=</span>pickle<span style="color: #666666;">.</span>HIGHEST_PROTOCOL)

            pic_file<span style="color: #666666;">.</span>close()
        <span style="color: #007020; font-weight: bold;">else</span> :
            <span style="color: #007020; font-weight: bold;">print</span> (<span style="color: #4070a0;">'Please give correct input '</span>)
            <span style="color: #007020; font-weight: bold;">pass</span>


<span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">load</span>():</pre>
<pre style="line-height: 125%; margin: 0;">    try:
       temp<span style="color: #666666;">=</span><span style="color: #007020;">open</span>(<span style="color: #4070a0;">'keydump'</span>,<span style="color: #4070a0;">'rb'</span>)
       temp2<span style="color: #666666;">=</span><span style="color: #007020;">open</span>(<span style="color: #4070a0;">'account_dump'</span>,<span style="color: #4070a0;">'rb'</span>)
    except Exception:</pre>
<pre style="line-height: 125%; margin: 0;">         print("NO previous record found . Start a new banking ")</pre>
<pre style="line-height: 125%; margin: 0;">         menu()</pre>
<pre style="line-height: 125%; margin: 0;">    details<span style="color: #666666;">=</span>pickle<span style="color: #666666;">.</span>load(temp2)
    key_details<span style="color: #666666;">=</span>pickle<span style="color: #666666;">.</span>load(temp)
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'printing Key details'</span>)
    <span style="color: #007020; font-weight: bold;">print</span>(key_details)
    <span style="color: #007020; font-weight: bold;">for</span> i <span style="color: #007020; font-weight: bold;">in</span> (key_details):
        details <span style="color: #666666;">=</span> pickle<span style="color: #666666;">.</span>load(temp2)
        <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"----1----"</span>,details<span style="color: #666666;">.</span>getbalance())
        accounts[i]<span style="color: #666666;">=</span>details
        details <span style="color: #666666;">=</span> pickle<span style="color: #666666;">.</span>load(temp2)
        <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">"----2----"</span>, details<span style="color: #666666;">.</span>getbalance())
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'printing acc details'</span>)
    <span style="color: #007020; font-weight: bold;">print</span>(accounts)
    <span style="color: #007020; font-weight: bold;">print</span>(<span style="color: #4070a0;">'loading complete'</span>)
    temp2<span style="color: #666666;">.</span>close()
    temp<span style="color: #666666;">.</span>close()
    new()

<span style="color: #007020; font-weight: bold;">def</span> <span style="color: #06287e;">menu</span>():
    choice<span style="color: #666666;">=</span><span style="color: #007020;">input</span>(<span style="color: #4070a0;">'1.NEW Banking ---RESTART</span><span style="color: #4070a0; font-weight: bold;">\n</span><span style="color: #4070a0;">2.Load-&gt;'</span>)
    <span style="color: #007020; font-weight: bold;">if</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'1'</span>:
        new()
    <span style="color: #007020; font-weight: bold;">if</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'2'</span>:
        load()
    <span style="color: #007020; font-weight: bold;">if</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'q'</span> <span style="color: #007020; font-weight: bold;">or</span> choice<span style="color: #666666;">==</span><span style="color: #4070a0;">'Q'</span>:

        <span style="color: #007020;">exit</span>()

    menu()

<span style="color: #007020; font-weight: bold;">if</span> __name__<span style="color: #666666;">==</span><span style="color: #4070a0;">"__main__"</span>:
    menu()
</pre>
</td></tr>
</tbody></table>
</div>
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

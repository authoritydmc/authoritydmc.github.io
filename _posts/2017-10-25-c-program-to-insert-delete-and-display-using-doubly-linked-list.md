---
layout: post
title: "C program to insert delete and display using doubly linked list..."
date: 2017-10-25T16:01:00.001+05:30
tags:
  - "c"
  - "Programming"
---

Wait for code to load....<br />
<br />
<br />
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<script src="//onlinegdb.com/embed/js/SJqZc6xC-"></script>

<br />
#include &lt;stdio.h&gt;<br />
#include &lt;stdlib.h&gt;<br />
struct node<br />
{<br />
&nbsp; int item;<br />
&nbsp; struct node *prev;<br />
&nbsp; struct node *next;<br />
};<br />
struct node *head = NULL;<br />
struct node *start = NULL;<br />
struct node *<br />
create_new_node ()<br />
{<br />
&nbsp; struct node *temp = (struct node *) malloc (sizeof (struct node));<br />
<br />
<br />
&nbsp; if (!temp)<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; printf (" memory not allocated ..exiting...\n");<br />
&nbsp; &nbsp; &nbsp; getchar ();<br />
&nbsp; &nbsp; &nbsp; exit (1);<br />
&nbsp; &nbsp; }<br />
&nbsp; return temp;<br />
}<br />
<br />
void<br />
insert (int x)<br />
{<br />
&nbsp; struct node *var = create_new_node ();<br />
<br />
&nbsp; var-&gt;item = x;<br />
&nbsp; var-&gt;next = NULL;<br />
&nbsp; if (start == NULL &amp;&amp; head == NULL)<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; var-&gt;prev = NULL;<br />
&nbsp; &nbsp; &nbsp; head = start = var;<br />
&nbsp; &nbsp; }<br />
&nbsp; else<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; var-&gt;prev = head;<br />
&nbsp; &nbsp; &nbsp; head-&gt;next = var;<br />
&nbsp; &nbsp; &nbsp; head = var;<br />
&nbsp; &nbsp; }<br />
<br />
}<br />
<br />
void<br />
display (struct node *start)<br />
{<br />
&nbsp; struct node *temp;<br />
&nbsp; temp = start;<br />
&nbsp; if (temp == NULL)<br />
&nbsp; &nbsp; return;<br />
&nbsp; else<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; while (temp != NULL)<br />
<span style="white-space: pre;">	</span>{<br />
<span style="white-space: pre;">	</span>&nbsp; printf ("%d -&gt;", temp-&gt;item);<br />
<span style="white-space: pre;">	</span>&nbsp; temp = temp-&gt;next;<br />
<br />
<span style="white-space: pre;">	</span>}<br />
<br />
&nbsp; &nbsp; }<br />
}<br />
<br />
void<br />
ldelete (int x, struct node *start)<br />
{<br />
&nbsp; struct node *temp = start;<br />
&nbsp; struct node *temp2;<br />
&nbsp; while (temp != NULL)<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; if (temp-&gt;item == x)<br />
<br />
<span style="white-space: pre;">	</span>{<br />
<span style="white-space: pre;">	</span>&nbsp; if (temp-&gt;prev == NULL)<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; start = temp-&gt;next;<br />
<span style="white-space: pre;">	</span>&nbsp; else if (temp-&gt;next == NULL)<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; (temp-&gt;prev)-&gt;next = NULL;<br />
<span style="white-space: pre;">	</span>&nbsp; else<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; {<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; &nbsp; temp2 = temp-&gt;prev;<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; &nbsp; temp2-&gt;next = temp-&gt;next;<br />
<span style="white-space: pre;">	</span>&nbsp; &nbsp; }<br />
<span style="white-space: pre;">	</span>&nbsp; free (temp);<br />
<span style="white-space: pre;">	</span>&nbsp; return;<br />
<span style="white-space: pre;">	</span>}<br />
<br />
<br />
<br />
&nbsp; &nbsp; &nbsp; temp = temp-&gt;next;<br />
&nbsp; &nbsp; }<br />
&nbsp; printf ("no such data exist\n");<br />
&nbsp; return;<br />
}<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
void<br />
main ()<br />
{<br />
&nbsp; int i, choice;<br />
&nbsp; system ("clear");<br />
&nbsp; do<br />
&nbsp; &nbsp; {<br />
&nbsp; &nbsp; &nbsp; printf<br />
<span style="white-space: pre;">	</span>("\n\nEnter 1 to insert and 2 to display&nbsp; 3 to delete 4 to exit\n\n");<br />
&nbsp; &nbsp; &nbsp; scanf ("%d", &amp;choice);<br />
&nbsp; &nbsp; &nbsp; if (choice == 1)<br />
<span style="white-space: pre;">	</span>{<br />
<span style="white-space: pre;">	</span>&nbsp; printf ("Enter data element to be inserted\n");<br />
<span style="white-space: pre;">	</span>&nbsp; scanf ("%d", &amp;i);<br />
<span style="white-space: pre;">	</span>&nbsp; insert (i);<br />
<span style="white-space: pre;">	</span>}<br />
&nbsp; &nbsp; &nbsp; else if (choice == 2)<br />
<span style="white-space: pre;">	</span>{<br />
<span style="white-space: pre;">	</span>&nbsp; display (start);<br />
<span style="white-space: pre;">	</span>}<br />
&nbsp; &nbsp; &nbsp; else if (choice == 3)<br />
<span style="white-space: pre;">	</span>{<br />
<span style="white-space: pre;">	</span>&nbsp; printf ("Enter data to be deleted\n");<br />
<span style="white-space: pre;">	</span>&nbsp; scanf ("%d", &amp;i);<br />
<span style="white-space: pre;">	</span>&nbsp; ldelete (i, start);<br />
<span style="white-space: pre;">	</span>}<br />
<br />
<br />
&nbsp; &nbsp; }<br />
&nbsp; while (choice != 4);<br />
}<br />
<div>
<br /></div>
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

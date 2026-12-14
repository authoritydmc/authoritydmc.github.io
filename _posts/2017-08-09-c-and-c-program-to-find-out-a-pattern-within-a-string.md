---
layout: post
title: "C AND C++ program to find out a pattern within a String"
date: 2017-08-09T17:53:00.000+05:30
tags:
  - "c"
  - "c++"
  - "Programming"
---

This program takes an input string From user and tell if the given string is present in the String or not<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script><br />
<div>
Example: This is always true</div>
<div>
pattern-&gt; is&nbsp;</div>
<div>
<br /></div>
<div>
output -&gt; pattern found&nbsp;</div>
<div>
<br /></div>
<div>
and if pattern input -&gt; zxc</div>
<div>
output -&gt; No match found&nbsp;</div>
<div>
NOTE: CODE:: BLOCKS IS USED in editing and compiling the source code&nbsp;....</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
+++++++++++++++++++++++++++++C Source Code ++++++++++++++++++++++++++++++</div>
<div>
<br /></div>
<div>
<div>
#include &lt;stdio.h&gt;</div>
<div>
#include &lt;conio.h&gt;</div>
<div>
<br /></div>
<div>
void main ()</div>
<div>
<br /></div>
<div>
{</div>
<div>
char str[999],pattern[999];</div>
<div>
int flag=0,i,j=0,loc;</div>
<div>
<br /></div>
<div>
printf("Enter the string \n");</div>
<div>
gets(str);</div>
<div>
printf("Enter the string to find pattern\n");</div>
<div>
gets(pattern);</div>
<div>
for(i=0;str[i]!='\0';i++)</div>
<div>
{ /// main for loop</div>
<div>
&nbsp; &nbsp; if(flag==1) break;</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; if(str[i]==pattern[0])</div>
<div>
&nbsp; &nbsp; {/// a match is found</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; i++;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; flag=1;</div>
<div>
loc=i;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; for( j=1;pattern[j]!='\0';j++)</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; {</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if(str[i]!=pattern[j])</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; {</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; flag=0;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }// end if</div>
<div>
else</div>
<div>
{</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; flag=1;</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; i++;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; }// end further check for</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; } /// a match is found end if</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}/// main for loop</div>
<div>
<br /></div>
<div>
&nbsp;if(flag==0)</div>
<div>
&nbsp;printf("\n\t\t+++++++++++++++++++++++++++++++++++++++++++\n\t\t\t\tNo match found \n\t\t+++++++++++++++++++++++++++++++++++++++++++ \n");</div>
<div>
else</div>
<div>
&nbsp; {</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp;printf("\n\t\t+++++++++++++++++++++++++++++++++++++++++++\n\t\t &nbsp; pattern is present from location %d\n\t\t+++++++++++++++++++++++++++++++++++++++++++ \n",loc);</div>
<div>
<br /></div>
<div>
&nbsp; }</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
getch();</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}</div>
</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
+++++++++++++++++++++++++++++END C SOURCE CODE&nbsp;+++++++++++++++++</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
++++++++++++++++++C++ SOURCE CODE +++++++++++++++++++++++++++++++++</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<div>
#include &lt;iostream&gt;</div>
<div>
#include &lt;conio.h&gt;</div>
<div>
using namespace std;</div>
<div>
int main ()</div>
<div>
<br /></div>
<div>
{</div>
<div>
char str[999],pattern[999];</div>
<div>
int flag=0,loc;</div>
<div>
<br /></div>
<div>
cout&lt;&lt;"Enter the string \n";</div>
<div>
cin.getline(str,999);</div>
<div>
cout&lt;&lt;"Enter the string to find pattern\n";</div>
<div>
cin.getline(pattern,999);</div>
<div>
for(int i=0;str[i]!='\0';i++)</div>
<div>
{ /// main for loop</div>
<div>
&nbsp; &nbsp; if(flag==1) break;</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; if(str[i]==pattern[0])</div>
<div>
&nbsp; &nbsp; {/// a match is found</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; i++;loc=i;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; flag=1;</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; for(int j=1;pattern[j]!='\0';j++)</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; {</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; if(str[i]!=pattern[j])</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; {</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; flag=0;</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; }// end if</div>
<div>
else</div>
<div>
{</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; flag=1;</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; i++;</div>
<div>
&nbsp; &nbsp; &nbsp; &nbsp; }// end further check for</div>
<div>
<br /></div>
<div>
&nbsp; &nbsp; } /// a match is found end if</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}/// main for loop</div>
<div>
<br /></div>
<div>
&nbsp;if(flag==0)</div>
<div>
&nbsp;cout&lt;&lt;"\n\t\t+++++++++++++++++++++++++++++++++++++++++++\n\t\t\t\tNo match found \n\t\t+++++++++++++++++++++++++++++++++++++++++++ \n";</div>
<div>
else</div>
<div>
&nbsp; &nbsp; cout&lt;&lt;"\n\t\t+++++++++++++++++++++++++++++++++++++++++++\n\t\t &nbsp; pattern is present :from location "&lt;&lt;loc&lt;&lt;"\n\t\t+++++++++++++++++++++++++++++++++++++++++++ \n";</div>
<div>
<br /></div>
<div>
getch();</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
}</div>
</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
+++++++++++++++++++++++ END C++ SOURCE CODE&nbsp;+++++++++++++++++++++</div>
<div>
<br /></div>
<div>
<br /></div>

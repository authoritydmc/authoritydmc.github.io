---
layout: post
title: "how to write a Factorial program in PROLOG."
date: 2017-08-12T11:06:00.000+05:30
tags:
  - "Programming"
  - "prolog"
---

So to Write A prolog programming .<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script><br />
<div>
First Fire up your SWI -PROLOG software.</div>
<div>
<br /></div>
<div>
then you will see something like this .</div>
<div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
Welcome to SWI-Prolog (threaded, 64 bits, version 7.4.2)</div>
<div>
SWI-Prolog comes with ABSOLUTELY NO WARRANTY. This is free software.</div>
<div>
Please run ?- license. for legal details.</div>
<div>
<br /></div>
<div>
For online help and background, visit http://www.swi-prolog.org</div>
<div>
For built-in help, use ?- help(Topic). or ?- apropos(Word).</div>
</div>
<div>
?- _</div>
<div>
<br /></div>
<div>
1. So now go to&nbsp;File&gt;NEW....</div>
and give any name to knowledge base file.&nbsp;I Give it factorial<div>
.pl</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
2.&nbsp;<div class="separator" style="clear: both; text-align: center;">
<a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgi9nlPrYhtPso9jpTmcDFFGHGzHvFSLpwHesCEYl4bdj1JdD5W9BpFtWLW-EWMiuHDjzLsCa002x1peqlUmrl2zPr8qV6y7efJn0ZUONI4T7BIcmD4ONiyVCHmkvqRgsEgssumFuzoAoU/s1600/Screenshot+%252834%2529.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="900" data-original-width="1600" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgi9nlPrYhtPso9jpTmcDFFGHGzHvFSLpwHesCEYl4bdj1JdD5W9BpFtWLW-EWMiuHDjzLsCa002x1peqlUmrl2zPr8qV6y7efJn0ZUONI4T7BIcmD4ONiyVCHmkvqRgsEgssumFuzoAoU/s1600/Screenshot+%252834%2529.png" /></a></div>
</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
now write the follwing fact and rules .</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
fact(0,1) .</div>
<div>
<br /></div>
<div>
fact(N,R):-&nbsp;</div>
<div>
N&gt;0, N1 is N-1,</div>
<div>
fact(N1,R1),</div>
<div>
R is N*R1.</div>
<div>
<br /></div>
<div>
now press ctrl&nbsp;+s to save &nbsp;.</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
3. now close this windows .</div>
<div>
<br /></div>
<div>
4. now in the main window goto file &gt; Consult.....</div>
<div>
and select your factorial.pl</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
5. now you can type query like fact(5,X).</div>
<div>
it will return X=120.</div>
<div>
done.....</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
here are some screen shot :</div>
<div>
<br /></div>
<div>
<br /></div>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjlqvOORpsx5FjiTc4aMQ7VTzyXOtMHgwmsWpMTENyJNgQ309be_PaxHvccAV0FYASk0XzfTjJg7G7q-2o0whEZrRqXRFBxd2jdk4fsBxxmtpiQOI8fd1lEaYMhm_NSNy9pwS_Z0E9hYQs/s1600/Screenshot+%252836%2529.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="900" data-original-width="1600" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjlqvOORpsx5FjiTc4aMQ7VTzyXOtMHgwmsWpMTENyJNgQ309be_PaxHvccAV0FYASk0XzfTjJg7G7q-2o0whEZrRqXRFBxd2jdk4fsBxxmtpiQOI8fd1lEaYMhm_NSNy9pwS_Z0E9hYQs/s1600/Screenshot+%252836%2529.png" /></a></div>
<div class="separator" style="clear: both; text-align: center;">
</div>
<div>
<br /></div>
<div>
<br /></div>

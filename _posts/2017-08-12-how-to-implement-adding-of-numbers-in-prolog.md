---
layout: post
title: "how to implement adding of numbers in PROLOG"
date: 2017-08-12T12:18:00.001+05:30
tags:
  - "Programming"
  - "prolog"
---

write a knowledge base add.pl<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script><br />
<div>
with the following rules:</div>
<div>
// for two variables&nbsp;</div>
<div>
<br /></div>
<div>
<div>
sum(X,Y):-</div>
<div>
&nbsp; &nbsp; S is X+Y,</div>
<div>
&nbsp; &nbsp;write('sum of '),write(X),write('and '),write(Y),write('is ='),write(S).</div>
<div>
<br /></div>
<div>
add:-</div>
<div>
&nbsp; &nbsp; write_ln('Enter the first number:-'),</div>
<div>
&nbsp; &nbsp; read(First),</div>
<div>
&nbsp; &nbsp; write_ln('Enter second number:-'),</div>
<div>
&nbsp; &nbsp; read(Second),</div>
<div>
&nbsp; &nbsp; S is First+Second,</div>
<div>
&nbsp; &nbsp; &nbsp;write('sum of '),write(First),write('and '),write(Second),write('is ='),write(S).</div>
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
now we can close this windows and in the main WINDOW</div>
<div>
<br /></div>
<div>
either type &nbsp;['add.pl'].</div>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhbEbAnI3qKilFyNmgnpGRCxXiTkzrVvE23rEqarlMFmPx0JnsV62lJKztlrTqJlZ8WKJB6fAbTj13C_yUdoRr1poaPVmsJRmZ57G-GBnZlziDee4aFCSvv8pxOwwuW81miCJUbkEh7Wrc/s1600/Screenshot+%252837%2529.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="900" data-original-width="1600" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhbEbAnI3qKilFyNmgnpGRCxXiTkzrVvE23rEqarlMFmPx0JnsV62lJKztlrTqJlZ8WKJB6fAbTj13C_yUdoRr1poaPVmsJRmZ57G-GBnZlziDee4aFCSvv8pxOwwuW81miCJUbkEh7Wrc/s1600/Screenshot+%252837%2529.png" /></a></div>
<br />
<div>
<br /></div>
<div>
<br /></div>
<div>
or consult the add.pl file.</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
now you can call this funcation via two ways :-</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
?- sum(5,44).</div>
<div>
it will give output as&nbsp;</div>
<div>
sum of 5 and 44 is 49</div>
<div>
<br /></div>
<div>
or you can call via&nbsp;</div>
<div>
add.</div>
<div>
Enter the first number .</div>
<div>
:| 45.</div>
<div>
Enter the second Number .</div>
<div>
:| 45.</div>
<div>
<br /></div>
<div>
sum of 45 and 45 is equal to 90.</div>
<div>
<br /></div>
<div class="separator" style="clear: both; text-align: center;">
<a href="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNhEBYSEABgfmkC0LxTRJjJyaFe-EYpft7nPGp_0HJb_jIJhHsGIld9v5wOArVgjvcMl0U9ZF7TXTyHOwThFIWkxo1JIwS117B5Z4noNzPhxUsMJHIUKRH6BQQYA0xeAUP3KA_lc_xs8M/s1600/Screenshot+%252838%2529.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img border="0" data-original-height="900" data-original-width="1600" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgNhEBYSEABgfmkC0LxTRJjJyaFe-EYpft7nPGp_0HJb_jIJhHsGIld9v5wOArVgjvcMl0U9ZF7TXTyHOwThFIWkxo1JIwS117B5Z4noNzPhxUsMJHIUKRH6BQQYA0xeAUP3KA_lc_xs8M/s1600/Screenshot+%252838%2529.png" /></a></div>
<div>
<br /></div>
<div>
<br /></div>
<div>
note i have used sum:- instead of add:- so i have to call it via sum.</div>
<div>
<br /></div>

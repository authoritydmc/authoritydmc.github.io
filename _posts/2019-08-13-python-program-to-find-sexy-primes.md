---
layout: post
title: "Python program to find Sexy primes"
date: 2019-08-13T01:03:00.000+05:30
tags:
  - "python"
---

a,b=input("Enter the Range Seprated by space -&gt;" ).split(' ')<br />
primes=list()<br />
for i in range(int(a),int(int(b)+1)):<br />
&nbsp; &nbsp; flag=1<br />
&nbsp; &nbsp; for j in range(2,i):<br />
&nbsp; &nbsp; &nbsp; &nbsp; if i%j==0:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; flag=0<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; break<br />
&nbsp; &nbsp; if flag==1:<br />
&nbsp; &nbsp; &nbsp; &nbsp; primes.append(i)<br />
count=0<br />
for j in primes:<br />
&nbsp; &nbsp; if j+6 in primes:<br />
&nbsp; &nbsp; &nbsp; &nbsp; count+=1<br />
print(count).<br />
<br />
example: 4 40<br />
output 7<br />
<script async="" src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- Frrb btee -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="auto" data-ad-slot="1720068799" data-full-width-responsive="true" style="display: block;"></ins><script>
     (adsbygoogle = window.adsbygoogle || []).push({});
</script>

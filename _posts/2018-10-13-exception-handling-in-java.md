---
layout: post
title: "Exception Handling in Java"
date: 2018-10-13T21:43:00.000+05:30
tags:
  - "beginner programming"
  - "java"
  - "Programming"
---

<style type="text/css">   @page { margin: 2cm }   p { margin-bottom: 0.25cm; direction: ltr; color: #000000; line-height: 115%; text-align: left; orphans: 2; widows: 2 }   p.western { font-family: "Liberation Serif", serif; font-size: 12pt; so-language: en-IN }   p.cjk { font-family: "Liberation Serif"; font-size: 12pt; so-language: en-IN }   p.ctl { font-family: "Liberation Serif"; font-size: 12pt }   a.western:link { so-language: zxx }   a.cjk:link { so-language: zxx }  </style>


<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 18pt;"><b>Exception Handling()</b></span></span></div>
<div class="western">
<br />
<br />

</div>
<ul>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">it is an event that stops the normal flow of execution of the program and terminates the program abnormally.</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Exception always occurs at runtime.</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">There Is two type of Exception:</span></div>
</li>
</ul>
<ol>
<li>
<div class="western">
<span style="color: black;">  </span><span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-US">Checked  Exception.:-The exception which is checked by the compiler at the compilation time. Ex: IOException,ClassNotFoundException.</span></span></span></span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Unchecked  Exception: The Exception which Cant be checked by the compiler at the compilation time and directly occurs at runtime is called an unchecked Exception.</span></div>
</li>
</ol>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Ex:NullPointerException,StringIndexOutOfBoundsException.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Error: Error is the type of unchecked Exception which occurs due to programmers mistake, end-user input mistake, resource unavailability or network problem etc.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">OutOfMemoryError</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">StackOverFlowError</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">etc.</span></div>
<div class="western" style="line-height: 100%; margin-bottom: 0cm;">
<br /></div>
<br />

<br />

<div class="western">
<span style="font-family: Liberation Serif, serif;">5 keywords to handle Exception:</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try </span>
</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">catch</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">finally</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">throw</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">throws</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">possible combination:</span></div>
<ol>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try-catch</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try-catch-catch</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try-catch-finally</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try  finally</span></div>
</li>
<li>
<div class="western">
<span style="font-family: Liberation Serif, serif;">try-catch-catch-finally</span></div>
</li>
</ol>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>try:</b></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">the statement which may throw errors.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Catch</b></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">this block handles the error and we can write alternate code to run.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Finally:</b></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">this block contains code which must run at any cost even if the error is generated or not.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">________________________________________________________________________________</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">Whenever exception occurs in try block the corresponding matching catch block will be executed.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">If the exception doesn't occur in the try block, catch block will not be executed but finally will execute.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">There are three cases only finally will not execute </span>
</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">1.When the exception occurs before the try block.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">2. When JVM stopped explicitly by the System.exit(0);</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">3. When the exception is not handled by any of the corresponding catch blocks ..finally will not be executed.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western" style="font-variant-east-asian: normal; font-variant-numeric: normal;">
<span style="color: #ce181e;"><span style="font-family: Helvetica Neue, serif;"><span style="font-size: 10pt;">In child class exception is occurring or there is a possibility of occurrence is there we can catch the parent class exception the catch block.</span></span></span></div>
<div class="western" style="font-variant-east-asian: normal; font-variant-numeric: normal;">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Throws:</b></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">it is used to handle the exception by delegating the responsibility of the exception handling to the caller method.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">It is more useful in checked Exception.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">We can throw parent class exception also in place of child class exception.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">It is used to transfer(Delegate ) the responsibility to the caller method.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">We can handle multiple exceptions simultaneously by using by using throws.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><b>Throw :</b></span></span></div>
<div class="western">
In child class exception is occurring or there is a possibility of occurrence is there we can catch the parent throw<span style="color: black;"><span style="font-family: Liberation Serif, serif;"><span style="font-size: 12pt;"><span lang="en-IN"> keyword is used to hand over user-defined exception to the JVM.</span></span></span></span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">There are two approaches to create user-defined Exception.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">1. By default Constructor</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">2.By Argumented Constructor.</span></div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<br />
<br />

</div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">User Defined Constructor are of Two type:</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">1.Checked: It is created by using the exception class.</span></div>
<div class="western">
<span style="font-family: Liberation Serif, serif;">2.Unchecked: Unchecked User-defined Exception are created by using runtime exception class.</span></div>
<script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

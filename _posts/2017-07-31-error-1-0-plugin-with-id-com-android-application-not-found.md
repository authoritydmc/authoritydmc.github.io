---
layout: post
title: "Error:(1, 0) Plugin with id 'com.android.application' not found"
date: 2017-07-31T19:31:00.002+05:30
tags:
  - "info"
---

just add the following code to your top level build.gradle&nbsp;<div>
<br /></div>
<div>
{note by top level build.gradle i means that if you open that build.gradle you will see a comment like this</div>
<div>
<span style="background-color: white; color: grey; font-family: &quot;Courier New&quot;; font-size: 9.6pt; font-style: italic;">// Top-level build file where you can add configuration options common to all sub-projects/modules.</span></div>
<div>
<span style="color: grey; font-family: Courier New;"><span style="font-size: 12.8px;"><i><br /></i></span></span></div>
<div>
<span style="color: grey; font-family: Courier New;"><span style="font-size: 12.8px;"><i><br /></i></span></span></div>
<div>
<span style="color: grey; font-family: Courier New;"><span style="font-size: 12.8px;"><i><br /></i></span></span></div>
<div>
<span style="color: grey; font-family: Courier New;"><span style="font-size: 12.8px;"><i><br /></i></span></span><script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script> <!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script><br />
<div>
add the following code&nbsp;</div>
<div>
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!</div>
<div>
<br /></div>
<div>
<br /></div>
<div>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">buildscript {
    repositories {
        jcenter()
    }
    <span style="color: #660e7a; font-weight: bold;">dependencies </span>{
        classpath <span style="color: green; font-weight: bold;">'com.android.tools.build:gradle:0.12.+'</span><span style="color: green; font-weight: bold;">
</span><span style="color: green; font-weight: bold;">        </span><span style="color: grey; font-style: italic;">// NOTE: Do not place your application dependencies here; they belong</span><span style="color: grey; font-style: italic;">        // in the individual module build.gradle files</span><span style="color: grey; font-style: italic;">    </span>}
}</pre>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">
</pre>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">
</pre>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">
</pre>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!</pre>
<pre style="background-color: white; font-family: &quot;Courier New&quot;; font-size: 9.6pt;">and click on sync now ..it will do the rest..</pre>
</div>
</div>

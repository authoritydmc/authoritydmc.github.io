---
layout: post
title: "How to scroll to the bottom of a ListView programmatically in Android"
date: 2018-01-22T11:33:00.000+05:30
tags:
  - "android"
  - "android programming"
  - "android studio"
  - "Programming"
---

<div class="filename" style="background-color: white; color: grey; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 12px; letter-spacing: 0.2em; margin: 1.5em 0px 0.75em; padding-left: 5px;">
activity_main.xml</div>
<pre style="background-color: white; color: #444444; font-size: 13px;"><code class="hljs xml" style="background: rgb(246, 251, 255); border-color: rgb(216, 237, 255) rgb(216, 237, 255) rgb(216, 237, 255) rgb(54, 138, 255); border-image: initial; border-style: solid; border-width: 1px 1px 1px 5px; color: #333333; display: block; font-size: 15px; overflow-x: auto; padding: 0.5em; text-size-adjust: none;">
<span class="hljs-tag" style="color: navy;">&lt;<span class="hljs-name" style="color: teal;">RelativeLayout</span>
    <span class="hljs-attr">xmlns:android</span>=<span class="hljs-string" style="color: #dd1144;">"http://schemas.android.com/apk/res/android"</span>
    <span class="hljs-attr">xmlns:tools</span>=<span class="hljs-string" style="color: #dd1144;">"http://schemas.android.com/tools"</span>
    <span class="hljs-attr">android:id</span>=<span class="hljs-string" style="color: #dd1144;">"@+id/rl"</span>
    <span class="hljs-attr">android:layout_width</span>=<span class="hljs-string" style="color: #dd1144;">"match_parent"</span>
    <span class="hljs-attr">android:layout_height</span>=<span class="hljs-string" style="color: #dd1144;">"match_parent"</span>
    <span class="hljs-attr">android:padding</span>=<span class="hljs-string" style="color: #dd1144;">"10dp"</span>
    <span class="hljs-attr">tools:context</span>=<span class="hljs-string" style="color: #dd1144;">".MainActivity"</span>
    <span class="hljs-attr">android:background</span>=<span class="hljs-string" style="color: #dd1144;">"#40c7a2"</span>
    &gt;</span>
    <span class="hljs-tag" style="color: navy;">&lt;<span class="hljs-name" style="color: teal;">Button</span>
        <span class="hljs-attr">android:id</span>=<span class="hljs-string" style="color: #dd1144;">"@+id/btn"</span>
        <span class="hljs-attr">android:layout_width</span>=<span class="hljs-string" style="color: #dd1144;">"wrap_content"</span>
        <span class="hljs-attr">android:layout_height</span>=<span class="hljs-string" style="color: #dd1144;">"wrap_content"</span>
        <span class="hljs-attr">android:text</span>=<span class="hljs-string" style="color: #dd1144;">"ListView Scroll To Bottom"</span>
        /&gt;</span>
    <span class="hljs-tag" style="color: navy;">&lt;<span class="hljs-name" style="color: teal;">ListView</span>
        <span class="hljs-attr">android:id</span>=<span class="hljs-string" style="color: #dd1144;">"@+id/lv"</span>
        <span class="hljs-attr">android:layout_width</span>=<span class="hljs-string" style="color: #dd1144;">"wrap_content"</span>
        <span class="hljs-attr">android:layout_height</span>=<span class="hljs-string" style="color: #dd1144;">"wrap_content"</span>
        <span class="hljs-attr">android:layout_below</span>=<span class="hljs-string" style="color: #dd1144;">"@id/btn"</span>
        /&gt;</span>
<span class="hljs-tag" style="color: navy;">&lt;/<span class="hljs-name" style="color: teal;">RelativeLayout</span>&gt;</span>
</code></pre>
<ins class="adsbygoogle" data-ad-client="ca-pub-3725781479016910" data-ad-slot="2378148786" data-adsbygoogle-status="done" style="background-color: white; color: #444444; display: inline-block; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px; height: 250px; width: 300px;"><ins id="aswift_0_expand" style="background-color: transparent; border: none; display: inline-table; height: 250px; margin: 0px; padding: 0px; position: relative; visibility: visible; width: 300px;"><ins id="aswift_0_anchor" style="background-color: transparent; border: none; display: block; height: 250px; margin: 0px; padding: 0px; position: relative; visibility: visible; width: 300px;"><iframe allowfullscreen="true" allowtransparency="true" frameborder="0" height="250" hspace="0" id="aswift_0" marginheight="0" marginwidth="0" name="aswift_0" scrolling="no" style="height: 250px; left: 0px; position: absolute; top: 0px; width: 300px;" vspace="0" width="300"></iframe></ins></ins></ins><span style="background-color: white; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px;"></span><span style="background-color: white; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px;"></span><div class="filename" style="background-color: white; color: grey; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 12px; letter-spacing: 0.2em; margin: 1.5em 0px 0.75em; padding-left: 5px;">
MainActivity.java</div>
<pre style="background-color: white; color: #444444; font-size: 13px;"><code class="hljs java" style="background: rgb(246, 251, 255); border-color: rgb(216, 237, 255) rgb(216, 237, 255) rgb(216, 237, 255) rgb(54, 138, 255); border-image: initial; border-style: solid; border-width: 1px 1px 1px 5px; color: #333333; display: block; font-size: 15px; overflow-x: auto; padding: 0.5em; text-size-adjust: none;">
<span class="hljs-keyword" style="font-weight: bold;">package</span> com.cfsuman.me.androidcodesnippets;

<span class="hljs-keyword" style="font-weight: bold;">import</span> android.os.Bundle;
<span class="hljs-keyword" style="font-weight: bold;">import</span> android.app.Activity;
<span class="hljs-keyword" style="font-weight: bold;">import</span> android.view.View;
<span class="hljs-keyword" style="font-weight: bold;">import</span> android.widget.ArrayAdapter;
<span class="hljs-keyword" style="font-weight: bold;">import</span> android.widget.Button;
<span class="hljs-keyword" style="font-weight: bold;">import</span> android.widget.ListView;

<span class="hljs-keyword" style="font-weight: bold;">import</span> java.util.ArrayList;
<span class="hljs-keyword" style="font-weight: bold;">import</span> java.util.Arrays;
<span class="hljs-keyword" style="font-weight: bold;">import</span> java.util.List;


<span class="hljs-keyword" style="font-weight: bold;">public</span> <span class="hljs-class"><span class="hljs-keyword" style="font-weight: bold;">class</span> <span class="hljs-title" style="color: #445588; font-weight: bold;">MainActivity</span> <span class="hljs-keyword" style="font-weight: bold;">extends</span> <span class="hljs-title" style="color: #445588; font-weight: bold;">Activity</span> </span>{

    <span class="hljs-meta">@Override</span>
    <span class="hljs-function"><span class="hljs-keyword" style="font-weight: bold;">protected</span> <span class="hljs-keyword" style="font-weight: bold;">void</span> <span class="hljs-title" style="color: #990000; font-weight: bold;">onCreate</span><span class="hljs-params">(Bundle savedInstanceState)</span> </span>{
        <span class="hljs-keyword" style="font-weight: bold;">super</span>.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        <span class="hljs-comment" style="color: #999988; font-style: italic;">// Get reference of widgets from XML layout</span>
        <span class="hljs-keyword" style="font-weight: bold;">final</span> ListView lv = (ListView) findViewById(R.id.lv);
        Button btn = (Button) findViewById(R.id.btn);

        <span class="hljs-comment" style="color: #999988; font-style: italic;">// Initializing a new String Array</span>
        String[] fruits = <span class="hljs-keyword" style="font-weight: bold;">new</span> String[] {
                <span class="hljs-string" style="color: #dd1144;">"Abiu"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Batuan"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Black Mulberry"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Cape Gooseberry"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Desert banana"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Eastern May Hawthorn"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Fibrous Satinash"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Gooseberry"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Hairless rambutan"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Illawarra Plum"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Jelly Palm"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Kepel fruit"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Little gooseberry tree"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Mammee Apple"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Nagami Kumquat"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Oil Palm"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Peanut butter fruit"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Queensland Ebony"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Red Mulberry"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Sageretia"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Tahitian apple"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Ugni"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Vanilla"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Watermelon"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Yellow Granadilla"</span>,
                <span class="hljs-string" style="color: #dd1144;">"Zig Zag Vine"</span>
        };

        <span class="hljs-comment" style="color: #999988; font-style: italic;">// Create a List from String Array elements</span>
        <span class="hljs-keyword" style="font-weight: bold;">final</span> List<string> fruits_list = <span class="hljs-keyword" style="font-weight: bold;">new</span> ArrayList<string>(Arrays.asList(fruits));

        <span class="hljs-comment" style="color: #999988; font-style: italic;">// Create an ArrayAdapter from List</span>
        <span class="hljs-keyword" style="font-weight: bold;">final</span> ArrayAdapter<string> arrayAdapter = <span class="hljs-keyword" style="font-weight: bold;">new</span> ArrayAdapter<string>
                (<span class="hljs-keyword" style="font-weight: bold;">this</span>, android.R.layout.simple_list_item_1, fruits_list);

        <span class="hljs-comment" style="color: #999988; font-style: italic;">// DataBind ListView with items from ArrayAdapter</span>
        lv.setAdapter(arrayAdapter);

        btn.setOnClickListener(<span class="hljs-keyword" style="font-weight: bold;">new</span> View.OnClickListener() {
            <span class="hljs-meta">@Override</span>
            <span class="hljs-function"><span class="hljs-keyword" style="font-weight: bold;">public</span> <span class="hljs-keyword" style="font-weight: bold;">void</span> <span class="hljs-title" style="color: #990000; font-weight: bold;">onClick</span><span class="hljs-params">(View v)</span> </span>{
                <span class="hljs-comment" style="color: #999988; font-style: italic;">/*
                    public void smoothScrollToPosition (int position)
                        Smoothly scroll to the specified adapter position. The view
                        will scroll such that the indicated position is displayed.

                        position : Scroll to this adapter position.

                    Adapter getCount()
                        How many items are in the data set represented by this Adapter.

                 */</span>
                lv.smoothScrollToPosition(arrayAdapter.getCount());
            }
        });
    }
}
</string></string></string></string></code></pre>
<img border="0" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhN-1wK37eH9-lrFeGXJr6T7nmeM9y-Hnnu5ZTy2-XcRLqae2TZnAP6MEnuc84GUjVXI9XMNhaa93BteBu1u0JZQ1i9YfisdrKmNmLd9CQDtxMeHZ4lYQ5BjReO8bE3UtIk2mvLW8JusF9Q/s1600/AndroidListViewScrollToBottomProgrammatically.png" style="background: rgb(255, 255, 255); border-radius: 0px; border: 1px solid transparent; box-shadow: rgba(0, 0, 0, 0.2) 0px 0px 0px; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px; padding: 8px;" /><span style="background-color: white; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px;"></span><span style="background-color: white; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px;"></span><span style="background-color: white; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px;"></span><img border="0" src="https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEiIc4KvsK9Uge36QQdDqaA97DAPc_CeKcPo3ykNtY5_8yvPU-qj5fuYWKvOayulCic_O3WerpJbtRzCX-BmUShJZRVtrvIyoD5BasemN8YIjgfmZoYOMGXB4DXk0acpUjVJkyvIyrjnXogt/s1600/AndroidListViewScrollToBottomProgrammatically2.png" style="background: rgb(255, 255, 255); border-radius: 0px; border: 1px solid transparent; box-shadow: rgba(0, 0, 0, 0.2) 0px 0px 0px; color: #444444; font-family: Arial, Tahoma, Helvetica, FreeSans, sans-serif; font-size: 13px; padding: 8px;" /><script async="" src="//pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
<!-- links inly -->
<br />
<ins class="adsbygoogle" data-ad-client="ca-pub-9739122904874887" data-ad-format="link" data-ad-slot="6320804655" style="display: block;"></ins><script>
(adsbygoogle = window.adsbygoogle || []).push({});
</script>

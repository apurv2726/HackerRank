<h2><a href="https://www.codechef.com/learn/course/python/LTCPY09A/problems/PYTHCL42A" target="_blank" rel="noopener noreferrer">PYTHCL42A — PYTHCL42A</a></h2>

| | |
|---|---|
| **Difficulty** | Beginner |
| **Language** | C++ |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [CodeChef PYTHCL42A](https://www.codechef.com/learn/course/python/LTCPY09A/problems/PYTHCL42A) |

## Topics
_No tags available_

---

## Problem Statement

<div class="_problemStatementWrapper_bh3c4_33"><div class="_problemBodyContent_bh3c4_71"><h3 class="notranslate">String slicing</h3><div style="position: relative;"><div class="_audioContainer_41vv0_2" style="width: fit-content;"><div class="_listen_41vv0_12 false"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _headphones_41vv0_52 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="HeadphonesIcon"><path d="M12 3c-4.97 0-9 4.03-9 9v7c0 1.1.9 2 2 2h4v-8H5v-1c0-3.87 3.13-7 7-7s7 3.13 7 7v1h-4v8h4c1.1 0 2-.9 2-2v-7c0-4.97-4.03-9-9-9"></path></svg><p>Listen</p></div></div><div class="_featureToolTip_ov6b9_2  notranslate" style="position: absolute; z-index: 11; display: none;"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _crossButton_ov6b9_29 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="CloseIcon"><path d="M19 6.41 17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"></path></svg><p class="_toolTipHeading_ov6b9_39">Introducing Listen to Problem<span role="img" aria-label="sparkles">✨</span></p><p class="_toolTipPara_ov6b9_49">Don't want to read? Now you can listen to the problem!</p></div></div><p>There's another syntax to slice a string:</p>
<pre class="language-python" tabindex="0"><code class="language-python">substring <span class="token operator">=</span> string<span class="token punctuation">[</span>start<span class="token punctuation">:</span>end<span class="token punctuation">:</span>step<span class="token punctuation">]</span>
</code></pre>
<p>Step is how many characters you move forward each time you read. If your step is 1, you read one character at a time. If your step is 2, you skip one character and then read the next one.</p>
<p>Let's say our string is 'abcde':</p>
<pre class="language-py" tabindex="0"><code class="language-py">s <span class="token operator">=</span> <span class="token string">'abcde'</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>s<span class="token punctuation">[</span><span class="token number">0</span><span class="token punctuation">:</span><span class="token number">4</span><span class="token punctuation">:</span><span class="token number">2</span><span class="token punctuation">]</span><span class="token punctuation">)</span> <span class="token comment"># Output: ac</span>
</code></pre>
<p>Here, the step is set to 2, so it takes 2 jumps after reading each character.<br>
The character at the start index 0 is <strong>a</strong>. Then, it jumps by 2 characters and gets <strong>c</strong>.<br>
Once it reaches <strong>c</strong>, it stops because the end index is set to 4, so the traversal happens from index 0 to index 3.</p>
<span class="notranslate">
<p><div class="_visualizerContainer_bh3c4_353"><button type="button" class="_visualizerButton_bh3c4_358" aria-label="Open Visualizer"><div class="_visualizerImage_bh3c4_366"></div></button></div></p>
<h3>Task</h3>
<ul>
<li>Given a string slice all the characters with even index and print the output. i.e, characters at index 0, 2, 4...</li>
</ul>
</span><div></div></div></div>
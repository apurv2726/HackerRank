<h2><a href="https://www.codechef.com/learn/course/python/LTCPY07E/problems/PYTHCLOP16B" target="_blank" rel="noopener noreferrer">PYTHCLOP16B — Select one of the following options.</a></h2>

| | |
|---|---|
| **Difficulty** | Difficulty: 850 |
| **Language** | C++ |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [CodeChef PYTHCLOP16B](https://www.codechef.com/learn/course/python/LTCPY07E/problems/PYTHCLOP16B) |

## Topics
_No tags available_

---

## Problem Statement

<div class="_problemStatementWrapper_bh3c4_33"><div class="_problemBodyContent_bh3c4_71"><h3 class="notranslate">Operator Associativity</h3><div style="position: relative;"><div class="_audioContainer_41vv0_2" style="width: fit-content;"><div class="_listen_41vv0_12 false"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _headphones_41vv0_52 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="HeadphonesIcon"><path d="M12 3c-4.97 0-9 4.03-9 9v7c0 1.1.9 2 2 2h4v-8H5v-1c0-3.87 3.13-7 7-7s7 3.13 7 7v1h-4v8h4c1.1 0 2-.9 2-2v-7c0-4.97-4.03-9-9-9"></path></svg><p>Listen</p></div></div><div class="_featureToolTip_ov6b9_2  notranslate" style="position: absolute; z-index: 11; display: none;"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _crossButton_ov6b9_29 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="CloseIcon"><path d="M19 6.41 17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"></path></svg><p class="_toolTipHeading_ov6b9_39">Introducing Listen to Problem<span role="img" aria-label="sparkles">✨</span></p><p class="_toolTipPara_ov6b9_49">Don't want to read? Now you can listen to the problem!</p></div></div><p>When operators of the same precedence appear in an expression, associativity determines the order in which they are evaluated. Operators can be either left-associative or right-associative.</p>
<h4><strong>Left-Associative</strong>:</h4>
<p>On Left-Associative Operators, operations are performed from left to right.
Most operators are left-associative. For instance, in (A - B + C), addition and subtraction, being left-associative, will first evaluate (A - B), and then add (C) to the result.</p>
<pre class="language-python" tabindex="0"><code class="language-python">result <span class="token operator">=</span> <span class="token number">10</span> <span class="token operator">-</span> <span class="token number">2</span> <span class="token operator">+</span> <span class="token number">3</span>  <span class="token comment"># Both - and + have the same precedence and are left-associative</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>result<span class="token punctuation">)</span>       <span class="token comment"># Output: 11 ((10 - 2) + 3 is evaluated as 8 + 3)</span>

result <span class="token operator">=</span> <span class="token number">10</span> <span class="token operator">/</span> <span class="token number">2</span> <span class="token operator">*</span> <span class="token number">3</span>  <span class="token comment"># Both / and * have the same precedence and are left-associative</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>result<span class="token punctuation">)</span>       <span class="token comment"># Output: 15.0 ((10 / 2) * 3 is evaluated as 5.0 * 3)</span>
</code></pre>
<h4><strong>Right-Associative</strong>:</h4>
<p>Although less common, some operators are right-associative, meaning they are evaluated from right to left. An example is the exponentiation operator **. <br>
In (2 ** 2 ** 3) Python will first calculate (2 ** 3) which is <span class="math math-inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>8</mn></mrow><annotation encoding="application/x-tex">8</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.6444em;"></span><span class="mord">8</span></span></span></span></span> and then calculate <span class="math math-inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><msup><mn>2</mn><mn>8</mn></msup></mrow><annotation encoding="application/x-tex">2^8</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.8141em;"></span><span class="mord"><span class="mord">2</span><span class="msupsub"><span class="vlist-t"><span class="vlist-r"><span class="vlist" style="height: 0.8141em;"><span style="top: -3.063em; margin-right: 0.05em;"><span class="pstrut" style="height: 2.7em;"></span><span class="sizing reset-size6 size3 mtight"><span class="mord mtight">8</span></span></span></span></span></span></span></span></span></span></span></span> which evaluates to <span class="math math-inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mn>256</mn></mrow><annotation encoding="application/x-tex">256</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.6444em;"></span><span class="mord">256</span></span></span></span></span>.</p>
<pre class="language-python" tabindex="0"><code class="language-python">result <span class="token operator">=</span> <span class="token number">2</span> <span class="token operator">**</span> <span class="token number">2</span> <span class="token operator">**</span> <span class="token number">3</span>  <span class="token comment"># Exponentiation is right-associative</span>
<span class="token keyword">print</span><span class="token punctuation">(</span>result<span class="token punctuation">)</span>        <span class="token comment"># Output: 256 (2 ** (2 ** 3) is evaluated as 2 ** 8)</span>
</code></pre>
<p>Understanding these principles is crucial for correctly interpreting and writing Python programming expressions.</p>
<h3>Task</h3>
<p>What will be the output of the following code?</p>
<pre class="language-py" tabindex="0"><code class="language-py"><span class="token keyword">print</span><span class="token punctuation">(</span><span class="token number">2</span> <span class="token operator">**</span> <span class="token number">1</span> <span class="token operator">**</span> <span class="token number">3</span><span class="token punctuation">)</span>
</code></pre><div></div></div></div>
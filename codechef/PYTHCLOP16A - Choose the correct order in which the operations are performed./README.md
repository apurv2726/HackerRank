<h2><a href="https://www.codechef.com/learn/course/python/LTCPY07E/problems/PYTHCLOP16A" target="_blank" rel="noopener noreferrer">PYTHCLOP16A — Choose the correct order in which the operations are performed.</a></h2>

| | |
|---|---|
| **Difficulty** | Difficulty: 750 |
| **Language** | C++ |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [CodeChef PYTHCLOP16A](https://www.codechef.com/learn/course/python/LTCPY07E/problems/PYTHCLOP16A) |

## Topics
_No tags available_

---

## Problem Statement

<div class="_problemStatementWrapper_bh3c4_33"><div class="_problemBodyContent_bh3c4_71"><h3 class="notranslate">Operator precedence</h3><div style="position: relative;"><div class="_audioContainer_41vv0_2" style="width: fit-content;"><div class="_listen_41vv0_12 false"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _headphones_41vv0_52 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="HeadphonesIcon"><path d="M12 3c-4.97 0-9 4.03-9 9v7c0 1.1.9 2 2 2h4v-8H5v-1c0-3.87 3.13-7 7-7s7 3.13 7 7v1h-4v8h4c1.1 0 2-.9 2-2v-7c0-4.97-4.03-9-9-9"></path></svg><p>Listen</p></div></div><div class="_featureToolTip_ov6b9_2  notranslate" style="position: absolute; z-index: 11; display: none;"><svg class="MuiSvgIcon-root MuiSvgIcon-fontSizeMedium _crossButton_ov6b9_29 css-q7mezt" focusable="false" aria-hidden="true" viewBox="0 0 24 24" data-testid="CloseIcon"><path d="M19 6.41 17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"></path></svg><p class="_toolTipHeading_ov6b9_39">Introducing Listen to Problem<span role="img" aria-label="sparkles">✨</span></p><p class="_toolTipPara_ov6b9_49">Don't want to read? Now you can listen to the problem!</p></div></div><p>Operator precedence determines the order in which different operators are evaluated in an expression.<br>
Operators with higher precedence are evaluated before those with lower precedence.<br>
This concept is similar to the rules of arithmetic, where multiplication and division takes precedence over addition and subtraction.</p>
<p>Here's the order of operator precedence in Python from highest to lowest:</p>
<ul>
<li>Parentheses: ()</li>
<li>Exponentiation: **</li>
<li>Unary operators: ~</li>
<li>Multiplication, division, floor division, and modulus operators: *, /, //, %</li>
<li>Addition and subtraction operators: +, -</li>
<li>Relational operators: <, >, <=, >=</li>
<li>Equality operators: ==, !=</li>
<li>Logical AND operator: and</li>
<li>Logical OR operator: or</li>
<li>Assignment operators: =, +=, -= ... and so on</li>
</ul>
<span class="notranslate">
<h3>Task</h3>
<p>Given the expression: <span class="math math-inline"><span class="katex"><span class="katex-mathml"><math xmlns="http://www.w3.org/1998/Math/MathML"><semantics><mrow><mi>a</mi><mo>+</mo><mi>b</mi><mo>∗</mo><mi>c</mi><mi mathvariant="normal">/</mi><mi>d</mi></mrow><annotation encoding="application/x-tex">a + b * c / d</annotation></semantics></math></span><span class="katex-html" aria-hidden="true"><span class="base"><span class="strut" style="height: 0.6667em; vertical-align: -0.0833em;"></span><span class="mord mathnormal">a</span><span class="mspace" style="margin-right: 0.2222em;"></span><span class="mbin">+</span><span class="mspace" style="margin-right: 0.2222em;"></span></span><span class="base"><span class="strut" style="height: 0.6944em;"></span><span class="mord mathnormal">b</span><span class="mspace" style="margin-right: 0.2222em;"></span><span class="mbin">∗</span><span class="mspace" style="margin-right: 0.2222em;"></span></span><span class="base"><span class="strut" style="height: 1em; vertical-align: -0.25em;"></span><span class="mord mathnormal">c</span><span class="mord">/</span><span class="mord mathnormal">d</span></span></span></span></span>. Choose the order in which the operations are preformed in the expression.</p>
</span><div></div></div></div>
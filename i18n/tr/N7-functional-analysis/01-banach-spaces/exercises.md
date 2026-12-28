---
title: Alıştırmalar
source: content/N7-functional-analysis/01-banach-spaces/exercises.md
source_hash: "e4d26e22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bsp-harmonic {level=1}
$x = (1, \frac12, \frac13, \ldots)$ olsun. $\lVert x \rVert_2$ ve $\lVert x \rVert_\infty$ değerlerini bulun. Neden $x \notin \ell^1$ olduğunu açıklayın. Hangi $p$ değerleri için $x \in \ell^p$ olur?
:::

::: exercise exr:bsp-pnorm-limit {level=1}
@alg:bsp-pnorm algoritmasındaki $1 \le s \le n$ sınırlarını kullanarak $x \in \mathbb{R}^n$ için $\lVert x \rVert_\infty \le \lVert x \rVert_p \le n^{1/p} \lVert x \rVert_\infty$ olduğunu gösterin. Buradan $p \to \infty$ iken $\lVert x \rVert_p \to \lVert x \rVert_\infty$ olduğunu çıkarın. $p = 1, 2, 4$ için $\lVert (3, 4) \rVert_p$ değerini bulun.
:::

::: exercise exr:bsp-faber-parabola {level=1}
$f(x) = x (1 - x)$ fonksiyonunun $0$ ve $1$ düzeylerindeki Faber-Schauder katsayılarını, ayrıca $f(0)$ ve $f(1) - f(0)$ değerlerini bulun. $j$ düzeyindeki katsayıları tahmin edin.
:::

::: exercise exr:bsp-quotient-axis {level=1}
Maksimum normlu düzlemde $M$ birinci eksen olsun. $(1, 2)$ noktasının sınıfının bölüm normunu bulun. Aynısını $\lVert \cdot \rVert_1$ normu ile yapın.
:::

::: exercise exr:bsp-l1-dense-l2 {level=2}
$\ell^1$ uzayının, $\ell^2$ uzayında yoğun ama kapalı olmayan bir alt uzay olduğunu gösterin. Buradan $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_2$ normlarının $\ell^1$ üzerinde denk normlar olmadığını çıkarın. $\lVert x \rVert_1 / \lVert x \rVert_2$ oranı istediğiniz kadar büyük olan $x$ dizileri verin.
:::

::: exercise exr:bsp-c1-norm {level=2}
$C^1[0, 1]$ üzerinde $N(f) = |f(0)| + \lVert f' \rVert_\infty$ olsun.

1. $N$'nin bir norm olduğunu ve @prop:nsp-derivative-limit içindeki $\lVert \cdot \rVert_{C^1}$ normuna denk olduğunu gösterin.
2. $\mathbb{R} \times C[0, 1]$ uzayına $|a| + \lVert g \rVert_\infty$ normunu verin. $f \mapsto (f(0), f')$ dönüşümünün, $N$ normlu $C^1[0, 1]$ uzayından bu uzaya bir izometrik izomorfizma olduğunu gösterin. Buradan $C^1[0, 1]$ uzayının tam olduğunu yeniden çıkarın.
:::

::: exercise exr:bsp-basis-c {level=2}
$\mathbf{1} = (1, 1, \ldots)$ ve ardından gelen $e_1, e_2, \ldots$ dizilerinin $c$ uzayının bir Schauder tabanı olduğunu gösterin. $x \in c$ için katsayıları bulun.
:::

::: exercise exr:bsp-c-c0-norms {level=2}
$T \colon c \to c_0$, @prop:bsp-c-c0 ispatındaki izomorfizma olsun.

1. $a > 0$ için $L = \lim x_n$ olmak üzere $T_a x = (a L, x_1 - L, x_2 - L, \ldots)$ olsun; böylece $T_1 = T$ olur. $T_a$'nın $c$ uzayından $c_0$ üzerine, $\lVert T_a \rVert = \max(a, 2)$ ve $\lVert T_a^{-1} \rVert = 1 + 1/a$ olan bir izomorfizma olduğunu gösterin.
2. $\lVert T_a \rVert \, \lVert T_a^{-1} \rVert \ge 3$ olduğunu ve eşitliğin $a = 2$ için sağlandığını gösterin. Buradan $d(c, c_0) \le 3$ sonucunu çıkarın.
3. $S$, $c$ uzayından $c_0$ uzayına herhangi bir izomorfizma olsun. $\lVert S \rVert \, \lVert S^{-1} \rVert > 1$ olduğunu gösterin.
:::

::: exercise exr:bsp-dist-c0 {level=2}
$\ell^\infty$ uzayında $x$ noktasının $c_0$ uzayına uzaklığının $\limsup_n |x_n|$ olduğunu gösterin. Yani bu, $\ell^\infty / c_0$ uzayında $[x]$ sınıfının bölüm normudur.
:::

::: exercise exr:bsp-quotient-open {level=2}
$M$, $X$ normlu uzayının kapalı bir alt uzayı olsun. $\pi$ bölüm dönüşümünün, $X$ uzayının açık birim yuvarını $X/M$ uzayının açık birim yuvarının üzerine gönderdiğini gösterin. Buradan $\pi$ dönüşümünün açık kümeleri açık kümelere gönderdiğini çıkarın.
:::

::: exercise exr:bsp-completion-proof {level=3}
@thm:bsp-completion teoremini ispatlayın.

1. $X$ uzayındaki Cauchy dizilerinin sınıfları üzerinde, toplamların, katların ve $\lim \lVert x_n \rVert$ normunun bir sınıf içinden yapılan seçime bağlı olmadığını gösterin.
2. $\widehat{X}$ uzayının bir normlu uzay olduğunu, @thm:cmpl-completion-exists gereğince tam olduğunu ve sabit dizinin sınıfı olan $\iota x$ elemanının normu koruduğunu gösterin.
3. @thm:cmpl-completion-exists teoremindeki $\varphi$ dönüşümünün doğrusal olduğunu gösterin.
:::

::: exercise exr:bsp-quotient-proof {level=3}
@thm:bsp-quotient-banach teoremini ispatlayın. Teoremin ifadesinden sonraki adımları doldurun: $x_k$ elemanlarının seçimi, $\sum x_k$ serisinin yakınsaması ve $\sum \xi_k = \pi x$ limiti.
:::

::: exercise exr:bsp-faber-rates {level=3}
$f \in C[0, 1]$ olsun ve $a_{j,k}$ onun Faber-Schauder katsayıları olsun.

1. Bütün $s, t$ için $|f(s) - f(t)| \le L |s - t|$ ise $|a_{j,k}| \le L 2^{-j-1}$ ve $\lVert f - L_n f \rVert_\infty \le L 2^{-n-1}$ olduğunu gösterin.
2. $f$ fonksiyonunun ikinci türevi sürekli ise $\lVert f - L_n f \rVert_\infty \le \lVert f'' \rVert_\infty 4^{-n} / 8$ olduğunu gösterin. $f(x) = x^2$ için eşitlik sağlanır.
:::

::: exercise exr:bsp-l1-nearest {level=3}
$\lVert \cdot \rVert_1$ normlu düzlemde, $(1, 1)$ noktasından geçen doğrunun $(1, 0)$ noktasına en yakın bütün noktalarını bulun. Neden birden çok nokta olduğunu ve @thm:bsp-nearest-point teoreminin neden uygulanamadığını açıklayın. $\lVert \cdot \rVert_2$ ve $\lVert \cdot \rVert_\infty$ normlarıyla en yakın noktaları bulun.
:::

::: exercise exr:bsp-banach-1922 {level=4 source=banach1922}
Banach'ın tezi [@banach1922], gerçek bir vektör uzayının kurallarını, bir normu ve tamlığı aksiyom olarak alır. Sonra toplamsal ve sürekli işlemleri inceler. $X$ ve $Y$ normlu uzaylar olsun ve $F \colon X \to Y$ için bütün $x, y$ değerlerinde $F(x + y) = F(x) + F(y)$ olsun.

1. Her rasyonel $r$ sayısı için $F(r x) = r F(x)$ olduğunu gösterin.
2. $\lVert x \rVert \le 1$ için $\lVert F(x) \rVert \le B$ ise $F$'nin sürekli olduğunu gösterin.
3. $F$ sürekli ise $F$'nin doğrusal olduğunu gösterin. Buradan, birim yuvarda sınırlı olan toplamsal bir dönüşümün sınırlı doğrusal bir dönüşüm olduğu sonucunu çıkarın.
:::

::: exercise exr:bsp-clarkson-1936 {level=4 source=clarkson1936}
Clarkson [@clarkson1936] düzgün dışbükey uzayları tanımladı ve $1 < p < \infty$ için $L^p$ uzayının bunlardan biri olduğunu gösterdi. Bu alıştırma, bu koşulun kesin dışbükeylikten daha güçlü olduğunu gösterir.

1. Sonlu boyutlu kesin dışbükey bir normlu uzayın düzgün dışbükey olduğunu gösterin.
2. $\ell^1$ üzerinde $N(x) = \lVert x \rVert_1 + \lVert x \rVert_2$ olsun. $N$'nin $\lVert \cdot \rVert_1$ normuna denk bir norm olduğunu ve kesin dışbükey olduğunu gösterin.
3. $N$ normlu $\ell^1$ uzayının düzgün dışbükey olmadığını gösterin. $x = \frac1n (e_1 + \dots + e_n)$ ve $y = \frac1n (e_{n+1} + \dots + e_{2n})$ elemanlarını kullanın.
:::

::: exercise exr:bsp-compute {level=2 compute=true}
@alg:bsp-faber paketini kullanarak $x^2$ ve $e^x$ fonksiyonlarının $12$ düzeyine kadar Faber-Schauder katsayılarını bulun. Her $n \le 12$ düzeyi için $\lVert f - L_n f \rVert_\infty$ değerini ve komşu iki düzeydeki iki hatanın oranını bulun. @exr:bsp-faber-rates ile karşılaştırın.
:::

::: exercise exr:bsp-lean {level=2 lean=true}
Lean'de Mathlib ile `p : ℝ≥0∞` ve `[Fact (1 ≤ p)]` olsun. @thm:bsp-ellp-complete teoremindeki gerçek diziler durumu olan `CompleteSpace (lp (fun _ : ℕ => ℝ) p)` önermesini ispatlayın.
:::

::: lean exr:bsp-lean
:::

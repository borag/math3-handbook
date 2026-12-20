---
title: Pozitif doğrusal fonksiyoneller
source: content/N6-measure/12-riesz-representation/03-rmk-functionals.md
source_hash: "ebc530e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$C_c(\mathbb{R})$ üzerinde $f \mapsto f(0)$ dönüşümü doğrusaldır ve negatif olmayan fonksiyonlara negatif olmayan değerler verir.

::: definition def:rmk-positive-functional (Pozitif doğrusal fonksiyonel)
$C_c(X)$ üzerinde **pozitif doğrusal fonksiyonel** (positive linear functional), her $f \ge 0$ için $\Lambda f \ge 0$ olan bir $\Lambda : C_c(X) \to \mathbb{R}$ doğrusal dönüşümüdür.
:::

Pozitif bir fonksiyonel monotondur: $f \le g$ ise $\Lambda g - \Lambda f = \Lambda(g - f) \ge 0$ olur. $-|f| \le f \le |f|$ olduğundan $|\Lambda f| \le \Lambda |f|$ elde edilir.

::: example ex:rmk-functionals (Pozitif fonksiyoneller)
1. Bir $x \in X$ noktasında değerlendirme: $\Lambda f = f(x)$.
2. İntegral: $\Lambda f = \int_{\mathbb{R}^n} f \, dm_n$.
3. $C_c(\mathbb{R})$ üzerinde toplam: $\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$. $f$'nin desteği sınırlı olduğundan yalnızca sonlu sayıda terim $0$'dan farklıdır.
4. Kompakt kümelerde sonlu olan bir Borel ölçüsü $\mu$ için $\Lambda f = \int f \, d\mu$ integrali. $f \in C_c(X)$ fonksiyonu Borel ölçülebilirdir ve $M = \max |f|$ olmak üzere $|f| \le M \mathbf{1}_{\operatorname{supp} f}$ olur. Dolayısıyla $f$ integrallenebilirdir.
:::

Dördüncü örnek diğerlerini kapsar: ilk üçü sırasıyla $\delta_x$, $m_n$ ve $\mathbb{Z}$ üzerindeki sayma ölçüsüne göre integrallerdir. Bir sonraki kısmın teoremi, her pozitif fonksiyonelin bu türden bir integral olduğunu söyler.

Pozitif bir fonksiyonel, desteği sabit bir $K$ kompakt kümesinde olan fonksiyonlar üzerinde sınırlıdır. $\lVert f \rVert_X$, $f$'nin [[uniform-norm|düzgün norm]]u, yani $|f|$'nin $X$ üzerindeki supremumu olsun. $U = X$ alınarak @thm:rmk-urysohn-lch gereğince $K \prec \varphi$ olan bir $\varphi$ vardır. $\operatorname{supp} f \subseteq K$ ise $-\lVert f \rVert_X \varphi \le f \le \lVert f \rVert_X \varphi$ olduğundan
$$ |\Lambda f| \le \Lambda \varphi \, \lVert f \rVert_X . $$ {#eq:rmk-bound}
Böylece $f_k \to f$ düzgün yakınsıyorsa ve bütün destekler $K$ içindeyse $\Lambda f_k \to \Lambda f$ olur.

$X = [a, b]$ için cevabı N3'ten biliyoruz. Burada $C_c([a, b])$, tüm $C[a, b]$ uzayıdır ve @prop:bv-riesz-positive pozitif bir fonksiyoneli, artan bir $\alpha$ fonksiyonuyla $\Lambda f = \int_a^b f \, d\alpha$ biçiminde yazar. $\alpha(t)$ değeri, $[a, t]$ üzerinde $1$, $t + 1/n$ noktasından sonra $0$ olan $h_{t, n}$ rampaları için $\Lambda h_{t, n}$ dizisinin limitidir. Bu rampalar $[a, t]$ aralığının gösterge fonksiyonuna azalarak yakınsar. Bu yüzden, sonlu bir $\mu$ ölçüsü için $\Lambda f = \int f \, d\mu$ ise baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince $a < t < b$ için $\alpha(t) = \mu([a, t])$ olur. @fig:rmk-stieltjes içindeki resim bunu nokta kütlesi olan bir fonksiyonel için gösterir.

::: figure fig:rmk-stieltjes {fig=n6-rmk-stieltjes width=0.95}
$C[0, 1]$ üzerinde $\Lambda f = \int_0^1 2x f(x) \, dx + \frac12 f(\frac12)$ fonksiyoneli. Eğriler $n = 4$ ve $n = 16$ için $t \mapsto \Lambda h_{t, n}$ eğrileridir. Kalın eğri $\alpha(t) = \mu([0, t])$ eğrisidir: $t < \frac12$ için $t^2$, $\frac12 \le t < 1$ için $t^2 + \frac12$ ve $\alpha(1) = \Lambda 1 = \frac32$. $\alpha$'nın $\frac12$ noktasındaki sıçraması nokta kütlesidir.
:::

Genel bir $X$ uzayında sıralama yoktur, bu yüzden bir $\alpha$ fonksiyonu da yoktur. Bunun yerine $\Lambda$'yı açık kümelerin ve kompakt kümelerin gösterge fonksiyonlarına yakın fonksiyonlar üzerinde test ederiz.

::: check chk:rmk-functionals
1. $\Lambda f = f(0) - f(1)$, $C_c(\mathbb{R})$ üzerinde pozitif bir fonksiyonel midir?
2. @fig:rmk-stieltjes içindeki fonksiyonel için $\Lambda 1$ değerini ve $g(x) = x$ için $\Lambda g$ değerini hesaplayın.
3. $\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$ ve $K = [0, 2]$ olsun. $K \prec \varphi$ olan bir $\varphi$ bulun ve onun için @eq:rmk-bound sınırını yazın.
:::

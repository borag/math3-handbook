---
title: Hesaplama
source: content/P8-high-dimensional-probability/07-matrix-concentration/09-mci-computing.md
source_hash: "f8b41b98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f(A)$'yı @eq:mci-function ile hesaplamak için özvektörlere ihtiyacımız vardır. Jacobi'nin 1846 tarihli yöntemi, iki koordinatlı bir düzlemdeki dönmelerle $A$'yı gitgide daha köşegen yapar [@jacobi1846].

$A$ simetrik ve $a_{pq} \ne 0$ olsun. $R$, $Re_p = \cos\phi \, e_p - \sin\phi \, e_q$ ve $Re_q = \sin\phi \, e_p + \cos\phi \, e_q$ koşullarını sağlayan ve öbür $e_j$ vektörlerini sabit bırakan dönme olsun. O zaman $R^{\mathsf T} A R$ matrisinin $(p, q)$ yerindeki sayı $\frac12 (a_{pp} - a_{qq}) \sin 2\phi + a_{pq} \cos 2\phi$ olur. Şunları alalım:
$$ \theta = \frac{a_{qq} - a_{pp}}{2 a_{pq}} , \qquad \tau = \tan \phi = \frac{\operatorname{sgn} \theta}{\lvert \theta \rvert + \sqrt{\theta^2 + 1}} \qquad (\operatorname{sgn} 0 = 1) $$ {#eq:mci-rotation}
Bu seçimle bu sayı $0$ olur, çünkü $\tau^2 + 2\theta\tau - 1 = 0$.

::: algorithm alg:mci-function (Simetrik bir matrisin fonksiyonu)
1. girdi: simetrik bir $n \times n$ matris $A$, bir fonksiyon $f$ ve bir sayı $\eta > 0$
2. $Q = I$ olsun
3. $A$'nın köşegeni dışındaki karelerin toplamı $\eta^2$'den büyük olduğu sürece tekrarlayın
4. | $\lvert a_{pq} \rvert$ en büyük olacak şekilde $p < q$ seçin
5. | $R$, @eq:mci-rotation ile verilen $\tau$'ya sahip dönme olsun
6. | $A$ yerine $R^{\mathsf T} A R$ ve $Q$ yerine $QR$ koyun
7. $Q \operatorname{diag}(f(a_{11}), \ldots, f(a_{nn})) Q^{\mathsf T}$ matrisini döndürün
:::

::: proposition prop:mci-jacobi (Döngü sona erer) {lean="none: not in Mathlib"}
$n \ge 2$ olsun ve $h_k$, $k$ dönmeden sonra köşegen dışındaki karelerin toplamı olsun. O zaman $h_{k+1} \le \big( 1 - \frac{2}{n(n-1)} \big) h_k$. Sonunda her $a_{ii}$, doğru sırada alındığında, ilk matrisin bir özdeğerinden en çok $\eta$ kadar farklıdır.
:::

::: proof
Bir dönme bütün karelerin toplamını korur ve $p$ ile $q$ satırlarında ve sütunlarında $(a_{pj}, a_{qj})$ ikililerini, $j \ne p, q$ için, bir dönmeyle değiştirir. Demek ki köşegen dışında toplamı yalnızca $(p, q)$ ve $(q, p)$ yerlerindeki iki eleman değiştirir ve $h_{k+1} = h_k - 2a_{pq}^2$ olur. $n(n-1)$ karenin en büyüğü en az onların ortalaması kadardır, bu yüzden $a_{pq}^2 \ge h_k/(n(n-1))$. İkinci iddia için son matrisi, $D$ köşegen olmak üzere, $D + E$ biçiminde yazalım. O zaman $\lVert E \rVert \le \lVert E \rVert_F \le \eta$ olur ve @cor:man-weyl özdeğerlerdeki değişimi sınırlar.
:::

$\log A$ için sondaki $a_{ii}$ sayıları pozitif olmalıdır. $\eta$, $\lambda_{\min}(A)$'dan küçükse bu böyledir. Rastgele $5 \times 5$ matrisler ve $\eta = 10^{-14} \lVert A \rVert_F$ için program yaklaşık $33$ dönmeye ihtiyaç duyar, sınır ise $612$'dir. Testler $e^{\log A} = A$ eşitliğini $10^{-12}$ hata payıyla, @thm:mci-golden-thompson ve @thm:mci-lieb ifadelerini de $5$ mertebesinden rastgele matrisler için kontrol eder.

Özdeğerler normu da verir. @fig:mci-bernstein içindeki toplamı $N = 20n$ toplananla alalım. O zaman $\sum_i \mathbb{E} X_i^2 = \frac{2N}{n} I$ ve her $n$ için $\sigma^2 = 40$ olur.

| $n$ | $\lVert S \rVert$ ortalaması | @eq:mci-expectation sınırı |
| --- | --- | --- |
| $5$ | $9.6$ | $14.3$ |
| $10$ | $11.0$ | $16.5$ |
| $20$ | $11.7$ | $18.4$ |
| $40$ | $12.2$ | $20.2$ |

Sınır $\sqrt{\log n}$ gibi büyür. Simülasyonla bulunan ortalamalar $2\sigma = 12.6$ değerinin altında kalır. Gauss toplamları için bu, @eq:mci-free içindeki ilk terimdir.

::: check chk:mci-computing
1. Satırları $(2, 1)$ ve $(1, 2)$ olan matris için @alg:mci-function algoritmasının bir adımını yapın.
2. Algoritma köşegen bir matrise ne yapar?
3. @prop:mci-jacobi, $n = 2$ için kaç dönmeye izin verir?
:::

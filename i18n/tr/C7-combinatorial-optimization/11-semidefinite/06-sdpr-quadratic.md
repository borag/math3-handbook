---
title: Herhangi bir kuadratik form
source: content/C7-combinatorial-optimization/11-semidefinite/06-sdpr-quadratic.md
source_hash: "be15afa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç işaret

Şu kuadratik formu
$$ x^{\mathsf T} A x = 2 (x_1 + x_2)^2 + 2 (x_1 + x_3)^2 + 4 (x_2 - x_3)^2 , \qquad A = \begin{bmatrix} 4 & 2 & 2 \\ 2 & 6 & -4 \\ 2 & -4 & 6 \end{bmatrix} $$ {#eq:sdpr-form}
$x_i = \pm 1$ işaretleri için olabildiğince büyük yapalım. Her kare 0 ya da 4'tür. İlk iki kare üç işaretin hepsinin eşit olmasını, üçüncüsü ise $x_2 \neq x_3$ olmasını ister. $(1, 1, -1)$ işaretleri $8 + 0 + 16 = 24$, eşit işaretler 16 verir. En büyük değer 24'tür.

İşaretlerin yerine birim vektörlerle değer şudur:
$$ \sum_{i,j} a_{ij} \, v_i \cdot v_j = 16 + 4 v_1 \cdot v_2 + 4 v_1 \cdot v_3 - 8 v_2 \cdot v_3 = 25 - \lVert 2 v_2 + 2 v_3 - v_1 \rVert^2 . $$
Demek ki değer en çok 25'tir. $v_1 = 2(v_2 + v_3)$ için, yani $v_2 \cdot v_3 = -\frac78$ ve $v_1 \cdot v_2 = v_1 \cdot v_3 = \frac14$ için 25'e eşittir ve düzlemde böyle vektörler vardır.

En büyük kesim bu problemin bir durumudur. @eq:sdpr-laplacian gereğince $A = \frac14 L$ olan formdur ve $w \ge 0$ için bu matris pozitif yarı tanımlıdır. Genel olarak pozitif yarı tanımlı bir $A$'nın köşegen dışında $a_{ij} > 0$ olan elemanları da $a_{ij} < 0$ olan elemanları da olabilir. O zaman Kısım 11.3'ün ispatı işlemez: ispat iki yanı ayrıt ayrıt karşılaştırıyordu ve bunun için her yerde aynı işaret gerekir.

## İşaretlerin çarpımları

$x_i$, rastgele bir $g$ vektörü için $g \cdot v_i$'nin işareti olsun. $x_i x_j$ çarpımı $\frac{\theta_{ij}}{\pi}$ olasılıkla $-1$, aksi hâlde 1'dir. Demek ki
$$ \mathbb{E}[x_i x_j] = 1 - \frac{2 \theta_{ij}}{\pi} = \frac2\pi \Bigl( \frac\pi2 - \arccos(v_i \cdot v_j) \Bigr) = \frac2\pi \arcsin(v_i \cdot v_j) . $$ {#eq:sdpr-arcsine}
Arksinüs 0'ın yakınında argümanına yakındır. Örnekte rastgele düzlem $16 + \frac2\pi (8 \arcsin\frac14 + 8 \arcsin\frac78) = 22.71\ldots$ beklenen değerini verir; bu, 25'in yaklaşık $\%91$'idir.

Bütün çiftler için birlikte $\arcsin(v_i \cdot v_j)$'yi $v_i \cdot v_j$ ile karşılaştırmak için arksinüsün kuvvet serisini kullanırız. Seride bir matrisin elemanlarının kuvvetleri vardır ve bunlar için Schur'un bir teoremi vardır.

::: lemma lem:sdpr-schur (Schur) {lean="none: the statement is Matrix.PosSemidef.hadamard in Mathlib"}
$A$ ve $B$ pozitif yarı tanımlı $n \times n$ matrisler olsun. O zaman elemanları $a_{ij} b_{ij}$ olan matris pozitif yarı tanımlıdır.
:::

::: proof
@prop:sdpr-gram gereğince $a_{ij} = u_i \cdot u_j$ ve $b_{ij} = v_i \cdot v_j$ olan vektörler vardır. O zaman
$$ a_{ij} b_{ij} = \sum_{k} u_i(k) u_j(k) \cdot \sum_{l} v_i(l) v_j(l) = \sum_{k, l} \bigl( u_i(k) v_i(l) \bigr) \bigl( u_j(k) v_j(l) \bigr) . $$
Bu, iki uzun vektörün iç çarpımıdır: $i$'nin vektörünün elemanları, bütün $(k, l)$ ikilileri için $u_i(k) v_i(l)$'dir. Demek ki matris bir iç çarpım tablosudur ve @prop:sdpr-gram iddiayı verir.
:::

Bu, matris çarpımı değildir: $AB$'nin simetrik olması bile gerekmez.

::: theorem thm:sdpr-nesterov (Nesterov) {lean="none: Mathlib has no approximation algorithms"}
$A$ pozitif yarı tanımlı bir $n \times n$ matris olsun ve $v_1, \dots, v_n$, değeri $Z = \sum_{i,j} a_{ij} \, v_i \cdot v_j$ olan birim vektörler olsun. O zaman rastgele hiperdüzlemle yuvarlamanın $x$ işaretleri şunu sağlar:
$$ \mathbb{E}[x^{\mathsf T} A x] = \frac2\pi \sum_{i,j} a_{ij} \arcsin(v_i \cdot v_j) \ge \frac2\pi Z . $$
Vektörler vektör programının en büyük değerini alıyorsa bu, $x^{\mathsf T} A x$'in bütün $x \in \{-1, 1\}^n$ üzerinden en büyük değerinin en az $\frac2\pi$ katıdır.
:::

::: proof
Eşitlik @eq:sdpr-arcsine eşitliğidir; iki yanın da 1 olduğu $i = j$ için de geçerlidir.

*Seri.* $-1 < t < 1$ için arksinüs, $(1 - s^2)^{-1/2}$'nin 0'dan $t$'ye integralidir. Binom serisi (@thm:binomial-series) ve terim terim integral alma (@prop:ps-integrate) şunu verir:
$$ \arcsin t = \sum_{k=0}^{\infty} c_k t^{2k+1} , \qquad c_k = \frac{1}{4^k (2k+1)} \binom{2k}{k} > 0 , \qquad c_0 = 1 . $$ {#eq:sdpr-series}
$t = \pm 1$ de gerekir. $0 < t < 1$ için bir $\sum_{k \le K} c_k t^{2k+1}$ kısmi toplamı en çok $\arcsin t < \frac\pi2$'dir. $t$ 1'e gitsin: her $K$ için $\sum_{k \le K} c_k \le \frac\pi2$ olur. Demek ki $\sum_k c_k$ yakınsar ve Weierstrass testi (@thm:weierstrass-m-test) gereğince seri $[-1, 1]$ üzerinde düzgün yakınsar. Toplamı orada süreklidir ve içeride arksinüsle uyuşur, dolayısıyla iki uçta da onunla uyuşur.

*Matris.* $X$, elemanları $x_{ij} = v_i \cdot v_j$ olan matris olsun ve $Y$'nin elemanları $\arcsin(x_{ij}) - x_{ij}$ olsun. @eq:sdpr-series gereğince $y_{ij} = \sum_{k \ge 1} c_k x_{ij}^{2k+1}$'dir. Her $k$ için, elemanları $x_{ij}^{2k+1}$ olan matris, $2k$ kez kullanılan @lem:sdpr-schur gereğince pozitif yarı tanımlıdır. $c_k > 0$ çarpanlı toplamlar ve limitler bu özelliği korur, çünkü $z^{\mathsf T} Y z \ge 0$ kapalı bir koşuldur. Demek ki $Y \succeq 0$'dır.

*Son.* @thm:ipm-sdp-duality teoreminin birinci maddesindeki gibi, pozitif yarı tanımlı iki matris için $\langle A, Y \rangle \ge 0$'dır. Bu, $\sum_{i,j} a_{ij} \arcsin(v_i \cdot v_j) \ge Z$ der. Son cümle geçerlidir, çünkü işaretler tek boyutta birim vektörlerdir ve $Z$, işaretler üzerinden en büyük değerden küçük değildir.
:::

Sayı $\frac2\pi = 0.6366\ldots$'dır ve $\alpha_{\mathrm{GW}}$'den küçüktür. Bu, iki işaretten de elemanları olan matrislerin bedelidir. Örnekte teorem $15.9$ vaat eder, ortalama ise $22.7$ idi. @exr:sdpr-two-over-pi, yol gösterilen bir ispatla, $\frac2\pi$'nin bu yuvarlama için en iyisi olduğunu gösterir.

$A \succeq 0$ koşulu gereklidir. Kısım 11.3'teki negatif ağırlıklarla ilgili uyarı, yarı tanımlı olmayan bir formdur ve orada hiçbir oran geçerli değildir.

::: check chk:sdpr-quadratic
1. $A$, bütün elemanları 1 olan matris olsun. İşaretler ve vektörler üzerinden en büyük değeri bulun. Rastgele hiperdüzlemle yuvarlama, optimal vektörler için ne verir?
2. Serinin ilk iki terimi $t + \frac{t^3}{6}$'dır. Bunları $t = \frac14$ için hesaplayın ve $\arcsin\frac14 = 0.25268\ldots$ ile karşılaştırın.
:::

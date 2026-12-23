---
title: "Rastgele matrisler"
source: content/G12-lie-groups/05-haar-measure/07-lhaa-random.md
source_hash: "ca0ae08b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$O(n)$'nin rastgele bir elemanını $\mu_{O(n)}$ dağılımıyla nasıl seçeriz? $n^2$ eleman birbirine bağlıdır. Ama hiçbir koşulu olmayan bir matrisle başlayabiliriz.

Standart normal bir sayının $\mathbb{R}$ üzerindeki yoğunluğu $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$'dir. $M$, elemanları bağımsız standart normal sayılar olan rastgele bir gerçek $n \times n$ matris olsun. Yoğunlukların çarpımı şudur:
$$ (2\pi)^{-n^2/2} \, e^{-|M|^2/2} , \qquad |M|^2 = \sum_{i,j} m_{ij}^2 . $$ {#eq:lhaa-normal}
Bu yalnızca $M$'nin $\mathbb{R}^{n^2}$'deki uzunluğuna bağlıdır. Tersinir bir matrisin, $Q \in O(n)$ ve $R$, köşegeni *pozitif* olan bir üst üçgen matris olmak üzere $M = QR$ [[qr-factorization|ayrışımı]], sütunlara uygulanan [[gram-schmidt|Gram-Schmidt yönteminin]] sonucudur.

::: proposition prop:lhaa-qr (Normal elemanlar üzerinde Gram-Schmidt) {lean="none: Mathlib has the Gram-Schmidt process, but not the law of the factor Q of a random matrix"}
$M$, elemanları bağımsız standart normal olan rastgele bir $n \times n$ matris olsun. O zaman $M$, $1$ olasılıkla tersinirdir ve $R$, köşegeni pozitif olan bir üst üçgen matris olmak üzere $M = QR$'nin $Q$ çarpanının dağılımı $\mu_{O(n)}$'dir.
:::

::: proof
*Tersinir.* İlk $k - 1$ sütun sabit tutulsun. Bunlar, boyutu $n$'den küçük olan bir alt uzay gerer; bu, $\mathbb{R}^n$'de Lebesgue ölçüsü $0$ olan bir kümedir. Demek ki $k$. sütun $0$ olasılıkla bunun içindedir. @thm:fub-tonelli gereğince sütunlar $0$ olasılıkla bağımlıdır.

*Biricik.* $QR = Q'R'$ ise $Q'^{-1}Q = R'R^{-1}$ hem ortogonaldir hem de köşegeni pozitif olan bir üst üçgen matristir. Tersi devriğidir, dolayısıyla köşegendir, o hâlde $I$'dır. Gram ve Schmidt'in yöntemi $Q(M)$'yi sürekli formüllerle verir.

*Değişmez.* $A \in O(n)$ olsun. $M \mapsto AM$ dönüşümü her sütunun uzunluğunu korur, dolayısıyla $\mathbb{R}^{n^2}$ üzerinde ortogonaldir. @eq:lhaa-normal yoğunluğunu ve Lebesgue ölçüsünü korur. Demek ki $AM$'nin dağılımı $M$'ninkiyle aynıdır. Ama $AM = (AQ)R$'dir, dolayısıyla teklik gereğince $Q(AM) = AQ(M)$'dir. O hâlde $AQ(M)$'nin dağılımı $Q(M)$'ninkiyle aynıdır. Bu dağılım, $O(n)$ üzerinde toplam kütlesi $1$ olan bir sol değişmez ölçüdür, dolayısıyla @thm:lhaa-haar gereğince $\mu_{O(n)}$'dir.
:::

Aynı ispat, bağımsız normal gerçek ve sanal kısımlarla, $U(n)$ için de geçerlidir.

::: pitfall pit:lhaa-sign
Birçok program, $R$'nin köşegeninde negatif sayılar bulunan bir $M = QR$ ayrışımı döndürür. O zaman $Q$'nun dağılımı işaretlerin kuralına bağlıdır. $n = 1$ için bir program her zaman $Q = 1$ ve $R = M$ döndürebilir. Ama $\mu_{O(1)}$, $1$ ve $-1$'in her birine $\frac12$ olasılığını verir. Çaresi, $Q$'nun $j$. sütununu $r_{jj}$'nin işaretiyle çarpmaktır.
:::

::: example ex:lhaa-moments (İlk momentler)
$g$, $O(n)$'de $\mu_{O(n)}$ dağılımıyla rastgele olsun. İlk sütunu $u$, $S^{n-1}$ üzerinde düzgün dağılır (@ex:lhaa-quotients). $u_1^2, \dots, u_n^2$ sayılarının toplamı $1$'dir ve ortalamaları aynıdır, dolayısıyla $g_{11}^2$'nin ortalaması $1/n$'dir.

Dördüncü kuvvet için $x \in \mathbb{R}^n$'nin elemanları bağımsız standart normal ve $r = |x|$ olsun. @thm:cvar-polar gereğince $x/r$ yönü küre üzerinde düzgün dağılır ve $r$'den bağımsızdır. Demek ki $x_1^4$'ün ortalaması, $r^4$'ün ortalaması ile $u_1^4$'ün ortalamasının çarpımıdır. $x_i^2$'nin ortalaması $1$, $x_i^4$'ünki $3$'tür. Demek ki $r^4 = \sum_{i,j} x_i^2x_j^2$'nin ortalaması $3n + n(n - 1) = n(n + 2)$'dir. Şunu elde ederiz:
$$ \int_{O(n)} g_{11}^2 \, dg = \frac1n , \qquad \int_{O(n)} g_{11}^4 \, dg = \frac{3}{n(n + 2)} . $$ {#eq:lhaa-moments}
$n = 3, 4, 5$ için ikinci sayı $\frac15$, $\frac18$, $\frac{3}{35}$'tir. $n \ge 2$ ise $SO(n)$'nin rastgele bir elemanının ilk sütunu da aynı momentlerle düzgün dağılır.
:::

@fig:lhaa-random, Kısım 5.1'in iki dağılımını yeniden gösterir.

::: figure fig:lhaa-random {fig=g12-lhaa-random width=1.0}
Yarıçapı $\pi$ olan yuvarda $\theta\mathbf{n}$ vektörleri olarak 500 rastgele dönme, bir yandan görünüş. (a) Eksen ve açı düzgün dağılınca noktalar merkezde yığılır. (b) Haar ölçüsüyle yığılmazlar. Yuvardaki yoğunlukları @fig:lhaa-exp içindeki yoğunluktur.
:::

::: check chk:lhaa-random
1. $n \ge 2$ için $g_{11}g_{12}$'nin $O(n)$ üzerindeki ortalamasını bulun. $O(n)$'nin hangi elemanı yardım eder?
2. $M$'nin elemanları normal yerine $[-1, 1]$ üzerinde düzgün dağılsın. İspatın hangi adımı geçersiz olur?
3. $g_{ii}g_{jj}$ çarpımlarından, $(\operatorname{tr} g)^2$'nin $O(n)$ üzerindeki ortalaması nedir?
:::

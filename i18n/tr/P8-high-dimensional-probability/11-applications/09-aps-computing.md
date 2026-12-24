---
title: Hesaplama
source: content/P8-high-dimensional-probability/11-applications/09-aps-computing.md
source_hash: "960b72c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:aps-program programı, bir değişken değişikliğinden sonra bir doğrusal programdır ve doğrusal programlar için yazılmış her çözücü onu ele alabilir. Büyük $n$ için kısa bir yineleme yeterlidir. Bu yineleme, hesaplaması kolay iki dönüşüm kullanır. Birincisi her koordinatı küçültür,
$$ S(z)_i = \operatorname{sgn}(z_i) \, ( \lvert z_i \rvert - 1 )_+ , $$ {#eq:aps-soft}
ikincisi ise $Az = b$ sisteminin çözümleri üzerine ortogonal izdüşümdür. $A$'nın rankı $m$ ise bu izdüşüm $P(v) = v - A^{\mathsf T} (AA^{\mathsf T})^{-1} (Av - b)$ olur. Yineleme, Douglas ve Rachford'un parçalama yöntemidir [@douglasrachford1956; @lionsmercier1979].

::: algorithm alg:aps-l1 (En küçük $\ell^1$ normu)
1. girdi: rankı $m$ olan bir $m \times n$ matris $A$, bir $b$ vektörü ve bir $\eta > 0$ sayısı
2. $z = 0$ olsun
3. tekrarlayın
4. | $x = S(z)$ olsun
5. | $y = P(2x - z)$ olsun
6. | $\lvert y - x \rvert \le \eta$ ise $y$'yi döndürün
7. | $z$ yerine $z + y - x$ koyun
:::

$x$ noktasının adımların çoğunda birçok sıfır koordinatı vardır ve $y$, $Ay = b$ sistemini çözer. İkisi çakıştığında bu nokta programın bir çözümüdür. Sıradaki sınır bunu bir hata payıyla söyler, bu yüzden durma kuralı güvenlidir.

::: proposition prop:aps-stopping (Durma kuralı) {lean="none: not in Mathlib"}
$x$ ve $y$, @alg:aps-l1 algoritmasının bir adımındaki noktalar olsun ve $d = \lvert y - x \rvert$ olsun. $Au = b$ olan her $u$ için
$$ \lVert y \rVert_1 \le \lVert u \rVert_1 + d \, \big( 2 \sqrt n + \lvert u - y \rvert \big) . $$ {#eq:aps-stopping}
:::

::: proof
$v = z - x$ olsun. @eq:aps-soft gereğince her $i$ için $\lvert v_i \rvert \le 1$ olur ve $v_i = \operatorname{sgn} x_i$ eşitliği $x_i \ne 0$ ise sağlanır. Böylece $\langle v, x \rangle = \lVert x \rVert_1$ ve $\langle v, u \rangle \le \lVert u \rVert_1$ olur. $2x - z = x - v$ olduğundan $y - (x - v)$ vektörü $\ker A$ uzayına ortogonaldir ve bu uzay $u - y$ vektörünü içerir. Dolayısıyla $\langle v, u - y \rangle = \langle x - y, u - y \rangle \ge - d \lvert u - y \rvert$ olur ve şunu elde ederiz:
$$ \lVert u \rVert_1 \ge \langle v, x \rangle + \langle v, y - x \rangle + \langle v, u - y \rangle \ge \lVert x \rVert_1 - d \sqrt n - d \lvert u - y \rvert . $$
Son olarak $\lVert x \rVert_1 \ge \lVert y \rVert_1 - d \sqrt n$ olur.
:::

$\lvert y - x \rvert$ değerinin $0$'a yakınsaması, Lions ve Mercier'nin bu yöntem için bir teoremidir ve onu ispatsız kullanıyoruz [@lionsmercier1979]. @eq:aps-soft içindeki $1$ eşiği, koordinatları $1$ mertebesinde olan vektörlere uygundur. Başka veriler için önce $b$ bir sayıya bölünür.

Programda önce $A$'nın satırları ortonormal yapılır ve bu, çözümleri değiştirmez. Rastgele bir $x$ vektörünün, $s$ rastgele yerinde $N(0, 1)$ değerleri vardır. $A$ matrisi bir Gauss matrisidir ve her $x$ için yenidir. Son $y$'nin bu vektöre uzaklığı, vektörün uzunluğunun en çok $0.001$ katı ise çalıştırma başarılıdır. Burada $\eta = 10^{-5}$ alınır. $n = 1000$, $s = 10$ ve $m = 160$ için testteki on vektörün hepsi bulundu: dokuzu $600$ adımdan daha azında, biri $2103$ adımda. Tabloda $n = 200$ ve $s = 10$ alındı, her $m$ için $50$ vektör ve en çok $1000$ adım kullanıldı.

| $m$ | $20$ | $30$ | $40$ | $50$ | $60$ | $70$ |
| --- | --- | --- | --- | --- | --- | --- |
| başarı sayısı | $0$ | $2$ | $26$ | $46$ | $50$ | $50$ |

@eq:aps-descent-width sınırı burada $72.4$ değerindedir ve en iyi $\tau$ ile $40.8$ elde edilir. Küçük matrisler için bir test, algoritmayı eksiksiz bir aramayla karşılaştırır. Bir doğrusal programın, sıfırdan farklı en çok $m$ koordinatı olan bir çözümü vardır. Bu yüzden $m = 3$ ve $n = 7$ için $\binom73 = 35$ sistemi çözmek yeterlidir.

Kovaryans, $\Sigma_N - \Sigma$ matrisinin normu dışında yineleme gerektirmez. Program bu normu kuvvet yöntemiyle bulur. $\mathbb{R}^{100}$ uzayındaki Gauss vektörü için $100$, $1000$ ve $10\,000$ noktalık örneklemler $3.11$, $0.68$ ve $0.20$ hatalarını verdi.

::: check chk:aps-computing
1. Algoritma $b = 0$ için ne yapar?
2. $n = 2$ ve $A = (3, 1)$, $b = 3$ olsun. $z = 0$ ile başlayarak ilk adımı yapın.
3. Algoritma, deneydeki $x$ vektöründen uzak bir $y$ ile duruyor. Bu, algoritmanın bir hatası mıdır?
:::

---
title: Hesaplama
source: content/P8-high-dimensional-probability/06-random-matrices/08-rmn-computing.md
source_hash: "c1012af1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca en büyük ve en küçük tekil değer gerekiyorsa, tekrarlı çarpma yeterlidir. $S = A^{\mathsf T} A$ matrisini rastgele bir $x$ yönüne birçok kez uygulayın. $x$'in en büyük özdeğer $s_1(A)^2$ yönündeki kısmı en hızlı büyür. En küçük tekil değer için $S^{-1}$ uygulayın.

::: algorithm alg:rmn-singular (En büyük ve en küçük tekil değer)
1. girdi: rankı $n$ olan bir $m \times n$ matris $A$ ve adım sayısı $k$
2. rastgele bir birim vektör $x \in \mathbb{R}^n$ çekin ve $y = x$, $S = A^{\mathsf T} A$ olsun
3. $S = L L^{\mathsf T}$ ayrışımının Cholesky çarpanı $L$'yi hesaplayın
4. $k$ kez tekrarlayın
5. | $x = Sx$ olsun ve $x$'i uzunluğuna bölün
6. | $L L^{\mathsf T} z = y$ sistemini çözün ve $y = z / \lvert z \rvert$ olsun
7. $\lvert Ax \rvert$ ve $\lvert Ay \rvert$ değerlerini döndürün
:::

@eq:rmn-extreme gereğince sonuç $\lvert Ax \rvert \le s_1(A)$ ve $\lvert Ay \rvert \ge s_n(A)$ eşitsizliklerini sağlar. Hatanın, tekil değerler arasında bir boşluk gerektirmeyen bir sınırı vardır.

::: proposition prop:rmn-power (Kuvvet yönteminin hatası) {lean="none: a computation with a random start"}
$x$, @alg:rmn-singular algoritmasının $k$ adımdan sonraki sonucu olsun. Başlangıç üzerinden en az $\frac12$ olasılıkla şu sağlanır:
$$ (4n)^{-1/(4k+2)} \, s_1(A) \le \lvert Ax \rvert \le s_1(A) . $$ {#eq:rmn-power}
:::

::: proof
Başlangıç $\theta$ olsun, $u_1, \ldots, u_n$ ise $S u_i = \lambda_i u_i$ ve $\lambda_1 = s_1(A)^2$ olan bir ortonormal taban olsun ve $b_i = \langle \theta, u_i \rangle^2$ diyelim. $b_i$'lerin toplamı $1$'dir. $x$, $S^k \theta$ vektörünün uzunluğuna bölünmüşü olduğundan şunu elde ederiz:
$$ \lvert Ax \rvert^2 = \langle Sx, x \rangle = \frac{\sum_i b_i \lambda_i^{2k+1}}{\sum_i b_i \lambda_i^{2k}} \ge \Big( \sum_i b_i \lambda_i^{2k+1} \Big)^{1/(2k+1)} \ge b_1^{1/(2k+1)} \lambda_1 . $$
İlk eşitsizlik, $b_i$ ağırlıkları için Jensen eşitsizliğidir (@prop:lsp-jensen): $\sum b_i \lambda_i^{2k} \le \big( \sum b_i \lambda_i^{2k+1} \big)^{2k/(2k+1)}$. @thm:rmn-smallest ispatındaki gibi, en az $\frac12$ olasılıkla $b_1 \ge \frac{1}{4n}$ olur. Karekök alın.
:::

$n = 250$ ve $k = 100$ için çarpan $0.983$'tür. En küçük değer için $\mu_i = 1/\lambda_i$ diyelim; böylece $\lvert Ay \rvert^2 = \sum_i b_i \mu_i^{2k-1} / \sum_i b_i \mu_i^{2k}$ olur. Aynı ispat bu iki üsle, yine en az $\frac12$ olasılıkla, $\lvert Ay \rvert \le (4n)^{1/(4k)} s_n(A)$ verir.

@prop:rmn-packing ispatı, mümkün olduğu sürece nokta ekler. Bir program ise yalnızca bazı noktaları deneyebilir.

::: algorithm alg:rmn-net (Kürenin bir ağı için rastgele arama)
1. girdi: $n$, $\varepsilon > 0$ ve başarısızlık sayısı $R$
2. boş nokta listesiyle başlayın
3. art arda $R$ çekiliş başarısız olana kadar tekrarlayın
4. | $S^{n-1}$ küresinden düzgün dağılımlı bir $\theta$ noktası çekin
5. | listedeki her $x$ için $\lvert \theta - x \rvert \ge \varepsilon$ ise $\theta$'yı listeye ekleyin
6. | değilse çekiliş başarısız olmuştur
7. listeyi döndürün
:::

Bütün uzaklıklar en az $\varepsilon$'dur, bu yüzden @prop:rmn-volume gereğince program en çok $(1 + 2/\varepsilon)^n$ noktayla durur. Liste, denenen noktaların bir ağıdır, ama kürenin bir ağı olması gerekmez. Kürenin, listeye $\varepsilon$ uzaklığı içinde olmayan noktalarının alandaki payı $\eta$ ise, sonraki $R$ çekilişin hepsi yalnızca $(1 - \eta)^R$ olasılıkla başarısız olur.

$\varepsilon = \frac14$ ve $R = 10\,000$ ile yapılan bir çalıştırma düzlemde $18$, $\mathbb{R}^3$ içinde $136$ ve $\mathbb{R}^4$ içinde $808$ nokta verdi. $9^n$ sınırları $81$, $729$ ve $6561$'dir. $10\,000$ yeni rastgele noktanın hepsini ilk iki liste örttü, üçüncüsü ise $4$ tanesini dışarıda bıraktı. @ex:rmn-signs içindeki $250$ sütun için bir ağ fazlasıyla büyüktür ve @alg:rmn-singular hiçbir ağ gerektirmez.

::: check chk:rmn-computing
1. $A$ birim matris ise @alg:rmn-singular $\lvert Ax \rvert$ olarak ne döndürür?
2. @eq:rmn-power, $0.99$ çarpanı ve $n = 250$ için kaç adım $k$ ister?
3. $S^0$ küresinin iki noktası vardır. @alg:rmn-net, $n = 1$ ve $\varepsilon = 1$ için hangi listeleri döndürebilir ve bunların hangileri ağdır?
:::

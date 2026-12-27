---
title: Çözümler
source: content/T8-diophantine-approximation/07-siegels-lemma/solutions.md
source_hash: "1938c50e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsie-opening
1. Hata $\frac{29}{23} - \sqrt[3]{2} = 9.485 \cdot 10^{-4}$ ve $\log(1/(9.485 \cdot 10^{-4}))/\log 23 = 2.22$ olur.
2. $\frac9{s+1} + s$ ifadesinin $s = 0, 1, 2, 3$ için değerleri $9$, $5.5$, $5$ ve $5.25$'tir ve $s = 3$'ten itibaren büyürler. Demek ki minimumu $s = 2$ verir. Beş üs $9$, $5.5$, $5$, $\sqrt{18} = 4.243\ldots$ ve $2$'dir.
3. $c(\alpha)$ sabitine ihtiyacınız vardır. Bir çözüm için $q < c(\alpha)^{-1/(\tau - n)}$ olur ve böyle her $q$ için $q\alpha$'ya yakın $p$ tam sayılarını denersiniz.
:::

::: answer chk:dsie-siegel
1. $(6, 10, 15)$ satırının uzunluğu $\sqrt{361} = 19$'dur ve $6$, $10$ ile $15$'in en büyük ortak böleni $D = 1$'dir. Demek ki eş hacim $19$'dur. $6x + 10y = 0$ için eş hacim $\sqrt{136}/2 = \sqrt{34}$'tür, bu da $(5, -3)$ taban vektörünün uzunluğudur.
2. $r = 1, 2, 3, 4$ için $\frac{2^r}{V_r} = 1$, $\frac4\pi$, $\frac6\pi$ ve $\frac{32}{\pi^2}$ olur. Demek ki $c(5) = \frac{32}{\pi^2} = 3.242\ldots$ olur ve bu değer $r = 4$'ten gelir.
3. Rank $M$'den küçükse bütün minörler $0$'dır, bu yüzden $D$ tanımlı değildir ve $\det(AA^{\mathsf T}) = 0$ olur. O zaman çekirdeğin boyutu $N - M$'den büyüktür. Önce bağımlı satırları çıkarmak gerekir.
:::

::: answer chk:dsie-index
1. $d = (1, 1)$ için iki terimin de ağırlığı $3$'tür, bu yüzden indeks $3$'tür. $d = (2, 1)$ için ağırlıklar $\frac22 + 1 = 2$ ve $3$'tür, bu yüzden indeks $2$'dir.
2. $(1, 2)$ noktasında polinom, $(2, 5)$ yerindeki tek bir terimiyle kendi Taylor açılımıdır, bu yüzden indeks $\frac24 + \frac5{10} = 1$'dir. $(1, 1)$ noktasında $(y - 2)^5$ çarpanının değeri $-1$'dir, bu yüzden $-(x - 1)^2$ terimi ortaya çıkar ve indeks $\frac24 = \frac12$'dir.
3. $\operatorname{ind}P < \operatorname{ind}Q$ olsun. $P$'nin ağırlığı $\operatorname{ind}P$ olan bir katsayısı sıfır değildir ve $Q$'nun aynı yerdeki katsayısı sıfırdır. Demek ki $P + Q$'nun, ağırlığı $\operatorname{ind}P$ olan sıfırdan farklı bir katsayısı vardır ve $\operatorname{ind}(P + Q) \leq \operatorname{ind}P$ olur. Öbür eşitsizliği Kural 1 verir.
:::

::: answer chk:dsie-polynomial
1. $k = \lfloor 2 \cdot \frac65 \cdot 10\rfloor = 24$. $2 \cdot 25 = 50$ bilinmeyen ve $4 \cdot 10 = 40$ denklem vardır. Üs $M/(N - M) = 40/10 = 4$'tür.
2. Bu, $P_0 = f^m$, $P_1 = 0$ ikilisidir. $y$'yi içermez, bu yüzden derecesi $nm$ olan tek değişkenli bir polinomdur ve Liouville'in üssüne geri döneriz. İspatta bu ikili Özellik 4 ile dışlanır, çünkü $P_0$ ve $P_1$ bağımlıdır.
3. $P_0 = g_0 + g_1x$ ve $P_1 = h_0 + h_1x$ ile $g_0 + (g_1 - h_0)\alpha - h_1\alpha^2 = 0$ olması gerekir. Demek ki $g_0 = h_1 = 0$ ve $g_1 = h_0$ olur ve bir çarpan farkıyla $P = x - y$'dir.
:::

::: answer chk:dsie-wronskian
1. $W = (x^4 + 4x)6x^2 - (4x^3 + 4)(2x^3 + 2) = -2x^6 + 8x^3 - 8 = -2(x^3 - 2)^2$.
2. Gauss lemmasında: $q_1x - p_1$ ancak $p_1$ ve $q_1$'in ortak çarpanı yoksa ilkeldir. Aksi hâlde $(q_1x - p_1)^t$'nin $\mathbb{Z}[x]$ içinde $W$'yi bölmesi gerekmez.
3. O zaman $\frac{3\log c}{\log q_1} \leq \frac1{10}$, dolayısıyla $j \leq 1 + 10 = 11$ olur.
:::

::: answer chk:dsie-thue
1. $\delta$, $c$ ve $Q_0$ sayıları yalnızca $\alpha$ ve $\varepsilon$'a bağlıdır. $m$ sayısı hem $q_1$'e hem $q_2$'ye bağlıdır.
2. O zaman $\varepsilon = 0$ olur ve $m$'nin katsayısı $\frac{n\delta}2 + (\tau - 1)\theta + \gamma > 0$'dır. Demek ki $E$ için üst sınır büyük $m$ için negatif değildir ve çelişki yoktur.
3. $\tau = 3.5$ ve $m_0 = \lfloor 14\rfloor + 1 = 15$.
:::

::: answer chk:dsie-ineffective
1. Deneme, $q < Q_0$ olan çözümleri bulur. $q \geq Q_0$ olan çözümler olabilir ve ispat onları yalnızca $q_1^{m_0}$ ile sınırlar; burada $q_1$ bilinmemektedir.
2. @lem:dsie-gap gereğince bir sonraki çözüm için $q' > \frac12 \cdot 1000^2 = 500000$ olur.
3. Evet. $c(\alpha)$ sayısı $n$, $H(f)$ ve $\lvert\alpha\rvert$'dan hesaplanır.
:::

::: answer chk:dsie-more
1. $\tau > \frac93 + 2 = 5$.
2. $V_2(t)$, dik kenarları $t$ olan bir üçgenin alanıdır, bu yüzden $V_2(t) = \frac{t^2}2$ olur. Aynı şekilde $V_3(t) = \frac{t^3}6$ olur, bu da küpün bir köşesinin hacmidir.
3. $\frac{400}{12m} < \frac13$, yani $m > 100$ olması gerekir. Demek ki $m \geq 101$ olur.
:::

## Alıştırmalar

::: solution exr:dsie-exponents-four
Liouville $4$, Thue $3$ verir. $\frac4{s+1} + s$ ifadesinin $s = 0, 1, 2, 3$ için değerleri $4$, $3$, $\frac{10}3$ ve $4$'tür, bu yüzden Siegel'in minimumu $3$'tür ve onu yalnızca $s = 1$ verir. Dyson'ın üssü $\sqrt8 = 2.828\ldots$, Roth'unki $2$'dir.
:::

::: solution exr:dsie-one-equation
$b_1 = (1, -2, 1)$ ve $b_2 = (3, 1, -2)$ vektörleri çözümdür. Skaler çarpımları $b_1 \cdot b_1 = 6$, $b_2 \cdot b_2 = 14$ ve $b_1 \cdot b_2 = -1$'dir, bu yüzden $\det(B^{\mathsf T}B) = 84 - 1 = 83$ olur. Öbür yandan $(3, 5, 7)$ satırı için $\det(AA^{\mathsf T}) = 9 + 25 + 49 = 83$ ve $D = 1$'dir. Demek ki @eq:dsie-covolume bize $\operatorname{covol}(\Lambda)^2 = 83$ verir. $b_1, b_2$'nin gerdiği kafes $\Lambda$'nın içindedir ve eş hacmi aynıdır, bu yüzden $\Lambda$ içindeki indeksi $1$'dir ve $b_1, b_2$ bir tabandır.
:::

::: solution exr:dsie-index-two-terms
Polinom, $(0, 0)$ noktasında kendi Taylor açılımıdır. $x^2y$ teriminin ağırlığı $\frac22 + \frac14 = \frac54$, $xy^3$ teriminin ağırlığı $\frac12 + \frac34 = \frac54$'tir. Demek ki indeks $\frac54$'tir ve iki terim de ona ulaşır.
:::

::: solution exr:dsie-liouville-constant
Burada $n = 3$ ve $f = x^3 - 2$'dir, bu yüzden $H(f) = 2$ ve
$$ c(\sqrt[3]{2}) = \frac1{9 \cdot 2 \cdot (1 + \sqrt[3]{2})^2} = \frac1{91.93\ldots} = 0.010878\ldots $$
$\frac11$ için $1^3 \cdot 0.259921 = 0.2599$, $\frac54$ için $64 \cdot 0.0099210 = 0.6349$ buluruz. Her ikisi de $c(\sqrt[3]{2})$'den çok daha büyüktür. Liouville'in ispatındaki sabit gerçek değerden çok uzaktır.
:::

::: solution exr:dsie-cross-product
$w = (a, b, c)/g$ olsun. Bu, ortak böleni olmayan bir tam sayı vektörüdür ve $\Lambda$, $w \cdot x = 0$ olan $x \in \mathbb{Z}^3$ vektörlerinin kümesidir. $w$'nin elemanlarının en büyük ortak böleni $1$ olduğu için $x \mapsto w \cdot x$ dönüşümü $\mathbb{Z}^3$'ü $\mathbb{Z}$ üzerine örten biçimde götürür ve çekirdeği $\Lambda$'dır. Demek ki $\mathbb{Z}^3/\Lambda \cong \mathbb{Z}$ serbesttir ve $\Lambda$'nın rankı $2$'dir.

$u, v$, $\Lambda$'nın bir tabanı olsun. $\mathbb{Z}^3/\Lambda$, rankı $1$ olan serbest bir grup olduğu için, öyle bir $z \in \mathbb{Z}^3$ vardır ki $u, v, z$, $\mathbb{Z}^3$'ün bir tabanıdır. Demek ki $\det(u, v, z) = \pm1$ olur. $u \times v$ vektörü $u$ ve $v$'ye ortogonaldir, bu yüzden bir $\lambda w$ katıdır. Elemanları tam sayıdır ve $w$'nin ortak böleni yoktur, bu yüzden $\lambda \in \mathbb{Z}$ olur. O zaman
$$ \pm1 = \det(u, v, z) = (u \times v) \cdot z = \lambda\,(w \cdot z) . $$
Demek ki $\lambda = \pm1$ olur. $\Lambda$'nın eş hacmi, $u$ ve $v$'nin paralelkenarının alanıdır, bu da $\lvert u \times v\rvert = \lvert w\rvert = \sqrt{a^2 + b^2 + c^2}/g$ olur.

Bu, @prop:dsie-kernel-lattice ile uyuşur: $(a\ b\ c)$'nin minörleri $a$, $b$ ve $c$'dir, bu yüzden $D = g$ olur.
:::

::: solution exr:dsie-index-power
@prop:dsie-index-rules içindeki Kural 2 ve $r$ üzerinde tümevarım $\operatorname{ind}(P^r) = r\operatorname{ind}P$ verir. $x^3 - y^2$ polinomu $(0, 0)$ noktasında kendi açılımıdır. $d = (3, 2)$ için iki terimin de ağırlığı $1$'dir, bu yüzden indeksi $1$'dir ve beşinci kuvvetin indeksi $5$'tir. $d = (1, 1)$ için ağırlıklar $3$ ve $2$'dir, bu yüzden indeks $2$'dir ve kuvvet için $10$'dur.
:::

::: solution exr:dsie-index-derivative
$X = x - \alpha$ ve $Y = y - \alpha$ yazalım. $P(x, \alpha) = (x - \alpha)^2(2x + \alpha)$ ve $2x + \alpha = 2X + 3\alpha$ olduğu için @eq:dsie-split şunu verir:
$$ P = 3\alpha X^2 + 2X^3 - Y(3\alpha^2 + 6\alpha X + 3X^2) . $$
$d = (2, 1)$ ile $X^2$, $X^3$, $Y$, $XY$ ve $X^2Y$'nin ağırlıkları $1$, $\frac32$, $1$, $\frac32$ ve $2$'dir. Demek ki $\operatorname{ind}P = 1$ olur. Sonra $\partial_{10}P = 6x^2 - 6xy = 6x(x - y)$ ve
$$ 6x(x - y) = (6\alpha + 6X)(X - Y) = 6\alpha X - 6\alpha Y + 6X^2 - 6XY . $$
$6\alpha X$ teriminin ağırlığı $\frac12$'dir, bu yüzden $\operatorname{ind}\partial_{10}P = \frac12$ olur. Kural 3, $\operatorname{ind}\partial_{10}P \geq 1 - \frac12 = \frac12$ verir, demek ki burada eşitlik vardır.
:::

::: solution exr:dsie-degree-five
Burada $n = 5$ ve $k = \lfloor\frac52 \cdot \frac65 \cdot 10\rfloor = 30$'dur. $2 \cdot 31 = 62$ bilinmeyen ve $5 \cdot 10 = 50$ denklem vardır. Siegel lemmasındaki üs $50/12 = \frac{25}6$'tir.
:::

::: solution exr:dsie-determinant-family
$P_0 = 2t(x^3 + 1) + 6sx$ ve $P_1 = 3tx^2 + s(x^3 + 4)$ ile $P_0' = 6tx^2 + 6s$ ve $P_1' = 6tx + 3sx^2$ olur. $P_0P_1' - P_0'P_1$ ifadesini açın. Derecesi $5$ olan terimler birbirini götürür ve
$$ W = -6t^2x^4 + 12s^2x^3 + 12t^2x - 24s^2 = -6(x^3 - 2)(t^2x - 2s^2) . $$
$s = 0$ ve $t = 1$ için bu, @ex:dsie-determinant içindeki $W$'dir.

$y$'yi sabit tutalım ve $R(x) = P(x, y)$ olsun. $R$ ve $R'$, $x_0$'da sıfır olursa, @lem:dsie-nonvanishing ispatındaki gibi $W(x_0) = R(x_0)P_1'(x_0) - R'(x_0)P_1(x_0) = 0$ olur. $x^3 - 2$ çarpanının rasyonel sıfırı yoktur. Demek ki $t = 0$, $s \neq 0$ için böyle bir kesir yoktur ve $t \neq 0$ için biricik aday $x_0 = 2s^2/t^2$'dir. $u = (s/t)^3$ ile $P_1(x_0) = 4s(2u + 1)(u + 1)$ buluruz ve $s/t$ rasyonel olduğu için $2u + 1 \neq 0$'dır. $s = 0$ ya da $s = -t$ ise $P_1(x_0) = 0$ olur ve $P_0(x_0)$, $2t$ ya da $6t$'dir. Demek ki her $y$ için $R(x_0) \neq 0$ olur ve cevap yine “hiçbiri”dir. Diğer bütün durumlarda $P_1(x_0) \neq 0$'dır. $y = P_0(x_0)/P_1(x_0)$ alalım. O zaman $R(x_0) = 0$ ve $R'(x_0) = -W(x_0)/P_1(x_0) = 0$ olur, dolayısıyla her ikisi de $(x_0, y)$ noktasında sıfır olur.
:::

::: solution exr:dsie-gap-five-halves
@lem:dsie-gap, $\tau = \frac52$ ile $q' > \frac12q^{3/2}$ verir. Aynı $q$'ya sahip iki çözüm için $q > \frac12q^{3/2}$, yani $q < 4$ olurdu. Demek ki $4$'ün üstünde paydalar farklıdır.

$u = \log q - 2\log 2$ koyalım. O zaman
$$ \log q' - 2\log 2 > \tfrac32\log q - 3\log 2 = \tfrac32 u , $$
dolayısıyla $u' > \frac32u$ olur. Paydalar $10 \leq q_1 < \dots < q_r \leq 10^6$ olsun. O zaman $u_1 \geq \log 2.5$ ve $u_r \leq \log 250000$ olur, dolayısıyla
$$ \Bigl(\frac32\Bigr)^{r-1} < \frac{\log 250000}{\log 2.5} = 13.56\ldots $$
Bu, $r - 1 \leq 6$ verir. En çok $7$ çözümün paydası $10$ ile $10^6$ arasındadır.
:::

::: solution exr:dsie-cubic
$y = 0$ ise $x^3 = m$ olur ve en çok bir $x$ vardır. $(x, y)$, $m$ için bir çözümse $(-x, -y)$, $-m$ için bir çözümdür. Demek ki her $m$ için, $y > 0$ olan sonlu sayıda çözüm bulunduğunu göstermek yeter.

$y > 0$ ve $\alpha = \sqrt[3]{2}$ olsun. @eq:dsie-near-asymptote gereğince $\lvert\alpha - x/y\rvert < \lvert m\rvert/y^3$ olur. $g$, $x$ ile $y$'nin en büyük ortak böleni ve $p = x/g$, $q = y/g$ olsun. $\tau = \frac{11}4 = \frac32 + 1 + \frac14$ alalım. $y \geq \lvert m\rvert^4$ ise $\lvert m\rvert \leq y^{1/4}$ ve
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac{\lvert m\rvert}{y^3} \leq \frac1{y^{11/4}} \leq \frac1{q^{11/4}} . $$
$\varepsilon = \frac14$ ile @thm:dsie-thue gereğince böyle sonlu sayıda $p/q$ kesri vardır. Bunların her biri için $g^3(p^3 - 2q^3) = m$ olur ve $\alpha$ irrasyonel olduğu için $p^3 - 2q^3 \neq 0$'dır. Demek ki $g^3$, $m$'yi böler ve sonlu sayıda $g$ vardır. $0 < y < \lvert m\rvert^4$ olan çözümler de sonlu sayıdadır, çünkü $x^3 = m + 2y^3$ eşitliği $x$'i belirler.
:::

::: solution exr:dsie-degree-two
$n = 2$ için üs $\tau = 2 + \varepsilon > n$'dir. Liouville'in sınırı $c(\alpha)q^{-2} \leq \lvert\alpha - p/q\rvert < q^{-2-\varepsilon}$ verir, dolayısıyla $q^\varepsilon < 1/c(\alpha)$ olur ve sonlu sayıda çözüm vardır.

$\alpha = a/b$ rasyonel, en sade biçimde ve $b \geq 1$ olsun. İspat, @prop:dsie-thue-polynomial içindeki Özellik 4'te başarısız olur. $P_0 = a$, $P_1 = b$ ikilisi $P_0 - \alpha P_1 = 0$ verir, bu yüzden $u - v\alpha$, $0$ olabilir ve o zaman $W = 0$ olur. Rasyonel sayıların daha iyi bir sınırı vardır: $p/q \neq a/b$ için $aq - bp$ tam sayısı sıfır değildir, bu yüzden $\lvert\alpha - p/q\rvert \geq 1/(bq)$ olur. O zaman @eq:dsie-tau eşitsizliğinin $p/q \neq \alpha$ olan bir çözümü için $q^{\tau - 1} < b$ olur. Demek ki her $\tau > 1$ sonlu sayıda çözüm verir. $\tau \leq 1$ ve tam sayı olmayan $\alpha$ için sonsuz sayıda çözüm vardır: $q$'yu asal ve büyük, $p$'yi $q\alpha$'nın tam kısmı alın; $\lvert\alpha - p/q\rvert < 1/q \leq q^{-\tau}$ olur. Bir $\alpha$ tam sayısı ve $\tau < 1$ için $p = q\alpha + 1$ alın; $q \geq 2$ için $\lvert\alpha - p/q\rvert = 1/q < q^{-\tau}$ olur. Bir $\alpha$ tam sayısı ve $\tau = 1$ için biricik çözüm $\alpha$'dır.
:::

::: solution exr:dsie-quadratic
$p/q \leq 0$ ya da $p/q \geq \sqrt2 + 1$ ise $\lvert\sqrt2 - p/q\rvert \geq 1$ olur ve sınır geçerlidir. Aksi hâlde $0 < p/q < \sqrt2 + 1$ olur. $p^2 - 2q^2$ tam sayısı sıfır değildir, bu yüzden
$$ \left\lvert\sqrt2 - \frac pq\right\rvert = \frac{\lvert p^2 - 2q^2\rvert}{q^2(\sqrt2 + p/q)} \geq \frac1{q^2(\sqrt2 + p/q)} > \frac1{(2\sqrt2 + 1)q^2} . $$
Sabit $1/(2\sqrt2 + 1) = 0.2612\ldots$ olur ve @eq:dsie-liouville bize $c(\sqrt2) = 1/(8(1 + \sqrt2)) = 0.0517\ldots$ verir. Demek ki buradaki sınır beş kat daha iyidir. $2$ üssü düşürülemez: @prop:cfr-dirichlet gereğince $\lvert\sqrt2 - p/q\rvert < q^{-2}$ olan sonsuz sayıda $p/q$ vardır ve $\tau < 2$ ile her $c > 0$ için, büyük $q$ için $q^{-2} < cq^{-\tau}$ olur.
:::

::: solution exr:dsie-siegel-thue
$0 \leq s \leq n - 1$ için $g(s) = \frac n{s+1} + s$ olsun. Thue'nun üssü $g(1)$'dir. Kısa bir hesap şunu verir:
$$ g(s) - g(1) = (s - 1)\Bigl(1 - \frac n{2(s + 1)}\Bigr) . $$
$s = 0$ için bu, $\frac n2 - 1 > 0$'dır. $s \geq 2$ için birinci çarpan pozitiftir ve $s + 1 \geq 3$ olduğu için ikincisi en az $1 - \frac n6$'dır. Demek ki $3 \leq n \leq 6$ için bütün farklar en az $0$'dır ve minimum $g(1)$'dir. $n \geq 7$ için $s = 2$ değerine izin vardır ve $g(2) - g(1) = 1 - \frac n6 < 0$ olur. Demek ki Siegel'in üssü daha küçüktür.
:::

::: solution exr:dsie-quadratic-siegel
$\sigma_1, \sigma_2$, $K$'nin iki gerçek gömmesi olsun; dolayısıyla $\operatorname{house}(x) = \max(\lvert\sigma_1x\rvert, \lvert\sigma_2x\rvert)$ olur.

*Kafes.* $\omega_1, \omega_2$, $\mathcal{O}_K$'nin $\mathbb{Z}$ üzerinde bir tabanı olsun. $x \mapsto (\sigma_1x, \sigma_2x)$ dönüşümü $\mathcal{O}_K$'yi $\mathbb{R}^2$ içinde, taban matrisi $(\sigma_i\omega_j)$ olan bir kafese götürür. Determinantının karesi $d_K$'dir, bu yüzden eş hacim $d_K^{1/2}$'dir. Dolayısıyla $\mathcal{O}_K^N$, $\mathbb{R}^{2N}$ içinde eş hacmi $d_K^{N/2}$ olan bir $L$ kafesidir.

*Bir kutuda birçok nokta.* $X > 0$ ve $B = [0, X)^{2N}$ olsun. $F$, $L$'nin bir temel bölgesi olsun. $\mathbb{R}^{2N}$'nin her noktası, $\lambda \in L$ olmak üzere tek bir $F + \lambda$ kümesinde bulunur. Dolayısıyla
$$ \int_F\#\bigl(L \cap (B + t)\bigr)\,dt = \operatorname{vol}(B) = X^{2N} . $$
Demek ki $\#(L \cap (B + t)) \geq X^{2N}/d_K^{N/2}$ olan bir $t$ vardır. Bu kümenin iki $x, x'$ noktası için, bütün $j$'ler için $\operatorname{house}(x_j - x_j') < X$ olur.

*Az değer.* $L_i(x) = \sum_ja_{ij}x_j$ olsun. $B + t$ içindeki $x$ için $\sigma_kL_i(x) = \sum_j\sigma_k(a_{ij})\sigma_k(x_j)$ sayısı, uzunluğu en çok $NAX$ olan bir aralıkta bulunur. $X \geq 1/(NA)$ olsun. Böyle her aralığı, uzunluğu en çok $1$ olan $\lceil NAX\rceil \leq 2NAX$ yarı açık parçaya bölün. O zaman $2M$ tane $\sigma_kL_i(x)$ sayısı en çok $(2NAX)^{2M}$ hücreye düşer.

*Çözüm.* $X > X_0 = d_K^{N/(4(N-M))}(2NA)^{M/(N-M)}$ olsun. O zaman $X \geq 1/(NA)$ ve $X^{2N}/d_K^{N/2} > (2NAX)^{2M}$ olur. Demek ki iki farklı $x, x'$ noktası aynı hücrede bulunur. $z = x - x'$ olsun. O zaman $k = 1, 2$ için $\lvert\sigma_kL_i(z)\rvert < 1$ olur. $\sigma_1L_i(z)\,\sigma_2L_i(z)$ normu, mutlak değeri $1$'den küçük bir tam sayıdır, bu yüzden $0$'dır ve $L_i(z) = 0$ olur. Demek ki $z \neq 0$, $\operatorname{house}(z_j) < X$ olan bir çözümdür.

*Limit.* Bütün $\operatorname{house}(z_j) \leq X_0 + 1$ olan sıfırdan farklı çözümler, $L$'nin sonlu sayıda noktasıdır. $X_0 < X \leq X_0 + 1$ olan her $X$, bunlardan $\operatorname{house}(z_j) < X$ olan birini verir. Bunlardan biri $X_0$'a istenildiği kadar yakın $X$ için ortaya çıkar, bu yüzden onun için $\operatorname{house}(z_j) \leq X_0$ olur.
:::

::: solution exr:dsie-loglog
$q_0 = \max(2, 2^{2/(\tau - 2)})$ olsun. $q < q_0$ olan bir çözüm için $p$ sayısı, uzunluğu $2q^{1-\tau} \leq 2$ olan bir açık aralıkta bulunur. Demek ki her $q$ için en çok iki, toplamda en çok $2q_0$ çözüm vardır.

Şimdi $q \geq q_0$ olan çözümleri alalım. Aynı $q$'ya sahip iki tanesi için @lem:dsie-gap gereğince $q^{\tau - 2} < 2$, dolayısıyla $q < q_0$ olurdu. Bu yüzden paydaları $q_1 < q_2 < \dots$ farklıdır. $q \geq q_0$ için $q^{\tau/2 - 1} \geq 2$ olur, dolayısıyla
$$ q_{i+1} > \tfrac12q_i^{\tau-1} \geq q_i^{\tau/2} . $$
Demek ki $\log q_i \geq (\frac\tau2)^{i-1}\log q_1 \geq (\frac\tau2)^{i-1}\log 2$ olur. $q_r \leq N$ ise $(\frac\tau2)^{r-1} \leq \log_2N$ ve
$$ r \leq 1 + \frac{\log\log_2N}{\log(\tau/2)} . $$
Son olarak $\log\log_2N = \log\log N - \log\log 2 \leq \log\log N + 0.37$ ve $N \geq 4$ için $\log\log N > 0$ olur. Demek ki $c_2 = 1/\log(\tau/2)$ ve $c_1 = 2q_0 + 1 + 0.37c_2$ alabiliriz.
:::

::: hint exr:dsie-siegel-exponent
$(s + 1)(k + 1)$ bilinmeyen ve $nm$ denklem sayın. Değerin paydası $q_1^{k-j}q_2^s$'dir. @prop:dsie-two-solutions içindeki gibi $q_1^m \leq q_2 < q_1^{m+1}$ alın.
:::

::: solution exr:dsie-siegel-exponent
$0 < \varepsilon \leq 1$ ile $\tau = \frac n{s+1} + s + \varepsilon$ olsun ve @sec:dsie-thue kısmını izleyelim.

*Polinom.* $P_0, \dots, P_s$'nin derecesi en çok $k$ olsun. $j < m$ için $\partial_{j0}P(\alpha, \alpha) = 0$ koşulu, @sec:dsie-polynomial kısmındaki gibi, $(s + 1)(k + 1)$ bilinmeyenli $nm$ doğrusal denklem verir. $\alpha^{i-j+h}$ kuvvetlerinin üsleri en çok $k + s$'dir, bu yüzden @lem:dsie-powers, $a_n^{k+s}$ ile çarpmadan sonra katsayıları $C_1^{k+s}$ ile sınırlar. $k$'yi $(s + 1)(k + 1) > (1 + \delta)nm$ olacak şekilde en küçük seçin. O zaman $N - M > \delta nm$ olur ve @lem:dgsc-siegel en çok $c^m$ olan katsayılar verir; burada $c$ yalnızca $\alpha$, $s$ ve $\delta$'ya bağlıdır. Ayrıca $k \leq (1 + \delta)\frac{nm}{s+1}$ olur.

*Üst sınır.* $y$'ye göre $\alpha$'da açın: $P(x, y) = P(x, \alpha) + \sum_{h \geq 1}\partial_{0h}P(x, \alpha)(y - \alpha)^h$. Birinci parçanın $\alpha$'da mertebesi $m$ olan bir sıfırı vardır. @lem:dsie-upper ispatı, şunu sağlayan bir $C$ sabiti verir:
$$ \lvert\partial_{j0}P(x, y)\rvert \leq C^m\bigl(\lvert x - \alpha\rvert^{m-j} + \lvert y - \alpha\rvert\bigr) \qquad (\lvert x - \alpha\rvert, \lvert y - \alpha\rvert \leq 1) . $$

*Alt sınır.* $\partial_{j0}P$ polinomunun derecesi $x$'e göre en çok $k - j$, $y$'ye göre en çok $s$'dir. Demek ki $(p_1/q_1, p_2/q_2)$ noktasındaki sıfırdan farklı bir $u$ değeri için $\lvert u\rvert \geq q_1^{-(k-j)}q_2^{-s}$ olur.

*Seçimler.* $q_1$'i büyük, $q_2 \geq q_1^{m_0}$ ve $q_1^m \leq q_2 < q_1^{m+1}$ alın; $j \leq s + \theta m$ de varsayımdaki mertebe olsun. $\gamma = \log(2C)/\log q_1$ koyun. @prop:dsie-two-solutions içindeki gibi
$$ 1 \leq q_1^{k-j}q_2^s\lvert u\rvert < q_1^E, \qquad E = k - j + s(m + 1) + \gamma m - \tau(m - j) . $$
$k \leq (1 + \delta)\frac{nm}{s+1}$ ve $j \leq s + \theta m$ ile şunu buluruz:
$$ E \leq \Bigl(\frac{\delta n}{s+1} - \varepsilon + (\tau - 1)\theta + \gamma\Bigr)m + \tau s + s . $$
$\delta$'yı $\frac{\delta n}{s+1} \leq \frac\varepsilon4$ olacak şekilde, sonra $q_1$'i $(\tau - 1)\theta + \gamma \leq \frac\varepsilon4$ ve $s + \theta m \leq m$ olacak kadar büyük, sonra da $m_0 > 2(\tau + 1)s/\varepsilon$ seçin. O zaman $E < 0$ olur, bu bir çelişkidir. Demek ki bir büyük çözüm bütün diğerlerini sınırlar ve @thm:dsie-thue ispatı sonlu sayıda çözüm verir.
:::

::: solution exr:dsie-lean
$c \neq 0$ olan bir tek terimlinin desteği $\{s\}$ kümesidir ve tek elemanlı bir küme üzerindeki infimum, oradaki değerdir.

```lean
import Mathlib.Algebra.MvPolynomial.Basic
import Mathlib.Order.WithBot

open MvPolynomial

noncomputable def ind (d₁ d₂ : ℚ) (P : MvPolynomial (Fin 2) ℚ) : WithTop ℚ :=
  P.support.inf fun s => ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ)

example (d₁ d₂ c : ℚ) (hc : c ≠ 0) (s : Fin 2 →₀ ℕ) :
    ind d₁ d₂ (monomial s c) = ((s 0 / d₁ + s 1 / d₂ : ℚ) : WithTop ℚ) := by
  simp [ind, support_monomial, hc]
```

Aynı tanım, @def:dsie-index içindeki gibi, `simp [ind]` ile $\operatorname{ind}0 = \top$ verir.
:::

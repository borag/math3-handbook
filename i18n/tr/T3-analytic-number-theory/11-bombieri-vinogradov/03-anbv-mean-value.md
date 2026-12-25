---
title: "Ortalama değer"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/03-anbv-mean-value.md
source_hash: "100d7335"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kondüktörü büyük olan tek bir karakter için $\psi(y, \chi)$'yi iyi sınırlayamıyoruz. Bütün ilkel karakterler üzerinden ortalama ise başka bir konudur.

## Ne bekliyoruz?

$x = 10^6$ olsun. Aşağıdaki tablo, $1 < r \le Q$ için $r$ modülündeki ilkel karakterler üzerinden $\frac{r}{\varphi(r)} |\psi(x, \chi)|$ sayılarını toplar. İkinci sütun yalnızca $\frac{r}{\varphi(r)}$ ağırlıklarını toplar, dolayısıyla oran, $|\psi(x, \chi)|$'nin bir ortalama değeridir.

| $Q$ | Ağırlıkların toplamı | $\lvert \psi(x, \chi) \rvert$'li toplam | Oran |
| --- | --- | --- | --- |
| 10 | 23.08 | 10 078 | 437 |
| 30 | 217.24 | 170 347 | 784 |
| 100 | 2389.24 | 2 752 864 | 1152 |
| 1000 | 239 744.60 | 430 173 017 | 1794 |

Ortalama, $\sqrt x = 1000$'in yakınında kalır ve yavaş büyür; her $|\psi(x, \chi)|$ için aşikâr sınır ise yaklaşık $10^6$'dır. Demek ki toplam için yaklaşık $\sqrt x \, Q^2$ bekleriz. Teorem bu terimi ve yöntemden gelen iki terimi daha içerir.

::: theorem thm:anbv-vaughan-mean (Asallar üzerinden toplamların ortalama değeri)
Öyle bir mutlak sabit vardır ki bütün $x \ge 2$ gerçek sayıları ve bütün $Q \ge 1$ tam sayıları için şu geçerlidir:
$$ \sum_{r \le Q} \frac{r}{\varphi(r)} {\sum_{\chi \bmod r}}^{\!\!*} \, \max_{y \le x} |\psi(y, \chi)| = O\Big( \big( x + x^{5/6} Q + x^{1/2} Q^2 \big) \log^4 x \Big) . $$ {#eq:anbv-vaughan-mean}
Sabit hesaplanabilir.
:::

@fig:anbv-mean-terms bu üç terimi karşılaştırıyor. En büyük terim $Q = x^{1/6}$'da ve $Q = x^{1/3}$'te değişir.

::: figure fig:anbv-mean-terms {fig=t3-anbv-mean-terms width=0.85}
Teoremin üç teriminin, $x = 10^6$ için ve $\log^4 x$ çarpanı olmadan, $Q$'ya göre grafiği; iki eksen de logaritmiktir. Düz: $x$. Kesikli: $x^{5/6} Q$. Noktalı: $x^{1/2} Q^2$. Noktalar, yukarıdaki tablonun toplamlarıdır; bunlara $r = 1$ için $\psi(x)$ terimi eklenmiştir.
:::

İspat @thm:anex-vinogradov ispatının desenini izler. Orada tek bir $e(n\alpha)$ toplamsal karakteri vardı ve kazancı $\frac aq$'nun $q$ paydası veriyordu. Burada kazanç karakterlerin sayısından gelir.

::: proof
$S(x, Q)$ sol taraf ve $L = \log 4x$ olsun; öyleyse $L = O(\log x)$'tir. Aşağıdaki bütün sabitler mutlaktır. $1 \le t \le 2x$ için üç sınır kullanırız:
$$ \sum_{n \le t} \Lambda(n) \le 4t , \qquad \sum_{n \le t} \Lambda(n)^2 \le 4tL , \qquad \sum_{k \le t} \tau(k)^2 \le t (1 + \log t)^3 \le 8 t L^3 . $$ {#eq:anbv-three-bounds}
Birincisi @thm:cheb-bounds teoremidir; $\Lambda(n) \le L$ olduğundan ikincisi ondan çıkar. Üçüncüsü için $\tau_4(k)$, $k$'yi dört çarpanın sıralı bir çarpımı olarak yazmanın yollarının sayısı olsun. O zaman asal kuvvetlerinde, dolayısıyla her yerde, $\tau^2 \le \tau_4$'tür ve $\sum_{k \le t} \tau_4(k) \le \sum_{a, b, c \le t} \frac{t}{abc}$'dir.

*Adım 1: büyük $Q$.* $Q > \sqrt x$ olsun. @thm:anls-bilinear içinde $M = 1$, $a_1 = 1$, $N = \lfloor x \rfloor$ ve $b_n = \Lambda(n)$ alırız. O zaman $A = 1$ ve $B^2 \le 4xL$'dir, dolayısıyla $S(x, Q) = O\big( \sqrt{1 + Q^2} \, \sqrt{x + Q^2} \, \sqrt{xL} \, L \big) = O\big( x^{1/2} Q^2 L^{3/2} \big)$'dir. Bundan sonra $Q \le \sqrt x$ olsun. $r = 1$'li terim $\max_{y \le x} \psi(y) \le 4x$'tir ve $1 < r \le Q$ alırız.

*Adım 2: dört toplam.* $U$, $1 \le U \le \sqrt x$ olan bir tam sayı olsun. Onu Adım 7'de seçeriz. $V = U$ ile alınan @thm:anex-vaughan, $\chi(n)$ ile çarpılıp $n \le y$ üzerinden toplanınca, $\psi(y, \chi) = T_1 + T_2 - T_3 + T_4$ verir; burada
$$ \begin{aligned} T_1 &= \sum_{n \le \min(U, y)} \Lambda(n) \chi(n) , & T_2 &= \sum_{d \le U} \mu(d) \chi(d) \sum_{m \le y/d} \chi(m) \log m , \\ T_3 &= \sum_{k \le U^2} c_k \, \chi(k) \sum_{h \le y/k} \chi(h) , & T_4 &= \sum_{\substack{mk \le y \\ m > U, \, k > U}} \Lambda(m) b_k \, \chi(mk) . \end{aligned} $$ {#eq:anbv-four-sums}
Burada $c_k = \sum \Lambda(m) \mu(d)$ toplamı $md = k$, $m \le U$ ve $d \le U$ olan ikililer üzerinden, $b_k = \sum \mu(d)$ toplamı ise $d > U$ olan $d \mid k$'ler üzerinden alınır. Demek ki $|c_k| \le \sum_{m \mid k} \Lambda(m) = \log k$ ve $|b_k| \le \tau(k)$'dir.

$r$ modülündeki bir ilkel karakterin ağırlığı $\frac{r}{\varphi(r)}$'dir ve bunlardan en çok $\varphi(r)$ tane vardır. Demek ki bütün karakterlerin ağırlıklarının toplamı en çok $\sum_{r \le Q} r \le Q^2$'dir.

*Adım 3: kısa toplam.* $|T_1| \le 4U$'dur ve bu terimlerin hepsi birlikte en çok $4UQ^2$'dir.

*Adım 4: logaritmalı birinci toplam.* $r > 1$ modülündeki ilkel $\chi$ için $\chi(m)$'nin $m \le t$ üzerinden toplamı mutlak değerce en çok $\sqrt r \log r$'dir (@thm:anch-polya-vinogradov). Artan $\log m$ çarpanıyla kısmi toplama en çok $2 \log x$ çarpanına mal olur, dolayısıyla $|T_2| \le 2 U \sqrt r \, \log r \, \log x$'tir. Bu terimlerin hepsi birlikte en çok $2 U Q^{5/2} L^2$'dir.

*Adım 5: $c_k$'li toplam.* $k \le U$ için yine Pólya-Vinogradov sınırını kullanırız. Bu $k$'ler her $\chi$ için en çok $U L \sqrt r \log r$, toplamda $U Q^{5/2} L^2$ verir. Bunu bütün $k \le U^2$ için yapsaydık kaybederdik. Bu yüzden $U < k \le U^2$ aralığını, $K = 2^i U < U^2$ olmak üzere $K < k \le 2K$ bloklarına ayırırız. Bir blok, $k \le 2K$, $h \le \frac xK$ ve $kh \le y$ koşullu çift doğrusal bir toplamdır. $c_k$ ve 1 katsayılarının kareler toplamları $A^2 \le 2K L^2$ ve $B^2 \le \frac xK$'dir. @thm:anls-bilinear gereğince bloğun, bütün karakterler üzerinden, maliyeti şudur:
$$ O\Big( \sqrt{K + Q^2} \, \sqrt{\frac xK + Q^2} \, \sqrt x \, L \cdot L \Big) = O\Big( \sqrt x \, L^2 \Big( \sqrt x + Q \sqrt K + Q \sqrt{\frac xK} + Q^2 \Big) \Big) . $$
Burada $\sqrt{u + v} \le \sqrt u + \sqrt v$ eşitsizliğini kullandık. $O(L)$ blok vardır. $\sqrt K$ ve $\frac{1}{\sqrt K}$ kuvvetleri geometrik seriler oluşturur ve bunların toplamları $O(U)$ ve $O(U^{-1/2})$'dir. Demek ki $T_3$'ün toplam maliyeti şudur:
$$ O\big( U Q^{5/2} L^2 + x L^3 + x^{1/2} Q U L^2 + x Q U^{-1/2} L^2 + x^{1/2} Q^2 L^3 \big) . $$

*Adım 6: iki bilinmeyen çarpanlı toplam.* $T_4$'te $U < m < \frac xU$'dur. $M = 2^i U < \frac xU$ olmak üzere $M < m \le 2M$ bloklarına ayırırız. Bir blokta $k \le \frac xM$'dir. @eq:anbv-three-bounds gereğince $A^2 \le \sum_{m \le 2M} \Lambda(m)^2 = O(ML)$ ve $B^2 \le \sum_{k \le x/M} \tau(k)^2 = O\big( \frac xM L^3 \big)$'tür. Demek ki $AB = O(\sqrt x \, L^2)$'dir ve @thm:anls-bilinear gereğince bir bloğun maliyeti $O\big( \sqrt x \, L^3 \big( \sqrt x + Q \sqrt M + Q \sqrt{x/M} + Q^2 \big) \big)$'dir. Şimdi $\sqrt M$ ve $\sqrt{x/M}$'nin ikisi de en çok $\sqrt{x/U}$'dur ve yine geometrik seriler oluştururlar. $T_4$'ün toplam maliyeti şudur:
$$ O\big( x L^4 + x Q U^{-1/2} L^3 + x^{1/2} Q^2 L^4 \big) . $$
4 üssünün kaynağı buradadır: $AB$'den bir $L^2$ çarpanı, büyük elekteki maksimumdan bir $L$ ve blokların sayısından bir $L$.

*Adım 7: $U$'nun seçimi.* Adımlar birlikte şunu verir:
$$ S(x, Q) = O\Big( \big( x + x^{1/2} Q^2 + U Q^{5/2} + x^{1/2} Q U + x Q U^{-1/2} \big) L^4 \Big) . $$ {#eq:anbv-before-choice}

$Q \le x^{1/3}$ için $U = \lfloor x^{1/3} \rfloor$ olsun. O zaman $x^{1/2} Q U \le x^{5/6} Q$'dur ve $U \ge \frac12 x^{1/3}$ olduğundan $x Q U^{-1/2} \le \sqrt2 \, x^{5/6} Q$'dur. Ayrıca $U Q^{5/2} \le x^{1/3} Q^{3/2} \cdot Q \le x^{5/6} Q$'dur.

$x^{1/3} < Q \le x^{1/2}$ için $U = \lfloor x^{2/3} Q^{-1} \rfloor$ olsun. Şimdi $x^{1/6} \le x^{2/3} Q^{-1} < x^{1/3}$'tür, dolayısıyla $U \ge 1$'dir. $x^{1/2} Q^2 > x^{7/6}$ ile karşılaştırırız. Önce, $x^{1/2} Q U \le x^{7/6}$'dır. Sonra, $x Q U^{-1/2} \le \sqrt2 \, x^{2/3} Q^{3/2}$'dir ve $Q > x^{1/3}$ olduğundan bu, $\sqrt2 \, x^{1/2} Q^2$'den küçüktür. Son terim $U Q^{5/2} \le x^{2/3} Q^{3/2}$'dir ve o da $x^{1/2} Q^2$'den küçüktür.

İki durumda da her terim, teoremin üç teriminden birinin en çok sabit bir katıdır.
:::

$x^{5/6} Q$ terimi iki maliyetin dengesidir. Daha büyük bir $U$, $T_4$'ü ucuzlatır, ama $T_3$'ü pahalılaştırır: $U = x^{1/3}$ için $x^{1/2} Q U = x Q U^{-1/2}$'dir.

## Sayılarla dört parça

$x = 10^6$ için tablo, $1 < r \le Q$ üzerinden $\sum \frac{r}{\varphi(r)} \sum^* |T_j(x)|$ toplamını gösteriyor. $U = V = 100$ aldık; $Q = 1000$ için ise, Adım 7'deki gibi, $U = V = 10$ aldık.

| $Q$ | $T_1$ | $T_2$ | $T_3$ | $T_4$ | $\lvert \psi(x, \chi) \rvert$'li toplam |
| --- | --- | --- | --- | --- | --- |
| 10 | 117 | 849 | 1452 | 9914 | 10 078 |
| 30 | 1715 | 12 794 | 31 551 | 177 022 | 170 347 |
| 100 | 28 810 | 251 798 | 690 145 | 2 750 469 | 2 752 864 |
| 1000 | 628 757 | 31 590 015 | 11 065 309 | 430 670 814 | 430 173 017 |

Hemen hemen her şey $T_4$'te, iki bilinmeyen çarpanlı toplamdadır. Demek ki özdeşlik toplamı küçültmez. Toplama, elimizde bir eşitsizliği bulunan bir biçim verir. `examples` klasöründeki `go test -v ./T3/average -run TestParts -args -long` komutu tabloyu yaklaşık 90 saniyelik işlemci süresinde kontrol eder.

::: pitfall pit:anbv-max-inside
$y$ üzerinden maksimum, karakterler üzerinden toplamın içindedir ve her $\chi$'nin kendi en kötü $y$'si vardır. Sabit tutulan her $y$ için bir sınır yeterli olmazdı. İspatta maksimum bir logaritmaya mal olur ve bu, @thm:anls-bilinear içinde zaten vardır.
:::

::: check chk:anbv-mean-value
1. $x = 10^{12}$ ve $Q = 10^3$ için teoremin üç teriminden hangisi en büyüktür?
2. İspat, $\chi$'nin ilkel olduğunu nerede kullanır?
3. @eq:anbv-before-choice içinde $U = 1$ olsun. Sınır hangi $Q$'lar için $xQ^2$ aşikâr sınırından hâlâ $x$'in bir kuvveti çarpanıyla daha iyidir?
:::

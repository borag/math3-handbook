---
title: Çözümler
source: content/N16-ergodic-theory/11-multiple-recurrence/solutions.md
source_hash: "ed0b02fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fmr-opening
1. $\{1, 2, 4\}$. $\{1, 2, 4, 5\}$ içinde paritesi aynı olan çiftler $1, 5$ ve $2, 4$'tür. İkisinin de ortalaması $3$'tür ve $3$ kümede değildir.
2. Çift sayıların iki yoğunluğu da $\frac12$'dir. Negatif tam sayıların kümesi için $\overline{d} = 0$ ve $d^* = 1$'dir.
3. $E$'nin uzunluğu $L$ olan bir blok içermediğini varsayalım. O zaman uzunluğu $L$ olan her aralıkta $E$'nin en çok $L - 1$ elemanı vardır. @eq:fmr-banach-density içindeki limit $\frac{s_N}{N}$ sayılarının infimumudur, dolayısıyla $d^*(E) \le 1 - \frac1L$'dir.
:::

::: answer chk:fmr-correspondence
1. Ölçü, ağırlıkları $\frac15$ olan beş noktalı bir döngü üzerinde yaşar ve $A$ bu noktalardan biridir. $n_1 = 1$ için iki taraf da $0$'dır. $n_1 = 5$ için iki taraf da $\frac15$'tir.
2. $\mu_i$ ölçüleri yalnızca sürekli fonksiyonlarda yakınsar. $A$ hem açık hem kapalı olduğundan $W$'nin gösterge fonksiyonu süreklidir.
3. Pozitif kısmın oranı $\frac12$, negatif kısmınki $\frac25$'tir, dolayısıyla $d^*(E) = \frac12$'dir. O zaman $I_i$ aralıkları, $0$'a yakınsayan bir oran dışında, pozitif taraftadır. Demek ki $\mu$, çift sayıların ölçüsüdür ve sağ taraf $0$'dır. $E \cap (E - 1)$ kümesi $5$'in negatif katlarından oluşur. Bunun $d^*$ yoğunluğu $\frac15$'tir.
:::

::: answer chk:fmr-extremes
1. Bütün $T^{-jn}A$ kümeleri $A$'dır, dolayısıyla her ortalama $\mu(A)$'dır.
2. Burada $c(t) = \max(0, \delta - 2\lVert t \rVert)$'dir. Limit $2 \int_0^{\delta/2} (\delta - 2t) \, dt = \frac{\delta^2}{2}$'dir.
3. Nokta, $q$'nun katı olan $n$ zamanlarında geri döner. O zaman ölçü $\frac1q$, yoksa $0$'dır. Limit $\frac{1}{q^2}$'dir.
:::

::: answer chk:fmr-roth
1. @eq:fmr-roth-differences içindeki, $n$ üzerinden ortalamalar, $T$ ergodik olduğu için iki integralin çarpımına yakınsar. Başka dönüşümler için, değişmez fonksiyonlar üzerine izdüşümlerin bir çarpımının integraline yakınsarlar.
2. $\mathcal{K}$ yalnızca ölçüsü $0$ ya da $1$ olan kümeleri içerir. Madde 1, $U^n f \cdot U^{2n} g$'nin ortalamalarının $\int f \, d\mu \int g \, d\mu$'ye yakınsadığını söyler. Bu, $k = 2$ için @thm:wmx-multiple teoremidir.
3. $-3n(n-1) + 3 \cdot 2n(2n-1) - 3n(3n-1) = (-3 + 12 - 9) n^2 + (3 - 6 + 3) n = 0$.
:::

::: answer chk:fmr-chains
1. $f = 1_A$'dır ve sıfır ölçülü bir küme farkıyla $B = A$'dır. Eşitsizlik $\frac12$ çarpanı olmadan bile doğrudur.
2. $n$ çift sayıysa bütün $x + jn$ sayılarının ilk basamağı $x$'inkidir ve ölçü $\frac12$'dir. $n$ tek sayıysa $x + n$'nin ilk basamağı öbür basamaktır ve ölçü $0$'dır. Limit $\frac14$'tür.
3. O zaman üç $W \setminus T^{-jn}A$ kümesinin her biri $W$'nin ölçüsünün yarısına kadarını tutabilir. Bunlar birlikte $\frac32 \mu(W)$ edebilir, dolayısıyla geriye bir şey kalmayabilir.
:::

::: answer chk:fmr-weak-mixing-extensions
1. Hayır. Lifler üzerinde $y - y'$, $F \times F$ altında değişmezdir, çünkü iki koordinat da aynı $x$ kadar artar. Bu fonksiyon $\lambda$ için sabit değildir.
2. Lemma, kaydırılan bir fonksiyondan ve yerinde kalan bir fonksiyondan söz eder. Madde 1'deki ortalamalarda farklı hızlarla hareket eden iki fonksiyon vardır ve bir ortalamanın normuna ihtiyacımız vardır. Van der Corput lemması önce bu normu, farkların korelasyonlarına çevirir.
3. $F_i = U^{ih} f_i \cdot \overline{f_i}$ içinde $f_i$ fonksiyonu $ih$ adım hareket eder, çünkü çarpımda onun zamanı $in$'dir.
:::

::: answer chk:fmr-compact-extensions
1. @lem:fmr-ap-algebra sonucunun ilk kısmı gereğince bütün sınırlı ölçülebilir fonksiyonlar.
2. $32 \varepsilon^2 \le 0.1$, $\varepsilon \le 0.0559$ verir. Ağ için $2 \sin \frac{\pi}{2r} < \varepsilon$ gerekir. $r = 57$ için sol taraf $0.0551$, $r = 56$ için $0.0561$'dir. Demek ki bu ağda $57$ fonksiyon yeterlidir.
3. İkili $x$'e bağlıdır, dolayısıyla $x$ üzerinden integralde hemen kullanılamaz. Toplam hiçbir seçim gerektirmez ve terimlerinin her birinin integrali bir $p(dn)$ sayısıdır.
:::

::: answer chk:fmr-dichotomy
1. @lem:edc-kernel-detects içinde ve @lem:edc-kernel-compact içindeki madde 2'de. Ergodiklik olmasaydı ağ, yalnızca ölçüsü küçük olan bir kümenin dışında işe yarardı.
2. $\mu_x$ koşullu ölçüleri ve $\mu \times_{\mathcal{Y}} \mu$ birleştirmesi bunu gerektirir. Bunlar iki tür genişleme için de, @thm:fmr-dichotomy içinde de kullanılır. Zincirler üzerine lemma ve Zorn lemması bunu gerektirmez.
3. $\{1\}$, $\{3\}$ ve $\{5\}$ blokları.
:::

::: answer chk:fmr-after
1. Elemanlar $1, 2, 4, 5, 10, 11, 13, 14, 28, 29$'dur. $27$'ye kadar $8$ tane vardır, en iyi kümede ise $11$ tane vardır.
2. Taban $5$'tir. $\lvert v \rvert^2 = 1, 4, 5$ kürelerinde ikişer nokta, $0, 2, 8$ kürelerinde birer nokta vardır. $5$ için $(1, 2)$ ve $(2, 1)$ noktaları $1 + 1 + 10 = 12$ ve $1 + 2 + 5 = 8$ verir, dolayısıyla küme $\{8, 12\}$'dir.
3. Böyle bir aritmetik dizi olmadığını varsayalım. O zaman bütün büyük $N$'ler için $\frac{N}{2 \log N} \le r_3(N) \le N (\log N)^{-c}$'dir, dolayısıyla $(\log N)^{c - 1} \le 2$'dir. Bu, büyük $N$ için yanlıştır.
:::

## Çözümler

::: solution exr:fmr-five
$\{1, 2, 4, 8, 9\}$. Üç terimli bir aritmetik dizinin uçlarının paritesi aynıdır ve orta terim uçların ortalamasıdır. Paritesi aynı olan çiftler $1, 9$ ile $2, 4$ ile $2, 8$ ve $4, 8$'dir. Ortalamaları $5$, $3$, $5$ ve $6$'dır. Bunların hiçbiri kümede değildir.
:::

::: solution exr:fmr-digits
$N$'ye kadar $3$'ün $\lfloor \frac N3 \rfloor$ katı vardır, dolayısıyla üst yoğunluk $\frac13$'tür.

$2i$ basamaklı $9 \cdot 10^{2i - 1}$ sayı vardır. $10^{2j} - 1$'e kadar ikinci kümenin
$$ \sum_{i=1}^{j} 9 \cdot 10^{2i-1} = \frac{10}{11} \big( 100^j - 1 \big) $$
elemanı vardır; bu, $\frac{10}{11}$ oranıdır. $N$, basamaklarının sayısı tek sayı olan sayılardan geçerken oran düşer. Basamaklarının sayısı çift sayı olanlardan geçerken oran artar. Demek ki oran en büyük değerlerini $10^{2j} - 1$ uçlarında alır ve üst yoğunluk $\frac{10}{11}$'dir. Küme her uzunlukta blok içerir, dolayısıyla üst Banach yoğunluğu $1$'dir.
:::

::: solution exr:fmr-longer-blocks
$m^3 + m^2 < (m+1)^3$ olduğundan aralıklar ayrıktır. $m^3 \le N < (m+1)^3$ olsun. O zaman
$$ \sum_{j=1}^{m-1} (j^2 + 1) \le \lvert E \cap \{1, \dots, N\} \rvert \le \sum_{j=1}^{m} (j^2 + 1) . $$
İki toplamın da $m^3$'e bölümü $\frac13$'e yakınsar ve $\frac{N}{m^3} \to 1$'dir. Demek ki $E$'nin oranının limiti $\frac13$'tür ve $\overline{d}(E) = \frac13$'tür. Bloklar $d^*(E) = 1$ verir. @ex:fmr-blocks içindeki bloklar birinci yoğunluk için fazla kısadır. Burada her boşluğun yaklaşık üçte birini doldururlar.
:::

::: solution exr:fmr-density-zero
Her $k$ için, $0 \le j < k$ olmak üzere $4^k + j \cdot 2^k$ sayıları $k$ terimli bir aritmetik dizidir.

Bunlara $k$'inci grup diyelim. Bu grubun en büyük elemanı $4^k + k 2^k \le 2 \cdot 4^k$'den küçüktür, dolayısıyla sonraki grup $2 \cdot 4^k$'den daha büyük bir uzaklıkla sonra başlar. $L = 2^m$ olsun. $k \ge m$ olan gruplardan iki farklı elemanın arasındaki uzaklık en az $2^m$'dir. Demek ki uzunluğu $L$ olan bir aralık bunlardan en çok birini içerir. $k < m$ olan grupların $m^2$'den az elemanı vardır. Demek ki $s_L \le m^2 + 1$ ve $\frac{s_L}{L} \le \frac{m^2 + 1}{2^m} \to 0$'dır.
:::

::: solution exr:fmr-base-three
$a, b, c \in S$ ve $a + c = 2b$ olsun. $2b$'nin bütün basamakları $0$ ya da $2$'dir. $a$ ve $c$'nin basamakları $0$ ya da $1$'dir, dolayısıyla $a + c$ toplamında hiçbir basamak $2$'den büyük değildir ve elde oluşmaz. Demek ki her yerde basamaklar $a_i + c_i = 2b_i$'yi sağlar. $b_i = 0$ ise $a_i = c_i = 0$'dır. $b_i = 1$ ise $a_i = c_i = 1$'dir. Böylece $a = b = c$'dir.
:::

::: solution exr:fmr-finite-back
$\delta = d^*(E) > 0$ olsun. $N$'yi, uzunluğu $N$ olan bir aralığın en az $\frac{\delta}{2} N$ elemanlı her alt kümesi $k$ terimli bir aritmetik dizi içerecek biçimde seçelim. Bir öteleme hiçbir şeyi değiştirmediğinden @cor:fmr-finite gereğince bu mümkündür.

$q \ge 1$ olsun. $d^*(E)$, $\frac{s_L}{L}$ sayılarının infimumu olduğundan, uzunluğu $qN$ olan ve $E$'nin en az $\delta qN$ elemanını içeren bir $I$ aralığı vardır. $I$'yi, uzunluğu $N$ olan $q$ aralığa bölelim. $p$, bunlardan $E$'nin en az $\frac\delta2 N$ elemanını içerenlerin sayısı olsun. O zaman $\delta q N \le pN + q \frac\delta2 N$'dir, dolayısıyla $p \ge \frac{\delta q}{2}$'dir. Bu $p$ aralığın her biri, $E$'nin $k$ terimli bir aritmetik dizisini içerir. $k \ge 2$ için bunun $n$ ortak farkı $N$'den küçüktür. $k = 1$ için $n = 1$ alın. Demek ki bir $n \le N$, aralıkların en az $\frac{\delta q}{2N}$ tanesine aittir. Bunların $a$ ilk terimleri $I$'nin farklı elemanlarıdır. Böylece $a, a + n, \dots, a + (k-1)n \in E$ olan bütün $a$'ların $E_n$ kümesinin $I$ içindeki oranı en az $\frac{\delta}{2N^2}$'dir.

$n$ sayısı $q$'ya bağlıdır. Ama yalnızca $N$ değer vardır, dolayısıyla bir $n$ sonsuz sayıda $q$ için ortaya çıkar. Bu $n$ için $d^*(E_n) \ge \frac{\delta}{2N^2} > 0$ elde ederiz.
:::

::: solution exr:fmr-van-der-waerden
$E_1, \dots, E_r$ renk sınıfları olsun. Her $N$ için sınıfların $\{1, \dots, N\}$ içindeki oranlarının toplamı $1$'dir. Bir toplamın üst limiti en çok üst limitlerin toplamıdır, dolayısıyla $1 \le \sum_i \overline{d}(E_i)$'dir. Bir sınıf için $\overline{d}(E_i) \ge \frac1r > 0$'dır. @eq:fmr-two-densities ve @thm:fmr-szemeredi gereğince bu sınıf her uzunlukta aritmetik dizi içerir.

Ek olarak hangi rengin iyi olduğunu öğreniriz: üst yoğunluğu pozitif olan her renk. Aynı renk bütün uzunluklar için işe yarar.

Bu yeni bir ispat değildir. @thm:fmr-compact-extension ispatı van der Waerden teoremini kullanır.
:::

::: solution exr:fmr-rotation
$t \in [-\frac12, \frac12]$ ve $x \in [0, \delta)$ olsun. $x + t$ sayısı $[-\frac12, 1)$'dedir. $1$ modülünde $A$'daysa, $\delta \le \frac12$ olduğundan kendisi $[0, \delta)$'dadır. Bunu yineleriz. Demek ki $x, x + t, \dots, x + (k-1)t$, $1$ modülünde ancak ve ancak bu gerçek sayılar $[0, \delta)$'da ise $A$'dadır. Bu, $x$ için, pozitifse uzunluğu $\delta - (k-1) \lvert t \rvert$ olan bir aralık bırakır. Demek ki
$$ m\Big( \bigcap_{j<k} (A - jt) \Big) = c_k(t) = \max\big( 0, \; \delta - (k-1) \lVert t \rVert \big) . $$
$c_k$ fonksiyonu çember üzerinde süreklidir ve $\alpha$'nın katları eşit dağılımlıdır (@thm:erg-weyl). Demek ki limit şudur:
$$ \int_0^1 c_k(t) \, dt = 2 \int_0^{\delta/(k-1)} \big( \delta - (k-1)t \big) \, dt = \frac{\delta^2}{k-1} . $$
Zayıf karıştırıcı bir dönüşüm için limit $\delta^k$'dir. $k = 2$ için ikisi de $\delta^2$'dir. $k \ge 3$ için $\delta^{k-2} \le 2^{-(k-2)} \le \frac{1}{k-1}$'dir; eşitlik yalnızca $k = 3$ ve $\delta = \frac12$ için vardır. Demek ki bu durum dışında dönmenin limiti daha büyüktür.
:::

::: solution exr:fmr-more-than-half
$\eta > 0$ olmak üzere $d^*(E) = \frac12 + \eta$ olsun. Limit bir infimum olduğundan, her $N$ için, uzunluğu $N$ olan ve $\lvert E \cap I \rvert \ge (\frac12 + \eta)N$'yi sağlayan bir $I$ aralığı vardır. $E - n$'nin $I$'deki eleman sayısı, $E$'nin $I + n$'deki eleman sayısıdır ve bunun $\lvert E \cap I \rvert$'den farkı en çok $\lvert n \rvert$'dir. $E \cap (E - n)$ boşsa
$$ N \ge \lvert E \cap I \rvert + \lvert (E - n) \cap I \rvert \ge (1 + 2\eta)N - \lvert n \rvert . $$
Bu, $N > \frac{\lvert n \rvert}{2\eta}$ için yanlıştır. Çift sayılar için $d^* = \frac12$'dir ve $n = 1$ için kesişim boştur.
:::

::: solution exr:fmr-one-is-enough
$M \ge 1$ ve $q = \lceil \frac MN \rceil$ olsun. O zaman uzunluğu $N$ olan $q$ aralık $\{1, \dots, M\}$'yi örter. Üç terimli aritmetik dizi içermeyen bir kümenin bunların her birinde en çok $r_3(N)$ elemanı vardır. Demek ki
$$ r_3(M) \le q \, r_3(N) \le \Big( \frac MN + 1 \Big) r_3(N) , \qquad \frac{r_3(M)}{M} \le \frac{r_3(N)}{N} + \frac{r_3(N)}{M} . $$
Sağ taraf, $M \to \infty$ iken $\frac{r_3(N)}{N} < \delta$'ya yakınsar.

$N = 27$ için $\lceil \frac{M}{27} \rceil \le \frac{M + 26}{27}$'yi kullanırız. Demek ki $r_3(M) \le \frac{11(M + 26)}{27}$'dir. Bu, ancak ve ancak $11M + 286 < 11.07M$, yani $M > 4085.7\ldots$ ise $0.41 M$'den küçüktür. Demek ki $M_0 = 4086$ işe yarar.
:::

::: solution exr:fmr-squares
$f = 1_A$ olsun ve $\sigma$, onun $\mathbb{T}$ üzerindeki spektral ölçüsü olsun; dolayısıyla $n \ge 0$ için $\hat\sigma(n) = \langle U^n f, f \rangle = \mu(A \cap T^{-n}A)$'dır (@thm:kpm-herglotz). $e^{2\pi i n x}$'in $0 \le n < N$ üzerinden ortalamaları $1$ ile sınırlıdır ve $x = 0$ için $1$'e, öbür bütün $x \in \mathbb{T}$ için $0$'a yakınsar. Demek ki $\hat\sigma(n)$'nin ortalamaları $\sigma(\{0\})$'a yakınsar. Ortalama ergodik teorem gereğince $\lVert P f \rVert^2$'ye de yakınsarlar; burada $P$, değişmez fonksiyonlar üzerine izdüşümdür. $1$ değişmez olduğundan $\lVert Pf \rVert \ge \langle Pf, 1 \rangle = \langle f, 1 \rangle = \mu(A)$'dır. Böylece $\sigma(\{0\}) \ge \mu(A)^2 > 0$'dır.

$q \ge 1$ olsun. $(qn)^2$ zamanlarını ve şu ortalamaları ele alıyoruz:
$$ \frac1N \sum_{n=0}^{N-1} \mu\big( A \cap T^{-(qn)^2}A \big) = \int \Big( \frac1N \sum_{n=0}^{N-1} e^{2\pi i q^2 n^2 x} \Big) d\sigma(x) . $$
İrrasyonel $x$ için, $q^2 x t^2$ polinomuna uygulanan @thm:uqe-weyl-polynomial gereğince içteki ortalamalar $0$'a yakınsar. Rasyonel $x$ için $e^{2\pi i q^2 n^2 x}$ sayıları $n$'ye göre periyodiktir, dolayısıyla ortalamalar $\lvert g_q(x) \rvert \le 1$ olan bir $g_q(x)$ sayısına yakınsar. $q^2 x$ bir tam sayıysa $g_q(x) = 1$'dir. Demek ki baskın yakınsaklık gereğince ortalamalar $\int_{\mathbb{Q}/\mathbb{Z}} g_q \, d\sigma$'ya yakınsar.

Şimdi $q = Q!$ ve $Q \to \infty$ olsun. Her rasyonel $x$ için $q^2 x$ sayısı bütün büyük $Q$'lar için bir tam sayıdır. Demek ki $\int_{\mathbb{Q}/\mathbb{Z}} g_q \, d\sigma \to \sigma(\mathbb{Q}/\mathbb{Z}) \ge \sigma(\{0\}) > 0$'dır. Böylece bir $q$ için ortalamaların limiti pozitiftir. O zaman sonsuz sayıda $n$ için, dolayısıyla bir $n \ge 1$ için $\mu(A \cap T^{-(qn)^2}A) > 0$'dır.

$E$, $d^*(E) > 0$ olan bir tam sayılar kümesi olsun. @thm:fmr-correspondence ile, $d^*(E \cap (E - n^2)) > 0$ olan bir $n \ge 1$ buluruz. Demek ki $E$'nin iki elemanının farkı, pozitif bir tam sayının karesidir.
:::

::: solution exr:fmr-syndetic
$p(n) = \mu(A \cap T^{-n}A \cap T^{-2n}A)$ ve Kronecker çarpanı için $f = \mathbb{E}[1_A \mid \mathcal{K}]$ olsun.

*Kompakt kısım.* $p'(n) = \int f \cdot U^n f \cdot U^{2n} f \, d\mu \ge 0$ olsun. @thm:fmr-compact gereğince öyle $c > 0$ ve $L$ vardır ki $L$ ardışık pozitif tam sayıdan oluşan her blok, $p'(n) \ge c$ olan bir $n$ içerir. Demek ki $N \ge L$ için $p'$'nin, $N$ pozitif tam sayıdan oluşan herhangi bir aralık üzerindeki ortalaması en az $\frac{c}{N} \lfloor \frac NL \rfloor \ge \frac{c}{2L}$'dir.

*Fark.* $I_i = [M_i, M_i + N_i)$, $N_i \to \infty$ olan, pozitif tam sayılardan oluşan aralıklar olsun. $p - p'$'nin $I_i$ üzerindeki ortalamalarının $0$'a yakınsadığını gösteriyoruz. Bunun için, $[0, N)$ yerine $I_i$ üzerinden ortalamalarla @thm:fmr-roth ispatından geçiyoruz. Van der Corput lemması böyle ortalamalar için, aynı ispatla, doğrudur: ispat yalnızca toplamın $h$ yer kaydırılmasının onu en çok $2hC$ kadar değiştirdiğini kullanır. @eq:fmr-roth-differences ifadesinin $I_i$ üzerinden ortalamalarının limiti öncekiyle aynıdır, çünkü ortalama ergodik teorem başlangıç zamanına göre düzgündür (@eq:bkh-uniform). Demek ki $\gamma_h$ sayıları aynıdır ve $h$ üzerinden ortalamalar değişmez. Gerisi madde 2'deki gibidir.

*Sonuç.* $p(n) > 0$ olan $n$'lerin kümesinin sindetik olmadığını varsayalım. O zaman, $N_i \to \infty$ olan ve üzerlerinde $p = 0$ olan, pozitif tam sayılardan oluşan $I_i$ aralıkları vardır. Demek ki $p'$'nin $I_i$ üzerindeki ortalamaları $0$'a yakınsar. Ama bunlar büyük $i$ için en az $\frac{c}{2L}$'dir. Bu bir çelişkidir.
:::

::: solution exr:fmr-skew
*Kompakt bir genişleme.* $k, l \in \mathbb{Z}$ olmak üzere $e^{2\pi i(kx + ly)}$ dalgalarının germesi simidin $L^2$'sinde yoğundur. $e^{2\pi i kx}$ fonksiyonu $\mathcal{Y}$-ölçülebilirdir ve $e^{2\pi i y}$, $r$'yi istediğimiz kadar büyük alarak, @ex:fmr-skew-net gereğince koşullu hemen hemen periyodiktir. @lem:fmr-ap-algebra gereğince bütün dalgalar ve onların doğrusal bileşimleri koşullu hemen hemen periyodiktir. Demek ki $\mathcal{B}$, $\mathcal{Y}$'nin kompakt bir genişlemesidir.

*Ayrık spektrum yok.* $f = e^{2\pi i y}$ olsun. $n \ne m$ için $U^n f$ ve $U^m f$ fonksiyonlarında $e^{2\pi i nx}$ ve $e^{2\pi i mx}$ çarpanları vardır, dolayısıyla bunlar ortogonaldir ve $\lVert U^n f - U^m f \rVert = \sqrt2$'dir. $\frac12$ yarıçaplı bir yuvar yörüngenin en çok bir noktasını içerir, dolayısıyla yörünge tümüyle sınırlı değildir. @sec:fmr-extremes kısmında, ayrık spektrumlu bir sistem için $L^2$'deki bütün yörüngelerin tümüyle sınırlı olduğunu gördük.
:::

::: solution exr:fmr-product
$T$, $(X, \mu)$ üzerinde ve $S$, $(Z, \nu)$ üzerinde etki etsin. $S$'ye uygulanan @thm:wmx-forms içindeki madde 4 gereğince, ergodik $T$ dönüşümüyle çarpım ergodiktir.

*Birleştirme.* Fubini teoremi gereğince $X \times Z$ üzerindeki sınırlı $f$ için $\mathbb{E}[f \mid \mathcal{Y}](x, z) = \int f(x, w) \, d\nu(w)$'dir. Demek ki @eq:edc-relative-integral gereğince
$$ \int f(x, z) \, g(x', z') \, d\lambda = \int_X \int_Z \int_Z f(x, z) \, g(x, z') \, d\nu(z) \, d\nu(z') \, d\mu(x) . $$
$\lambda$, bu özelliği olan biricik ölçüdür. Demek ki $\lambda$, $\mu \times \nu \times \nu$'nün $\big( x, z, z' \big) \mapsto \big( (x, z), (x, z') \big)$ dönüşümü altındaki görüntüsüdür. Bu dönüşüm birebirdir ve $T \times (S \times S)$ dönüşümünü $(T \times S) \times (T \times S)$'ye çevirir.

*Ergodik.* @thm:wmx-forms içindeki madde 3 gereğince $S \times S$ zayıf karıştırıcıdır. Madde 4 gereğince onun ergodik $T$ dönüşümüyle çarpımı ergodiktir. Demek ki $(T \times S) \times (T \times S)$, $\lambda$ için ergodiktir.
:::

::: solution exr:fmr-many
$\delta \le 1$ olduğunu varsayabiliriz. @cor:fmr-finite gereğince $r_3(m) < \frac{\delta m}{4}$ olan bir $m \ge 3$ vardır. $N \ge m$ olsun, $A \subseteq \{1, \dots, N\}$'nin en az $\delta N$ elemanı olsun ve $D = \lfloor \frac Nm \rfloor \ge \frac{N}{2m}$ olsun.

*Uzun aritmetik diziler.* $1 \le d \le D$ olsun ve $a \in \mathbb{Z}$ için $P_{a,d} = \{a, a + d, \dots, a + (m-1)d\}$ olsun. $A$'nın her elemanı $a$'nın tam olarak $m$ değeri için $P_{a,d}$'dedir. Demek ki $\sum_a \lvert A \cap P_{a,d} \rvert = m \lvert A \rvert \ge \delta m N$'dir. Yalnızca $1 - (m-1)d \le a \le N$ olan $a$'lar önemlidir ve bunlar en çok $N + md \le 2N$ sayıdır. $G_d$, $\lvert A \cap P_{a,d} \rvert \ge \frac{\delta m}{4}$ olan $a$'ların sayısı olsun. O zaman
$$ \delta m N \le G_d \, m + 2N \cdot \frac{\delta m}{4} , \qquad \text{dolayısıyla} \qquad G_d \ge \frac{\delta N}{2} . $$

*Kısa aritmetik diziler.* $\lvert A \cap P_{a,d} \rvert \ge \frac{\delta m}{4} > r_3(m)$ ise $A \cap P_{a,d}$ üç terimli bir aritmetik dizi içerir, çünkü $P_{a,d}$, $\{1, \dots, m\}$'nin bir görüntüsüdür. Bu, en az $D \cdot \frac{\delta N}{2} \ge \frac{\delta N^2}{4m}$ tane $(a, d)$ ikilisi için olur.

*Birini kaç kez sayarız?* $x, x + e, x + 2e$, $P_{a,d}$'nin terimleri olsun. O zaman $1 \le i < m$ olmak üzere $e = id$ ve $0 \le j < m$ olmak üzere $x = a + jd$'dir. $i$ ve $j$ sayıları $d$ ile $a$'yı belirler. Demek ki her aritmetik dizi en çok $m^2$ kez sayılır ve $A$, üç terimli en az
$$ \frac{\delta}{4 m^3} \, N^2 $$
aritmetik dizi içerir. Demek ki $c = \frac{\delta}{4m^3}$ ve $N_0 = m$ işe yarar.
:::

::: solution exr:fmr-commuting
*1.* $j = 1, \dots, k$ olmak üzere $T_j = T^{j - 1}$ dönüşümleri birbiriyle değişmelidir ve $T_1$ birim dönüşümdür.

*2.* $X = \{0, 1\}^{\mathbb{Z}^d}$ kompakt metrik uzayını alalım ve $v \in \mathbb{Z}^d$ için $(T_v x)_u = x_{u + v}$ olsun. Bu homeomorfizmalar birbiriyle değişmelidir. $A = \{ x : x_0 = 1 \}$ olsun ve $\omega \in X$, $E$'nin gösterge fonksiyonu olsun. Kenar uzunlukları $N_i \to \infty$ olan öyle $Q_i$ küpleri vardır ki $E$'nin $Q_i$ içindeki oranı $d^*(E)$'ye yakınsar. $\mu_i$, $u \in Q_i$ için $T_u \omega$'daki nokta kütlelerinin ortalaması olsun. @thm:fmr-correspondence ispatındaki gibi, bir alt dizi her sürekli fonksiyonda bir $\mu$ olasılık ölçüsüne yakınsar. $Q_i$ ve $Q_i + v$ küpleri en çok $C_v N_i^{d-1}$ noktada farklıdır. Demek ki $f \circ T_v$ ile $f$'nin $\mu_i$ için integralleri arasındaki fark en çok $\max \lvert f \rvert \, C_v / N_i$'dir ve her $T_v$, $\mu$'yü korur. $\mu(A) = d^*(E) > 0$'dır.

$V = \{ v_1, \dots, v_k \}$ olsun. $T_{v_1}, \dots, T_{v_k}$ dönüşümleri için teorem, $W = \bigcap_j T_{v_j}^{-n}A$ için $\mu(W) > 0$ olan bir $n \ge 1$ verir. $W$ kümesi hem açık hem kapalıdır, dolayısıyla $\mu(W)$, $\mu_i(W)$'nin limitidir. Bu, bütün $j$'ler için $u + n v_j \in E$ olan $u \in Q_i$'lerin oranıdır. Demek ki böyle bir $u$ vardır ve $a = u$ alırız.

*3.* $V = \{ (0, 0), (1, 0), (0, 1) \}$ kümesi köşeyi verir. Şimdi $\delta = d^*(E) > 0$ olan bir $E \subseteq \mathbb{Z}$ alalım ve $E' = \{ (a, b) \in \mathbb{Z}^2 : a + 2b \in E \}$ olsun. Her $N$ için, $E$'nin en az $\delta N$ elemanını içeren bir $[M, M + N)$ aralığı vardır. Böyle her $e$ elemanı ve $0 \le b < N$ olan her $b$ için $(e - 2b, b)$ noktası $E'$'de ve $[M - 2N, M + N) \times [0, 3N)$ karesindedir. Demek ki $E'$'nin bu karedeki oranı en az $\frac{\delta N^2}{9N^2} = \frac\delta9$'dur ve $d^*(E') \ge \frac\delta9$'dur. Böylece $E'$ bir $(a, b), (a + n, b), (a, b + n)$ köşesi içerir. $a + 2b$, $a + 2b + n$ ve $a + 2b + 2n$ sayılarının üçü de $E$'dedir.
:::

::: solution exr:fmr-compute
@alg:fmr-r3 için yazılan program şu değerleri ve kümeleri bulur. Tablo, $r_3(N) > r_3(N - 1)$ olan $N$'leri gösterir. Öbür bütün $N \le 40$ için değer ve küme, tablodaki son $N$'ninkilerdir.

| $N$ | $r_3(N)$ | en büyük kümelerden biri |
| --- | --- | --------------- |
| $1$ | $1$ | $1$ |
| $2$ | $2$ | $1, 2$ |
| $4$ | $3$ | $1, 3, 4$ |
| $5$ | $4$ | $1, 2, 4, 5$ |
| $9$ | $5$ | $1, 2, 6, 8, 9$ |
| $11$ | $6$ | $1, 2, 7, 8, 10, 11$ |
| $13$ | $7$ | $1, 3, 4, 9, 10, 12, 13$ |
| $14$ | $8$ | $1, 2, 4, 5, 10, 11, 13, 14$ |
| $20$ | $9$ | $1, 3, 6, 7, 12, 14, 15, 19, 20$ |
| $24$ | $10$ | $1, 2, 6, 7, 9, 14, 18, 20, 23, 24$ |
| $26$ | $11$ | $1, 3, 4, 8, 9, 11, 16, 20, 22, 25, 26$ |
| $30$ | $12$ | $1, 3, 4, 8, 9, 11, 20, 22, 23, 27, 28, 30$ |
| $32$ | $13$ | $1, 2, 5, 7, 10, 11, 14, 22, 24, 25, 29, 31, 32$ |
| $36$ | $14$ | $1, 2, 5, 7, 10, 11, 14, 16, 24, 28, 29, 33, 35, 36$ |
| $40$ | $15$ | $1, 3, 4, 9, 10, 12, 13, 27, 28, 30, 31, 36, 37, 39, 40$ |

$N = 40$ için küme, $S$'nin $40$'a kadar olan pozitif elemanlarından oluşur; burada $S$, 3 tabanında basamakları $0$ ve $1$ olan sayıların kümesidir. Demek ki $S$ orada en büyük kümelerden birini verir. $N = 13$ ve $N = 4$ için olan kümeler de bu türdendir. $N = 14$ için olan küme $1 + S$'nin elemanlarından oluşur.
:::

::: solution exr:fmr-lean
Mathlib $\{0, \dots, 8\}$ içinde sayar. $1$ kadar bir öteleme $\{1, \dots, 9\}$'u verir ve hiçbir aritmetik diziyi değiştirmez.

```lean
import Mathlib.Combinatorics.Additive.AP.Three.Defs

/-- The set `{1, 2, 4, 8, 9}`, moved down by 1. -/
theorem five_free :
    ThreeAPFree (({0, 1, 3, 7, 8} : Finset ℕ) : Set ℕ) := by
  decide

theorem r3_nine : rothNumberNat 9 = 5 := by
  decide +kernel
```

İlk teorem, @exr:fmr-five içindeki kümenin üç terimli aritmetik dizi içermediğini söyler. İkincisi ayrıca altı elemanlı hiçbir kümenin işe yaramadığını söyler. `rothNumberNat 9` sayısı sonlu sayıda küme arasında bir aramayla tanımlanır, dolayısıyla Lean'in çekirdeği onu hesaplayabilir. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

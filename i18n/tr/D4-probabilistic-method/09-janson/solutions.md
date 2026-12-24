---
title: "Çözümler"
source: content/D4-probabilistic-method/09-janson/solutions.md
source_hash: "dcc692f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jsn-opening
1. $\mu = 20/8 = 2.5$ ve $\Delta = 3 \cdot 3 \cdot \frac14 \cdot 2.5 = 5.625$'tir.
2. @eq:jsn-triangle-delta gereğince, $p > 0$ ve $n \ge 4$ için $\Delta \ge \mu$ olması ancak ve ancak $3(n - 3) p^2 \ge 1$ ise doğrudur. $n = 3$ ya da $p = 0$ için $\Delta = 0$'dır ve $\Delta \ge \mu$ yalnızca $p = 0$ için geçerlidir.
3. $\mathbb{P}(A_1) = \mathbb{P}(A_2) = 1/4$, dolayısıyla $\mu = 1/2$'dir. Kümelerin kesişimi boş değildir ve $\mathbb{P}(A_1 \cap A_2) = 1/8$'dir, dolayısıyla $\Delta = 1/4$'tür. O zaman $\mathbb{P}(A_1^c \cap A_2^c) = 1 - (1/4 + 1/4 - 1/8) = 5/8$ olur.
:::

::: answer chk:jsn-janson
1. $\mathbb{P}(A_i \cap I) = \mathbb{P}(A_i) \, \mathbb{P}(I)$ adımında. Bu adım $\mathbb{P}(I \mid A_i) = \mathbb{P}(I)$ verir ve paydasında $\mathbb{P}(I)$ olan sınırı, $\mathbb{P}(D \mid A_i)$'li bir sınıra dönüştürür.
2. @chk:jsn-opening gereğince $\mu = 1/2$, $\Delta = 1/4$ ve olasılık $5/8 = 0.625$'tir. Sınır $e^{-1/2 + 1/8} = e^{-3/8} \approx 0.687$'dir ve $0.625 \le 0.687$'dir.
3. $q = 1$ için $S$ kümesi $[m]$'nin tamamıdır ve sınır $e^{-\mu + \Delta/2}$'dir.
:::

::: answer chk:jsn-poisson
1. $S_1 = 1$ ve $S_2 = 1/4$, $\mathbb{P}(X = 0) = 1/4$'tür. $t = 0$ için @eq:jsn-bonferroni, $1 - 1 \le 1/4 \le 1$ demektir.
2. $C_4$ döngüsü kesin dengelidir ve $v = e = 4$, $a_H = 8$'dir. Dolayısıyla $p = c/n$ ve $\lambda = c^4/8$'dir; $c = 8^{1/4} \approx 1.682$ için $\lambda = 1$ olur.
3. O $H$ çizgesi kesin dengeli değildir: içindeki $K_4$'ün yoğunluğu $3/2 > 4/3$'tür. $K_4$'ü ortak olan iki kopya, $v_{K_2} = 4$ ve $e_{K_2} = 6$ ile $K_2 = K_4$ verir ve $\varphi$'nin değişimi $-4 + \frac34 \cdot 6 = \frac12 > 0$'dır. Dolayısıyla $\varphi(F) < 0$ bozulur ve $S''_2$ toplamı $0$'a yakınsamayabilir.
:::

::: answer chk:jsn-clique
1. Genişletilmiş biçimi, yani $e^{-\mu^2/(2\Delta)}$'yı; çünkü bu, $\Delta \ge \mu$ olduğunda en çok $e^{-\mu + \Delta/2}$ kadardır.
2. Tümleyen bir ikiliyi ancak ve ancak $G(n, 1/2)$ içermiyorsa içerir. Dolayısıyla her ikiliyi $1/2$ olasılıkla, bağımsız olarak içerir ve bu, $G(n, 1/2)$'nin dağılımıdır.
3. @eq:smm-clique-ratio gereğince $f$ beklenen değeri, $k_0$'dan aşağı doğru her adımda $n/(32 \log_2 n)$'den büyük bir çarpanla büyür. Dolayısıyla $\mu = f(k_0 - 3)$, $n^3/(32 \log_2 n)^3$'ten büyüktür, $f(k_0)$ ise $1$'e yakın olabilir. Hem $\mu$ hem $\mu^2/\Delta$ üsse girer.
:::

::: answer chk:jsn-chromatic
1. En az $m$ köşeli bir $U$ kümesi bir $W$ $m$-kümesi içerir. $G[W]$'nin bir bağımsız kümesi $G[U]$'da da bağımsızdır.
2. $m = \lfloor 2^{20}/400 \rfloor = 2621$ ve $k = \lfloor 40 - 6 \log_2 20 - 7 \rfloor = 7$'dir. Sınır $2^{20}/7 + 2621 \approx 152\,418$'dir, $n/(2 \log_2 n)$ ise yaklaşık $26\,214$'tür. İspat bu büyüklükte keskin olmaktan uzaktır.
3. Hayır. $a, b, c, d$ yolunda $\{a, d\}$ bir en büyük bağımsız kümedir. Program onu alırsa geriye $bc$ ayrıtı kalır ve bu iki renk daha gerektirir. Sonuç $3$ renklidir, oysa $\chi = 2$'dir.
:::

::: answer chk:jsn-arithmetic
1. $[6]$ içinde $d = 1$ olan dört ve $d = 2$ olan iki dizi vardır, dolayısıyla $N_3 = 6 = 6 \cdot 4/4$'tür.
2. $\{2, 3, 4\}$ ve $\{2, 4, 6\}$. Üçüncü aday $\{0, 2, 4\}$, $[7]$'nin içinde değildir.
3. Boş küme, $p \le 1/2$ için $\mathbb{P}(X = 0) \ge (1 - p)^n \ge e^{-2np}$ verir. $p > n^{-1/2}$ için $np < n^2 p^3$'tür, dolayısıyla olasılık $e^{-n^2 p^3}$'ten çok daha büyüktür.
:::

::: answer chk:jsn-limits
1. $n^2 p = n^{5/3}$ ve $n^2 p^2 \ln n = n^{4/3} \ln n$'dir. Üst kuyruğun üssü, alt kuyruğunkinin $n^{1/3}/\ln n$'ye bölünmüşüdür, dolayısıyla üst kuyruk çok daha olasıdır.
2. $\binom{s}{3}$.
3. Eşitsizlik, azalan olayların bir kesişimi olan $\bigcap_i A_i^c$'nin olasılığını sınırlar. $X \ge 2\mu$ olayı artandır ve böyle bir kesişim değildir; ispatın onun için bir adımı yoktur.
:::

## Çözümler ve ipuçları

::: solution exr:jsn-triangle-sums
$\mu = \binom{10}{3} \, 0.2^3 = 0.96$ ve $\Delta = 3 \cdot 7 \cdot 0.04 \cdot 0.96 = 0.8064$'tür. $\Delta < \mu$ olduğundan @thm:jsn-extended uygulanmaz. @thm:jsn-janson, $e^{-0.96 + 0.4032} = e^{-0.5568} \approx 0.573$ verir.
:::

::: solution exr:jsn-harris-20
$\mu = 1140 \cdot 0.001 = 1.14$ ve $\Delta = 3 \cdot 17 \cdot 0.01 \cdot 1.14 = 0.5814$'tür. Harris sınırı $0.999^{1140} = e^{-1.1406} \approx 0.3196$, Janson sınırı ise $e^{-1.14 + 0.2907} \approx 0.4277$'dir. `TestBoundsNumbers` testi bu değerleri kontrol eder.
:::

::: solution exr:jsn-k0-1000
$f(15) \approx 16.96$ ve $f(16) \approx 0.0319$'dur, dolayısıyla Bölüm 3'teki gibi $k_0 = 15$'tir. Burada $2 \log_2 1000 + 1 \approx 20.93$ ve $20.93^8 \approx 3.68 \cdot 10^{10}$'dur, dolayısıyla üs $-10^6 / (2.21 \cdot 10^{11}) \approx -4.5 \cdot 10^{-6}$'dır. Sınır yaklaşık $0.999995$'tir ve $n = 1000$'de hiçbir şey söylemez. Teorem, büyük $n$ için bir ifadedir. @fig:jsn-tail içindeki kesin toplamlar bu büyüklüklerde çok daha iyi sınırlar verir.
:::

::: solution exr:jsn-k4-pairs
$S$ ile iki ortak köşesi olan bir $T$ $4$-kümesi, $\binom{4}{2} = 6$ seçimi olan $2$ ortak köşeyle ve $\binom{n-4}{2}$ seçimi olan $2$ yeni köşeyle belirlenir. İki $K_4$'ün bir ortak ikilisi vardır, dolayısıyla birleşimlerinin $6 + 6 - 1 = 11$ ikilisi vardır. Üç ortak köşe için bunların $4$, yeni köşenin $n - 4$ seçimi vardır ve birleşimin $6 + 6 - 3 = 9$ ikilisi vardır.
:::

::: solution exr:jsn-c4
Ortamı, $\Omega$ ikililerin kümesi ve $B_C$ bir $C$ $4$-döngüsünün dört ikilisi olmak üzere kullanın. $K_n$'nin böyle $3\binom{n}{4}$ döngüsü vardır, dolayısıyla $\mu = 3\binom{n}{4} p^4$'tür. Ortak ikilisi olan iki farklı $4$-döngünün ya bir ortak ikilisi vardır ve birleşimlerinin $6$ ya da $5$ köşesi ve $7$ ikilisi olur, ya da iki ortak ikilisi vardır ve birleşimlerinin $5$ ya da $4$ köşesi ve $6$ ikilisi olur. Üç ortak ikili döngüyü belirler. Dolayısıyla $\Delta = O(n^6 p^7 + n^5 p^6 + n^4 p^6)$ ve $\Delta/\mu = O(n^2 p^3 + n p^2 + p^2) \to 0$ olur. $\varepsilon = p^4 \to 0$ ile @eq:jsn-two-sides, $\ln \mathbb{P} = -(1 + o(1)) \mu$ verir.
:::

::: solution exr:jsn-alpha-p
$k = \lceil 2 \log_b n + 1 \rceil$ olsun. Bağımsız $k$-kümelerin beklenen sayısı $\binom{n}{k} (1 - p)^{\binom{k}{2}} \le (n \, b^{-(k-1)/2})^k / k! \le 1/k!$'dir, çünkü $b^{(k-1)/2} \ge n$'dir. Bu $0$'a yakınsar, dolayısıyla yüksek olasılıkla $\alpha < k$ ve $\alpha \le k - 1 < 2 \log_b n + 1$ olur.
:::

::: solution exr:jsn-colorings
Sınıflarının büyüklükleri $n_1, \dots, n_k$ olan bir $V \to [k]$ fonksiyonu $2^{-\sum_j \binom{n_j}{2}}$ olasılıkla uygun bir boyamadır. Dışbükeylikten $\sum_j \binom{n_j}{2} \ge k \binom{n/k}{2} = n(n/k - 1)/2$ olur. Dolayısıyla uygun boyamaların beklenen sayısı en çok $k^n 2^{-n(n/k - 1)/2}$'dir. $n/k \ge 2 \log_2 n / (1 - \varepsilon)$ ile bunun $\log_2$'si en çok $n \log_2 n - n \log_2 n/(1 - \varepsilon) + n/2 = -n \big( \frac{\varepsilon}{1 - \varepsilon} \log_2 n - \frac12 \big) \to -\infty$'dur. Birinci moment gereğince yüksek olasılıkla $\chi > k$ olur.
:::

::: hint exr:jsn-degree-one
$A_u$, $u$'nun derecesinin $1$ olması olayı olsun. Bir $I$ $r$-kümesi için, bütün $u \in I$ köşelerinin derecesinin $1$ olması olayını, $I$'nın içindeki ikililerden hangilerinin ayrıt olduğuna göre ayırın. Böyle hiçbir ikili ayrıt değilse her $u \in I$'nın $I$'nın dışında tek bir komşusu vardır ve bunun olasılığı $\big( (n - r) p (1 - p)^{n - r - 1} \big)^r (1 - p)^{\binom{r}{2}}$'dir. Öteki durumların $S_r$'ye $o(1)$ eklediğini ve $np = \ln n + \ln \ln n + c$ ve $np/\ln n \to 1$ olduğundan $\binom{n}{r} (np)^r e^{-rnp} \to e^{-cr}/r!$ olduğunu gösterin.
:::

::: solution exr:jsn-fixed-points
Bir $I \subseteq [n]$ $r$-kümesi için, $I$'nın her noktasını sabit bırakan permütasyonların sayısı $(n - r)!$'dir. Dolayısıyla $r \le n$ için $S_r = \binom{n}{r} (n - r)!/n! = 1/r!$, $r > n$ için $S_r = 0$'dır. Sabit her $r$ için, $n \ge r$ olduğu anda $S_r = 1/r!$'dir ve $\lambda = 1$ ile @thm:jsn-brun teoreminin 2. maddesi $\mathbb{P}(X_n = k) \to e^{-1}/k!$ verir.
:::

::: solution exr:jsn-four-term
Sabit bir $d$ için $n - 3d$ tane $\{a, \dots, a + 3d\}$ dizisi vardır, dolayısıyla $N_4 = \sum_{3d < n} (n - 3d) = (1 + o(1)) n^2/6$ ve $\mu = (1 + o(1)) n^2 p^4/6$'dır. Bir sayı, $4$ uzunluğundaki en çok $4(n - 1)$ dizide bulunur; iki sayının ikisi birden ise en çok $\binom{4}{2} = 6$ dizide bulunur, çünkü dizideki iki yerleri $a$ ve $d$'yi belirler. Bağımlı iki dizinin $1$, $2$ ya da $3$ ortak sayısı vardır ve birleşimlerinde sırasıyla $7$, $6$ ya da $5$ sayı bulunur. Dolayısıyla $\Delta \le \mu (16 n p^3 + 36 p^2 + 36 p)$'dir ve $n p^3 \to 0$ olduğundan $\Delta/\mu \to 0$ olur. $\varepsilon = p^4$ ile @eq:jsn-two-sides ispatı bitirir.
:::

::: solution exr:jsn-compute
`examples/D4/janson/janson_test.go` içindeki `TestEstimateBetweenBounds` testi bu hesabı `rand.NewPCG(9, 9)` üreteciyle yapar ve her kestirimin, üç standart hata payıyla, sınırların arasında olduğunu kontrol eder. Değerler şöyledir.

| $p$ | Harris | kestirim | Janson | standart hata |
| --- | --- | --- | --- | --- |
| 0.003 | 0.9956 | 0.9961 | 0.9956 | 0.0004 |
| 0.006 | 0.9657 | 0.9655 | 0.9659 | 0.0013 |
| 0.009 | 0.8888 | 0.8907 | 0.8900 | 0.0022 |
| 0.012 | 0.7562 | 0.7574 | 0.7607 | 0.0030 |
| 0.015 | 0.5794 | 0.5923 | 0.5899 | 0.0035 |
| 0.018 | 0.3894 | 0.4052 | 0.4071 | 0.0035 |
| 0.021 | 0.2237 | 0.2452 | 0.2462 | 0.0030 |
| 0.024 | 0.1070 | 0.1242 | 0.1290 | 0.0023 |
| 0.027 | 0.0415 | 0.0540 | 0.0581 | 0.0016 |
| 0.030 | 0.0127 | 0.0203 | 0.0225 | 0.0010 |

Üç kestirim, $p = 0.003$, $0.009$ ve $0.015$'te, Janson sınırının üstünde, biri, $p = 0.006$'da, Harris sınırının altındadır; her birinin farkı $1.3$ standart hatadan azdır. Sınırların arasındaki boşluk $p$ ile büyür ve kestirim Janson sınırına yakın kalır.
:::

::: solution exr:jsn-lean
Mathlib eşitsizliği `SimpleGraph.cliqueNum_le_chromaticNumber` adıyla ispatlar. Klik sayısı bir doğal sayıdır ve kromatik sayı `ℕ∞` içindedir, bu yüzden ifade birincisini dönüştürür.

```lean
import Mathlib.Combinatorics.SimpleGraph.Coloring.Vertex

open SimpleGraph

example {V : Type*} (G : SimpleGraph V) : (G.cliqueNum : ℕ∞) ≤ G.chromaticNumber :=
  G.cliqueNum_le_chromaticNumber
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: hint exr:jsn-lower-tail
$s \ge 0$ için $\Psi(s) = \mathbb{E} e^{-sX}$ olsun. $X = Y_i + Z_i$ yazın; burada $Y_i$, $j = i$ ya da $j \sim i$ olan $A_j$ olaylarından gerçekleşenleri sayar. $A_i$ verildiğinde, $\mathbb{E}[\mathbf{1}_{A_i} e^{-sX}] \ge \mathbb{P}(A_i) \, \mathbb{E}[e^{-sY_i} \mid A_i] \, \Psi(s)$ olduğunu göstermek için @thm:corr-harris teoremini kullanın. O zaman Jensen eşitsizliği $-(\ln \Psi)'(s) \ge \mu \, e^{-s(\mu + \Delta)/\mu}$ verir. $0$'dan $s$'ye integral alın, Markov eşitsizliğini $e^{-sX}$'e uygulayın ve $s$'yi seçin.
:::

::: hint exr:jsn-k4-extended
$p \ge n^{-2/5}$ için, büyük $n$'de $3np^2 \ge 4$'tür. Dolayısıyla @ex:jsn-k4 örneğindeki $\Delta$'nın $6\binom{n-4}{2} p^{11}$ terimi baskındır, $\Delta \ge \mu$ ve $\Delta \le 6 n^2 \binom{n}{4} p^{11}$ olur. O zaman $\mu^2/(2\Delta) \ge \binom{n}{4} p / (12 n^2) \ge c n^2 p$ olur. Alt sınır için hiç ayrıtı olmayan çizgeyi kullanın: $p \le 1/2$ için $(1 - p)^{\binom{n}{2}} \ge e^{-n^2 p}$'dir.
:::

::: hint exr:jsn-clique-p
@thm:jsn-clique-tail teoreminin ispatını, $2$ yerine $1/p$ koyarak izleyin. Önce @prop:smm-clique-k0 önermesini ve @lem:smm-clique-variance lemmasının ispatını $f(k) = \binom{n}{k} p^{\binom{k}{2}}$ için yeniden yapın: şimdi $k_0 = 2 \log_{1/p} n - O(\log \log n)$'dir ve $h(i)$, $p^{-\binom{i}{2}}$ çarpanını taşır. Sabitler değişir, ama $\Delta/\mu^2 = O(k^8/n^2)$ ve $\mu \ge n^{3 - o(1)}$ yine geçerlidir.
:::

::: hint exr:jsn-chromatic-p
Alt sınır @exr:jsn-alpha-p alıştırmasından ve $\chi \ge n/\alpha$'dan gelir. Üst sınır için: $G(n, p)$'nin bağımsız kümeleri, dağılımı $G(n, 1 - p)$'ninki olan tümleyeninin klikleridir. $\lfloor n/(\log n)^2 \rfloor$ köşeli her kümede @exr:jsn-clique-p sonucunu $1 - p$ ile uygulayın ve @thm:jsn-chromatic teoreminin ispatını izleyin.
:::

::: hint exr:jsn-bollobas
Rastgele bir $k$-klik ailesi seçin: her kliği $q$ olasılıkla tutun ve tutulan kliklerden iki ya da daha çok ortak köşesi olan her çiftin iki kliğini de çıkarın. Kalan kliklerin beklenen sayısı en az $q\mu - q^2\Delta$'dır. @thm:jsn-clique-tail teoreminin ispatı, $k_0 - 3$ yerine $k_0 - 4$ ile, $\Delta/\mu^2 = O(k^8/n^2)$ ve $\Delta \ge \mu$ verir. $q = \mu/(2\Delta)$ ile beklenen değer $\mu^2/(4\Delta) = \Omega(n^2/k^8)$ olur. Bir ayrıtı değiştirmek $Y$'yi en çok $1$ değiştirir ve $\lambda = \mathbb{E} Y / \sqrt{N}$ ile @cor:expo-graph-lipschitz, $\mathbb{P}(Y = 0) \le e^{-2 (\mathbb{E} Y)^2 / N}$ verir; burada $N = \binom{n}{2}$'dir.
:::

::: hint exr:jsn-laplace
@exr:jsn-lower-tail ipucunu $-(\ln \Psi)'(s) \ge \mu \, e^{-s(\mu + \Delta)/\mu}$'ye kadar izleyin. $0$'dan $s$'ye integral alarak $\ln \Psi(s) \le -\frac{\mu^2}{\mu + \Delta} \big( 1 - e^{-s(\mu + \Delta)/\mu} \big)$ elde edin ve $\Psi(s) \to \mathbb{P}(X = 0)$ olduğundan $s \to \infty$ yapın. Karşılaştırma için $\mu + \Delta \le 2 \max(\mu, \Delta)$'dır.
:::

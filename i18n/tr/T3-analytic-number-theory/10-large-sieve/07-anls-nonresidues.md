---
title: "En küçük karesel kalan olmayanlar"
source: content/T3-analytic-number-theory/10-large-sieve/07-anls-nonresidues.md
source_hash: "d632d1e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek sayı olan bir $p$ asalı için $n_p$, $p$ modülünde karesel kalan olmayan en küçük pozitif sayı olsun. Bu bir asal sayıdır ve $n_p < \sqrt p + 1$'dir (@prop:qres-least-nonresidue). Ne kadar büyük olabilir?

## Tablo

$2, 3, 5, \dots$ asalları bağımsız madenî paralar gibi davranıyorsa $n_p$, bütün $p$ asallarının $2^{-k}$ payı için, $k$. asal olan $p_k$'dir. Tablo, $10^5$'in altındaki, tek sayı olan 9591 asalı sayar.

| $n_p$ | 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 | 31 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $p$ asalları | 4808 | 2408 | 1202 | 602 | 306 | 152 | 65 | 32 | 9 | 6 | 1 |
| $2^{-k} \cdot 9591$ | 4795.5 | 2397.8 | 1198.9 | 599.4 | 299.7 | 149.9 | 74.9 | 37.5 | 18.7 | 9.4 | 4.7 |

$n_p$'nin ortalaması 3.6004'tür. En büyük değer 31'dir ve yalnız $p = 31\,391$ için ortaya çıkar. @fig:anls-nonresidue payları gösterir.

::: figure fig:anls-nonresidue {fig=t3-anls-nonresidue width=0.8}
$10^5$'in altındaki, tek sayı olan asallar arasında, en küçük karesel kalan olmayanı verilen bir sayı olanların payı (dolu noktalar) ve $2^{-k}$ kuvvetleri (kesikli bir çizgi üzerinde halkalar). Düşey ölçek logaritmiktir.
:::

Sabit tutulan bir $k$ için $2^{-k}$ payı bir teoremdir: karesel karşılıklılığa göre koşul, $p$'nin $8 p_2 \cdots p_k$ modülündeki sınıfı üzerine bir koşuldur. Her $\varepsilon > 0$ için $n_p = O_\varepsilon(p^\varepsilon)$ olduğu sanılmaktadır. Büyük elek, istisnaların az olduğunu gösterir; bu, Linnik'in onu ilk kullanışıydı.

## Büyük elek neden uygundur?

$p$, $n_p > y$ olan bir asal olsun. O zaman asal çarpanlarının hepsi en çok $y$ olan sayılar kalandır, dolayısıyla $p$ modülündeki sınıfların *yarısına* hiç uğramazlar. Böyle birçok $p$ varsa elek, böyle sayıların az olduğunu söyler. Ama böyle sayılar çoktur.

::: lemma lem:anls-exceptions
$N \ge 1$ ve $y \ge 1$ gerçek sayılar olsun. $B$, $n_p > y$ olan, tek sayı olan $p \le N$ asallarının sayısı; $\Psi$ ise $y$'nin üstünde asal çarpanı olmayan $n \le N^2$ pozitif tam sayılarının sayısı olsun. O zaman
$$ B \le \frac{2N^2}\Psi . $$ {#eq:anls-exceptions}
:::

::: proof
$\mathcal Z$, bu $\Psi$ tam sayının kümesi olsun. $(0, N^2]$ içindedir. $p$, $B$ asaldan biri olsun. O zaman $y < n_p < p$'dir, dolayısıyla $p$, $\mathcal Z$'nin hiçbir elemanını bölmez. Her eleman $y$'ye kadar asalların bir çarpımıdır ve bunlar $p$ modülünde kalandır. Demek ki $\mathcal Z$, 0 sınıfına ve kalan olmayanların $\frac{p - 1}2$ sınıfına hiç uğramaz. $\nu(p) = \frac{p + 1}2$ ile $\frac{\nu(p)}{p - \nu(p)} = \frac{p + 1}{p - 1} > 1$'dir. Bütün öbür asallar için $\nu = 0$ alın. @thm:anls-sieve teoremini $Q = \lfloor N \rfloor$ ile kullanırız. $L$'de yalnız $q$'nun $B$ asaldan biri olduğu terimleri tutarız, dolayısıyla $L \ge B$ olur. Buradan $\Psi \cdot B \le N^2 + N^2$ elde edilir.
:::

$y$, $N$'nin küçük bir kuvveti olduğunda lemma güçlüdür.

## Büyük asal çarpanı olmayan sayılar

::: lemma lem:anls-smooth
Her $k \ge 2$ tam sayısı için öyle bir $c_k > 0$ sabiti vardır ki bütün $x \ge 1$ gerçek sayıları için, en az $c_k x$ tane $n \le x$ pozitif tam sayısının $x^{1/k}$'nin üstünde asal çarpanı yoktur.
:::

::: proof
$u = x^{1/k}$ olsun ve $\mathcal P$, $u^{1 - 1/k} < p \le u$ olan $p$ asallarının kümesi olsun. İkinci Mertens formülüne göre (@thm:ands-mertens), $\frac1p$'nin $\mathcal P$ üzerinden toplamı $x \to \infty$ iken $-\log(1 - \frac1k) > \frac1k$'ye yakınsar. Demek ki bir $x_k$'nin üstündeki $x$ için bu toplam en az $\frac1{2k}$'dir.

$\mathcal P$'den, sıra önemli olmak ve yinelemelere izin verilmek üzere, $k$ tane $q_1, \dots, q_k$ asalı alın. Çarpımları en çok $u^k = x$'tir ve $u^{k - 1}$'den büyüktür. Her $m \le \frac x{q_1 \cdots q_k}$ pozitif tam sayısı için $n = m q_1 \cdots q_k$ sayısı en çok $x$'tir. Burada $m < u$'dur, dolayısıyla $n$'nin $u$'nun üstünde asal çarpanı yoktur. $t \ge 1$ için $\lfloor t \rfloor \ge \frac t2$ olduğundan bütün $(m, q_1, \dots, q_k)$ sıralı dizilerinin sayısı en az şudur:
$$ \sum_{q_1, \dots, q_k \in \mathcal P} \frac x{2 q_1 \cdots q_k} = \frac x2 \Big( \sum_{p \in \mathcal P} \frac1p \Big)^k \ge \frac x{2(2k)^k} . $$
Aynı $n$ ne sıklıkla ortaya çıkar? Bir $n \le u^k$'nin, $\mathcal P$'den, katlılıklarıyla sayılan en çok $\frac k{1 - 1/k} \le 2k$ asal çarpanı vardır. Demek ki en çok $(2k)^k$ sıralı diziden gelir. $x \ge x_k$ için böyle en az $\frac x{2(2k)^{2k}}$ tane $n$ vardır. $1 \le x < x_k$ için, $c_k \le \frac1{x_k}$ ise $n = 1$ sayısı yeter.
:::

::: theorem thm:anls-linnik (Linnik)
Her $\varepsilon > 0$ için öyle bir $C(\varepsilon)$ sabiti vardır ki bütün $N \ge 1$ için, $N^\varepsilon$'a kadar hiçbir karesel kalan olmayanı bulunmayan, tek sayı olan $p \le N$ asalları en çok $C(\varepsilon)$ tanedir.
:::

::: proof
$\varepsilon \le 1$ olduğunu varsayabiliriz. $k = \lceil \frac2\varepsilon \rceil \ge 2$ ve $x = N^2$ olsun. O zaman $x^{1/k} \le N^\varepsilon$'dur. @lem:anls-smooth gereğince $N^2$'ye kadar en az $c_k N^2$ pozitif tam sayının $N^\varepsilon$'un üstünde asal çarpanı yoktur. Demek ki $y = N^\varepsilon$ ile @lem:anls-exceptions, $B \le \frac2{c_k}$ verir.
:::

Teorem $n_p$'yi $p^\varepsilon$ ile değil, $N^\varepsilon$ ile karşılaştırır. $(\sqrt N, N]$ aralıkları bunu onarır: $n_p > p^\varepsilon$ olan $p \le N$'lerin sayısı, $N \ge 3$ için $O_\varepsilon(\log\log N)$'dir.

::: check chk:anls-nonresidues
1. $n_7$, $n_{23}$ ve $n_{71}$'i bulun.
2. Hangi $p$'ler için $n_p > 3$'tür? 24 modülündeki sınıfları verin.
3. @lem:anls-exceptions ispatı, $\mathcal Z$'nin yalnız bir sınıfa değil, sınıfların yaklaşık yarısına hiç uğramamasını nerede kullanır?
:::

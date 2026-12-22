---
title: İstatistikler ve dağılımları
source: content/D2-combinatorics/03-permutation-statistics/01-pst-statistics.md
source_hash: "02474ebe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir permütasyona pek çok sayı bağlanabilir: devir sayısı, sabit nokta sayısı, inversiyon sayısı. Bu sayıların her biri $[n]$ kümesinin $n!$ permütasyonunu sınıflara ayırır ve sınıfların büyüklükleri bir sayı satırı oluşturur. Bu kısım böyle satırlar için gereken dili, yani üreteç polinomu, ve bölümün ana sorusunu kurar: iki farklı istatistik ne zaman aynı satırı verir?

## İstatistikler

$[n]$ kümesinin bir $w$ permütasyonunu tek satırlı gösterimle yazarız: $w_i = w(i)$ olmak üzere $w = w_1 w_2 \cdots w_n$. $[n]$ kümesinin $n!$ permütasyonunun kümesini $S_n$ ile gösteririz. $w$ permütasyonunun devirleri D1 Bölüm 8'deki devirlerdir (@def:cycle-decomposition).

::: definition def:pst-statistic (Permütasyon istatistiği)
Her $[n]$ kümesinin her $w$ permütasyonuna negatif olmayan bir $\operatorname{st}(w)$ tam sayısı karşılık getiren bir $\operatorname{st}$ fonksiyonuna **permütasyon istatistiği** (permutation statistic) denir. Bu istatistiğin $S_n$ üzerindeki dağılımı, $k = 0, 1, 2, \dots$ için $|\{w \in S_n : \operatorname{st}(w) = k\}|$ sayılarının listesidir. Üreteç polinomu ise şudur:
$$ \sum_{w \in S_n} q^{\operatorname{st}(w)} = \sum_{k \ge 0} |\{w \in S_n : \operatorname{st}(w) = k\}| \, q^k . $$ {#eq:pst-gen-poly}
İki istatistiğin üreteç polinomları aynıysa bu istatistikler $S_n$ üzerinde [aynı dağılımlı]{.idx}dır.
:::

::: lean def:pst-statistic
:::

Üç istatistik devirlerden ve değerlerden gelir:

- $\operatorname{cyc}(w)$, $w$ permütasyonunun devir sayısı;
- $\operatorname{fix}(w)$, [sabit nokta]{.idx}ların, yani $w_i = i$ olan $i$'lerin sayısı;
- $\operatorname{rec}(w)$, $w$ permütasyonunun [rekor]{.idx}larının, yani $i < j$ olan bütün $w_i$ elemanlarından büyük $w_j$ elemanlarının sayısı. Başka kitaplar bunlara soldan sağa maksimumlar der.

Tablo bunları $[3]$ kümesinin altı permütasyonu için verir.

| $w$ | 123 | 132 | 213 | 231 | 312 | 321 |
| --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{cyc}$ | 3 | 2 | 2 | 1 | 1 | 2 |
| $\operatorname{rec}$ | 3 | 2 | 2 | 2 | 1 | 1 |
| $\operatorname{fix}$ | 3 | 1 | 1 | 0 | 0 | 1 |

Üreteç polinomları $\operatorname{cyc}$ ve $\operatorname{rec}$ için $q^3 + 3q^2 + 2q$, $\operatorname{fix}$ için $q^3 + 3q + 2$'dir. Demek ki $\operatorname{cyc}$ ve $\operatorname{rec}$ istatistikleri $S_3$ üzerinde aynı dağılımlıdır ama farklı fonksiyonlardır: $\operatorname{cyc}(231) = 1$ ve $\operatorname{rec}(231) = 2$.

Üreteç polinomu dağılımın tamamını taşır. $q = 1$ noktasında $n!$ değerini verir. $q = 1$ noktasındaki türevi $\sum_w \operatorname{st}(w)$ toplamını verir, dolayısıyla türevin $n!$'e oranı istatistiğin $S_n$ üzerindeki ortalamasıdır. $q = -1$ noktasında ise $\operatorname{st}(w)$ değeri çift olan $w$ sayısı ile tek olan $w$ sayısı arasındaki farkı verir.

## İlk örnek: devirler

@prop:ptn-rising-expansion gereğince $[n]$ kümesinin $k$ devirli permütasyonlarının sayısı $c(n, k)$ Stirling sayısıdır ve şu eşitlik vardır:
$$ \sum_{w \in S_n} q^{\operatorname{cyc}(w)} = \sum_{k} c(n, k) \, q^k = q (q + 1) (q + 2) \cdots (q + n - 1) . $$ {#eq:pst-cycles}
D1'deki ispat $n$'yi devrinden çıkarır. $q + n - 1$ çarpanı şunu söyler: ya $n$ bir sabit noktadır ve bu, bir devir ve $q$ çarpanı ekler ya da $n$ bir devirde öteki $n - 1$ elemandan birini izler ve bu, devir eklemez. Bu bölümün ispatlarının çoğu bu biçimdedir: en büyük harfi ya da son harfi çıkarırlar ve istatistiğin nasıl değiştiğini izlerler.

Rekorların dağılımı da aynıdır ve ispat aynı biçimdedir.

::: example ex:pst-records (Rekorlar)
$\sum_{w \in S_n} q^{\operatorname{rec}(w)} = q (q + 1) \cdots (q + n - 1)$ eşitliğini gösterelim. Son eleman $w_n$'ye bakın. $w_n = n$ ise bu eleman bir rekordur. $w_n < n$ ise rekor değildir, çünkü $n$ ondan önce gelir. Her iki durumda da $w$'nin ilk $n - 1$ yerdeki rekorları $w_1 \cdots w_{n-1}$ dizisinin rekorlarıdır. Şimdi $w_1 \cdots w_{n-1}$ dizisinin değerlerini aynı sırayla $1, \dots, n - 1$ ile değiştirin. Bu [standartlaştırma]{.idx} herhangi iki elemanın sırasını korur, dolayısıyla rekorları da korur. Her $v \in S_{n-1}$ ve her $w_n$ değeri için, $w_n$ ile biten ve standartlaştırılınca $v$ olan tek bir $w$ vardır. Bu yüzden şu eşitlik vardır:
$$ \sum_{w \in S_n} q^{\operatorname{rec}(w)} = (q + n - 1) \sum_{v \in S_{n-1}} q^{\operatorname{rec}(v)} , $$
burada $q$ terimi $w_n = n$ durumundan, $n - 1$ ise diğer değerlerden gelir. Polinomu $q$ olan $S_1$'den başlayan tümevarım çarpımı verir.
:::

Demek ki $\operatorname{cyc}$ ve $\operatorname{rec}$ istatistikleri her $S_n$ üzerinde aynı dağılımlıdır. İki ispat da aynı indirgeme bağıntısını karşılaştırır ama devirleri rekorlara götüren bir dönüşüm vermez. @sec:pst-fundamental-bijection böyle bir dönüşüm verir. Eşleme yoluyla ispat, üreteç polinomlarıyla yapılan ispattan daha fazlasını söyler: çoğu zaman dönüşüm ikinci bir istatistiği de korur.

## Bölümün planı

@fig:pst-opening içindeki açılış resmi, $S_4$ üzerinde inversiyon sayısının dağılımını gösterir. Sonraki kısım, bu dağılımın üreteç polinomunun $(1)(1 + q)(1 + q + q^2) \cdots (1 + q + \dots + q^{n-1})$ çarpımı olduğunu ispatlar. @sec:pst-major-index aynı polinoma sahip ikinci bir istatistikle, majör indeksle, @sec:pst-eulerian ise yeni bir dağılıma sahip bir istatistikle, yani iniş sayısıyla tanıştırır. Bu dağılımın sayıları Euleryen sayılardır. @sec:pst-fundamental-bijection Euleryen sayıları devirler arasında yeniden bulur, @sec:pst-patterns ise bir örüntüden kaçınan permütasyonları sayar.

Bölümün programları `examples/D2/permstat` içindedir. `Distribution(n, st)` fonksiyonu, `examples/D1/permutations` paketinin `NextPermutation` fonksiyonuyla $S_n$ üzerinde dolaşır ve @eq:pst-gen-poly ifadesini `examples/D2/poly` paketinin bir polinomu olarak döndürür. Testler sonucu $n \le 9$ için bölümün formülleriyle karşılaştırır.

::: check chk:pst-statistics
1. $\operatorname{fix}$ istatistiğinin $S_4$ üzerindeki üreteç polinomunu yazın. Katsayıları, $[4]$ kümesinin permütasyonlarını sabit nokta sayısına göre sayar.
2. @eq:pst-cycles eşitliğini kullanarak $[4]$ kümesinin bir permütasyonunun ortalama devir sayısını bulun.
:::

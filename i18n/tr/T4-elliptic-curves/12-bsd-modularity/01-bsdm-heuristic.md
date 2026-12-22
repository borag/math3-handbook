---
title: "Nokta sayımı ve rank"
source: content/T4-elliptic-curves/12-bsd-modularity/01-bsdm-heuristic.md
source_hash: "20b2aeae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$E$, $\mathbb{Q}$ üzerinde, tam sayı katsayılı ve diskriminantı $\Delta$ olan minimal bir Weierstrass denklemiyle verilen bir eliptik eğri olsun. $p \nmid \Delta$ olan bir asal için eğrinin $p$ asalında iyi indirgemesi vardır (@def:tors-good-reduction) ve indirgenmiş eğrinin nokta sayısı için
$$ N_p = \#\tilde{E}(\mathbb{F}_p) = p + 1 - a_p $$
yazarız; burada $a_p$, Bölüm 6'daki Frobenius izidir. Hasse sınırı $|a_p| \le 2\sqrt{p}$ verir (@thm:ecff-hasse), bu yüzden $N_p/p$, $(1 - 1/\sqrt{p})^2$ ile $(1 + 1/\sqrt{p})^2$ arasındadır.

## Birch ve Swinnerton-Dyer çarpımları

$E$ eğrisinin rasyonel noktaları $\tilde{E}(\mathbb{F}_p)$ noktalarına indirgenir. Bu yüzden çok sayıda rasyonel noktası olan bir eğrinin $p$ modülünde, ortalama olarak, $p + 1$'den biraz daha çok noktası olabilir. Birch ve Swinnerton-Dyer bunu makineyle test etti. Bir $X$ sınırı için şu çarpımı oluşturdular:
$$ P_E(X) = \prod_{p \le X, \ p \nmid \Delta} \frac{N_p}{p} . $$ {#eq:bsdm-partial-product}
Her çarpan ortalamada $1$ olsaydı çarpım sınırlı kalırdı. Oysa hesapları şu biçimi gösterdi:
$$ P_E(X) \approx C_E \, (\log X)^r , $$ {#eq:bsdm-heuristic}
burada $r$, $E(\mathbb{Q})$ grubunun rankıdır (@def:mord-rank) ve $C_E$ bir sabittir [@birch1965]. Hiç kimse @eq:bsdm-heuristic bağıntısını herhangi bir eğri için ispatlamadı. Onu bir deney olarak ele alıyoruz ve Kısım 12.3 onu kesin bir sanıya dönüştürüyor.

Bunu Cremona'nın tablolarından alınan dört eğri üzerinde test ederiz [@cremona1997].

| Etiket | Denklem | $\Delta$ | Rank | Burulma alt grubu modülünde $E(\mathbb{Q})$ üreteçleri |
|---|---|---|---|---|
| 11a3 | $y^2 + y = x^3 - x^2$ | $-11$ | 0 | yok; $E(\mathbb{Q})$ grubunun mertebesi 5'tir |
| 37a | $y^2 + y = x^3 - x$ | $37$ | 1 | $(0, 0)$ |
| 389a | $y^2 + y = x^3 + x^2 - 2x$ | $389$ | 2 | $(-1, 1)$, $(0, 0)$ |
| 5077a | $y^2 + y = x^3 - 7x + 6$ | $5077$ | 3 | $(2, 0)$, $(1, 0)$, $(0, 2)$ |

Her diskriminant $\pm$ bir asaldır, bu yüzden her eğrinin tek bir kötü asalı vardır. Ranklar ve üreteçler [@cremona1997] kaynağındakilerdir. Kısım 12.3, listelenen noktaların regülatörlerinin 0 olmadığını, dolayısıyla noktaların bağımsız olduğunu gösterir.

37a için Bölüm 6, $a_2 = -2$, $a_3 = -3$, $a_5 = -2$, $a_7 = -1$ ve $a_{11} = -5$ buldu. Beşi de negatiftir, bu yüzden bu asallar için $N_p > p + 1$ olur ve @eq:bsdm-partial-product çarpımının ilk çarpanları $5/2$, $7/3$, $8/5$, $9/7$ ve $17/11$'dir.

## Çok sayıda asal için a_p hesabı

$X = 10^6$ için, $10^6$'nın altındaki 78498 asalın $a_p$ değerleri gerekir. Legendre sembolleriyle saymak her asal için $O(p \log p)$ işleme mal olur ve Bölüm 6'daki gibi, noktaların mertebeleri çok daha hızlıdır.

::: algorithm alg:bsdm-ap (Bir asal için $a_p$ izi)
Girdi: tam sayı katsayılı minimal bir Weierstrass denklemi; bir $p$ asalı.
1. $p < 1000$ ya da $p \mid \Delta$ ise: noktaları Legendre sembolleriyle sayın (@alg:ecff-count; $p = 2$ için dört $(x, y)$ ikilisini deneyerek) ve $p + 1 - N_p$ döndürün
2. $\mathbb{F}_p$ üzerindeki $y^2 = x^3 - 27c_4x - 54c_6$ modeline geçin
3. $L \gets 1$
4. bu modelin en çok on $P$ noktası için:
5. | Hasse aralığında $MP = O$ olan bir $M$ bulun (@alg:ecff-order)
6. | $d \gets$ $P$ noktasının mertebesi, $M$'den asal çarpanlar atılarak bulunur
7. | $L \gets \operatorname{lcm}(L, d)$
8. | $[p + 1 - 2\sqrt{p}, \, p + 1 + 2\sqrt{p}]$ aralığında $L$'nin tek bir $m$ katı varsa: $p + 1 - m$ döndürün
9. noktaları 1. adımdaki gibi sayın ve $p + 1 - N_p$ döndürün
:::

$p \ge 5$ için 2. adımdaki model $\mathbb{F}_p$ üzerinde $E$'ye izomorftur (Bölüm 2), bu yüzden $N_p$ noktası vardır. Demek ki $N_p$, $L$'nin Hasse aralığındaki bir katıdır. O aralıkta $L$'nin tek bir katı varsa bu kat $N_p$'dir. 9. adıma nadiren ulaşılır. `examples/T4/lseries` paketinin `Trace` fonksiyonu algoritmayı uygular.

`Partial` fonksiyonu çarpımları, duyarlıklarını koruyan logaritma toplamları olarak hesaplar.

::: algorithm alg:bsdm-partial-product (Birch ve Swinnerton-Dyer çarpımları)
Girdi: minimal bir Weierstrass denklemi; $X_1 < X_2 < \dots < X_k$ sınırları.
1. $s \gets 0$, $i \gets 1$
2. her $p \le X_k$ asalı için, artan sırayla:
3. | $i \le k$ ve $p > X_i$ olduğu sürece: $P_E(X_i) = e^s$ değerini kaydedin ve $i \gets i + 1$ yapın
4. | $p \nmid \Delta$ ise: @alg:bsdm-ap ile bulunan $a_p$ için $s \gets s + \log((p + 1 - a_p)/p)$ yapın
5. geriye kalan $X_i$ sınırları için $e^s$ değerini kaydedin
:::


## Sayılar

Program $P_E(X)$ için şu değerleri verir.

| Eğri | Rank | $X = 10^3$ | $X = 10^4$ | $X = 10^5$ | $X = 10^6$ |
|---|---|---|---|---|---|
| 11a3 | 0 | 5.73 | 6.24 | 6.12 | 6.27 |
| 37a | 1 | 45.68 | 74.75 | 92.32 | 107.05 |
| 389a | 2 | 328.6 | 637.9 | 828.0 | 1148.7 |
| 5077a | 3 | 1829.6 | 3096.5 | 6800.7 | 11603.2 |

11a3 için çarpım 6 dolayında kalır, ötekiler ise daha yüksek rank için daha hızlı büyür. $X = 10^3$'ten $X = 10^6$'ya geçerken $\log X$ sayısı iki katına çıkar. O zaman @eq:bsdm-heuristic gereğince $P_E$ yaklaşık $2^r$ katına, yani 1, 2, 4 ve 8 katına çıkmalıdır. Tablo 1.09, 2.34, 3.50 ve 6.34 çarpanlarını gösterir.

@fig:bsdm-opening ile görüldüğü gibi, çarpanlar dalgalanır. Daha kararlı bir ölçü, $(\log\log X, \log P_E(X))$ noktalarının en küçük kareler eğimidir. $10^3$ ile $10^6$ arasında $\log X$'e göre eşit aralıklı 61 sınır için eğimler $-0.027$, $1.042$, $1.970$ ve $3.089$'dur; bunlar ranklara yakındır (@exr:bsdm-compute).

## Bir L-fonksiyonuna doğru

$N_p/p$'yi $a_p$ cinsinden yazın:
$$ \frac{N_p}{p} = 1 - \frac{a_p}{p} + \frac{1}{p} = \bigl(1 - a_p p^{-s} + p^{1 - 2s}\bigr)\Big|_{s = 1} . $$ {#eq:bsdm-np-over-p}
Demek ki $1/P_E(X)$, $(1 - a_p p^{-s} + p^{1 - 2s})^{-1}$ çarpanlarının $s = 1$ noktasındaki bir kısmi çarpımıdır. Bütün asallar üzerinden bu çarpanlar Kısım 12.2'deki L-fonksiyonunu verir. $P_E(X)$, $(\log X)^r$ gibi büyüyorsa $L(E, s)$ fonksiyonu $s = 1$ noktasında sıfır olmalı, sıfırın mertebesi daha büyük $r$ için daha yüksek olmalıdır. Çarpım $s = 1$ noktasında yakınsamaz, bu yüzden bu yalnızca bir yol göstericidir.

::: check chk:bsdm-heuristic
1. $a_{13} = -2$ olan $p = 13$ asalında 37a için $P_E(X)$'in $N_p/p$ çarpanını bulun.
2. 2 asalında iyi indirgemesi olan bir eğri için $N_2/2$ çarpanı hangi değerleri alabilir?
3. $P_E(10^3) = 5$ ve rank 2 ise @eq:bsdm-heuristic, $P_E(10^6)$ için ne öngörür?
:::

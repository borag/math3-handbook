---
title: "Küplerin toplamı"
source: content/S20-sequences-and-series/09-squares-and-cubes/04-sqc-cubes.md
source_hash: "9569e909"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi küpleri toplayalım. İlk $n$ küpün toplamını $C_n = 1^3 + 2^3 + \dots + n^3$ ile gösterelim. İlk toplamlar şunlardır:
$$ C_1 = 1, \quad C_2 = 9, \quad C_3 = 36, \quad C_4 = 100, \quad C_5 = 225. $$
Bunlar $1^2, 3^2, 6^2, 10^2, 15^2$ karelerdir ve $1, 3, 6, 10, 15$ üçgensel sayılardır. Bu yüzden $C_n = T_n^2$ olduğunu tahmin ediyoruz. $T_n = 1 + 2 + \dots + n$ olduğundan tahmin şunu söyler: ilk $n$ küpün toplamı, ilk $n$ sayma sayısının toplamının karesidir. Bunu üç yolla ispatlayacağız.

## Tek sayı satırları

$1, 3, 5, 7, \dots$ tek sayılarını, @fig:sqc-nicomachus içindeki resimdeki gibi, sırasıyla 1, 2, 3, 4, ... sayılık satırlara yazın. Her satırı toplayın. Toplamlar küplerdir.

::: figure fig:sqc-nicomachus {fig=s20-sqc-nicomachus width=0.6}
Tek sayılar $1, 2, 3, 4, 5$ sayılık satırlarda. Satır toplamları $1, 8, 27, 64, 125$'tir, yani $1$ ile $5$ arasındaki sayıların küpleri.
:::

::: proposition prop:sqc-odd-rows (Bir tek sayı satırı)
Her $k \ge 1$ doğal sayısı için, $k^2 - k + 1$ ile $k^2 + k - 1$ arasındaki $k$ tek sayının toplamı $k^3$'tür.
:::

::: proof
$k^2 - k + 1, k^2 - k + 3, \dots, k^2 + k - 1$ sayıları, ortak farkı 2 olan bir [[arithmetic-sequence]] oluşturur. İlk sayıdan son sayıya kadar $\frac{(k^2 + k - 1) - (k^2 - k + 1)}{2} + 1 = k$ terim vardır. @thm:gau-sum gereğince toplam, terim sayısı çarpı ilk ve son terimin ortalamasıdır: $k \cdot \frac{2k^2}{2} = k^3$.
:::

Satırlar aralarında boşluk kalmadan birbirine eklenir. $k$. satırın son sayısı $k^2 + k - 1$'dir ve $k + 1$. satırın ilk sayısı $(k + 1)^2 - (k + 1) + 1 = k^2 + k + 1$'dir, yani bir sonraki tek sayıdır. 1. satır 1'den başlar.

::: theorem thm:sqc-cubes (İlk n küpün toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1^3 + 2^3 + \dots + n^3 = \left(\frac{n(n + 1)}{2}\right)^2 = T_n^2. $$
:::

::: proof
@prop:sqc-odd-rows gereğince $1^3 + 2^3 + \dots + n^3$, ilk $n$ tek sayı satırının toplamıdır. Bu satırlarda $1 + 2 + \dots + n = T_n$ sayı vardır ve satırlar boşluksuz eklendiği için bunlar ilk $T_n$ tek sayıdır. @prop:gau-odd gereğince ilk $m$ tek sayının toplamı $m^2$'dir. $m = T_n$ alınca toplam $T_n^2$ olur.
:::

::: example ex:sqc-cubes-ten (On küp)
$1^3 + 2^3 + \dots + 10^3 = T_{10}^2 = 55^2 = 3025$. 11'den 20'ye kadar olan küplerin toplamı $T_{20}^2 - T_{10}^2 = 210^2 - 55^2 = 44\,100 - 3025 = 41\,075$'tir.
:::

## Tümevarımla bir ispat

Küpler için tümevarım adımı kısadır, çünkü ardışık iki üçgensel sayının toplamı bir tam karedir.

::: proof
İşte @thm:sqc-cubes için ikinci bir ispat. [[induction-base|Başlangıç adımı]]: $1^3 = 1 = T_1^2$. [[induction-step|Tümevarım adımı]]: bir $n \ge 1$ için $C_n = T_n^2$ olduğunu varsayalım. O zaman $C_{n+1} = T_n^2 + (n + 1)^3$ olur ve bunun $T_{n+1}^2$ olduğunu göstermeliyiz. İki kare farkı özdeşliğinden şu eşitlik geçerlidir:
$$ T_{n+1}^2 - T_n^2 = \left(T_{n+1} - T_n\right)\left(T_{n+1} + T_n\right) = (n + 1) \cdot (n + 1)^2 = (n + 1)^3. $$
Burada $T_{n+1} - T_n = n + 1$ merdivenin yeni satırıdır ve @prop:gau-neighbours gereğince $T_n + T_{n+1} = (n + 1)^2$'dir. Böylece $C_{n+1} = T_{n+1}^2$ olur ve tümevarımla teorem her $n \ge 1$ için geçerlidir.
:::

## Çarpımlardan bir kare

Üçüncü bir ispat çarpım tablosunu kullanır. $T_n$'yi kendisiyle çarpın ve parantezleri açın:
$$ T_n^2 = (1 + 2 + \dots + n)(1 + 2 + \dots + n) = \sum_{i=1}^{n} \sum_{j=1}^{n} i\,j. $$
Yani $T_n^2$, $i, j$ için 1'den $n$'ye kadar alınan $i \cdot j$ çarpımlar tablosundaki bütün sayıların toplamıdır. Tabloyu @fig:sqc-times-table içindeki gibi L biçimli parçalara kesin. $k$ numaralı L parçası, $k$. satırın $k$. sütuna kadar olan kısmını ve $k$. sütunun $k$. satırın üstündeki kısmını içerir.

::: figure fig:sqc-times-table {fig=s20-sqc-times-table width=0.42}
1'den 5'e kadar sayıların çarpım tablosu, beş L parçasına kesilmiş. 3 numaralı L parçası $3, 6, 9$ ve $6, 3$ sayılarını içerir, bunların toplamı 27'dir.
:::

$k$ numaralı L parçasının satır kısmı $k \cdot 1 + k \cdot 2 + \dots + k \cdot k = k\,T_k$, sütun kısmı $1 \cdot k + 2 \cdot k + \dots + (k - 1) \cdot k = k\,T_{k-1}$'dir. @prop:gau-neighbours gereğince toplamı $k\left(T_k + T_{k-1}\right) = k \cdot k^2 = k^3$ olur. Bütün tablo $n$ L parçasının toplamıdır, bu yüzden $T_n^2 = 1^3 + 2^3 + \dots + n^3$ olur.

Aynı kesim alanlarla da işe yarar. @fig:sqc-gnomon-square içindeki resimde kenarı $T_4 = 10$ olan bir kare dört L parçasına kesilmiştir ve $k$ numaralı L parçasının genişliği $k$'dir. $k$ numaralı L parçası kenarı $k$ olan $k$ kareden oluşur, bu yüzden alanı $k \cdot k^2 = k^3$'tür. Çift bir $k$ için $k$ kareden biri iki yarıya kesilir ve bu iki yarı L'nin köşesinde buluşur.

::: figure fig:sqc-gnomon-square {fig=s20-sqc-gnomon-square width=0.42}
Kenarı $1 + 2 + 3 + 4 = 10$ olan bir kare, genişlikleri 1, 2, 3, 4 olan L parçalarına kesilmiş. Genişliği $k$ olan L parçası, kenarı $k$ olan $k$ kare içerir. Böylece $10^2 = 1^3 + 2^3 + 3^3 + 4^3$ olur.
:::

## Küpler ve toplamların kareleri

Teorem, $1, 2, \dots, n$ sayılarının küplerinin toplamının, bu sayıların toplamının karesi olduğunu söyler. Bu, $1, 2, \dots, n$ sayılarının bir özelliğidir. Toplamlar için genel bir kural değildir.

::: pitfall pit:sqc-cube-rule (Küp kuralı bir toplam kuralı değildir)
Tom, $2^3 + 3^3 + 4^3$ toplamını $(2 + 3 + 4)^2 = 81$ diye hesaplar. Oysa $8 + 27 + 64 = 99$'dur. $\sum k^3 = \left(\sum k\right)^2$ kuralı, toplam 1'den başlayıp $n$'ye kadar her doğal sayıyı aldığında geçerlidir. Başka sayılar için geçerli değildir, tıpkı @pit:sig-product kutusundaki çarpımların toplamı kuralı gibi. Tom toplamı $C_4 - C_1 = 100 - 1 = 99$ diye yazabilir.
:::

::: check chk:sqc-cubes
1. $1^3 + 2^3 + \dots + 20^3$ toplamını hesaplayın.
2. @fig:sqc-nicomachus içindeki 7. satırı hangi tek sayılar oluşturur? Toplamlarının $7^3$ olduğunu kontrol edin.
3. $\sum_{k=6}^{10} k^3$ toplamını hesaplayın.
4. $C_n$ her $n$ için bir kare midir? $P_n$ için de öyle midir?
:::

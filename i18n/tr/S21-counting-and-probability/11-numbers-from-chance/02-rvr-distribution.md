---
title: "Rastgele değişkenin tablosu"
source: content/S21-counting-and-probability/11-numbers-from-chance/02-rvr-distribution.md
source_hash: "ebb58239"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok soruda hangi çıktının gerçekleştiğini bilmemiz gerekmez. Yalnızca rastgele değişkenin her değerinin ne kadar olası olduğunu bilmemiz yeterlidir. Bu olasılıklar kısa bir tabloya sığar.

## Dağılım

::: definition def:rvr-distribution (Olasılık dağılımı) {lean="none: the school form of the law of a random variable with finitely many values, PMF.map in Mathlib"}
$X$, birbirinden farklı $x_1, x_2, \dots, x_k$ değerlerini alan bir rastgele değişken olsun. $X$'in **olasılık dağılımı**, bu değerlerin ve onların olasılıkları olan $P(X = x_1), P(X = x_2), \dots, P(X = x_k)$ sayılarının listesidir.
:::

Dağılımı çoğu zaman iki satırlı bir tablo olarak yazarız ya da her $x$ değerinin üzerine $P(X = x)$ yüksekliğinde bir sütun koyarak bir sütun grafiği olarak çizeriz. @ex:rvr-coins örneğindeki dört madenî para için tura sayısı $X$, 16 çıktının $\binom{4}{k}$ tanesinde $k$ değerini alır:

| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X = x)$ | $\frac{1}{16}$ | $\frac{4}{16}$ | $\frac{6}{16}$ | $\frac{4}{16}$ | $\frac{1}{16}$ |

1, 4, 6, 4 ve 1 payları, Pascal üçgeninin 4. satırıdır.

::: example ex:rvr-dice-table (İki zarın toplamı)
İki zarın toplamı $S$, 2'den 12'ye kadar olan değerleri alır. $s$ değeri, iki sayısı da 1'den 6'ya kadar olan $(r, s - r)$ çıktılarından gelir. $s \le 7$ için bunlardan $s - 1$ tane, $s \ge 7$ için $13 - s$ tane vardır. Buna göre şu eşitlik geçerlidir:
$$ P(S = s) = \frac{6 - |s - 7|}{36} \quad \text{koşul: } s = 2, 3, \dots, 12. $$
@fig:rvr-dice sütunları gösterir. Sütunlar $\frac{1}{36}$'den $s = 7$ için $\frac{6}{36}$'ya kadar yükselir, sonra yine alçalır.
:::

::: figure fig:rvr-dice {fig=s21-rvr-dice width=0.8}
İki zarın toplamının dağılımı. Sütunların yükseklikleri $\frac{1}{36}, \frac{2}{36}, \dots, \frac{6}{36}, \dots, \frac{1}{36}$ olur ve grafik 7 toplamına göre simetriktir.
:::

::: theorem thm:rvr-sum-one (Olasılıkların toplamı 1'dir)
$X$, birbirinden farklı $x_1, \dots, x_k$ değerlerini alan bir rastgele değişken olsun. O zaman her $P(X = x_i)$ en az 0'dır ve şu eşitlik geçerlidir:
$$ P(X = x_1) + P(X = x_2) + \dots + P(X = x_k) = 1. $$
:::

::: proof
Her $\omega$ çıktısı tam olarak bir $X(\omega)$ değeri verir, bu yüzden $\{X = x_1\}, \dots, \{X = x_k\}$ olaylarının tam olarak birinin içindedir. Yani bu olaylar ayrıktır ve birleşimleri $\Omega$'dır. Toplama kuralına (@thm:eql-model-rules) göre olasılıklarının toplamı $P(\Omega) = 1$'dir. Her olasılık, aynı teoremle en az 0'dır.
:::

Teorem her tablo için bir kontrol verir: olasılıkların toplamı 1 olmalıdır. Ayrıca eksik kalan tek bir olasılığı diğerlerinden bulmamızı da sağlar.

::: example ex:rvr-aces (İki kartta as sayısı)
Karıştırılmış 52 kartlık bir desteden iki kart çekiliyor. $A$, as sayısı olsun. Eş olasılıklı $\binom{52}{2} = 1326$ kart çifti vardır. As içermeyen bir çift, diğer 48 karttan 2 kart seçmektir, yani böyle $\binom{48}{2} = 1128$ çift vardır. İki as içeren bir çift, 4 asın içinden 2 as seçmektir ve $\binom{4}{2} = 6$ yolla yapılır. Bir as içeren bir çift için $4 \cdot 48 = 192$ seçim vardır. Buna göre

| $a$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $P(A = a)$ | $\frac{1128}{1326}$ | $\frac{192}{1326}$ | $\frac{6}{1326}$ |

Kontrol: $1128 + 192 + 6 = 1326$.
:::

## Dağılımdan olasılıklar

$X \ge 3$ ya da “$X$ çifttir” gibi bir olayın olasılığı, olayı gerçekleştiren değerlerin olasılıklarının toplamıdır. Dört madenî para için $P(X \ge 3) = \frac{4}{16} + \frac{1}{16} = \frac{5}{16}$ ve $P(X \text{ çift}) = \frac{1 + 6 + 1}{16} = \frac{1}{2}$ bulunur. İki zarın toplamı için $P(S \le 4) = \frac{1 + 2 + 3}{36} = \frac{1}{6}$ olur.

::: example ex:rvr-max (Büyük olan sayı)
İki zar için $M$, iki sayıdan büyük olan olsun ve $M(r, r) = r$ olsun. $M \le m$ olayı iki sayının da en çok $m$ olduğunu söyler, bu yüzden $m^2$ çıktısı vardır. $M = m$ olayı, $M \le m$ olayından $M \le m - 1$ olayı çıkarılarak elde edilir. Buna göre şu eşitlik geçerlidir:
$$ P(M = m) = \frac{m^2 - (m - 1)^2}{36} = \frac{2m - 1}{36} \quad \text{koşul: } m = 1, \dots, 6. $$
Olasılıklar $\frac{1}{36}, \frac{3}{36}, \frac{5}{36}, \frac{7}{36}, \frac{9}{36}$ ve $\frac{11}{36}$ olur ve payların toplamı $36$'dır.
:::

::: pitfall pit:rvr-same (Aynı tablo, farklı rastgele değişkenler)
Dört madenî para için tura sayısı $X$ ile yazı sayısı $Y = 4 - X$ aynı tabloya sahiptir: ikisi de her $k$ değerini $\binom{4}{k}/16$ olasılıkla alır. Ama $X$ ve $Y$ farklı rastgele değişkenlerdir. TTTT çıktısında $X = 4$ ve $Y = 0$ olur. Bir dağılım, her değerin ne kadar olası olduğunu söyler. Hangi çıktının hangi değeri verdiğini söylemez ve iki rastgele değişkenin birbirine nasıl bağlı olduğunu da söylemez.
:::

::: check chk:rvr-distribution
1. Bir zar iki kez atılıyor ve $N$, altı gelen atışların sayısıdır. $N$'nin dağılım tablosunu yapın ve olasılıkların toplamının 1 olduğunu kontrol edin.
2. $X$ rastgele değişkeni 1, 2, 3 ve 4 değerlerini 0.1, 0.3, 0.4 ve $p$ olasılıklarıyla alıyor. $p$'yi ve $P(X \ge 2)$'yi bulun.
3. @ex:rvr-dice-table örneğindeki tabloyu kullanarak $P(S \text{ asal sayı})$ değerini bulun.
4. İki zar için $L$, iki sayıdan küçük olan olsun. $m = 1, \dots, 6$ için önce $P(L \ge m)$'yi, sonra $P(L = m)$'yi bulun.
:::

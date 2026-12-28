---
title: "Binom formülü"
source: content/S21-counting-and-probability/12-binomial-distribution/02-bdi-formula.md
source_hash: "054595b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zarın 4 kez atılmasında tam olarak 2 kez altı gelme olasılığı nedir? $1001$ dizisinin olasılığı, @ex:bdi-sequence örneğine göre $\frac{25}{1296}$ olur. Ama iki altı başka yerlerde de gelebilir ve her yer başka bir dizi verir. 2 altı gelme olasılığını bulmak için bu dizileri sayarız.

## Dizileri saymak

$k$ başarı içeren $n$ sonuçluk bir dizi, başarıların bulunduğu $k$ yerin kümesiyle belirlenir. Bu yüzden böyle dizilerin sayısı, $n$ yerin $k$ elemanlı alt kümelerinin sayısına eşittir. Bu sayı, @def:cmb-combination tanımındaki [[binomial-coefficient-school|binom katsayısı]] $\binom{n}{k}$ olur. @fig:bdi-sequences, $n = 4$ için 16 diziyi gösterir.

::: figure fig:bdi-sequences {fig=s21-bdi-sequences width=0.95}
4 denemenin 16 dizisi, başarı sayısı $k$'ya göre sütunlara ayrılmış. Sütunlarda $\binom{4}{k} = 1, 4, 6, 4, 1$ dizi vardır. Altı gelmesinin başarı sayıldığı bir zar için, $k$ sütunundaki her dizinin olasılığı $\left(\frac{1}{6}\right)^k \left(\frac{5}{6}\right)^{4-k}$ olur. Son satır her sütunun toplam olasılığını verir.
:::

::: theorem thm:bdi-formula (Binom formülü)
$X$, başarı olasılığı $p$ olan $n$ Bernoulli denemesindeki başarı sayısı olsun ve $q = 1 - p$ olsun. O zaman $k = 0, 1, \dots, n$ için şu eşitlik geçerlidir:
$$ P(X = k) = \binom{n}{k} p^k q^{n-k}. $$
:::

::: proof
$X = k$ olayı, $k$ başarı içeren dizilerin kümesidir. Bu dizilerden $\binom{n}{k}$ tane vardır ve farklı diziler farklı çıktılardır, bu yüzden bu olaylar ayrıktır. @thm:bdi-sequence gereğince her birinin olasılığı $p^k q^{n-k}$ olur. $\binom{n}{k}$ tane eşit olasılığı toplayın.
:::

::: definition def:bdi-binomial (Binom dağılımı) {lean="none: the school form of PMF.binomial for n trials with the success probability p"}
@thm:bdi-formula ile verilen dağılım, $n$ ve $p$ parametreli **binom dağılımı**dır. Bunu $\operatorname{Bin}(n, p)$ ile gösteririz ve $X$'in $\operatorname{Bin}(n, p)$ dağılımına sahip olduğunu söyleriz.
:::

::: example ex:bdi-four (Dört atışta altılar)
Bir zarı 4 kez atın ve $X$ altı gelme sayısı olsun. O zaman $X$, $\operatorname{Bin}(4, \frac{1}{6})$ dağılımına sahiptir ve şu eşitlik geçerlidir:
$$ P(X = k) = \binom{4}{k} \frac{5^{4-k}}{6^4} = \binom{4}{k} \frac{5^{4-k}}{1296}. $$

| $k$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X = k)$ | $\frac{625}{1296}$ | $\frac{500}{1296}$ | $\frac{150}{1296}$ | $\frac{20}{1296}$ | $\frac{1}{1296}$ |

Paylar toplanınca $625 + 500 + 150 + 20 + 1 = 1296$ olur. İki altı, $\frac{150}{1296} \approx 0.116$ olasılıkla gelir. Bu, tek bir $1001$ dizisinin olasılığının altı katıdır.
:::

::: example ex:bdi-free-throws (Baştaki soru)
$p = 0.7$ olan 10 serbest atış için şu sonuç çıkar:
$$ P(X = 7) = \binom{10}{7} (0.7)^7 (0.3)^3 = 120 \cdot 0.0823543 \cdot 0.027 \approx 0.267. $$
Oyuncunun en az 8 atışı sayıya çevirme olasılığı $P(X = 8) + P(X = 9) + P(X = 10) \approx 0.233 + 0.121 + 0.028 = 0.383$'tür.
:::

## Olasılıkların toplamı 1'dir

Dağılımın adı, Bölüm 5'teki binom teoreminden gelir. $P(X = k)$ sayıları, $(q + p)^n$ açılımının terimleridir.

::: theorem thm:bdi-sum-one (Toplam 1'dir)
Her $n \ge 1$ ve $0 \le p \le 1$ olan her $p$ için şu eşitlik geçerlidir:
$$ \sum_{k=0}^{n} \binom{n}{k} p^k q^{n-k} = 1. $$
:::

::: proof
@thm:bnt-binomial teoreminde $a = q$ ve $b = p$ alın:
$$ \sum_{k=0}^{n} \binom{n}{k} q^{n-k} p^k = (q + p)^n = 1^n = 1. $$
:::

$p = \frac{1}{2}$ için her terim $\binom{n}{k} \frac{1}{2^n}$'dir ve teorem, @prop:bnt-row-sum önermesindeki gibi, Pascal üçgeninin $n$. satırının toplamının $2^n$ olduğunu bir kez daha söyler.

## En az ve en çok

Birçok soru en az ya da en çok $k$ başarı ister. Formülün terimlerini toplayın ya da diğer tarafın terimleri daha azsa tümleyen kuralını kullanın.

::: example ex:bdi-pepys (Altı, on iki ve on sekiz zar)
Hangisi en olasıdır: 6 zarla en az bir altı, 12 zarla en az iki altı ya da 18 zarla en az üç altı? Her durumda altı gelme sayısının ortalaması istenen sayıdır. 6 zarla şu sonuç çıkar:
$$ P(X \ge 1) = 1 - \left(\frac{5}{6}\right)^6 \approx 0.665. $$
12 zarla tümleyen, 0 ya da 1 altı gelmesidir:
$$ P(X \ge 2) = 1 - \left(\frac{5}{6}\right)^{12} - 12 \cdot \frac{1}{6} \left(\frac{5}{6}\right)^{11} \approx 1 - 0.112 - 0.269 = 0.619. $$
18 zarla, üç terimli aynı işlem yaklaşık 0.597 verir. Demek ki ilk bahis en iyisidir. Samuel Pepys bu soruyu Isaac Newton'a sordu ve Newton bu cevabı verdi [@mosteller1965].
:::

::: pitfall pit:bdi-coefficient (Unutulan katsayı)
4 atışta 2 altı gelme olasılığı $\left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^2 = \frac{25}{1296}$ değildir. Bu sayı, $1100$ gibi tek bir dizinin olasılığıdır. “2 altı” olayının $\binom{4}{2} = 6$ dizisi vardır, bu yüzden olasılığı $\frac{150}{1296}$ olur. $p^k q^{n-k}$ ifadesini kullanmadan önce başarıların yerlerinin sabit olup olmadığını sorun.
:::

::: check chk:bdi-formula
1. Beş madenî para atılıyor. Tam olarak 3 tura gelme olasılığını ve en az 1 tura gelme olasılığını bulun.
2. Bir testte 8 soru var ve bir öğrenci her cevabı 0.9 olasılıkla, birbirinden bağımsız olarak biliyor. 8 cevabın hepsini bilme olasılığını ve en az 7 tanesini bilme olasılığını bulun.
3. $\operatorname{Bin}(3, 0.4)$ için tabloyu yapın ve olasılıkların toplamının 1 olduğunu kontrol edin.
4. $(q + p)^3$ ifadesini açın ve dört teriminin $\operatorname{Bin}(3, p)$ dağılımının dört olasılığı olduğunu gösterin.
:::

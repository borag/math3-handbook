---
title: Alıştırmalar
source: content/S21-counting-and-probability/05-binomial-expansion/exercises.md
source_hash: "f548b943"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bnt-expand {level=1}
Açın: (a) $(x + 1)^4$, (b) $(x - 2)^4$, (c) $(2 + y)^5$.
:::

::: exercise exr:bnt-six {level=1}
Pascal üçgeninin 6. satırını yazın ve $(a + b)^6$ ile $(a - b)^6$ ifadelerini açın.
:::

::: exercise exr:bnt-coefficients {level=1}
Bulun: (a) $(x + 3)^7$ açılımında $x^4$'ün katsayısını, (b) $(1 - 2x)^6$ açılımında $x^2$'nin katsayısını.
:::

::: exercise exr:bnt-third {level=1}
$(x - 2)^{10}$ açılımının üçüncü terimini bulun.
:::

::: exercise exr:bnt-estimate-two {level=1}
Bir açılımın ilk terimlerini kullanarak $1.01^8$ ve $0.98^5$ değerlerini on binde birler basamağına yuvarlayarak tahmin edin. Sonra hesap makinesiyle kontrol edin.
:::

::: exercise exr:bnt-hundred-one {level=1}
Hesap makinesi kullanmadan, binom teoremiyle $101^4$ ve $1001^3$ değerlerini hesaplayın.
:::

::: exercise exr:bnt-no-x {level=2}
Şu açılımlarda $x$ içermeyen terimi bulun: (a) $\left(x + \frac{1}{x}\right)^8$, (b) $\left(2x - \frac{1}{x^2}\right)^6$.
:::

::: exercise exr:bnt-plus-minus {level=2}
$(a + b)^4 + (a - b)^4$ ifadesini sadeleştirin. Sonra hesap makinesi kullanmadan $\left(\sqrt{2} + 1\right)^4 + \left(\sqrt{2} - 1\right)^4$ değerini bulun.
:::

::: exercise exr:bnt-find-n {level=2}
(a) $(1 + x)^n$ açılımında $x^2$'nin katsayısı 45'tir. $n$ sayısını bulun. (b) $(1 + 2x)^n$ açılımında $x$'in katsayısı 24'tür. $n$ sayısını ve $x^2$'nin katsayısını bulun.
:::

::: exercise exr:bnt-middle {level=2}
$\left(x - \frac{1}{x}\right)^{10}$ açılımının ortadaki terimini bulun.
:::

::: exercise exr:bnt-largest {level=2}
$(1 + x)^{15}$ açılımında hangi katsayılar en büyüktür? Değerlerini bulun.
:::

::: exercise exr:bnt-three {level=2}
$\sum_{k=0}^{n} \binom{n}{k} 2^k = 3^n$ eşitliğini binom teoremiyle ispatlayın. Sonra $n$ öğrencinin her birine kırmızı, beyaz ya da mavi bir rozet verme yollarını sayarak ispatlayın.
:::

::: exercise exr:bnt-odd-committee {level=2}
Bir kulübün 10 üyesi var. Bu kulüp, tek sayıda üyesi olan kaç kurul oluşturabilir?
:::

::: exercise exr:bnt-two-chairs {level=3}
Her $n \ge 2$ için $\sum_{k=2}^{n} k(k - 1) \binom{n}{k} = n(n - 1) 2^{n-2}$ eşitliğini bir sayımla ispatlayın.
:::

::: exercise exr:bnt-thousand {level=3}
$1.01^{1000}$ sayısı 1000'den büyük müdür? Hesap makinesi kullanmadan karar verin.
:::

::: exercise exr:bnt-divisible {level=3}
Her $n \ge 1$ doğal sayısı için $6^n - 1$ sayısının 5'e ve $9^n - 1$ sayısının 8'e bölünebildiğini binom teoremiyle ispatlayın.
:::

::: exercise exr:bnt-last-digits {level=3}
Hesap makinesi kullanmadan $11^{10}$ ve $9^{10}$ sayılarının son iki rakamını bulun.
:::

::: exercise exr:bnt-vandermonde {level=4}
$m, n, r$ sayıları $r \le m$ ve $r \le n$ olan doğal sayılar olsun. $(1 + x)^m (1 + x)^n = (1 + x)^{m+n}$ eşitliğinin iki yanında $x^r$ teriminin katsayılarını karşılaştırın ve şunu ispatlayın:
$$ \sum_{k=0}^{r} \binom{m}{k} \binom{n}{r - k} = \binom{m + n}{r}. $$
$m$ kadın ve $n$ erkek arasından $r$ kişilik bir kurul seçerek ikinci bir ispat verin. Sonra $\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$ olduğunu gösterin.
:::

::: exercise exr:bnt-root-three {level=4}
Her $n \ge 1$ için $\left(2 + \sqrt{3}\right)^n + \left(2 - \sqrt{3}\right)^n$ sayısının çift bir doğal sayı olduğunu ispatlayın. Buradan $\left(2 + \sqrt{3}\right)^n$ sayısının bir doğal sayıdan biraz küçük olduğu sonucunu çıkarın ve $n = 5$ için bu doğal sayıyı bulun.
:::

## Konuşalım

1. 11'in kuvvetleri Pascal üçgeninin 4. satıra kadar olan satırlarını gösterir. 101'in kuvvetleri ise onları, $101^2 = 10201$ gibi, iki rakamlık bloklar olarak gösterir. Bu yöntem hangi satıra kadar işe yarar? Neden?
2. Bu bölüm binom teoremini iki kez ispatlıyor: dizgileri sayarak ve tümevarımla. Hangi ispat formülü hatırlamanıza daha çok yardım ediyor? Uzunluğu 3 olan dizgilerle sayma ispatını bir arkadaşınıza anlatın.
3. Bir arkadaşınız “üs parantezin içine girer” diyerek $(a + b)^2 = a^2 + b^2$ yazıyor. Onu ikna etmek için sayılarla hangi örneği ve hangi resmi kullanırsınız?

Proje: $1.05^n \approx 1 + 0.05n + \frac{n(n - 1)}{2} 0.05^2$ tahmini, binom teoreminin ilk üç terimini kullanır. $n = 1, 2, \dots, 20$ için tahmini ve hesap makinesinden gelen değeri gösteren bir tablo yapın. Hangi $n$ değerinden sonra tahminin hatası $\%1$'den fazladır? $n \ge 3$ için tahminin neden her zaman gerçek değerden küçük olduğunu açıklayın.

---
title: "Aritmetik dizinin toplamı"
source: content/S20-sequences-and-series/03-gauss-sum/03-gau-arith-series.md
source_hash: "e0f76264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büttner'in sınıfı bir aritmetik seri toplamak zorundaydı ve sayılar 1'den 100'e kadar olmak zorunda değildi. Bu kısımda herhangi bir [[arithmetic-sequence|aritmetik dizinin]] [[sequence-term|terimlerini]] toplayacağız. İki satırla kısa yol burada da işe yarıyor.

## Bir dizinin toplamları

::: definition def:gau-first-terms (İlk $n$ terimin toplamı)
$a_1, a_2, a_3, \dots$ bir [[number-sequence|dizi]] olsun. Şu toplama **ilk n terimin toplamı** denir:
$$ S_n = a_1 + a_2 + \dots + a_n. $$
Yani $S_1 = a_1$, $S_2 = a_1 + a_2$, $S_3 = a_1 + a_2 + a_3$ ve böyle devam eder. Bu toplamlar yeni bir dizi oluşturur: $S_1, S_2, S_3, \dots$. Her terimi iki toplamdan geri bulabilirsiniz: $S_n$ içinde $a_n$ terimi var, $S_{n - 1}$ içinde yok. Bu yüzden $n \ge 2$ için $a_n = S_n - S_{n - 1}$ olur.
:::

$1, 2, 3, \dots$ dizisinin toplamları, @sec:gau-triangular kısmındaki 1, 3, 6, 10, ... üçgensel sayılarıdır.

::: definition def:gau-arith-series (Aritmetik seri)
$3 + 5 + 7 + \dots + 13$ gibi, bir aritmetik dizinin terimlerinin toplamına **aritmetik seri** denir. Okul kitapları bu toplama dizinin ilk $n$ teriminin toplamı der ve $S_n$ ile gösterir. Bu bölümde serinin bir son terimi vardır. Son terimi olmayan bir toplamın ne anlama geldiğini Bölüm 10 sorar.
:::

## İki formül

@fig:gau-bars, $3, 5, 7, 9, 11, 13$ dizisini çubuklar olarak gösteriyor. Baş aşağı çevrilmiş bir kopya üstüne tam oturur. O zaman her sütunun yüksekliği $3 + 13 = 16$ olur, çünkü çubuklar 2'şer artar, kopya ise 2'şer azalır. Böylece iki çubuk takımı $6 \cdot 16 = 96$ karelik bir dikdörtgeni doldurur ve toplam $\frac{96}{2} = 48$ olur.

::: figure fig:gau-bars {fig=s20-gau-bars width=0.85}
$3, 5, 7, 9, 11, 13$ çubukları koyu, baş aşağı çevrilmiş kopyası açık renkte. 6 sütunun her birinin yüksekliği $3 + 13 = 16$'dır, bu yüzden $2S_6 = 6 \cdot 16$ ve $S_6 = 48$ olur.
:::

::: theorem thm:gau-sum (Aritmetik serinin toplamı)
$a_1, a_2, \dots$, ortak farkı $d$ olan bir aritmetik dizi olsun. Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ S_n = \frac{n(a_1 + a_n)}{2} = \frac{n\left(2a_1 + (n - 1)d\right)}{2}. $$
:::

::: proof
Terimler $a_k = a_1 + (k - 1)d$ biçimindedir. Toplamı düz ve ters sırayla yazın:
$$ S_n = a_1 + a_2 + \dots + a_n, \qquad S_n = a_n + a_{n - 1} + \dots + a_1. $$
$k$. sütunda $a_k$ ve $a_{n + 1 - k}$ vardır ve şu eşitlik sağlanır:
$$ a_k + a_{n + 1 - k} = a_1 + (k - 1)d + a_1 + (n - k)d = 2a_1 + (n - 1)d = a_1 + a_n. $$
Böylece $n$ sütunun her birinin toplamı $a_1 + a_n$ olur ve $2S_n = n(a_1 + a_n)$ elde ederiz. İkinci biçim için ilkinde $a_n = a_1 + (n - 1)d$ yazın.
:::

İlk ve son terimi biliyorsanız birinci biçimi, ilk terimi ve ortak farkı biliyorsanız ikinci biçimi kullanın. $a_1 = 1$ ve $d = 1$ için iki biçim de @prop:gau-first-n içindeki $\frac{n(n + 1)}{2}$ formülünü verir.

@prop:gau-first-n kullanan ikinci bir ispat da var. Her terim, $a_1$ ile her biri $d$ olan adımların toplamıdır:
$$ S_n = n a_1 + d\left(0 + 1 + 2 + \dots + (n - 1)\right) = n a_1 + d \cdot \frac{(n - 1)n}{2}. $$
Bu yine ikinci biçimdir.

## Terimlerin aritmetik ortalaması

Birinci formülü $n$'ye bölün: $n$ terimin [[mean|aritmetik ortalaması]] $\frac{S_n}{n} = \frac{a_1 + a_n}{2}$ olur. Yani bütün terimlerin ortalaması, ilk ve son terimin ortalamasıdır. @fig:gau-balance nedenini gösteriyor. Terimler, ortalamanın iki yanında, ona eşit uzaklıklarda, çiftler hâlinde durur, bu yüzden uzaklıklar birbirini götürür. Sözle söylersek, toplam terim sayısı çarpı ilk ve son terimin ortalamasıdır.

::: figure fig:gau-balance {fig=s20-gau-balance width=0.85}
$4, 7, 10, 13, 16, 19, 22$ terimleri nokta olarak. Kesikli çizgi $\frac{4 + 22}{2} = 13$ ortalamasındadır. İlk ve son terim ondan 9, ikinci ve sondan ikinci terim 6 uzaktadır ve böyle sürer. Toplam $7 \cdot 13 = 91$'dir.
:::

::: example ex:gau-seats (Bir tiyatrodaki koltuklar)
Bir tiyatroda 30 sıra var. 1. sırada 20 koltuk var ve her sırada, önündeki sıradan 2 koltuk fazla var. Kaç koltuk var?

Sıralar, $a_1 = 20$ ve $d = 2$ olan bir aritmetik dizi oluşturur. Son sırada $a_{30} = 20 + 29 \cdot 2 = 78$ koltuk vardır. Böylece tiyatroda $\frac{30(20 + 78)}{2} = 15 \cdot 98 = 1470$ koltuk vardır.
:::

## Önce terimleri sayın

Her formül terim sayısı $n$'yi ister. Onu dikkatle sayın. Bölüm 2'de, $a_1$'den $a_n$'ye dizinin $n - 1$ adım attığını gördünüz. Yani $n = \frac{a_n - a_1}{d} + 1$.

::: example ex:gau-count ($5 + 8 + 11 + \dots + 95$ toplamı)
Adım 3'tür. 5'ten 95'e dizi 90 artar, bu da $\frac{90}{3} = 30$ adımdır. Yani dizide $30 + 1 = 31$ terim vardır ve toplam $\frac{31(5 + 95)}{2} = 1550$ olur.

Aynı şekilde, 7'nin iki basamaklı katları $14, 21, \dots, 98$'dir. Bunlar $\frac{98 - 14}{7} = 12$ adım atar, yani 13 tanedir ve toplamları $\frac{13(14 + 98)}{2} = 728$ olur.
:::

::: pitfall pit:gau-steps (Adımlar terim değildir)
Ayşe şöyle yazıyor: “3'er 3'er 5'ten 95'e kadar $\frac{95 - 5}{3} = 30$ terim vardır, bu yüzden toplam $\frac{30 \cdot 100}{2} = 1500$ olur.” O terimleri değil, adımları saydı. 30 aralığı olan bir çitte 31 direk vardır. Kuralı kısa bir örnekte deneyin: 3'er 3'er 5'ten 11'e kadar 5, 8, 11 olmak üzere 3 terim vardır, ama yalnızca 2 adım vardır.
:::

## Toplamlar ikinci dereceden bir kuralı izler

@thm:gau-sum içindeki ikinci biçimi açın:
$$ S_n = \frac{d}{2} n^2 + \left(a_1 - \frac{d}{2}\right) n. $$
Yani sabit $p$ ve $q$ sayılarıyla $S_n = pn^2 + qn$ olur. Kural $n$'ye göre ikinci derecedendir ve sabit terimi yoktur. Karşıtı da doğrudur.

::: proposition prop:gau-quadratic (İkinci dereceden kurallı toplamlar)
$p$ ve $q$ sayı olsun. Bir dizinin toplamları her $n \ge 1$ için $S_n = pn^2 + qn$ ise dizi aritmetiktir ve $a_1 = p + q$, adım $d = 2p$'dir.
:::

::: proof
Önce $a_1 = S_1 = p + q$. $n \ge 2$ için şu eşitlik geçerlidir:
$$ a_n = S_n - S_{n - 1} = pn^2 + qn - p(n - 1)^2 - q(n - 1) = 2pn - p + q. $$
Bu, $n = 1$ için de $a_1 = p + q$ verir. O zaman her $n$ için $a_{n + 1} - a_n = 2p(n + 1) - 2pn = 2p$ olur, yani dizi $2p$ adımlı aritmetik bir dizidir.
:::

Örneğin $S_n = 3n^2 + n$ ise $a_1 = 4$, $d = 6$ ve dizi $4, 10, 16, \dots$ olur. Kontrol edin: $S_2 = 3 \cdot 4 + 2 = 14 = 4 + 10$.

::: example ex:gau-largest (Toplam ne zaman en büyüktür?)
$19, 17, 15, \dots$ dizisinde $a_1 = 19$ ve $d = -2$'dir. Toplamları şudur:
$$ S_n = \frac{n\left(38 - 2(n - 1)\right)}{2} = n(20 - n) = 20n - n^2. $$
Terimler $a_{10} = 1$'e kadar pozitif, $a_{11} = -1$'den başlayarak negatiftir. Yani toplamlar $S_{10}$'a kadar artar, sonra azalır. En büyük toplam $S_{10} = 10 \cdot 10 = 100$'dür. $S_{20} = 0$ olduğu için 20 terim, $19 + (-19)$ gibi çiftler hâlinde birbirini götürür. @fig:gau-parabola toplamları bir parabol üzerinde noktalar olarak gösteriyor.
:::

::: figure fig:gau-parabola {fig=s20-gau-parabola width=0.85}
$19, 17, 15, \dots$ dizisinin $n = 1$ ile 21 arasındaki $S_n = 20n - n^2$ toplamları. Noktalar $y = 20x - x^2$ parabolü üzerindedir. En büyük toplam $S_{10} = 100$'e kadar yükselir, $S_{20} = 0$'a geri düşer ve 0'ın altına iner.
:::

::: check chk:gau-arith-series
1. $2 + 6 + 10 + \dots + 98$ toplamını bulun.
2. Bir aritmetik dizide $a_1 = 7$ ve $d = 4$'tür. $S_{20}$'yi bulun.
3. Bir dizinin toplamları $S_n = 2n^2 + 5n$'dir. $a_1$, $d$ ve $a_{10}$'u bulun.
4. $12, 17, 22, \dots, 497$ dizisinde kaç terim vardır?
:::

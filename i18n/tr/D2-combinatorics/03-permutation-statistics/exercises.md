---
title: Alıştırmalar
source: content/D2-combinatorics/03-permutation-statistics/exercises.md
source_hash: "6a046f57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pst-small-stats {level=1}
$31524$, $2413$ ve $54321$ permütasyonları için $\operatorname{inv}$, $\operatorname{des}$, $\operatorname{maj}$, $\operatorname{exc}$, $\operatorname{cyc}$ ve $\operatorname{rec}$ değerlerini bulun.
:::

::: exercise exr:pst-lehmer-codes {level=1}
1. $3412$ ve $54321$ permütasyonlarının Lehmer kodlarını bulun.
2. @alg:pst-lehmer algoritmasını $(1, 2, 0, 0)$ ve $(3, 1, 1, 0, 0)$ kodlarına uygulayın ve sonuçların inversiyon sayılarını @eq:pst-inv-code eşitliğiyle kontrol edin.
:::

::: exercise exr:pst-eulerian-five {level=1}
1. Euleryen üçgenin 5 numaralı satırını hesaplayın ve elemanlarının toplamının $5!$ olduğunu kontrol edin.
2. Tam olarak bir inişi olan bir permütasyon, bir $k$ yerine kadar artar ve $k + 1$ yerinden itibaren yine artar. Böyle bir permütasyonu ilk $k$ değerinin kümesinin belirlediğini gösterin ve $A(n, 2) = 2^n - n - 1$ sonucunu çıkarın.
:::

::: exercise exr:pst-distributions {level=1 compute=true}
`examples/D2/permstat` içindeki `Distribution` fonksiyonunu kullanarak $S_5$ ve $S_6$ üzerinde $\operatorname{inv}$, $\operatorname{maj}$ ve $\operatorname{des}$ dağılımlarını yazdırın. İlk ikisini @eq:pst-inversion-gf eşitliğiyle, üçüncüsünü @fig:pst-eulerian-triangle içindeki resimle karşılaştırın.
:::

::: exercise exr:pst-inverse-inversions {level=2 lean=true}
Her $w$ permütasyonu için $\operatorname{inv}(w^{-1}) = \operatorname{inv}(w)$ olduğunu, $w$'nin inversiyonları ile $w^{-1}$'in inversiyonları arasında bir eşleme kurarak gösterin. $w \mapsto w^{-1}$ dönüşümü, @fig:pst-inversion-diagram içindeki resimde $w$'nin grafiğine ne yapar?
:::

::: lean exr:pst-inverse-inversions
:::

::: exercise exr:pst-average-inversions {level=2}
$\operatorname{inv}(w)$ değerinin $w \in S_n$ üzerinden ortalamasının $n (n - 1)/4$ olduğunu iki yolla gösterin.

1. Sabit bir $i < j$ yer çifti için, her $w$ permütasyonunu $w_i$ ve $w_j$ değerlerinin yerleri değiştirilmiş permütasyonla eşleyin.
2. @sec:pst-statistics kısmındaki gibi, @eq:pst-inversion-gf eşitliğinin türevini $q = 1$ noktasında alın.
:::

::: exercise exr:pst-sign-sum {level=2 lean=true}
@eq:pst-inversion-gf ve @eq:pst-macmahon eşitliklerinde $q = -1$ koyun. $n \ge 2$ için $[n]$ kümesinin çift permütasyonlarının sayısının tek permütasyonlarının sayısına eşit olduğu ve majör indeksi çift sayı olan permütasyonların sayısının majör indeksi tek sayı olanların sayısına eşit olduğu sonucunu çıkarın.
:::

::: lean exr:pst-sign-sum
:::

::: exercise exr:pst-des-gf {level=2 compute=true}
@eq:pst-eulerian-rec bağıntısının şu bağıntıya denk olduğunu gösterin:
$$ A_n(x) = n x \, A_{n-1}(x) + x (1 - x) \, A_{n-1}'(x) \qquad (n \ge 2) . $$
$A_4(x)$'i bu yolla $A_3(x) = x + 4x^2 + x^3$'ten hesaplayın ve $n \le 10$ için $A_n(x)$'i `examples/D2/poly` paketinin polinomlarıyla `EulerianRow` fonksiyonuna karşı kontrol edin.
:::

::: exercise exr:pst-squares {level=2}
1. @thm:pst-eulerian-gf teoremini kullanarak $\sum_m m^2 x^m$ ve $\sum_m m^3 x^m$ serilerini kesir olarak yazın ve ikincisinde $x^3$'ün katsayısını kontrol edin.
2. Birincisini $1/(1 - x)$ ile çarpın ve @prop:gf-negative-powers önermesini kullanarak $1^2 + 2^2 + \dots + m^2 = \binom{m+2}{3} + \binom{m+1}{3}$ olduğunu gösterin.
:::

::: exercise exr:pst-avoiders-four {level=2}
1. $[4]$ kümesinin $132$ örüntüsünden kaçınan 14 permütasyonunu listeleyin.
2. @thm:pst-avoid-132 teoreminden sonra verilen eşlemeye göre $3412$ permütasyonunun Dyck yolunu bulun.
:::

::: exercise exr:pst-last-letter {level=3}
Her $k \in [n]$ için $\operatorname{inv}$ ve $\operatorname{maj}$ istatistiklerinin, $w_n = k$ olan $w \in S_n$ permütasyonlarının kümesi üzerinde aynı dağılımlı olduğunu gösterin. $k = n$ için ortak polinomu bulun.
:::

::: exercise exr:pst-foata-inverse {level=3}
1. @thm:pst-foata teoreminin ispatındaki adımlarla $F^{-1}(2143)$ ve $F^{-1}(534126)$ değerlerini hesaplayın ve $\operatorname{maj}(F^{-1}(u)) = \operatorname{inv}(u)$ eşitliğini kontrol edin.
2. Bir geri adımın @alg:pst-foata algoritmasının bir ileri adımını geri aldığını, aynı blokları bulduğunu kontrol ederek gösterin.
:::

::: exercise exr:pst-worpitzky-induction {level=3}
@thm:pst-worpitzky teoremini, kelime sayımını kullanmadan, @eq:pst-eulerian-rec bağıntısından başlayarak $n$ üzerinde tümevarımla ispatlayın. Şu özdeşliği kullanın:
$$ x \binom{x + k - 1}{n - 1} = k \binom{x + k - 1}{n} + (n - k) \binom{x + k}{n} . $$
:::

::: exercise exr:pst-k-excedances {level=3}
$\operatorname{exc}(w) = k - 1$ olan $w \in S_n$ permütasyonlarının sayısına $E(n, k)$ deyin. @thm:stirling-first-recurrence teoreminin ispatındaki gibi $n$'yi $[n - 1]$ kümesinin bir permütasyonunun devirlerine ekleyerek $E(n, k)$ sayısının @eq:pst-eulerian-rec bağıntısını doğrudan sağladığını ispatlayın. Bu, $E(n, k) = A(n, k)$ eşitliğinin ikinci bir ispatını verir.
:::

::: exercise exr:pst-maj-q-binomial {level=4 source=macmahon1917}
$W(n, k)$, $k$ tane 1 ve $n - k$ tane 0'dan oluşan kelimelerin kümesi olsun. Bir $u$ kelimesinin bir inversiyonu, $u_i > u_j$ olan bir $i < j$ çiftidir; kelimenin inişleri ve majör indeksi permütasyonlardaki gibi tanımlanır. $[m]_q! = \prod_{j=1}^{m} (1 + q + \dots + q^{j-1})$ yazın.

1. $\sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} = [n]_q! / ([k]_q! \, [n - k]_q!)$ olduğunu gösterin.
2. $\operatorname{maj}$ istatistiğinin $W(n, k)$ üzerindeki polinomunun da aynı olduğunu gösterin.

Bölüm 4 bu polinomları, yani Gauss binom katsayılarını inceler.
:::

::: exercise exr:pst-foata-words {level=4 source=foata1968}
@alg:pst-foata algoritmasını yinelenen harfler içeren kelimelere genişletin: 5. ve 6. adımlarda $x$ harfine eşit bir harf, $x$'ten küçük sayılır. Bu dönüşümün, herhangi bir kelimenin yeniden dizilişleri üzerinde $\operatorname{inv}(F(u)) = \operatorname{maj}(u)$ koşulunu sağlayan bir eşleme olduğunu gösterin. $1122$ kelimesinin altı yeniden dizilişi üzerinde $\operatorname{inv}$ ve $\operatorname{maj}$ istatistiklerinin ikisinin de dağılımının $1, 1, 2, 1, 1$ olduğunu elle kontrol edin.
:::

::: exercise exr:pst-avoid-1342 {level=4 compute=true source=bona1997}
1. `Contains` fonksiyonunu kullanarak $n \le 8$ için $S_n$ içinde $1342$ örüntüsünden kaçınanları sayın.
2. $132$ örüntüsünden kaçınan her permütasyonun $1342$ örüntüsünden de kaçındığını, dolayısıyla $|\operatorname{Av}_n(1342)| \ge C_n$ olduğunu gösterin.
3. Bóna, $|\operatorname{Av}_n(1342)|^{1/n} \to 8$ olduğunu ispatladı. 1. maddedeki ardışık sayıların oranlarını hesaplayın. Bu oranlar 8'e yakın mı?
:::

::: exercise exr:pst-simion-schmidt {level=4 source=simion1985}
$w$ permütasyonunun bir soldan sağa minimumu, kendinden önceki bütün elemanlardan küçük olan bir elemandır. $\operatorname{Av}_n(123)$ içindeki bir permütasyonu ve ayrıca $\operatorname{Av}_n(132)$ içindeki bir permütasyonu, soldan sağa minimumlarının yerlerinin ve değerlerinin belirlediğini gösterin. Buradan $\operatorname{Av}_n(123)$ kümesinden $\operatorname{Av}_n(132)$ kümesine bir eşleme çıkarın ve böylece $|\operatorname{Av}_n(123)| = C_n$ olduğunu gösterin.
:::

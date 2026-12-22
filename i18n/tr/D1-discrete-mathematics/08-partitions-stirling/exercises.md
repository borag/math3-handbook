---
title: Alıştırmalar
source: content/D1-discrete-mathematics/08-partitions-stirling/exercises.md
source_hash: "95df497a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ptn-small-stirling {level=1}
1. $[4]$ kümesinin iki bloklu 7 bölüntüsünü ve üç bloklu 6 bölüntüsünü, çubuklu kelimeler olarak listeleyin. @fig:ptn-set-partitions ile karşılaştırın.
2. @fig:ptn-stirling-triangle içindeki 8. satırı hesaplayın ve toplamının $B_8 = 4140$ olduğunu kontrol edin.
:::

::: exercise exr:ptn-small-bell {level=1}
1. Bell üçgeninin 7. satırını hesaplayın ve $B_7$ ile $B_8$ değerlerini okuyun.
2. $B_6$ değerini @eq:ptn-bell-rule ve $B_0, \dots, B_5$ ile hesaplayın.
3. Beş dizelik bir şiirin kaç kafiye düzeni vardır? Bunların kaçı tam olarak iki kafiye kullanır?
:::

::: exercise exr:ptn-cycle-notation {level=1}
1. $2\,3\,1\,5\,4$ ve $6\,5\,4\,3\,2\,1$ permütasyonlarını standart biçimde devirlerle yazın.
2. $[6]$ kümesinin $(1\,5\,2)(3\,6)(4)$ permütasyonunu bir kelime olarak yazın.
3. @fig:ptn-cycles içindeki $\sigma$ için $\sigma^{-1}$ ve $\sigma^2$ permütasyonlarını kelime olarak ve devirlerle yazın.
:::

::: exercise exr:ptn-conjugates {level=1}
1. $6 + 4 + 1$, $3 + 3 + 3$ ve $5 + 1 + 1 + 1 + 1$ bölüntülerinin eşleniklerini bulun.
2. 6 ve 9 sayılarının kendine eşlenik bütün bölüntülerini bulun.
:::

::: exercise exr:ptn-falling-powers {level=2}
1. @eq:ptn-powers ile $x^4$ ifadesini azalan faktöriyellerin toplamı olarak yazın.
2. $\sum_{j=0}^{m-1} j^4$ toplamını $m$'nin azalan faktöriyellerinin toplamı olarak bulmak için @thm:hockey-stick teoremini kullanın. Sonucu $m = 4$ için kontrol edin.
3. @eq:ptn-powers eşitliğini, @eq:ptn-second-rule ve $x \cdot x^{\underline{k}} = x^{\underline{k+1}} + k \, x^{\underline{k}}$ eşitliğinden yola çıkarak $n$ üzerinden tümevarımla yeniden ispatlayın.
:::

::: exercise exr:ptn-one-cycle {level=2}
1. $n \ge 1$ için $c(n, 1) = (n - 1)!$ olduğunu iki yoldan gösterin: @eq:ptn-first-rule ile ve uzunluğu $n$ olan tek bir devri standart biçimde yazma yollarını sayarak.
2. $n \ge 1$ için $c(n, n - 1) = \binom{n}{2}$ ve $S(n, n - 1) = \binom{n}{2}$ olduğunu sayarak gösterin.
3. $n \ge 2$ için $c(n, n - 2) = 2\binom{n}{3} + 3\binom{n}{4}$ olduğunu gösterin.
:::

::: exercise exr:ptn-second-column {level=2}
1. $n \ge 1$ için $S(n, 2) = 2^{n-1} - 1$ olduğunu @eq:ptn-second-rule ile tümevarımla ispatlayın.
2. $n \ge 2$ için $c(n, 2) = (n - 1)! \bigl( 1 + \frac12 + \dots + \frac{1}{n-1} \bigr)$ olduğunu ispatlayın. @eq:ptn-first-rule eşitliğini $(n - 1)!$ ile bölün.
3. Her iki formülü $n = 5$ için tablolarla kontrol edin.
:::

::: exercise exr:ptn-parts-small {level=2}
1. $n \ge 2$ için $p_{n-1}(n) = 1$ ve $n \ge 4$ için $p_{n-2}(n) = 2$ olduğunu ispatlayın.
2. $n \ge 2m$ iken $p_{n-m}(n) = p(m)$ olduğunu ispatlayın. Diyagramın her satırından bir hücre çıkarın.
3. $n \le 12$ için $p_3(n)$ değerlerini @eq:ptn-parts-rule ile hesaplayın ve $n^2/12$ sayısına en yakın tam sayıyla karşılaştırın.
:::

::: exercise exr:ptn-no-singletons {level=2}
$N_n$, $[n]$ kümesinin bir elemanlı bloğu olmayan bölüntülerinin sayısı olsun ve $N_0 = 1$ olsun.

1. $n \le 5$ için $N_n$ değerlerini blok büyüklüklerini listeleyerek hesaplayın. Bir şiirin beş dizesi var ve her dize en az bir başka dizeyle kafiyeli. Bu şiirin kaç kafiye düzeni olabilir?
2. $B_n = \sum_{j=0}^{n} \binom{n}{j} N_{n-j}$ olduğunu gösterin. Önce bir elemanlı blokları seçin.
:::

::: exercise exr:ptn-compute {level=2 compute=true}
`examples/D1/stirling` paketini kullanın ya da büyük tam sayılarla kendi programınızı yazın.

1. $n \le 10$ için $S(n, k)$ ve $c(n, k)$ üçgenlerini yazdırın. Satır toplamlarının $B_n$ ve $n!$ olduğunu kontrol edin.
2. $B_n \ge 2^{64}$ olan en küçük $n$ değerini ve $c(n, 2) \ge 2^{64}$ olan en küçük $n$ değerini bulun.
3. $n \le 100$ için $B_n$ değerlerini 2 ve 3 modülünde hesaplayın. Her dizinin en küçük periyodunu bulun.
:::

::: exercise exr:ptn-lean {level=2 lean=true}
Mathlib'de sonlu bir `α` tipinin bir permütasyonu `σ : Equiv.Perm α` ile gösterilir ve `σ.cycleType : Multiset ℕ`, `σ` permütasyonunun uzunluğu en az 2 olan devirlerinin uzunluklarından oluşan çoklu kümedir. Mathlib sabit noktaları dışarıda bırakır. $S(n, k)$ ve $c(n, k)$ sayıları `Nat.stirlingSecond n k` ve `Nat.stirlingFirst n k` ile gösterilir.

1. `Equiv.Perm.card_fixedPoints` teoremi `Fintype.card (Function.fixedPoints σ) = Fintype.card α - σ.cycleType.sum` der. Bu bölümdeki devir tipini `σ.cycleType` ve `Fintype.card α` değerlerinden nasıl elde edeceğinizi açıklayın. Bunu @fig:ptn-cycles içindeki $\sigma$ için yapın.
2. `(1 : Equiv.Perm (Fin 5)).cycleType = 0` eşitliğini `Equiv.Perm.cycleType_one` ile ispatlayın ve ne anlama geldiğini söyleyin.
3. @thm:stirling-second-recurrence teoremini `Nat.stirlingSecond_succ_succ` ile Lean'de yazın ve `Nat.stirlingSecond 6 3 = 90` ile `Nat.stirlingFirst 5 2 = 50` eşitliklerini ispatlayın.
4. `Equiv.Perm.isConj_iff_cycleType_eq` teoremi, $\sigma$ ve $\tau$ permütasyonlarının devir tipinin aynı olmasının, bir $\pi$ permütasyonu için $\tau = \pi \sigma \pi^{-1}$ olmasıyla denk olduğunu söyler. Bir yönü kâğıt üzerinde ispatlayın: $\tau = \pi \sigma \pi^{-1}$ ise ve $(a_1 \; \cdots \; a_\ell)$, $\sigma$'nın bir devri ise, $(\pi(a_1) \; \cdots \; \pi(a_\ell))$ da $\tau$'nun bir devridir.
:::

::: lean exr:ptn-lean
:::

::: exercise exr:ptn-stirling-binomial {level=3}
1. $S(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} S(j, k)$ eşitliğini sayarak ispatlayın. $n + 1$ elemanının bulunduğu bloğa bakın.
2. $c(n + 1, k + 1) = \sum_{j=0}^{n} \binom{n}{j} (n - j)! \, c(j, k)$ eşitliğini aynı yolla ispatlayın.
3. İlk özdeşliği $k$ üzerinden toplayın ve @eq:ptn-bell-rule ile karşılaştırın.
:::

::: exercise exr:ptn-at-most {level=3}
1. $n$ sayısının tam olarak $k$ parçalı bölüntüleri ile $n - k$ sayısının en çok $k$ parçalı bölüntüleri arasında bir birebir eşleme verin.
2. @eq:ptn-parts-series eşitliğini bu birebir eşlemeden, @thm:conjugate-partition teoreminin 3. maddesinden ve @eq:gf-partitions-at-most eşitliğinden yeniden çıkarın.
3. $n$ sayısının $k$ farklı parçalı bölüntülerinin sayısının, $n - \binom{k}{2}$ sayısının $k$ parçalı bölüntülerinin sayısına eşit olduğunu ispatlayın.
:::

::: exercise exr:ptn-self-conjugate {level=3}
$n$ sayısının kendine eşlenik bölüntülerinin sayısının, $n$ sayısının, parçaları birbirinden farklı tek sayılar olan bölüntülerinin sayısına eşit olduğunu ispatlayın. @ex:ptn-self-conjugate içindeki kancaları kullanın: simetrik bir diyagramın $(i, i)$ hücresinin kancası, $j \ge i$ için $(i, j)$ hücreleri ile $j \ge i$ için $(j, i)$ hücrelerinden oluşan kümedir. Sonucu $n = 8$ ve $n = 12$ için kontrol edin.
:::

::: exercise exr:ptn-cycle-types {level=3}
$\sum_i i \, m_i = n$ olacak biçimde $m_1, m_2, \dots, m_n \ge 0$ olsun.

1. Her $i$ için uzunluğu $i$ olan $m_i$ devri bulunan $[n]$ permütasyonlarının sayısının şu olduğunu ispatlayın:
$$ \frac{n!}{\prod_{i} i^{m_i} \, m_i!} . $$
Devirleri sabit bir parantez düzeninde yazın ve uzunluğu $n$ olan bir kelimeyi yerleştirin.
2. $n = 4$ için beş devir tipini listeleyin, her birini sayın ve sayıların toplamının $4! = 24$ olduğunu kontrol edin.
3. Bir düzensiz sıralama (@def:derangement), $m_1 = 0$ olan bir permütasyondur. $n = 4$ için bu tipler üzerinden madde 1'deki sayıları toplayın ve toplamın $D_4 = 9$ olduğunu kontrol edin.
:::

::: exercise exr:ptn-dobinski {level=4 source=dobinski1877}
Bu alıştırma G. Dobiński'nin şu formülünü ispatlar [@dobinski1877]:
$$ B_n = \frac{1}{e} \sum_{m \ge 0} \frac{m^n}{m!} . $$
Alıştırma, N1 Analiz'deki $e = \sum_{m \ge 0} \frac{1}{m!}$ serisini ve iki yakınsak serinin terim terim toplanabileceği olgusunu kullanır.

1. Her $k \ge 0$ için $\sum_{m \ge 0} \frac{m^{\underline{k}}}{m!} = e$ olduğunu gösterin.
2. @eq:ptn-powers eşitliğinde $x = m$ koyun, $m!$ ile bölün ve $m$ üzerinden toplayın. Sonucun $e \sum_k S(n, k)$ olduğunu gösterin.
3. Formülü $n = 5$ için serinin 30 terimiyle sayısal olarak kontrol edin.
4. $B_n$ sayısının, ortalaması 1 olan Poisson dağılımının $n$. momenti $\sum_m m^n \, \frac{e^{-1}}{m!}$ olduğunu gösterin. Bu dağılımın 1. ve 2. mertebeden momentlerini formülden bulun.
:::

## Konuşalım

- $S(n, k)$, $c(n, k)$ ve $p_k(n)$ için indirgeme bağıntılarının hepsi tek bir sorudan doğar: son elemana ya da en küçük parçaya ne olur? Aynı soruyla çözülen dördüncü bir sayım bulun.
- $[n]$ kümesinin bir bölüntüsünün blok büyüklüklerinden oluşan bir listesi vardır ve bu liste $n$ sayısının bir tam sayı bölüntüsüdür. $n$ sayısının hangi tam sayı bölüntüleri en çok küme bölüntüsünden gelir? $n = 6$ için deneyin.
- @prop:powers-by-falling-factorials önermesinin ispatı bir polinom özdeşliğini yalnızca pozitif tam sayılarda kontrol eder. Matematikte, bütün sayılar hakkındaki bir önermenin tam sayılardan çıktığı başka nerelere rastlarsınız?
- On iki katlı yolda hangi hücrelerin kapalı bir formülü, hangilerinin yalnızca bir indirgeme bağıntısı ya da tablosu var? Bu, soruların kendileri hakkında bir şey söylüyor mu?
- Bir dükkân etiketsiz kutular satıyor. Bu bölümün dört hücresinin her biri için günlük hayattan bir soru bulun.

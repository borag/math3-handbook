---
title: Aritmetik dizi içermeyen kümeler
source: content/N16-ergodic-theory/11-multiple-recurrence/01-fmr-opening.md
source_hash: "2ef89b00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \ge 1$ olmak üzere $a, a + n, a + 2n$ biçimindeki üç sayı, üç terimli bir aritmetik dizi oluşturur. Ortadaki, öbür ikisinin ortalamasıdır. Herhangi üçü aritmetik dizi oluşturmayacaksa $1, \dots, 9$ sayılarından kaçını seçebiliriz? Beş olur: $\{1, 2, 4, 8, 9\}$. Altı olmaz. $N = 1, 2, \dots, 9$ için en büyük kümelerin eleman sayıları $1, 2, 2, 3, 4, 4, 4, 4, 5$'tir. Bu sayıyı $r_3(N)$, $k$ terimli aritmetik diziler için olanını da $r_k(N)$ ile gösteririz.

@fig:fmr-opening, $N \le 27$ için $r_3(N)$'yi gösterir. $N = 27$ için en büyük kümelerin $11$ elemanı vardır. $r_3(N) / N$ oranı $1$'den $\frac{11}{27}$'ye iner. Bu oran $0$'a mı yakınsar, yoksa bütün $N$'ler için aynı pozitif sayının üstünde mi kalır? Aynı soru her $k$ için anlamlıdır.

## İki yoğunluk

Soruyu sonsuz kümeler için sormak üzere, bir kümenin tam sayılar içindeki oranına ihtiyacımız var.

::: definition def:fmr-density (Üst yoğunluklar)
$E \subseteq \mathbb{Z}$ olsun. $E$ için **üst yoğunluk** (upper density) şudur:
$$ \overline{d}(E) = \limsup_{N \to \infty} \frac{\lvert E \cap \{1, \dots, N\} \rvert}{N} . $$ {#eq:fmr-upper-density}
$E$ için **üst Banach yoğunluğu** (upper Banach density) şudur:
$$ d^*(E) = \lim_{N \to \infty} \; \max_{M \in \mathbb{Z}} \frac{\lvert E \cap [M, M + N) \rvert}{N} . $$ {#eq:fmr-banach-density}
:::

$\lvert E \cap [M, M + N) \rvert$ sayısının $M$ üzerinden alınan maksimumu $s_N$ alt toplamsaldır: $s_{N + N'} \le s_N + s_{N'}$, çünkü uzunluğu $N + N'$ olan bir aralık iki parçaya ayrılır. Fekete lemması (@lem:bkh-fekete) gereğince limit vardır ve $\frac{s_N}{N}$ sayılarının infimumudur. Özel olarak
$$ \overline{d}(E) \le d^*(E) \le 1 . $$ {#eq:fmr-two-densities}
Birinci yoğunluk $1$'de başlayan aralıklara, ikincisi bütün aralıklara bakar.

::: example ex:fmr-blocks (Uzun bloklar)
$E$, $m \ge 1$ olmak üzere $[m^3, m^3 + m]$ aralıklarının birleşimi olsun (@fig:fmr-density). Her aralıkta $m + 1$ tam sayı vardır. $m^3 \le N < (m+1)^3$ ise
$$ \lvert E \cap \{1, \dots, N\} \rvert \le \sum_{j=1}^{m} (j + 1) = \frac{m(m + 3)}{2} \le 2 m^2 \le 2 N^{2/3} . $$
Demek ki $\overline{d}(E) = 0$'dır. Ama $E$ her uzunlukta blok içerir, dolayısıyla $d^*(E) = 1$'dir.
:::

::: figure fig:fmr-density {fig=n16-fmr-density width=0.95}
@ex:fmr-blocks içindeki küme, $N = 400$'e kadar. Üstte: bloklar. Altta: $E$'nin $\{1, \dots, N\}$ içindeki oranı ve bütün $E$ kümesi için, uzunluğu $N$ olan en iyi aralıktaki oran; bu ikincisi $1$'dir.
:::

@ex:fmr-blocks içindeki kümede her uzunlukta aritmetik dizi vardır, çünkü her uzunlukta blok vardır. Demek ki burada kümenin birkaç yerdeki büyüklüğü yeterlidir. Bunun her zaman yeterli olup olmadığını soruyoruz.

## Erdős ve Turán'ın sorusu

1936'da Erdős ve Turán $r_3(N)$'yi inceledi [@erdosturan1936]. Gowers'ın aktardığına göre, yoğunluğu pozitif olan tam sayı kümelerinin her uzunlukta aritmetik dizi içerdiği sanısını ortaya attılar [@gowers2001, Kısım 1]. Van der Waerden teoremi (@thm:prc-vdw), her sonlu boyamanın bir renginin uzun aritmetik diziler içerdiğini söyler, ama hangi renk olduğunu söylemez. Sanı, bunun yoğunluğu en büyük olan renk için doğru olduğunu söyler. Roth bunu üç terim için [@roth1953], Szemerédi de bütün uzunluklar için ispatladı [@szemeredi1975].

Bu bölüm Szemerédi teoremini eksiksiz ispatlar: *$d^*(E) > 0$ olan bir $E$ tam sayılar kümesi her uzunlukta aritmetik dizi içerir* (@thm:fmr-szemeredi). @eq:fmr-two-densities gereğince, $\overline{d}(E) > 0$ ise varsayım sağlanır. İspat Furstenberg'indir [@furstenberg1977]. $E$'yi bir sistemde ölçüsü pozitif olan bir $A$ kümesine, $E$ içindeki bir aritmetik diziyi de $A$'nın, $n, 2n, \dots, (k-1)n$ zamanlarında $A$'ya geri gelen bir noktasına çevirir. Bütün bu dönüşler için aynı $n$ gerekir; buna **çoklu tekrarlama** (multiple recurrence) denir. Poincaré teoremi (@thm:prc-poincare) tek dönüşlü durumdur.

::: pitfall pit:fmr-infinite (Sonsuz aritmetik dizi yok)
Pozitif yoğunluk, sonsuz bir aritmetik dizi vermez. $a, n \ge 1$ olmak üzere her $a, a + n, a + 2n, \dots$ aritmetik dizisinden bir sayıyı pozitif tam sayılardan çıkarın. Sayılabilir sayıda aritmetik dizi vardır. $i$-inci dizi için $2^i$'den büyük bir sayı seçebiliriz ve geriye kalanın yoğunluğu yine $1$ olur.
:::

::: check chk:fmr-opening
1. $\{1, 2, 3, 4\}$ içinde üç terimli aritmetik dizi içermeyen, üç elemanlı bir küme bulun. Neden $r_3(5) \ge 4$'tür?
2. Çift sayıların iki yoğunluğu nedir? Negatif tam sayılar için bunlar nedir?
3. $d^*(E) = 1$ olsun. $E$'nin her uzunlukta blok içerdiğini ispatlayın.
:::

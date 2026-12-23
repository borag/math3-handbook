---
title: "Furstenberg'in çoklu tekrarlama teoremi"
source: content/N16-ergodic-theory/11-multiple-recurrence/index.md
source_hash: "642c0c60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1, \dots, N$ sayılarından olabildiğince çoğunu seçin, ama seçtiklerinizin hiçbir üçü bir aritmetik dizi oluşturmasın. $N = 27$ için en iyi seçimde $11$ sayı vardır. Seçilen sayıların oranı $0$'a yakınsamak zorunda mıdır, üç terim için ve başka her uzunluk için? Szemerédi bunu 1975'te ispatladı [@szemeredi1975]. İki yıl sonra Furstenberg bunu, ölçü koruyan bir sistemde bir kümenin dönüşleriyle yeniden ispatladı [@furstenberg1977].

Bu bölüm cildin dönüm noktasıdır. Furstenberg'in ispatını eksiksiz verir. Yalnızca üç terimi isteyen okurlar @sec:fmr-roth kısmından sonra durabilir.

::: figure fig:fmr-opening {fig=n16-fmr-opening width=0.95 panels=2}
$\{1, \dots, N\}$ kümesinin üç terimli aritmetik dizi içermeyen alt kümelerinin en büyük eleman sayısı $r_3(N)$. Solda: $N \le 27$ için değerler. Sağda: değerin arttığı her $N$ için en büyük kümelerden biri.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tam sayılar kümesinin üst yoğunluğunu ve üst Banach yoğunluğunu hesaplamak;
- bir tam sayılar kümesini bir sisteme, bir aritmetik diziyi de bir çoklu dönüşe çevirmek;
- çoklu tekrarlamayı kompakt sistemler için, zayıf karıştırıcı sistemler için ve üç terim durumunda bütün sistemler için ispatlamak;
- bir genişlemenin ne zaman zayıf karıştırıcı ya da kompakt olduğunu söylemek ve çoklu tekrarlamanın iki türden genişlemede de yukarıya geçtiğini ispatlamak;
- Furstenberg ve Szemerédi teoremlerini ve sonlu biçimi ispatlamak;
- üç terimli aritmetik dizi içermeyen büyük kümeler kurmak ve küçük $N$ için $r_3(N)$'yi hesaplamak.

## Ön koşullar

Bölüm 10'a, her şeyden önce koşullu ölçülere (@thm:edc-disintegration) ve $\mu \times_{\mathcal{Y}} \mu$ birleştirmesine (@sec:edc-relative) ihtiyacınız var. Bölüm 2'den van der Waerden teoremine (@cor:prc-vdw-finite), Bölüm 4'ten @thm:wmx-multiple ile @lem:wmx-van-der-corput sonuçlarına, Bölüm 7'den Kronecker çarpanına (@prop:kpm-splitting), Bölüm 3'ten de ortalama ergodik teoreme (@thm:bkh-von-neumann) ihtiyacınız var. @sec:fmr-dichotomy, Zorn lemmasını (@thm:fld-zorn) kullanır.

$Uf = f \circ T$ ve $T^{-n}A = \{ x : T^n x \in A \}$ yazarız. $k$ terimli bir aritmetik dizi, $n \ge 1$ olmak üzere bir $a, a + n, \dots, a + (k-1)n$ kümesidir.

---
title: "Cebirsel kapalı cisimler, Lefschetz ilkesi ve Ax-Grothendieck teoremi"
source: content/F8-model-theory/05-algebraically-closed-fields/index.md
source_hash: "0783bea7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 - 3x + 2$ ile $x^2 - x - 2$ polinomlarının ortak bir kökü var mıdır? Gerçek sayılar üzerinde, @fig:acfm-opening içindeki gibi grafiklerine bakabiliriz. İki parabol de ekseni $x = 2$ noktasında keser. Karmaşık sayılar üzerinde grafikleri çizemeyiz, ama katsayıların bir polinomu yine de cevabı verir.

::: figure fig:acfm-opening {fig=f8-acfm-opening width=0.95}
$y = x^2 - 3x + 2$ ile $y = x^2 - x - 2$'nin gerçek sayı doğrusu üzerinde, $x = -2$ ile $x = 4$ arasındaki grafikleri. Ekseni birlikte $x = 2$'de keserler ve Kısım 5.1'deki $R = 0$ değeri bunu katsayılardan okur. Resmin gösteremediği karmaşık kökler de aynı cevabı verir.
:::

Kısım 5.1, $x^2 + ax + b$ ve $x^2 + cx + d$ biçimindeki iki monik ikinci dereceden polinomun cebirsel kapalı bir cisimde ancak ve ancak şu eşitlik sağlanıyorsa ortak bir kökü olduğunu gösterir:
$$ a^2 d - abc - acd + b^2 + bc^2 - 2bd + d^2 = 0 . $$
“Bir kök vardır” niceleyicisi ortadan kalkmıştır ve aynı polinom her karakteristikte işe yarar. Bu bölüm, cebirsel kapalı cisimler hakkındaki her birinci mertebeden sorunun bu türden bir cevabı olduğunu ispatlar ve bundan cebirde ve geometride sonuçlar çıkarır.

Kısım 5.2 niceleyicileri Bölüm 4'teki testle eler, Kısım 5.3 ise ispatı bir programa dönüştürür. Kısım 5.4-5.7 sonuçlar çıkarır: Nullstellensatz, kapanışlar, tanımlanabilir fonksiyonlar ve kodlar. Kısım 5.8 cümleleri pozitif karakteristikten $\mathbb{C}$'ye taşır, Kısım 5.9 ise Ax ile Grothendieck'in teoremini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- cebirsel kapalı cisimler teorisinde niceleyici eleme olduğunu ispatlamak ve tek niceleyicili bir formülün niceleyicisiz biçimini hesaplamak;
- cebirsel kapalı bir $K$ cisminde $K^n$'nin hangi alt kümelerinin tanımlanabilir olduğuna karar vermek ve $\mathbb{R}$ gibi bir kümenin tanımlanabilir olmadığını göstermek;
- Nullstellensatz'ı elemeden yola çıkarak zayıf ve güçlü biçimiyle ispatlamak;
- cebirsel kapalı bir cisimde bir kümenin tanımlanabilir kapanışını ve cebirsel kapanışını hesaplamak;
- tanımlanabilir bir fonksiyonu parçalar üzerinde rasyonel fonksiyonlarla yazmak ve sonlu bir kümenin kodunu bulmak;
- bir cümleyi $\mathbb{C}$ ile büyük karakteristikli cebirsel kapalı cisimler arasında taşımak ve hangi ifadelerin taşınamayacağını bilmek;
- Ax ile Grothendieck'in teoremini ve onun tanımlanabilir dönüşümler için biçimini ispatlamak.

## Ön koşullar

F2'den $\operatorname{ACF}$ ve $\operatorname{ACF}_p$ teorileri (@prop:dfn-acf-complete), dört biçimiyle Lefschetz ilkesi (@lem:dfn-lefschetz) ve Ax-Grothendieck teoreminin polinom durumu (@prop:dfn-ax-grothendieck) gerekir. Bu ciltten Bölüm 1'deki kapanışlar ve sanal elemanlar (@def:mstr-closure, @def:mstr-eq), Bölüm 3'teki ultraçarpımlar ve Bölüm 4'teki [[quantifier-elimination|niceleyici eleme]] testi (@thm:qelm-test) gerekir. A4 ve A5'ten polinomların [[unique-factorization-domain|tek türlü çarpanlara ayrılması]] (@cor:pring-z-ufd), Hilbert taban teoremi (@thm:noeth-hilbert-basis), bir cismin [[algebraic-closure|cebirsel kapanışı]] (@thm:aclo-uniqueness) ve [[perfect-field|mükemmel cisimler]] (@def:sepn-perfect) gerekir.

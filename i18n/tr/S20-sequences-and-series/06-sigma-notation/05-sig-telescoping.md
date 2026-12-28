---
title: "Katlanan toplamlar"
source: content/S20-sequences-and-series/06-sigma-notation/05-sig-telescoping.md
source_hash: "d79280d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eski bir teleskop, birbirinin içine geçen borulardan yapılır. Boruları iç içe ittiğinizde uzun teleskop kısalır. Bazı toplamlar da aynısını yapar: terimlerinin hemen hepsi birbirini götürür ve yalnızca kısa bir ifade kalır.

## Farklar birbirini götürür

Terimleri fark olarak yazılmış şu toplama bakın:
$$ (2^2 - 1^2) + (3^2 - 2^2) + (4^2 - 3^2) + (5^2 - 4^2). $$
Birinci parantezdeki $+2^2$, ikinci parantezdeki $-2^2$'yi götürür. $+3^2$, $-3^2$'yi, $+4^2$ de $-4^2$'yi götürür. Yalnızca $5^2 - 1^2 = 24$ kalır. Kontrol edin: parantezler $3 + 5 + 7 + 9 = 24$ eder.

::: definition def:sig-telescoping (Teleskopik toplam)
Şu biçimdeki bir toplama **teleskopik toplam** denir:
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right), $$
burada her terim, tek bir $(b_k)$ dizisinin ardışık iki teriminin farkıdır.
:::

::: theorem thm:sig-telescope (Teleskopik toplamın değeri)
Her $(b_k)$ dizisi ve her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} \left(b_{k+1} - b_k\right) = b_{n+1} - b_1. $$
:::

::: proof
@prop:sig-add gereğince toplam $\sum_{k=1}^{n} b_{k+1} - \sum_{k=1}^{n} b_k$ olur. @prop:sig-shift önermesiyle birinci toplamın indisini kaydırın: bu toplam $\sum_{k=2}^{n+1} b_k$ olur. Şimdi @prop:sig-split önermesiyle birinci toplamın son terimini ve ikinci toplamın ilk terimini ayıralım:
$$ \sum_{k=2}^{n+1} b_k - \sum_{k=1}^{n} b_k = \left(\sum_{k=2}^{n} b_k + b_{n+1}\right) - \left(b_1 + \sum_{k=2}^{n} b_k\right) = b_{n+1} - b_1. $$
$n = 1$ için ortadaki iki toplam boştur ve 0'a eşittir. Sonuç, $b_2 - b_1$ terimidir.
:::

@fig:sig-telescope teoremi sayı doğrusu üzerinde sıçramalar olarak gösteriyor. $b_{k+1} - b_k$ terimi, $b_k$'den $b_{k+1}$'e olan sıçramadır. Bazı sıçramalar sağa, bazıları sola gider. Bütün sıçramalar birlikte bizi başlangıç $b_1$'den son $b_{n+1}$'e götürür, bu yüzden toplamları $b_{n+1} - b_1$'dir.

::: figure fig:sig-telescope {fig=s20-sig-telescope width=0.75}
Bir sayı doğrusu üzerinde $b_1 = 2$, $b_2 = 5$, $b_3 = 4$, $b_4 = 8$, $b_5 = 7$ değerleri ve aralarındaki $b_{k+1} - b_k$ sıçramaları: $3, -1, 4, -1$. Sıçramalar toplam 5 eder. Bu, başlangıç $b_1 = 2$ ile son $b_5 = 7$ arasındaki uzaklıktır.
:::

## Farkları bulun

Teoremi kullanmak için $a_k$ terimini $b_{k+1} - b_k$ farkı olarak görmemiz gerekir. Çoğu zaman bir cebir adımı bunu gösterir.

::: example ex:sig-unit-fractions (Katlanan kesirler)
$\sum_{k=1}^{n} \frac{1}{k(k + 1)}$ toplamını hesaplayın. Her $k \ge 1$ için
$$ \frac1k - \frac{1}{k + 1} = \frac{(k + 1) - k}{k(k + 1)} = \frac{1}{k(k + 1)}. $$
Demek ki terim, $b_k = \frac1k$ olmak üzere $b_k - b_{k+1}$'dir. Bu, @thm:sig-telescope içindeki biçimin eksi işaretlisidir, dolayısıyla şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} \frac{1}{k(k + 1)} = -\left(b_{n+1} - b_1\right) = 1 - \frac{1}{n + 1} = \frac{n}{n + 1}. $$
$n = 4$ için: $\frac12 + \frac16 + \frac{1}{12} + \frac{1}{20} = \frac{30 + 10 + 5 + 3}{60} = \frac{48}{60} = \frac45$.
:::

@fig:sig-unit, $\frac12, \frac16, \frac{1}{12}, \dots$ parçalarını uzunluğu 1 olan bir doğru parçası üzerinde gösteriyor. İlk $n$ parça, doğru parçasını $1 - \frac{1}{n + 1}$ noktasına kadar doldurur ve sondaki boşluk $\frac{1}{n + 1}$'dir. $n$ büyüdükçe boşluk küçülür. Bölüm 10, $n$ sınırsız büyürse bu toplama ne olacağını soruyor.

::: figure fig:sig-unit {fig=s20-sig-unit width=0.8}
0'dan 1'e bir doğru parçası. $\frac{1}{1 \cdot 2}, \frac{1}{2 \cdot 3}, \frac{1}{3 \cdot 4}, \dots$ parçaları birbiri ardına dizilir. 5 parçadan sonra uç $\frac56$ noktasındadır ve 1'e olan boşluk $\frac16$'dır.
:::

::: example ex:sig-again-gauss (Gauss dördüncü kez)
Her $k$ için $(k + 1)^2 - k^2 = 2k + 1$. Bu yüzden $b_k = k^2$ ile @thm:sig-telescope gereğince şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} (2k + 1) = (n + 1)^2 - 1 = n^2 + 2n. $$
Kurallara göre sol taraf $2\sum_{k=1}^{n} k + n$'dir. Demek ki $2\sum_{k=1}^{n} k = n^2 + n$ ve bir kez daha $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$ bulunur. Bölüm 9, karelerin toplamını bulmak için aynı fikri $(k + 1)^3 - k^3$ ile kullanır.
:::

::: example ex:sig-powers-fold (Kuvvetlerin teleskopik toplamı)
$r \ne 1$ olsun. O zaman $r^{k+1} - r^k = r^k(r - 1)$ olur. $b_k = r^k$ ve indis 0'dan başlamak üzere @thm:sig-telescope gereğince şu eşitlik geçerlidir:
$$ (r - 1)\sum_{k=0}^{n-1} r^k = \sum_{k=0}^{n-1} \left(r^{k+1} - r^k\right) = r^n - 1. $$
$r - 1$'e bölün, @prop:cmpd-sum önermesini yeniden elde edersiniz. S18'deki “$r$ ile çarpın ve çıkarın” ispatı da aynı sadeleşmedir.
:::

::: pitfall pit:sig-gap-two (İki uca da bakın)
Ayşe, $\sum_{k=1}^{n} \left(\frac1k - \frac{1}{k + 2}\right)$ toplamını hesaplıyor ve $1 - \frac{1}{n + 2}$ yazıyor. Oysa terimler iki adım uzaktan birbirini götürür. Hepsini yazın: $\left(1 - \frac13\right) + \left(\frac12 - \frac14\right) + \left(\frac13 - \frac15\right) + \dots$. Başta iki terim kalır, $1 + \frac12$, sonda da iki terim kalır, $-\frac{1}{n + 1} - \frac{1}{n + 2}$. Sadeleştirmeden önce ilk üç terimi ve son üç terimi yazın.
:::

## Toplam ve fark alma birbirinin ters işlemidir

Her toplam bir teleskopik toplamdır. $S_0 = 0$ olmak üzere $S_n = \sum_{k=1}^{n} a_k$, bir dizinin toplamları olsun. Bölüm 3'te $a_k = S_k - S_{k-1}$ olduğunu gördük. Yani $a_k$ terimi ardışık iki toplamın farkıdır ve @thm:sig-telescope bize $S_n - S_0 = S_n$'yi geri verir.

Bunun bir yararı var. Toplamlar için bir $F(n)$ formülü tahmin edebilirsek onu farklarla kontrol edebiliriz.

::: proposition prop:sig-guess (Bir toplam formülünün kontrolü)
$F(0) = 0$ olsun ve her $k \ge 1$ için $F(k) - F(k - 1) = a_k$ olsun. O zaman her $n \ge 1$ için $\sum_{k=1}^{n} a_k = F(n)$'dir.
:::

::: proof
$b_k = F(k - 1)$ ile @thm:sig-telescope gereğince şu eşitlik geçerlidir:
$$ \sum_{k=1}^{n} a_k = \sum_{k=1}^{n} \left(F(k) - F(k - 1)\right) = F(n) - F(0) = F(n). $$
:::

::: example ex:sig-test-guess (Bir tahmini kontrol edin)
Minh, $\sum_{k=1}^{n} (3k^2 - 3k + 1) = n^3$ olduğunu tahmin ediyor. $F(n) = n^3$ olsun. O zaman $F(0) = 0$ olur ve şu eşitlik geçerlidir:
$$ F(k) - F(k - 1) = k^3 - (k^3 - 3k^2 + 3k - 1) = 3k^2 - 3k + 1. $$
Demek ki tahmin her $n$ için doğrudur. $n = 3$ için: $1 + 7 + 19 = 27$.
:::

Bölüm 1'de bir dizinin farklar dizisini aldık. Burada bir diziyi toplayıp toplamlarını bulduk. Bu iki işlem, toplama ile çıkarma gibi, birbirinin tersidir: toplamların farkları terimleri geri verir, farkların toplamı da başlangıçtan sona olan değişimi geri verir.

::: check chk:sig-telescoping
1. $\sum_{k=1}^{20} \left(\sqrt{k + 1} - \sqrt{k}\right)$ toplamını hesaplayın.
2. $\sum_{k=1}^{9} \frac{1}{k(k + 1)}$ toplamını hesaplayın.
3. $\frac{1}{(k + 1)(k + 2)}$ ifadesini iki kesrin farkı olarak yazın ve $\sum_{k=1}^{n} \frac{1}{(k + 1)(k + 2)}$ toplamını hesaplayın.
4. @prop:sig-guess ile $\sum_{k=1}^{n} 2k = n^2 + n$ olduğunu gösterin.
:::

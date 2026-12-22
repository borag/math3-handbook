---
title: "Yeni tam sayılar gerektiren bir denklem"
source: content/T2-algebraic-number-theory/01-number-fields/01-nfld-opening.md
source_hash: "54c3148d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şunu sağlayan bütün $x$ ve $y$ tam sayılarını arıyoruz:
$$ y^2 + 26 = x^3 . $$ {#eq:nfld-opening}
Her $x \leq 100\,000$ değerini deneyen bir program $y \geq 0$ olan iki çözüm bulur: $(3, 1)$ ve $(35, 207)$. T1, $y^2 + 2 = x^3$ denklemini $\mathbb{Z}[\sqrt{-2}]$ halkasında çözdü (T1, @prop:dio-mordell-minus-two). Burada aynı adımları deneriz.

## Açıklanan bir çözüm

$\mathbb{Z}[\sqrt{-26}]$ içinde @eq:nfld-opening eşitliğinin sol tarafı $(y + \sqrt{-26})(y - \sqrt{-26})$ olarak çarpanlarına ayrılır. İki çarpanın ortak çarpanı olmadığını ve bunun, $\mathbb{Z}$ içinde olacağı gibi, her birini bir küp olmaya zorladığını varsayalım. O zaman bazı $a$ ve $b$ tam sayıları için şu geçerlidir:
$$ y + \sqrt{-26} = (a + b\sqrt{-26})^3 = a(a^2 - 78b^2) + b(3a^2 - 26b^2)\sqrt{-26} . $$
$\sqrt{-26}$'nın katsayıları $b(3a^2 - 26b^2) = 1$ verir, dolayısıyla $b = \pm 1$ olur. $b = -1$ için $3a^2 = 25$ elde ederiz, bu olanaksızdır. $b = 1$ için $3a^2 = 27$, dolayısıyla $a = \pm 3$ ve $y = \pm 3(9 - 78) = \mp 207$ elde ederiz. Örneğin şu geçerlidir:
$$ (-3 + \sqrt{-26})^3 = 207 + \sqrt{-26} . $$
$-3 + \sqrt{-26}$'nın $a^2 + 26b^2$ [[ring-norm|normu]] $35$'tir ve bu $x$'tir. Demek ki ikinci çözüm, daha büyük halkada bir küptür.

## Öteki çözüm

Argüman yalnızca $y = \pm 207$'yi bulur, ama $y = \pm 1$ de bir çözümdür. Demek ki adımlarından biri yanlıştır. $y = 1$ için denklem şöyle okunur:
$$ 3 \cdot 3 \cdot 3 = 27 = (1 + \sqrt{-26})(1 - \sqrt{-26}) . $$ {#eq:nfld-27}

::: example ex:nfld-27 (27'nin iki ayrılışı)
$\mathbb{Z}[\sqrt{-26}]$ içinde $3$, $1 + \sqrt{-26}$, $1 - \sqrt{-26}$ ve $-1$ sayılarının normları sırasıyla $9$, $27$, $27$ ve $1$'dir. $a^2 + 26b^2$ normu çarpımsaldır ve hiçbir zaman $3$ değildir. Yalnızca $\pm 1$ için $1$'dir; bunlar birimdir. $3$'ün, birim olmayan iki çarpana ayrılması iki kez $3$ normunu, $1 \pm \sqrt{-26}$'dan birinin böyle ayrılması ise $3$ ve $9$ normlarını gerektirir. Demek ki üç sayının hepsi indirgenemezdir. O zaman @eq:nfld-27 eşitliği $27$'nin indirgenemez elemanlara iki ayrılışını gösterir; birinde üç, ötekinde iki çarpan vardır.
:::

Demek ki tek türlü çarpanlama $\mathbb{Z}[\sqrt{-26}]$'da geçersizdir ve onunla birlikte “çarpım bir küptür”den “her çarpan bir küptür”e geçen adım da geçersizdir. $1 + \sqrt{-26}$ ve $1 - \sqrt{-26}$ sayıları küp değildir, oysa çarpımları bir küptür.

Buradan iki soru çıkar.

1. $\mathbb{Z}[\sqrt{-26}]$ doğru halka mıdır? Belki $\mathbb{Q}(\sqrt{-26})$'da tam sayılar gibi davranan daha fazla sayı vardır ve $27$ orada daha fazla çarpanlarına ayrılır. A7'de $\mathbb{Z}[\sqrt{-3}]$ ile bu oldu; orada büyük $\mathbb{Z}[(1 + \sqrt{-3})/2]$ halkasında tek türlü çarpanlama geçerlidir, küçük halkada geçerli değildir (A7, @sec:intx-opening).
2. Halka doğruysa ve çarpanlama yine de geçersizse, onun yerini ne alır?

Bu bölüm birinci soruyu her cisim için yanıtlar: @sec:nfld-integers bir sayı cisminin tam sayılarını tanımlar. $\sqrt{-26}$ için yeni bir şey bulmaz, demek ki halka doğruydu. Bölüm 3 ikinci soruyu yanıtlar. Sayıların yerine idealleri çarpanlarına ayırır ve $27 = 1 + 26$ çözümünü onlarla açıklar. Üçüncü bir çözüm olmadığını da kaynak vererek ifade eder.

::: check chk:nfld-opening
1. $(3 + \sqrt{-26})^3$ ifadesini açın. Bu, @eq:nfld-opening denkleminin hangi çözümünü verir?
2. $\mathbb{Z}[\sqrt{-26}]$ içinde $35$'in indirgenemez elemanlara iki ayrılışı olduğunu gösterin.
3. $1 \leq c \leq 10$ olan hangi $c$ tam sayıları için $3$, $\mathbb{Z}[\sqrt{-c}]$'nin bir elemanının normudur?
:::

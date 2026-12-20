---
title: "Dönme ve uzatma: kutupsal biçim"
source: content/S23-vectors-and-complex-numbers/08-polar-form/index.md
source_hash: "dda70158"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köşeleri $1$, $2$ ve $2 + i$ olan üçgeni alın ve her köşeyi $1 + i$ ile çarpın. Yeni köşeler $1 + i$, $2 + 2i$ ve $1 + 3i$ olur (@fig:polar-opening). Yeni üçgen eskisiyle aynı şekle sahiptir. Eski üçgenin $0$ noktası etrafında $\pi/4$, yani $45^\circ$ döndürülmüş ve $\sqrt{2}$ çarpanıyla uzatılmış hâlidir.

::: figure fig:polar-opening {fig=s23-polar-opening width=0.5}
$T$ üçgeni ve görüntüsü $(1 + i)T$. $1 + i$ ile çarpma, her noktayı $0$ etrafında $\pi/4$ döndürür ve $0$'a uzaklığını $\sqrt{2}$ katına çıkarır.
:::

Bölüm 7'de iki karmaşık sayının toplamı, Bölüm 1'deki gibi iki vektörün toplamıydı. Çarpımın henüz bir resmi yoktu. Bu bölüm ona bir resim veriyor. Her karmaşık sayıyı $0$'a uzaklığı ve yönüyle anlatırız. Bu anlatımda çarpma, üçgenin gösterdiği gibi, döndürür ve uzatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $0$'dan farklı bir karmaşık sayının argümanlarını ve esas argümanını bulmak;
2. bir karmaşık sayıyı kutupsal biçimde yazmak ve kutupsal biçimi $a + bi$ biçimine geri döndürmek;
3. karmaşık sayıları kutupsal biçimde çarpmak ve bölmek, çarpımı bir dönüş ve bir uzatma olarak açıklamak;
4. bir noktayı herhangi bir merkez etrafında verilen açıyla döndürmek, karelerin ve eşkenar üçgenlerin köşelerini bulmak;
5. esas argümanın üç tuzağından kaçınmak: değer aralığı, arktanjant ve çarpımın argümanı.

## Başlamadan önce

Bölüm 6 ve 7'yi bilmeniz gerekir: [[complex-number|karmaşık sayılar]], [[complex-plane|karmaşık düzlem]], [[complex-conjugate|eşlenik]] ve [[modulus|modül]]. Önceki ciltlerden herhangi bir açının sinüsünü ve kosinüsünü, radyan cinsinden açıları ve toplam formüllerini bilmeniz gerekir:
$$ \cos(\alpha + \beta) = \cos\alpha\cos\beta - \sin\alpha\sin\beta, \qquad \sin(\alpha + \beta) = \sin\alpha\cos\beta + \cos\alpha\sin\beta. $$ {#eq:polar-addition}
Bu bölümde açılar radyan cinsindendir, yani $\pi$, $180^\circ$ demektir. Bazen dereceyi de veririz.

::: note {for=teachers}
Kısım 1, argümanı yönün herhangi bir açısı olarak tanımlar, sonra $(-\pi, \pi]$ aralığından bir değer seçer. Bu, Mathlib'in ve çoğu hesap makinesinin kuralıdır, ama bazı okul kitapları $[0, 2\pi)$ aralığını kullanır. Öbür aralığı öğrenen öğrencilerin @pit:polar-arg-range ve @exr:polar-arg-traps ile çalışması gerekir. $b/a$ oranının arktanjantını yanlış bölgede almak, sınavlarda en sık görülen hatadır. Kısım 3 bölümün merkezidir: toplam formülleri, çarpmanın döndürdüğünü ve uzattığını ispatlar. Kısım 4 bunu dönmeler için kullanır ve Bölüm 10'daki düzgün çokgenlere hazırlık yapar.
:::

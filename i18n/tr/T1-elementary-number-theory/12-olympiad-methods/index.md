---
title: Olimpiyat problemleri için yöntemler
source: content/T1-elementary-number-theory/12-olympiad-methods/index.md
source_hash: "7920146a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1988 olimpiyatının 6. problemi şunu sorar: $a$ ve $b$ pozitif tam sayılar ise ve $ab + 1$ sayısı $a^2 + b^2$ sayısını bölüyorsa, bölümün bir kare olduğunu gösterin [@imo1988]. $(a, b) = (30, 8)$ ikilisini deneyin. O zaman $a^2 + b^2 = 964 = 4 \cdot 241$ ve $ab + 1 = 241$ olur, yani bölüm $k = 4$'tür. $b = 8$ alın ve $a^2 - 32a + (64 - 4) = 0$ denklemini $a$ için ikinci dereceden bir denklem olarak okuyun. Köklerinin toplamı 32'dir, bu yüzden öbür kök $a = 2$'dir ve $(2, 8)$ aynı bölümü verir. Şimdi $a = 2$ alın: $b^2 - 8b + 0 = 0$ denkleminin kökleri $8$ ve $0$'dır. $(2, 0)$ ikilisi $k = 2^2 + 0^2 = 4$ verir, bu da bir karedir. @fig:oly-opening içindeki resim atlamaları çiziyor.

::: figure fig:oly-opening {fig=t1-oly-opening width=0.55}
$(a^2 + b^2)/(ab + 1) = 4$ koşulunu sağlayan ikililer $a^2 - 4ab + b^2 = 4$ eğrisinin üzerinde yer alır. Her ok, bir bileşeni, o bileşene göre ikinci dereceden denklemin öbür köküyle değiştirir. $(30, 8)$ ikilisinden başlayan atlamalar $(2, 8)$ ve $(2, 0)$ ikililerine, $(8, 30)$ ikilisinden başlayanlar ise $(8, 2)$ ve $(0, 2)$ ikililerine götürür. Sonunda bileşenlerden biri 0 olur ve bölüm, öbür bileşenin karesidir.
:::

Bu bölüm, sayı teorisindeki olimpiyat problemlerinin tekrar tekrar kullandığı araçları bir araya getirir. Bunların çoğu önceki bölümlerin sonuçlarını keskinleştirir. Mertebeler, $a^n - 1$ sayısının asal çarpanlarını denetler. Üs yükseltme lemması, $a^n - b^n$ sayısını bölen en büyük $p$ kuvvetini verir. Vieta atlaması, ikinci dereceden bir denklem üzerinde bir iniş yürütür. Zsigmondy teoremi, her $n$ için $a^n - b^n$ sayısının yeni bir asal çarpanını verir. İyi seçilmiş bir modül, bir denklemi tek satırda eler. Son kısım, Uluslararası Matematik Olimpiyatı'nın dokuz problemini bu araçlarla çözer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $a^n \pm 1$ sayısının asal çarpanlarını bulmak için $a$'nın $p$ modülündeki mertebesini kullanmak;
- $v_p(a^n - b^n)$ değerini üs yükseltme lemmasıyla, $p = 2$ için de hesaplamak;
- ikinci dereceden Diofant problemlerini Vieta atlamasıyla çözmek ve Markov üçlülerini üretmek;
- Zsigmondy teoremini ifade etmek, $a \geq 3$ için $a^n - 1$ durumunda ispatlamak ve kullanmak;
- $k$. kuvvetler içeren bir denklem için bir modül seçmek;
- yeni bir problemin hangi yöntemlere ihtiyaç duyduğunu bulmak.

## Ön koşullar

F1'den Fermat'nın küçük teoremini (@thm:fermat-little) bilmeniz gerekir. Bu ciltten bir tersinir elemanın mertebesini (@def:ord-order, @prop:ord-divides), Carmichael fonksiyonunu (@def:ord-carmichael), sonsuz iniş ilkesini (@prop:dio-descent), $p$-adik değerlemeyi (@def:cheb-valuation) ve siklotomik polinomları ve asal bölenlerini (@def:cheb-cyclotomic, @prop:cheb-cyclotomic-divisors) bilmeniz gerekir.

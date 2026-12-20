---
title: Ordinal aritmetiği ve Cantor normal biçimi
source: content/F3-set-theory/05-ordinal-arithmetic/index.md
source_hash: "9ed41bf4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

4 sayısıyla başlayın ve onu 2 tabanında $2^2$ olarak yazın. Şimdi her 2'yi 3 yapın, bu $3^3 = 27$ verir, sonra 1 çıkarın. 26 elde edersiniz. 26'yı 3 tabanında yazın, her 3'ü 4 yapın ve yine 1 çıkarın. Sayılar hızla büyür: 4, 26, 41, 60, 83, 109 ve böyle sürer. Yine de dizi sonunda 0'a ulaşır. Bu olgunun ispatı her sayının yanına bir ordinal koyar ve ordinaller her adımda azalır. @fig:oar-opening içindeki resim ilk terimleri gösterir.

::: figure fig:oar-opening {fig=f3-oar-opening width=0.95}
4'ten başlayan Goodstein dizisi. Sol panel ilk değerleri logaritmik ölçekte verir; bu değerler uzun süre artar. Sağ panel her terimin ordinalini verir; ordinal, aynı gösterimde taban yerine $\omega$ konularak okunur. Ordinaller her adımda azalır ve azalan bir ordinal dizisi sonludur.
:::

Bu ispatın işlemesi için ordinalleri toplamanız, çarpmanız ve kuvvetlerini almanız gerekir. Bu bölüm üç işlemi sonlu ötesi özyinelemeyle tanımlar ve her birinin bir sıralama olarak da anlamı olduğunu gösterir. Bir toplam, bir iyi sıralamayı bir başkasının ardına koyar. Bir çarpım ise bir iyi sıralamanın kopyalarını art arda dizer. Doğal sayıların yasalarının çoğu geçerlidir ama hepsi değil: $1 + \omega = \omega$ iken $\omega + 1$, $\omega$'dan büyüktür. Sonra bölüm her ordinali bir normal biçimde, yani $\omega$ tabanlı bir gösterim olan Cantor normal biçiminde yazar. $\varepsilon_0$'ın altındaki ordinallerin normal biçimleri sonlu ağaçlardır ve bir program bunları karşılaştırabilir, toplayabilir ve çarpabilir. Son kısımlar Goodstein teoremini ispatlar ve aynı olguları Lean'de ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ordinalleri özyinelemeyle ve sıra tipi olarak toplamak, çarpmak ve kuvvetlerini almak;
- ordinaller için aritmetiğin hangi yasalarının geçerli olduğunu söylemek ve bozulan her yasa için bir karşı örnek vermek;
- bir ordinali sıfırdan farklı bir ordinale kalanlı olarak bölmek;
- bir ordinali Cantor normal biçiminde yazmak, bu biçimdeki ordinalleri elle ve @alg:oar-compare, @alg:oar-add ve @alg:oar-mul ile karşılaştırmak, toplamak ve çarpmak;
- $\varepsilon_0$'ı, $\omega^\varepsilon = \varepsilon$ olan en küçük $\varepsilon$ ordinali olarak betimlemek;
- her Goodstein dizisinin 0'a ulaştığını ispatlamak;
- `Ordinal.one_add_omega0`, `Ordinal.div_add_mod` ve `Ordinal.CNF` Mathlib ifadelerini okumak.

## Ön koşullar

Bölüm 3'teki ordinalleri bilmeniz gerekir: iyi sıralamalar ve sıra tipleri (@def:wo-order-type), ordinallerin sıralaması ve bir ordinal kümesinin supremumu (@prop:wo-sup), ardıl ve limit ordinaller (@prop:wo-three-kinds). Bölüm 4'teki sonlu ötesi tümevarımı ve özyinelemeyi (@thm:tfr-induction, @thm:tfr-recursion), normal fonksiyonları ve sabit noktalarını (@def:tfr-normal, @thm:tfr-fixed-point) bilmeniz gerekir. Kısım 5.8, F1, Bölüm 12'deki ve Kısım 3.8'deki Lean kodunu kullanır.

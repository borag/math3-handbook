---
title: "Bağlantı: içerme ve dışlama"
source: content/T1-elementary-number-theory/05-arithmetic-functions/08-arf-link-counting.md
source_hash: "32479f09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım Möbius ters çevirmesini D1'deki sayma yöntemleriyle ilişkilendirir. Sonraki bölümler bu kısma dayanmaz.

## Möbius ters çevirmesi içerme ve dışlama olarak {#sec:arf-inclusion link=D1}

$n$ sayısının farklı asal çarpanları $p_1, \dots, p_r$ olsun. $k \leq n$ koşulunu sağlayan ve $n$ ile aralarında asal olan $k$ sayılarını saymak için $A_i$ kümesini, $\{1, \dots, n\}$ içindeki $p_i$ katlarının kümesi olarak alın. Bir $S$ indis kümesi için, $i \in S$ olan $A_i$ kümelerinin kesişimi $d_S = \prod_{i \in S} p_i$ sayısının katlarının kümesidir ve $n/d_S$ elemanı vardır. [[inclusion-exclusion|İçerme ve dışlama ilkesi]] şunu verir:
$$
\varphi(n) = \sum_{S \subseteq \{1, \dots, r\}} (-1)^{|S|} \frac{n}{d_S} = \sum_{d \mid n} \mu(d) \frac{n}{d} ,
$$
çünkü $d_S$ sayıları $n$'nin karesiz bölenlerinin ta kendileridir ve $\mu(d_S) = (-1)^{|S|}$ olur. Bu yine @prop:arf-phi-mobius önermesidir; D1 bunu bu yolla ispatlar.

Bu eşleşme geneldir. Karesiz bir $n = p_1 \cdots p_r$ sayısının bölenleri $\{1, \dots, r\}$ kümesinin alt kümelerine karşılık gelir ve ancak ve ancak $d$'nin alt kümesi $e$'nin alt kümesinin içindeyse $d \mid e$ olur. Bu eşleşmeyle, $n$ sayısının bölenleri üzerindeki Möbius ters çevirmesi, alt kümeler için içerme ve dışlama formülüdür. Kare çarpanı olan bir $n$ için bölenler, @fig:arf-divisor-lattice içindeki gibi bir ızgara oluşturur ve $\mu$, her asal için tanımlanan fonksiyonların çarpımıdır. Bu yüzden $\mu(e/d)$ yalnızca $e/d$ karesiz olduğunda, yani $d$ ızgaranın her yönünde $e$'nin en çok bir adım altında olduğunda sıfırdan farklıdır.

Rota 1964'te ikisinin de tek bir fikrin örnekleri olduğunu gördü. Bir [[partial-order|kısmi sıralama]] ile verilmiş her sonlu kümenin bir Möbius fonksiyonu vardır. Bu fonksiyon, @thm:arf-convolution-group içindeki gibi bir tersle tanımlanır ve bir ters çevirme formülü verir. Bir kümenin alt kümeleri için bu formül içerme ve dışlamayı, $n$ sayısının bölenleri için klasik $\mu$ fonksiyonunu verir.

D1, ilkel olsun ya da olmasın bütün kolyeleri bir çemberin dönmeleriyle sayar. Sayı şudur:
$$
\frac{1}{n} \sum_{d \mid n} \varphi(d) \, a^{n/d} ,
$$
bu da Burnside lemmasından çıkar: $k$ kadar dönme $a^{\gcd(k, n)}$ dizgiyi sabit bırakır ve $\gcd(k, n) = n/d$ eşitliği tam $\varphi(d)$ tane $k$ değeri için geçerlidir. $a = 2$ ve $n = 4$ için sonuç $(16 + 4 + 2 \cdot 2)/4 = 6$ olur: @sec:arf-mobius içindeki 3 ilkel kolye ile birlikte $0000$, $1111$ ve $0101$.

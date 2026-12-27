---
title: Alt cisimler
source: content/A5-galois-theory/05-finite-fields/04-ffld-subfields.md
source_hash: "a891c372"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{F}_4$ ve $\mathbb{F}_8$ cisimlerinin ikisi de $\mathbb{F}_2$ cismini içerir. $\mathbb{F}_{16}$ cismi $\mathbb{F}_4$ cismini içerir mi? $\mathbb{F}_8$ cismini içerir mi? Dereceler karar verir ve cevap olabilecek en basit cevaptır.

## Sonlu bir cismin alt cisimleri

::: theorem thm:ffld-subfields (Sonlu bir cismin alt cisimleri)
$p$ bir asal sayı ve $n \geq 1$ olsun.

1. $E$, $\mathbb{F}_{p^n}$ cisminin bir alt cismiyse, $n$'yi bölen bir $m$ için $E$ cisminin $p^m$ elemanı vardır.
2. $n$'yi bölen her $m$ için $\mathbb{F}_{p^n}$ cisminin $p^m$ elemanlı tek bir alt cismi vardır. Bu alt cisim şudur:
$$ \{a \in \mathbb{F}_{p^n} : a^{p^m} = a\} . $$
:::

::: proof
1. $E$, $\mathbb{F}_p$ asal cismini içerir ve $E$ sonludur, bu yüzden $E$ cisminin $m = [E : \mathbb{F}_p]$ olmak üzere $p^m$ elemanı vardır. Kule yasasına göre $n = [\mathbb{F}_{p^n} : E] \cdot m$ olur, bu yüzden $m$, $n$'yi böler (@cor:fext-degree-divides).
2. $m$, $n$'yi bölsün ve $n = mk$ olsun. O zaman $p^m - 1$, $p^n - 1 = (p^m)^k - 1$ sayısını böler ve bölüm $s = 1 + p^m + \dots + p^{m(k-1)}$ olur. $y = x^{p^m - 1}$ için $y^s - 1 = (y - 1)(1 + y + \dots + y^{s-1})$ özdeşliğine göre $x^{p^m - 1} - 1$ polinomu $x^{(p^m - 1)s} - 1 = x^{p^n - 1} - 1$ polinomunu böler. Dolayısıyla $x^{p^m} - x$, $x^{p^n} - x$ polinomunu böler.

@prop:ffld-roots-xq gereğince $x^{p^n} - x$ polinomu $\mathbb{F}_{p^n}$ üzerinde farklı köklerle parçalanır. Bu yüzden onun çarpanı olan $x^{p^m} - x$ polinomunun $\mathbb{F}_{p^n}$ içinde $p^m$ farklı kökü vardır. @thm:ffld-existence teoreminin ispatındaki gibi, bu kökler $p^m$ elemanlı bir $E$ alt cismi oluşturur.

Teklik için $E'$, $p^m$ elemanlı herhangi bir alt cisim olsun. @prop:ffld-roots-xq önermesini $E'$ için uygularsak $E'$ cisminin her elemanı $x^{p^m} - x$ polinomunun bir köküdür, yani $E' \subseteq E$ olur. İkisinin de $p^m$ elemanı vardır, bu yüzden $E' = E$ olur.
:::

::: lean thm:ffld-subfields
:::

Böylece $\mathbb{F}_{16}$ cismi $\mathbb{F}_2$ ve $\mathbb{F}_4$ cisimlerini içerir, $\mathbb{F}_8$ cismini içermez, çünkü 3, 4'ü bölmez. @ex:ffld-f16 örneğinde $\mathbb{F}_4$ alt cismi, $a^4 = a$ denkleminin çözüm kümesidir: bunlar $0$ ile mertebesi 3'ü bölen elemanlardır, yani $1$, $\alpha^5 = \alpha^2 + \alpha$ ve $\alpha^{10} = \alpha^2 + \alpha + 1$. $\alpha^5$ elemanının $x^2 + x + 1$ polinomunun bir kökü olduğunu kontrol edebilirsiniz. $\mathbb{F}_4 \setminus \mathbb{F}_2$ içindeki bir eleman böyle olmalıdır.

Mertebesi $p^n - 1$ olan devirli $\mathbb{F}_{p^n}^\times$ grubunda $\mathbb{F}_{p^m}$ alt cismi, mertebesi $p^m - 1$ olan tek alt grubu verir. $\alpha$, $\mathbb{F}_{p^n}^\times$ grubunu üretiyorsa $\alpha^{(p^n - 1)/(p^m - 1)}$, $\mathbb{F}_{p^m}^\times$ grubunu üretir. $\mathbb{F}_4 \subset \mathbb{F}_{16}$ için üs $15/3 = 5$'tir.

## Aynı biçime sahip iki kafes

Teorem, $\mathbb{F}_{p^n}$ cisminin alt cisimlerini $n$'nin bölenleriyle eşler. Bu eşleme kapsamayı korur: $\mathbb{F}_{p^n}$ içinde ancak ve ancak $m$, $m'$'yi bölüyorsa $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^{m'}}$ olur. Bu yüzden alt cisimlerin kafesi, $n$'nin bölenlerinin kafesiyle aynı biçime sahiptir (@fig:ffld-lattices).

::: figure fig:ffld-lattices {fig=a5-ffld-lattices width=0.95}
Solda: $\mathbb{F}_{2^{12}}$ cisminin altı alt cismi, altta $\mathbb{F}_2$'den üstte $\mathbb{F}_{4096}$'ya kadar. Bir cisim ötekini, aralarında başka cisim olmadan içeriyorsa bir çizgi çizilmiştir. Sağda: 12'nin 1, 2, 3, 4, 6, 12 bölenleri. Aralarında başka bölen olmayan her bölünebilirlik için bir çizgi çizilmiştir. İki şemanın biçimi aynıdır.
:::

Kafeste, $\mathbb{F}_{p^n}$ içinde $\mathbb{F}_{p^a}$ ile $\mathbb{F}_{p^b}$ cisimlerinin kesişimi $\mathbb{F}_{p^{\gcd(a, b)}}$ cismidir. İkisini de içeren en küçük alt cisim ise $\mathbb{F}_{p^{\operatorname{lcm}(a, b)}}$ cismidir. Böylece $\mathbb{F}_{2^{12}}$ içinde $\mathbb{F}_{16} \cap \mathbb{F}_{64} = \mathbb{F}_4$ olur ve $\mathbb{F}_8$ ile $\mathbb{F}_{16}$ cisimlerinin bileşik cismi bütün $\mathbb{F}_{2^{12}}$ cismidir.

Bölüm 6, alt cisimlerin yanına ikinci bir resim çizecek: otomorfizma grubunun alt grupları. $\mathbb{F}_{p^n}$ için bu grup mertebesi $n$ olan devirli bir gruptur (@sec:ffld-frobenius). Mertebesi $n$ olan devirli bir grubun alt grupları da $n$'nin bölenleriyle eşlenir, ama baş aşağı.

## Bir dönüşümün kuvvetinin sabit noktaları

$\mathbb{F}_{p^m}$ alt cismi, $a \mapsto a^{p^m}$ dönüşümünün sabit bıraktığı noktaların kümesidir. Sabit noktalar kümesi yalnızca $n$'yi bölen $m$ değerleri için değil, her $m$ için anlamlıdır.

::: example ex:ffld-fixed-points (4096 elemanlı cisimde a ↦ a^(2^m) dönüşümünün sabit noktaları)
$\mathbb{F}_{2^{12}}$ içinde $a^{2^5} = a$ denkleminin çözümleri, $x^{32} - x$ polinomunun cisimde bulunan kökleridir. Bunlar $\operatorname{Fr}^5$ homomorfizmasının sabit noktalarıdır, bu yüzden bir $E$ alt cismi oluştururlar. $\operatorname{Fr}^5$ ve $\operatorname{Fr}^{12}$ dönüşümlerinin ikisi de $E$ üzerinde birim dönüşümdür ve $1 = 5 \cdot 5 - 2 \cdot 12$ olur. Bu yüzden $\operatorname{Fr} = (\operatorname{Fr}^5)^5 \circ (\operatorname{Fr}^{12})^{-2}$ dönüşümü de $E$ üzerinde birim dönüşümdür. Dolayısıyla $E = \mathbb{F}_2$ olur ve $a^{32} = a$ denklemini yalnızca $0$ ve $1$ sağlar. Genel olarak $\mathbb{F}_{2^{12}}$ içinde $a^{2^m} = a$ denkleminin çözümleri $\mathbb{F}_{2^{\gcd(m, 12)}}$ cismini oluşturur. `gf` paketi bunları $m = 1, 2, 3, 4, 5, 6, 8$ ve $12$ için sayar.
:::

::: check chk:ffld-subfields
1. $\mathbb{F}_{3^{6}}$ cisminin alt cisimlerini listeleyin ve kafeslerini çizin.
2. $\mathbb{F}_{2^{12}}$ içinde $\mathbb{F}_8 \cap \mathbb{F}_{64}$ nedir ve $\mathbb{F}_4$ ile $\mathbb{F}_8$ cisimlerinin bileşik cismi nedir?
3. @ex:ffld-f16 örneğindeki $\mathbb{F}_{16}$ içinde $\alpha^{10}$ elemanının $x^2 + x + 1$ polinomunun öbür kökü olduğunu gösterin.
:::

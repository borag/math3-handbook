---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/13-groebner-bases/exercises.md
source_hash: "51e84e2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $k$ bir cisim ve $P = k[x_1, \dots, x_n]$'dir; değişkenlerin başka bir sırası verilmedikçe her sıralamada $x_1 > \dots > x_n$ ve $x > y > z$'dir.

::: exercise exr:grob-order-quadrics {level=1}
$x, y, z$'nin derecesi $2$ olan altı tek terimlisini lex, grlex ve grevlex'te en büyükten en küçüğe doğru yazın. Üç listeden hangi ikisi eşittir ve üçüncüsünde hangi tek terimliler yer değiştirir?
:::

::: exercise exr:grob-two-remainders {level=1}
Grlex'te çalışın. $x^2y + xy^2 + y^2$'nin $xy - 1$ ve $y^2 - 1$'e bölünmesinin bütün adımlarını, listenin iki sırasıyla da yazın. Sonra $x^2y^2$'yi aynı iki polinoma iki sırayla da bölün. $x^2y^2$'nin iki kalanından $(xy - 1, y^2 - 1)$'in bir elemanını bulun.
:::

::: exercise exr:grob-leading {level=1}
$I = (y - x^2, z - x^3)$ olsun. İki üretecin baş terimlerini, $x > y > z$ ile lex'te ve grlex'te, $z > y > x$ ile lex'te bulun. Hangi durumlarda $\operatorname{in}(I)$'yı üretirler?
:::

::: exercise exr:grob-well-ordered {level=2}
1. $>$, $P$'nin tek terimlileri üzerinde, @def:grob-monomial-order tanımının 1. özelliğini taşıyan bir tam sıralama olsun. $>$'nın ancak ve ancak her $x^\alpha$ tek terimlisi için $x^\alpha \ge 1$ ise bir iyi sıralama olduğunu ispatlayın.
2. $k[x, y]$ içinde, $a + b\sqrt{2} > c + d\sqrt{2}$ iken $x^ay^b > x^cy^d$ olsun. Bunun bir tek terimli sıralaması olduğunu gösterin. $y$, $x$'in kuvvetleri arasında nerede yer alır?
:::

::: exercise exr:grob-unique-remainder {level=2}
Bir tek terimli sıralamasını ve $P$'nin bir $I$ idealini sabit tutun ve $W$, standart tek terimlilerin $k$ üzerinde gerdiği uzay olsun.

1. $P = I \oplus W$ olduğunu ve $I$ modülünde kalanın, $P$'nin $W$'ye izdüşümü olduğunu gösterin. Demek ki kalan $f$'ye göre $k$-doğrusaldır. $fg$'nin kalanının, $f$ ve $g$'nin kalanlarının çarpımının kalanıyla aynı olduğunu da gösterin.
2. $G$, $I$'nın sıfırdan farklı elemanlarının sonlu bir kümesi olsun. Her $f \in I$'nın, $G$'nin, $f$'ye bağlı olabilen bir sırası için, $G$'ye bölünmesinden kalanın $0$ olduğunu varsayın. $G$'nin $I$'nın bir Gröbner tabanı olduğunu gösterin.
:::

::: exercise exr:grob-s-pair {level=2}
$xy - 1$ ve $y^2 - 1$'in lex'teki S-polinomunu ve bunun iki polinoma bölünmesinden kalanı hesaplayın. Bu neden onların, ürettikleri idealin bir Gröbner tabanı olmadığını gösterir? Hangi $a, b \in k$ için $\{xy - a, y^2 - b\}$ bir Gröbner tabanıdır?
:::

::: exercise exr:grob-reduced-example {level=2}
$k[x, y]$ içinde lex ile $I = (xy - 1, y^2 - 1)$ olsun. İndirgenmiş Gröbner tabanının $\{x - y, y^2 - 1\}$ olduğunu gösterin. $\dim_k k[x, y]/I$'yı ve $x^2y + xy^2 + y^2$'nin, $x + y + 1$'in ve $2x + 1$'in $I$ modülünde kalanlarını bulun.
:::

::: exercise exr:grob-node {level=2}
$k[t, x, y]$ içinde $I = (x - t^2 + 1,\ y - t^3 + t)$ olsun. $t > x > y$ ile lex'te indirgenmiş Gröbner tabanını bulun ve $I \cap k[x, y] = (x^3 + x^2 - y^2)$ sonucunu çıkarın. $k$ içinde $2 \ne 0$ ise $t$'nin hangi iki değeri $y^2 = x^3 + x^2$ eğrisinin düğümünü verir?
:::

::: exercise exr:grob-quotient {level=2}
$I$, $P$'nin bir ideali ve $f \in P$ sıfırdan farklı olsun. $(I : f) = \{g/f : g \in I \cap (f)\}$ olduğunu ve $h_1, \dots, h_s$, $I \cap (f)$'yi üretiyorsa $h_1/f, \dots, h_s/f$'nin $(I : f)$'yi ürettiğini ispatlayın. $k[x, y]$ içinde $I = (x^2, xy)$ için $(I : x)$ ve $(I : y)$'yi hesaplayın.
:::

::: exercise exr:grob-division {level=3}
@thm:grob-division teoreminde bölümler biricik değildir. $f_1, \dots, f_s$ sıfırdan farklı olsun. Her $f \in P$ için, $f = \sum_i q_i f_i + r$ olan ve şu iki özelliği taşıyan $q_1, \dots, q_s, r$'nin yalnız bir seçimi olduğunu ispatlayın. $r$'nin hiçbir terimi herhangi bir $\mathrm{LM}(f_i)$'ye bölünmez. Her $j < i$ için $q_i\,\mathrm{LM}(f_i)$'nin hiçbir terimi $\mathrm{LM}(f_j)$'ye bölünmez. Sabit tutulan bir listeye bölmedeki bölümlerin ve kalanın $f$'ye göre $k$-doğrusal olduğunu çıkarın.
:::

::: exercise exr:grob-criterion {level=3}
$g_1, \dots, g_s \in P$ sıfırdan farklı ve $L_{ij}$, $\mathrm{LM}(g_i)$ ile $\mathrm{LM}(g_j)$'nin en küçük ortak katı olsun. $a_l \ne 0$ olan her durumda $\mathrm{LM}(a_l g_l) < L_{ij}$ olmak üzere $S(g_i, g_j) = \sum_l a_l g_l$ ise $(i, j)$ çiftine *iyi* diyelim.

1. $S(g_i, g_j)$'nin bir standart gösterimi varsa çiftin iyi olduğunu gösterin. Bütün çiftler iyi ise $\{g_1, \dots, g_s\}$'nin $(g_1, \dots, g_s)$'nin bir Gröbner tabanı olduğunu ispatlayın.
2. $\mathrm{LM}(g_l)$'nin $L_{ij}$'yi böldüğünü ve $(i, l)$ ile $(l, j)$ çiftlerinin iyi olduğunu varsayın. $(i, j)$'nin iyi olduğunu ispatlayın. @fig:grob-buchberger içindeki beş $g_1, \dots, g_5$ polinomu için kontrol gerektirmeyen beş çift bulun.
:::

::: exercise exr:grob-reduced {level=3}
1. $G$, $I$'nın bir Gröbner tabanı olsun. Önce, $\mathrm{LM}(g)$ başka bir $g' \in G$ için $\mathrm{LM}(g')$'ye bölündüğü sürece bir $g$ elemanını çıkarın. Sonra elemanların yerine, birbiri ardına, ötekilere bölünmelerinden kalanları koyun ve onları monik yapın. Sonucun indirgenmiş Gröbner tabanı olduğunu ispatlayın.
2. $k[x, y, z]$ içinde $(y - x^2, z - x^3)$ ve $(x^2 - y, xy - z)$'nin eşit olup olmadığına karar verin.
3. $K$, $k$'yi içeren bir cisim ve $IK$, $K[x_1, \dots, x_n]$'nin $I$ ile üretilen ideali olsun. $I$ ve $IK$'nin indirgenmiş Gröbner tabanının aynı olduğunu ve $IK \cap P = I$ olduğunu ispatlayın.
:::

::: exercise exr:grob-elimination {level=3}
$0 < l < n$ olsun. $x_1, \dots, x_l$'den birini içeren her tek terimli $x_{l + 1}, \dots, x_n$'nin her tek terimlisinden büyükse $P$ üzerindeki bir tek terimli sıralaması $l$ için *yok etme özelliğini* taşır.

1. @thm:grob-elimination teoreminin böyle bir sıralama ve bu $l$ için geçerli olduğunu gösterin.
2. Önce $x_1, \dots, x_l$'ye göre toplam dereceyi karşılaştırın, eşitlik durumunda grevlex'i kullanın. Bunun, $l$ için yok etme özelliğini taşıyan bir tek terimli sıralaması olduğunu ispatlayın.
3. $(y - x^2, z - x^3)$ idealinin $x > y > z$ ile grevlex'te indirgenmiş Gröbner tabanı $\{x^2 - y, xy - z, y^2 - xz\}$'dir. Bunu ispatlayın. Bu tabanın $k[y, z]$ içindeki elemanlarını $I_1$ idealiyle karşılaştırın.
:::

::: exercise exr:grob-finite {level=3}
$G$, bir $I \ne P$ idealinin bir Gröbner tabanı olsun.

1. $P/I$'nın $k$ üzerindeki boyutunun ancak ve ancak her $i$ için $x_i$'nin bir kuvveti $G$'nin bir elemanının baş tek terimlisi ise sonlu olduğunu ispatlayın.
2. Bu durumda $I$'nın $\overline{k}^n$ içinde en çok $\dim_k P/I$ sıfırı olduğunu ispatlayın. $m$ farklı nokta için, bunlardan birinde $1$, ötekilerde $0$ olan, $\overline{k}$ üzerinde polinomlar bulun.
3. $(x^3 - y^2, xy^2 - x)$'in $\overline{k}^2$ içindeki sıfırlarını bulun ve sayılarını @fig:grob-staircase içinden gelen $8$ boyutuyla karşılaştırın. $k$ içinde $6 \ne 0$ olduğunu varsayın.
:::

::: exercise exr:grob-buchberger-thesis {level=4 source=buchberger1965}
Buchberger'in tezinin Kısım 5 ve 6'sının, tek terimlilerin bütün çarpımlarından üreteç çiftlerine nasıl geldiğini ve hangi çiftlerin atlanabileceğini okuyun.

1. Onun kuralını ispatlayın: $\mathrm{LM}(f)$ ile $\mathrm{LM}(g)$'nin ortak değişkeni yoksa $S(f, g)$'nin $f$ ve $g$ ile bir standart gösterimi vardır.
2. Tezin ilk örneği, değişkenlerin adları farklı olmak üzere, $\mathbb{Q}[x, y, z]$'nin $(x^2 - 2y + x,\ xz - z,\ z^2 - 2z + y)$ idealidir. Algoritmayı grlex'te çalıştırın ve kuralın atladığı çiftleri listeleyin. İndirgenmiş Gröbner tabanını ve $\mathbb{Q}[x, y, z]/I$'nın bir tabanını bulun.
:::

::: exercise exr:grob-mayr-meyer {level=4 source=mayrmeyer1982}
1. $n \ge 2$ ve $d \ge 2$ için $I = (x_1 - x_2^d,\ x_2 - x_3^d,\ \dots,\ x_{n - 1} - x_n^d)$ olsun. Lex'te ve grevlex'te indirgenmiş Gröbner tabanlarını ve her birindeki en büyük dereceyi bulun.
2. 1\. maddedeki derece $n$'ye göre üsteldir. Mayr ve Meyer'in $n$'ye göre çift üstel dereceleri nasıl zorunlu kıldığını okuyun. Onların alt sınırını @eq:nlst-hermann üst sınırıyla karşılaştırın.
:::

::: exercise exr:grob-compute {level=2 compute=true}
Rasyonel katsayılarla Buchberger algoritması için bir program yazın. $(y - x^2, z - x^3)$'ün $x > y > z$ ile lex'te indirgenmiş Gröbner tabanını hesaplayın ve @eq:grob-cubic-lex ile karşılaştırın. Sonra onu $z > y > x$ ile lex'te hesaplayın. Büyüklük farkını açıklayın.
:::

::: exercise exr:grob-lean {level=2 lean=true}
@thm:grob-division teoremini Lean'de Mathlib ile ispatlayın. Orada `m.degree f`, `m` tek terimli sıralaması için $\mathrm{LM}(f)$'nin üssüdür ve $f = 0$ için $0$'dır. `≼[m]` sembolü üsleri `m` sıralamasında karşılaştırır, üsler üzerinde `≤` ise bir tek terimlinin öbürünü böldüğü anlamına gelir.

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  sorry
```
:::

::: lean exr:grob-lean
:::

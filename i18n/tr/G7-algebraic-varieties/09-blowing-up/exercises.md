---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/09-blowing-up/exercises.md
source_hash: "a3301bad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi $k$, cebirsel kapalı bir cisimdir.

::: exercise exr:blw-two-charts {level=1}
$xy = x^3 + y^3$'ün orijindeki öz dönüşüğünü iki haritada da bulun. Hangi dalı hangi haritada görürsünüz?
:::

::: exercise exr:blw-cone-point {level=1}
$\mathbb{A}^3$ içindeki $x^2 + y^2 = z^2 + z^3$ yüzeyinin orijindeki teğet konisini bulun. Karakteristik $2$'de ne olur?
:::

::: exercise exr:blw-seven {level=1}
$y^2 = x^7$ eğrisini orijinin üzerinde kaç patlatma pürüzsüz yapar? $\delta$'yı bulun ve $k[t^2, t^7]$ halkasıyla karşılaştırın.
:::

::: exercise exr:blw-line-class {level=1}
$p_1, p_2, p_3$, bir $L \subseteq \mathbb{P}^2$ doğrusu üzerinde üç farklı nokta, $p_4$, $L$'nin dışında bir nokta ve $M$, $p_1$ ve $p_4$'ten geçen doğru olsun. Dört noktayı patlatın. $L$ ve $M$'nin öz dönüşüklerinin sınıflarını, öz kesişim sayılarını ve çarpımlarını bulun. Çarpım iki eğri hakkında ne söyler?
:::

::: exercise exr:blw-ordinary {level=2}
$p$, katlı çarpanı olmayan bir düzlem eğrisi üzerinde katlılığı $m \ge 2$ olan bir nokta olsun. $p$'nin ancak ve ancak öz dönüşüğün $p$'nin üzerinde $m$ farklı noktası varsa adi bir $m$ katlı nokta olduğunu ispatlayın. O zaman bu noktaların pürüzsüz olduğunu, $E$'nin eğriye orada teğet olmadığını ve $\delta(p) = m(m - 1)/2$ olduğunu gösterin.
:::

::: exercise exr:blw-near-34 {level=2}
$f = y^3 - x^4$ olsun.

1. $f$'nin orijindeki ve orijine sonsuz yakın, eğri üzerindeki noktalardaki katlılıklarını ve $\delta$'yı bulun. $k[t^3, t^4]$ ile karşılaştırın.
2. $f$'nin $y = 0$ ile, $x = 0$ ile ve $y^2 = x^3$ ile orijindeki kesişim sayılarını @thm:blw-noether ile hesaplayın.
:::

::: exercise exr:blw-not-affine {level=2}
$B$, $\mathbb{A}^2$'nin orijindeki patlatması olsun. $B$'nin afin olmadığını ispatlayın. Sonra $B$ üzerindeki her regüler fonksiyonun, bir $f \in k[x, y]$ polinomuyla $f \circ \sigma$ olduğunu ispatlayın.
:::

::: exercise exr:blw-a6 {level=2}
1. $\operatorname{char} k = 0$ olsun. $A_6$ tipinde bir noktası olan indirgenemez bir kuartiğin rasyonel olduğunu ve başka tekil noktasının olmadığını ispatlayın.
2. $\operatorname{char} k \ne 2$ olsun. @exr:pcrv-parabola gereğince $(yz - x^2)^2 = xy^3$ kuartiğinin $[0 : 0 : 1]$'de $A_6$ tipinde bir noktası vardır. Eğri üzerindeki, bu noktaya sonsuz yakın noktaların katlılıklarını patlatarak bulun. Sonra $c \in k$ olan $[c^2 : c^4 : 1 + c^3]$'lerin bu kuartiğin noktaları olduğunu gösterin. $c$'yi noktadan nasıl bulursunuz?
:::

::: exercise exr:blw-conics {level=2}
$\kappa$ kuadratik Cremona dönüşümü olsun. $\kappa$'nın, @prop:blw-cremona önermesindeki üç $p_1, p_2, p_3$ noktasından geçen indirgenemez konikleri, bu noktaların hiçbirini içermeyen doğrulara taşıdığını ispatlayın. $p_1$ ve $p_2$'yi içeren, ama $p_3$'ü içermeyen indirgenemez koniklerin görüntüleri nedir? @exr:mrat-cremona-line ile karşılaştırın.
:::

::: exercise exr:blw-quadric {level=3}
@prop:blw-quadric önermesini ispatlayın.
:::

::: exercise exr:blw-cone-resolved {level=3}
$F \in k[x, y, z]$, derecesi $d \ge 1$ olan pürüzsüz bir form ve $X = V(F) \subseteq \mathbb{A}^3$ olsun. $X$'in $0$'daki patlatmasının pürüzsüz olduğunu ve $E$'nin $V(F) \subseteq \mathbb{P}^2$ eğrisine izomorf olduğunu ispatlayın. $X$ hangi $d$'ler için $0$'da pürüzsüzdür?
:::

::: exercise exr:blw-hyperelliptic {level=3}
$\operatorname{char} k = 0$ olsun ve $f \in k[x]$'in derecesi $5$ ya da $6$ ve bütün kökleri basit olsun. $y^2 = f(x)$ ile verilen projektif eğrinin geometrik cinsini @thm:blw-genus ile bulun. @ex:cdiv-double-covering ile karşılaştırın.
:::

::: exercise exr:blw-dual-cubic {level=3}
$\operatorname{char} k = 0$ olsun, $C = V(F)$ pürüzsüz bir kübik ve $C^*$ onun dual eğrisi (@def:tspc-dual) olsun. $C \to C^*$, $p \mapsto T_pC$'nin $C^*$'ın bir çözülmesi olduğunu ve $C^*$'ın tekil noktalarının dokuz sivri nokta olduğunu ispatlayın. @exr:bzt-dual-degree gereğince $C^*$'ın derecesi $6$'dır. Bunu çözülmeyle yeniden ispatlayın. Cins formülünü kontrol edin. *İpucu:* bir $p$ noktasının yakınında eğri, uygun afin koordinatlarda $v = au^2 + bu^3 + \cdots$'dır.
:::

::: exercise exr:blw-total {level=3}
$p$, bir $S$ yüzeyinin pürüzsüz bir noktası olsun ve $f \in \mathcal{O}_{S, p}$, $\mathfrak{m}_p^m$'de olsun ama $\mathfrak{m}_p^{m + 1}$'de olmasın. Her $q \in E$ noktasının yakınında $f \circ \sigma = e^mf'$ olduğunu ispatlayın; burada $e$, $E$'nin bir denklemidir ve $f'$, $E$ üzerinde özdeş olarak $0$ olmayan regüler bir fonksiyondur. Demek ki toplam dönüşük $E$'yi $m$ katlılığıyla içerir. Sonra $\mathbb{P}^2$'nin noktalarının patlatılması için, bir toplam dönüşüğün sınıfı ile $E_i$'nin sınıfının çarpımının $0$ olduğunu gösterin.
:::

::: exercise exr:blw-noether-ordinary {level=4 source=noether1871}
$\operatorname{char} k = 0$ olsun. Her biri uygun koordinatlarda alınan sonlu sayıda kuadratik Cremona dönüşümünün, verilen indirgenemez bir düzlem eğrisini, yalnızca adi katlı noktaları olan bir eğriye taşıdığını ispatlayın. *İpucu:* $p$, adi olmayan bir katlı nokta olsun. $p$'yi $[0 : 0 : 1]$'e koyun ve koordinat doğrularını olabildiğince genel seçin. Sonra $\delta$'nın adi olmayan noktalar üzerinden toplamını inceleyin.
:::

::: exercise exr:blw-double-points {level=4 source=duval1934}
$\operatorname{char} k \ne 2$ olsun. $\mathbb{A}^3$ içindeki bir yüzeyin tekil noktalarını, yüzey pürüzsüz oluncaya kadar patlatır ve bir diyagram çizeriz: her istisnai eğri için bir nokta ve bunlardan ikisi kesişiyorsa bir kenar.

1. $n \ge 1$ olan $xy = z^{n + 1}$ yüzeyi için diyagramın $n$ noktalı bir zincir olduğunu ve bütün istisnai eğrilerin $\mathbb{P}^1$'e izomorf olduğunu ispatlayın.
2. $x^2 + yz(y + z) = 0$ yüzeyi için diyagramın dört noktası olduğunu ve bunlardan birinin öteki üçüne bağlı olduğunu ispatlayın.
:::

::: exercise exr:blw-compute {level=2 compute=true}
$\operatorname{char} k = 0$ olsun. $1 \le a, b \le 7$ için $y^a = x^b + 1$ eğrilerinin geometrik cinsini @alg:blw-genus ile hesaplayın. Sonucu, $x$ fonksiyonu için Riemann-Hurwitz formülüyle (@thm:cdiv-hurwitz) karşılaştırın ve $a$, $b$ ve $\gcd(a, b)$ cinsinden bir formül bulun.
:::

::: exercise exr:blw-lean {level=2 lean=true}
Düğüm için hesabın iki adımını Lean'de ispatlayın: birinci haritada $x^2$'ye bölme ve $x \ne 0$ olan bir noktadaki eğimin denklemi.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

example {R : Type*} [CommRing R] (x s : R) :
    (x * s) ^ 2 - x ^ 3 - x ^ 2 = x ^ 2 * (s ^ 2 - x - 1) := by
  sorry

example {k : Type*} [Field k] {x y : k} (hx : x ≠ 0) :
    y ^ 2 = x ^ 3 + x ^ 2 ↔ (y / x) ^ 2 = x + 1 := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, bir noktadaki teğet doğruları farklı olan iki eğrinin patlatmadan sonra $E$ üzerinde neden ortak noktası olmadığını açıklayın.
- Grubunuzla tartışın: bir sivri nokta ve pürüzsüz bir nokta tek bir patlatmadan sonra birbirine benzer. Sivri nokta hakkındaki bilgi nereye gitti?
- Ana fikri kendi sözlerinizle anlatın: sonsuz yakın noktaların katlılıkları nasıl hem bir kesişim sayısı hem de bir cins verir?
- Proje: gerçek $y^2 = x^3 + tx^2$ eğrisini ve öz dönüşüğünü $t$'nin birkaç değeri için çizin. $t$, $0$'dan geçerken $E$ yakınında ne olduğunu betimleyin.

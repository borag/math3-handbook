---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/11-cubic-surfaces/exercises.md
source_hash: "b8f3095b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, alıştırma başka bir şey söylemedikçe, $k$, karakteristiği ne olursa olsun, cebirsel kapalı bir cisimdir.

::: exercise exr:cubs-triple-plane {level=1}
$\operatorname{char} k \ne 3$ için $xyz = w^3$ yüzeyinin bütün tekil noktalarını bulun. Hangi $z = cw$ ve $z = cx$ düzlemleri yüzeyi, katlı çarpanı olan bir kübikte keser? @prop:cubs-plane-sections ile karşılaştırın.
:::

::: exercise exr:cubs-clebsch-line {level=1}
Clebsch köşegen yüzeyinin hangi üç doğrusu $[1 : -1 : 0 : 0 : 0]$ noktasından geçer? Bu noktadan neden daha fazla doğru geçmez?
:::

::: exercise exr:cubs-ten {level=1}
$a_1$ ile kesişen on doğruyu Schläfli'nin gösterimiyle listeleyin ve onları $a_1$'den geçen beş tane üç teğetli düzleme ayırın. Aynısını $c_{12}$ için yapın.
:::

::: exercise exr:cubs-fermat-tritangent {level=2}
$\operatorname{char} k \ne 2, 3$ olsun. Fermat yüzeyinin $45$ tane üç teğetli düzlemini listeleyin. Bunların hangilerinde üç doğru aynı noktadan geçer?
:::

::: exercise exr:cubs-triple-cover {level=2}
$\operatorname{char} k \ne 3$ ve $f(x, y, z)$, $3$ dereceli pürüzsüz bir form olsun.

1. $w^3 = f(x, y, z)$'nin pürüzsüz bir kübik yüzey olduğunu gösterin.
2. $f = 0$ eğrisinin bir $p$ noktasındaki bir $t$ teğet doğrusuna, $t$ üzerinde $f$'nin $p$'de mertebesi $3$ olan bir sıfırı varsa, bir *büküm teğeti* denir. $t$'den ve $[0 : 0 : 0 : 1]$'den geçen düzlemin yüzeyi, aynı noktadan geçen üç doğruda kestiğini gösterin.
3. $f = 0$ eğrisinin tam dokuz büküm teğeti vardır. Bunun @thm:cubs-27 teoreminden çıktığını gösterin.
:::

::: exercise exr:cubs-third-line {level=2}
$l$ ve $m$, pürüzsüz bir $S$ kübik yüzeyinin kesişen iki doğrusu olsun. $S$'nin, $l, m, n$ üç teğetli bir düzlemin doğruları olacak biçimde tam olarak bir $n$ doğrusu olduğunu gösterin. $a_1, b_2$ ve $a_1, c_{12}$ ve $c_{14}, c_{26}$ çiftleri için $n$'yi bulun. $S$'nin $l$'yi de $m$'yi de kesmeyen bir doğrusunun $n$'yi kestiğini gösterin.
:::

::: exercise exr:cubs-skew-pairs {level=2}
$216$ aykırı doğru çiftini, Schläfli'nin gösterimindeki türlerine göre yeniden sayın. $c_{12}$ kaç aykırı çift için beş transversalden biridir?
:::

::: exercise exr:cubs-forty-five {level=2}
1. $45$ tane üç teğetli düzlemi Schläfli'nin gösterimiyle, iki türe ayırarak listeleyin.
2. $H$ ve $H'$, $S$'nin ortak bir doğrusunu içermeyen iki tane üç teğetli düzlem olsun. $S$'nin $H$ içindeki her doğrusunun, $S$'nin $H'$ içindeki tam olarak bir doğrusuyla kesiştiğini gösterin.
:::

::: exercise exr:cubs-cayley-lines {level=2}
@eq:cubs-cayley Cayley yüzeyinin tam dokuz doğru içerdiğini gösterin. Denklemini $xy(z + w) = -zw(x + y)$ olarak yazın ve bir doğru üzerindeki çarpanlara bakın.
:::

::: exercise exr:cubs-three-lines {level=3}
@prop:cubs-three-lines önermesinin 3. maddesini ispatlayın. Yani pürüzsüz bir $S$ kübik yüzeyinin bir $p$ noktası, ancak ve ancak teğet düzlemiyle kesit üzerinde katlılığı $3$ ise $S$'nin tam üç doğrusu üzerindedir.
:::

::: exercise exr:cubs-multiple-root {level=3}
$F$, $l$ doğrusu üzerinde $0$ olan $3$ dereceli bir form olsun. $p \notin l$, $F$'nin bir tekil noktası, yani $F$ ve türevlerinin $0$ olduğu bir nokta olsun.

1. $\Delta = 0$ olduğunu ya da $l$ ve $p$'den geçen düzlemin $\Delta$'nın katlı bir sıfırı olduğunu gösterin.
2. Cayley yüzeyi ve $x + y = z + w = 0$ doğrusu için $\Delta$'yı hesaplayın.
3. $\Delta = 0$'ın, bir kübik eğri üzerindeki bir koni için ortaya çıktığını gösterin.
:::

::: exercise exr:cubs-seventy-two {level=3}
Bütün altılıları Schläfli'nin gösterimiyle bulun ve onları $a_i$ doğrularının sayısına göre sıralayın. Sonra $36$ çift altılıyı listeleyin.
:::

::: exercise exr:cubs-four-parameters {level=3}
1. $S$ pürüzsüz bir kübik yüzey olsun. $\mathbb{P}^3$'ün yalnızca sonlu sayıda projektif dönüşümünün $S$'yi kendisine gönderdiğini gösterin.
2. Kübik yüzeyler bir $\mathbb{P}^{19}$'un noktalarıdır ve pürüzsüz olanlar açık bir $U$ alt kümesidir. Verilen bir $S$'den projektif dönüşümlerle elde edilen yüzeylerin, kapanışının boyutu $15$ olan bir küme oluşturduğunu gösterin. Bu anlamda pürüzsüz kübik yüzeyler $19 - 15 = 4$ parametreye bağlıdır.
3. $4$ sayısını düzlemin altı noktasından yeniden bulun.
:::

::: exercise exr:cubs-fermat-group {level=3}
$\operatorname{char} k \ne 3$ olsun. Koordinatların permütasyonlarının ve koordinatların $1$'in küpkökleriyle çarpımlarının, Fermat yüzeyini kendisine gönderen $648$ projektif dönüşümden oluşan bir grup verdiğini gösterin. Bunun $27$ doğrunun hepsini birbirine bağladığını gösterin. Kaç elemanı verilen bir doğruyu sabit bırakır?
:::

::: exercise exr:cubs-real-lines {level=4 source=segre1942}
$S$, gerçek katsayılı pürüzsüz bir kübik yüzey olsun. Karmaşık eşlenik alma, konfigürasyonun $\tau^2 = 1$ olan bir $\tau$ simetrisini verir.

1. $S$'nin gerçek bir $l$ doğrusu olduğunu gösterin.
2. Eşlenik alma, $l$'den geçen beş tane üç teğetli düzlemi permüte eder. $t$, yerlerini değiştirdiği düzlem çiftlerinin sayısı olsun. $n$, öteki iki doğrusu yer değiştiren gerçek düzlemlerin sayısı olsun. $l$'yi kesen gerçek doğruların sayısını $t$ ve $n$ ile ifade edin.
3. $l$ ile kesişmeyen $16$ doğrunun her biri, beş düzlemin her birinde öteki iki doğrunun tam olarak birini keser. Beş doğruluk bu seçimlerin herhangi ikisinin her zaman çift sayıda düzlemde farklı olduğunu ve bunların birinden çift sayıda düzlemde farklı olan $16$ seçimin hepsinin ortaya çıktığını gösterin.
4. $S$'nin $27$, $15$, $7$ ya da $3$ gerçek doğrusu olduğu sonucuna varın.
:::

::: exercise exr:cubs-monodromy {level=4 source=harris1979}
Pürüzsüz bir $S$ kübik yüzeyi ile doğrularının sıralı bir $(l_1, \dots, l_6)$ altılısından oluşan bütün ikililerin $M$ kümesini ele alın.

1. Her sıralı altılının, @thm:cubs-six-points teoremindeki gibi uygun bir $S \to \mathbb{P}^2$ dönüşümü için $a_1, \dots, a_6$ doğrularından oluştuğunu gösterin.
2. $V$, $(\mathbb{P}^2)^6$ içinde kübikler için genel konumda noktaların altılılarının açık kümesi olsun. $V$'nin, üzerlerinde altı noktadan geçen kübiklerin polinomlarla verilen bir tabanının bulunduğu $V'$ açık kümeleriyle örtüldüğünü gösterin. $M$'nin, indirgenemez $V' \times \mathrm{GL}_4(k)$ varyetelerinin görüntülerinin bir birleşimi olduğu sonucuna varın.
3. Pürüzsüz karmaşık kübik yüzeylerin uzayındaki kapalı bir yol $27$ doğruyu hareket ettirir ve bir simetri verir. İndirgenemez bir karmaşık varyetenin, öz bir kapalı alt kümesi çıkarıldığında da, bağlantılı olduğu olgusunu kullanın. $51\,840$ simetrinin hepsinin böyle yollardan geldiği sonucuna varın.
:::

::: exercise exr:cubs-random {level=2 compute=true}
$\mathbb{F}_7$ üzerinde, cebirsel kapanış üzerinde pürüzsüz olan $3$ dereceli rastgele $1000$ form seçin. Her yüzey üzerinde $\mathbb{F}_7$ üzerindeki doğruları sayın. Hangi sayılar ortaya çıkar ve ortalama değerleri nedir? Pürüzsüzlüğü test etmek için önce şunu gösterin: $F$'nin dört türevinin $3$ dereceli bütün tek terimlilerle çarpımları $5$ dereceli formların uzayını geriyorsa $F$ pürüzsüzdür.
:::

::: exercise exr:cubs-lean {level=1 lean=true}
$\zeta^3 = \eta^3 = 1$ olan $[-\zeta y : y : -\eta w : w]$ noktaları, @eq:cubs-fermat-lines doğrularından birini oluşturur. Bunların Fermat yüzeyi üzerinde olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Algebra.Field.Basic

example {K : Type*} [Field K] (ζ η y w : K) (h : ζ ^ 3 = 1) (h' : η ^ 3 = 1) :
    (-(ζ * y)) ^ 3 + y ^ 3 + (-(η * w)) ^ 3 + w ^ 3 = 0 := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, $27$ sayısını bulmak için doğrulardan oluşan düzlemsel bir üçgenin neden yettiğini açıklayın.
- Grubunuzla tartışın: teorem neden pürüzsüz yüzeyleri, cebirsel kapalı bir cismi ve projektif uzayı gerektirir? Her biri için bir örnek verin.
- Ana fikri kendi sözlerinizle anlatın: düzlemin altı noktası, uzayda $27$ doğrusu olan bir yüzeyi nasıl verir?
- Proje: Clebsch köşegen yüzeyinin, $27$ doğrusuyla birlikte, kâğıt üzerinde, ekranda ya da bir 3B yazıcıyla bir modelini yapın. On Eckardt noktasını işaretleyin.

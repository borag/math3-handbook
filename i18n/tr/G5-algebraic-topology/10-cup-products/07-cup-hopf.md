---
title: "Hopf değişmezi"
source: content/G5-algebraic-topology/10-cup-products/07-cup-hopf.md
source_hash: "9f4d3471"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S^3$ ve $S^2$'nin homolojileri farklı derecelerdedir, dolayısıyla homoloji bir $S^3 \to S^2$ dönüşümünün sıfıra homotop olup olmadığını söyleyemez. Hopf sıfıra homotop olmayan böyle bir dönüşüm ve bunu saptayan bir tam sayı buldu. Bu kısım o tam sayıyı bir kup karesiyle tanımlar ve onu Hopf'un $h$ dönüşümü için hesaplar.

## Tanım

$n \ge 2$ olsun ve $f \colon S^{2n-1} \to S^n$ bir dönüşüm olsun. $S^n$'ye $f$ ile bir $2n$-hücre yapıştırın ve $C_f = S^n \cup_f e^{2n}$ olsun. Bu, $0$, $n$ ve $2n$ boyutlarının her birinde bir hücresi olan bir CW kompleksidir. $n \ge 2$ olduğundan hücresel sınır dönüşümleri $0$'dır, dolayısıyla $k = 0, n, 2n$ için $H^k(C_f) \cong \mathbb{Z}$, öteki durumlarda $H^k(C_f) = 0$'dır. $a$, $H^n(C_f)$'yi ve $b$, $H^{2n}(C_f)$'yi üretsin.

::: definition def:cup-hopf-invariant (Hopf değişmezi) {lean="none: the definition uses singular cohomology, which Mathlib does not have"}
$f$'nin **Hopf değişmezi** (Hopf invariant), şu koşulu sağlayan $H(f)$ tam sayısıdır:
$$ a \smile a = H(f) \, b . $$ {#eq:cup-hopf}
:::

$b$'nin işareti $H(f)$'yi $- H(f)$'ye çevirir, dolayısıyla $H(f)$ işaret farkıyla tanımlıdır. $f$ ve $f'$ homotop ise $C_f$ ve $C_{f'}$, $S^n$ üzerinde birim dönüşüm olan bir dönüşümle homotopi denktir [@hatcher2002, Önerme 0.18], dolayısıyla $| H(f) | = | H(f') |$'dür.

::: proposition prop:cup-hopf-basic (İlk özellikler) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$n \ge 2$ ve $f \colon S^{2n-1} \to S^n$ olsun.

1. $n$ tek sayı ise $H(f) = 0$'dır.
2. $f$ sıfıra homotop ise $H(f) = 0$'dır.
:::

::: proof
1. @thm:cup-commutative gereğince $a \smile a = (-1)^{n^2} a \smile a = - a \smile a$'dır. Demek ki $2 H(f) b = 0$'dır ve $H^{2n}(C_f) \cong \mathbb{Z}$'nin mertebesi $2$ olan elemanı yoktur.
2. @prop:htpy-nullhomotopic-extends gereğince $f$, bir $F \colon D^{2n} \to S^n$ dönüşümüne genişler. $S^n$ üzerinde birim dönüşüm ve hücre üzerinde $F$, bir $r \colon C_f \to S^n$ dönüşümü verir; bu, @lem:cw-topology gereğince süreklidir ve $i \colon S^n \to C_f$ içerme dönüşümü için $r i = 1$'dir. $(C_f, S^n)$ çiftinin dizisi gereğince $i^*$, $n$ derecesinde bir izomorfizmadır, dolayısıyla $H^n(S^n)$'nin bir $u$ üreteci için $a = \pm r^* u$'dur. O zaman $H^{2n}(S^n) = 0$ olduğundan $a \smile a = r^*(u \smile u) = 0$'dır.
:::

Demek ki $H(f) \ne 0$ olan bir dönüşüm sıfıra homotop değildir. $n$ tek sayı iken değişmez hiçbir bilgi vermez.

## Hopf'un dönüşümü

$S^3 = \{ (z_1, z_2) \in \mathbb{C}^2 : |z_1|^2 + |z_2|^2 = 1 \}$ olsun ve $\mathbb{C}P^1$'i $S^2$ ile özdeşleştirin (@prop:cw-projective). Hopf'un dönüşümü şudur:
$$ h \colon S^3 \to \mathbb{C}P^1 , \qquad h(z_1, z_2) = [z_1 : z_2] . $$ {#eq:cup-hopf-map}
$h$'nin bir nokta üzerindeki lifi $\{ (\lambda z_1, \lambda z_2) : |\lambda| = 1 \}$ çemberidir. Herhangi iki lif, @fig:cup-hopf-linking içinde $\mathbb{R}^3$'e bir stereografik izdüşümden sonra görüldüğü gibi, $S^3$'te birbirine halka gibi geçmiş iki çemberdir.

::: figure fig:cup-hopf-linking {fig=g5-cup-hopf-linking width=0.85}
$h \colon S^3 \to S^2$'nin, $S^3$'ün bir noktasından stereografik izdüşümle $\mathbb{R}^3$'te çizilmiş lifleri. Her lif bir çemberdir, bunlardan sonsuzdaki noktadan geçen biri düşey eksendir ve herhangi iki lif birbirine bir kez geçmiştir.
:::

::: theorem thm:cup-hopf-map (Hopf'un dönüşümü) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$C_h$ uzayı $\mathbb{C}P^2$'dir ve $H(h) = \pm 1$'dir. Demek ki $h$ sıfıra homotop değildir.
:::

::: proof
@prop:cw-projective önermesinin 2. maddesi gereğince $\mathbb{C}P^2$, $S^3 \to \mathbb{C}P^1$ bölüm dönüşümüyle, yani $h$ ile, bir $4$-hücre yapıştırılmış $\mathbb{C}P^1$'dir. Karakteristik dönüşümü $w \in D^4 \subseteq \mathbb{C}^2$'yi $[w_1 : w_2 : \sqrt{1 - |w|^2}]$'ye gönderir. Demek ki $C_h = \mathbb{C}P^2$'dir. @thm:cup-projective gereğince, $H^2$'nin $\alpha$ üreteci için $\alpha \smile \alpha$, $H^4(\mathbb{C}P^2)$'yi üretir. Demek ki $H(h) = \pm 1$'dir ve @prop:cup-hopf-basic gereğince $h$ sıfıra homotop değildir.
:::

Her $S^3 \to S^2$ dönüşümü bütün $\tilde{H}_k$ grupları üzerinde $0$ indükler, dolayısıyla homoloji $h$'yi saptayamaz. Hopf'un kendi değişmezi, iki noktanın ters görüntülerinin bağlanma sayısıydı; bu, $h$ için $1$'dir (@exr:cup-hopf1931).

## Adams teoremi

Kuaterniyonlarla aynı yapı, $C_f$ uzayı kuaterniyonik projektif düzlem olan bir $S^7 \to S^4$ dönüşümünü, oktonyonlar ise bir $S^{15} \to S^8$ dönüşümünü verir. İkisinin de Hopf değişmezi $\pm 1$'dir. Her çift $n$ için Hopf değişmezi $2$ olan bir dönüşüm vardır [@hatcher2002, Kısım 4.B]. $1$ değişmezi seyrektir: Adams, $f \colon S^{2n-1} \to S^n$ için $H(f) = \pm 1$ ise $n = 2$, $4$ ya da $8$ olduğunu ispatladı [@adams1960]. İspatı, kohomoloji üzerinde kup çarpımından daha ince işlemler kullanır. Çift doğrusal olan ve sıfır böleni olmayan bir $\mathbb{R}^m \times \mathbb{R}^m \to \mathbb{R}^m$ çarpımı, $m \ge 2$ için, Hopf'un bir inşasıyla, Hopf değişmezi $\pm 1$ olan bir $S^{2m-1} \to S^m$ dönüşümü verir. Demek ki Adams teoremi, böyle çarpımların yalnızca $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$ ve $\mathbb{O}$ için olduğu gibi $m = 1, 2, 4, 8$ için var olmasını gerektirir.

::: check chk:cup-hopf
1. @def:cup-hopf-invariant neden $n \ge 2$ gerektirir? Derecesi $d$ olan bir $f \colon S^1 \to S^1$ dönüşümü için $C_f$'yi betimleyin.
2. $h$'nin $(1, 0)$'dan geçen lifinin $\{ (\lambda, 0) : |\lambda| = 1 \}$ çemberi olduğunu gösterin ve $(0, 1)$'den geçen lifi bulun.
3. @prop:cup-hopf-basic ile, her $S^5 \to S^3$ dönüşümünün Hopf değişmezinin $0$ olduğunu gösterin.
:::

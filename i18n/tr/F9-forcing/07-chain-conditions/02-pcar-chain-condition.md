---
title: θ-zincir koşulu
source: content/F9-forcing/07-chain-conditions/02-pcar-chain-condition.md
source_hash: "b1fc2e7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 6'da antizincirleri sayılabilir olan kısmi sıralı kümeler kullanıldı. Şimdi “sayılabilir” yerine “büyüklüğü $\theta$'dan küçük” koyuyoruz.

::: definition def:pcar-cc (θ-zincir koşulu)
$\theta$ sonsuz bir kardinal olsun. Bir $\mathbb{P}$ zorlama kısmi sıralı kümesindeki her antizincirin büyüklüğü $\theta$'dan küçükse, $\mathbb{P}$ **θ-zincir koşulu**nu (θ-chain condition) sağlar ya da *$\theta$-cc'ye sahiptir* denir.
:::

@def:cnch-ccc içindeki ccc, $\omega_1$-cc'dir. $\theta \le \theta'$ ise $\theta$-cc, $\theta'$-cc'yi verir. $\theta$, $M$'nin sonsuz bir kardinali ise ve tanım $M$'de doğruysa, bir $\mathbb{P} \in M$ kısmi sıralı kümesi *$M$'de* $\theta$-cc'ye sahiptir: $\mathbb{P}$'nin her $A \in M$ antizinciri, $M$'de $|A| < \theta$ koşulunu sağlar. Ad, bir antizincirin iyi sıralı bir zincire dönüştürülebildiği Boole cebirlerinden gelir.

$\theta = \omega$ durumuna izin verilir. Bu durum, bütün antizincirlerin sonlu olduğunu söyler. @exr:pcar-finite böyle bir kısmi sıralı kümenin zorlama için hiçbir işe yaramadığını gösterir.

::: proposition prop:pcar-small (Küçük kısmi sıralı kümeler)
$|\mathbb{P}| < \theta$ ise $\mathbb{P}$, $\theta$-cc'ye sahiptir. Dolayısıyla sonsuz bir $\mathbb{P}$ kısmi sıralı kümesi $|\mathbb{P}|^+$-cc'ye sahiptir.
:::

::: proof
Bir antizincir, $\mathbb{P}$'nin bir alt kümesidir.
:::

## Yaklaşımlar

Sıradaki lemma, $\theta = \omega_1$ durumu olan @lem:cnch-approximation sonucunu içerir.

::: lemma lem:pcar-approximation (Küçük kümelerle yaklaşım)
$\theta$, $M$'nin sonsuz bir kardinali olsun, $\mathbb{P} \in M$, $M$'de $\theta$-cc'ye sahip olsun ve $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun. $A, B \in M$ olsun ve $f \in M[G]$, $A$'dan $B$'ye bir fonksiyon olsun. O zaman tanım kümesi $A$ olan öyle bir $F \in M$ fonksiyonu vardır ki her $a \in A$ için $f(a) \in F(a) \subseteq B$ ve $M$'de $|F(a)| < \theta$ olur.
:::

::: proof
$\dot{f}$, $f$ için bir ad olsun. @thm:fnam-truth gereğince bir $p \in G$, $\dot{f}$'nin $\check{A}$'dan $\check{B}$'ye bir fonksiyon olduğunu zorlar. $a \in A$ için şöyle tanımlayalım:
$$ F(a) = \{b \in B : \text{öyle bir } q \le p \text{ vardır ki } q \Vdash \dot{f}(\check{a}) = \check{b}\} . $$
@thm:fnam-definability gereğince $F$ fonksiyonu $M$'dedir. $b = f(a)$ olsun. Bir $r \in G$, $\dot{f}(\check{a}) = \check{b}$ önermesini zorlar ve $p$ ile $r$'nin ortak bir $q \in G$ genişlemesi vardır. Dolayısıyla $b \in F(a)$ olur.

$F(a)$'nın elemanlarını $M$'de sayarız. Her $b \in F(a)$ için $q_b \Vdash \dot{f}(\check{a}) = \check{b}$ olan bir $q_b \le p$ koşulu seçelim. $b \ne b'$ ise @lem:fnam-decide gereğince $q_b \perp q_{b'}$ olur. Dolayısıyla $\{q_b : b \in F(a)\}$ bir antizincirdir ve $b \mapsto q_b$ birebirdir. Buradan $M$'de $|F(a)| < \theta$ elde edilir.
:::

## Kofinaliteler ve kardinaller

$M[G]$'de daha küçük bir ordinalden gelen hiçbir fonksiyon $\mu$'de kofinal değilse, $M$'nin düzenli bir $\mu$ kardinali düzenli kalır. Bunu bütün $\mu \ge \theta$ için ispatlarız. Gerisi bundan çıkar.

::: theorem thm:pcar-cc (θ-zincir koşulu θ'dan itibaren kardinalleri korur)
$\theta$, $M$'nin sonsuz düzenli bir kardinali olsun, $\mathbb{P} \in M$, $M$'de $\theta$-cc'ye sahip olsun ve $G$, $M$ üzerinde $\mathbb{P}$ için jenerik olsun.

1. $\lambda \in M$, $\operatorname{cf}^M(\lambda) \ge \theta$ olan bir limit ordinal ise $\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$ olur.
2. $M$'nin her düzenli $\kappa \ge \theta$ kardinali, $M[G]$'nin düzenli bir kardinalidir.
3. Bir $\kappa \ge \theta$ ordinali, ancak ve ancak $M$'nin bir kardinali ise $M[G]$'nin bir kardinalidir.
:::

::: proof
*Düzenli kardinaller.* $\mu \ge \theta$, $M$'nin düzenli bir kardinali olsun, $\alpha < \mu$ olsun ve $f \in M[G]$, $\alpha$'dan $\mu$'ye bir fonksiyon olsun. $f$'nin $\mu$'de sınırlı olduğunu iddia ediyoruz. @lem:pcar-approximation ile verilen $F$'yi alalım ve şöyle tanımlayalım:
$$ U = \bigcup_{\xi < \alpha} F(\xi) \in M . $$
$M$'de her $F(\xi)$ kümesinin büyüklüğü $\theta \le \mu$ kardinalinden küçüktür, dolayısıyla $\mu$ düzenli olduğundan $\sup F(\xi) < \mu$ olur (@lem:cof-bounded). $\xi \mapsto \sup F(\xi)$ dönüşümü $M$'dedir ve $\alpha$'dan $\mu$'ye gider. $\mu$'nün düzenliliği gereğince o da sınırlıdır. Dolayısıyla $U$, $\mu$'de sınırlıdır. $f$'nin bütün değerleri $U$'dadır.

*Madde 1.* $\mu = \operatorname{cf}^M(\lambda)$ olsun. Bu, $M$'nin $\mu \ge \theta$ olan düzenli bir kardinalidir. $M$'deki $c: \mu \to \lambda$ artan ve kofinal olsun. O zaman $\operatorname{cf}^{M[G]}(\lambda) \le \mu$ olur. Bir $h \in M[G]$'nin, bir $\beta < \mu$ ordinalinden $\lambda$'ya kofinal bir fonksiyon olduğunu varsayalım. $\xi < \beta$ için $f(\xi)$, $c(\zeta) \ge h(\xi)$ olan en küçük $\zeta < \mu$ olsun. O zaman $f: \beta \to \mu$, $M[G]$'dedir ve iddia gereğince bir $\zeta^* < \mu$ sınırı vardır. Dolayısıyla bütün $\xi$'ler için $h(\xi) \le c(\zeta^*) < \lambda$ olur. Bu, $h$'nin seçimiyle çelişir.

*Madde 2.* $\kappa \ge \theta$, $M$'de düzenli olsun. Madde 1 gereğince $\operatorname{cf}^{M[G]}(\kappa) = \kappa$ olur. Kofinalitesine eşit olan sonsuz bir ordinal, düzenli bir kardinaldir.

*Madde 3.* Kısım 7.1'de söylendiği gibi, $M[G]$'nin bir kardinali $M$'nin de bir kardinalidir. $\kappa \ge \theta$, $M$'nin bir kardinali olsun. $M$'de düzenliyse madde 2'yi kullanırız. $M$'de tekilse bir limit kardinaldir ve $\kappa > \theta$ olur. Dolayısıyla $\kappa$, $M$'nin $\theta \le \nu < \kappa$ olan $\nu^+$ kardinallerinin en küçük üst sınırıdır. Bunlar $M$'de düzenlidir (@thm:cof-successor-regular), dolayısıyla $M[G]$'nin kardinalleridir. Kardinallerin en küçük üst sınırı bir kardinaldir.
:::

$\theta = \omega_1$ için bu, @thm:cnch-ccc-cardinals teoremidir. Orada geriye kalan yalnızca $\operatorname{cf}^M(\lambda) = \omega$ durumudur ve bu durum sorun çıkarmaz. Genel olarak teorem, $\theta$'nın altındaki kofinaliteler hakkında hiçbir şey söylemez.

::: pitfall
$\theta$-cc, $\theta$'nın altındaki kardinalleri korumaz. $\operatorname{Fn}(\omega, \omega_1)$'in büyüklüğü $\aleph_1$'dir, dolayısıyla $\omega_2$-cc'ye sahiptir ve $\omega_1$'i sayılabilir yapar. Teorem, $\theta$'nın altında bir şey *olduğunu* da söylemez: her ccc kısmi sıralı küme $\omega_2$-cc'ye de sahiptir.
:::

::: example ex:pcar-collapse-omega-one (ω₁'in çökertilmesi)
$\mathbb{P} = \operatorname{Fn}(\omega, \omega_1)^M$ olsun. $M$'de bir koşul, $\omega \times \omega_1$'in sonlu bir alt kümesidir, dolayısıyla $|\mathbb{P}| = \aleph_1$ olur ve $\mathbb{P}$, $\omega_2$-cc'ye sahiptir. @thm:pcar-cc gereğince $M$'nin $\omega_2^M$'den itibaren bütün kardinalleri $M[G]$'nin kardinalleridir. Kısım 7.1 gereğince $\omega_1^M$ ordinali $M[G]$'de sayılabilirdir. $\omega_1^M$'den büyük ve $\omega_2^M$'den küçük olan hiçbir ordinal $M$'nin bir kardinali değildir. Dolayısıyla $\omega_2^M$, $M[G]$'nin ilk sayılamaz kardinalidir ve her şey bir adım kayar:

| $M[G]$'nin kardinali | $\omega$ | $\omega_1$ | $\omega_2$ | $\omega_3$ | $\omega_\omega$ | $\omega_{\omega + 1}$ |
| --- | --- | --- | --- | --- | --- | --- |
| $M$'de aynı ordinal | $\omega$ | $\omega_2^M$ | $\omega_3^M$ | $\omega_4^M$ | $\omega_\omega^M$ | $\omega_{\omega + 1}^M$ |

$M[G]$'nin ilk dört sonsuz kardinali $\omega$, $\omega_2^M$, $\omega_3^M$ ve $\omega_4^M$'dir. $\omega_\omega$'da kayma artık görünmez, çünkü $1 + \omega = \omega$ olur.
:::

## Alt kümeleri saymak

Bölüm 6'da $2^{\aleph_0}$'ın değerini bulmak için güzel adları (@def:fnam-nice-name) saydık. Aynı sayım her sonsuz kardinal için işe yarar.

::: proposition prop:pcar-power-bound (Kuvvetler için bir üst sınır)
$\kappa$, $M$'nin sonsuz bir kardinali olsun, $\mathbb{P} \in M$ sonsuz olsun ve $\mathbb{P}$, $M$'de $\kappa^+$-cc'ye sahip olsun. $M$'de hesaplanan $\nu = |\mathbb{P}|^\kappa$ olsun. O zaman $2^\kappa \le |\nu|$, $M[G]$'de doğrudur.
:::

::: proof
$M$'de çalışırız. Bir antizincirin en çok $\kappa$ elemanı vardır. Dolayısıyla boş olmayan her antizincir, $\kappa$'dan $\mathbb{P}$'ye bir fonksiyonun görüntü kümesidir ve en çok $\nu$ antizincir vardır. @eq:fnam-nice-name gereğince $\kappa$'nın bir alt kümesi için bir güzel ad, $\kappa$'dan antizincirlerin kümesine bir fonksiyonla verilir. Bunlardan en çok $\nu^\kappa = |\mathbb{P}|^{\kappa \cdot \kappa} = \nu$ tane vardır. $(\sigma_\xi)_{\xi < \nu}$, bütün bu adların $M$'deki bir listesi olsun.

$M[G]$'de $\xi \mapsto (\sigma_\xi)_G$ dönüşümü $\nu$ üzerinde tanımlıdır. @prop:fnam-nice-names gereğince $\kappa$'nın $M[G]$'deki her alt kümesi, bu dönüşümün değerlerinden biridir. Dolayısıyla $M[G]$'de $|\mathcal{P}(\kappa)| \le |\nu|$ olur.
:::

Gerçekte $\nu$, $M[G]$'nin de bir kardinalidir. $\nu \ge 2^\kappa > \kappa$ olur ve @thm:pcar-cc, $\kappa^+$'dan itibaren kardinalleri korur. Ama $\kappa$'nın kendisi korunmaz. $\kappa$, $M[G]$'de artık bir kardinal değilse $2^\kappa$, $\mathcal{P}(\kappa)$'nın büyüklüğünü gösterir.

::: check chk:pcar-chain-condition
1. $M$'de $|\mathbb{P}| = \aleph_5$ olsun. $M$'nin hangi kardinalleri kesinlikle $M[G]$'nin kardinalleridir?
2. @thm:pcar-cc ispatı, $\theta$'nın $M$'de düzenli olduğunu nerede kullanır?
3. $G$, $\operatorname{Fn}(\omega, \omega_2)^M$ için jenerikse $M[G]$'nin ilk üç sonsuz kardinali nedir?
4. $\mathbb{P} \in M$, $M$'de sayılabilir ve sonsuz olsun ve $M$, GCH'yi sağlasın. $M[G]$'de $2^{\aleph_3}$'ü bulun.
:::

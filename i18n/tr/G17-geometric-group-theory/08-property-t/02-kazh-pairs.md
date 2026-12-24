---
title: Kazhdan çiftleri
source: content/G17-geometric-group-theory/08-property-t/02-kazh-pairs.md
source_hash: "b45ed552"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $G$ grubunun karmaşık bir $\mathcal{H}$ Hilbert uzayı üzerindeki bir *üniter temsili*, $G$'den $\mathcal{H}$'nin üniter operatörlerinin grubuna giden bir $\pi$ homomorfizmasıdır. Demek ki $\|\pi(g)v\| = \|v\|$ olur ve $\pi(g)$'nin eşlenik operatörü $\pi(g^{-1})$'dir. Uzayın boyutu herhangi bir boyut olabilir ve uzayın ayrılabilir olması gerekmez. Bir $v$ vektörü, $\pi(g)v = v$ eşitliği bütün $g \in G$ için sağlanıyorsa *sabittir*. Sabit vektörler kapalı bir $\mathcal{H}^G$ alt uzayı oluşturur. Gruplarımız ayrıktır: hiçbir süreklilik istenmez.

::: definition def:kazh-almost-invariant (Hemen hemen değişmez vektörler)
$S \subseteq G$ sonlu ve $\varepsilon > 0$ olsun. Bir $v \neq 0$ vektörüne, $\| \pi(s)v - v \| < \varepsilon \|v\|$ eşitsizliği bütün $s \in S$ için sağlanıyorsa *$(S, \varepsilon)$-değişmez* denir. $\pi$ temsilinin her sonlu $S \subseteq G$ ve her $\varepsilon > 0$ için $(S, \varepsilon)$-değişmez bir vektörü varsa, bu temsilin **hemen hemen değişmez vektörler**i (almost invariant vectors) vardır denir.
:::

Vektör, @sec:kazh-opening kısmındaki $f_n$ fonksiyonları gibi, $S$ ve $\varepsilon$ ile birlikte değişebilir.

::: definition def:kazh-pair (Kazhdan çifti)
$S \subseteq G$ sonlu ve $\varepsilon > 0$ olsun. $G$'nin $(S, \varepsilon)$-değişmez bir vektörü olan her üniter temsilinin $\neq 0$ olan bir sabit vektörü varsa, $(S, \varepsilon)$ çiftine $G$'nin bir **Kazhdan çifti** (Kazhdan pair) denir.
:::

Başka bir deyişle: $\pi$'nin $0$ dışında sabit vektörü yoksa, her $v$ için bir $s \in S$ elemanı $v$'yi en az $\varepsilon\|v\|$ kadar hareket ettirir. Daha büyük bir $S$ ya da daha küçük bir $\varepsilon$ yine bir Kazhdan çifti verir.

::: definition def:kazh-property-t ((T) özelliği)
Bir grubun bir Kazhdan çifti varsa, bu grupta **Kazhdan (T) özelliği** (Kazhdan's property (T)) vardır denir.
:::

$S$'nin $G$'yi üretmesini şart koşmuyoruz. Bu, sonradan çıkacaktır.

::: example ex:kazh-cyclic (Mertebesi $5$ olan bir devirli grup)
$1 \in \mathbb{Z}/5$ elemanı $\mathbb{C}$ üzerinde $\zeta = e^{2\pi i/5}$ ile çarpma olarak etki etsin. Bu eleman her birim vektörü $|\zeta - 1| = 2 \sin\frac\pi5 = 1.1756$ kadar hareket ettirir (@fig:kazh-pair). $\mathbb{Z}/5$'in keyfî bir $\pi$ temsili, $\pi(1)$ operatörünün $\zeta^j$ özdeğerlerine ait özuzaylarının ortogonal toplamıdır. $\neq 0$ olan hiçbir vektör sabit değilse, $1$ özdeğeri ortaya çıkmaz ve $v$'nin $v_j$ parçaları için $\|\pi(1)v - v\|^2 = \sum_j |\zeta^j - 1|^2 \|v_j\|^2$ olur. Demek ki $(\{ 1 \}, 2\sin\frac\pi5)$ bir Kazhdan çiftidir ve bu küme için daha büyük bir sayı mümkün değildir.

$\mathbb{Z}/m$ için aynı üreteç $2 \sin\frac{\pi}{m}$ verir ve $m$ büyürken bu sayı $0$'a gider. $m \geq 4$ için, grubun bütün elemanlarını kullanırsak daha büyük bir sayı mümkündür.
:::

::: figure fig:kazh-pair {fig=g17-kazh-pair width=0.62}
$v = 1$ vektörü ve $\mathbb{Z}/5$ altındaki görüntüleri. Üreteç $v$'yi $1.1756$ kadar hareket ettirir ve $\neq v$ olan hiçbir görüntü bu yarıçaplı boyalı diskin içinde değildir. Görüntülerden ikisi $v$'ye $\sqrt2$'den daha uzaktır (kesikli çember).
:::

::: proposition prop:kazh-finite (Sonlu gruplar)
$G$, $m \geq 2$ elemanlı sonlu bir grup olsun. O zaman $(G, \varepsilon)$, $\varepsilon = \sqrt{2m/(m - 1)}$ için bir Kazhdan çiftidir ve daha büyük hiçbir $\varepsilon$ için Kazhdan çifti değildir. Özel olarak $(G, \sqrt2)$ her sonlu grubun bir Kazhdan çiftidir.
:::

::: proof
$\pi$'nin $0$ dışında sabit vektörü olmasın ve $\|v\| = 1$ olsun. $\sum_g \pi(g)v$ toplamı sabittir, bu yüzden $0$'dır. Buradan şunu elde ederiz:
$$ \sum_{g \in G} \| \pi(g)v - v \|^2 = 2m - 2 \operatorname{Re} \Big\langle \sum_{g \in G} \pi(g)v, v \Big\rangle = 2m . $$
$g = 1$ için terim $0$'dır. Demek ki öbür $m - 1$ terimden biri en az $2m/(m - 1)$'dir.

İkinci iddia için $G$, $\sum_x f(x) = 0$ olan $f \colon G \to \mathbb{C}$ fonksiyonları üzerinde $(\pi(g)f)(x) = f(g^{-1}x)$ ile etki etsin. Etki altında sabit kalan bir fonksiyon her yerde aynı değeri alır, bu yüzden $0$'dır. $v = \delta_1 - \frac1m$ olsun. O zaman $\|v\|^2 = 1 - \frac1m$ olur ve her $g \neq 1$ için $\|\pi(g)v - v\|^2 = \|\delta_g - \delta_1\|^2 = 2$ olur. Oran, bütün $g \neq 1$ için $2m/(m - 1)$'dir. Aşikâr grubun $(\{ 1 \}, \sqrt2)$ çifti vardır, çünkü bu grubun vektörlerinin her biri sabittir.
:::

## Sabit bir vektörün yakınında

Bir Kazhdan çifti sabit bir vektörün var olduğunu söyler ama nerede olduğunu söylemez. Sıradaki lemma onu, başladığımız vektörün yakınına yerleştirir.

::: lemma lem:kazh-near (Sabit vektör yakındadır)
$(S, \varepsilon)$, $G$'nin bir Kazhdan çifti, $\pi$, $\mathcal{H}$ üzerinde bir üniter temsil ve $P$, $\mathcal{H}^G$ üzerine ortogonal izdüşüm olsun. $\delta \geq 0$ olduğunu ve $\|\pi(s)v - v\| \leq \delta\varepsilon\|v\|$ eşitsizliğinin bütün $s \in S$ için sağlandığını varsayalım. O zaman şunlar sağlanır:
$$ \| v - Pv \| \leq \delta\|v\| , \qquad \text{ve} \qquad \| \pi(g)v - v \| \leq 2\delta\|v\| \quad \text{bütün elemanlar için: } g \in G . $$
Özel olarak, $v \neq 0$ ve $\delta < 1$ ise $Pv \neq 0$ olur.
:::

::: proof
$\mathcal{H}^G$'nin tümleyeni değişmezdir: $w \perp \mathcal{H}^G$ ise ve $u$ sabitse, $\langle \pi(g)w, u \rangle = \langle w, \pi(g^{-1})u \rangle = \langle w, u \rangle = 0$ olur. Demek ki $\pi$ bu tümleyen üzerinde bir temsile kısıtlanır (@thm:hilb-decomposition) ve orada $0$ dışında sabit vektörü yoktur. $w = v - Pv$ olsun. O zaman $\pi(g)w - w = \pi(g)v - v$ olur, çünkü $Pv$ sabittir. Çiftin özelliği gereğince bir $s \in S$ için şu sağlanır:
$$ \varepsilon\|w\| \leq \|\pi(s)w - w\| = \|\pi(s)v - v\| \leq \delta\varepsilon\|v\| . $$
Bu, birinci eşitsizliktir. İkincisi için $\|\pi(g)v - v\| = \|\pi(g)w - w\| \leq 2\|w\|$ olur.
:::

Demek ki $S$'nin elemanları $v$'yi az hareket ettiriyorsa, grubun *bütün* elemanları $v$'yi az hareket ettirir. $\mathbb{Z}$'de bu yanlıştır: $1$ elemanı $f_n$'yi $\sqrt{2/n}$ kadar, $n$ elemanı ise $\sqrt2$ kadar hareket ettirir.

(T) özelliği bir çift olmadan da ifade edilebilir: $G$'nin hemen hemen değişmez vektörleri olan her temsilinin $\neq 0$ olan bir sabit vektörü vardır. Bu, bir Kazhdan çiftinden çıkar. Böyle bir çift yoksa, her $(S, \frac1n)$ çifti bir temsil için başarısız olur. Bütün bu temsillerin ortogonal toplamının hemen hemen değişmez vektörleri vardır ve $\neq 0$ olan sabit vektörü yoktur.

::: check chk:kazh-pairs
1. $(\{ 1 \}, \varepsilon)$ hangi $\varepsilon$ değerleri için $\mathbb{Z}/2$ grubunun bir Kazhdan çiftidir? @prop:kazh-finite ile karşılaştırın.
2. $(S, \varepsilon)$, $G$'nin bir Kazhdan çifti olsun. $\varepsilon \leq 2$ olduğunu $G \neq 1$ durumunda gösterin.
3. $(S, 1)$ Kazhdan çifti olan bir grubun bir temsilinde, her $s \in S$ elemanının en çok $\frac{1}{10}$ kadar hareket ettirdiği bir birim vektör var. Bu vektörün sabit vektörler üzerine izdüşümünün uzunluğu en az kaçtır?
:::

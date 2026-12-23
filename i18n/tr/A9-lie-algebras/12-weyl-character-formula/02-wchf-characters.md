---
title: "Formal karakterler"
source: content/A9-lie-algebras/12-weyl-character-formula/02-wchf-characters.md
source_hash: "b24435f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu boyutlu bir modül, ağırlık uzaylarının bir toplamıdır. Ağırlıklarını katlılıklarıyla birlikte bir halkanın tek bir elemanı olarak yazarız; böylece modüllerin toplamları ve tensör çarpımları, toplamlara ve çarpımlara dönüşür.

## Ağırlık kafesinin grup halkası

::: definition def:wchf-group-ring (Ağırlık kafesinin grup halkası)
$\mathbb{Z}[\Lambda]$, tabanı $\{e^\mu : \mu \in \Lambda\}$ olan serbest değişmeli grup olsun. Elemanları, hemen hemen hepsi $0$ olan $a_\mu \in \mathbb{Z}$'lerle $\sum_\mu a_\mu e^\mu$ toplamlarıdır. Çarpım çift doğrusaldır ve
$$ e^\mu e^\nu = e^{\mu + \nu} . $$
Bununla $\mathbb{Z}[\Lambda]$, $1 = e^0$ olan değişmeli bir halkadır; bu, $\Lambda$'nın grup halkasıdır.
:::

::: lean def:wchf-group-ring
:::

Burada $e^\mu$ bir semboldür, üstel fonksiyonun bir değeri değildir. $x_i = e^{\omega_i}$ olsun. Temel ağırlıklar $\Lambda$'nın bir tabanıdır (@prop:hwm-lattice-basis). Demek ki $\mu = \sum p_i\omega_i$ olan $e^\mu$, $x_1^{p_1} \cdots x_\ell^{p_\ell}$ tek terimlisidir. Bu nedenle $\mathbb{Z}[\Lambda]$, $x_1, \dots, x_\ell$'nin ve terslerinin polinomlarının halkasıdır. Rasyonel fonksiyonlar cisminin içindedir, dolayısıyla bir tamlık bölgesidir.

Weyl grubu bu halka üzerinde $w(e^\mu) = e^{w\mu}$ ile etki eder. $w(\mu + \nu) = w\mu + w\nu$ olduğundan her $w$, halkanın bir otomorfizmasıdır.

## Karakter

::: definition def:wchf-formal-character (Formal karakter)
$V$ sonlu boyutlu bir $\mathfrak{g}$-modülü olsun. $V$'nin **formal karakter**i (formal character) şudur:
$$ \operatorname{ch} V = \sum_{\mu \in \Lambda} (\dim V_\mu)\, e^\mu \in \mathbb{Z}[\Lambda] . $$
$\lambda \in \Lambda^+$ ve $\mu \in \Lambda$ için $m_\lambda(\mu) = \dim L(\lambda)_\mu$ yazarız.
:::

::: lean def:wchf-formal-character
:::

@prop:hwm-weights-integral gereğince $V$'nin bütün ağırlıkları $\Lambda$'dadır, dolayısıyla hiçbir ağırlık kaybolmaz. $\operatorname{ch} V$'nin katsayılarının toplamı $\dim V$'dir.

::: proposition prop:wchf-character-ring (Karakterler için kurallar) {lean="none: needs characters of modules of finite dimension, which Mathlib does not have for Lie algebras"}
$V$ ve $V'$ sonlu boyutlu $\mathfrak{g}$-modülleri ve $w \in W$ olsun.

1. $\operatorname{ch}(V \oplus V') = \operatorname{ch} V + \operatorname{ch} V'$. $U$, $V$'nin bir alt modülü ise $\operatorname{ch} V = \operatorname{ch} U + \operatorname{ch}(V/U)$'dur.
2. $\operatorname{ch}(V \otimes V') = \operatorname{ch} V \cdot \operatorname{ch} V'$.
3. $w(\operatorname{ch} V) = \operatorname{ch} V$.
4. $\operatorname{ch} V^*$, $\operatorname{ch} V$'de her $e^\mu$'nün yerine $e^{-\mu}$ konduğunda elde edilir.
:::

::: proof
1. @lem:hwm-weights gereğince $U$, $U \cap V_\mu$ uzaylarının direkt toplamıdır. Demek ki $(V/U)_\mu \cong V_\mu/(U \cap V_\mu)$'dür ve boyutlar toplanır. $V \oplus V'$ içinde $U = V'$ durumu birinci iddiadır.

2. $V$'nin ve $V'$'nün ağırlık vektörlerinden oluşan $(v_i)$ ve $(v'_j)$ tabanlarını seçin; ağırlıkları $\mu_i$ ve $\nu_j$ olsun. $h \in H$ için $h(v_i \otimes v'_j) = hv_i \otimes v'_j + v_i \otimes hv'_j = (\mu_i + \nu_j)(h)\, v_i \otimes v'_j$'dir. $v_i \otimes v'_j$'ler $V \otimes V'$'nün bir tabanıdır, dolayısıyla
$$ \operatorname{ch}(V \otimes V') = \sum_{i,j} e^{\mu_i + \nu_j} = \Bigl(\sum_i e^{\mu_i}\Bigr)\Bigl(\sum_j e^{\nu_j}\Bigr) . $$

3. @prop:hwm-weights-integral gereğince $\dim V_{w\mu} = \dim V_\mu$'dür.

4. $V^*$'ın $(v_i)$'ye dual tabanında $h$ elemanı $i$'inci vektör üzerinde $-\mu_i(h)$ olarak etki eder.
:::

::: proposition prop:wchf-character-determines (Karakter modülü belirler) {lean="none: needs Weyl's theorem and the theorem of the highest weight, which Mathlib does not have"}
$V$ ve $V'$ sonlu boyutlu $\mathfrak{g}$-modülleri olsun. $\operatorname{ch} V = \operatorname{ch} V'$ ise $V \cong V'$'dür.
:::

::: proof
$\dim V = \dim V'$ üzerinde tümevarım kullanın. Boyut $0$ ise ispatlanacak bir şey yoktur. Değilse $\lambda$, $\operatorname{ch} V$'deki katsayısı $\neq 0$ olan $\mu$'lerin arasında $\leq$ sıralamasına göre maksimal olsun. O zaman $\mathfrak{n}^+V_\lambda = 0$'dır, dolayısıyla sıfırdan farklı her $v \in V_\lambda$ bir en yüksek ağırlık vektörüdür. @cor:hwm-irreducible gereğince $v$, $L(\lambda)$'ya izomorf indirgenemez bir alt modül üretir. Weyl teoremi gereğince bir $U$ modülü için $V \cong L(\lambda) \oplus U$'dur. Aynısı, bir $U'$ modülüyle $V'$ için geçerlidir. @prop:wchf-character-ring gereğince $\operatorname{ch} U = \operatorname{ch} V - \operatorname{ch} L(\lambda) = \operatorname{ch} U'$'dür. Tümevarımla $U \cong U'$ ve $V \cong V'$'dür.
:::

Demek ki bir modülün ayrışımı $\mathbb{Z}[\Lambda]$'da bir hesaptır: maksimal bir $\lambda$ ağırlığı için $\operatorname{ch} L(\lambda)$'yı çıkarın ve bunu yineleyin. Bunun için $\operatorname{ch} L(\lambda)$ karakterlerine ihtiyacımız vardır.

## İki örnek

::: example ex:wchf-sl2-character ($\mathfrak{sl}_2$'nin karakterleri)
Burada $\Lambda = \mathbb{Z}\omega_1$ ve $x = e^{\omega_1}$'dir, dolayısıyla $\mathbb{Z}[\Lambda] = \mathbb{Z}[x, x^{-1}]$'dir. $V(m)$ modülünün ağırlıkları, her biri bir kez olmak üzere, $m, m - 2, \dots, -m$'dir. Demek ki @eq:wchf-sl2-quotient şunu söyler:
$$ \operatorname{ch} V(m) = \frac{x^{m+1} - x^{-m-1}}{x - x^{-1}} . $$ {#eq:wchf-sl2-character}
Bu oran, $(x - x^{-1})\operatorname{ch} V(m) = x^{m+1} - x^{-m-1}$ demektir. Bir tamlık bölgesinde bu eşitlik $\operatorname{ch} V(m)$'yi belirler. @fig:wchf-sl2-character bu çarpımı $m = 4$ için gösterir.
:::

::: figure fig:wchf-sl2-character {fig=a9-wchf-sl2-character width=0.92}
Solda $\operatorname{ch} V(4)$'ün, $4, 2, 0, -2, -4$ ağırlıklarındaki beş terimi. Sağda $x - x^{-1}$ ile çarpım. $x$ ile çarpma noktaları bir adım yukarı, $-x^{-1}$ ile çarpma ise $-$ işaretiyle bir adım aşağı taşır. Dört çift birbirini götürür ve $x^5 - x^{-5}$ kalır.
:::

::: example ex:wchf-sl3-characters ($\mathfrak{sl}_3$'ün karakterleri)
$i = 1, 2, 3$ için $x_i = e^{\varepsilon_i}$ olsun. $H$ üzerinde $\varepsilon_1 + \varepsilon_2 + \varepsilon_3 = 0$ olduğundan $x_1x_2x_3 = 1$'dir. O zaman
$$ \operatorname{ch} \mathbb{C}^3 = x_1 + x_2 + x_3, \qquad \operatorname{ch}(\mathbb{C}^3)^* = x_1^{-1} + x_2^{-1} + x_3^{-1} . $$
Adjoint modülün karakteri $2 + \sum_{i \neq j} x_ix_j^{-1}$'dir. Bu, $\operatorname{ch} \mathbb{C}^3 \cdot \operatorname{ch}(\mathbb{C}^3)^* - 1$'dir. @prop:wchf-character-determines gereğince $\mathbb{C}^3 \otimes (\mathbb{C}^3)^* \cong L(1, 1) \oplus L(0, 0)$'dır.
:::

$W$ grubu burada $S_3$'tür. $x_1, x_2, x_3$'ü permüte eder ve karakterler bu değişkenlere göre simetriktir.

::: check chk:wchf-characters
1. $\mathfrak{sl}_2$ için $\operatorname{ch} V(2) \cdot \operatorname{ch} V(2)$'yi hesaplayın ve onu $\operatorname{ch} V(m)$ karakterlerinin bir toplamı olarak yazın.
2. Rank birde $f = e^{\omega_1}$ olsun. $f$ neden bir modülün karakteri değildir?
3. $V$, $\mathfrak{sl}_3$'ün $\operatorname{ch} V = \operatorname{ch} V^*$ olan bir modülü olsun. $V$, $V^*$'a izomorf mudur?
:::

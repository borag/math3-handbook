---
title: Alt grup olarak alt uzaylar
source: content/A3-groups/02-subgroups-cosets/08-cos-subspaces.md
source_hash: "e5757888"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Alt uzaylar ve yan kümeleri {#sec:cos-subspaces-link link=A2}

Bu kısım bölümü A2'deki bölüm uzaylarına bağlar ve kitabın geri kalanı ona dayanmaz. $V$, bir $F$ cismi üzerinde bir vektör uzayı olsun. Skalerleri unutursak $(V, +)$ bir değişmeli gruptur. $V$'nin bir $W$ [[subspace|alt uzay]]ı $0$'ı içerir, toplama ve ters almaya göre kapalıdır. Bu yüzden @prop:cos-subgroup-test gereğince $(V, +)$'nın bir alt grubudur.

$W$'nin bir alt grup olarak yan kümeleri, toplamsal yazılışla $v + W$ kümeleridir. Bunlar A2'deki [[coset|yan kümeler]]dir (@def:quo-coset): $\mathbb{R}^2$'de bir $W$ doğrusuna paralel doğrular ya da $\mathbb{R}^3$'te bir $W$ düzlemine paralel düzlemler. @prop:cos-cosets-partition içindeki kural, yani ancak ve ancak $g^{-1}g' \in H$ ise $gH = g'H$ olması, şu kurala dönüşür: ancak ve ancak $v' - v \in W$ ise $v + W = v' + W$ olur. Bu, @prop:quo-coset-equal önermesiyle aynıdır. $(V, +)$ değişmeli olduğu için sol ve sağ yan kümeler aynıdır.

Sonlu bir cisim üzerinde iki sayım birbiriyle buluşur. Bir $p$ asalı için $F = \mathbb{Z}/p$ olsun, $V = F^n$ olsun ve $W$'nin boyutu $k$ olsun. $V$'nin bir tabanı her vektöre $F$'den $n$ koordinat verir, bu yüzden $|V| = p^n$ olur. Aynı şekilde $|W| = p^k$ olur. Lagrange teoremine göre yan küme sayısı şudur:
$$ [V : W] = \frac{p^n}{p^k} = p^{n-k} . $$
Bu, A2'ye göre boyutu $n - k$ olan $V/W$ bölüm uzayının eleman sayısıdır. Örneğin $(\mathbb{Z}/2)^2$ içinde $(1, 1)$ ile gerilen $W$ doğrusu $\{(0,0), (1,1)\}$ kümesidir ve öbür yan kümesi $\{(1, 0), (0, 1)\}$ kümesidir.

$\mathbb{Z}/p$ üzerinde $(V, +)$'nın her $H$ alt grubu bir alt uzaydır. $\mathbb{Z}/p$ içindeki bir $c$ skaleri, $c$ değeri $\{0, 1, \dots, p - 1\}$ içinde olmak üzere, $c$ tane birin toplamı olan $1 + 1 + \dots + 1$ ifadesidir. Bu yüzden $H$'nin her $v$ elemanı için $cv = v + v + \dots + v$ de $H$ içindedir. $\mathbb{R}$ üzerinde bu doğru olmaz. $\mathbb{Z}^2$ tam sayı noktaları $(\mathbb{R}^2, +)$'nın bir alt grubunu oluşturur ama bir alt uzay oluşturmaz, çünkü $\tfrac12 (1, 0)$ noktası $\mathbb{Z}^2$ içinde değildir. @fig:cos-cayley-z2 içindeki Cayley çizgesi bu alt grubun resmidir.

::: check chk:cos-subspaces
1. $(\mathbb{Z}/2)^2$ grubunun alt gruplarını sıralayın ve hangilerinin alt uzay olduğunu söyleyin.
2. $(\mathbb{Z}/3)^3$ içindeki bir $W$ düzleminin kaç elemanı vardır ve kaç yan kümesi vardır?
3. $\mathbb{Q}$, $(\mathbb{R}, +)$ grubunun bir alt grubu mudur? $\mathbb{R}$ üzerinde $\mathbb{R}$'nin bir alt uzayı mıdır?
:::

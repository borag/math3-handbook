---
title: "Küçük alt gruplar yoktur"
source: content/G12-lie-groups/02-exponential-map/07-gexp-small.md
source_hash: "2e143cc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çemberin birçok sonlu alt grubu vardır, ama yalnızca $\{1\}$, $1$'in yakınında kalır. $0 < |\theta| < 120^\circ$ olmak üzere $z = e^{i\theta}$ ise açıyı en az $120^\circ$ olana kadar ikiye katlarız. O anda açı $240^\circ$'den küçüktür, dolayısıyla $z$'nin kuvveti $|\theta| < 120^\circ$ yayının dışındadır. Bu argüman her Lie grubunda işler. $e$'nin bir komşuluğu $\{e\}$ dışında hiçbir alt grup içermiyorsa, bir topolojik gruba **küçük alt grubu olmayan grup** (group with no small subgroups) denir.

::: proposition prop:gexp-no-small-subgroups (Lie gruplarının küçük alt grupları yoktur) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
Her Lie grubu, küçük alt grubu olmayan bir gruptur.
:::

::: proof
$\exp$, $\mathfrak{g}$'nin açık $B_{2\rho}$ yuvarı üzerinde birebir ve ondan açık bir küme üzerine homeomorfizma olsun. $U = \exp B_\rho$ ve $X \ne 0$ olmak üzere $g = \exp X \in U$ olsun. $2^m |X| < \rho$ olan en büyük $m \ge 0$ tam sayısını alın. O zaman $\rho \le 2^{m + 1} |X| < 2\rho$'dur. Demek ki $g^{2^{m + 1}} = \exp(2^{m + 1} X)$, $B_{2\rho}$'nun $B_\rho$ dışındaki bir noktasının görüntüsüdür (@fig:gexp-small) ve $U$ içinde değildir. Demek ki $U$'nun içindeki hiçbir alt grup $g$'yi içermez.
:::

::: figure fig:gexp-small {fig=g12-gexp-small width=0.75}
Birinci tür koordinatlarda bir $U = \exp B_\rho$ komşuluğu. İkiye katlama $e$ dışındaki her elemanı $U$'nun dışına çıkarır ve eleman, $\exp$'in hâlâ birebir olduğu, $B_\rho$ ile $B_{2\rho}$ arasındaki halkaya düşer.
:::

::: example ex:gexp-small-subgroups (Küçük alt grupları olan iki kompakt grup)
1. $G = \prod_{k \ge 1} S^1$, [[product-topology|çarpım topolojisiyle]] birlikte kompakt bir grup olsun. $e$'nin bir komşuluğu yalnızca sonlu sayıda çarpana koşul koyar. Demek ki bir $N$ için, $z_1 = \dots = z_N = 1$ olan bütün $(z_k)$'lerin alt grubunu içerir.
2. $G = \mathbb{Z}_p$, [[p-adic-number|$p$-adik tam sayıların]] toplamsal grubu olsun (@def:cmpl-p-adic-numbers). $p^m \mathbb{Z}_p$ yuvarları alt gruptur ve $0$'ın komşuluklarının bir tabanını oluşturur.

Demek ki iki grubun hiçbiri Lie grubu değildir. Bu küçük alt gruplara göre bölüm grupları Lie grubudur: $T^N$ ve sonlu $\mathbb{Z}_p/p^m\mathbb{Z}_p$ grubu.
:::

## Hilbert'in beşinci problemi

Hilbert 1900'de, Lie'nin dönüşüm grupları teorisinin, fonksiyonların türevlenebilir olduğu varsayılmadan ne kadar kurulabileceğini sordu [@hilbert1902b]. Kendisi üzerinde etki eden bir grup için soru şudur: hangi topolojik gruplar Lie grubudur?

::: theorem thm:gexp-gleason-yamabe (Gleason ve Yamabe) {lean="none: the proof needs the structure theory of locally compact groups, which Mathlib does not have"}
$G$ yerel kompakt bir Hausdorff topolojik grup olsun.

1. $e$'nin her $U$ komşuluğu için, $G$'nin açık bir $G'$ alt grubu ve $G'$'nün kompakt normal bir $K \subseteq U$ alt grubu vardır, öyle ki $G'/K$ bir Lie grubudur.
2. $G$'nin topolojisinin sayılabilir bir tabanı varsa ve $G$'nin küçük alt grupları yoksa $G$ bir Lie grubudur.
3. $G$ topolojik bir manifold ise $G$ bir Lie grubudur.
:::

Bu teoremi ispatsız ifade ediyoruz. İspat [@tao2014, Bölüm 5] içindedir ve bu cildin sonraki hiçbir ispatı teoremi kullanmaz. 2\. madde, 1. maddeden ve @thm:gexp-continuous-smooth teoreminden çıkar. $\{e\}$ dışında alt grubu olmayan bir $U$ seçin. O zaman $K = \{e\}$'dir ve açık $G'$ alt grubu bir Lie grubudur. $g \in G$ için $g$ ile eşleme, açık $G' \cap g^{-1} G' g$ alt grubundan $G'$'ye sürekli bir homomorfizmadır, dolayısıyla pürüzsüzdür. Demek ki $G'$'nün, $gG'$ yan kümelerine taşınmış haritaları $G$'yi bir Lie grubu yapar.

Daha sonraki iki sonuç böyle fikirler kullanır ve onları sözle veriyoruz. $e \in A$ ve $A = A^{-1}$ olmak üzere, bir gruptaki sonlu bir $A$ kümesi, $a, b \in A$ olan $ab$ çarpımları $A$'nın sınırlı sayıda ötelemesiyle örtülüyorsa bir yaklaşık gruptur. Breuillard, Green ve Tao böyle kümelerin, sınırlı bir çarpan farkıyla, sonlu gruplardan ve nilpotent gruplardan kurulduğunu ispatladı [@breuillardgreentao2012]. İspatları, yerel kompakt bir grup olan bir limite geçer ve orada Gleason ve Yamabe'nin teoremini kullanır. İkinci olarak, yerel kompakt bir grup boyutu $3$ olan bağlantılı bir manifold üzerinde sadık biçimde etki etsin. Pardon bu grubun bir Lie grubu olduğunu ispatladı [@pardon2013]. Her boyut için bu, Hilbert ve Smith'in sanısıdır. OpenAI'ın 23 Eylül 2026 tarihli bir ön baskısı bir ispat verdiğini öne sürüyor [@openai2026ab]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.

::: check chk:gexp-small
1. $S^1$'in kapalı $|\theta| \le 120^\circ$ yayı $\{1\}$ dışında bir alt grup içerir mi?
2. $\mathbb{R}$'nin topolojisiyle $\mathbb{Q}$, küçük alt grubu olmayan bir grup mudur? Yerel kompakt mıdır?
3. $G = \mathbb{Z}_p$ ve $U = p^m \mathbb{Z}_p$ komşuluğu için @thm:gexp-gleason-yamabe teoreminin 1. maddesindeki $G'$ ve $K$ gruplarını bulun.
:::

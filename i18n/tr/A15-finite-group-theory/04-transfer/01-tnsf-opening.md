---
title: Düzenli bir etkinin işareti
source: content/A15-finite-group-theory/04-transfer/01-tnsf-opening.md
source_hash: "6c10c57f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$, mertebesi 90 olan bir grup olsun. Cauchy teoremi (@thm:act-cauchy) gereğince mertebesi 2 olan bir $x$ elemanı vardır. $G$ kendisi üzerinde soldan çarpma ile etki etsin. Bu bir [[regular-action|düzenli etki]]dir: $xg = g$ ise $x = 1$ olur. Demek ki $x$, 90 elemanın her birini hareket ettirir ve devirleri 45 tane $\{g, xg\}$ çiftidir. 45 transpozisyonun bir çarpımı tek permütasyondur. Böylece şu bileşke
$$
G \longrightarrow \operatorname{Sym}(G) \xrightarrow{\ \operatorname{sgn}\ } \{1, -1\}
$$ {#eq:tnsf-regular-sign}
örtendir. Çekirdeği, mertebesi 45 olan bir normal alt gruptur ve $G$ basit değildir.

## Hangi elemanlar tek permütasyon verir?

Argüman 90'ın yalnızca bir özelliğini kullandı: 90, tek olan bir sayının iki katıdır. Biraz daha fazlası yapılabilir.

::: proposition prop:tnsf-regular-sign (Soldan çarpmanın işareti) {lean="none: a computation with cycles, not in Mathlib as a statement"}
$G$, $a \ge 1$ ve $m$ tek sayı olmak üzere mertebesi $2^am$ olan bir grup olsun. $x \in G$ ile soldan çarpma, ancak ve ancak $2^a$, $x$'in mertebesini bölüyorsa $G$'nin tek permütasyonudur. Demek ki $G$'nin Sylow 2-alt grupları devirliyse $G$'nin indeksi 2 olan bir normal alt grubu vardır.
:::

::: proof
$r$, $x$'in mertebesi olsun. $x$ ile soldan çarpmanın devirleri $\langle x \rangle g$ kümeleridir. Bunlardan $|G|/r$ tane vardır ve her birinin uzunluğu $r$'dir. @prop:alt-sign-hom gereğince işaret $(-1)^{(r - 1)|G|/r}$'dir. $r$ tek sayı ise bu 1'dir. $r$ çift sayı ise işaret, ancak ve ancak $|G|/r$ tek sayı ise, yani ancak ve ancak $2^a$, $r$'yi bölüyorsa $-1$'dir.

Bir Sylow 2-alt grubunu $x$ üretiyorsa $x$'in mertebesi $2^a$'dır ve $x$ tek permütasyon verir. @eq:tnsf-regular-sign bileşkesinin çekirdeğinin indeksi 2'dir.
:::

::: example ex:tnsf-order-sixty (İşaretin bir şey söylemediği yer)
$|G| = 60$ olsun. Bir Sylow 2-alt grubu, mertebesi 4 olan devirli bir grup ise $G$ basit değildir. $V_4$ ise hiçbir elemanın mertebesi 4'e bölünmez ve $G$'nin her elemanı $G$ üzerinde çift permütasyon verir. İşaret aşikâr homomorfizmadır. $A_5$ için bu başka türlü olamaz, çünkü $A_5$ basittir.
:::

Demek ki işaret devirli bir Sylow 2-alt grubu gerektirir ve öbür asallar hakkında bir şey söylemez. Mertebesi 3 ya da 5 olan devirli bir gruba giden ve işaret kadar kolay hesaplanabilen bir homomorfizma istiyoruz.

## Küçük bir alt grupta okunan işaret

Yine mertebesi 90 olan $G$ grubunu ve mertebesi 2 olan $x$'i alın ve $H = \{1, x\}$ olsun. $tH = \{t, tx\}$ sol yan kümeleri $G$'yi 45 başka çifte böler. Her birinde bir $t_1, \dots, t_{45}$ elemanı seçin. $g \in G$ olsun. $gt_i$ elemanı bir $t_{i'}H$ yan kümesindedir, dolayısıyla
$$
gt_i = t_{i'}h_i \qquad \text{burada } h_i = 1 \text{ ya da } h_i = x .
$$ {#eq:tnsf-opening-correction}
$t_i$'yi çiftinin üstteki elemanı, $t_ix$'i de alttaki elemanı olarak düşünün. $g$ ile soldan çarpma $i$ çiftini $i'$ çiftine taşır. $h_i = 1$ ise üstteki üsttekine gider. $h_i = x$ ise çift ters çevrilir.

90 elemanın bu permütasyonunun işareti nedir? Önce çiftleri ters çevirmeden taşıyın. Bu permütasyon üstteki elemanlarda ve alttaki elemanlarda aynı şeyi yapar, dolayısıyla işareti bir karedir ve 1'dir. Sonra $h_i = x$ olan $i'$ çiftlerini ters çevirin. Bunların her biri bir $-1$ çarpanı verir. Demek ki $k$, $h_i = x$ olan $i$ indekslerinin sayısı olmak üzere $g$'nin işareti $(-1)^k$'dir. Başka bir deyişle
$$
h_1h_2 \cdots h_{45} = x^k
$$ {#eq:tnsf-opening-product}
çarpımı, $g$'nin verdiği permütasyon çift permütasyon ise 1, tek permütasyon ise $x$'tir.

Şimdi 2 sayısı tariften kayboldu. Mertebesi 5 olan bir $H$ alt grubu için de her yan kümede bir $t_i$ temsilcisi seçebilir, $gt_i = t_{i'}h_i$ yazabilir ve $h_i$ düzeltmelerini çarpabiliriz. Çarpımın seçimden bağımsız olduğu ya da $g$'ye göre bir homomorfizma olduğu henüz açık değildir. Sonraki kısım ikisini de ispatlar.

::: check chk:tnsf-opening
1. $60 < n < 100$ olan hangi $n$ sayıları, $m$ tek sayı olmak üzere $2m$ biçimindedir? Bu sayılardan hangileri bir basit grubun mertebesi olabilir?
2. $\mathbb{Z}/12$ grubu kendisi üzerinde toplama ile etki eder. Hangi elemanlar tek permütasyon verir?
3. $G = \mathbb{Z}/6$'da $H = \{0, 3\}$ ve $0, 1, 2$ temsilcileriyle, $G$'nin 1 ve 2 elemanları için düzeltmelerin çarpımını hesaplayın.
:::

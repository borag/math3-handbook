---
title: "Projektif modüller ve Cartan matrisi"
source: content/A8-representations-of-finite-groups/11-modular-representations/06-modr-cartan.md
source_hash: "085ab59d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, bir Artin halkasının esas ayrışmaz modülleriyle karşılaştı (@def:jrad-principal-indecomposable) ve $k[G]$ için bunların bu teorinin projektif modülleri olduğunu söyledi. Burada onları kullanıyoruz.

## Esas ayrışmaz modüller

@prop:jrad-pim-simple gereğince her $S_j$, izomorfizma farkıyla tek olan bir $P_j = k[G]e$ esas ayrışmaz modülünün $P_j/JP_j$ tepesidir. $n_j = \dim S_j$ olmak üzere $k[G]/J \cong \bigoplus_j S_j^{n_j}$ olduğundan (@cor:artw-closed), yükseltilen idempotentler şunu verir:
$$ k[G] \cong P_1^{n_1} \oplus \dots \oplus P_l^{n_l} . $$
Her $P_j$, $k[G]$'nin bir toplam terimidir, dolayısıyla projektiftir. Boyutları alınca $|G| = \sum_j n_j\dim P_j$ olur.

::: definition def:modr-cartan (Cartan matrisi) {lean="none: the definition counts the composition factors of the projective indecomposable modules, and Mathlib has no such counts for representations, so it is left to a later pass"}
$c_{ij}$, $S_i$'nin $P_j$'nin bileşim çarpanı olarak kaç kez geçtiği olsun. $l \times l$ tipindeki $C = (c_{ij})$ matrisine, $k[G]$ için, **grup cebirinin Cartan matrisi** (Cartan matrix of a group algebra) denir. Elemanları Cartan değişmezleridir.
:::

Demek ki $\dim P_j = \sum_i c_{ij}n_i$ ve $c_{jj} \ge 1$ olur.

::: theorem thm:modr-cdc (Brauer karşılıklılığı) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$C = D^{\mathsf T}D$'dir. Özel olarak $C$ simetriktir.
:::

Bunu yalnızca $p \nmid |G|$ iken ispatlıyoruz. O zaman $k[G]$ yarı basittir, dolayısıyla $J = 0$ ve $P_j = S_j$ olur. Demek ki $C = I$'dır ve @cor:modr-coprime gereğince $D^{\mathsf T}D = I$'dır. Genel durum, her $P_j$'yi $R$ üzerindeki bir kafese yükseltir ve iki yolla sayar [@serre1977, Kesim III]. @exr:modr-reciprocity bunun ana hatlarını verir.

## Örnekler

$C_p$ için tek esas ayrışmaz modül, $p$ tane aşikâr çarpanı olan $k[G] = J_p$'dir. Demek ki $C = (p)$'dir. $D$ matrisi, $1$ olan $p$ elemandan oluşan bir sütundur ve $D^{\mathsf T}D = (p)$'dir.

$p = 2$'de $S_3$ için @sec:modr-indecomposable kısmı, $P_1$'in boyutu $2$ olmak ve iki aşikâr çarpanı bulunmak üzere, $k[G] = P_1 \oplus V_0^2$ olduğunu buldu. Demek ki $P_{V_0} = V_0$ ve $C = \operatorname{diag}(2, 1)$ olur.

$p = 3$'te $S_3$ için $s = (1\,2)$ alın. $(1 + s)^2 = 2(1 + s)$ olduğundan $e = -(1 + s)$ bir idempotenttir. $k[G]e$ modülünün tabanı, $\langle s \rangle$'nin yan küme temsilcilerinin bir kümesindeki $g$'ler için $ge$'lerdir. Demek ki bu, @sec:modr-opening kısmındaki $k^3$ permütasyon modülüdür. Alt modülleri, çarpanları $1$, $\operatorname{sgn}$ ve $1$ olan bir zincir oluşturur, dolayısıyla modül ayrışmazdır ve tepesi $1$'dir. Demek ki $P_1 = k^3$ ve $P_{\operatorname{sgn}} = P_1 \otimes \operatorname{sgn}$ olur. Bu,
$$ C_{S_3, 3} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}, \qquad \det C = 3 , $$
verir ve @prop:modr-small önermesindeki $D_{S_3, 3}$ matrisi için $D^{\mathsf T}D$ aynıdır.

$p = 2$'de $S_4$ için @thm:modr-cdc ve $D_{S_4, 2}$, @fig:modr-cartan içindeki matrisi verir:
$$ C_{S_4, 2} = \begin{pmatrix} 4 & 2 \\ 2 & 3 \end{pmatrix}, \qquad \det C = 8 . $$
O zaman $\dim P_1 = 4 + 2 \cdot 2 = 8$ ve $\dim P_{V_0} = 2 + 3 \cdot 2 = 8$'dir; $1 \cdot 8 + 2 \cdot 8 = 24$ olur. $p = 3$'te $S_4$ için $\det C = 3$'tür ve her $P_j$'nin boyutu $3$'tür, dolayısıyla $\sum_j n_j \dim P_j = 3(1 + 1 + 3 + 3) = 24$ olur.

::: figure fig:modr-cartan {fig=a8-modr-cartan width=0.9}
$p = 2$'de $S_4$ için $D^{\mathsf T}D$ çarpımı. $4$ elemanı, birinci sütununda $1$ olan dört satırı; $2$ elemanı, iki sütununda da $1$ olan satırları sayar.
:::

Buradaki örneklerin her birinde $\det C$, $p$'nin bir kuvvetidir. Paket $S_5$ için $p = 2$ ve $3$'te sırasıyla $\det C = 16$ ve $9$ bulur.

::: check chk:modr-cartan
1. $p = 2$'de $C_2 \times C_2$ için $C$'yi bulun.
2. $\dim P_1$ ve $\dim P_{V_0}$'ı bulmak için $C_{S_3, 2}$'yi kullanın ve $|G| = \sum_j n_j\dim P_j$ olduğunu kontrol edin.
3. $p = 3$'te $S_4$ için $C$'yi $D_{S_4, 3}$'ten bulun.
:::

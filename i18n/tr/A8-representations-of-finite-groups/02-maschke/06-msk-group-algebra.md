---
title: "Karmaşık sayılar üzerinde grup cebiri"
source: content/A8-representations-of-finite-groups/02-maschke/06-msk-group-algebra.md
source_hash: "06e3cbb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, $\mathbb{C}[G]$'nin biçimini yarı basit halkalar teorisinden buldu: $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$; burada $|G| = n_1^2 + \dots + n_r^2$'dir ve $r$, eşlenik sınıflarının sayısıdır (A6, @thm:artw-sum-of-squares). Demek ki $G$'nin $\mathbb{C}$ üzerinde tam olarak $r$ indirgenemez temsili vardır ve dereceleri $n_1, \dots, n_r$'dir. Şimdi aynı olguları, $G$'nin $\mathbb{C}[G]$ üzerinde soldan çarpma ile etki ettiği düzenli temsilin (@def:rgal-regular) içinde göreceğiz.

::: theorem thm:msk-regular (Düzenli temsil) {lean="none: the proof needs the decomposition of the regular representation into irreducible ones with their multiplicities, which is long and left to a later pass"}
$W$, $G$'nin $\mathbb{C}$ üzerinde indirgenemez bir temsili olsun. O zaman $\operatorname{Hom}_G(\mathbb{C}[G], W) \cong W$ olur, dolayısıyla $W$, $\mathbb{C}[G]$'de tam olarak $\dim W$ kez geçer. Buradan, $G$'nin denklik farkıyla sonlu sayıda $W_1, \dots, W_r$ indirgenemez temsili vardır ve
$$ \mathbb{C}[G] \cong W_1^{\dim W_1} \oplus \dots \oplus W_r^{\dim W_r}, \qquad |G| = (\dim W_1)^2 + \dots + (\dim W_r)^2 . $$
:::

::: proof
Bir $f$ örgüleyen dönüşümünü $f(1) \in W$'ye gönderin. $f(a) = f(a \cdot 1) = af(1)$ olduğundan $f$ dönüşümü $f(1)$ ile belirlenir. Her $w \in W$ için $a \mapsto aw$ dönüşümü $G$-doğrusaldır ve $1$'i $w$'ye gönderir. Demek ki $f \mapsto f(1)$, $W$ üzerine bir izomorfizmadır ve @prop:msk-multiplicity-hom gereğince $m_W(\mathbb{C}[G]) = \dim W$ olur. Böylece her indirgenemez $W$, boyutu sonlu olan ve $|G|$'ye eşit olan $\mathbb{C}[G]$'de geçer, dolayısıyla bunlardan sonlu sayıda vardır. Boyutları saymak kareler toplamını verir.
:::

$S_4$ için dereceler $1, 1, 2, 3, 3$'tür ve @fig:msk-isotypic içindeki gibi $24 = 1 + 1 + 4 + 9 + 9$ olur. $S_3$ için dereceler $1, 1, 2$'dir ve $6 = 1 + 1 + 4$ olur. $a \mapsto (\varepsilon(a), \operatorname{sgn}(a), \rho(a))$ dönüşümü, A6, @prop:artw-cs3 önermesindeki $\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$ izomorfizmasıdır. @fig:msk-regular onu bir blok matris olarak gösterir.

::: figure fig:msk-regular {fig=a8-msk-regular width=0.95}
$\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$. $r$'nin, $s_3$'ün ve genel bir elemanın, blok boyları $1$, $1$ ve $2$ olan blok köşegen matrisler olarak görüntüleri.
:::

Üreteci $g$ olan $C_N$ devirli grubu için $N$ indirgenemez temsilin hepsinin derecesi $1$'dir: $\omega = e^{2\pi i/N}$ olmak üzere $g \mapsto \omega^k$. Düzenli temsilde $g$, indisler $N$ modülünde olmak üzere $Se_j = e_{j+1}$ kaydırmasıdır. A2'nin $f_k$ Fourier tabanı $Sf_k = \omega^{-k}f_k$ eşitliğini sağlar, dolayısıyla $\mathbb{C}[C_N]$'yi $N$ değişmez doğruya ayırır. Taban değişikliği, $U_{jk} = \omega^{jk}/\sqrt{N}$ olan üniter $U$ matrisidir (A2, @prop:cip-dft-unitary); bu matris $N = 8$ için @fig:msk-dft içinde gösterilmiştir.

::: figure fig:msk-dft {fig=a8-msk-dft width=0.95}
$\mathbb{C}[C_8]$'in Fourier tabanının $U$ matrisi. $j$ satırındaki ve $k$ sütunundaki ibre, $\omega = e^{2\pi i/8}$ olmak üzere, $\omega^{jk}$ yönünü gösterir.
:::

## Fourier dönüşümü

::: definition def:msk-fourier (Sonlu grup üzerinde Fourier dönüşümü)
$f : G \to \mathbb{C}$ olsun. $G$'nin her $\rho$ temsilinde $f$'yi $\hat{f}(\rho) = \sum_{g \in G} f(g)\rho(g)$ matrisine gönderen dönüşüme **sonlu grup üzerinde Fourier dönüşümü** (Fourier transform on a finite group) denir. $f$'nin Fourier dönüşümü, $W_i$ üzerindeki $\rho_i$ indirgenemez temsilleri üzerinden $\hat{f}(\rho_1), \dots, \hat{f}(\rho_r)$ listesidir.
:::

::: lean def:msk-fourier
:::

$f$, $\mathbb{C}[G]$'de $a = \sum_g f(g)g$ olarak görülürse $\hat{f}(\rho) = \rho(a)$ olur. $\mathbb{C}[G]$'deki çarpım, $(f * h)(g) = \sum_{xy = g} f(x)h(y)$ evrişimidir, dolayısıyla $\widehat{f * h}(\rho) = \hat{f}(\rho)\hat{h}(\rho)$ olur. Fourier dönüşümü cebirlerin bir $\mathbb{C}[G] \to \prod_i \operatorname{End}(W_i)$ izomorfizmasıdır. Birebirdir: bütün $i$ için $\rho_i(a) = 0$ ise @thm:msk-regular gereğince $a$, $\mathbb{C}[G]$ üzerinde $0$ olarak etki eder, dolayısıyla $a = a \cdot 1 = 0$ olur. İki tarafın da boyutu $|G|$'dir. $C_N$ ve $g \mapsto \omega^{-k}$ temsili için $\hat{f}$, $\sqrt{N}X_k$'dir; burada $X$, A2, @def:cip-dft tanımındaki ayrık Fourier dönüşümüdür. Kısım 3.5, Fourier dönüşümünün tersini bir formülle verir.

::: check chk:msk-group-algebra
1. Mertebesi $6$ olan hiçbir grubun neden derecesi $3$ olan indirgenemez bir temsili yoktur?
2. Mertebesi $8$ olan bir grubun derecesi $1$ olan tam olarak $4$ temsili vardır. Öteki dereceler nedir?
3. $f(1) = 1$ ve $g \neq 1$ için $f(g) = 0$ olsun. $\hat{f}(\rho)$'yu bulun.
:::

---
title: "Bloklar"
source: content/A8-representations-of-finite-groups/11-modular-representations/07-modr-blocks.md
source_hash: "c04f5a37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C_{S_3, 2} = \operatorname{diag}(2, 1)$ matrisi iki bloğa ayrılır, $C_{S_4, 2}$ ise ayrılmaz. Bu ayrılma $k[G]$'nin merkezinden gelir.

## k[G]'nin blokları

Merkezî bir $f \ne 0$ idempotenti, sıfırdan farklı iki ortogonal merkezî idempotentin toplamı değilse ilkeldir. $Z(k[G])$'nin boyutu sonlu olduğundan, ortogonal ilkel merkezî $f_i$ idempotentleriyle $1 = f_1 + \dots + f_s$ olur. Bunlar tektir: ilkel bir merkezî $f$ idempotenti için her $ff_i$ hem $0$ ya da $f$'dir hem de $0$ ya da $f_i$'dir, dolayısıyla $f$, $f_i$'lerden biridir.

::: definition def:modr-block (Blok)
$B_i = k[G]f_i$ iki yanlı idealine, $k[G]$ için, $f_i$'ye karşılık gelen **grup cebirinin bloğu** (block of a group algebra) denir. O zaman halkalar olarak $k[G] = B_1 \times \dots \times B_s$'dir.
:::

::: lean def:modr-block
:::

Bir $M$ modülü $f_1M \oplus \dots \oplus f_sM$'dir, dolayısıyla ayrışmaz bir modül tek bir bloktadır: bir $f_i$ onun üzerinde $1$, ötekiler $0$ olarak etki eder. O zaman $f_i$, bütün bileşim çarpanları üzerinde $1$ olarak etki eder. Demek ki her $P_j$ ve çarpanları tek bir bloktadır ve $C$ blok köşegendir.

Bloklar $\operatorname{Irr}(G)$'yi de ayırır. $\rho$'nun matrisleri $\mathrm{GL}_d(R)$'de olsun. Bir $z_K$ sınıf toplamı $\omega_\chi(z_K)$ skaleri olarak etki eder (@def:chor-central-character) ve $\rho(z_K)$'nin elemanları $R$'dedir, dolayısıyla $\omega_\chi(z_K) \in R$ olur. $z_K$'nin indirgemesi, $k[G]$'deki sınıf toplamıdır ve $k^d$ üzerinde $\theta(\omega_\chi(z_K))$ olarak etki eder. @prop:chor-class-sums önermesinin ispatına göre sınıf toplamları $Z(k[G])$'yi gerer. Demek ki merkez $k^d$ üzerinde skalerler olarak etki eder ve tam olarak bir $f_i$, $1$ olarak etki eder. Demek ki $\bar\chi$'nin bütün bileşim çarpanları tek bir bloktadır; bu, $\chi$'nin bloğudur.

$p = 2$'de $S_3$ için iki blok vardır: $\{1, \operatorname{sgn}\}$ ve $\{\chi_2\}$. $p = 3$'te $S_3$ için ve $p = 2$'de $S_4$ için, $C$ blok köşegen olmadığından, tek bir blok vardır. $p = 3$'te $S_4$ için @fig:modr-blocks üç blok gösterir: $\{1, \operatorname{sgn}, \chi_2\}$, $\{\chi_3\}$ ve $\{\chi_3'\}$.

::: figure fig:modr-blocks {fig=a8-modr-blocks width=0.9}
$S_4$'ün, $p = 2$ için ve $p = 3$ için bloklara ayrılmış indirgenemez karakterleri; her bloğun basit modülleri altındadır.
:::

## Eksikliği sıfır olan bloklar

::: theorem thm:modr-defect-zero (Eksikliği sıfır olan bloklar) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$p \nmid m$ olmak üzere $|G| = p^am$ ve $p^a \mid \chi(1)$ olmak üzere $\chi \in \operatorname{Irr}(G)$ olsun. O zaman $\chi$, bloğundaki tek indirgenemez karakterdir. $\bar\chi$ indirgemesi basit ve projektiftir ve bloğun tek basit modülüdür.
:::

::: proof
$n = \chi(1)$ ve $e$, @thm:chor-central-idempotents teoremindeki $e_\chi$ olsun. @thm:bpq-degree-divides gereğince $b \mid m$ olmak üzere $n/|G| = 1/b$'dir, dolayısıyla $p \nmid b$ olur. $\overline{\chi(g)} = \chi(g^{-1})$ değerleri $\mathbb{Z}[\zeta]$'dadır, dolayısıyla $e \in R[G]$ olur. $\rho$'nun matrisleri $\mathrm{GL}_n(R)$'de olsun. $X \in M_n(R)$ için şunu alın:
$$ a_X = \frac{n}{|G|}\sum_{g \in G}\operatorname{tr}\bigl(\rho(g^{-1})X\bigr)\,g \in R[G] . $$
@thm:chor-fourier-inversion gereğince $\rho(a_X) = X$'tir ve $a_X$ öteki indirgenemez temsiller üzerinde $0$ olarak etki eder, dolayısıyla $a_Xe = a_X$ olur. Demek ki $\rho$, $R[G]e$'yi $M_n(R)$'nin üzerine gönderir ve $\mathbb{C}[G]e$ üzerinde birebir olduğundan burada da birebirdir. $e$ merkezî bir idempotent olduğundan $R[G] = R[G]e \times R[G](1 - e)$'dir. $\theta$'yı katsayılara uygulayın. $R[G]e$ üzerindeki çekirdeği $\mathfrak{p}R[G]e$'dir, dolayısıyla $F[G]\bar e \cong M_n(F)$ olur. O zaman $k[G]\bar e \cong M_n(k)$ olmak üzere $k[G] = k[G]\bar e \times k[G](1 - \bar e)$'dir. Merkezi $k\bar e$'dir, dolayısıyla $\bar e$ ilkeldir. Demek ki $k[G]\bar e$, boyutu $n$ olan tek bir basit modülü bulunan bir bloktur ve bu modül, $k[G]$'nin bir toplam terimi olduğundan projektiftir. $\bar\chi$ üzerinde $\bar e$, $\theta(\rho(e)) = I$ olarak etki eder, dolayısıyla $\bar\chi$ bu modüldür. $\psi \ne \chi$ için $e$, $\psi$ üzerinde $0$ olarak etki eder, dolayısıyla $\bar e$, $\bar\psi$ üzerinde $0$ olarak etki eder.
:::

Böyle bir bloğun eksikliğinin (defect) sıfır olduğunu söyleriz. $p = 2$'de $S_3$'ün $\chi_2$'si ve $p = 3$'te $S_4$'ün $\chi_3$, $\chi_3'$ karakterleri buna örnektir. Mertebesi $2^3 \cdot 3 \cdot 5$ olan $S_5$ için @fig:modr-defect dereceleri gösterir: hiçbiri $8$ ile bölünmez, $6$ derecesi $3$ ile bölünür ve $5$ olan iki derece $5$ ile bölünür.

::: figure fig:modr-defect {fig=a8-modr-defect width=0.9}
$S_5$'in $1, 1, 4, 4, 5, 5, 6$ yedi derecesi ve asalların $8$, $3$ ve $5$ tam kuvvetleri. Bir derece, tam kuvvet onu böldüğünde $p$ için işaretlenmiştir.
:::

## Teori nereye gider

Her bloğun bir eksiklik grubu (defect group) vardır; bu, bloğun eksikliği sıfır olmaktan ne kadar uzak olduğunu ölçen bir $p$-alt grubudur. Green karşılıklılığı, $G$'nin, köşesi (vertex) bir $Q$ $p$-alt grubu olan ayrışmaz modüllerini $N_G(Q)$'nunkilerle eşler. Brauer'in ana teoremleri, $G$'nin eksiklik grubu verilen bir $Q$ olan bloklarını $N_G(Q)$'nun bloklarıyla eşler [@alperin1986]. Bu araçlar A26 Lie Tipi Sonlu Grupların Temsilleri'ne götürür (@fig:modr-map).

::: figure fig:modr-map {fig=a8-modr-map width=0.9}
Bu bölümden Green karşılıklılığına ve Brauer'in ana teoremlerine, oradan da A26 Lie Tipi Sonlu Grupların Temsilleri'ne.
:::

::: check chk:modr-blocks
1. $k[C_p]$'nin kaç bloğu vardır?
2. $p = 3$'te $A_4$'ün hangi karakterlerinin eksikliği sıfırdır?
3. $p$, $|G|$'yi böldüğünde aşikâr karakterin eksikliği neden hiçbir zaman sıfır olamaz?
:::

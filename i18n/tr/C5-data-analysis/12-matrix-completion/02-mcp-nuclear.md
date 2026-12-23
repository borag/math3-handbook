---
title: "Nükleer norm"
source: content/C5-data-analysis/12-matrix-completion/02-mcp-nuclear.md
source_hash: "e54ef7d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{diag}(x)$ köşegen matrisinin rankı, $x$'in sıfırdan farklı elemanlarının sayısıdır. Bölüm 4'ün lassosu bu sayının yerine, dışbükey olan $\sum_i |x_i|$ 1-normunu koyar. Genel bir matris için aynı adım, sıfırdan farklı tekil değerlerin sayısının yerine onların toplamını koyar.

## Tanım

Gerçek $m \times n$ boyutlu matrislerin iç çarpımı için $\langle A, B \rangle = \operatorname{tr}(A^{\mathsf T} B)$ yazın; böylece $\langle A, A \rangle = \lVert A \rVert_F^2$ olur. $\nu = \min(m, n)$ olsun.

::: definition def:mcp-nuclear (Nükleer norm)
$A \in \mathbb{R}^{m \times n}$'nin tekil değerleri $\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$ olsun. $A$'nın **nükleer norm**u (nuclear norm), öteki adıyla **iz normu** (trace norm), şudur:
$$ \lVert A \rVert_* = \sum_{i=1}^\nu \sigma_i . $$
:::

::: lean def:mcp-nuclear
:::

Bu, @def:cond-schatten tanımındaki Schatten 1-normudur, dolayısıyla üniter değişmez bir normdur ve @cor:eym-nuclear onun düşük ranklı en iyi yaklaşımlarını verir. $\lVert B \rVert_2 \le 1$ olan $B$ için @eq:cond-trace-inequality iz eşitsizliği $|\langle B, A \rangle| \le \sum_i \sigma_i(A) \sigma_i(B) \le \lVert A \rVert_*$ verir. $A = U \Sigma V^{\mathsf T}$ ise $B = U V^{\mathsf T}$ matrisi sınıra ulaşır. Demek ki C3'ün dualitesindeki gibi
$$ \lVert A \rVert_* = \max \{ \langle B, A \rangle : \lVert B \rVert_2 \le 1 \} , $$ {#eq:mcp-dual}
olur ve nükleer norm, spektral normun dual normudur (@def:cond-dual-norm). Pozitif yarı tanımlı bir matrisin tekil değerleri özdeğerleridir, dolayısıyla nükleer normu izidir (@exr:mcp-psd-trace). İkinci adı bu açıklar.

Sıradaki sonuç, spektral birim yuvar üzerinde, rankın altında kalan hiçbir dışbükey fonksiyonun nükleer normdan büyük olmadığını söyler. Onu ispatsız veriyoruz.

::: proposition prop:mcp-fazel (Rankın dışbükey zarfı) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm and no spectral norm"}
$\mathcal{B} = \{ A \in \mathbb{R}^{m \times n} : \lVert A \rVert_2 \le 1 \}$ olsun. $g \colon \mathcal{B} \to \mathbb{R}$ dışbükeyse ve her $A \in \mathcal{B}$ için $g(A) \le \operatorname{rank} A$ ise her $A \in \mathcal{B}$ için $g(A) \le \lVert A \rVert_*$'dır [@fazel2002].
:::

Nükleer normun kendisi de böyle bir $g$'dir: $\mathcal{B}$ üzerinde her $\sigma_i(A) \le 1$'dir, dolayısıyla $\lVert A \rVert_* = \sum_{i \le \operatorname{rank} A} \sigma_i(A) \le \operatorname{rank} A$ olur. Demek ki $\mathcal{B}$ üzerinde rankın altındaki en büyük dışbükey fonksiyondur, yani rankın dışbükey zarfıdır.

@fig:mcp-balls içindeki resim, simetrik $2 \times 2$ matrisler üzerindeki birim yuvarları karşılaştırır. Köşegen matrisler üzerinde nükleer yuvar $|x| + |z| \le 1$ karesidir; köşeleri, rankı bir olan matrislerin bulunduğu eksenlerin üzerindedir. Genel konumdaki bir doğruyla karşılaşan küçük bir yuvar ona ilk olarak bir köşede değer, dolayısıyla rankı bir olan bir matris seçer.

::: figure fig:mcp-balls {fig=c5-mcp-balls width=0.95}
Simetrik $2 \times 2$ matrisler üzerinde nükleer normun (tonlanmış), Frobenius normunun ve spektral normun (kesikli) birim yuvarları. (a) $\operatorname{diag}(x, z)$ köşegen matrisleri. (b) İzi $\frac12$ olan matrisler; seçilen koordinatlarda yuvarlar $\frac12$, $\frac{\sqrt 7}{4}$ ve $\frac34$ yarıçaplı disklerdir ve rankı bir olan matrisler $\frac14$ yarıçaplı çemberi oluşturur. Onun içindeki daha koyu disk pozitif yarı tanımlı matrisleri içerir; orada nükleer norm $\frac12$ izidir.
:::

## Alt diferansiyel

Nükleer norm, düşük ranklı bir matriste, $|x|$'in 0'da türevlenemediği gibi türevlenemez. Alt diferansiyeli (@def:cvxf-subgradient) bir kümedir.

::: theorem thm:mcp-subdifferential (Nükleer normun alt diferansiyeli) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear and spectral norms, from which the subdifferential is built"}
$A \in \mathbb{R}^{m \times n}$'nin rankı $r$ ve indirgenmiş tekil değer ayrışımı $A = U_r \Sigma_r V_r^{\mathsf T}$ olsun; burada $U_r \in \mathbb{R}^{m \times r}$ ve $V_r \in \mathbb{R}^{n \times r}$'dir. O zaman şu geçerlidir:
$$ \partial \lVert A \rVert_* = \{ G : \lVert G \rVert_2 \le 1 , \ \langle G, A \rangle = \lVert A \rVert_* \} = \{ U_r V_r^{\mathsf T} + W : U_r^{\mathsf T} W = 0 , \ W V_r = 0 , \ \lVert W \rVert_2 \le 1 \} . $$
:::

::: proof
*Birinci küme.* $G$, her $B$ için $\lVert B \rVert_* \ge \lVert A \rVert_* + \langle G, B - A \rangle$ olduğunda bir alt gradyandır. $\lVert G \rVert_2 \le 1$ ve $\langle G, A \rangle = \lVert A \rVert_*$ ise sağ taraf @eq:mcp-dual gereğince $\langle G, B \rangle \le \lVert B \rVert_*$'dır. Tersine, $B = 0$ alınırsa $\langle G, A \rangle \ge \lVert A \rVert_*$, $B = 2A$ alınırsa $\langle G, A \rangle \le \lVert A \rVert_*$ çıkar. O zaman eşitsizlik $\langle G, B \rangle \le \lVert B \rVert_*$ biçimini alır; $x, y$ birim vektörleriyle $B = x y^{\mathsf T}$ ise $x^{\mathsf T} G y \le 1$ verir, dolayısıyla $\lVert G \rVert_2 \le 1$'dir.

*İkinci küme.* $G$ birinci kümede olsun; $U_r$'nin sütunları $u_i$, $V_r$'nin sütunları $v_i$ olsun. O zaman $\sum_{i \le r} \sigma_i \, u_i^{\mathsf T} G v_i = \langle G, A \rangle = \sum_{i \le r} \sigma_i$'dir, her $u_i^{\mathsf T} G v_i \le 1$ ve her $\sigma_i > 0$'dır. Dolayısıyla $u_i^{\mathsf T} G v_i = 1$ olur. $\lVert G v_i \rVert \le 1$ olduğundan Cauchy-Schwarz eşitsizliğindeki eşitlik $G v_i = u_i$ verir; aynı yolla $G^{\mathsf T} u_i = v_i$ olur. $W = G - U_r V_r^{\mathsf T}$ koyun. O zaman $W V_r = U_r - U_r = 0$ ve $U_r^{\mathsf T} W = V_r^{\mathsf T} - V_r^{\mathsf T} = 0$'dır. $P = V_r V_r^{\mathsf T}$ ile $W = W(I - P) = G(I - P)$'dir, dolayısıyla $\lVert W \rVert_2 \le 1$ olur.

Tersine, ikinci kümedeki gibi $G = U_r V_r^{\mathsf T} + W$ olsun. O zaman $\langle W, A \rangle = \operatorname{tr}(W^{\mathsf T} U_r \Sigma_r V_r^{\mathsf T}) = 0$ ve $\langle U_r V_r^{\mathsf T}, A \rangle = \operatorname{tr} \Sigma_r = \lVert A \rVert_*$'dır. Bir vektörü, $V_r^{\mathsf T} y = 0$ olmak üzere $x = V_r a + y$ olarak yazın. O zaman $G x = U_r a + W y$ olur ve $U_r^{\mathsf T} W = 0$ olduğundan iki terim ortogonaldir. Dolayısıyla $\lVert G x \rVert^2 = \lVert a \rVert^2 + \lVert W y \rVert^2 \le \lVert a \rVert^2 + \lVert y \rVert^2 = \lVert x \rVert^2$'dir.
:::

$A = 0$'da alt diferansiyel, spektral birim yuvardır. Rankı tam, yani $\nu$ olan $A$ için $U_r$ ya da $V_r$ kare ve ortogonaldir, dolayısıyla $W = 0$ olur ve nükleer normun gradyanı $U_r V_r^{\mathsf T}$'dir.

## Varyasyonel bir biçim

Rankı en çok $k$ olan bir matris, çarpanlarının her birinde $k$ sütun bulunan bir $U V^{\mathsf T}$ çarpımıdır. Nükleer norm böyle bir çarpımın en küçük maliyetidir.

::: theorem thm:mcp-variational (Nükleer normun varyasyonel biçimi) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear norm"}
$Z \in \mathbb{R}^{m \times n}$ ve $k \ge \operatorname{rank} Z$ olsun. O zaman şu geçerlidir:
$$ \lVert Z \rVert_* = \min \Big\{ \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) : U \in \mathbb{R}^{m \times k} , \ V \in \mathbb{R}^{n \times k} , \ U V^{\mathsf T} = Z \Big\} . $$ {#eq:mcp-variational}
:::

::: proof
$Z = U_z \Sigma V_z^{\mathsf T}$, rankı $r$ olan bir indirgenmiş tekil değer ayrışımı olsun. $U V^{\mathsf T} = Z$ ise
$$ \lVert Z \rVert_* = \operatorname{tr}(U_z^{\mathsf T} Z V_z) = \langle U^{\mathsf T} U_z , V^{\mathsf T} V_z \rangle \le \lVert U^{\mathsf T} U_z \rVert_F \, \lVert V^{\mathsf T} V_z \rVert_F \le \lVert U \rVert_F \, \lVert V \rVert_F \le \tfrac12 \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) , $$
olur; bunlar Cauchy-Schwarz eşitsizliğinden, $U_z$ ve $V_z$'nin sütunlarının ortonormal olmasından ve $2st \le s^2 + t^2$'den çıkar. $k - r$ sıfır sütunuyla $U = [U_z \Sigma^{1/2}, 0]$ ve $V = [V_z \Sigma^{1/2}, 0]$ alın. O zaman $U V^{\mathsf T} = Z$ ve $\lVert U \rVert_F^2 = \lVert V \rVert_F^2 = \operatorname{tr} \Sigma = \lVert Z \rVert_*$ olur, dolayısıyla minimuma ulaşılır.
:::

Teorem, nükleer norm üzerindeki bir cezayı iki çarpan üzerinde ridge türünde bir cezaya dönüştürür. @sec:mcp-als onu kullanır.

::: check chk:mcp-nuclear
1. $\operatorname{diag}(3, -4)$'ün ve bütün elemanları 1 olan $2 \times 2$ matrisin nükleer normunu bulun.
2. $\lVert \cdot \rVert_*$'ın $e_1 e_1^{\mathsf T} \in \mathbb{R}^{2 \times 2}$'deki, $e_1 e_1^{\mathsf T}$'den farklı bir alt gradyanını verin.
3. Satırları $(1, 2)$ ve $(2, 4)$ olan $Z$ için, @eq:mcp-variational içindeki minimuma ulaşan, tek bir sütunu olan $U$ ve $V$'yi bulun.
:::

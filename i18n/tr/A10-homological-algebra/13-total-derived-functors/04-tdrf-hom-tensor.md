---
title: "RHom ve türetilmiş tensör çarpımı"
source: content/A10-homological-algebra/13-total-derived-functors/04-tdrf-hom-tensor.md
source_hash: "0578cb38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Türetilmiş Hom

$R$ bir halka olsun. Sol $R$-modül komplekslerinin kategorileri için $\mathsf{K}(R)$ ve $\mathsf{D}(R)$ yazın. Bir $A$ kompleksi için $\operatorname{Hom}^\bullet_R(A, -)$ funktörü kaydırmaları ve konileri işaretsiz korur, dolayısıyla üçgenlenmiş bir $\mathsf{K}(R) \to \mathsf{D}(\mathbb{Z})$ funktörüdür.

::: definition def:tdrf-rhom (Türetilmiş Hom) {lean="none: Mathlib has no the derived Hom of complexes of modules"}
$\mathbf{R}\operatorname{Hom}_R(A, B)$ **türetilmiş Hom**'u (derived Hom), $\operatorname{Hom}^\bullet_R(A, -)$'nin sağdan toplam türetilmiş funktörünün $B$'deki değeridir. Dolayısıyla $\operatorname{Hom}^\bullet_R(A, I)$'dır; burada $B \to I$, K-injektif bir komplekse bir kuazi izomorfizmadır.
:::

::: proposition prop:tdrf-rhom (Hesaplamanın iki yolu) {lean="none: the statement uses the derived Hom of complexes of modules, which Mathlib does not have"}
1. $H^n(\mathbf{R}\operatorname{Hom}_R(A, B)) \cong \operatorname{Hom}_{\mathsf{D}(R)}(A, B[n])$'dir. Modüller için bu $\operatorname{Ext}^n_R(A, B)$'dir.
2. $P \to A$, $P$ K-projektif olmak üzere bir kuazi izomorfizma olsun. O zaman $\mathbf{R}\operatorname{Hom}_R(A, B) \cong \operatorname{Hom}^\bullet_R(P, B)$'dir. Dolayısıyla $\mathbf{R}\operatorname{Hom}_R$, $\mathsf{D}(R)$ üzerinde iki değişkenin de bir funktörüdür.
:::

::: proof
1. @thm:chcx-hom-cohomology gereğince sol taraf $\operatorname{Hom}_{\mathsf{K}(R)}(A, I[n])$'dir. $I$ K-injektif olduğundan bu $\operatorname{Hom}_{\mathsf{D}(R)}(A, I[n])$'dir. Modüller için @thm:dcat-ext teoremini kullanın.
2. $\operatorname{Hom}^\bullet_R(P, B) \to \operatorname{Hom}^\bullet_R(P, I) \leftarrow \operatorname{Hom}^\bullet_R(A, I)$ dönüşümleri kuazi izomorfizmalardır. Konileri, bir kaydırma farkıyla, $X$ ve $Y$ asiklik kompleksleriyle $\operatorname{Hom}^\bullet_R(P, X)$ ve $\operatorname{Hom}^\bullet_R(Y, I)$'dır.
:::

## Türetilmiş tensör çarpımı

$A$ sağ $R$-modüllerin bir kompleksi, $B$ de sol $R$-modüllerin bir kompleksi olsun.

::: lemma lem:tdrf-flat (K-projektif kompleksler düzdür) {lean="none: the statement uses the tensor product of complexes, which Mathlib does not have"}
$P$ sağ $R$-modüllerin K-projektif bir kompleksi, $X$ de sol $R$-modüllerin asiklik bir kompleksi olsun. O zaman $P \otimes_R X$ asikliktir. Sol ile sağ yer değiştirdiğinde de aynısı geçerlidir.
:::

::: proof
Değişmeli grupların bir $C$ kompleksi için $C^+ = \operatorname{Hom}^\bullet_{\mathbb{Z}}(C, \mathbb{Q}/\mathbb{Z})$ olsun. $\mathbb{Q}/\mathbb{Z}$ injektif olduğundan $H^n(C^+) \cong \operatorname{Hom}(H^{-n}(C), \mathbb{Q}/\mathbb{Z})$'dir. Bu yalnızca $H^{-n}(C) = 0$ ise $0$'dır. Dolayısıyla $C$ ancak ve ancak $C^+$ asiklik ise asikliktir. @thm:chcx-adjunction teoreminin 1. maddesi gereğince
$$ (P \otimes_R X)^+ \cong \operatorname{Hom}^\bullet_R(P, X^+) . $$
Burada $X^+$ sağ $R$-modüllerin asiklik bir kompleksidir ve $P$ K-projektiftir, dolayısıyla sağ taraf asikliktir. Sol $R$-modüllerin bir $P$ kompleksi için 2. maddeyi kullanın.
:::

::: definition def:tdrf-tensor (Türetilmiş tensör çarpımı) {lean="none: Mathlib has no the derived tensor product of complexes of modules"}
$A \otimes^{\mathbf{L}}_R B$ **türetilmiş tensör çarpımı** (derived tensor product) $P \otimes_R B$'dir; burada $P \to A$, sağ $R$-modüllerin K-projektif bir kompleksinden bir kuazi izomorfizmadır. Bu, $- \otimes_R B$'nin soldan toplam türetilmiş funktörünün $A$'daki değeridir.
:::

K-projektif kompleksler @prop:tdrf-classes gereğince uyarlanmış bir sınıftır. @lem:tdrf-flat gereğince, $P'$ K-projektif olmak üzere bir $P' \to B$ kuazi izomorfizması şu kuazi izomorfizmaları verir:
$$ P \otimes_R B \leftarrow P \otimes_R P' \to A \otimes_R P' . $$ {#eq:tdrf-balance}
Dolayısıyla iki taraftan herhangi birini çözebiliriz ve modüller için $H^{-n}(A \otimes^{\mathbf{L}}_R B) = \operatorname{Tor}_n^R(A, B)$'dir. Bu, tek satırda @thm:exto-tor-balance teoremidir.

::: example ex:tdrf-four-six (İki devirli grup)
$A = \mathbb{Z}/4$ ve $B = \mathbb{Z}/6$ olsun. $-1$ ve $0$ derecelerindeki $P = (\mathbb{Z} \xrightarrow{4} \mathbb{Z})$ ile türetilmiş tensör çarpımı $\mathbb{Z}/6 \xrightarrow{4} \mathbb{Z}/6$'dır. Çekirdek $\{0, 3\}$, koçekirdek $\mathbb{Z}/2$'dir. @thm:dcat-hereditary gereğince
$$ \mathbb{Z}/4 \otimes^{\mathbf{L}}_{\mathbb{Z}} \mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2[1] . $$
$\mathbb{Z}/4 \otimes \mathbb{Z}/6 = \mathbb{Z}/2$ tensör çarpımı yalnızca bunun $0$ derecesindeki kohomolojisidir.
:::

::: example ex:tdrf-koszul (Düzlemin başlangıç noktası)
$R = k[x, y]$ olsun, $x$ ve $y$ de $k$ üzerinde $0$ olarak etki etsin. Koszul kompleksi $k$'nin serbest bir çözülümüdür. $k \otimes_R -$'den sonra bütün diferansiyelleri $0$'dır. Dolayısıyla vektör uzaylarının bir kompleksi olarak
$$ k \otimes^{\mathbf{L}}_R k \cong k \oplus k^2[1] \oplus k[2] . $$
Bildiğimiz tensör çarpımı yalnızca birinci toplam terimini görür (@cor:exto-koszul-tor).
:::

::: algorithm alg:tdrf-tensor (Tam sayılar üzerinde türetilmiş tensör çarpımı ve türetilmiş Hom)
Girdi: sonlu üreteçli serbest grupların sınırlı $A$ ve $B$ kompleksleri. Çıktı: $A \otimes^{\mathbf{L}} B$'nin ve $\mathbf{R}\operatorname{Hom}(A, B)$'nin kohomolojisi.

1. $A \otimes B$'nin ve $\operatorname{Hom}^\bullet(A, B)$'nin matrislerini @alg:chcx-total ile oluşturun.
2. Kohomolojiyi @alg:chcx-cohomology ile bulun.

Sonlu üreteçli bir grubu girdiye koymak için onun iki terimli serbest çözülümünü alın.
:::

## Eşleniklik

::: theorem thm:tdrf-adjunction (Türetilmiş eşleniklik) {lean="none: the statement uses the derived tensor product of complexes of modules, which Mathlib does not have"}
$R$ ve $S$ halkalar, $M$, $(S, R)$-çift modüllerin bir kompleksi, $N$ sol $R$-modüllerin bir kompleksi ve $P$ sol $S$-modüllerin bir kompleksi olsun. $\mathsf{D}(\mathbb{Z})$'de şu doğal izomorfizma vardır:
$$ \mathbf{R}\operatorname{Hom}_S(M \otimes^{\mathbf{L}}_R N, P) \cong \mathbf{R}\operatorname{Hom}_R(N, \mathbf{R}\operatorname{Hom}_S(M, P)) . $$ {#eq:tdrf-adjunction}
Dolayısıyla $M \otimes^{\mathbf{L}}_R -\colon \mathsf{D}(R) \to \mathsf{D}(S)$, $\mathbf{R}\operatorname{Hom}_S(M, -)$'nin sol eşleniğidir.
:::

::: proof
$N'$ K-projektif olmak üzere bir $N' \to N$ kuazi izomorfizması ve $I$ K-injektif olmak üzere $P \to I$ seçin. @eq:tdrf-balance gereğince sol $S$-modüllerin $M \otimes_R N'$ kompleksi $M \otimes^{\mathbf{L}}_R N$'dir. Dolayısıyla sol taraf $\operatorname{Hom}^\bullet_S(M \otimes_R N', I)$'dır. Sol $R$-modüllerin, $(rf)(m) = f(mr)$ ile, $\operatorname{Hom}^\bullet_S(M, I)$ kompleksi $\mathbf{R}\operatorname{Hom}_S(M, P)$'dir. $N'$ K-projektif olduğundan sağ taraf $\operatorname{Hom}^\bullet_R(N', \operatorname{Hom}^\bullet_S(M, I))$'dır. İki kompleks,
$$ \Phi(f)(y)(m) = (-1)^{|m||y|}f(m \otimes y) $$ {#eq:tdrf-adjunction-sign}
dönüşümüyle izomorftur; bu, @thm:chcx-adjunction teoreminin dönüşümüdür. $N'$'de ve $I$'da doğaldır. $0$ derecesindeki kohomoloji, @prop:tdrf-rhom önermesinin 1. maddesi gereğince eşlenik çifti verir.
:::

@fig:tdrf-adjunction üç kompleksin rollerini gösterir.

::: figure fig:tdrf-adjunction {fig=a10-tdrf-adjunction width=0.95}
Eşleniklik. $M$ çift modülü iki halkanın arasında durur. $M \otimes^{\mathbf{L}}_R N$'den çıkan bir morfizma, $N$'den $\mathbf{R}\operatorname{Hom}_S(M, P)$ kompleksine giden bir morfizma ile aynı şeydir. Yalnızca $N$ ve $P$ çözülür, $M$ hiçbir zaman çözülmez.
:::

Aynı akıl yürütme bütün eşlenik çiftler için bir kural verir.

::: proposition prop:tdrf-adjoint-pair (Türetilmiş eşlenik çiftler) {lean="none: Mathlib has the adjunction of absolute derived functors, but not derived functors on the bounded above and bounded below derived categories of this form"}
$F\colon \mathcal{A} \to \mathcal{B}$, $G$'nin sol eşleniği olsun. $\mathcal{A}$'nın yeterince projektif, $\mathcal{B}$'nin de yeterince injektif nesnesi olsun. $\mathsf{D}^-(\mathcal{A})$'daki $A$ ve $\mathsf{D}^+(\mathcal{B})$'deki $B$ için şu doğal izomorfizma vardır:
$$ \operatorname{Hom}_{\mathsf{D}(\mathcal{B})}(\mathbf{L}F(A), B) \cong \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(A, \mathbf{R}G(B)) . $$ {#eq:tdrf-adjoint-pair}
:::

::: proof
Projektif nesnelerin üstten sınırlı bir $P \to A$ kompleksini ve injektif nesnelerin alttan sınırlı bir $B \to J$ kompleksini alın. Her derecedeki eşleniklik doğal ve toplamsaldır, dolayısıyla diferansiyellere ve homotopilere uyar. Bu, $\operatorname{Hom}_{\mathsf{K}(\mathcal{B})}(F(P), J) \cong \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, G(J))$ verir. @thm:dcat-injectives gereğince sol taraf $\mathsf{D}(\mathcal{B})$'deki morfizmaların grubudur. @prop:dcat-hom ve @cor:resl-complex-projective gereğince sağ taraf $\mathsf{D}(\mathcal{A})$'dakilerin grubudur.
:::

::: check chk:tdrf-hom-tensor
1. $\mathbf{R}\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$'yı hesaplayın.
2. $C$ değişmeli grupların bir kompleksi olsun. $\mathbb{Z}/n \otimes^{\mathbf{L}}_{\mathbb{Z}} C$'yi bir koni olarak betimleyin.
3. $M$, $0$ derecesinde bir çift modül ise @eq:tdrf-adjunction-sign içindeki $\Phi$'nin işareti nedir?
:::

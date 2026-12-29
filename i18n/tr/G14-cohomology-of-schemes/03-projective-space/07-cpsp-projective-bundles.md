---
title: "Projektif lif demetleri"
source: content/G14-cohomology-of-schemes/03-projective-space/07-cpsp-projective-bundles.md
source_hash: "1ac96595"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her noktanın üzerinde bir projektif uzay

Kısım 3.2'nin bütün sonuçları her $A$ halkası üzerinde geçerlidir. Demek ki projektif uzayların bir ailesi için de geçerlidir. $Y$ bir şema ve $\mathcal{E}$, $Y$ üzerinde rankı $r \geq 2$ olan bir yerel serbest demet olsun. $\pi : \mathbb{P}(\mathcal{E}) \to Y$, $\pi^\ast\mathcal{E} \to \mathcal{O}(1)$ evrensel bölümüyle birlikte onun [[projective-bundle|projektif lif demeti]] olsun (@def:fop-projective-bundle). Demek ki @pit:fop-bundle uyarısındaki gibi, $y \in Y$ üzerindeki noktalar $\mathcal{E}$'nin bölümleridir.

$V = \operatorname{Spec} A$, $Y$'nin, üzerinde $\mathcal{E}$'nin bir $e_0, \dots, e_n$ tabanı olan bir afin açık alt kümesi olsun; burada $n = r - 1$'dir. $V$'ye *küçük* açık küme deriz. O zaman $\pi^{-1}(V) = \mathbb{P}^n_A$'dır ve evrensel bölüm $e_j$'yi $x_j$'ye gönderir. Demek ki Kısım 3.3'ün $S_1$ modülü, $dx_j = e_j$ ile, $\Gamma(V, \mathcal{E})$'dir. Küçük açık kümeler $Y$'nin topolojisinin bir tabanıdır. $\mathbb{P}^n_A \to \operatorname{Spec} A$ kuazi kompakt ve ayrılmış olduğundan $\pi$ morfizması da öyledir. Demek ki @thm:cech-direct-image gereğince bir $\mathcal{H}$ kuazi koherent demetinin [[higher-direct-image|yüksek direkt görüntüleri]] şunu sağlar:
$$ \Gamma(V, R^i\pi_\ast\mathcal{H}) = H^i(\mathbb{P}^n_A, \mathcal{H}) . $$ {#eq:cpsp-small}

$\operatorname{Sym}^m\mathcal{E}$, $W \mapsto \operatorname{Sym}^m\Gamma(W, \mathcal{E})$ ile ilişkili demet olsun. $V$ üzerinde serbesttir ve $e_j$'lerin derecesi $m$ olan tek terimlileri bir tabandır. $m < 0$ için $\operatorname{Sym}^m\mathcal{E} = 0$ koyarız. $\omega_{\mathbb{P}(\mathcal{E})/Y} = \Lambda^{r-1}\Omega_{\mathbb{P}(\mathcal{E})/Y}$ olsun.

::: theorem thm:cpsp-projective-bundle (Bir projektif lif demeti üzerinde direkt görüntüler) {lean="none: Mathlib has no projective bundles"}
$Y$ bir şema, $\mathcal{E}$, $Y$ üzerinde rankı $r \geq 2$ olan bir yerel serbest demet ve $\pi : \mathbb{P}(\mathcal{E}) \to Y$ olsun. $m \in \mathbb{Z}$ olsun.

1. $\pi_\ast\mathcal{O}(m) \cong \operatorname{Sym}^m\mathcal{E}$'dir. Özel olarak $\pi_\ast\mathcal{O}_{\mathbb{P}(\mathcal{E})} = \mathcal{O}_Y$'dir.
2. Bütün $i \neq 0, r - 1$ için $R^i\pi_\ast\mathcal{O}(m) = 0$'dır.
3. $\omega_{\mathbb{P}(\mathcal{E})/Y} \cong \pi^\ast(\det\mathcal{E}) \otimes \mathcal{O}(-r)$'dir ve Kısım 3.3'ün iz dönüşümleri bir $R^{r-1}\pi_\ast\omega_{\mathbb{P}(\mathcal{E})/Y} \to \mathcal{O}_Y$ izomorfizmasına yapışır.
4. $R^{r-1}\pi_\ast\mathcal{O}(m) \cong (\operatorname{Sym}^{-m-r}\mathcal{E} \otimes \det\mathcal{E})^\vee$'dir. $m > -r$ için $0$'dır.
5. $Y$ üzerindeki her $\mathcal{G}$ kuazi koherent demeti için $\pi_\ast\pi^\ast\mathcal{G} = \mathcal{G}$'dir ve $i > 0$ için $R^i\pi_\ast\pi^\ast\mathcal{G} = 0$'dır. Demek ki bütün $i \geq 0$ için $H^i(\mathbb{P}(\mathcal{E}), \pi^\ast\mathcal{G}) \cong H^i(Y, \mathcal{G})$'dir.
:::

::: proof
Her maddede $Y$ üzerinde bir dönüşüm kurarız. Bunun bir izomorfizma olup olmadığı, @eq:cpsp-small gereğince, küçük açık kümeler üzerinde test edilebilir.

1. Evrensel bölümün $m$'inci kuvveti bir $\pi^\ast\operatorname{Sym}^m\mathcal{E} \to \mathcal{O}(m)$ dönüşümüdür. Bu, bir $\operatorname{Sym}^m\mathcal{E} \to \pi_\ast\mathcal{O}(m)$ dönüşümüne karşılık gelir. $V$ üzerinde bu, @thm:cpsp-cohomology gereğince bir izomorfizma olan $S_m \to H^0(\mathbb{P}^n_A, \mathcal{O}(m))$'dir.
2. $V$ üzerinde bu, @thm:cpsp-cohomology teoreminin 2. maddesidir.
3. $\pi^{-1}(V)$ üzerinde @eq:cpsp-euler-sequence Euler dizisi şudur:
$$ 0 \to \Omega_{\mathbb{P}(\mathcal{E})/Y} \xrightarrow{\ \theta\ } \pi^\ast\mathcal{E} \otimes \mathcal{O}(-1) \xrightarrow{\ \delta\ } \mathcal{O} \to 0 . $$ {#eq:cpsp-relative-euler}
Burada $\delta$, evrensel bölümün $-1$ ile burgusudur. $S_1$'in iki $x_j$ ve $x_j'$ tabanı için zincir kuralı gereğince $\sum_j \frac{\partial g}{\partial x_j}dx_j = \sum_j \frac{\partial g}{\partial x_j'}dx_j'$'dür, dolayısıyla $\theta$ da tabana bağlı değildir. Demek ki diziler yapışır. @lem:smo-det gereğince $\omega_{\mathbb{P}(\mathcal{E})/Y} \cong \det(\pi^\ast\mathcal{E} \otimes \mathcal{O}(-1)) = \pi^\ast(\det\mathcal{E}) \otimes \mathcal{O}(-r)$ elde ederiz. @prop:cpsp-trace gereğince $H^n(\mathbb{P}^n_A, \omega) \to A$ iz dönüşümü, $V$ üzerinde $\mathcal{E}$'nin bütün tabanları için aynıdır. @thm:cpsp-cohomology teoreminin 5. maddesi gereğince daha küçük $V$ kümeleriyle uyumludur. Demek ki bu izomorfizmalar yapışır.

4. 3\. madde ve @prop:cech-projection gereğince $R^{r-1}\pi_\ast\mathcal{O}(-r) \otimes \det\mathcal{E} \cong \mathcal{O}_Y$'dir. Kesitlerle çarpma, @eq:cpsp-action dönüşümündeki gibi, şunu verir:
$$ \operatorname{Sym}^{-m-r}\mathcal{E} \otimes R^{r-1}\pi_\ast\mathcal{O}(m) \to R^{r-1}\pi_\ast\mathcal{O}(-r) \cong (\det\mathcal{E})^\vee . $$
Bu, $R^{r-1}\pi_\ast\mathcal{O}(m)$'den $\operatorname{Sym}^{-m-r}\mathcal{E} \otimes \det\mathcal{E}$'nin dualine bir dönüşümdür. $V$ üzerinde, $m$'nin yerine $-m - n - 1 = -m - r$ konularak @thm:cpsp-pairing gereğince bir izomorfizmadır.

5. $V$ üzerinde $\mathcal{G} = \widetilde{M}$ olsun. O zaman $\pi^\ast\mathcal{G}$, $\mathcal{O} \otimes_A M$'dir. @thm:cpsp-cohomology teoreminin 1. ve 2. maddeleri, $0$ burgusuyla, $H^0 = M$ ve $i \neq 0, n$ için $H^i = 0$ verir. Oradaki 4. madde gereğince $H^n(\mathcal{O} \otimes_A M) = H^n(\mathcal{O}) \otimes_A M = 0$'dır. Demek ki $\mathcal{G} \to \pi_\ast\pi^\ast\mathcal{G}$ kanonik dönüşümü bir izomorfizmadır ve $i > 0$ için $R^i$'ler $0$'dır. Son iddia @cor:shfc-leray sonucunun 1. maddesidir.
:::

::: example ex:cpsp-ruled (Doğrulardan oluşan lif demetleri)

1. $Y = \mathbb{P}^1_k$ ve $e \geq 0$ ile $\mathcal{E} = \mathcal{O} \oplus \mathcal{O}(e)$ olsun. 5\. madde gereğince $X = \mathbb{P}(\mathcal{E})$ yüzeyi için $h^0(\mathcal{O}_X) = 1$ ve $h^1(\mathcal{O}_X) = h^2(\mathcal{O}_X) = 0$'dır. 1, 2 ve 4. maddeler ile @cor:shfc-leray gereğince $H^i(X, \mathcal{O}(1)) = H^i(\mathbb{P}^1_k, \mathcal{E})$'dir. Demek ki $h^0(\mathcal{O}(1)) = e + 2$'dir. 4\. madde gereğince $R^1\pi_\ast\mathcal{O}(-2) = \mathcal{O}(-e)$'dir.
2. $C$, $k$ üzerinde derecesi $d$ olan bir düzlem eğrisi ve $\mathcal{E}$, $C$ üzerinde rankı $2$ olan bir demet olsun. O zaman $h^1(\mathbb{P}(\mathcal{E}), \mathcal{O}) = h^1(C, \mathcal{O}_C) = \frac{(d-1)(d-2)}{2}$ (@prop:cpsp-hypersurface) ve $h^2(\mathbb{P}(\mathcal{E}), \mathcal{O}) = h^2(C, \mathcal{O}_C) = 0$'dır. Demek ki $d \geq 3$ için bu yüzey, $\mathbb{P}^3$'teki hiçbir yüzeye izomorf değildir; oradaki yüzeyler için $h^1(\mathcal{O})$, $0$'dır.
:::

::: check chk:cpsp-projective-bundles

1. $\mathbb{P}^1$ üzerinde $\mathcal{E} = \mathcal{O} \oplus \mathcal{O}(1) \oplus \mathcal{O}(1)$ olsun. $\pi_\ast\mathcal{O}(2)$ ve $R^2\pi_\ast\mathcal{O}(-4)$'ü $\mathcal{O}(a)$ demetlerinin toplamları olarak hesaplayın.
2. $Y = \operatorname{Spec} A$ ve $\mathcal{E} = \mathcal{O}_Y^{n+1}$ ise @thm:cpsp-projective-bundle teoreminin 3. maddesi ne söyler?
3. Bütün $i$'ler için $h^i(\mathbb{P}^1 \times \mathbb{P}^2, \mathcal{O})$'yu iki yolla hesaplayın: iki izdüşümün her biriyle.
:::

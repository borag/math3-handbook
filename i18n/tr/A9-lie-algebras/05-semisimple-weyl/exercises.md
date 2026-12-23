---
title: "Alıştırmalar"
source: content/A9-lie-algebras/05-semisimple-weyl/exercises.md
source_hash: "d088296b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıştırma tersini söylemedikçe $L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiridir ve modüller sonlu boyutludur.

::: exercise exr:ssla-parts {level=1}
Şu elemanın soyut Jordan ayrışımını
$$ x = \begin{bmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & -4 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) $$
ve $\operatorname{ad} x$'in özdeğerlerini bulun.
:::

::: exercise exr:ssla-casimir-c2 {level=1}
$\mathbb{C}^2$ üzerindeki $\operatorname{tr}(xy)$'nin Casimir elemanını $\mathfrak{sl}_2$'nin $e + f$, $h$, $e - f$ tabanından hesaplayın. Bunun $\tfrac32I$ olduğunu kontrol edin.
:::

::: exercise exr:ssla-line-e {level=1}
$\mathbb{C}^2$'nin $\mathbb{C}e$ için, $\mathfrak{b}_2$ için ve $\mathfrak{sl}_2$ için bütün alt modüllerini bulun. Her durumda hangilerinin bir tümleyeni vardır?
:::

::: exercise exr:ssla-cube {level=1}
$V(1) \otimes V(1) \otimes V(1)$'i $\mathfrak{sl}_2$'nin $V(m)$ modüllerinin bir direkt toplamı olarak yazın. $ef + \tfrac12h^2 + fe$'nin onun üzerindeki özdeğerleri nelerdir?
:::

::: exercise exr:ssla-derivation-parts {level=2}
@lem:ssla-derivation-parts lemmasını yeniden ispatlayın. $b : L \otimes L \to L$, $b(x \otimes y) = [x, y]$ olan doğrusal dönüşüm olsun. $D' = D \otimes 1 + 1 \otimes D$ olmak üzere, $D$'nin ancak ve ancak $Db = bD'$ ise bir türetme olduğunu gösterin. $D'$'nün parçalarını bulun.
:::

::: exercise exr:ssla-casimir-commutes {level=2}
@prop:ssla-casimir-commutes önermesini yeniden ispatlayın. $\beta$, bir $k$ cismi üzerindeki bir $L$ Lie cebiri üzerinde dejenere olmayan, simetrik ve değişmez olsun. $u \otimes v$'yi $z \mapsto \beta(v, z)u$'ya gönderen $L \otimes L \to \operatorname{End}(L)$ izomorfizmasını kullanın. Hangi eleman $\operatorname{id}$'ye gider?
:::

::: exercise exr:ssla-casimir-scalar {level=2}
$L$ basit olsun ve $V$ aşikâr olmayan indirgenemez bir modül olsun.

1. Bir $j \neq 0$ sayısı için $\beta_V = j\kappa$ olduğunu gösterin.
2. $c_\kappa$'nın $V$ üzerinde $j\dim L/\dim V$ olarak etki ettiğini gösterin. $V(m)$ için $j$'yi bulun.
:::

::: exercise exr:ssla-sl-n {level=2}
$\mathfrak{sl}_n$ üzerindeki $\operatorname{tr}(xy)$'nin Casimir elemanının $\mathbb{C}^n$ üzerinde $(n^2 - 1)/n$ olarak etki ettiğini, matris birimleriyle bir hesapla gösterin. Demek ki $n = 3$ için $8/3$'tür.
:::

::: exercise exr:ssla-codim-one {level=2}
$V$ bir $L$-modülü ve $W$, koboyutu $1$ olan bir alt modül olsun. @lem:ssla-codim-one lemmasını $\dim V$ üzerinden tümevarımla yeniden ispatlayın. Sadık bir etkiye geçin ve $c = c_V$ ve $N = \dim V$ için $V = \ker c^N \oplus \operatorname{im} c^N$ eşitliğini kullanın.
:::

::: exercise exr:ssla-converse {level=2}
$L \neq 0$, $\mathbb{C}$ üzerinde, her modülün her alt modülünün bir tümleyeni olan, sonlu boyutlu herhangi bir Lie cebiri olsun. $L$'nin yarı basit olduğunu gösterin.
:::

::: exercise exr:ssla-compute-sl3 {level=2 compute=true}
`Gram`, `Dual` ve `Casimir` Go fonksiyonlarını kullanarak $\mathfrak{sl}_3$'ün Casimir elemanını $\mathbb{C}^3$'ün iz formuyla hesaplayın. $\mathbb{C}^3$ üzerindeki $8/3$ skalerini ve adjoint modül üzerindeki $6$ skalerini kontrol edin.
:::

::: exercise exr:ssla-lean {level=2 lean=true}
Mükemmel bir cisim üzerinde sonlu boyutlu bir uzayın bir operatörünün, birbiriyle değişmeli olan yarı basit bir operatör ile nilpotent bir operatörün toplamı olduğunu Lean'de ispatlayın. `Module.End.exists_isNilpotent_isSemisimple` teoremini kullanın.

```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  sorry
```
:::

::: exercise exr:ssla-weyl {level=3}
@thm:ssla-weyl teoremini @prop:ssla-whitehead önermesinden ispatlayın. Bir $W \subseteq V$ alt modülü için $V$'nin $W$ üzerine herhangi bir $\pi$ doğrusal izdüşümünü alın. $\operatorname{Hom}(V, W)$'deki $x\pi$ dönüşümlerini inceleyin.
:::

::: exercise exr:ssla-preserve-jordan {level=3}
@thm:ssla-preserve-jordan teoremini @prop:ssla-parts-in-l önermesini kullanmadan ispatlayın. $\varphi(x) = s + n$, $\varphi(x)$ operatörünün ayrışımı olsun. $s - \varphi(x_s)$'nin $\varphi(L)$ ile değişmeli olduğunu gösterin ve onu indirgenemez alt modüller üzerinde inceleyin.
:::

::: exercise exr:ssla-whitehead {level=3}
@prop:ssla-whitehead önermesini @lem:ssla-codim-one lemmasını kullanmadan ispatlayın.

1. $V$ sadık ve indirgenemez olsun ve $c_V = \lambda$ olsun. $v = \lambda^{-1}\sum_i x_i\delta(y_i)$ için $\delta(x) = xv$ olduğunu gösterin.
2. Önermeyi her indirgenemez $V$ için, sonra $\dim V$ üzerinden tümevarımla her $V$ için ispatlayın.
:::

::: exercise exr:ssla-so4 {level=3}
$A = B = \mathfrak{sl}_2(\mathbb{C})$ olmak üzere $L = A \times B$ olsun. @prop:lalg-so4 gereğince bu, $\mathfrak{so}_4(\mathbb{C})$'dir. $(a, b)$, $V(m) \otimes V(n)$ üzerinde $a \otimes 1 + 1 \otimes b$ ile etki etsin. Bu modüllerin indirgenemez olduğunu, hiçbir ikisinin izomorf olmadığını ve her indirgenemez $L$-modülünün bunlardan birine izomorf olduğunu gösterin.
:::

::: exercise exr:ssla-casimir-waerden {level=4 source=casimirwaerden1935}
Bu, $\mathfrak{sl}_2(\mathbb{C})$ için, ilk cebirsel ispatın fikridir. Kısım 5.5'i, @prop:sltw-complete-reducibility önermesini ve @exr:sltw-second-proof alıştırmasını kullanmayın. Madde 2, Kısım 2.7'nin ana adımını yineler, madde 1 ve 3 yenidir. $c = ef + \tfrac12h^2 + fe$ olsun ve $W \subseteq V$, $W \cong V(m)$ ve $V/W \cong V(n)$ olan modüller olsun.

1. $m \neq n$ olsun. $W$'nin bir tümleyeni olduğunu gösterin.
2. $m = n$ olsun. $ev = 0$ olan her $v \in V$ için $ef^{m+1}v = (m + 1)f^m(h - m)v$ olduğunu gösterin. $h$'nin, kendisinin $m$ için genelleştirilmiş özuzayı üzerinde köşegen olduğunu ve $W$'nin bir tümleyeni olduğunu çıkarın.
3. $\mathfrak{sl}_2(\mathbb{C})$'nin bütün modülleri için tam indirgenebilirliği ispatlayın.
:::

::: exercise exr:ssla-weyl-su2 {level=4 source=weyl1925}
$V$, $\mathfrak{sl}_2(\mathbb{C})$'nin bir modülü olsun. [@hall2015] kaynağından iki olguyu kullanın. $G = \operatorname{SU}(2)$'nin $V$ üzerinde, $x \in \mathfrak{su}_2$ için $\Phi(\exp x) = \exp(x_V)$ olan sürekli bir $\Phi$ temsili vardır. $G$ üzerindeki sürekli fonksiyonlar üzerinde, $F \ge 0$ için $\int F\,dg \ge 0$, $\int 1\,dg = 1$ ve $u \in G$ için $\int F(ug)\,dg = \int F(g)\,dg$ olan doğrusal bir integral vardır.

1. $V$'nin, $\langle \Phi(g)v, \Phi(g)w \rangle = \langle v, w \rangle$ eşitliğini bütün $g \in G$ için sağlayan bir Hermitsel iç çarpımı olduğunu gösterin.
2. Her $x \in \mathfrak{su}_2$'nin çarpık Hermitsel bir operatörle etki ettiğini gösterin. $\mathfrak{sl}_2(\mathbb{C})$ için Weyl teoremini çıkarın.
3. $h$'nin $V$ üzerinde köşegenleştirilebilir olduğunu ve özdeğerlerinin tam sayı olduğunu çıkarın.
:::

---
title: "Alıştırmalar"
source: content/F13-proof-theory/12-beyond-predicativity/exercises.md
source_hash: "91dfd65c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:impd-three-five {level=1}
$I$, 0'ı ve her $n$ elemanıyla birlikte $n + 3$ ile $n + 5$'i de içeren en küçük doğal sayı kümesi olsun. Operatörünü yazın. Hangi sayılar $I$'da değildir? 15'in aşaması nedir?
:::

::: exercise exr:impd-positive {level=1}
Formülleri değilleme normal biçimine getirin. Hangileri pozitiftir? Hangileri monoton bir operatör verir?

1. $\neg \exists y \, ( y < x \wedge \neg P(y) )$
2. $P(x) \rightarrow x = 0$
3. $x = 1 \vee ( P(x) \wedge \neg P(x) )$
:::

::: exercise exr:impd-small-values {level=1}
$\psi(\varepsilon_0)$, $\psi(\Omega \cdot 3)$, $\psi(\Omega^2 + 1)$ ve $\psi(\Omega^2 + \Omega)$'yı bulun.
:::

::: exercise exr:impd-first-theory {level=1}
Şu ordinalleri sıralayın: $\psi(\Omega^{\omega})$, $\psi(\varepsilon_{\Omega + 1})$, $\omega^{\omega^2}$, $\psi(\Omega^{\Omega} \cdot 2)$, $\varphi_2(0)$. Her biri için, @sec:impd-table kısmındaki tabloda ordinali daha büyük olan ilk satırı bulun.
:::

::: exercise exr:impd-intersection {level=2}
$\Phi$, $S$ üzerinde bir tümevarımsal tanım ve $I$ bütün kapalı kümelerin kesişimi olsun. $I$'nın kapalı olduğunu ve $\Phi(I) = I$ olduğunu ordinal kullanmadan gösterin.
:::

::: exercise exr:impd-no-fixed-point {level=2}
Doğal sayı kümeleri üzerinde, monoton olmayan ve sabit noktası olmayan bir operatör ve onun için bir formül verin. Onun için @eq:impd-stages içindeki $I^{\alpha}$ ve $I^{< \alpha}$ kümeleri nelerdir?
:::

::: exercise exr:impd-countable {level=2}
$\Phi$, doğal sayılar üzerinde bir tümevarımsal tanım olsun. $I^{\alpha} = I^{< \alpha}$ olan sayılabilir bir $\alpha$ ordinali olduğunu gösterin.
:::

::: exercise exr:impd-accessible {level=2}
$\sqsubset$, $S$ üzerinde bir bağıntı olsun.

1. $x$'in, ancak ve ancak bütün $n$ için $x_{n + 1} \sqsubset x_n$ olan hiçbir sonsuz $x = x_0, x_1, x_2, \dots$ dizisi yoksa erişilebilir kısımda olduğunu gösterin.
2. Şimdi $\sqsubset$ doğrusal bir sıralama olsun. Erişilebilir kısmın iyi sıralı olduğunu ve $x$ ile birlikte bütün $y \sqsubset x$'leri içerdiğini gösterin. $x$'in aşaması nedir?
:::

::: exercise exr:impd-epsilon-values {level=2}
Her $\eta \le \psi(\alpha)$ epsilon sayısının, $\beta \le \alpha$ olmak üzere bir $\psi(\beta)$ değeri olduğunu gösterin. $\psi$'nin değerleri hangi ordinallerdir?
:::

::: exercise exr:impd-psi-omega-plus {level=2}
$\kappa = \varphi_2(0)$ olsun. Bütün $\alpha \le \varphi_2(1)$ için $\psi(\Omega + \alpha) = \varepsilon_{\kappa + \alpha}$ olduğunu gösterin.
:::

::: exercise exr:impd-without-condition {level=2}
@def:impd-psi içindeki kural 3'te, $\xi$'nin kümede olması koşulunu kaldırın. Demek ki bütün $\xi < \alpha$ için $\psi'(\xi)$, $C'(\alpha)$'dadır. $\psi'(\Omega) > \Omega$ olduğunu gösterin. @sec:impd-collapsing kısmındaki hangi argüman geçersiz olur?
:::

::: exercise exr:impd-psi-multiples {level=3}
Bütün $\alpha \le \varphi_3(0)$ için $\psi(\Omega \cdot (1 + \alpha)) = \varphi_2(\alpha)$ olduğunu gösterin. Daha büyük $\alpha < \Omega$ için ne olur?
:::

::: exercise exr:impd-sums-alone {level=3}
@def:impd-psi tanımını değiştirin: Kümeye $0$, $1$ ve $\Omega$'yı koyun ve yalnızca toplamları alın, $\omega$'nın kuvvetlerini almayın. Yeni fonksiyona $\chi$ deyin. $\alpha < \varepsilon_0$ için $\chi(\alpha) = \omega^{1 + \alpha}$ olduğunu ve $\chi(\Omega) = \varepsilon_0$ olduğunu gösterin. $\chi(\Omega + 1)$ nedir?
:::

::: exercise exr:impd-open-game {level=3}
Ayşe ve Eren sırayla hamle yapar ve her konumda en az bir hamle vardır. Verilen bir $G$ kümesinin bir konumuna ulaşılır ulaşılmaz Ayşe kazanır. Bu hiç olmazsa Eren kazanır. Ayşe'nin kazanmayı garantileyebildiği konumların kümesini bir operatörle tanımlayın. Her konumdan, iki oyuncudan birinin bir kazanma stratejisi olduğunu gösterin.
:::

::: exercise exr:impd-consistency {level=3}
$\mathsf{ID}_1$'in $\mathrm{Con}_{\mathsf{PA}}$'yı ispatladığını gösterin. @thm:impd-lower, @lem:onot-ti-descent ve @thm:gent-consistency kullanın. $\mathsf{ID}_1$ içinde neyin biçimselleştirilmesi gerekir?
:::

::: exercise exr:impd-gammas {level=3}
$\Gamma_{\alpha}$, $\varphi_{\eta}(0) = \eta$ olan bütün $\eta$'ların listesinde $\alpha$ numaralı ordinal olsun ve $\kappa$, $\Gamma_{\kappa} = \kappa$ olan en küçük ordinal olsun.

1. $\alpha \mapsto \Gamma_{\alpha}$ neden normal bir fonksiyondur? $\alpha < \kappa$ için $\alpha < \Gamma_{\alpha}$ olduğunu gösterin.
2. $1 \le \beta < \Omega$ olsun. $\Omega^{\Omega} \cdot \beta$'nın, ancak ve ancak $\beta < \zeta$ ise $D_{\zeta}$'da olduğunu gösterin.
3. Bütün $\alpha \le \kappa$ için $\psi(\Omega^{\Omega} \cdot (1 + \alpha)) = \Gamma_{\alpha}$ olduğunu gösterin. *İpucu.* $\gamma = \Omega$ ile @lem:impd-step lemmasını kullanın.
4. $\nu < \Omega^{\Omega + 1}$, $D_{\kappa}$'da olsun. $\psi(\nu) < \kappa$ olduğunu gösterin. $\psi(\Omega^{\Omega + 1}) = \kappa$ olduğu sonucunu çıkarın.
5. $\psi(\Omega^{\Omega + 1} \cdot 2)$ nedir?
:::

::: exercise exr:impd-list {level=2 compute=true}
Boyutu 3 olan ve $\Omega$'dan büyük olan bütün gösterimleri, sıralarıyla, elle yazın. Listeyi `collapse` paketinin `All` fonksiyonuyla kontrol edin. Sonra program, 7'ye kadar her boyut için, en büyük gösterimi ve $\Omega$'nın altındaki en büyük gösterimi bulsun. Ne görüyorsunuz ve bu neden böyledir? $\Gamma_0$'ın boyutu nedir?
:::

::: exercise exr:impd-lean-least {level=2 lean=true}
Monoton bir operatörün bütün kapalı kümelerinin kesişiminin bir sabit nokta olduğunu ve @eq:impd-id-least içindeki tümevarım ilkesini sağladığını Lean'de gösterin.

```lean
example (Φ : Set ℕ → Set ℕ) (hΦ : Monotone Φ) :
    let I : Set ℕ := {n | ∀ X, Φ X ⊆ X → n ∈ X}
    Φ I = I ∧ ∀ F : Set ℕ, Φ F ⊆ F → I ⊆ F := by
  sorry
```
:::

---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/exercises.md
source_hash: "ce4b0f23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:indr-c3-trivial {level=1}
$\operatorname{Ind}_{C_3}^{S_3}1$'i sınıf formülüyle hesaplayın, ayrıştırın ve @fig:indr-reciprocity ile karşılaştırın.
:::

::: exercise exr:indr-regular {level=1}
$\operatorname{Ind}_1^G 1$'in düzenli karakter olduğunu gösterin ve her $\chi \in \operatorname{Irr}(G)$'nin onda $\chi(1)$ kez geçtiğini göstermek için karşılıklılığı kullanın.
:::

::: exercise exr:indr-s4-d4 {level=1}
$r = (1\ 2\ 3\ 4)$ ve $s = (1\ 3)$ olmak üzere $D_4 = \langle r, s \rangle \le S_4$ olsun. $D_4$'ün, $1$, $r^2$, $\{r, r^3\}$, $\{(1\ 3), (2\ 4)\}$, $\{(1\ 2)(3\ 4), (1\ 4)(2\ 3)\}$ sınıfları üzerinde, $1$'den başka, $\lambda_1 = 1, 1, 1, -1, -1$, $\lambda_2 = 1, 1, -1, 1, -1$, $\lambda_3 = 1, 1, -1, -1, 1$ ve $\rho = 2, -2, 0, 0, 0$ karakterleri vardır. $S_4$'ün beş indirgenemez karakterini $D_4$'e kısıtlayın ve $D_4$'ün beş karakterinden indüklenmiş karakterleri bulun.
:::

::: exercise exr:indr-gl2-lines {level=1}
$q = 2$ olsun. $\mathrm{GL}_2(\mathbb{F}_2)$'nin $\mathbb{F}_2^2$'nin $3$ doğrusu üzerinde sadık olarak etki ettiğini, dolayısıyla $S_3$ olduğunu ve $\pi - 1$'in düzlemin karakteri olduğunu gösterin.
:::

::: exercise exr:indr-transitivity-modules {level=2}
$K \le H \le G$ olsun ve $W$ bir $\mathbb{C}[K]$-modülü olsun. $\mathbb{C}[G]$-modüllerinin bir $\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$ izomorfizmasını kurun.
:::

::: exercise exr:indr-push-pull-modules {level=2}
$W$, $H$'nin, $V$ ise $G$'nin bir temsili olsun. $g \otimes (w \otimes v) \mapsto (g \otimes w) \otimes gv$'nin bir $\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$ izomorfizması verdiğini gösterin.
:::

::: exercise exr:indr-rank-reciprocity {level=2}
$G$, $X$ ve $Y$ üzerinde geçişli olarak etki etsin, permütasyon karakterleri $\pi_X$ ve $\pi_Y$ olsun ve $H$, $X$'in bir noktasının stabilizeri olsun. $\langle \pi_X, \pi_Y \rangle$'nin, $G$'nin $X \times Y$ üzerindeki yörüngelerinin sayısı ve aynı zamanda $H$'nin $Y$ üzerindeki yörüngelerinin sayısı olduğunu gösterin. Bunu $S_4$'ün noktalar ve ayrıtlar üzerindeki etkileri için hesaplayın.
:::

::: exercise exr:indr-dihedral {level=2}
$n$ çift sayı olsun. $D_n$'nin dört doğrusal karakterini bulun ve $k = 1, \dots, n/2 - 1$ için $\operatorname{Ind}\lambda_k$'lerin birbirinden farklı ve indirgenemez olduğunu gösterin. Bunların $D_n$'nin bütün indirgenemez karakterleri olduğunu gösterin.
:::

::: exercise exr:indr-affine-p {level=2}
$p$ bir asal, $F$ de $\mathbb{Z}/p$'nin $a \ne 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu olsun. Sınıflarını bulun ve indirgenemez karakterlerinin, $p - 1$ doğrusal karakter ile ötelemelerden indüklenmiş, derecesi $p - 1$ olan bir karakter olduğunu gösterin.
:::

::: exercise exr:indr-q8 {level=2}
$Q_8$'in karakter tablosunu kurun. $Q_8/\{\pm 1\}$'den dört doğrusal karakter bulun ve $\langle i \rangle$'nin sadık bir doğrusal karakterini indükleyin.
:::

::: exercise exr:indr-compute {level=2 compute=true}
$S_5$'i, $\{1, \dots, 5\}$'in ve $10$ tane $\{i, j\}$ çifti üzerindeki etkisinin permütasyonları olarak kurun. Permütasyon karakterini ve rankı bulmak için `induce.PermRank` kullanın. Karakteri $1$'e, noktaların $\chi_4 = \pi - 1$ karakterine ve bir indirgenemez $\chi_5$ karakterine daha ayrıştırın ve $\chi_5$'in normunun $1$ olduğunu kontrol edin. Aynısını, mertebesi $5$ olan $6$ alt grubu üzerinde eşleme ile etki eden $A_5$ için yapın ve rankın $2$ olduğunu kontrol edin.
:::

::: exercise exr:indr-lean-char-tensor {level=2 lean=true}
Mathlib, $\rho$ ve $\sigma$ temsillerinin tensör çarpımını `ρ.tprod σ` diye yazar. Karakterinin, @prop:indr-push-pull önermesinin kullandığı gibi, karakterlerin çarpımı olduğunu `Representation.char_tensor` ile gösterin.

```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  sorry
```
:::

::: lean exr:indr-lean-char-tensor
:::

::: exercise exr:indr-doubly-transitive-commutant {level=3}
$G$, $X$ üzerinde $r$ rankıyla geçişli olarak etki etsin. $\mathbb{C}X$ üzerinde $G$ ile değişmeli olan $T$ matrislerinin, $T_{gx, gy} = T_{x, y}$ olan matrisler olduğunu ve boyutu $r$ olan bir uzay oluşturduklarını gösterin. @prop:indr-rank önermesini @prop:chor-hom-dim önermesinden çıkarın.
:::

::: exercise exr:indr-artin-span {level=3}
$A$ devirli ve $\lambda$ doğrusal olmak üzere $\operatorname{Ind}_A^G\lambda$ karakterlerinin $G$'nin sınıf fonksiyonlarını $\mathbb{C}$ üzerinde gerdiğini, Artin teoremini kullanmadan gösterin. Bunların hepsine ortogonal olan bir sınıf fonksiyonunda karşılıklılığı kullanın.
:::

::: exercise exr:indr-function-character {level=3}
@prop:indr-function-model önermesindeki $F$ fonksiyon modelinin karakterini doğrudan hesaplayın. Desteği $Hg_i^{-1}$ içinde olan fonksiyonların $F_i$ alt uzaylarını kullanın ve $g$, $F_i$'yi kendisine götürdüğünde $g$'nin $F_i$ üzerindeki izini bulun.
:::

::: exercise exr:indr-normal-restriction {level=3}
$H$, $G$'de normal ve $\psi \in \operatorname{Irr}(H)$ olsun. $g \in G$ için $\psi^g(h) = \psi(g^{-1}hg)$ koyun. Toplam yan küme temsilcileri üzerinden olmak üzere $\operatorname{Res}\operatorname{Ind}\psi = \sum_i \psi^{g_i}$ olduğunu ve $\operatorname{Ind}\psi$'nin ancak ve ancak her $g \notin H$ için $\psi^g \ne \psi$ ise indirgenemez olduğunu gösterin. Bunu $D_n$ ve $F_{20}$ ile kontrol edin.
:::

::: exercise exr:indr-brauer-reduction {level=4 source=brauer1947}
$V$, $E$ elemanter ve $\varphi \in R(E)$ olmak üzere $\operatorname{Ind}_E^G\varphi$ sanal karakterlerinin tam sayı katsayılı bileşimlerinin kümesi olsun.

1. $V$'nin $R(G)$ halkasının bir ideali olduğunu gösterin.
2. $|G| \cdot 1 \in V$ olduğunu gösterin.
3. $|G|$'yi bölen her $p$ asalı için, $p$ ile aralarında asal olan ve $m_p \cdot 1 \in V$ olan bir $m_p$ tam sayısı bulunduğunu varsayın. $V = R(G)$ olduğunu gösterin.
4. Elemanter bir grubun her indirgenemez karakteri, bir alt grubun doğrusal bir karakterinden indüklenmiştir [@serre1977, Kısım 8.5]. @thm:indr-brauer teoremini 3\. maddeden çıkarın.
:::

::: exercise exr:indr-frobenius-1898 {level=4 source=frobenius1898}
Frobenius $\operatorname{Ind}\psi$'yi @def:indr-induced-character tanımındaki formülle, modül kullanmadan tanımladı.

1. $\psi$ bir karakter iken $\operatorname{Ind}\psi$'nin bir karakter olduğunu karşılıklılıktan gösterin.
2. $\chi \in \operatorname{Irr}(G)$ için, ancak ve ancak $\chi$, $H$'nin dışında $0$ ise $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = [G : H]$ olduğunu gösterin.
3. $A_4 \le S_4$ için böyle bir $\chi$ bulun.
:::

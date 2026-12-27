---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/06-mackey-theory/exercises.md
source_hash: "f2afde1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mck-s3-double-cosets {level=1}
$S_3$'te $H = K = \{1, (1\ 2)\}$ olsun. $HgK$ çift yan kümelerini listeleyin ve büyüklüklerini @prop:mck-double-coset-size ile kontrol edin.
:::

::: exercise exr:mck-a4-inertia {level=1}
$\mu$, $V_4 \le A_4$'ün $1$'den farklı bir doğrusal karakteri olsun. $I_{A_4}(\mu)$'yü bulun ve $\operatorname{Ind}_{V_4}^{A_4}\mu$'nün indirgenemez olduğu ve derecesinin $3$ olduğu sonucunu çıkarın.
:::

::: exercise exr:mck-gl2-order {level=1}
$3$ elemanlı cisim üzerindeki $\mathrm{GL}_2$'nin mertebesinin $48$ olduğunu gösterin. $|B|$'yi, doğruların sayısını ve her dereceden indirgenemez karakterlerin sayısını bulun.
:::

::: exercise exr:mck-s4-s3 {level=1}
$S_3 \le S_4$, $4$ noktasını sabit bıraksın. $S_3 \backslash S_4 / S_3$ çift yan kümelerini bulun ve $\operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1$'i @thm:mck-formula ile hesaplayın. $\{1, 2, 3, 4\}$ üzerindeki etkiyle karşılaştırın.
:::

::: exercise exr:mck-size-fibers {level=2}
@prop:mck-double-coset-size önermesini başka bir yolla ispatlayın. $H \times K \to HgK$, $(h, k) \mapsto hgk$ dönüşümünün her lifinin $|H \cap gKg^{-1}|$ elemanı olduğunu gösterin.
:::

::: exercise exr:mck-normal-norm {level=2}
@prop:mck-normal-criterion önermesini @thm:mck-criterion olmadan ispatlayın. Karşılıklılığı ve $\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{sH}{}^s\psi$ eşitliğini kullanarak indirgenemez $\psi$ için $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = [I_G(\psi) : H]$ olduğunu gösterin.
:::

::: exercise exr:mck-rank-pairs {level=2}
$G$'nin $G/H$ üzerindeki rankının $|H \backslash G / H|$ olduğunu gösterin. Bunu, $n \ge 4$ için $S_n$'nin $\{1, \dots, n\}$'nin $2$ elemanlı alt kümeleri üzerindeki rankını bulmak için kullanın.
:::

::: exercise exr:mck-affine-seven {level=2}
$\operatorname{Aff}(\mathbb{Z}/7)$'nin karakter tablosunu yazın. $7$ sınıfını büyüklükleriyle verin ve satırların ortogonalliğini kontrol edin.
:::

::: exercise exr:mck-steinberg-norm {level=2}
$\langle \mathrm{St}, \mathrm{St} \rangle = 1$ olduğunu, @prop:mck-steinberg önermesindeki değerlerden ve Kısım 6.6'daki sınıf büyüklüklerinden doğrudan gösterin.
:::

::: exercise exr:mck-index-two-induction {level=2}
$N$'nin $G$'deki indeksi $2$, $\varepsilon$ @cor:mck-index-two sonucundaki gibi ve $\psi \in \operatorname{Irr}(N)$, bütün $s$ için ${}^s\psi = \psi$ olacak biçimde olsun. $\chi \ne \chi\varepsilon$ ve $\operatorname{Res}_N\chi = \psi$ olmak üzere $\operatorname{Ind}_N^G\psi = \chi + \chi\varepsilon$ olduğunu gösterin.
:::

::: exercise exr:mck-compute {level=2 compute=true}
`mackey.Principal` fonksiyonunu $q = 3, 5, 7$ için çalıştırın. Dereceleri yazdırın ve karelerinin toplamlarının $48$, $480$ ve $2016$ olduğunu kontrol edin. Kuspidal karakterlerin sayısını @thm:mck-gl2-degrees ile karşılaştırarak kontrol edin.
:::

::: exercise exr:mck-lean-double-coset {level=2 lean=true}
Mathlib $HaK$ çift yan kümesini `DoubleCoset.doubleCoset a H K` diye yazar. $a$'nın kendi çift yan kümesinde olduğunu gösterin.

```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  sorry
```
:::

::: lean exr:mck-lean-double-coset
:::

::: exercise exr:mck-intertwining-direct {level=3}
@cor:mck-intertwining sonucunu, $G$ üzerinden, sonra da $KsH$ çift yan kümeleri üzerinden toplayarak doğrudan @def:indr-induced-character tanımından ispatlayın. Sonra ondan @thm:mck-formula teoremini karşılıklılıkla çıkarın.
:::

::: exercise exr:mck-clifford-module {level=3}
$V$, $G$'nin indirgenemez bir temsili, $N$ normal ve $W \subseteq V$ indirgenemez bir $N$-alt uzayı olsun. $gW$'nin $N$ altında kararlı ve ${}^gW$'ye izomorf olduğunu, $V = \sum_g gW$ olduğunu ve $G$'nin $\operatorname{Res}_N V$'nin izotipik parçalarını geçişli olarak permüte ettiğini gösterin.
:::

::: exercise exr:mck-little-group-count {level=3}
@thm:mck-little-group teoreminin 2\. ve 3\. maddelerini Clifford teoremi olmadan ispatlayın. $\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle$'yü karşılıklılık ve @thm:mck-formula ile hesaplayın, sonra ispattan sonraki derece sayımını kullanın.
:::

::: exercise exr:mck-borel {level=3}
$\mathrm{GL}_2(F)$'deki $B = U \rtimes T$'nin indirgenemez karakterlerini @thm:mck-little-group ile bulun. Bundan, $\mathrm{GL}_2(F)$'nin her kuspidal karakterinin $B$'ye kısıtlamasının indirgenemez olduğunu çıkarın.
:::

::: exercise exr:mck-cuspidal-values {level=4 source=fultonharris1991}
$\varphi$, $E^{\times}$'ın $\varphi^q \ne \varphi$ olan bir doğrusal karakteri olsun. $\chi_{\varphi}$; $aI$'da $(q - 1)\varphi(a)$, $J(a)$'da $-\varphi(a)$, parçalanmış sınıflarda $0$ ve eliptik $\zeta$'da $-(\varphi(\zeta) + \varphi(\zeta^q))$ olsun. $\langle \chi_{\varphi}, \chi_{\varphi} \rangle = 1$ olduğunu, $\chi_{\varphi}$'nin @thm:mck-gl2-degrees teoreminin 1-3 listesindeki karakterlere ortogonal olduğunu ve $\varphi' \notin \{\varphi, \varphi^q\}$ için $\chi_{\varphi} \perp \chi_{\varphi'}$ olduğunu gösterin.
:::

::: exercise exr:mck-tensor {level=4 source=curtisreiner1962}
Mackey'nin tensör çarpımı teoremini ispatlayın: $\operatorname{Ind}_H^G\psi \cdot \operatorname{Ind}_K^G\varphi = \sum_{s \in S}\operatorname{Ind}_{K_s}^G(\operatorname{Res}_{K_s}{}^s\psi \cdot \operatorname{Res}_{K_s}\varphi)$. Onu $\psi = \varphi = 1$'e uygulayın ve $G/H \times G/K$ üzerindeki etkiyle yorumlayın.
:::

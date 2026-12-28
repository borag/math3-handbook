---
title: Alıştırmalar
source: content/D14-computational-complexity/04-polynomial-hierarchy/exercises.md
source_hash: "6663636a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:phie-three-problems {level=1}
Her problemi, polinom uzunluktaki kelimeler üzerindeki niceleyicileriyle ve $\mathrm{P}$ içinde bir matrisle yazın ve düzeyini verin. (a) $G$ çizgesinin bütün köşelerden geçen bir döngüsü vardır. (b) Disjonktif normal biçimdeki $\varphi$ formülü bütün atamalar için doğrudur. (c) $\varphi$'den daha az sembollü hiçbir formül, bütün atamalar için $\varphi$ ile aynı değeri almaz.
:::

::: exercise exr:phie-sigma-one {level=1}
$\Sigma_1^p = \mathrm{NP}$ olduğunu ispatlayın. @def:npc-verifier tanımındaki bir doğrulayıcı, uzunluğu $p(|x|)$'e kadar olan her sertifikaya izin verir, ama @def:phie-hierarchy tanımı uzunluğun tam olarak $q(|x|)$ olmasını ister.
:::

::: exercise exr:phie-ph-pspace {level=1}
Her $k$ için $\Sigma_k^p \subseteq \mathrm{PSPACE}$ olduğunu, nicelenen kelimelerin bütün değerlerini deneyen bir makineyle gösterin. Bu makine ne kadar alan kullanır?
:::

::: exercise exr:phie-p-p {level=1}
$\mathrm{P}^{\mathrm{P}} = \mathrm{P}$ ve $\mathrm{NP}^{\mathrm{P}} = \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:phie-p-np {level=2}
$\mathrm{P} = \mathrm{NP}$ ise $\mathrm{PH} = \mathrm{P}$ olduğunu gösterin.
:::

::: exercise exr:phie-ph-pspace-collapse {level=2}
$\mathrm{PH} = \mathrm{PSPACE}$ ise en az bir $k$ için $\mathrm{PH} = \Sigma_k^p$ olduğunu gösterin.
:::

::: exercise exr:phie-critical {level=2}
Konjonktif normal biçimdeki bir formül sağlanamazsa ve herhangi bir tümcesi çıkarıldığında sağlanabilir hâle geliyorsa, bu formüle *minimal sağlanamaz* denir. Bu formüllerin kodlarının kümesinin $\mathrm{DP}$ içinde olduğunu gösterin.
:::

::: exercise exr:phie-last-assignment {level=2}
Değişkenleri $x_1, \dots, x_n$ olan sağlanabilir bir $\varphi$ formülü için $\mathrm{last}(\varphi)$, formülü sağlayan atamalar arasında ikili sayı olarak en büyük olan $a_1 \cdots a_n$ ataması olsun. (a) $\mathrm{NP}$ içinde bir kâhini olan deterministik bir makinenin $\mathrm{last}(\varphi)$'yi polinom zamanda hesapladığını gösterin. (b) $\mathrm{LASTBIT}$, $\varphi$ sağlanabilir ve $\mathrm{last}(\varphi)$ içinde $a_i = 1$ olacak şekildeki $\langle \varphi, i \rangle$ ikililerinin kümesi olsun. $\mathrm{LASTBIT}$ kümesinin $\leq_p$ altında $\mathrm{P}^{\mathrm{NP}}$ için tam olduğunu gösterin.
:::

::: exercise exr:phie-np-cap-conp {level=2}
$\mathrm{NP}^{\mathrm{NP} \cap \mathrm{coNP}} = \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:phie-oracle-in-p {level=2}
$A \in \mathrm{P}$ olsun. Her $k$ için $\Sigma_k^{p, A} = \Sigma_k^p$ olduğunu ve $\mathrm{NP}^{\mathrm{NP}^A} = \Sigma_2^p$ olduğunu gösterin.
:::

::: exercise exr:phie-alternating-path {level=2}
Bir $G$ çizgesinin ayrıtları yönlüdür ve köşeleri iki türdür: varlıksal ve evrensel. $R$; $t$'yi içeren, $R$ içinde bir ardılı olan her varlıksal köşeyi içeren ve ardılları olan, ardıllarının hepsi de $R$ içinde bulunan her evrensel köşeyi içeren en küçük köşe kümesi olsun. $s \in R$ koşulunu sağlayan $\langle G, s, t \rangle$ üçlülerinin kümesinin $\mathrm{AL}$ içinde olduğunu gösterin ve polinom zamanda çalışan doğrudan bir algoritma verin.
:::

::: exercise exr:phie-turing-complete {level=2}
$A \in \mathrm{NP}$ ve $\mathrm{SAT} \leq_T^p A$ olsun. $\mathrm{NP}^A = \Sigma_2^p$ olduğunu gösterin.
:::

::: exercise exr:phie-all-words {level=2}
Deterministik bir kâhinli makine $M$, her $X$ kâhiniyle, $1^n$ girdisi üzerinde, $X$'in $n$ uzunluğunda bir kelime içerip içermediğine doğru karar veriyor. $X = \emptyset$ olduğunda $M$'nin $n$ uzunluğundaki $2^n$ kelimenin hepsini sorduğunu gösterin. Nondeterministik bir makinenin her yolda kaç soruya ihtiyacı vardır?
:::

::: exercise exr:phie-simulation {level=3}
(a) Her $k \geq 1$ için $\Sigma_k^{p, \mathrm{TQBF}} = \mathrm{PSPACE}$ olduğunu gösterin. (b) Buradan, $\Sigma_2^p \neq \Sigma_1^p$ önermesinin bir ispatının görelileşemeyeceği sonucunu çıkarın. Yalnızca simülasyon ve köşegenleştirme kullanan ispatlar görelileşir.
:::

::: exercise exr:phie-root-two {level=3}
$c \geq 1$ ve $\varepsilon > 0$ rasyonel olsun ve $c (c + \varepsilon) < 2$ sağlansın. Hiçbir makinenin $\mathrm{SAT}$ kümesine $O(m^c)$ zamanda ve $O(m^{\varepsilon})$ alanda karar vermediğini gösterin. Bu, küçük $\varepsilon$ için hangi $c$ üslerine izin verir?
:::

::: exercise exr:phie-sparse {level=4 source=mahaney1982}
$S \in \mathrm{NP}$ seyrek olsun ve $\mathrm{SAT} \leq_T^p S$ sağlansın. $\mathrm{PH} = \Delta_2^p$ olduğunu gösterin. İpucu: bir makine, $S$'nin verilen bir uzunluğa kadar olan kelimelerinin sayısını, $\mathrm{NP}$ içinde bir kâhinle ikili arama yaparak bulur.
:::

::: exercise exr:phie-compute {level=2 compute=true}
`examples/D14/hierarchy` paketindeki `Search`, `Doubling` ve `Graph.Alpha` fonksiyonlarını, $n = 16$, $32$ ve $64$ köşeli, her ayrıtın $1/2$ olasılıkla bulunduğu $100$ rastgele çizge üzerinde kullanın. $\alpha(G)$ değerlerinin toplamlarını ve her iki aramanın soru sayılarının toplamlarını verin. $n$ büyüdükçe hangi arama daha az soru sorar?
:::

::: exercise exr:phie-lean {level=2 lean=true}
Soyut bir hiyerarşide, kümelerden oluşan $\sigma_k$ ve $\pi_k$ sınıfları vardır; $\pi_k$, $\sigma_k$ içindeki kümelerin tümleyenlerinin sınıfıdır. Sınıflar üzerindeki bir $E$ operatörü monotondur ve varlıksal niceleyicinin rolünü oynar: $\sigma_{k+1} = E(\pi_k)$ ve $E(\sigma_k) \subseteq \sigma_k$. $\sigma_k \subseteq \pi_k$ ise bütün $j \geq k$ için $\sigma_j \subseteq \sigma_k$ olduğunu Lean'de ispatlayın.

```lean
import Mathlib.Order.Monotone.Basic
import Mathlib.Order.BooleanAlgebra.Set

theorem collapse {β : Type*} (E : Set (Set β) → Set (Set β)) (hE : Monotone E)
    (σ π : ℕ → Set (Set β)) (hπ : ∀ k, π k = {A | Aᶜ ∈ σ k})
    (hσ : ∀ k, σ (k + 1) = E (π k)) (hmerge : ∀ k, E (σ k) ⊆ σ k)
    (k : ℕ) (h : σ k ⊆ π k) : ∀ j, k ≤ j → σ j ⊆ σ k := by
  sorry
```
:::

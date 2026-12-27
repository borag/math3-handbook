---
title: "Kuazi izomorfizmalar"
source: content/A10-homological-algebra/01-chain-complexes/05-chcx-quasi-isomorphisms.md
source_hash: "d3da5d0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:chcx-quasi-isomorphism (Kuazi izomorfizma)
$\mathcal{A}$ bir Abel kategorisi olsun. Komplekslerin bir $f\colon A \to B$ morfizmasına, her $i$ için $H^i(f)$ bir izomorfizma ise **kuazi izomorfizma** (quasi-isomorphism) denir.
:::

::: lean def:chcx-quasi-isomorphism
:::

Demek ki $C$, ancak ve ancak $0 \to C$ bir kuazi izomorfizma ise asikliktir. Bileşkesi alınabilen iki morfizma ve bunların bileşkesi *üçte iki* özelliğini taşır: bunlardan ikisi kuazi izomorfizma ise üçüncüsü de öyledir. $H^i$, $\mathsf{K}(\mathcal{A})$ üzerinde bir funktör olduğundan bir homotopi denkliği bir kuazi izomorfizmadır. Karşıtı yanlıştır.

::: example ex:chcx-no-inverse (Tersi olmayan bir kuazi izomorfizma)
$P$, $-1$ ve $0$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ olsun ve $f\colon P \to \mathbb{Z}/2$, $0$ derecesindeki bölüm dönüşümü olsun. O zaman $H^{-1}(P) = 0$ ve $H^0(P) = \mathbb{Z}/2$'dir, dolayısıyla $f$ bir kuazi izomorfizmadır. Her $\mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması $0$'dır. Demek ki $\mathbb{Z}/2 \to P$ morfizması yalnızca $0$'dır ve $f$'nin $\mathsf{K}(\mathsf{Ab})$'de tersi yoktur. Bir kuazi izomorfizma, öteki yönde bir kuazi izomorfizma vermez. $- \otimes \mathbb{Z}/2$ funktörü $f$'yi, $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2$'den $\mathbb{Z}/2$'ye giden bir morfizmaya gönderir ve bu bir kuazi izomorfizma değildir.
:::

$P$ kompleksi, terimleri serbest olan başka bir biçimde $\mathbb{Z}/2$ modülüdür. Bölüm 3 her modül için böyle bir $P$ kurar.

::: proposition prop:chcx-not-contractible (Büzülebilir olmayan asiklik bir kompleks) {lean="none: the proof is long and is left to a later pass"}
@eq:chcx-periodic içindeki, her $i \in \mathbb{Z}$ için $C^i = \mathbb{Z}/4$ ve $d^i = 2$ olan $C$ kompleksi asikliktir ve büzülebilir değildir.
:::

::: proof
@sec:chcx-opening gereğince asikliktir. Bir $s$ homotopisi, $s^i \in \mathbb{Z}/4$ elemanlarıyla çarpmalardan oluşur. $1 = ds + sd$ eşitliği, $\mathbb{Z}/4$'te $1 = 2s^i + 2s^{i+1}$ olduğunu söyler. Sağ taraf $0$ ya da $2$'dir, dolayısıyla çözüm yoktur.
:::

İkinci bir ispat vardır. $C$ büzülebilir olsaydı @prop:chcx-additive-homotopy gereğince $C \otimes \mathbb{Z}/2$ de büzülebilir olurdu. Ama onun kohomolojisi her derecede $\mathbb{Z}/2$'dir. @fig:chcx-periodic iki kompleksi de gösterir.

::: figure fig:chcx-periodic {fig=a10-chcx-periodic width=0.95}
Bütün dönüşümleri $2$ olan $\mathbb{Z}/4$ kompleksi ve $- \otimes \mathbb{Z}/2$ altındaki görüntüsü. Üstte: her dönüşüm $1$ ve $3$'ü $2$'ye, $0$ ve $2$'yi $0$'a gönderir, dolayısıyla $\{0, 2\}$ çekirdeği görüntüdür. Altta: her dönüşüm $0$'dır ve kohomoloji her derecede $\mathbb{Z}/2$'dir.
:::

## Hangi funktörler kuazi izomorfizmaları korur

::: proposition prop:chcx-exact-functors (İki yandan tam funktörler) {lean="none: the proof is long and is left to a later pass"}
$F\colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında iki yandan tam bir funktör olsun. O zaman $C$ kompleksine göre doğal olarak $H^i(F(C)) \cong F(H^i(C))$ olur ve $F$ kuazi izomorfizmaları ve asiklik kompleksleri korur.
:::

::: proof
İki yandan tam bir funktör çekirdekleri, koçekirdekleri ve görüntüleri korur. Demek ki $Z^i(C)$'yi, $B^i(C)$'yi ve bunların bölüm nesnesini, $F(C)$'ninkilere gönderir. Kuazi izomorfizmalar hakkındaki iddialar bundan çıkar.
:::

Karşıtı da geçerlidir (@exr:chcx-keeps-qis). Demek ki $- \otimes \mathbb{Z}/2$ ya da $\operatorname{Hom}(\mathbb{Z}/2, -)$ gibi bir funktör bazı kuazi izomorfizmaları bozmak zorundadır.

Komplekslerin iki sınıfında bu fark ortadan kalkar. Vektör uzaylarının asiklik bir kompleksi büzülebilirdir (@exr:chcx-vector-spaces) ve projektif modüllerin üstten sınırlı asiklik bir kompleksi de öyledir (@exr:chcx-bounded-projective). @prop:chcx-not-contractible önermesindeki kompleksin terimleri $\mathbb{Z}/4$ üzerinde serbesttir ve kompleks üstten sınırlı değildir. Bölüm 3, projektif nesnelerin üstten sınırlı kompleksleri arasındaki bir kuazi izomorfizmanın bir homotopi denkliği olduğunu ispatlar. Bölüm 12, türetilmiş kategoride, bütün kuazi izomorfizmaları tersinir yapar.

::: check chk:chcx-quasi-isomorphisms
1. $f\colon A \to B$ ve $g\colon B \to C$, $gf$ ile $g$ kuazi izomorfizma olacak biçimde komplekslerin morfizmaları olsun. $f$ neden bir kuazi izomorfizmadır?
2. $\mathbb{Z} \xrightarrow{1} \mathbb{Z}$'den $0$'a giden morfizma bir homotopi denkliği midir?
3. $\operatorname{Hom}(\mathbb{Z}/2, -)$ funktörünü @ex:chcx-no-inverse örneğindeki $f$'ye uygulayın. Sonuç bir kuazi izomorfizma mıdır?
:::

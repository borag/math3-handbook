---
title: Kategorilerin denkliği
source: content/A6-modules/14-morita-equivalence/07-mrt-categories.md
source_hash: "21f1b80b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kategorilerin denkliği {#sec:mrt-link-f6 link=F6}

Bu isteğe bağlı kısım, Morita teorisini F6 içindeki [[equivalence-of-categories|kategorilerin denkliği]] ile bağlar (@def:eqv-equivalence).

**Ölçüt.** @thm:eqv-criterion gereğince bir funktör, ancak ve ancak [[fully-faithful-functor|tam sadık]] (@def:fnt-full-faithful) ve [[essentially-surjective-functor]] (@def:eqv-essentially-surjective) ise bir denkliğin parçasıdır. Modül kategorileri arasındaki bir denklik, bunu istemesek bile toplamsaldır. İki modülün direkt toplamının denklemleri, dört dönüşümlü bir modülün hem çarpım hem koçarpım olduğunu söyler. @thm:adj-adjoint-equivalence gereğince bir $F$ denkliği hem sol hem sağ eşleniktir, bu yüzden @thm:adj-preserves-limits gereğince çarpımları ve koçarpımları korur. Şimdi $f + g$, önce $M \to M \oplus M$ köşegen dönüşümünün, sonra $f \oplus g$ dönüşümünün, sonra da $M' \oplus M' \to M'$ toplam dönüşümünün bileşkesidir. Böylece $F(f + g) = F(f) + F(g)$ olur.

**Eşleniklikler.** $S = \operatorname{End}_R(P)^{\mathrm{op}}$ olan bir $P$ proüreteci için @thm:hadj-adjunction şu izomorfizmayı verir:
$$ \operatorname{Hom}_R(P \otimes_S N, M) \cong \operatorname{Hom}_S(N, \operatorname{Hom}_R(P, M)) , $$
bu izomorfizma $N$ ve $M$ bakımından doğaldır. Yani $T = P \otimes_S -$ funktörü, $H = \operatorname{Hom}_R(P, -)$ funktörünün sol eşleniğidir. Birim $\nu \colon 1 \Rightarrow HT$ ve kobirim $\mu \colon TH \Rightarrow 1$ dönüşümleri @eq:mrt-unit-counit içindeki gibidir. @thm:mrt-morita, $\nu$ ve $\mu$ dönüşümlerinin izomorfizma olduğunu söyler, bu yüzden ikili bir [[adjoint-equivalence|eşlenik denklik]] oluşturur (@def:adj-adjoint-equivalence).

**Abel kategorileri.** @thm:mrt-keeps ispatı eleman kullanmaz, dönüşümleri, çekirdekleri, koçekirdekleri ve direkt toplamları kullanır. $R\text{-Mod}$ içindeki gibi davranan çekirdeklere, koçekirdeklere ve direkt toplamları olan bir kategoriye Abel kategorisi denir. Gabriel ve Mitchell'in bir teoremi [@gabriel1962; @mitchell1964], @thm:mrt-morita teoremini ve bu teoremin karşıtını, bütün direkt toplamları olan Abel kategorilerine genişletir. Böyle bir kategori, ancak ve ancak $\operatorname{Hom}(P, -)$ funktörünün direkt toplamlarla değişmeli olduğu projektif bir $P$ üreteci varsa $S\text{-Mod}$ kategorisine denktir.

---
title: "Özet"
source: content/F6-category-theory/10-monoidal-closed/summary.md
source_hash: "31f70440"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Monoidal bir kategoride nesnelerin ve morfizmaların bir $A \otimes B$ çarpımı, bir $I$ birim nesnesi ve beşgeni ve üçgeni sağlayan $\alpha$, $\lambda$ ve $\rho$ doğal izomorfizmaları vardır (@def:mcc-monoidal). Kümeler, vektör uzayları, endofunktörler ve matrisler örnekler verir.
- Tutarlılık teoremi gereğince $\alpha$, $\lambda$ ve $\rho$'dan kurulan bütün diyagramlar değişmelidir (@thm:mcc-coherence). Gevşek bir monoidal funktörün doğal bir $\varphi \colon F(A) \otimes F(B) \to F(A \otimes B)$'si vardır ve serbest vektör uzayı funktörü güçlüdür (@prop:mcc-free-strong).
- Bir örgü, iki altıgeni sağlayan bir $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ doğal izomorfizmasıdır ve $\sigma_{B, A} \sigma_{A, B} = 1$ olduğunda bir simetridir (@def:mcc-braided). Dereceli vektör uzaylarında işaret kuralı, takas olmayan bir simetridir (@prop:mcc-graded-symmetric).
- Bir monoid nesnesinin, monoid yasalarını morfizmaların eşitlikleri olarak sağlayan $\mu \colon M \otimes M \to M$ ve $\eta \colon I \to M$ morfizmaları vardır (@def:mcc-monoid-object). Monoid nesneleri dört kategoride monoidler, halkalar, cebirler ve topolojik monoidlerdir (@thm:mcc-monoid-objects); endofunktörlerde ise monadlardır (@thm:mcc-endofunctor-monads).
- Monoidal bir kategori, her $- \otimes A$'nın bir $[A, -]$ sağ eşleniği olduğunda kapalıdır (@def:mcc-closed). Vektör uzayları $[V, W] = \operatorname{Hom}(V, W)$ ile kapalıdır (@thm:mcc-vect-closed).
- Kartezyen kapalı bir kategorinin, $\operatorname{ev} \colon B^A \times A \to B$ ile birlikte $B^A$ üstelleri vardır (@def:mcc-cartesian-closed). Kümeler, küçük kategoriler ve ön demetler Kartezyen kapalıdır (@thm:mcc-set-ccc, @thm:mcc-presheaf-ccc). Uzaylar değildir (@prop:mcc-top-not-ccc), ama yerel kompakt bir Hausdorff uzayı üstellenebilirdir (@prop:mcc-exponential-law).
- Kartezyen kapalı bir kategoride çarpımlar koçarpımlar üzerine dağılır (@prop:mcc-distributive). Demek ki bir sıfır nesnesi ve sıfır olmayan bir nesnesi olan bir kategori Kartezyen kapalı değildir.
- Basit tipli $\lambda$-hesabının terimleri, soyutlama devrik olmak üzere, her Kartezyen kapalı kategorinin morfizmalarıdır (@eq:mcc-interpretation) ve $\beta$ ve $\eta$ kuralları geçerlidir (@prop:mcc-beta-eta). Terimler serbest Kartezyen kapalı kategoriyi oluşturur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \otimes B$ | monoidal bir kategorinin iki nesnesinin ya da iki morfizmasının monoidal çarpımı | @sec:mcc-monoidal |
| $I$ | monoidal bir kategorinin birim nesnesi | @sec:mcc-monoidal |
| $\alpha_{A, B, C}$ | monoidal bir kategorinin $(A \otimes B) \otimes C$'den $A \otimes (B \otimes C)$'ye giden birleştiricisi | @sec:mcc-monoidal |
| $\lambda_{A}$ | monoidal bir kategorinin $I \otimes A$'dan $A$'ya giden sol birimleyicisi | @sec:mcc-monoidal |
| $\rho_{A}$ | monoidal bir kategorinin $A \otimes I$'dan $A$'ya giden sağ birimleyicisi | @sec:mcc-monoidal |
| $\sigma_{A, B}$ | örgülü bir monoidal kategorinin $A \otimes B$'den $B \otimes A$'ya giden örgüsü | @sec:mcc-braided |
| $[A, B]$ | kapalı bir monoidal kategorinin $A$ ve $B$ nesnelerinin iç hom'u | @sec:mcc-closed |
| $B^{A}$ | Kartezyen kapalı bir kategoride $A$ ve $B$'nin üstel nesnesi | @sec:mcc-closed |
| $\operatorname{ev}$ | bir iç hom'un ya da bir üstel nesnenin değerlendirme morfizması | @sec:mcc-closed |

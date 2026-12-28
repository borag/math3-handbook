---
title: "Bağlantı: temsil edilebilir funktörler"
source: content/G5-algebraic-topology/09-cohomology/08-coh-link-f6.md
source_hash: "58f17edb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F6 bir funktöre, sabit bir nesneye giden dönüşümlerin kümesi olduğunda temsil edilebilir der. Bu kısım Kısım 9.7'yi o dilde yeniden ifade eder. Sonraki bölümler bu kısma bağlı değildir.

## Bir uzaya giden dönüşümler olarak kohomoloji {#sec:coh-link-representable link=F6}

$\mathcal{H}$, nesneleri bağlantılı CW kompleksleri ve morfizmaları dönüşümlerin homotopi sınıfları olan kategori olsun. $H^1(\cdot; \mathbb{Z})$ funktörünün kümelere giden unutkan funktörle bileşkesi, $\mathcal{H}$ üzerinde bir ön demettir (@def:yon-presheaf). @thm:coh-circle-maps gereğince $[X, S^1] \to H^1(X; \mathbb{Z})$, $[f] \mapsto f^* u$ birebir örten dönüşümleri $X$'te doğaldır. Demek ki bu ön demet, temsil eden nesnesi çember (@def:yon-representable) ve evrensel elemanı $u$ olmak üzere (@def:yon-universal-element), temsil edilebilirdir.

Yoneda lemması (@thm:yon-lemma) gereğince bu ön demetten kendisine giden doğal dönüşümler $H^1(S^1; \mathbb{Z}) \cong \mathbb{Z}$'nin elemanlarına karşılık gelir. Demek ki her biri bir $k$ tam sayısıyla çarpmadır ve dönüşümler üzerinde, çemberin $z \mapsto z^k$ dönüşümüyle bileşkedir.

Aynısı her derecede geçerlidir. Her $G$ değişmeli grubu ve $n \ge 1$ için, $\pi_n \cong G$ olan ve öteki bütün homotopi grupları aşikâr olan bir CW kompleksi vardır; bu, $G$'nin $n$ derecesindeki Eilenberg-Mac Lane uzayıdır. O zaman $H^n(X; G)$, $X$'ten ona giden dönüşümlerin homotopi sınıflarının kümesidir ve bu, $X$'te doğaldır. Brown'un temsil edilebilirlik teoremi [@brown1962] bunun karşıtı yönünde bir sonuçtur. $F$, noktalı bağlantılı CW komplekslerinin homotopi kategorisinden noktalı kümelere giden kontravaryant bir funktör olsun. $F$'nin keyfî kama toplamlarını çarpımlara gönderdiğini varsayın. $F$'nin şu Mayer-Vietoris özelliğini de taşıdığını varsayın. $A$ ve $B$ alt kompleksler ve $X = A \cup B$ olsun; ayrıca $A$, $B$ ve $A \cap B$ bağlantılı olsun ve taban noktasını içersin. O zaman $F(A)$ ile $F(B)$'nin, $A \cap B$ üzerinde aynı olan herhangi birer elemanı, $F(X)$'in ortak bir elemanının kısıtlamalarıdır. Bu koşullarla $F$ temsil edilebilirdir.

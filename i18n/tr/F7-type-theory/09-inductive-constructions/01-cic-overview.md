---
title: "Küpten Lean'e"
source: content/F7-type-theory/09-inductive-constructions/01-cic-overview.md
source_hash: "1b1792d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:dept-coc içindeki yapılar hesabının iki sırası vardır, $*$ ve $\square$. Tipleri yalnızca sıralar, değişkenler, uygulamalar ve Π-tipleridir. Doğal sayılar, listeler ve eşitlik, F sistemindeki gibi impredikatif kodlamalarla bu hesapta kodlanmak zorundadır ve bu kodların tümevarım ilkesi yoktur. Bölüm 8, Lean'e tümevarımsal tipleri kendi kuralları olan yeni sabitler olarak ekledi. **Tümevarımsal yapılar hesabı** (calculus of inductive constructions), yapılar hesabına üç ekleme yapılmış hâldir. `Prop`'un üstünde bir evren hiyerarşisi vardır, sabitlerden oluşan ve tanımlar ile tümevarımsal bildirimleri tutan bir global ortam vardır ve çevrimde ι-adımları ile δ-adımları bulunur.

Yapılar hesabını Coquand ve Huet tanımladı [@coquand1988]. Coquand ve Paulin ona tümevarımsal tipleri ekledi [@coquand1990] ve Lean'in temelinde de aynı hesap vardır [@demoura2021]. @fig:cic-family bu aileyi çizer.

::: figure fig:cic-family {fig=f7-cic-family width=1.0}
Hesap ailesi. Yapılar hesabı, λ-küpünün bir köşesidir. Tümevarımsal tipler ve evrenler tümevarımsal yapılar hesabını verir. Coq ve Lean bu hesabın iki sürümüdür.
:::

İki sistem dört noktada ayrılır. Birincisi, Coq'un `Prop`, `Set` ve `Type i` sıraları vardır ve $\mathrm{Type}\,i \subseteq \mathrm{Type}\,(i+1)$ geçerlidir. Yani bir evrendeki bir tip, daha büyük her evrende de bir tiptir. Buna kümülatiflik denir. Lean'in $\mathrm{Sort}\,u$ sıraları vardır ve kümülatiflik yoktur: her tipin tek bir sırası vardır. İkincisi, özyineleme. Coq'ta özyinelemeli bir fonksiyon, örüntü eşlemeli bir `fix` sabit noktasıdır ve çekirdek, özyinelemeli çağrılar üzerinde bir koruma koşulunu denetler. Lean'de çekirdek yalnızca özyineleyicileri bilir (@prop:indt-compile). Üçüncüsü, ispatlar. Lean'de aynı önermenin iki ispatı tanım gereği eşittir, Coq'ta eşit değildir. Dördüncüsü, Lean çekirdeğe bölüm tiplerini ekler. Bu, Bölüm 12'nin konusudur.

Bu bölüm, iki sistemin ayrıldığı yerlerde Lean'i izler. Coq'un koruma koşulu @sec:cic-recursion kısmında ele alınır. Evrenler ve ispat ilgisizliği Bölüm 10'un konusudur. Burada bir evren, bölümün çekirdeğindeki gibi bir sayıdır ve Lean'de ayrıca evren değişkenleri de vardır.

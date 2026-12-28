---
title: Bir resim, iki formül
source: content/F14-monoidal-categories/03-string-diagrams/01-strd-opening.md
source_hash: "05ea1e6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$i = 1, 2, 3, 4$ için dört $f_i \colon A_i \to B_i$ morfizması alın ve dört kutuyu yan yana çizin. Bir formül kutuları herhangi bir sırayla, birbiri ardına uygular. Bu, $4! = 24$ formül verir ve bunlardan biri şudur:
$$ (1 \otimes 1 \otimes 1 \otimes f_4) \circ (1 \otimes 1 \otimes f_3 \otimes 1) \circ (1 \otimes f_2 \otimes 1 \otimes 1) \circ (f_1 \otimes 1 \otimes 1 \otimes 1) . $$
24 formülün hepsi, yer değiştirme yasası gereğince $f_1 \otimes f_2 \otimes f_3 \otimes f_4$'e eşittir. Resimde kutuların bir sırası yoktur.

Peki resim bir tek morfizmayı mı gösterir? Dört şeyi açık bırakır.

1. *Sıra.* Yan yana iki kutu iki sırayla uygulanabilir.
2. *Parantezler.* Üç ip, $A$, $B$, $C$, hem $(A \otimes B) \otimes C$ hem de $A \otimes (B \otimes C)$ anlamına gelebilir.
3. *Birimler.* $I$ birim nesnesi çizilmez. Bir $f \colon A \to I$ morfizması, altında ip olmayan bir kutudur; $g \colon I \to B$ ise üstünde ip olmayan bir kutudur.
4. *Eğriler.* Kâğıt üzerinde bir ip bir eğridir. Bir formülde eğri yoktur.

Üçüncü maddenin bir sürprizi var. $f \colon A \to I$ kutusunu $g \colon I \to B$ kutusunun üstüne koyun. Resim $g \circ f$'dir. Şimdi $g$'yi $f$'nin yukarısına kaldırırsak, $g$, $A$ ipinin solundan ya da sağından geçmek zorundadır:
$$ g \circ f , \qquad (1_B \otimes f) \circ (g \otimes 1_A) , \qquad (f \otimes 1_B) \circ (1_A \otimes g) . $$ {#eq:strd-three-orders}
Bunlar, birim dönüşümleri farkıyla, iki kutu için üç formüldür. Demek ki ipi olmayan kutulardan da söz eden bir kurala ihtiyacımız var.

@sec:strd-diagrams ve @sec:strd-interchange sırayı ele alır, @sec:strd-value parantezleri ve birimleri ekler, @sec:strd-isotopy ise eğrileri ele alır. Son üç kısım resimleri kullanır. Onları @sec:f14-how-to-use kısmında belirlendiği gibi okuruz: $f$'nin $g$'nin üstünde olması $g \circ f$, $f$'nin $g$'nin solunda olması ise $f \otimes g$ demektir.

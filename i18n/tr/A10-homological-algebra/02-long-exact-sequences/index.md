---
title: "Uzun tam diziler"
source: content/A10-homological-algebra/02-long-exact-sequences/index.md
source_hash: "59d3b368"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kompleks bir kısa tam dizide duruyor ve ikisinin kohomolojisini biliyoruz. Üçüncüsü hakkında ne söyleyebiliriz? Bölüm kompleksinin bir sınıfı kaldırılamayabilir ve engel, alt kompleksin bir sonraki derecedeki bir sınıfıdır. @fig:lexh-ladder bütün derecelerin gruplarının tek bir ipte nasıl birleştiğini gösterir.

::: figure fig:lexh-ladder {fig=a10-lexh-ladder width=0.95}
Bir sarmal olarak uzun tam dizi. Her turda $A$, $B$ ve $C$'nin bir derecedeki kohomolojisi vardır. Renkli $\delta$ oku, bir derecedeki $C$'den bir sonraki derecedeki $A$'ya götürür.
:::

Bu bölüm ipi herhangi bir Abel kategorisinde kurar ve sonra $\delta$ okunun nereden geldiğini sorar. Yanıt bir komplekstir: bir morfizmanın konisi. Komplekslerin her kısa tam dizisi, bir kuazi izomorfizma farkıyla, bir koninin dizisidir. Koninin, bir kısa tam dizide bulunmayan bir simetrisi de vardır: onu döndürebiliriz. Üç döndürmeden sonra, bir derece yukarıda, başlangıca geri geliriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- komplekslerin bir kısa tam dizisinin uzun tam dizisini yazmak ve bağlantı morfizmasını bir takiple hesaplamak;
- burulmasız grupların bir kompleksinin $n$ modülündeki homolojisini tam sayılı homolojisinden bulmak ve Bockstein homomorfizmasının ne gördüğünü söylemek;
- bir morfizmanın konisini ve silindirini doğru işaretlerle yazmak ve morfizmanın bir kuazi izomorfizma ya da bir homotopi denkliği olup olmadığını koniden okumak;
- komplekslerin bir kısa tam dizisinin yerine bir koni koymak ve bunun ne zaman bir homotopi denkliği olduğunu söylemek;
- bir koni üçgenini döndürmek ve homotopi sınıflarının uzun tam dizilerini yazmak;
- bir geri çekme karesinin dizisini ve bir bileşkenin örgüsünü kullanmak.

## Ön koşullar

Bölüm 1'e ihtiyacınız vardır: bir [[abelian-category|Abel kategorisindeki]] [[cochain-complex|kompleksler]], [[homotopy-of-complexes|homotopiler]], [[quasi-isomorphism|kuazi izomorfizmalar]], işaretleriyle (@sec:chcx-signs) [[shift-of-complex|kaydırma]] ve [[hom-complex|Hom kompleksi]], örtülerle takip (@sec:chcx-covers) ve @thm:chcx-snake biçimindeki [[snake-lemma|yılan lemması]]. Son kısım, F6'dan [[pullback-square|geri çekme karelerini]] ve [[filtered-colimit|filtreli kolimitleri]] kullanır (@def:lim-pullback, @def:lim-filtered).

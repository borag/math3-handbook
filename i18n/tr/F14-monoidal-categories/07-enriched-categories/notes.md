---
title: Notlar
source: content/F14-monoidal-categories/07-enriched-categories/notes.md
source_hash: "133546c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Mac Lane 1963'te, 1965'te yayımlanan derslerinde, zenginleştirilmiş kategorilerin incelenmesini savundu. Linton ve Kelly ilk denemeleri yaptı, Bénabou daha ileri gitti; 1966'da Eilenberg ve Kelly temel kavramları ve taban değişimini içeren uzun bir makale yayımladı [@eilenbergkelly1966]. Kelly'nin, kitabının girişinde anlattığı budur [@kelly1982].

Lawvere 2002'de, üçgen eşitsizliği ile bileşke arasındaki benzerliği 1967'de Swan'ın bir dersi sırasında gördüğünü yazdı. 1973 tarihli makalesinde zenginleştirilmiş kategoriler olarak metrik uzaylar ve eşlenik çiftlerle tamlık yer alır [@lawvere1973].

Ağırlıklı limitleri birbirinden bağımsız olarak Street, Auderset ile Borceux ve Kelly buldu [@kelly1982]. Kelly'nin kitabı onlara “indexed limits” (indisli limitler) der.

## Buradan nereye

Bölüm 8, dönüşümlerin nesnesini bir uç olarak yazar. Kısım 8.6'da, kümeler için @sec:enrc-cauchy kısmına ait olan ispat vardır. Simplisel kümeler ve türetilmiş kategoriler üzerine sonraki ciltler, simplisel kümeler ve kompleksler üzerinde zenginleştirilmiş kategoriler kullanır.

## Mathlib

Mathlib'de [@mathlib2026] bir monoidal kategori üzerinde zenginleştirilmiş kategoriler `EnrichedCategory`, funktörler `EnrichedFunctor`, taban değişimi `TransportEnrichment`, altta yatan kategori `ForgetEnrichment`, kapalı kategoriler ise `MonoidalClosed` adıyla vardır. Zaten morfizmaları olan ve ayrıca zenginleştirilmiş olan bir kategori, bir `EnrichedOrdinaryCategory`'dir. Ağırlıklı limitler yalnızca sıradan kategoriler için, `HasWeightedLimit` olarak vardır.

## Başka kitaplar

[@kelly1982, Bölüm 1-3] standart anlatımdır. [@riehl2016] kümeler durumunu birçok örnekle ele alır. [@lawvere1973] kısadır ve bu bölümden sonra okunabilir.

---
title: "Notlar"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/notes.md
source_hash: "1900a6e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Frobenius indüklenmiş karakterleri 1898'de @def:indr-induced-character tanımındaki formülle tanımladı ve @thm:indr-frobenius-reciprocity teoreminin karşılıklılık yasasını aynı makalede ispatladı [@frobenius1898]. Burnside'ın 1911 tarihli kitabı, iki kat geçişli grupları incelemek için permütasyon karakterlerini kullandı [@burnside1911]. Artin @thm:indr-artin teoremini 1931'de ispatladı ve onu, her bir L-serisinin bir kuvvetini, doğrusal karakterlerin L-serilerinin tam sayı kuvvetlerinin bir çarpımı olarak yazmak için kullandı [@artin1931b]. Brauer @thm:indr-brauer teoremini 1947'de ispatladı ve bundan, bu L-serilerinin bütün düzlemde meromorf olduğunu çıkardı [@brauer1947].

## Buradan nereye

Bölüm 6, $\operatorname{Res}\operatorname{Ind}\psi$'yi çift yan kümelerle hesaplar; bu, Mackey teorisidir. Aynı bölüm $\operatorname{Ind}\psi$'nin indirgenemezliği için bir test verir. Bölüm 7, öteki eşleniklerinin her biriyle yalnızca birim elemanda kesişen bir alt grubu olan gruplar üzerine Frobenius teoremini ispatlamak için indüklenmiş karakterleri kullanır. Bölüm 8, simetrik grupların karakterlerini, daha küçük simetrik grupların çarpımlarından indüklenmiş permütasyon karakterlerinden kurar.

Mathlib'de [@mathlib2026] indüklenmiş temsil `Representation.ind`'dir; funktörü `Rep.indFunctor`, kısıtlama ise `Rep.resFunctor`'dur. @thm:indr-frobenius-reciprocity teoreminin modül biçimi `Rep.indResHomEquiv` ve `Rep.indResAdjunction`'dır. Kısım 5.7'nin fonksiyon modeli koindüksiyondur; `Rep.indCoindIso` ve `Rep.coindResAdjunction` ikinci eşlenikliği verir. Çoklu geçişlilik `MulAction.IsMultiplyPretransitive`, bir tensör çarpımının karakteri ise `Representation.char_tensor`'dur. @thm:indr-induced-character, @thm:indr-doubly-transitive, @thm:indr-artin ve @thm:indr-brauer henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Bölüm 7, 9 ve 10] indüklenmiş karakterler için formülü, karşılıklılık yasasını ve her iki indüksiyon teoremini eksiksiz ispatlar. [@fultonharris1991, Ders 3] temsilleri birçok küçük örnekle indükler. [@jamesliebeck2001, Bölüm 20, 21 ve 29] indüklenmiş karakterleri yavaş yavaş hesaplar ve onlarla tablolar kurar. [@isaacs1976, Bölüm 5 ve 8] indüksiyonu, permütasyon karakterlerini ve Brauer teoremini daha genel katsayılarla ele alır.

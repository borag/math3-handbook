---
title: Notlar
source: content/F7-type-theory/09-inductive-constructions/notes.md
source_hash: "432f54ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Coquand ve Huet yapılar hesabını tanımladı [@coquand1988]. Coquand ve Paulin ona tümevarımsal tipleri ekledi. Her tümevarımsal tipin kendi kurucuları ve kendi özyineleyicisi vardır [@coquand1990]. Paulin-Mohring, Coq'taki tümevarımsal tanımların kurallarını ve `Prop` içinden eleme üzerindeki kısıtlamaları ortaya koydu [@paulinmohring1993]. Werner, tümevarımsal tipli yapılar hesabı için ve küçük tümevarımsal tiplerin güçlü elemesi için güçlü normalleşmeyi ispatladı. Tipli terimlerde η ile konfluentliği de ispatladı [@werner1994]. Giménez, yapılar hesabında sabit noktalar için koruma koşulunu verdi ve korumalı sabit noktaları özyineleyicilere çevirdi [@gimenez1995].

Lean 4'ün çekirdeğinde özyineleyiciler vardır, kümülatiflik yoktur ve ispat ilgisizliği tanım gereğidir [@demoura2021]. Carneiro, Lean 3'ün çekirdeğinin kurallarını ortaya koydu ve çekirdeğin tutarlı olduğunu ispatlayan bir model kurdu. Çekirdeğin tanımsal eşitliğinin geçişken olmadığını ve karar verilemez olduğunu da gösterdi [@carneiro2019]. Abel ve Coquand, önermelerin impredikatif `Prop` sırasını ve ispat açısından ilgisiz bir eşitliği içeren bir teoride normal biçimi olmayan bir tipli terim kurdu. Bu terim, Werner'in bir varsayımını çürüttü [@abel2020].

## Buradan nereye

Bölüm 10, evrenlerin hiyerarşisini, impredikatif `Prop`'u ve hangi önermelerin her sıraya elendiğini söyleyen kuralı kurar. Ayrıca bütün tiplerin bir tipinden doğan paradoksu çalıştırır. Bölüm 11, eşitliği bir tümevarımsal aile olarak okur. Bölüm 12, Lean 4'ün çekirdeğini ifadeleri, tanımsal eşitlik denetimleri ve bölüm tipleriyle birlikte okur. Ayrıca bu bölümdeki çekirdeği, Lean'in dışa aktardığı bildirimlere genişletir.

## Başka kitaplar

[@avigad2024tpil], Lean 4'ün tümevarımsal tiplerini, karşılıklı ve iç içe tipleri ve çekirdeğin ürettiği özyineleyicileri sunar. [@nederpelt2014], λ-küpünü yapılar hesabına kadar tırmanır ve @sec:cic-rules içindeki gibi tanımları ve δ-adımlarını ekler.

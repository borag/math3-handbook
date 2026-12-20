---
title: Taktik ispatları ve terim ispatları
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/index.md
source_hash: "e5bec9e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir ispatın bir terim olduğunu gösterdi: bir önermenin ispatı, tipi o önerme olan bir terimdir. Bölüm 1'de ve F1'de ispatları başka bir biçimde, `by` sonrasında bir taktik listesi olarak yazdınız. Bu bölüm iki biçimi birleştirir. Bir taktik ispatı, adım adım bir terim kuran bir programdır ve Lean terimi en sonda denetler. @fig:tac-opening bir ispatı iki biçimde gösteriyor.

::: figure fig:tac-opening {fig=f4-tac-opening width=1.0}
İki biçimde tek bir ispat. Solda, `hpq` ve `hqr` hipotezleri bağlama alındıktan sonra $(p \to q) \to (q \to r) \to p \to r$ için bir taktik betiği. Sağda, her satırdan sonraki terim: `?m`, sonraki bir taktiğin dolduracağı bir boşluktur. Son terim olan `fun hp => hqr (hpq hp)` hiç boşluk içermez ve Lean'in denetlediği terim budur.
:::

Bölüm, taktik durumu ile, yani infoview'un gösterdiği hedeflerle başlar. Sonra temel taktikleri gözden geçirir ve her biri için kurduğu terimi verir. Kısım 3.3 ispatları doğrudan terim olarak yazar, Kısım 3.4 ise `show_term` ve `exact?` ile iki biçim arasında geçiş yapar. Eşitliğe ayrı bir kısım ayrılmıştır, çünkü `rw` en çok kullandığınız taktiktir ve kurduğu terim en az anlaşılır olanıdır. Kısım 3.6 uzun bir ispata okuyabileceğiniz bir yapı kazandırır. Son kısım, Lean bir ispatı kabul ettiğinde neye güvendiğini sorar: çekirdek, üç aksiyom ve başka hiçbir şey.

Bölümü Lean açıkken izleyin. Her listede imleci her taktiğin sonuna koyun ve infoview'u metinle karşılaştırın. Metindeki hedefler, hedefleri iletilere yazdıran `trace_state` komutundan gelir. Infoview aynı metni gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir taktik durumunu okumak: hipotezleri, hedefi ve durumların adlarını;
- Lean'in ve Mathlib'in temel taktiklerini kullanmak ve her birinin hangi terimi kurduğunu söylemek;
- kısa bir ispatı `fun`, anonim kurucular, `match` ve `▸` ile terim olarak yazmak;
- bir taktik ispatını `show_term` ile terime çevirmek ve `exact?` ile bir lemma bulmak;
- eşitlikleri `rw`, `calc`, `congr`, `funext` ve `ext` ile ispatlamak ve `rw`'nin terime ne yaptığını söylemek;
- uzun bir ispata `have`, `suffices`, `case` ve odak noktasıyla bir yapı kazandırmak;
- çekirdeğin neyi denetlediğini, taktiklerin neden güvene ihtiyaç duymadığını ve bir teoremin hangi aksiyomları kullandığını söylemek.

## Ön koşullar

Bu kitaptan Bölüm 1'e ve Bölüm 2'ye ihtiyacınız var: infoview'a ve önermelerin tip olarak okunmasına (@def:typ-propositions-as-types). F1'den Bölüm 1 ile 3 arasındaki mantığa ve Bölüm 7'deki tümevarıma ihtiyacınız var. F1, @sec:paper-to-lean ilk taktikleri (@def:tactic) kullandı, F1, @sec:what-lean-checks ise `#print axioms` komutunu kullandı. Burada ikisi de gerekçelerine kavuşuyor.

---
title: Notlar
source: content/F9-forcing/01-models-absoluteness/notes.md
source_hash: "f857e59b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Thoralf Skolem 1922'de Helsinki'de kümeler teorisinin aksiyomları üzerine bir konferans verdi. Löwenheim'ın bir teoreminden, Zermelo'nun aksiyomlarının, tutarlıysalar, sayılabilir bir modeli olduğu sonucunu çıkardı ve bunun neden bir çelişki olmadığını açıkladı [@skolem1923a]. Ernst Zermelo 1930'da, yerine koyma aksiyomu ve temel aksiyomuyla birlikte kendi aksiyomlarının modellerini inceledi [@zermelo1930]. John von Neumann 1929'da kümeler teorisinin aksiyomları için göreli tutarlılığın erken bir ispatını verdi [@vonneumann1929d]. Kurt Gödel bu yöntemi 1938'de seçim aksiyomu ve genelleştirilmiş süreklilik hipotezi için kullandı [@godel1938].

Ladislav Rieger 1957'de, diğer aksiyomların, tutarlıysalar, kendisinin elemanı olan bir kümeyle de tutarlı olduğunu ispatladı [@rieger1957]. Yansıma ilkesi Azriel Lévy'ye [@levy1960] ve Richard Montague'ya [@montague1961] aittir. Lévy 1965'te kümeler teorisinin formüllerini sınırsız niceleyicilerine göre sınıflandırdı [@levy1965] ve $\Delta_0$, $\Sigma_1$ ve $\Pi_1$ formülleri onun hiyerarşisinin başlangıcıdır. Çöküş, Andrzej Mostowski'nin adını taşır. Paul Cohen zorlamaya aksiyomların sayılabilir bir modeliyle başladı [@cohen1963].

## Buradan nereye

Bölüm 2 en küçük iç model olan $\mathbf{L}$'yi kurar ve Bölüm 3, GCH ile ◊ ilkesinin onda doğru olduğunu gösterir. Bölüm 4 sayılabilir bir geçişken model ve bir kısmi sıralı kümeyle başlar ve Bölüm 5, $M[G]$ genişlemesini inşa eder. Kısım 5.8, Kısım 1.7'deki argümanı tamamlar. Sayılabilir elemanter alt modeller Bölüm 7, 9 ve 10'da yeniden karşımıza çıkar.

## Başka kitaplar

[@kunen2011, Bölüm I ve II] ve [@jech2003, Bölüm 12 ve 13] aynı konuları işler.

Mathlib'de geçişken kümeler `ZFSet.IsTransitive`, rank `ZFSet.rank` ve aşamalar `ZFSet.vonNeumann` olarak bulunur. Löwenheim ve Skolem'in aşağı doğru teoremi `FirstOrder.Language.exists_elementarySubstructure_card_eq` adını taşır [@mathlib2026].

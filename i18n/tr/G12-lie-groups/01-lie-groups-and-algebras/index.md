---
title: "Lie grupları ve Lie cebirleri"
source: content/G12-lie-groups/01-lie-groups-and-algebras/index.md
source_hash: "490cf0c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kutuyu biraz öne, biraz yana, sonra geriye ve öteki yana döndürün. Kutu yer değiştirmiştir: üçüncü bir eksen çevresinde küçük bir dönme yapmıştır. Aynısını çeyrek dönmelerle yapın; kutu ilk konumundan çok uzakta durur. @fig:gliea-opening içindeki resim ikisini de gösterir.

::: figure fig:gliea-opening {fig=g12-gliea-opening width=1.0}
Odada sabit duran $x$, $y$, $x$, $y$ eksenleri çevresindeki dört dönmeden sonra bir kutu. İlk konum kesikli çizilmiştir. (a) Her biri $90^\circ$ olan dört dönme. Sonuç $120^\circ$'lik bir dönmedir. (b) Her biri $0.4$ radyan olan dört dönme. Sonuç, düşeyle $16^\circ$'lik açı yapan bir eksen çevresinde $9.0^\circ$'lik bir dönmedir.
:::

Küçük dönmeyi Lie cebirinin parantezi açıklar. Bu kitap, bir grubun Lie cebirinin o grubun ne kadarını bildiğini sorar. G4'ün Bölüm 12'si ikisini de tanıttı. Burada kitabın geri kalanı için araçları ve örnekleri topluyoruz.

Kısım 1.1 dört dönmeyi hesaplar. Kısım 1.2 klasik grupları listeler, Kısım 1.3 ise onların bileşenlerini bulur. Homomorfizmalar, olguları gruplar ile cebirler arasında taşır (Kısım 1.4). Yarı direkt çarpımlar yeni gruplar kurar (Kısım 1.5). Bir grup kendi Lie cebiri üzerinde etki eder ve bu etki merkezi bulur (Kısım 1.6). Kısım 1.7 karmaşık grupları ele alır; Kısım 1.8'de ise bir program denklemlerden bir Lie cebiri bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formu koruyan bir grubun boyutunu ve Lie cebirini bulmak ve grubun kompakt olup olmadığını söylemek;
- bir Lie grubunun birim bileşenini bulmak ve bir grubun bağlantılı olduğunu göstermek;
- Lie gruplarının bir homomorfizmasının ne zaman bir izomorfizma olduğuna karar vermek;
- bir yarı direkt çarpımın Lie cebirini hesaplamak;
- $\operatorname{Ad}$ ve $\operatorname{ad}$'yi hesaplamak ve bunları merkezi bulmak için kullanmak;
- karmaşık bir Lie cebirinin gerçek formlarını tanımak;
- bir Lie cebirini ve değişmezlerini bir programla hesaplamak.

## Ön koşullar

G4'ten: Bölüm 12, altmanifoldlar ve vektör alanlarının parantezi. A9'dan: Bölüm 1 ve 4'teki yapı sabitleri ve Killing formu. A3'ten: yarı direkt çarpımlar. A2'den: spektral teorem.

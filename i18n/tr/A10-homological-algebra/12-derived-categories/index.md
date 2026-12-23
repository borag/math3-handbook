---
title: "Türetilmiş kategoriler"
source: content/A10-homological-algebra/12-derived-categories/index.md
source_hash: "8445cfa0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir değişmeli grupla, üzerinde $2$ ile çarpma ne örten ne birebir olduğunda çalışmak zordur. Bu yüzden onun yerine kompleksler koyduk. $\mathbb{Z}/2$ grubunun serbest gruplarla bir çözülümü, fazladan bir toplam terimi olan bir başka çözülümü ve injektif bir çözülümü vardır (@fig:dcat-opening). Bunların her biri, grubun kendisinin yanıtlamadığı soruları yanıtlar ve hepsinin kohomolojisi aynıdır. Bu dört kompleks hangi kategoride aynı nesnedir?

::: figure fig:dcat-opening {fig=a10-dcat-opening width=0.95}
$\mathbb{Z}/2$ grubu ve çözülümlerinden üçü, her biri dereceleriyle. Oklar kuazi izomorfizmalardır. Dört kompleksten hiçbiri kompleksler kategorisinde komşusuna izomorf değildir ve yalnızca soldaki ikisi homotopi denktir.
:::

Homotopi kategorisi yeterince büyük değildir. Bir kuazi izomorfizmanın orada tersi olmayabilir, çünkü geriye giden hiçbir morfizma bulunmayabilir. *Türetilmiş kategori* bu tersleri ekler. Nesneleri komplekslerdir ve $X$'ten $Y$'ye bir morfizma, birincisi bir kuazi izomorfizma olan bir $X \leftarrow W \to Y$ ok çiftidir. Bölüm 11, böyle çiftlerden bir kategori yapan makineyi kurdu. Bu bölüm onu asiklik komplekslere uygular.

Sonuçta bir nesne ile çözülümleri izomorftur. $\operatorname{Ext}^n(A, B)$ grupları morfizma gruplarıdır, çarpımları bileşkedir ve kısa bir tam dizi bir üçgendir. Bunun bedeli, bir morfizmanın artık bir dönüşüm olmaması ve kohomolojinin bazı morfizmaları görmemesidir. Bölümün büyük bir kısmı, buna rağmen nasıl hesap yapıldığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- türetilmiş kategorinin bir morfizmasının ne olduğunu söylemek ve ikisinin ne zaman eşit olduğuna karar vermek;
- $\operatorname{Ext}^n(A, B)$'yi bir morfizma grubu olarak bulmak ve bir genişlemenin morfizmasını işaretiyle yazmak;
- morfizmaları injektif ya da projektif nesnelerin kompleksleriyle, sınırsız kompleksler için de, hesaplamak;
- örneklerde, bir kompleksin, kaydırılmış kohomoloji nesnelerinin toplamı olup olmadığına karar vermek;
- türetilmiş bir kategorinin bir kalbini betimlemek ve mükemmel kompleksleri tanımak.

## Ön koşullar

Bölüm 1'den kompleksleri, kesmeleri ve Hom kompleksini, Bölüm 2'den koniyi bilmeniz gerekir. Bölüm 3'ten bir kompleksin çözülümü, Bölüm 5'ten $\operatorname{Ext}^n$ grupları ve genişlemelerin sınıfları gerekir. Bölüm 11 her kısımda, en çok da Verdier'nin bölümü ve homotopi kolimitleri kullanılır.

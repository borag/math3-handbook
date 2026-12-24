---
title: Notlar
source: content/F9-forcing/02-constructible-universe/notes.md
source_hash: "0dfa75d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Kurt Gödel 1938'de, seçim aksiyomunun ve genelleştirilmiş süreklilik hipotezinin diğer aksiyomlara göre tutarlı olduğunu duyurdu [@godel1938]. Tam ispatlar 1940'ta bir kitap olarak yayımlandı [@godel1940]. Gödel orada inşa edilebilir kümeleri, @exr:cstr-goedel-operations alıştırmasında olduğu gibi, sonlu sayıda işlemle kurar.

András Hajnal [@hajnal1956] ve Azriel Lévy [@levy1960a] verilen bir kümeye göre inşa edilebilirliği inceledi. John Myhill ve Dana Scott 1971'de ordinal tanımlanabilirlik üzerine bir makale yayımladı [@myhillscott1971]. Aynı yıl Kenneth McAloon bu kavram üzerine tutarlılık sonuçları ispatladı [@mcaloon1971] ve 1974'te, $\mathbf{HOD}$ tekrar tekrar oluşturulursa ne olduğunu inceledi [@mcaloon1974].

## Buradan nereye

Bölüm 3, $\mathbf{L}$'nin tanımlanabilir bir iyi sıralamasını bulur ve $\mathbf{L}$ içinde GCH'yi ispatlar. GCH'nin ispatı, Kısım 2.6'daki $\sigma$ cümlesini kullanır. Bölüm 4'teki zorlama modelleri çoğu zaman bir $\mathbf{V} = \mathbf{L}$ modelinden başlar. Kısım 6.8, seçim aksiyomunun sağlanmadığı bir model için Kısım 2.8'deki ordinalli adlar fikrini kullanır ve Bölüm 11, $\mathbf{L}(\mathbb{R})$'yi inceler. Büyük kardinaller üzerine olan F16 cildi, $\mathbf{L}$'den daha büyük olan iç modelleri ele alır.

## Başka kitaplar

[@kunen2011, Kısım II.6] ve [@jech2003, Bölüm 13] inşa edilebilir evreni ele alır; Jech'in bölümü ordinal tanımlanabilir kümeleri de ele alır. [@devlin1984, Bölüm II] kitabı $\mathbf{L}$'yi daha ayrıntılı inceler ve kitabın sonraki bölümleri çok daha ileri gider.

Mathlib'de tanımlanabilir kümeler `Set.Definable` ve `Set.Definable₁` olarak, $V_\alpha$ aşamaları da `ZFSet.vonNeumann` olarak vardır [@mathlib2026]. $L_\alpha$'nın Lean'deki bir tanımı bu ikisinden başlayabilir.

---
title: Notlar
source: content/F9-forcing/04-forcing-posets/notes.md
source_hash: "7e40f36b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Cohen zorlamayı 1963'te buldu [@cohen1963; @cohen1964]. Sayılabilir bir modelle başladı ve yeni küme hakkındaki her önermeyi karara bağlayan, gittikçe daha güçlü sonlu koşullardan oluşan bir dizi kurdu. Robert Solovay aynı yıl, yöntemin bağdaşmayan elemanları ve yoğun kümeleri olan her kısmi sıralama için işlediğini gördü. Daha sonra jenerik filtreleri kullandı; bu fikir Azriel Lévy'ye atfedilir [@kanamori2008]. Joseph Shoenfield zorlamayı bu biçimde 1967'de Los Angeles'taki bir konferansta sundu [@shoenfield1971] ve kitapların çoğu onu izler.

Helena Rasiowa ile Roman Sikorski'nin lemması daha eskidir. Bu lemma, onların 1950'de mantığın tamlık teoremi için verdikleri ispattan gelir [@rasiowasikorski1950]. 1965'te Solovay, bir tam Boole cebirinin elemanlarını önermelerin değerleri olarak kullanmayı düşündü. Dana Scott bunun düzenli açık kümelerin cebiri olduğuna dikkat çekti ve yöntemi her ikisi de geliştirdi [@kanamori2008; @scott1967]. Petr Vopěnka ve Prag'daki semineri benzer bir yaklaşım geliştirdi [@kanamori2008].

## Buradan nereye

Bölüm 5, $M[G]$ genişlemesinin elemanlarına adlar verir ve $G$ hakkındaki her doğru önermenin bir $p \in G$ tarafından güvence altına alındığını ispatlar. Bölüm 6, $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ kısmi sıralı kümesini süreklilik hipotezine karşı kullanır. Bölüm 8, kısmi sıralı kümeleri çarpımlarla birleştirir ve $\operatorname{Fn}(I, J, \kappa)$ kısmi sıralı kümesini daha büyük $\kappa$ için kullanır. Kısım 9.2, sayılabilir sayıdakinden fazla sayıda yoğun kümeyle kesişen bir filtre ister.

## Başka kitaplar

[@kunen2011, Bölüm III ve IV] ve [@jech2003, Bölüm 14] aynı konuları işler; Jech, Boole cebirlerine daha çok yer verir. [@weaver2014], başka alanlardan matematikçiler için kısa bir giriştir.

Mathlib'de Rasiowa ve Sikorski'nin lemması `Order.idealOfCofinals` olarak, `Order.cofinal_meets_idealOfCofinals` ile birlikte bulunur; bir Heyting cebirinin $\neg \neg a = a$ koşulunu sağlayan elemanları ise `Heyting.Regular` olarak bulunur [@mathlib2026].

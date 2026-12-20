---
title: Notlar
source: content/A3-groups/01-symmetries/notes.md
source_hash: "000ff32f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gruplar, tanımlanmadan çok önce kullanılıyordu. Kleiner'in derlemesi [@kleiner1986] fikrin kökünü dört kaynağa götürür. Bunlar köklerin permütasyonlarıyla denklemler teorisi, $n$ modülündeki kalanlarla sayılar teorisi, hareketler ve simetrilerle geometri ve analizdir. Bu alanların her birinde gruplar somut nesnelerin kümeleriydi: permütasyonlar, kalanlar ya da dönüşümler. Bu bölümün aksiyomları daha sonra geldi. Matematikçiler aynı kuralların dört yerde de geçerli olduğunu görünce bu aksiyomlara ulaştılar.

Arthur Cayley, 1854'te grubun ilk soyut tanımını verdi [@cayley1854]. Onun grubu, bir çarpımı olan bir semboller kümesidir ve bu kümede herhangi iki sembolün çarpımı yine kümenin bir sembolüdür. Çarpımları kare bir tabloda yazdı. Bunlar ilk Cayley tablolarıdır. Mertebesi 4 olan iki grup olduğunu buldu ve mertebesi 6 olan tam iki grup bulunduğunu gösterdi. Bu sonuçlar @exr:grp-cayley-1854 alıştırmasındadır.

İngilizcedeki “abelian” (değişmeli) sıfatı, Norveçli matematikçi Niels Henrik Abel'in adından gelir. Felix Klein, 1884 tarihli ikozahedron derslerinde [@klein1884], mertebesi 2 olan üç elemanı bulunan 4 mertebeli gruba Vierergruppe, yani dörtlü grup adını verdi. $V_4$ içindeki $V$ harfi bu addan gelir.

## Buradan nereye

Bölüm 2, bir grubun kendileri de grup olan alt kümelerini inceler ve Lagrange teoremini ispatlar: bir elemanın mertebesi grubun mertebesini böler. Bölüm 3, izomorfizmaları homomorfizmalara genişletir. Bunlar @eq:grp-hom-rule kuralını sağlayan ve bire bir örten olması gerekmeyen dönüşümlerdir. Bu bölüm $\mathbb{Z}$'den $\mathbb{Z}/n$ bölüm grubunu kurar. Bölüm 4, grupların kümeler üzerinde etki etmesini sağlar, yörüngeleri sayar ve küpün dönmelerini bir yüzden başlayarak sayar. Bölüm 6, simetrik gruplara ve Rubik küpüne döner. Bölüm 12, mertebesi en çok 15 olan bütün grupları listeler. Bu bölümün `perm` ve `cayley` paketleri Bölüm 2, 4, 6, 10 ve 12'de yeniden karşımıza çıkar. Bu cildin dışında, halkalar cildi, iki işlemiyle birlikte $\mathbb{Z}/n$'den başlar ve klasik geometri cildi düzlemin ve uzayın simetri gruplarını inceler.

## Başka kitaplar

[@armstrong1988, Bölüm 1 ile 7 arası], bizim gibi, katı cisimlerin ve çokgenlerin simetrilerinden başlar. Aksiyomları, dihedral grupları, permütasyonları ve izomorfizmaları pek çok resimle işler. [@rotman1995, Bölüm 1], aksiyomları, permütasyonları, izomorfizmaları ve ilk örnekleri daha hızlı bir tempoyla, özlü biçimde verir.

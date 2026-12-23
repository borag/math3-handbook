---
title: "Notlar"
source: content/T5-local-fields/09-witt-vectors/notes.md
source_hash: "cf92a920"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hasse ve Schmidt 1934'te, ayrık değerlemeli bir tam cismin kalan sınıfı cismine nasıl bağlı olduğunu sordu [@hasseschmidt1934]. 1936'da Teichmüller bu soru için çarpımsal temsilcileri kullandı [@teichmuller1936]. Bir yıl sonra Witt bu bölümün polinomlarını yayımladı [@witt1937b]. Makalesinde iki uygulama da vardır: karakteristiği $0$ ve kalan sınıfı cismi mükemmel olan tam cisimler ve $p$ karakteristiğinde derecesi $p^n$ olan devirli genişlemeler. @lem:lwit-dwork Dwork'a aittir. @thm:lwit-integral teoreminin ispatını kısaltır.

2021'de Commelin ve Lewis, Lean'deki biçimsel Witt vektörleri teorilerini betimledi [@commelinlewis2021]. Biçimsel bir ispat, bir polinom halkasına yükseltmeyi sessizce geçemez, dolayısıyla bu adım için taktikler yazdılar. Scholze'nin 2012 tarihli perfektoid uzaylar teorisi, @sec:lwit-view kısmındaki eğmelerin modern bir kullanımıdır [@scholze2012].

## Buradan nereye

Bölüm 10, yerel cisimlerin değişmeli genişlemelerini betimler ve $p$ karakteristiğinde @thm:lwit-artin-schreier teoreminin genişlemeleri bunların arasındadır. @sec:lwit-view kısmının teorisi T14'tedir: eğme işlemi, $W(R)$ halkası ve onun $\theta$ dönüşümü. Bütün asallar için birden işe yarayan Witt vektörleri de vardır. Onların hayalet bileşenleri, $p$'nin kuvvetleri yerine bütün doğal sayılara aittir ve bunları [@hazewinkel2009] ele alır.

## Başka kitaplar

$W(A)$ halkası ve tam halkaların sınıflandırması, kısa bir biçimde [@serre1979, Bölüm II, Kısım 5 ve 6] içindedir. [@neukirch1999, Bölüm II, Kısım 4] alıştırmaları teoriyi adım adım geliştirir. Başka birçok kuruluşu da içeren uzun bir derleme [@hazewinkel2009]'dur.

Mathlib'de her değişmeli $R$ halkası için `WittVector p R` halkası vardır [@mathlib2026]. `wittStructureInt_existsUnique` teoremi @thm:lwit-integral teoremidir. $FV = p$ ve $VF = p$ kuralları `WittVector.frobenius_verschiebung` ve `WittVector.verschiebung_frobenius`'tur; `WittVector.equiv` ise $W(\mathbb{F}_p) \cong \mathbb{Z}_p$ izomorfizmasıdır. Mükemmel bir cisim için ayrık değerleme halkası `WittVector.isDiscreteValuationRing`'dir. $\theta$ dönüşümü `WittVector.fontaineTheta`'dır. @thm:lwit-mixed ve @thm:lwit-artin-schreier, bu el kitabının Lean metni için yapılmayı bekleyen işlerdir.

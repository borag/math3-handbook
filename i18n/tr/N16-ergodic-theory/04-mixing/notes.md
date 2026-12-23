---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/04-mixing/notes.md
source_hash: "8893cf12"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Koopman ve von Neumann 1932'de, özfonksiyonları yalnızca sabitler olan sistemleri inceledi ve bu durumda korelasyonların seyrek bir zaman kümesi dışında yakınsadığını buldu [@koopmanvonneumann1932]. Halmos 1943'te kompakt grupların otomorfizmalarını ele aldı; bu sınıf tersinir simit dönüşümlerini içerir [@halmos1943]. 1944'te genel bir dönüşümün zayıf karıştırıcı olduğunu ispatladı [@halmos1944]. Makalesinin başlığı “karıştırma” (mixing) der, ama Halmos zayıf karıştırmayı kasteder. Rokhlin 1948'de genel bir dönüşümün karıştırıcı olmadığını ispatladı [@rokhlin1948]. Demek ki Chacon 1969'da aralık yığınlarından böyle birkaç dönüşüm kurmadan [@chacon1969] çok önce, karıştırıcı olmayan zayıf karıştırıcı dönüşümler var olmak zorundaydı.

@prop:wmx-renyi, Rényi'nin karıştırıcı küme dizileri üzerine 1958 tarihli makalesindedir [@renyi1958]. @lem:wmx-van-der-corput lemmasının düşüncesi van der Corput'un $1$ modülünde sayılar üzerine çalışmasından gelir [@vandercorput1931]. Furstenberg, birkaç kuvvet boyunca ortalamaları 1977'de Szemerédi teoreminin kendi ispatında kullandı [@furstenberg1977].

Sinai 1970'te engelleri olan bilardoların ergodik olduğunu ispatladı [@sinai1970] ve Bunimovich bunu stadyum için 1979 tarihli bir makalede ispatladı [@bunimovich1979].

## Buradan nereye

Karıştırmanın topolojik biçimi N10'un Kısım 8.4'ündedir ve kompakt operatörler N7'nin Bölüm 9 ve 10'undadır. Bölüm 7, öbür uçtaki, özfonksiyonların $L^2$'yi gerdiği sistemleri inceler. Bölüm 8 örneklerin entropisini hesaplar. Bölüm 11, Szemerédi teoreminin ispatında iki ucu birleştirir ve @thm:wmx-multiple teoremini kullanır.

## Başka kitaplar

Einsiedler ve Ward karıştırmayı ve zayıf karıştırmayı Bölüm 2'de, Szemerédi teoremini Bölüm 7'de ele alır [@einsiedler2011]. Walters zayıf karıştırmanın biçimlerini Bölüm 1'de ele alır [@walters1982]. Petersen'de temel olgular Bölüm 2'de, tekrarlama üzerine daha fazlası Bölüm 4'tedir [@petersen1983]. Birkaç kuvvet boyunca ortalamalar Furstenberg'in kitabının Bölüm 4'ündedir [@furstenberg1981].

Mathlib'de çemberin ergodik $x \mapsto nx$ dönüşümleri `AddCircle.ergodic_nsmul` adıyla vardır; bu, $n > 1$ tam sayıları için boyut $1$'de @thm:wmx-toral teoremidir [@mathlib2026].

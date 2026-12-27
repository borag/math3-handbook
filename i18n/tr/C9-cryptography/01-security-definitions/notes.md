---
title: Notlar
source: content/C9-cryptography/01-security-definitions/notes.md
source_hash: "dbd18e3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paris'te bir dil öğretmeni olan Kerckhoffs, iki makalesini 1883'te bir Fransız askerî dergisinde yayımladı [@kerckhoffs1883]. Çakışma indeksi Friedman'a aittir; Friedman onu yaklaşık 1920'den itibaren kullandı. Vernam, makinesini telefon şirketi AT&T'de yaptı ve 1926'da anlattı [@vernam1926]. Shannon mükemmel gizliliği tanımladı, @thm:secd-shannon ile verilen sonucu ispatladı ve teklik uzaklığını ortaya koydu [@shannon1949c]. Onun saldırganının süresi üzerinde hiçbir sınır yoktur. Goldwasser ve Micali, anlamsal güvenliği verimli saldırganlara karşı tanımladı. Böyle hiçbir saldırganın iki mesajı birbirinden ayırt edemediği durumda, rastgele seçimler yapan şifreleme için bu güvenliği ispatladılar [@goldwassermicali1984].

## Buradan nereye

Bölüm 2 kısa anahtarlardan uzun tek kullanımlık anahtarlar kurar ve oradaki ispatların birkaçı @thm:secd-hybrid sonucunu kullanır. Bölüm 3 saldırgana birçok şifreli metin verir, Bölüm 4 ise saldırganın bunları değiştirmesine izin verir. Bölüm 5 saldırgana şifreleme anahtarını verir. @def:secd-semantic içindeki simülatör Bölüm 9'da geri döner; orada bir ispat, iddiasından başka hiçbir şey göstermemelidir.

## Başka kitaplar

[@katzlindell2020, Bölüm 1-3] aynı konuları daha yavaş bir tempoyla işler. [@bonehshoup2023, Bölüm 2 ve 3] her sonucu kesin avantajlarla ifade eder ve birçok alıştırma içerir. [@goldreich2001, Bölüm 1 ve 3] verimli algoritmaları, hesaplamalı ayırt edilemezliği ve hibrit argümanı ele alır.

---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/07-spectral-theory/notes.md
source_hash: "ec4cb71f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Koopman 1931'de bir akışı, üniter operatörlerin bir grubuna dönüştürdü [@koopman1931]. Bir yıl sonra o ve von Neumann, zayıf karıştırmayı özdeğerlerin yokluğuyla betimledi [@koopmanvonneumann1932]. Halmos ve von Neumann, @thm:kpm-halmos-von-neumann teoremini 1942'de ispatladı [@halmosvonneumann1942]. Herglotz, @thm:kpm-herglotz teoremini 1911'de, gerçek kısmı pozitif olan kuvvet serileri için buldu [@herglotz1911]. @thm:kpm-wiener için Wiener'in kitabına bakın [@wiener1933].

Wiener 1927'de bir dizinin spektrumunu korelasyonları yoluyla inceledi [@wiener1927]. Aynı makalenin ikinci kısmında Mahler, $2$ tabanındaki 1'lerin sayısının paritesinin dizisini ele aldı ve @eq:kpm-morse-rules kurallarını buldu [@mahler1927]. Wiener ve Wintner 1938'de, katsayıları $0$'a yakınsayan tekil ölçüler kurdu [@wienerwintner1938]. Kakutani 1967'de Thue-Morse türünden dizilerin kaydırmalarını inceledi [@kakutani1967].

## Buradan nereye

Bölüm 8, operatörleri aynı olan sistemleri ayıran entropiyi tanımlar. Bölüm 9 izomorfizmaları, Bölüm 10 daha genel türden çarpanları inceler. Herglotz teoremi N8'de yeniden ele alınır. Bütün sınırlı normal operatörler için spektral teorem N12'de, kompakt grupların karakterleri N13'tedir. Spektral ölçüsü olan rastgele süreçler için P4'e bakın.

$\sigma_f$ ölçüsünün yoğunluğu olmayan bir $f$ fonksiyonu bulunan karıştırıcı sistemler de vardır, örneğin bazı Gauss sistemleri. Bir Gauss sistemi, çember üzerindeki simetrik bir ölçüden yapılır. Cornfeld, Fomin ve Sinai'nin kitabında Bölüm 14'e bakın [@cornfeld1982].

## Başka kitaplar

Halmos'un dersleri konu üzerine kısa ve erken bir kitaptır [@halmos1956]. Walters spektral izomorfizmayı Bölüm 2'de, ayrık spektrumu Bölüm 3'te işler [@walters1982]; Cornfeld, Fomin ve Sinai'nin kitabında ise spektrumlar üzerine bütün bir kesim vardır [@cornfeld1982]. Queffélec'in kitabı yerine koymalar üzerinedir [@queffelec2010]. Einsiedler ve Ward'a [@einsiedler2011] ve Petersen'e [@petersen1983] de bakın.

Mathlib'de $U_T$ operatörü, `MeasureTheory.Lp.compMeasurePreservingₗᵢ` izometrisi olarak vardır [@mathlib2026].

---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/03-ergodic-theorems/notes.md
source_hash: "0f63eb5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Von Neumann, Ekim 1931'de Birkhoff'a ortalamaların ortalamada yakınsadığını söyledi. Birkhoff noktasal teoremini 1 Aralık'ta National Academy'nin Proceedings dergisine gönderdi ve teorem o ay yayımlandı [@birkhoff1931]. Von Neumann'ın makalesi Ocak 1932'de bunu izledi [@vonneumann1932a]. Birkhoff ve Koopman kısa süre sonra, von Neumann'ın sonucunun daha önce bulunan sonuç olduğunu belirtti. Hikâyeyi Moore anlatır [@moore2015].

Hopf, konu üzerine erken bir kitap yazdı [@hopf1937]. 1954'te maksimal teoremi sırayı koruyan operatörler için ispatladı [@hopf1954] ve Garsia, @thm:bkh-maximal teoreminin kısa ispatını 1965'te buldu [@garsia1965]. Khinchin, @thm:bkh-khinchin teoremini akışlar için ispatladı [@khinchin1934].

Borel, normal sayıları 1909'da [@borel1909], henüz bir ergodik teorem yokken inceledi. Furstenberg ve Kesten, rastgele matrislerin çarpımlarını 1960'ta ele aldı [@furstenbergkesten1960]. Kingman'ın 1968 tarihli teoremi, rastgele bir ortamdaki bir akışkanın bir modeli için yapıldı ve onların teoremini içerir [@kingman1968].

Bourgain, $p > 1$ olmak üzere $f \in L^p$ için $\frac1N \sum_{n<N} f(T^{n^2}x)$ ortalamalarının hemen her yerde yakınsadığını ispatladı [@bourgain1989].

## Buradan nereye

Bölüm 4 ortalamaların yerine terimlerin kendilerini koyar ve karıştırmayı sorar. Bölüm 6, @thm:bkh-birkhoff teoremini sürekli kesirlere uygular; Bölüm 8 entropiyi @lem:bkh-fekete ile tanımlar. Bölüm 10 bir sistemi ergodik parçalara keser ve Bölüm 11, $T$'nin birkaç kuvveti üzerinden ortalamaları inceler. Oseledets teoremi planlanan N42 cildindedir ve Bourgain'in teoremi N37'nin konusudur.

@cor:bkh-strong-law ispatı, P3'ün Bölüm 4 ve 11'indekilerden sonra bu el kitabındaki üçüncü ispattır. N13'ün Bölüm 1'indeki doğan güneş lemmasının resmi @fig:bkh-maximal içindekiyle aynıdır.

## Başka kitaplar

Einsiedler ve Ward teoremleri Bölüm 2'de ispatlar [@einsiedler2011], Petersen ise kitabının Bölüm 2'sinde [@petersen1983]. Walters da onları ispatlar [@walters1982]. Krengel'in kitabı yalnızca ergodik teoremler üzerinedir [@krengel1985].

Mathlib'de @thm:bkh-von-neumann `ContinuousLinearMap.tendsto_birkhoffAverage_orthogonalProjection`, @thm:bkh-maximal `setIntegral_support_birkhoffMax_nonneg` ve gerçek sayılar için @lem:bkh-fekete `Subadditive.tendsto_lim` adıyla vardır [@mathlib2026].

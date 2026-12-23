---
title: "Notlar"
source: content/N11-elliptic-equations/12-elliptic-systems/notes.md
source_hash: "12ada390"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Elastisite denklemleri bu kitabın teorisinden daha eskidir. Navier, Cauchy ve Lamé onları on dokuzuncu yüzyılın ilk yarısında kurdu. 1909 dolaylarında Korn, elastisitenin sınır değer problemlerini inceledi ve onun adını taşıyan eşitsizliği ispatladı [@korn1909]. Eşitsizliğin çeşitli biçimleri ve birçok ispatı vardır ve en iyi sabitler yalnızca birkaç bölge için bilinir [@horgan1995].

Eliptikliğin iki koşulu varyasyonlar hesabından gelir; orada bir integralin ikinci türevine aittirler. Legendre tek bir değişkeni inceledi. Hadamard, rankı $1$ olan matrisler üzerine koşulu dalgalar üzerine çalışmasında buldu. 1947'de Van Hove, sabit katsayılar için bu koşulun yeterli olduğunu ispatladı [@vanhove1947]. Gårding'in 1953 tarihli makalesi, katsayıları değişken olan, herhangi bir çift mertebeden denklemleri ele alır [@garding1953].

Morrey'nin düzlem üzerine 1938 tarihli teoremi baştan beri birkaç bilinmeyen fonksiyon için ispatlanmıştı [@morrey1938]. De Giorgi'nin 1957'deki teoreminden [@degiorgi1957] sonra, daha yüksek boyutlardaki sistemler için soru açıktı. 1968'de bir İtalyan dergisinin tek bir cildinde iki olumsuz yanıt vardı. Biri, De Giorgi'nin üç sayfalık bir makaledeki doğrusal sistemidir [@degiorgi1968]. Öteki, Giusti ve Miranda'nın pürüzsüz katsayılı sistemidir [@giustimiranda1968]. Aynı yıl, hâlâ doğru olanı, küçük bir kümenin dışındaki düzenliliği gösterdiler [@giustimiranda1968b]. Çözümün neredeyse düz olduğu küçük yuvarlara bakma fikri, De Giorgi ve Almgren'in onu kullandığı minimal yüzeyler teorisinden geldi.

Schoen ve Uhlenbeck yöntemi 1982'de harmonik dönüşümlere taşıdı [@schoenuhlenbeck1982]. Sonra $\frac{x}{|x|}$ dönüşümü sıvı kristallerdeki kusurların bir modeli olarak incelendi [@breziscoronlieb1986].

## Buradan nereye

N17, vektör değerli fonksiyonlar için $\int G(\nabla v) \, dx$ integrallerini ele alır. Orada dışbükey $G$ fonksiyonları fazla özeldir, çünkü elastik bir cisim bükülebilir. Doğru koşul daha zayıftır ve ikinci dereceden $G$ için, @sec:esy-ellipticity kısmındaki, rankı $1$ olan matrisler üzerine koşuldur. Kısmi düzenlilik bu integraller için de geçerlidir.

Bu, kitabın son bölümüdür. Enerji, sabit katsayılarla karşılaştırma ve küçük yuvarlar üzerinde yineleme, bilinmeyenlerin her sayısı için işler. Maksimum ilkesi ve düzey kümeleri, bir tek denklem için daha güçlü teoremler verir.

## Başka kitaplar

[@giaquinta1983] bu bölümün konusundaki klasik kitaptır: Bölüm II düzenlilik problemini tanıtır, Bölüm IV ve VI kısmi düzenliliğin iki ispatını içerir. [@hanlin2011, Kısım 3.3] bir tek denklem için sabit katsayılarla karşılaştırmayı içerir. [@evans2010, Kısım 8.1] gradyanın integralleri için determinantın rolünü açıklar.

Mathlib, Lax-Milgram teoremini içerir, ama bu bölümün hiçbir teoremini içermez [@mathlib2026]. @exr:esy-lean-exponent yalnızca De Giorgi'nin üssünün cebirini ister.

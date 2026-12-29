---
title: Notlar
source: content/F13-proof-theory/04-gentzen/notes.md
source_hash: "0ef2db0b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

G. Gentzen aritmetik için ilk tutarlılık ispatını 1936'da [@gentzen1936], ikincisini 1938'de verdi [@gentzen1938]. İkincisi sekuent hesabındaki sonlu türetimlerle çalışır ve onları adım adım değiştirir (@exr:gent-finite-derivations). 1943'te, aritmetiğin $\varepsilon_0$'ın altındaki her ordinale kadar sonlu ötesi tümevarımı ispatladığını Gentzen sıçramasıyla gösterdi ve bunun daha ileri gitmediğini ikinci eksiklik teoremi olmadan gösterdi [@gentzen1943]. W. Ackermann 1940'ta Hilbert'in yerine koyma yöntemiyle başka bir tutarlılık ispatı buldu [@ackermann1940]. Bu ispat aynı ordinalleri kullanır.

K. Schütte, tümevarımın yerine sonsuz sayıda öncülü olan kuralı koydu ve sonsuz dallı türetimlere ordinaller verdi [@schutte1950]. Kısım 4.3'teki, sonlu formül kümeleriyle çalışan tek yanlı hesap W. Tait'i izler [@tait1968]. G. Mints, sonsuz dallı türetimlerde kesmelerin elenmesini, sonucunu adım adım yazan ve öncülünü yineleyen bir kuralı olan bir işlem olarak betimledi [@mints1978]. W. Buchholz, sonlu adlarla çalışılırsa Gentzen'in ikinci ispatının adımlarının bu işlemden çıktığını gösterdi [@buchholz1997]. Kısım 4.8 onun makalesini izler.

Gentzen'in ispatına yöneltilen eski bir itiraz, $\varepsilon_0$'a kadar tümevarımın $\mathsf{PA}$'da ispatlanabilir olmadığı, dolayısıyla ispatın $\mathsf{PA}$'nın vermediği bir şeyi varsaydığıdır. Bu doğrudur ve ikinci eksiklik teoremi bunun böyle olması gerektiğini söyler. Ama ispatın geri kalanı $\mathsf{PA}$'dan çok daha azını gerektirir. Kısım 4.8, yalnızca niceleyicisiz formüller için tümevarımı olan $\mathsf{PRA}$'yı ve tek bir hesaplanabilir fonksiyon hakkında tek bir cümleyi kullanır.

Bir ordinalin bir teori hakkında ne söylediğini G. Kreisel [@kreisel1968], sonra da M. Rathjen [@rathjen1999] tartıştı. A. Bryce ile R. Goré'nin Şubat 2026 tarihli bir taslağı, Gentzen'in ispatının bir ispat yardımcısının kontrol ettiği bir biçimini betimler [@brycegore2026]. Taslak hakem denetiminden geçmemiştir ve bu bölümdeki hiçbir ispat ona dayanmaz.

## Buradan nereye

Kısım 4.8'deki, adlar arasındaki yürüyüşler sonlu sayıda adımdan sonra biter. Bölüm 5 kaç adım olduğunu sorar ve tam olduğu $\mathsf{PA}$'da ispatlanabilen her hesaplanabilir fonksiyon için bir sınır elde eder. Bölüm 6, sayılar ve sonlu kümeler hakkında, böyle bir iniş ilkesini gerektirdikleri için $\mathsf{PA}$'nın ispatlamadığı önermeler bulur. Bölüm 11, bu bölümün işini sayı kümelerinin teorileri için, $\varepsilon_0$'ın yerinde $\Gamma_0$ ordinaliyle yeniden yapar. Orada formüllerin rankları da ordinaldir. Bölüm 12 bunun ötesinde ne olduğuna bakar.

## Başka kitaplar

Schwichtenberg'in makalesi [@schwichtenberg1977], Kısım 4.3-4.7'nin sonuçlarını birkaç sayfada verir. Pohlers'in kitabı [@pohlers2009] sonsuz dallı türetimleri ve sınırlılık teoremini uzun uzun işler ve daha büyük ordinallere geçer. Takeuti'nin kitabının [@takeuti1987] Bölüm 2'sinde Gentzen'in 1938 tarihli ispatı bütün ayrıntılarıyla vardır. Schwichtenberg ile Wainer'ın kitabı [@schwichtenbergwainer2012] ordinalli aritmetiği hesaplanabilir fonksiyonlar açısından ele alır.

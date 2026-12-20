---
title: Notlar
source: content/A4-rings/03-domains-fractions/notes.md
source_hash: "2891622a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir $p$ asalı modülünde $(a + b)^p \equiv a^p + b^p$ kuralı eskidir. Gauss, *Disquisitiones Arithmeticae* kitabının 51. maddesinde $(a + b + c + \cdots)^p \equiv a^p + b^p + c^p + \cdots \pmod p$ olduğunu ispatladı ve Fermat teoremini bundan çıkardı [@gauss1801]. @exr:idom-gauss-fermat onun ispatını izler. @sec:idom-frobenius içindeki Frobenius dönüşümü aynı kuraldır, yalnızca bir halka homomorfizması olarak okunur.

$a + b\sqrt d$ elemanının normu daha da eskidir. Brahmagupta, @exr:idom-norm-mult içindeki özdeşliği yedinci yüzyılda biliyordu ve $x^2 - dy^2 = \pm 1$ denkleminin eski çözümlerinden yeni çözümler üretmek için kullanıyordu. Fermat, 1657'de $d = 61$ durumunu bir meydan okuma olarak ortaya koydu. Lagrange ise bir çözümün her zaman var olduğunun yayımlanmış ilk ispatını verdi [@lenstra2002]. Bu bölümün diliyle bunlar, $\mathbb{Z}[\sqrt d]$ halkasının tersinir elemanları hakkında sorulardır.

$\mathbb{Z}[\sqrt{-5}]$ gibi cebirsel tam sayı halkaları on dokuzuncu yüzyılda sayılar teorisinden doğdu. Kummer, bazılarında tek türlü çarpanlamanın bozulduğunu buldu ve bunu ideal sayılarla onardı. Dedekind ideal sayıların yerine idealleri koydu [@kleiner1998]. Açılıştaki $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ örneği, bu durumun alışılmış ilk örneğidir.

Steinitz, 1910'da cisimlerin ilk soyut teorisini yazdı [@steinitz1910]. Karakteristik ile asal cisim kavramlarını tanımladı ve her cismin ya $\mathbb{Q}$'yu ya da bir $\mathbb{F}_p$'yi içerdiğini gösterdi.

## Buradan nereye

Bölüm 4, bir tamlık bölgesindeki bir elemanın asallara yalnızca tek yoldan ne zaman çarpanlarına ayrıldığını sorar. Norm ve `quadint` paketini kullanarak $\mathbb{Z}[i]$ halkasında tek türlü çarpanlamanın olduğunu, $\mathbb{Z}[\sqrt{-5}]$ halkasında ise olmadığını gösterir. Bölüm 5, $R[x]$ ile $(\operatorname{Frac} R)[x]$ içindeki çarpanlamaları karşılaştıran Gauss lemmasını ispatlar. Böylece bu bölümdeki kesirler cismi, bir problemi $\mathbb{Z}[x]$ halkasından $\mathbb{Q}[x]$ halkasına taşıyan araçtır.

Frobenius dönüşümü A5'te geri döner. Orada her sonlu cismin bir otomorfizmasıdır ve $\mathbb{F}_{p^n}$ cisminin $\mathbb{F}_p$ üzerindeki Galois grubunu üretir. @sec:idom-localization içindeki kesirler halkaları, A7'de bütün değişmeli halkalar ve modüller için geliştirilen yerelleştirmenin başlangıcıdır.

## Başka kitaplar

[@dummitfoote2004, Kısım 7.5], değişmeli bir $R$ halkası ve sıfır bölen olmayan elemanlardan oluşan çarpımsal bir $D$ kümesi için $D^{-1}R$ kesirler halkalarını kurar ve @exr:idom-universal-localization alıştırmasının istediği evrensel özelliği ispatlar. Bir tamlık bölgesinin kesirler cismi bunun başlıca örneğidir. [@dummitfoote2004, Kısım 7.1], tamlık bölgelerini tanımlar ve sonlu bir tamlık bölgesinin cisim olduğunu ispatlar.

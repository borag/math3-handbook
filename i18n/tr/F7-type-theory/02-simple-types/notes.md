---
title: Notlar
source: content/F7-type-theory/02-simple-types/notes.md
source_hash: "1396ccae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

1932 tarihli λ-hesabı bir mantık olarak tasarlanmıştı [@church1932], ancak Kleene ve Rosser onun tutarsız olduğunu ispatladı [@kleenerosser1935]. Church'ün 1940 tarihli cevabı basit tipler teorisi oldu. Bu teoride her değişken bir tip taşır ve bir fonksiyon yalnızca tanım kümesindeki bir argümana uygulanabilir [@church1940]. Onun terimleri, yüksek mertebeden mantığın mantıksal sabitleri eklenmiş hâliyle, @sec:stlc-rules kısmındaki Church biçimindeki terimlerdir. Curry 1934'te kombinatörlere tip vermişti ve $K$ ile $S$'nin tiplerinin koşullu önerme mantığının aksiyomları olduğunu görmüştü [@curry1934]. Onun tipleri, @sec:stlc-rules kısmında adını taşıyan biçimde, tipsiz terimlere atanır. Curry ve Feys bu fonksiyonellik teorisini incelemelerinde geliştirir [@curry1958].

Robinson, @sec:stlc-inference içindeki birleştirme algoritmasını 1965'te, birinci mertebeden mantıkta rezolüsyonla (resolution) yapılan ispatlar için buldu [@robinson1965]. Hindley onu kombinatorik mantığın tiplerine uyguladı ve tiplenebilen her terimin bir esas tipi olduğunu ispatladı [@hindley1969]. Milner aynı algoritmayı ML dili için buldu ve $\operatorname{let}$ yapısını ekledi [@milner1978]. Damas ile Milner 1982'de W algoritmasının esas tipleri bulduğunu ispatladı [@damasmilner1982].

@sec:stlc-weak içindeki zayıf normalleşme ispatı, Turing'in yayımlamadığı bir notunda yer alır ve Gandy onu 1980'de yayımladı [@gandy1980turing]. Tait, @sec:stlc-tait içindeki indirgenebilir terimleri 1967'de Gödel'in T sistemi için ortaya koydu [@tait1967]. Girard yöntemi 1971'de indirgenebilirlik adaylarıyla F sistemine genişletti [@girard1971] ve 1972 tarihli tezinde de aynısını yaptı. Lafont ve Taylor ile birlikte verdiği dersler, burada kullanılan, CR1'den CR3'e kadar olan özelliklerle verilen biçimi içerir [@girard1989]. Schwichtenberg, $N$ tipinde tanımlanabilen fonksiyonları 1975'te buldu [@schwichtenberg1975].

## Buradan nereye

Bölüm 3, bu bölümün tiplerini önermeler, tipli terimleri ise ispatlar olarak okur. $A \to B$ tipi koşullu önerme, çarpım tümel evetleme, toplam tikel evetleme olur ve bir β-adımı, doğal çıkarım ispatından bir dolambacın kaldırılması olur. O zaman @thm:stlc-strong-normalization her ispatın bir normal biçimi olduğunu söyler. @lem:stlc-closed-normal ve @exr:stlc-closed-normal içindeki kapalı normal terimler de bir önermenin normal ispatları olur. Bölüm 4, bir sekuent hesabı için kesme elemesini ispatlar. Bu, başka bir ispat biçimi için bir normalleşme teoremidir. Bölüm 5, bağlanabilen tip değişkenleri ekler. Bu, Girard'ın F sistemidir. Burada $\overline{2}$ için esas tip olan $(\alpha \to \alpha) \to \alpha \to \alpha$, bütün Church sayılarının tek tipi olan $\forall \alpha.(\alpha \to \alpha) \to \alpha \to \alpha$ olur. Bölüm 6, onun güçlü normalleşmesini Tait yönteminin Girard biçimiyle ispatlar. Bölüm 7 ve 8, tiplerin terimlere bağlı olmasına izin verir ve özyineleyicileriyle birlikte tümevarımsal tipleri ekler. T sistemi bunların en basit durumudur. Bölüm 12, tanımsal eşitliği indirgemeyle ve β'dan daha fazla kuralla kontrol eden Lean çekirdeğine geri döner.

## Başka kitaplar

[@hindley2008, Bölüm 10-12], Church ve Curry biçimlerindeki basit tipleri, λ-terimleri ve kombinatörler için ele alır ve @sec:stlc-inference içindeki esas tipleri verir. [@hindley2008, Ek A3] ise Tait yöntemiyle güçlü normalleşme ispatlarını içerir. [@girard1989], @sec:stlc-weak ve @sec:stlc-tait içindeki ispatların en kısa anlatımıdır: Bölüm 4 zayıf normalleşmeyi derecelerle, Bölüm 6 güçlü normalleşmeyi indirgenebilirlikle ispatlar, Bölüm 7 ise T sistemini ele alır. Barendregt'in tipsiz hesap üzerine kitabında [@barendregt1984] tipli λ-hesabı üzerine bir ek vardır.

Lean 4'ü de Moura ve Ullrich anlatır [@demoura2021]. Ayrıntılandırıcısı, kullanıcının bıraktığı tipleri @sec:stlc-inference içindeki türden bir birleştirmeyle doldurur ve çekirdeği sonucu Church biçiminde kontrol eder.

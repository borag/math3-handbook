---
title: Notlar
source: content/D11-olympiad-combinatorics/11-construction-proofs/notes.md
source_hash: "02582108"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Pisalı Leonardo, 1202 tarihli Liber Abaci adlı kitabında birim kesirler için açgözlü bir kural verdi. Bu kural, aynı iş için verdiği birkaç kuraldan biriydi [@sigler2002]. J. J. Sylvester, 1880'de @prop:cons-egyptian içindeki açgözlü kuralı ifade etti ve kuralın sona erdiğini ispatladı [@sylvester1880]. Paydaların hızlı büyümesine de baktı. @exr:cons-egyptian-code içindeki $\frac{35}{47}$ açılımı bu büyümeyi gösterir.

Bell Telephone Laboratories'ten F. Gray, 1947'de yansıtılmış kod için bir patent başvurusu yaptı ve patent 1953'te verildi [@gray1953]. M. H. Martin, @exr:cons-prefer-one içindeki kuralı 1934'te yayımladı [@martin1934]. Böylece @def:cons-de-bruijn içindeki diziler, adlarını almadan önce de biliniyordu. N. G. de Bruijn bu dizileri 1946'da kelimeler üzerindeki bir çizgeyle saydı, @thm:cons-de-bruijn içindeki gibi [@debruijn1946]. R. P. Stanley daha eski kaynağı bulduktan sonra, 1975'te de Bruijn, C. Flye Sainte-Marie'nin aynı sayıyı 1894'te bulduğunu yazdı [@debruijn1975]. Y. Caro, @exr:cons-caro-wei içindeki sınırı 1979 tarihli bir raporda buldu. V. K. Wei ise bu sınırı 1981 tarihli bir muhtırada bağımsız olarak buldu [@caro1979; @wei1981].

Adı konmuş beş problem Uluslararası Matematik Olimpiyatı'ndan gelir. 2014'te Cape Town'da yapılan 55. olimpiyatın 2. problemi @prop:cons-rooks içindeki barışçıl kaleler, 5. problemi ise @exr:cons-cape-town içindeki madenî paralardır [@imo2014]. @prop:cons-boxes içindeki altı kutu, 2010'da Astana'da yapılan 51. olimpiyatın 5. problemidir [@imo2010]. @exr:cons-fleas içindeki pireler ve @prop:cons-magician içindeki kartlar, 2000'de Taejon'da yapılan 41. olimpiyatın 3. ve 4. problemleridir [@imo2000]. @prop:cons-stones içindeki taşlar, 2018'de Cluj-Napoca'da yapılan 59. olimpiyatın 4. problemidir [@imo2018]. @prop:cons-japanese içindeki Japon üçgeni, 2023'te Chiba'da yapılan 64. olimpiyatın 5. problemidir [@imo2023]. Sınırının satır toplamlarıyla ispatı, E. Chen'in notlarını izler. Chen bu ispatı H. Ng'ye atfeder [@chen2023].

## Buradan nereye

D12, Algoritmalar, Bölüm 7'de açgözlü algoritmaları inceler ve bunların doğruluğunu değiştirme argümanlarıyla ispatlar. Bu, @exr:cons-coins-best içindeki yöntemdir. Kitap ayrıca bir algoritmanın harcadığı zamanı sınırlamak için araçlar verir. Bu bölüm, @prop:cons-boxes içinde bu konuyu bilerek görmezden geldi.

D3, Çizge Teorisi, Bölüm 9'da yönlü çizgeleri inceler ve Bölüm 10'da matris-ağaç teoremini ispatlar. Bu teoremin yönlü çizgeler için bir biçimi, $D_k$ gibi bir çizgenin Euler devrelerini sayar. Bu da @exr:cons-de-bruijn-count içindeki sayıyı verir.

Sonraki bölüm oyunlara döner. Kazanma stratejisi de bir yapıdır, @prop:cons-stones içinde olduğu gibi: bir oyuncu, öbür oyuncunun her hamlesine bir karşılık kurar.

## Başka kitaplar

[@engel1998], tümevarım ilkesi ve oyunlar üzerine bölümler içerir. Bu bölümlerde, cevabı kurulması gereken bir örnek olan birçok problem vardır. [@zeitz2017], küçük durumlardan bir cevabın nasıl tahmin edileceğini gösterir. Bu, bu bölümdeki her yapının ilk adımıdır.

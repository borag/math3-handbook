---
title: Notlar
source: content/T1-elementary-number-theory/01-integers-mod-n/notes.md
source_hash: "96331449"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Kalanlarla ilgili problemler eskidir. Üçüncü ile beşinci yüzyıllar arasından kalma bir Çin el kitabındaki Sunzi problemi, 3, 5 ve 7 modülünde verilen kalanları olan bir sayı ister. @sec:zn-computing kısmındaki Garner yöntemi bu problemi modülleri birer birer ele alarak çözer. Ama uzun süre bu tür her problem ortak bir dil olmadan, kendi başına çözüldü.

Bu dili Gauss 1801 tarihli *Disquisitiones Arithmeticae* adlı kitabında verdi [@gauss1801]. Kitabın ilk iki maddesinde modül sözcüğünü ve $\equiv$ işaretini getirdi. Kitabın ikinci kısmı birinci dereceden denklikleri ve bunların sistemlerini, @sec:zn-linear ve @sec:zn-crt kısımlarındaki sonuçlarla birlikte ele alır. Gauss 43. maddede, bir asal modülünde $m$ dereceli bir denkliğin en çok $m$ kökü olduğunu ispatladı ve bunu ilk bulanın Lagrange olduğunu söyledi. Teoremin bileşik modüller için geçersiz olduğunu da belirtti.

Wilson teoreminin, Weil'in anlattığı ilginç bir tarihi vardır [@weil1984]. Edward Waring teoremi 1770 tarihli *Meditationes Algebraicae* adlı kitabında ifade etti ve buluşu öğrencisi John Wilson'a mal etti, ama ikisinin de bir ispatı yoktu. Lagrange teoremi 1771'de iki polinomun katsayılarını karşılaştırarak ispatladı; @exr:zn-wilson-history alıştırmasındaki fikir budur. Gauss 76 ile 78. maddeler arasında bu hikâyeyi anlattı ve teoremi tersleri eşleyerek ispatladı. 78. maddede, herhangi bir $n$ modülündeki tersinir elemanların çarpımıyla ilgili @exr:zn-gauss-product alıştırmasındaki sonucu ifade etti.

Kurt Hensel $p$-adik sayıları 1897'de ortaya koydu [@hensel1897]. Bir sayıyı bir asalın kuvvetleri cinsinden $a_0 + a_1 p + a_2 p^2 + \dots$ serisi olarak yazdı ve basamaklarını, @fig:zn-hensel-tree içindeki resimde olduğu gibi, birer birer buldu. @thm:zn-hensel teoremindeki yükseltme bu inşanın bir adımıdır ve $p$-adik sayılar için olan sonuç onun adını taşır.

Harvey Garner 1959'da, bir tam sayıyı aralarında asal birkaç modüldeki kalanlarıyla saklayan bilgisayarlar yapılmasını önerdi [@garner1959]. Bu durumda toplamlar ve çarpımlar her modülde aynı anda ve modüller arasında elde aktarılmadan hesaplanır; @alg:zn-crt de kalanları yeniden olağan basamaklara çevirir. Günümüz programları çok büyük sayıları çarpmak için aynı fikri kullanır. $x^e$'yi hesaplamanın en kısa yolunun aranması, yani @sec:zn-computing kısmındaki toplama zincirleri, Knuth tarafından ayrıntılı biçimde tartışılır [@knuth1997, Kısım 4.6.3].

## Buradan nereye

Cildin geri kalanı $(\mathbb{Z}/n\mathbb{Z})^{\times}$ içinde çalışır. Bölüm 2 tersinir elemanların mertebelerini inceler, @thm:zn-lagrange yardımıyla $(\mathbb{Z}/p\mathbb{Z})^{\times}$'in kuvvetleri bütün tersinir elemanları veren bir elemanı olduğunu ispatlar ve bunun hangi $n$ değerleri için doğru olduğuna karar verir. Bölüm 3 ve 4 hangi tersinir elemanların kare olduğunu sorar; @prop:zn-root-count önermesindeki kök sayısı $x^2 \equiv a$ için yeniden karşımıza çıkar. Bölüm 11 ardışık kare almayla asallık testi yapar, sayıları çarpanlarına ayırır ve Euler teoremini, @alg:zn-power-mod ve @alg:zn-crt algoritmalarını kullanan RSA'ya geri döner. `modarith` paketi bunların hepsinde içe aktarılır. Bu cildin dışında A3, $(\mathbb{Z}/n\mathbb{Z})^{\times}$'i bir grup olarak ele alır; T2 ve T5 de Hensel'in $p$-adik sayılarını sürdürür.

## Başka kitaplar

[@irelandrosen1990, Bölüm 3 ve 4] denklikleri, halkalarla ilgili bir önerme olarak Çin kalan teoremini ve $n$ modülündeki tersinir elemanların yapısını daha hızlı bir tempoyla ve daha çok cebirle işler. [@nivenzuckerman1991, Bölüm 2] denklikleri, Çin kalan teoremini, asal kuvveti modülleri ve hızlı hesaplamayı birçok alıştırmayla işler ve ilkel köklere geçer.

---
title: Projektif düzlem
source: content/G2-classical-geometry/08-projective-plane/index.md
source_hash: "64e8eb5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare karolardan oluşan bir zemini, bir sanatçının gördüğü biçimde çizin; @fig:rpp-opening içindeki resim böyle bir çizimdir. Karoların size doğru uzaklaşan kenarları zeminde paraleldir, ama çizimde ufuk üzerindeki bir $V$ noktasında buluşurlar. Karoların köşegenleri de paraleldir ve ufkun başka bir $W$ noktasında buluşurlar. Çizimde paralel doğruların her sınıfı ortak bir nokta kazanır ve bu noktalar bir doğruyu doldurur.

::: figure fig:rpp-opening {fig=g2-rpp-opening width=0.9}
Kare karolardan oluşan bir zemin, perspektifle. Bakandan uzaklaşan kenarlar ufkun $V$ noktasında buluşur. Biri renkli çizilen karo köşegenleri $W$ noktasında buluşur. Zeminin hiçbir noktası ufuk üzerine çizilmez.
:::

Bu bölüm bu noktaları düzleme ekler. Sonuç, herhangi iki doğrunun tek bir noktada kesiştiği projektif düzlemdir. Onu iki yolla kuruyoruz. Birinci yol koordinatları kullanır: bir $F$ cismi için nokta, $F^3$ içinde orijinden geçen bir doğrudur. Bu durumda A1'deki vektörel çarpım, iki noktadan geçen doğruyu ve iki doğrunun ortak noktasını bulur. İkinci yol, Bölüm 1'de afin düzlem için yapıldığı gibi aksiyomları kullanır. Aksiyomların sonlu modelleri vardır. Bunların en küçüğü yedi noktalı Fano düzlemidir.

Aksiyomlar noktalara ve doğrulara aynı biçimde davranır. Bu yüzden her teoremin, noktalarla doğruların rolleri değiştirilmiş bir dual teoremi vardır. Ardından nokta ve doğru konfigürasyonları hakkındaki iki teorem, Desargues ve Pappus teoremleri, cisimler üzerindeki düzlemleri öbür düzlemlerden ayırır. Pappus teoremi ancak ve ancak koordinatların çarpması değişmeli ise geçerlidir. Sonda gerçek projektif düzleme bir yüzey olarak bakıyoruz ve küçük bir düzlemin her konfigürasyonu üzerinde teoremleri bir programla kontrol ediyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonsuzdaki noktaları perspektif çizimle açıklamak ve gerçek projektif düzlemi $\mathbb{R}^3$ içinde $0$'dan geçen doğruların kümesi olarak betimlemek;
- iki noktadan geçen doğruyu ve iki doğrunun ortak noktasını homojen koordinatlarda vektörel çarpımla hesaplamak;
- projektif düzlemin aksiyomlarını ifade etmek ve sonlu bir projektif düzlemin noktalarını ve doğrularını saymak;
- bir afin düzlemden projektif düzleme ve geri geçmek;
- bir teoremin dualini ifade etmek ve dualite ilkesini kullanmak;
- Desargues ve Pappus teoremlerini $\mathbf{P}^2(F)$ içinde ispatlamak ve Pappus teoreminin kuaterniyonlar üzerinde neden geçersiz olduğunu açıklamak;
- $\mathbb{RP}^2$'yi, karşılıklı sınır noktaları yapıştırılmış bir disk olarak betimlemek ve içinde bir Möbius şeridi bulmak;
- $\mathbf{P}^2(\mathbb{F}_p)$ içindeki noktaları ve doğruları bir programla listelemek ve teoremleri bunlar üzerinde test etmek.

## Ön koşullar

A1'den vektörel çarpımı ve kurallarını (@def:cross-product) ve homojen koordinatları (@def:homogeneous-coordinates) bilmeniz gerekir. A2'den bir cisim üzerindeki vektör uzaylarını, alt uzaylarını ve boyutlarını ve [[prime-field]] $\mathbb{F}_p$'yi bilmeniz gerekir. Bölüm 1'den geliş geometrilerini, @fig:hax-fano içindeki Fano düzlemini ve @sec:hax-finite-models içindeki sonlu afin düzlemleri bilmeniz gerekir.

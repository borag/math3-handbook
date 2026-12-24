---
title: Notlar
source: content/T1-elementary-number-theory/02-primitive-roots/notes.md
source_hash: "4e46f54a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, ilkel kökleri 1772'de yazıp 1774'te basılan bir makalede adlandırdı [@euler1774]. Bir $p$ asalı modülünde $a^k$ kuvvetlerinin kalanlarını inceledi ve bunların sayısının $p - 1$'i böldüğünü gösterdi. Sonra her asal için kuvvetleri $p - 1$ kalanın hepsini veren tersinir elemanlar bulunduğunu ve bunların sayısının $\varphi(p - 1)$ olduğunu ileri sürdü. Savı $x^d \equiv 1$ denkliğinin köklerini saymaya dayanıyordu ama bir boşluk içeriyordu; Legendre'ın sonraki denemesinde de bir boşluk vardı.

İlk tam ispatları Gauss, 1801 tarihli *Disquisitiones Arithmeticae* kitabının üçüncü kısmında verdi [@gauss1801]. Bir asal modülünde ilkel köklerin varlığını @thm:ord-sum-phi teoremindeki sayımla ispatladı; asalların kuvvetlerini ve 2 çarpanını da @sec:ord-which-n kısmındaki gibi ele aldı. İndeks sözcüğünü ve @prop:ord-index-rules önermesindeki kuralları o getirdi ve indeksleri logaritmalarla karşılaştırdı. Altıncı kısımda indeksleri kesirlerin ondalık açılımlarını hesaplamak için kullandı; bu, @sec:ord-decimals kısmının konusudur. Jacobi, 1839 tarihli *Canon Arithmeticus* kitabında 1000'in altındaki bütün asallar için indeks tabloları yayımladı; bu tür tablolar, yerlerini bilgisayarlar alana kadar hesapta kullanıldı.

Robert Carmichael, $\lambda_C$ fonksiyonunu 1910'da tanıttı [@carmichael1910]. Aynı notta, $561 = 3 \cdot 11 \cdot 17$ bileşik olduğu hâlde her $a$ tersinir elemanı için $a^{560} \equiv 1 \pmod{561}$ olduğunu gösterdi. Bu tür sayılar bugün onun adını taşır ve Bölüm 11 onlara geri döner.

Whitfield Diffie ve Martin Hellman, anahtar değişimlerini 1976'da yayımladı [@diffie1976]. Makaleleri açık anahtar fikrini de ortaya koydu; RSA bu fikri bir yıl sonra gerçeğe dönüştürdü. Bebek adım-dev adım yöntemini (@alg:ord-bsgs) Daniel Shanks 1971 dolaylarında tanımladı. Yöntem, $p$ asalının neden büyük olması gerektiğini gösterir: onunla $p$ modülünde bir indeks yaklaşık $\sqrt p$ adıma mal olur.

Emil Artin sanısını 1927'de Helmut Hasse ile bir konuşmada, asalların oranı için bir tahminle birlikte dile getirdi. Daha sonraki hesaplar tahminin bazı $a$ değerleri için düzeltilmesi gerektiğini gösterdi ve düzeltilmiş biçim hâlâ bir sanıdır. Christopher Hooley sanıyı 1967'de genelleştirilmiş Riemann hipotezi altında ispatladı [@hooley1967]. Roger Heath-Brown, bu hipotez olmadan, Rajiv Gupta ve Ram Murty'nin çalışmasına dayanarak 1986'da sanının en çok iki asal için geçersiz olabileceğini ispatladı [@heathbrown1986]. Ama Aralık 2026 itibarıyla, hakem değerlendirmesinden geçmiş hiçbir ispat, herhangi bir $a$ tam sayısının sonsuz sayıda asal modülünde bir ilkel kök olduğunu göstermez (@sec:ord-decimals).

## Buradan nereye

Bölüm 3, Euler ölçütünü bir ilkel kökle ispatlar: $p$ modülünde bir tersinir eleman ancak ve ancak indeksi çiftse bir karedir; bu, @thm:ord-power-residue teoreminin $k = 2$ durumudur. Bölüm 11, @prop:ord-test önermesindeki gibi $n - 1$ mertebeli bir tersinir eleman bularak $n$'nin asal olduğunu ispatlar ve Carmichael sayılarını inceler. Bölüm 12, kuvvetler içeren problemleri mertebelerle çözer. Bu cildin dışında A3, @thm:ord-which-n teoremindeki grupların devirli olduğunu ve her sonlu değişmeli grubun devirli grupların çarpımı olduğunu gösterir. $(\mathbb{Z}/n\mathbb{Z})^{\times}$ üzerinde indekslerden kurulan fonksiyonlar, Dirichlet'nin kullandığı karakterlere götürür; Dirichlet bunlarla, $\gcd(a, n) = 1$ olan her $a, a + n, a + 2n, \dots$ dizisinin sonsuz sayıda asal içerdiğini ispatladı.

## Başka kitaplar

[@irelandrosen1990, Bölüm 4], her $n$ için $(\mathbb{Z}/n\mathbb{Z})^{\times}$ grubunun yapısını daha çok cebirle ve daha az örnekle ispatlar. [@nivenzuckerman1991, Kısım 2.8], ilkel kökleri ve kuvvet kalanlarını birçok alıştırmayla ele alır. [@knuth1997, Kısım 3.2.1.2], bir rastgele sayı üretecinin çarpanını seçmek için $\lambda_C$ fonksiyonunu ve ilkel kökleri kullanır.

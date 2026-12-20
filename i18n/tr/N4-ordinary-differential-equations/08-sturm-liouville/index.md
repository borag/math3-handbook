---
title: "Sturm-Liouville teorisi ve salınım"
source: content/N4-ordinary-differential-equations/08-sturm-liouville/index.md
source_hash: "ba05b5a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uçları sabitlenmiş bir telin bir ucu öbür ucundan daha ağırdır. Titreşim modları artık Bölüm 7'deki sinüs eğrileri değildir ve bunlar için genel olarak bir formül yoktur. Yine de @fig:strm-opening içindeki resim bu modların sinüs eğrilerine benzediğini gösteriyor: birinci modun aralığın içinde sıfırı yoktur, ikincinin bir, üçüncünün iki, dördüncünün üç sıfırı vardır. Sıfırlar ağır uca doğru kayar ama sayıları değişmez. Bu bölüm, ayrık sınır koşulları olan ve $-(p y')' + q y = \lambda w y$ biçimindeki her denklem için bu sayımın geçerli olduğunu ispatlar ve özdeğerleri denklemi çözmeden bulur.

::: figure fig:strm-opening {fig=n4-strm-opening width=1.0}
Uçları sabitlenmiş ve yoğunluğu $w(t) = 1/(1 + t)^2$ olan bir telin $[0, 1]$ üzerindeki ilk dört modu. Bunlar $y(0) = y(1) = 0$ ile $-y'' = \lambda w y$ denkleminin özfonksiyonlarıdır ve her biri en büyük değeri $1$ olacak biçimde ölçeklenmiştir. $k$-ıncı mod $\sqrt{1 + t} \, \sin\big( k\pi \ln(1 + t) / \ln 2 \big)$ ifadesidir ve aralığın içinde $2^{j/k} - 1$ noktalarında (noktalar) $k - 1$ sıfırı vardır. Daha ağır olan sol uç sıfırları sola çeker.
:::

Bölüm 7, özfonksiyonların $\sin n\pi t$ olduğu ve her sorunun açık bir cevabının bulunduğu $-y'' = \lambda y$ denklemini ele aldı. Burada $p$, $q$ katsayıları ve $w$ ağırlığı birer fonksiyondur. Kullanacağımız araçlar Charles Sturm ve Joseph Liouville'in 1836'daki araçlarıdır. Lagrange özdeşliği, problemi $w$ ağırlıklı bir iç çarpım için simetrik yapar. Bu yüzden özdeğerler gerçek, özfonksiyonlar ortogonaldir. Sturm'un teoremleri, iki denklemin çözümlerinin sıfırlarını hiçbirini çözmeden karşılaştırır. Prüfer açısı, bir çözümü kutupsal biçimde yazar ve sıfırların sayımını, $\lambda$ ile artan tek bir açının büyümesine çevirir. Açıdan bütün özdeğerleri bir anda elde ederiz: sonsuza ıraksayan, artan bir $\lambda_1 < \lambda_2 < \cdots$ dizisi. $k$-ıncı özfonksiyonun $k - 1$ sıfırı vardır. Bölüm 7'deki Green fonksiyonu sonra kompakt bir simetrik operatör verir ve bunun özfonksiyonları tamdır: her sürekli fonksiyonun bunlarla bir açılımı vardır. En küçük özdeğer, A1'deki simetrik matriste olduğu gibi, bir Rayleigh bölümünün minimumudur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ikinci mertebeden bir doğrusal denklemi Sturm-Liouville biçiminde yazmak ve problemin ne zaman düzgün olduğunu söylemek;
- Lagrange özdeşliğini ispatlamak ve özdeğerlerin gerçek ve basit, özfonksiyonların ise $w$ ağırlığıyla ortogonal olduğunu çıkarmak;
- Sturm'un ayırma ve karşılaştırma teoremlerini ispatlamak ve bunlarla sıfırlar arasındaki uzaklığı sınırlamak;
- Prüfer açısının denklemini türetmek, açının $\lambda$ ile arttığını ispatlamak ve salınım teoremini bununla ispatlamak;
- Prüfer açısı üzerinde atışla özdeğerleri hesaplamak ve bunları Weyl yasasıyla tahmin etmek;
- bir fonksiyonu özfonksiyonlarla açmak; ortalamada yakınsamayı ve pürüzsüz fonksiyonlar için düzgün yakınsamayı göstermek;
- ilk özdeğeri Rayleigh bölümüyle üstten ve alttan sınırlamak.

## Ön koşullar

Bölüm 7'den Green fonksiyonunu (@thm:bvp-green), onun simetrisini (@prop:bvp-green-symmetric) ve $-y'' = \lambda y$ denkleminin özdeğerlerini (@prop:bvp-dirichlet-eigen) bilmeniz gerekir. Bölüm 5'ten Wronskiyeni (@def:lvar-wronskian) ve Abel formülünü (@thm:lvar-abel), Bölüm 4'ten bir çözümün bir parametreye göre türevini (@thm:dep-differentiable) bilmeniz gerekir. N3'ten integral operatörlerin kompakt olduğunu (@thm:asc-integral-operator) bilmeniz gerekir. A1'den simetrik matrisler için spektral teoremi (@thm:spectral-real) ve Rayleigh bölümünü (@thm:rayleigh) bilmeniz gerekir.

---
title: "Seri çözümleri, düzgün tekil noktalar ve Bessel denklemi"
source: content/N4-ordinary-differential-equations/06-series-solutions/index.md
source_hash: "a6fde0de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir davula ve bir tele vurun. Aynı perdede bile farklı ses verirler. Telin üst sesleri, en düşük frekansının iki, üç ve dört katındadır. Davulun üst sesleri ise en düşük frekansının $1.593$, $2.136$ ve $2.295$ katındadır. Bu sayılar, @fig:frob-opening içindeki fonksiyonların sıfırlarının oranlarıdır. Bu fonksiyonlar Bessel fonksiyonlarıdır. Bunlar, değişken katsayılı bir denklemin çözümleridir ve hiçbir elemanter fonksiyon bu denklemi çözmez.

::: figure fig:frob-opening {fig=n4-frob-opening width=1.0}
Dairesel bir davulun üç modu, yukarıdan görünüşle: en düşük mod $J_0(j_{0,1} r)$ (solda), $J_1(j_{1,1} r) \cos\theta$ modu (ortada) ve $J_0(j_{0,2} r)$ modu (sağda), birim daire üzerinde. İki renk tonu, zarın bir anda durgun konumunun üstünde ve altında olduğu yerleri gösterir. Çizgiler, zarın durgun kaldığı düğüm çizgileridir. Sağdaki modun iç düğüm çemberinin yarıçapı $j_{0,1}/j_{0,2} = 0.4357$'dir.
:::

Bu bölümde ikinci mertebeden doğrusal denklemleri kuvvet serileriyle çözeceksiniz. Bir adi noktada katsayılar analitiktir ve çözümler, katsayıları bir indirgeme bağıntısından çıkan kuvvet serileridir. Majorantlarla yapılan bir ispat, serilerin katsayı serileri kadar uzağa yakınsadığını gösterir. Legendre, Hermite ve Airy denklemleri bu türdendir. İlk ikisinin, bir parametrenin özel değerleri için polinom çözümleri vardır. Bu çözümlerin ortogonalliğini Bölüm 8 genel bir teorinin içine yerleştirir.

Bir düzgün tekil nokta civarında denklem bir Euler-Cauchy denklemine yakındır. Çözümler, bir $t^r$ kuvvetiyle bir serinin çarpımıdır. Burada $r$, indis denkleminin bir köküdür. Bu, Frobenius yöntemidir. İki kök bir tam sayı kadar farklı olduğunda ikinci çözüm bir logaritma gerektirebilir. Ana örnek Bessel denklemidir: $J_\nu$ çözümleri yöntemden gama fonksiyonuyla çıkar, tam sayı mertebe için ikinci çözümler $Y_n$ ise bir logaritma içerir. Son kısım, Sturm karşılaştırma teoremiyle $J_\nu$'nün sıfırlarını sayar, büyük $x$ için $J_\nu$'nün büyüklüğünü verir ve davulun seslerini bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir adi noktada kuvvet serisi çözümü için indirgeme bağıntısını bulmak ve serinin, katsayıların yakınsadığı yerde yakınsadığını ispatlamak;
- Legendre, Hermite ve Airy denklemlerini serilerle çözmek, Rodrigues formülünü ve Legendre polinomlarının ortogonalliğini türetmek;
- tekil noktaları düzgün ya da düzgün olmayan diye sınıflandırmak, indis denklemini ve üsleri bulmak;
- Frobenius teoremini ispatlamak ve üsler bir tam sayı kadar farklı olduğunda ikinci çözümün biçimini bulmak;
- Bessel fonksiyonlarının serisini, indirgeme bağıntılarını ve $J_{1/2}$'yi türetmek, $J_n$'yi aşağı doğru indirgeme bağıntısıyla hesaplamak;
- $J_\nu$'nün sonsuz sayıda sıfırı olduğunu ve bu sıfırların $J_{\nu+1}$'in sıfırlarıyla iç içe geçtiğini göstermek ve bir davulun seslerini hesaplamak.

## Ön koşullar

N1'den kuvvet serilerini ve yakınsaklık yarıçaplarını, binom serisini ve gama fonksiyonunu bilmeniz gerekir. Burada $\Gamma(s + 1) = s\Gamma(s)$ ve $\Gamma(\frac12) = \sqrt{\pi}$ olur. A2'den iç çarpımları ve ortogonal tabanları bilmeniz gerekir. Bölüm 3 tekliği verdi (@thm:exu-picard-lindelof). Bölüm 5 ise Wronskiyeni, mertebe düşürmeyi ve Euler-Cauchy denklemini verdi (@prop:lvar-reduction, @prop:lvar-euler-cauchy). Ayrıca @exr:lvar-normal-form alıştırmasındaki normal biçimi de verdi.

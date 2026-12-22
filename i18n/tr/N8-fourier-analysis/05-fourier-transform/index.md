---
title: "$\\mathbb{R}^n$ üzerinde Fourier dönüşümü"
source: content/N8-fourier-analysis/05-fourier-transform/index.md
source_hash: "cd573d4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Periyot sınırsız büyürken bir Fourier serisine ne olur? $e^{-|x|}$ fonksiyonunu $[-\frac{L}{2}, \frac{L}{2}]$ aralığına kısıtlayın ve onu $L$ periyotlu bir seriye açın. $n$-inci katsayının $L$ katı $\frac{n}{L}$ frekansında durur. $L$ büyüdükçe frekanslar sıklaşır ve @fig:ftr-opening içindeki resim, ölçeklenmiş katsayıların tek bir eğriye, $\frac{2}{1 + 4\pi^2 \xi^2}$ eğrisine yerleştiğini gösteriyor. Bu eğri $e^{-|x|}$ fonksiyonunun Fourier dönüşümüdür.

::: figure fig:ftr-opening {fig=n8-ftr-opening width=0.95}
$e^{-|x|}$ fonksiyonunun $[-\frac{L}{2}, \frac{L}{2}]$ üzerindeki $L$ periyotlu serisinin, $\xi = \frac{n}{L}$ noktasında gösterilen $L c_n$ sayıları ve $\frac{2}{1 + 4\pi^2 \xi^2}$ eğrisi. (a) $L = 4$: $L c_0 = 1.7293$ ile on bir nokta. (b) $L = 16$: noktalar dört kat sıktır ve $L c_0 = 1.9993$, eğrinin $2$ değerine yakındır.
:::

Seri, bütün frekanslar üzerinden bir integrale, katsayılar da $\mathbb{R}^n$ üzerinde bir fonksiyona dönüşür. Bu bölüm teoriyi önce integrallenebilir fonksiyonlar için, sonra da dönüşümün aynı biçimde bir tersinin bulunduğu Schwartz uzayı için kurar. Fejér çekirdeğinin çember üzerinde oynadığı rolü burada Gauss fonksiyonu oynar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir aralığın gösterge fonksiyonunun, $e^{-|x|}$ fonksiyonunun, Gauss fonksiyonunun ve Cauchy yoğunluğunun dönüşümlerini hesaplamak ve N5'in, bu cildin ve olasılığın uzlaşımları arasında geçiş yapmak;
- integrallenebilir bir fonksiyonun dönüşümünün sınırlı ve düzgün sürekli olduğunu ve sonsuzda $0$'a yakınsadığını ispatlamak;
- öteleme, modülasyon, genleşme, doğrusal dönüşümler, evrişim ve türevler için kuralları kullanmak ve $\hat f$'nin azalmasını $f$'nin pürüzsüzlüğünden okumak;
- $e^{-\pi |x|^2}$ fonksiyonunun kendi dönüşümü olduğunu üç yolla ispatlamak;
- Fourier dönüşümünün Schwartz uzayını sürekli biçimde kendi üzerine götürdüğünü göstermek;
- çarpma formülünü ve Fourier ters çevirme formülünü ispatlamak ve bunlardan, integrallenebilir bir fonksiyonun dönüşümüyle belirlendiğini çıkarmak;
- bir aralığın gösterge fonksiyonunun dönüşümünü Dirichlet integraliyle ters çevirmek ve bir yuvarın dönüşümünü ifade etmek.

## Ön koşullar

Bölüm 1 ve 2'den Fourier katsayıları ve azalmaları (@def:fser-fourier-coefficient, @prop:fser-decay), çember üzerinde Riemann-Lebesgue lemması (@thm:fser-riemann-lebesgue) ve iyi çekirdekler (@def:fejr-good-kernel, @thm:fejr-good-kernel) gerekir. N6'dan Fubini teoremi (@thm:fub-fubini), $L^1(\mathbb{R}^n)$'de evrişim (@def:fub-convolution), $L^p$'nin yoğun sınıfları (@thm:lsp-dense), integral işareti altında türev alma (@thm:mct-parameter-derivative) ve doğrusal değişken değişiklikleri (@thm:cvar-linear) gerekir. N1, N2 ve N6'dan Gauss integralleri (@thm:gaussian-integral, @prop:gaussian-integral-rn, @prop:cvar-gaussian) gerekir. N5'ten Cauchy teoremi ve @sec:res-fourier kısmındaki Fourier integralleri gerekir.

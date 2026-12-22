---
title: Ekstremumlar
source: content/N2-multivariable-calculus/07-extrema/index.md
source_hash: "fc8f9d0a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çok değişkenli bir fonksiyon en büyük ve en küçük değerlerini nerede alır? Tek değişkende $f' = 0$ olan noktalara bakarsınız ve $f''$ türevinin işareti minimumu maksimumdan ayırır. Çok değişkende gradyan $f'$ türevinin yerini, Bölüm 6'daki Hesse matrisi de $f''$ türevinin yerini alır. Yeni olan şey eyerdir: zeminin düz olduğu ama fonksiyonun bazı yönlerde yükselip bazı yönlerde alçaldığı bir nokta. @fig:ext-critical-points ile gösterilen yüzeyde bir minimum, bir maksimum ve iki eyer vardır.

::: figure fig:ext-critical-points {fig=n2-critical-points width=0.95}
$[-2, 2]^2$ üzerinde $x^3 - 3x + y^3 - 3y$ fonksiyonu. (a) Yüksekliği $1/4$ ölçeğiyle küçültülmüş grafik ve dört kritik nokta. (b) Düzey eğrileri. $(1, 1)$ minimumu ile $(-1, -1)$ maksimumunun yakınında düzey eğrileri noktayı çevreleyen kapalı eğrilerdir. Diğer iki kritik noktadan $f = 0$ düzey eğrisi geçer ve bu eğri orada kendini keser.
:::

Bu bölüm önce adayları bulur: iç noktadaki bir ekstremumda gradyan sıfırdır. Sonra, tanımlılığı A1'in bir konusu olan Hesse matrisinin kuadratik formu, çoğu durumda minimum, maksimum ve eyer arasında karar verir. Dejenere durumları elle inceleriz. Kompakt bir küme üzerinde en büyük ve en küçük değeri kritik noktalar arasında ve sınırda buluruz. İki uygulama bölümü bitirir: analizin normal denklemleri yeniden verdiği en küçük kareler ve gradyan inişinin adım adım minimuma indirdiği dışbükey fonksiyonlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- çok değişkenli bir fonksiyonun kritik noktalarını bulmak;
- simetrik bir matrisin pozitif tanımlı, negatif tanımlı, belirsiz ya da yarı tanımlı olup olmadığına karar vermek;
- kritik noktaları ikinci türev testiyle, iki değişkende ise determinant testiyle sınıflandırmak;
- eyer noktalarını ve dejenere kritik noktaları tanımak, dejenere olanları elle incelemek;
- kompakt bir küme üzerinde sürekli bir fonksiyonun global maksimumunu ve minimumunu bulmak;
- en küçük kareler yönteminin normal denklemlerini analizden çıkarmak;
- dışbükey fonksiyonları tanımak ve minimumlarını gradyan inişiyle bulmak.

## Ön koşullar

Bölüm 2'den kompakt kümeleri ve uç değer teoremini (@def:compact-rn, @thm:extreme-value-rn) ve dışbükey kümeleri (@sec:top-connected) bilmeniz gerekir. Bölüm 4'ten gradyanı ve onun en dik artış yönünü (@def:gradient, @thm:gradient-steepest) bilmeniz gerekir. Bölüm 6'dan Hesse matrisini ve ikinci mertebeden Taylor formülünü (@def:hessian, @thm:taylor-second-order-rn) bilmeniz gerekir. N1'den yerel ekstremumları ve Fermat kuralını (@def:local-maximum, @thm:fermat-extremum), ikinci türev testini (@thm:second-derivative-test) ve dışbükey fonksiyonları (@def:convex-function) bilmeniz gerekir. A1'den pozitif tanımlı matrisleri (@def:positive-definite, @thm:positive-definite-tests) ve normal denklemleri (@thm:normal-equations) bilmeniz gerekir.

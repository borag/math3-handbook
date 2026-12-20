---
title: Sayısal yöntemler
source: content/N1-calculus/13-numerical/index.md
source_hash: "cd44d3aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^3 = x + 1$ denkleminin $p$ ile gösterilen tek bir gerçek kökü vardır. Karekökler içeren hiçbir formül onu bir insanın kullanabileceği biçimde vermez. $\int_1^2 dx/x$ integrali $\ln 2$'dir. Bu sayıyı adıyla biliriz ama basamaklarıyla bilmeyiz. İki durumda da bilgisayar basamakları verir: $p = 1.324717957244746$ ve $\ln 2 = 0.6931471805599453$. Bu bölüm, bir programın bu basamakları nasıl bulduğunu ve basamakların doğru olduğunu nasıl bilebileceğimizi sorar. @fig:num-digits, $p$ için üç yöntemi, her adımdan sonraki doğru basamak sayısına göre karşılaştırır.

::: figure fig:num-digits {fig=n1-newton-error-log width=0.8}
$x^3 = x + 1$ denkleminin $p$ kökü için üç yöntemin doğru basamak sayısı $-\log_{10} \lvert x_n - p \rvert$, `float64` ile. $[1, 2]$ üzerinde ikiye bölme her adımda yaklaşık $0.3$ basamak kazanır, ama düzenli bir biçimde değil. $x_{n+1} = \sqrt[3]{x_n + 1}$ sabit nokta yinelemesi her adımda yaklaşık $0.72$ basamak kazanır. $1.5$ noktasından başlayan Newton yöntemi her adımda doğru basamak sayısını ikiye katlar ve 5 adımdan sonra `float64`'ün 16 basamağına ulaşır.
:::

Bölüm, bilgisayarın kullandığı sayılar üzerine bir kısımdan sonra şekildeki üç hızı ispatlar. İkiye bölme her adımda bir ikili basamak kazanır, bir sabit nokta yinelemesi sabit sayıda basamak kazanır ve Newton yöntemi basit bir kökün yakınında doğru basamak sayısını ikiye katlar. İkinci yarı integrallere döner: yamuk kuralı, Simpson kuralı ve iki zayıf sonucu çok daha iyi bir sonuçta birleştiren Richardson ekstrapolasyonu. Her yöntemin yanında ispatlanmış bir sınır, kısa bir Go programı ve çıktısı vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- `float64`'ün bir sayıyı nasıl sakladığını ve $\lvert \operatorname{fl}(x) - x \rvert \le u \lvert x \rvert$ sınırının ne söylediğini açıklamak;
- doğrusal yakınsamayı karesel yakınsamadan ayırmak ve bir yöntemin verilen bir doğruluk için kaç adım gerektirdiğini saymak;
- bir aralıkta büzülme dönüşümü teoremini hata sınırlarıyla birlikte ispatlamak;
- Newton yönteminin basit bir kökün yakınında karesel yakınsadığını ispatlamak ve yöntemin başarısız olduğu durumları tanımak;
- yamuk kuralının ve Simpson kuralının hata sınırlarını ispatlamak ve parça sayısını seçmek;
- bir sonucu Richardson ekstrapolasyonuyla iyileştirmek ve bir Romberg tablosu kurmak.

## Ön koşullar

Bölüm 6'dan ikiye bölme yöntemini (@alg:bisection) adım sayısıyla (@eq:int-bisection-steps), ara değer teoremini (@thm:intermediate-value) ve sabit noktaları (@def:int-fixed-point) bilmeniz gerekir. Bölüm 3'ten Heron yinelemesini (@alg:cpl-heron) ve geometrik sınırı (@prop:cpl-geometric-steps) bilmeniz gerekir. Bölüm 7'den 9'a kadar olan bölümlerden türevi (@def:derivative), ortalama değer teoremini (@thm:mean-value) ve Lagrange kalanlı Taylor teoremini (@thm:taylor-lagrange) bilmeniz gerekir. Bölüm 10 ve 11'den Riemann integralini (@def:riemann-integral), özelliklerini (@thm:integral-properties), analizin temel teoremini (@thm:ftc-first, @thm:ftc-second) ve kısmi integrasyonu (@thm:integration-by-parts) bilmeniz gerekir. $\ln$ fonksiyonu yalnızca test integrallerinin kesin değerlerinde görünür. Bölüm 16 onu tanımlar.

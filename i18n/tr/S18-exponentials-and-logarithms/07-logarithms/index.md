---
title: "Hangi kuvvet? Logaritmalar"
source: content/S18-exponentials-and-logarithms/07-logarithms/index.md
source_hash: "3e3227cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bakteri kültürü her saat ikiye katlanıyor. Kaç saat sonra kültür 10 katına çıkar? 3 saat sonra 8 katına, 4 saat sonra 16 katına çıkıyor. Demek ki cevap 3 ile 4 arasındadır. Sembollerle $2^x = 10$ olan $x$ sayısını arıyoruz. @fig:logd-opening bu soruyu $y = 2^x$ grafiği üzerinde gösteriyor: eğri 10 yüksekliğine nerede ulaşıyor?

::: figure fig:logd-opening {fig=s18-logd-opening width=0.85}
2'nin hangi kuvveti 10'dur? $y = 2^x$ eğrisi $y = 10$ doğrusuyla tek bir noktada kesişir. Bu noktanın birinci koordinatı 3 ile 4 arasındadır, yaklaşık $3.32$'dir. Bu sayı $\log_2 10$ logaritmasıdır.
:::

Önceki bölümler, verilen bir $x$ üssü için “$2^x$ kaçtır?” sorusunu cevapladı. Bu bölüm soruyu tersinden soruyor: verilen bir sonucu hangi üs veriyor? Cevabın bir adı var: logaritma, gösterimi de $\log_2 10$. Cevabın var olduğunu ve tek olduğunu ispatlıyoruz. Sonra her hesap makinesinde bulunan iki logaritmayla tanışıyor, logaritmaların grafiklerini çiziyor ve hesap makinesi olmadan logaritmaları tahmin ediyoruz.

::: note {for=teachers}
Kısım 1, Bölüm 4'ten $y > 0$ için $b^x = y$ denkleminin tek bir çözümü olduğunu hatırlatır. Çözümün ondalık basamaklarını bir aramayla bulur ve aramanın her adımını doğal sayıların bir karşılaştırmasına çevirir. Kısım 2, $\log_b y$ ifadesini bir üs olarak tanımlar. “Logaritma bir üstür” cümlesinde ısrar edin: sonraki bütün kuralları kolaylaştırır. Kısım 3, onluk ve doğal logaritmayı verir ve basamak sayısı kuralını ispatlar. Kısım 4, logaritmayı bir ters fonksiyon olarak ele alır, tıpkı S17, Bölüm 6'daki gibi. Kısım 5, logaritmaları elle tahmin eder ve $\log_2 3$ sayısının irrasyonel olduğunu ispatlar. Logaritmanın özellikleri Bölüm 8'de gelir, bu yüzden bu bölüm onlardan bilerek kaçınır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $b > 0$, $b \ne 1$ ve $y > 0$ için $b^x = y$ denkleminin neden tek bir çözümü olduğunu, $y \le 0$ için ise hiç çözümü olmadığını açıklamak;
2. $\log_2 32$, $\log_3 \frac{1}{9}$ ve $\log_{10} 0.001$ gibi logaritmaları tanımdan hesaplamak;
3. $b^{\log_b y} = y$ ve $\log_b b^x = x$ kurallarını kullanmak;
4. onluk ve doğal logaritmayı hesap makinesinde kullanmak ve büyük bir kuvvetin basamak sayısını bulmak;
5. bir logaritma fonksiyonunun grafiğini tanım kümesi, görüntü kümesi ve asimptotuyla birlikte çizmek;
6. hesap makinesi olmadan bir logaritmayı iki kesir arasına almak ve $\log_2 3$ sayısının rasyonel olmadığını ispatlamak.

## Başlamadan önce

Bölüm 3'ten [[real-exponent|gerçek sayı üsleri]], sıralama kuralı (@prop:rexp-order-real) ve üs kuralları (@thm:rexp-laws) gerekir. Bölüm 4'ten [[exp-function|üstel fonksiyon]] ve görüntü kümesi (@thm:expf-range) gerekir. Bölüm 6'dan [[number-e|e sayısı]] ve [[natural-exponential|doğal üstel fonksiyon]] gerekir. S17, Bölüm 6'dan [[one-to-one-function|birebir fonksiyonun]] [[inverse-of-function|tersi]] ve grafiklerin $y = x$ doğrusuna göre simetrisi (@thm:finv-mirror) gerekir. S15, Bölüm 1'den [[scientific-notation|bilimsel gösterim]] gerekir.

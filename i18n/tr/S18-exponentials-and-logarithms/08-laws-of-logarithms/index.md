---
title: "Logaritmanın özellikleri"
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/index.md
source_hash: "7fb578f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

512 ile 4096'yı çarpın. Kalem ve kâğıtla bu işlem birkaç dakika sürer. Şimdi @fig:logl-opening içindeki 2'nin kuvvetleri tablosuna bakın. 512 sayısı $2^9$, 4096 sayısı $2^{12}$'dir. Üsleri toplayın: $9 + 12 = 21$. Tabloda $2^{21} = 2\,097\,152$ yazıyor. Demek ki $512 \cdot 4096 = 2\,097\,152$ ve hiç çarpma yapmadık. İki küçük sayıyı topladık ve tabloyu üç kez okuduk.

::: figure fig:logl-opening {fig=s18-logl-opening width=1}
Toplayarak çarpmak. Her satır çiftinde üstteki satır $n$ üslerini, alttaki satır $2^n$ kuvvetlerini verir. 512 ile 4096'yı çarpmak için üslerini, yani 9 ve 12'yi bulun, toplayın ve $9 + 12 = 21$ altındaki kuvveti okuyun.
:::

Bu yöntem 2'nin kuvvetleri için işe yarar. Peki $3.7 \cdot 52.9$ gibi her sayı çifti için de işe yarar mı? Her pozitif sayının üssünü biliyorsak yarar. Bu üs, sayının logaritmasıdır. Bu bölümde, çarpımları toplamlara, bölümleri farklara, kuvvetleri çarpımlara dönüştüren üç kuralı ispatlayacağız. Bu kurallar, üs kurallarının tersten okunmuş hâlidir. Bir logaritmayı bir tabandan başka bir tabana çevireceğiz ve öğrencilerin sık yaptığı hataları sıralayacağız. Son olarak logaritma tablolarının ve hesap cetvelinin bilimin hesaplarını 350 yıl boyunca nasıl yaptığını göreceğiz.

::: note {for=teachers}
@sec:logl-product, çarpım kuralını $b^x b^y = b^{x + y}$ eşitliğinden ispatlar. @sec:logl-quotient-power, bölüm ve kuvvet kurallarını aynı yolla ispatlar ve üç kuralı bir araya getirir. @sec:logl-change-base, taban değiştirmeyi ispatlar ve bütün logaritma grafiklerinin tek bir grafiğin düşey uzatmaları olduğunu gösterir. @sec:logl-pitfalls hatalarla ilgilidir: $\log(a + b)$, $(\log a)^2$ ve $\frac{\log a}{\log b}$. Öğrencilerden, bir iddiaya inanmadan önce onu iki sayıyla denemelerini isteyin. @sec:logl-tables tarihtir ve öğrenciler tek başlarına okuyabilir, ama hesap cetveline bir ders ayırmaya değer: öğrenciler iki milimetrik kâğıt şeridinden bir tane yapabilir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. logaritma için çarpım, bölüm ve kuvvet kurallarını yazmak ve ispatlamak;
2. $\log_2 \frac{8x^3}{\sqrt{y}}$ gibi bir logaritmayı toplam ve fark biçiminde açmak ve logaritmaların bir toplamını tek bir logaritmada birleştirmek;
3. bir logaritmayı bir tabandan başka bir tabana çevirmek ve her $b$ tabanı için $\log_b x$ değerini hesap makinesiyle hesaplamak;
4. $\log(a + b) = \log a + \log b$ gibi yanlış bir kuraldaki hatayı bir karşı örnekle bulmak;
5. bir logaritma tablosunun ve bir hesap cetvelinin iki sayıyı toplayarak nasıl çarptığını açıklamak.

## Başlamadan önce

Bölüm 3'ten gerçek sayı üslü kuvvetler için üs kurallarına (@thm:rexp-laws) ihtiyacınız var. Bölüm 7'den [[logarithm|logaritmaya]] ihtiyacınız var: $b > 0$ ve $b \ne 1$ için ve $x > 0$ iken $\log_b x$ sayısı, $b^y = x$ eşitliğini sağlayan $y$ üssüdür. Yani $x > 0$ ve her $y$ gerçek sayısı için şunlar doğrudur:
$$ b^{\log_b x} = x \quad \text{burada } x > 0, \qquad \log_b b^y = y \quad \text{her gerçek sayı için: } y. $$
Ayrıca [[common-logarithm|onluk logaritma]] $\log x = \log_{10} x$ ve [[natural-log|doğal logaritma]] $\ln x = \log_e x$ ile birlikte, logaritmaları eşit olan sayıların kendilerinin de eşit olduğu bilgisine ihtiyacınız var: $\log_b x = \log_b y$ ise $x = y$ olur.

---
title: "Polinomların grafikleri: uçlar, kökler ve işaretler"
source: content/S17-functions-and-graphs/10-polynomial-graphs/index.md
source_hash: "5adb36df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

30 cm × 20 cm boyutlarında bir kartondan üstü açık bir kutu yapılır. Her köşeden $x$ cm kenarlı bir kare keseriz ve dört kanadı yukarı katlarız. Kutunun tabanının kenarları $30 - 2x$ ve $20 - 2x$, yüksekliği ise $x$'tir. Böylece santimetreküp cinsinden hacim şudur:
$$ V(x) = x(30 - 2x)(20 - 2x) = 4x^3 - 100x^2 + 600x. $$
Kısa kenar 20 cm olduğu için kesim $0 < x < 10$ koşulunu sağlamalıdır. @fig:pgr-opening kartonu ve $V$'nin grafiğini gösteriyor. Küçük bir kesimde kutu alçaktır, 10'a yakın bir kesimde ise taban dardır. İkisinin arasında bir yerde hacim en büyüktür.

::: figure fig:pgr-opening {fig=s17-pgr-opening width=1}
(a) Köşelerinde $x$ kenarlı dört kare ve katlama çizgileri olan karton. (b) $V(x) = x(30 - 2x)(20 - 2x)$ fonksiyonunun $0 \le x \le 10$ için grafiği. Grafik 0'dan başlar, $x = 3.9$ civarında yaklaşık 1056 olan bir tepeye çıkar ve $x = 10$'da yeniden 0'a düşer.
:::

$V$ fonksiyonu 3. dereceden bir polinomdur. Bu bölümde, çarpanlarına ayırabildiğimiz herhangi bir polinomun grafiğini, çok sayıda değerden oluşan bir tablo kullanmadan çizmeyi öğreneceğiz. İyi bir çizim için dört özellik yeter. Baş terim, grafiğin iki ucunu belirler. Kökler, grafiğin $x$ eksenine hangi noktalarda ulaştığını gösterir. Bir kökün katlılığı, grafiğin ekseni kestiğini mi yoksa eksene yalnızca değdiğini mi belirler. İki komşu kök arasında işaret değişmez. Bölümün sonunda tersine gideriz: bir grafikten formülüne ulaşırız.

::: note {for=teachers}
Kısım 1, baş terimin uçları belirlediğini, diğer terimlerin küçük kaldığı açık bir sınırla ispatlar. Kısım 2 bir kökün katlılığını tanımlar ve bunun iyi tanımlı olduğunu, katlılıkların toplamının en çok derece kadar olduğunu ispatlar. Ayrıca bir polinomun, değeri 0 olmayan bir sayının yakınında işaretini koruduğunu ispatlar. Kısım 3, birinci dereceden çarpanların ve kökü olmayan ikinci dereceden çarpanların çarpımının komşu kökler arasında işaretini koruduğunu ispatlar ve N1'deki ara değer teoremini ifade eder. Kısım 4 bu sonuçları kabaca çizim için bir yöntem hâlinde birleştirir ve bazı tepe ve çukur noktalarını tam olarak bulmak için $p(x) - c$ polinomunun iki katlı köklerini kullanır. Kısım 5 bir grafikten formül okur ve kutuya geri döner. “Dönüş”, “tepe” ve “çukur” sözcükleri yalnızca grafiğin görünüşünü anlatmak için kullanılır. Bunların tam tanımı (yerel maksimum ve yerel minimum) N1'deki türev konusunda verilir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir polinomun uç davranışını, çarpanlarına ayrılmış biçiminde de olsa, baş teriminden bulmak;
2. bir kökün katlılığını bulmak ve grafiğin $x$ eksenini orada kestiğini mi yoksa eksene yalnızca değdiğini mi söylemek;
3. çarpanlarına ayrılmış bir polinomun işaret tablosunu yapmak;
4. bir polinomun grafiğini çarpanlarından, $y$-keseninden ve uçlarından kabaca çizmek;
5. bir polinomun formülünü grafiğinden bulmak ve grafiği kutu gibi problemlerde kullanmak.

## Başlamadan önce

S15'ten polinomları, derecelerini ve baş katsayılarını (@def:poly-polynomial, @def:poly-degree), diskriminantı (@def:qf-discriminant) ve tam kareye tamamlamayı (@prop:cs-general-form) bilmeniz gerekir. Bölüm 3'ten çift ve tek polinomları (@prop:eo-polynomial) bilmeniz gerekir. Bölüm 7, 8 ve 9'dan $x - a$ ile bölmeyi (@thm:pdiv-synthetic), çarpan teoremini (@thm:rft-factor), kök sayısı üzerindeki sınırı (@thm:rft-at-most-n) ve rasyonel kök teoremini (@thm:rrt-rational-root) bilmeniz gerekir.

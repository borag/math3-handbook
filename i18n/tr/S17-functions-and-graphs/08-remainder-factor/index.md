---
title: Kalan teoremi ve çarpan teoremi
source: content/S17-functions-and-graphs/08-remainder-factor/index.md
source_hash: "e61d18cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu polinomu $x$ ile, $x - 1$ ile ve $x - 4$ ile bölün:
$$ p(x) = x^3 - 4x^2 + x + 6 $$
Bölüm 7'deki yazılı bölme ya da Horner yöntemi 6, 4 ve 10 kalanlarını verir. Şimdi $p$'nin 0, 1 ve 4 noktalarındaki değerlerini hesaplayın:
$$ p(0) = 6, \qquad p(1) = 1 - 4 + 1 + 6 = 4, \qquad p(4) = 64 - 64 + 4 + 6 = 10. $$
Bunlar aynı sayılardır. @fig:rft-opening içinde her kalan, $p$'nin grafiğindeki bir yüksekliktir. $-1$, 2 ve 3 noktalarında yükseklik 0'dır ve orada bölme geriye hiçbir şey bırakmaz: $x + 1$, $x - 2$ ve $x - 3$, $p$'nin çarpanlarıdır.

::: figure fig:rft-opening {fig=s17-rft-opening width=1}
$y = x^3 - 4x^2 + x + 6$ grafiği. $x - a$ ile bölmenin kalanı, grafiğin $a$ üzerindeki yüksekliğidir: 0 üzerinde 6, 1 üzerinde 4 ve 4 üzerinde 10. $-1$, 2 ve 3 kökleri üzerinde yükseklik 0'dır ve bölmenin kalanı yoktur.
:::

Bu bir rastlantı değildir. Bu bölümde $p$'nin $x - a$ ile bölümünden kalanın her zaman $p(a)$ olduğunu ispatlayacağız. Bu bilgiyle bir kalanı bölme yapmadan bulabiliriz. Örneğin $x^{100} - 2x^{51} + 3$ polinomunun $x - 1$ ile bölümünden kalan $1 - 2 + 3 = 2$'dir. Aynı bilgiden çarpan teoremini elde ederiz: $x - a$, ancak ve ancak $a$ bir kök ise $p$'nin çarpanıdır. Sonra $n$. dereceden bir polinomun en çok $n$ kökü olduğunu ve yeterince çok sayıda noktada aynı değeri alan iki polinomun eşit olduğunu ispatlayacağız. Sonunda verilen noktalardan geçen en küçük dereceli polinomu bulacağız.

::: note {for=teachers}
Bu bölüm, Bölüm 7'deki bölme teoremini kökler ve değerler hakkında bilgilere çevirir. Ana sonuçlar kalan teoremi (@thm:rft-remainder), çarpan teoremi (@thm:rft-factor) ve kök sayısı için üst sınırdır (@thm:rft-at-most-n). Kısım 4, S15, Bölüm 3'te genel bir ispat verilmeden ifade edilen özdeşlik teoremini (@thm:rft-identity) ispatlar. Kısım 5, interpolasyon polinomunu Lagrange biçiminde kurar. Sık görülen hatalar, $x - a$ içindeki $a$'nın işareti (@pit:rft-sign, @pit:rft-root-sign) ve bir değer örüntüsünün sonraki değeri belirlediği inancıdır (@pit:rft-next-term).
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir polinomun $x - a$ ya da $ax - b$ ile bölümünden kalanı bölme yapmadan bulmak ve bunu bilinmeyen katsayıları bulmak için kullanmak;
2. çarpan teoremini ifade etmek ve ispatlamak, bazı kökleri bildiğinizde polinomları çarpanlarına ayırmak için kullanmak;
3. $n$. dereceden bir polinomun en çok $n$ kökü olduğunu ve $n \ge 1$ ise bu polinomun grafiğinin yatay bir doğruyla en çok $n$ noktada kesiştiğini ispatlamak;
4. derecesi en çok $n$ olan ve $n + 1$ farklı noktada aynı değeri alan iki polinomun katsayılarının aynı olduğunu ispatlamak ve bilinmeyen katsayıları bir karşılaştırmayla bulmak;
5. verilen noktalardan geçen en küçük dereceli polinomu bulmak ve bir değer listesinin sonraki değeri neden belirlemediğini açıklamak.

## Başlamadan önce

S15, Bölüm 3'teki [[polynomial|polinomları]], [[polynomial-degree|dereceyi]] ve [[leading-coefficient|baş katsayıyı]] bilmeniz gerekir. İspatlar oradan iki bilgiyi kullanır: toplamın derecesi (@prop:poly-degree-sum) ve çarpımın derecesi (@prop:poly-degree-product). Bir polinomun [[root-of-polynomial|köklerini]] ve S15, Bölüm 6'daki sıfır çarpım özelliğini (@thm:zp-zero-product) bilmeniz gerekir. Bölüm 7'den bölme teoremi (@thm:pdiv-division) ve Horner yöntemi (@thm:pdiv-synthetic) gerekir.

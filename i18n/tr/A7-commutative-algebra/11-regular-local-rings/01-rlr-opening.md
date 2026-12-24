---
title: "Pürüzsüz ve tekil noktalar"
label: sec:rlr-opening
source: content/A7-commutative-algebra/11-regular-local-rings/01-rlr-opening.md
source_hash: "f7268e36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir eğrinin iki noktası

$k$ bir cisim ve $B = k[x, y]/(y^2 - x^3)$, sivri noktanın halkası olsun. $B$ içindeki sınıfları da $x$ ve $y$ ile yazarız. $(0, 0)$ ve $(1, 1)$ noktaları $B$'nin maksimal ideallerinden ikisini ve iki yerel halka verir. İki yerel halkanın da boyutu $1$'dir. Maksimal ideallerinin ihtiyaç duyduğu üreteçleri sayarız.

*$(1, 1)$'de.* $u = x - 1$ ve $v = y - 1$ koyun. Maksimal ideal $\mathfrak{m} = (u, v)$'dir ve $(1 + v)^2 = (1 + u)^3$ denklemi şu hâle gelir:
$$ v(2 + v) = u(3 + 3u + u^2) . $$ {#eq:rlr-smooth-point}
$k$ içinde $2 \ne 0$ ise $2 + v$, noktadaki değeri $2$ olduğundan yerel halkanın tersinir bir elemanıdır. Demek ki $v$, $u$'nun bir katıdır ve $\mathfrak{m} = (u)$ olur. $k$ içinde $2 = 0$ ise $3 \ne 0$'dır. Bu kez $3 + 3u + u^2$ tersinirdir ve $\mathfrak{m} = (v)$ olur. Her karakteristikte tek bir üreteç yeter.

*$(0, 0)$'da.* Bu kez $\mathfrak{m} = (x, y)$'dir ve $y^2 = x^3$ denkleminin doğrusal terimi yoktur. $\mathfrak{m}^2$ ideali $x^2$, $xy$ ve $y^2$ ile üretilir. Demek ki denklem, $\mathfrak{m}^2$ modülünde $x$ ile $y$ arasında hiçbir bağıntı vermez ve sonraki kısım bunu, $\mathfrak{m}$'nin iki üretece ihtiyaç duyduğunun bir ispatına dönüştürür.

Demek ki boyutu $1$ olan halkanın maksimal idealinin üreteci pürüzsüz noktada bir tane, sivri noktada iki tanedir. @eq:hsam-embedding gereğince üreteç sayısı hiçbir zaman boyutun altında değildir. Sivri nokta bir fazlalık olarak görülür.

## Halkanın içindeki türev

$(1, 1)$'de @eq:rlr-smooth-point, $\mathfrak{m}^2$ modülünde $2v \equiv 3u$ olduğunu söyler. Bunu @fig:rlr-opening içindeki $2(y - 1) = 3(x - 1)$ teğet doğrusuyla karşılaştırın. $\mathfrak{m}/\mathfrak{m}^2$'ye geçmek, türevin yaptığı gibi, mertebesi $2$ ve daha büyük olan bütün terimleri atar ve bir limite ihtiyaç duymaz. Yöntemin her cisim üzerinde, hatta sayı halkaları için bile işlemesinin nedeni budur. $\mathbb{Z}[\sqrt{-3}]$ içinde $\mathfrak{p} = (2, 1 + \sqrt{-3})$ asalı, yerel halkasında iki üretece ihtiyaç duyar; oysa o halkanın boyutu $1$'dir (@exr:rlr-sqrt3). Bu asalda $\mathbb{Z}[\sqrt{-3}]$'ün bir köşesi vardır ve Bölüm 5'teki $\mathbb{Z}[\omega]$ onu onarır.

Bu bölümdeki her halka değişmelidir. Bir $(A, \mathfrak{m}, k)$ yerel halkasının maksimal ideali $\mathfrak{m}$, kalan sınıfı cismi $k = A/\mathfrak{m}$'dir. Bir halka bir $k$ cismini içeriyorsa ve koordinatları $k$ içinde olan bir noktada bir yerel halka alırsak kalan sınıfı cismi yine $k$'dir.

::: check chk:rlr-opening
1. $x - 4$ ve $y - 8$'den hangileri, $\mathbb{Q}$ üzerinde $y^2 = x^3$'ün $(4, 8)$'deki yerel halkasının maksimal idealini üretir?
2. $xy = 0$ eksenlerinin orijindeki yerel halkasının boyutu $1$'dir. Maksimal idealinin kaç üretece ihtiyacı var gibi görünüyor?
3. Karakteristik $3$ iken $x - 1$ ve $y - 1$'den hangisi, sivri noktanın eğrisinin $(1, 1)$ noktasındaki maksimal ideali üretir?
:::

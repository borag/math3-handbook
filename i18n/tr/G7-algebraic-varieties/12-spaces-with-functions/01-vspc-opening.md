---
title: "Çevreleyen uzayı olmayan bir eğri"
source: content/G7-algebraic-varieties/12-spaces-with-functions/01-vspc-opening.md
source_hash: "9e890178"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndirgenemez bir projektif eğriden, çevresindeki uzayı unuttuğumuzda geriye ne kalır? Noktalar kalır. Kapalı kümeler kalır: bunlar sonlu kümeler ve eğrinin tamamıdır. Bir de her açık küme üzerinde regüler fonksiyonlar kalır. Bu bölümün iddiası, bunun yettiğidir.

## Doğru, iki sayfadan

$U_0$ ve $U_1$, $\mathbb{P}^1$'in $x_0 \ne 0$ ve $x_1 \ne 0$ afin parçaları, $t = x_1/x_0$ ve $s = x_0/x_1$ de koordinatları olsun. $\mathbb{P}^1$'in her noktası bir sayfadadır ve $t \ne 0$ olan bir nokta, $s = 1/t$ ile, iki sayfada da bulunur. $\mathbb{P}^1$ üzerindeki bir regüler fonksiyon, ortak kısımda çakışan, yani $f(t) = g(1/t)$ olan bir $f(t)$ ve $g(s)$ polinom çiftidir. Sol tarafta $t$'nin negatif kuvvetleri, sağ tarafta ise pozitif kuvvetleri yoktur. Demek ki ikisi de aynı sabittir. Bunu Bölüm 3'te $\mathbb{P}^1$'in formlarıyla ispatladık (@cor:mrat-constant). Bu kez iki sayfa ve $s = 1/t$ kuralı yetti.

::: example ex:vspc-origins (Doğrunun iki yapıştırması)
$\mathbb{A}^1$'in, koordinatları $t$ ve $s$ olan iki $X_1$ ve $X_2$ kopyasını alın. İki kopyada da açık küme, orijini çıkarılmış doğru olsun.

1. $s = 1/t$ ile yapıştırın. Birinci sayfadaki bir $t \to 0$ noktası, ikinci sayfada bir $s \to \infty$ noktasıdır. İki orijin birbirinden uzaktadır ve sonuç $\mathbb{P}^1$'dir.
2. $s = t$ ile yapıştırın. Her $t \ne 0$ noktası iki sayfada da aynı yerdedir ve yalnızca iki $o_1$ ve $o_2$ orijini farklıdır. Bu, *iki orijinli doğrudur*.

İkinci uzayda regüler fonksiyonlar $o_1$'i $o_2$'den ayırmaz. $o_1$'in yakınındaki bir fonksiyon, $b(0) \ne 0$ olan polinomların bir $a/b$ oranıdır. Aynı oran, $o_2$'nin yakınında aynı değeri alan bir fonksiyondur.
:::

::: check chk:vspc-opening
1. $\operatorname{char} k \ne 2$ için, $\mathbb{A}^1$'in iki kopyasını orijinleri dışında $s = 2/t$ ile yapıştırın. Sonuç $\mathbb{P}^1$'e izomorf mudur?
2. İki orijinli doğru için hangi $f(t)$, $g(s)$ polinom çiftleri ortak kısımda çakışır?
3. $\mathbb{P}^1$'in $t = 0$ ve $s = 0$ noktalarında regüler olan ve orada farklı değerler alan bir fonksiyon bulun.
:::

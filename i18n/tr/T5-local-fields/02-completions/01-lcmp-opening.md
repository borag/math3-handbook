---
title: "Aynı basamaklar iki kez"
source: content/T5-local-fields/02-completions/01-lcmp-opening.md
source_hash: "482ada6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir kural

T2, $p$-adik sayılar bölümünü $\mathbb{Q}_7$'deki $x^2 = 2$ denklemiyle açtı. 3 ile başlayan çözümün basamakları şunlardır:
$$ 3, \; 1, \; 2, \; 6, \; 1, \; 2, \; 1, \; 2, \; \ldots $$ {#eq:lcmp-root-two}
Bir sonraki basamağı nasıl buluruz? $x_n$'nin, $x_n \equiv 3 \pmod 7$ ve $x_n^2 \equiv 2 \pmod{7^n}$ olan bir tam sayı olduğunu varsayın. Bilinmeyen bir $s$ basamağıyla $x_{n + 1} = x_n + s \cdot 7^n$'yi deneyin. $7^{n + 1}$ modülünde karesi $x_n^2 + 2x_ns \cdot 7^n$'dir ve $2x_n \equiv 6 \equiv -1 \pmod 7$'dir. Demek ki $s$ üzerindeki koşul şudur:
$$ s \equiv \frac{x_n^2 - 2}{7^n} \pmod 7 . $$
$x_1 = 3$ için bu kesir $\frac{9 - 2}{7} = 1$'dir. $x_2 = 3 + 7 = 10$ için $\frac{98}{49} = 2$'dir. $x_3 = 10 + 2 \cdot 49 = 108$ için $\frac{11662}{343} = 34 \equiv 6$'dır. Bunlar @eq:lcmp-root-two içindeki 1, 2 ve 6 basamaklarıdır.

Şimdi $\mathbb{F}_7[[t]]$ kuvvet serileri halkasını ve $y^2 = 1 + t$ denklemini alın. $y_n$, sabit terimi 1 olan ve $y_n^2 \equiv 1 + t \pmod{t^n}$ olan bir polinom olsun. $y_{n + 1} = y_n + st^n$'yi deneyin. $t^{n + 1}$ modülünde kare $y_n^2 + 2st^n$'dir, dolayısıyla şu geçerlidir:
$$ 2s = \text{şu kuvvetin katsayısı: } t^n \text{, şu ifadede: } 1 + t - y_n^2 . $$
$y_1 = 1$ için bu, $2s = 1$ ve $s = 4$ verir. $y_2 = 1 + 4t$ için $y_2^2 = 1 + 8t + 16t^2 = 1 + t + 2t^2$'dir, dolayısıyla $2s = -2$ ve $s = 6$ olur. $y_3 = 1 + 4t + 6t^2$ için $y_3^2$'deki $t^3$'ün katsayısı $2 \cdot 4 \cdot 6 = 48 = 6$'dır, dolayısıyla $2s = -6 = 1$ ve $s = 4$ olur. Katsayılar $1, 4, 6, 4, \ldots$'dir.

İki kural aynı kuraldır. Bir yaklaşım, birinci durumda 7, ikinci durumda $t$ olan tek bir elemanın $n$-inci kuvveti modülünde doğrudur. Hata bu kuvvete bölündüğünde elde edilen elemanın $\mathbb{F}_7$'de bir sınıfı vardır ve $\mathbb{F}_7$'deki bir doğrusal denklem bir sonraki basamağı verir.

## Eldeli ve eldesiz

Şimdi sonuçları çarpmayla kontrol edin. $a_0, a_1, a_2, a_3$ basamaklarını alın ve $c_n = \sum_{i + j = n} a_ia_j$ toplamlarını hesaplayın. $3, 1, 2, 6$ için bunlar $9, 6, 13, 40$'tır. $\mathbb{Q}_7$'de bu sayılar basamak değildir. $9 = 2 + 1 \cdot 7$ yazıyor, 2'yi tutuyor ve 1'i elde olarak aktarıyoruz. Sonra $6 + 1 = 0 + 1 \cdot 7$, $13 + 1 = 0 + 2 \cdot 7$ ve $40 + 2 = 0 + 6 \cdot 7$ olur. Karenin basamakları $2, 0, 0, 0$'dır. Seri için toplamlar $1, 8, 28, 56$'dır. Bunların her birini 7 modülünde indirgiyor ve $1 + t$'nin katsayıları olan $1, 1, 0, 0$'ı elde ediyoruz. @fig:lcmp-opening içindeki (b) parçasındaki gibi, hiç elde aktarılmaz.

İkinci problemde $t = 7$ koyun. O zaman $\mathbb{Q}_7$'de $\sqrt 8$'i, yani resmin (a) parçasındaki kökü ararız.

::: example ex:lcmp-root-eight ($1 + 7$'nin karekökü)
1 basamağıyla başlayın. $x_1 = 1$ için kural $2s \equiv \frac{8 - 1}{7} = 1$ ister, dolayısıyla, seride olduğu gibi, $s = 4$ ve $x_2 = 29$ olur. Sonra $29^2 = 841 = 8 + 17 \cdot 49$'dur, dolayısıyla $2s \equiv -17 \equiv 4 \pmod 7$ ve $s = 2$ olur. Serinin bu konumunda 6 vardır. Nedeni bir eldedir: $(1 + 4 \cdot 7)^2 = 1 + 8 \cdot 7 + 16 \cdot 49$'da $8 = 1 + 7$ katsayısı 49'un konumuna bir tane daha ekler. Demek ki 16, 17 olur.

Bir sonraki yaklaşım $x_3 = 29 + 2 \cdot 49 = 127$'dir ve $127^2 = 16129 = 8 + 47 \cdot 343$'tür. Şimdi $2s \equiv -47 \equiv 2$'dir, dolayısıyla $s = 1$ ve $x_4 = 470$ olur. $\sqrt 8$'in basamakları $1, 4, 2, 1, \ldots$, $\sqrt{1 + t}$'ninkiler ise $1, 4, 6, 4, \ldots$'dir.
:::

Bir elde daha yüksek kuvvetlere geçer ve hiç geri dönmez. Demek ki bir toplamın ya da bir çarpımın en düşük basamağı eldelere bağlı değildir. $s$ için doğrusal denklemin her iki cisimde de aynı olmasının nedeni budur.

## Bu bölüm ne sorar

Üç şey kullandık. Burada 7 ya da $t$ olan bir $\pi$ elemanıyla bir halka vardır ve $\pi$ modülündeki sınıflar $\mathbb{F}_7$ cismini oluşturur. Sonsuz bir basamak dizisinin bir limiti vardır. Ve limit denklemi çözer. Aşağıdaki kısımlar bunu kesinleştirir.

@sec:lcmp-completion bir cismi tamlar ve değerler grubunun ve kalan sınıfı cisminin aynı kaldığını gösterir. @sec:lcmp-series ve @sec:lcmp-expansion basamakları elemanlara ve elemanları basamaklara dönüştürür. @sec:lcmp-laurent eldesiz cismi kurar. @sec:lcmp-local-fields bir topoloji sorusunu yanıtlar: hangi cisimlerde yalnızca sonlu sayıda farklı basamak vardır, öyle ki tam sayılar halkasındaki her dizinin yakınsak bir alt dizisi olur? Son kısımlar çarpımsal grubu betimler, cisimleri aritmetiğin içinde bulur ve sonlu bir duyarlıkla hesap yapar.

::: check chk:lcmp-opening
1. $\mathbb{F}_7$ üzerinde $\sqrt{1 + t}$'nin beşinci katsayısını, yani $t^4$'ünkini bulun.
2. $(1 + t)^4$'ün $\mathbb{F}_7[[t]]$'de $t^7$ modülünde $1 + t$'nin bir karekökü olduğunu gösterin. Yukarıdaki katsayılarla karşılaştırın.
3. Kural, $\mathbb{F}_2$ üzerinde karekökler için geçersizdir. Hangi adımda bozulur?
:::

---
title: Normal örnekler
source: content/P1-probability/13-simulation/05-sim-normal.md
source_hash: "2a6c4129"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal dağılımın kantil fonksiyonunun bir formülü yoktur. George Box ve Mervin Muller 1958'de, iki düzgün sayıdan iki normal sayı üreten ve hiç reddetme gerektirmeyen kesin bir yöntem buldu [@box1958].

## Box-Muller dönüşümü

::: theorem thm:box-muller (Box-Muller dönüşümü)
$U_1$ ve $U_2$, $(0, 1)$ üzerinde bağımsız ve düzgün olsun. Şunları tanımlayın:
$$ R = \sqrt{-2 \ln U_1} , \qquad \Theta = 2\pi U_2 , \qquad Z_1 = R \cos\Theta , \qquad Z_2 = R \sin\Theta . $$
O zaman $Z_1$ ve $Z_2$ bağımsızdır ve her biri standart normaldir.
:::

::: lean thm:box-muller
:::

İspatı @exr:sim-box-muller-full alıştırmasına bırakıyoruz. Bu alıştırma, $(Z_1, Z_2)$ yoğunluğunu @ex:jd-polar-normal örneğindeki gibi hesaplar ve ispatı N2'ye dayanan @thm:jd-change-of-variables teoremini Bölüm 7'den alır. Bu teorem şunu söyler: $T$, düzlemin açık kümeleri arasında, $S$ tersi de pürüzsüz olan pürüzsüz bir birebir örten fonksiyonsa $T(X, Y)$'nin yoğunluğu $f(S(u, v)) \, |J_S(u, v)|$ olur. Burada $f$, $(X, Y)$'nin yoğunluğudur ve $J_S$, $S$'nin Jacobi determinantıdır.

::: algorithm alg:box-muller (Box-Muller dönüşümü)
Girdi: bir düzgün sayı kaynağı. Çıktı: iki bağımsız standart normal örnek.

1. $(0, 1]$ üzerinde düzgün $U_1$ ve $[0, 1)$ üzerinde düzgün $U_2$ çekin.
2. $R = \sqrt{-2 \ln U_1}$ ve $\Theta = 2\pi U_2$ değerlerini hesaplayın.
3. $R \cos\Theta$ ve $R \sin\Theta$ değerlerini döndürün.
:::

::: lean alg:box-muller
:::

@fig:box-muller içindeki resim dönüşümün ne yaptığını gösteriyor. $u_1 < e^{-2} \approx 0.135$ şeridi, yarıçapı 2 olan çemberin dışına gider ve bu, $\mathbb{P}(Z_1^2 + Z_2^2 > 4) = e^{-2}$ olasılığıdır.

::: figure fig:box-muller {fig=p1-box-muller width=1}
Box-Muller dönüşümü. (a) Birim karede 1000 düzgün nokta; $u_1 = 0.05, 0.3, 0.8$ düşey doğruları ve $u_2 = 0.125, 0.375, 0.625, 0.875$ yatay doğruları ile. (b) Görüntüleri: bağımsız standart normal sayılardan oluşan 1000 ikili. Düşey doğrular yarıçapları $2.45$, $1.55$ ve $0.67$ olan çemberlere, yatay doğrular köşegenler boyunca uzanan ışınlara gider.
:::

## Kutupsal yöntem

Sinüs ve kosinüs zaman harcar. George Marsaglia ve Thomas Bray, 1964'te bunlardan kaçınmanın bir yolunu buldu [@marsaglia1964].

::: example ex:sim-polar-method (Çözümlü bir örnek: kutupsal yöntem)
$S = V_1^2 + V_2^2$ için $0 < S < 1$ olana kadar, $(-1, 1)$ üzerinde bağımsız ve düzgün $V_1$ ve $V_2$ çekin. Bu, kareden diske doğru bir reddetmedir ve kabul oranı $\frac\pi4$'tür. Sonra $i = 1, 2$ için $Z_i = V_i \sqrt{-2 \ln S / S}$ değerini döndürün. Kabul edildiği verildiğinde $S$, $(0, 1)$ üzerinde düzgündür. $(V_1, V_2)$ noktasının açısı da düzgündür ve $S$'den bağımsızdır (@exr:sim-polar-method). Bu yüzden $V_1 / \sqrt S$ ve $V_2 / \sqrt S$, düzgün bir açının kosinüsü ve sinüsüdür. $\sqrt{-2 \ln S}$ ise $U_1 = S$ alındığında @thm:box-muller teoremindeki $R$'dir.
:::

## Diğer normal dağılımlar

Standart normal dağılım, afin dönüşümlerle diğer bütün normal dağılımları verir (@thm:normal-affine): $\mu + \sigma Z$ değişkeninin dağılımı $\mathcal N(\mu, \sigma^2)$'dir. Verilen bir korelasyona sahip ikililer de aynı yolla elde edilir.

::: example ex:sim-bivariate-normal (Çözümlü bir örnek: korelasyonlu normal ikililer)
$Z_1$ ve $Z_2$ bağımsız ve standart normal olsun, $-1 < \rho < 1$ olsun ve $X = Z_1$, $Y = \rho Z_1 + \sqrt{1 - \rho^2} \, Z_2$ tanımlayın. O zaman @thm:variance-of-sum ile $\operatorname{Var}(Y) = \rho^2 + (1 - \rho^2) = 1$ olur ve @prop:jd-covariance-rules ile $\operatorname{Cov}(X, Y) = \rho$ olur. Böylece $(X, Y)$, @def:bivariate-normal tanımındaki, korelasyonu $\rho$ olan standart iki değişkenli normal ikilidir.
:::

::: pitfall pit:sim-sum-of-twelve (On iki düzgün sayı bir normal sayı değildir)
Eski programlar normal bir örneği $U_1 + \dots + U_{12} - 6$ olarak üretir. Merkezî limit teoremine göre dağılımı $\mathcal N(0, 1)$'e yakındır: ortalama 0 ve varyans $12 \cdot \frac1{12} = 1$'dir. Ama toplam $[-6, 6]$ aralığında kalır, bu yüzden kuyruklar yanlıştır. Gerçek $\mathbb{P}(|Z| > 6)$ olasılığı yaklaşık $2 \cdot 10^{-9}$'dur, toplam ise 0 verir. Nadir olayların bu örnekleyiciyle simülasyonu yanlış yanıtlar verir. Box-Muller dönüşümü kesindir ve daha ucuzdur.
:::

::: check chk:sim-normal
1. Düzgün sayılar $u_1 = e^{-2}$ ve $u_2 = \frac14$ olsun. Box-Muller ikilisini hesaplayın.
2. Standart normal bir $Z$ örneğinden $\mathcal N(5, 4)$ örneğini nasıl elde edersiniz?
3. Kutupsal yöntemde düzgün ikililerin hangi oranı reddedilir?
:::

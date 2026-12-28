---
title: Alıştırmalar
source: content/S24-precalculus/11-fitting-models/exercises.md
source_hash: "a1d85674"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fit-which-table {level=1}
Her tabloda $x = 0, 1, 2, 3, 4$ vardır. Tablonun doğrusal mı, ikinci dereceden mi, üstel mi olduğuna karar verin ve formülünü bulun: (a) $7, 10, 13, 16, 19$; (b) $2, 6, 18, 54, 162$; (c) $5, 4, 7, 14, 25$; (d) $64, 48, 36, 27, 20.25$.
:::

::: exercise exr:fit-quadratic-table {level=1}
$x = 10, 20, 30, 40, 50$ ve $y = 26, 84, 182, 320, 498$ olan tablo için bir model bulun.
:::

::: exercise exr:fit-ball {level=1}
Bir top yukarı doğru atılıyor. $t = 0$ ile $t = 2$ arasında her yarım saniyede metre cinsinden yüksekliği $1.5$, $6.275$, $8.6$, $8.475$ ve $5.9$ olarak ölçülüyor. Yükseklik için ikinci dereceden bir model bulun ve bu modelle topun en yüksek noktasını bulun.
:::

::: exercise exr:fit-iodine {level=1}
Bir iyot-131 örneği, 2 günde bir ölçüldüğünde dakikada 1000, 841, 707, 595 ve 500 sayım veriyor. Sayımların sabit bir çarpanla azaldığını gösterin. Günlük çarpanı ve yarı ömrü bulun.
:::

::: exercise exr:fit-semilog-read {level=1}
Bir veri kümesinin noktaları, yarı logaritmik çizimde $(0, 1.2)$ ve $(10, 2.0)$ noktalarından geçen doğru üzerinde duruyor. $y = a\,b^x$ üstel modelini, $x$ her 1 arttığında yüzde kaç büyüdüğünü ve ikiye katlanma süresini bulun.
:::

::: exercise exr:fit-power-table {level=2}
Bir tabloda $x = 1, 2, 4, 8$ ve $y = 5, 14.1, 40, 113$ vardır. $x$ her ikiye katlandığında $y$'nin hemen hemen aynı çarpanla çarpıldığını gösterin. @prop:fit-scaling kullanarak bir kuvvet modeli bulun.
:::

::: exercise exr:fit-moons {level=2}
Jüpiter'in dört büyük uydusunun Jüpiter'e uzaklıkları $a$ (bin km cinsinden) ve periyotları $T$ (gün cinsinden) şöyledir.

| Uydu | Io | Europa | Ganymede | Callisto |
|---|---|---|---|---|
| $a$ | 421.7 | 671.0 | 1070.4 | 1882.7 |
| $T$ | 1.769 | 3.551 | 7.155 | 16.689 |

Io ile Callisto'dan geçen log-log doğrusunun eğimini bulun. Her uydu için $\frac{T^2}{a^3}$ değerini hesaplayın ve Kepler yasasının ne öngördüğünü söyleyin.
:::

::: exercise exr:fit-soup {level=2}
20 derecelik bir odada bir kâse çorba 10 dakikada 85 dereceden 60 dereceye soğuyor. @prop:fit-newton kullanarak çorbanın ne zaman 40 dereceye ineceğini bulun.
:::

::: exercise exr:fit-tide {level=2}
Bir limanda suyun yüksekliği, saat 3:00'teki met zamanında $5.2$ m, cezir zamanında $1.0$ m olur. Gelgitin periyodu $12.4$ saattir. $t$ gece yarısından sonraki saat olmak üzere $h = D + A\cos\left(\frac{2\pi}{P}(t - t_0)\right)$ biçiminde bir model bulun. Öğle vaktindeki yüksekliği ve bir sonraki met zamanını bulun.
:::

::: exercise exr:fit-six-points {level=2}
$x = 1, 2, 3, 4, 5, 6$ ve $y = 3.1, 4.8, 7.2, 8.9, 11.1, 12.9$ noktalarına iki grup yöntemiyle bir doğru uydurun. Artıkları bulun, artık grafiğini çizin ve bir doğrunun iyi bir model olup olmadığına karar verin.
:::

::: exercise exr:fit-salary {level=2}
İki iş de yılda 600 000 lirayla başlıyor. A işinde maaş her yıl 30 000 lira artıyor, B işinde ise her yıl $\%4$ artıyor. Fiyatların değişmediğini varsayın. Her biri için bir model yazın. B işi ilk kez kaç yıl sonra daha çok ödüyor? B işinin bir noktada A işini neden geçmesi gerektiğini açıklayın.
:::

::: exercise exr:fit-room {level=3}
Soğuyan bir cismin sıcaklığı, eşit aralıklı üç zamanda 80, 50 ve 35 derecedir. @prop:fit-newton varsayımıyla odanın $R$ sıcaklığını bulun. Sonra genel olarak, eşit aralıklı üç sıcaklık $T_0$, $T_1$, $T_2$ için şu eşitliğin sağlandığını gösterin:
$$ R = \frac{T_0 T_2 - T_1^2}{T_0 + T_2 - 2T_1}. $$
:::

::: exercise exr:fit-wrong-plot {level=3}
$y = 2^x$ fonksiyonunun $x = 1, 2, 4, 8$ noktalarını log-log çizimde işaretleyin. Komşu noktalar arasındaki üç parçanın eğimlerini bulun ve noktaların bir doğru üzerinde olmadığını gösterin. Sonra $y = x^2$ fonksiyonunun $x = 1, 2, 3, 4$ noktalarının yarı logaritmik çizimde de bir doğru üzerinde olmadığını gösterin.
:::

::: exercise exr:fit-hooke {level=3}
Bir yay, $x = 1$, 2, 3 ve 4 newton yük altında $y = 2.0$, $4.1$, $5.9$ ve $8.1$ cm uzuyor. Hooke yasası $y = mx$ der. Artıkların kareleri toplamının şu olduğunu gösterin:
$$ S(m) = \sum y_i^2 - 2m\sum x_iy_i + m^2\sum x_i^2, $$
ve bu toplamın en küçük değerini $m = \frac{\sum x_iy_i}{\sum x_i^2}$ için aldığını gösterin. Bu yay için $m$ değerini bulun.
:::

::: exercise exr:fit-converse {level=4}
Bir tablonun adımları eşit ve $h$ olsun, bütün $k$. farkları da $s \ne 0$ sayısına eşit olsun. Tablonun noktalarının $k$. dereceden bir polinom üzerinde olduğunu ispatlayın. Bu, @prop:fit-degree önermesinin karşıtıdır.
:::

## Konuşalım

1. Bir gazete, yeni bir telefonun altı aylık satışlarına üstel bir model uyduruyor ve beş yıllık satışları öngörüyor. Önce ne sorardınız?
2. Kepler yasasını altı gezegenden buldu ve yasa sonradan bulunan gezegenler için de geçerli kalıyor. Nüfus sayımı modeli sekiz sayıma uydu ve 40 yıl içinde başarısız oldu. Farkı ne yaratıyor?
3. En küçük kareler yöntemi neden artıkların kendilerini değil, karelerini topluyor? Düz toplamda ne ters giderdi?

Proje: Bir fincan sıcak suyun soğumasını ölçün. Yarım saat boyunca iki dakikada bir sıcaklığını ve odanın sıcaklığını kaydedin. Sıcaklığı çizin, sonra odanın sıcaklığıyla farkın logaritmasını çizin. İkinci çizime bir doğru uydurun, @prop:fit-newton modelini yazın ve artık grafiğini çizin.

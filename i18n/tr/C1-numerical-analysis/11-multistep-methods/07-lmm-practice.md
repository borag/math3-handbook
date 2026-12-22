---
title: Uygulamada çok adımlı yöntemler
source: content/C1-numerical-analysis/11-multistep-methods/07-lmm-practice.md
source_hash: "7beabd83"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki teori sabit bir adım uzunluğu kullanır. Bir program ayrıca yöntemi başlatmalı, adım uzunluğunu değiştirmeli ve mertebeyi seçmelidir. Bu kısım programların bunu nasıl yaptığını anlatır, sonra sabit adımlı Adams yöntemlerini Kepler problemi üzerinde @sec:osm-step-control kısmındaki Dormand-Prince çiftiyle karşılaştırarak test eder.

## Başlama, adım uzunluğunu ve mertebeyi değiştirme

*Başlangıç değerleri.* $y_1, \dots, y_{k - 1}$ değerlerinin hataları $O(h^{p})$ olmalıdır (@thm:lmm-order-convergence). Programlarımız bunları klasik Runge-Kutta yöntemiyle hesaplar. Aşağıdaki Kepler denemeleri her başlangıç adımı için 8 Runge-Kutta alt adımı kullanır, böylece başlangıç hataları yöntemin hatalarının çok altında kalır. Pek çok program ikinci bir yöntemden kaçınır: mertebesi 1 ya da 2 olan tek adımlı Adams yöntemiyle ve küçük bir adımla başlar, geçmiş değerler biriktikçe mertebeyi ve adımı artırır.

*Adım uzunluğunu değiştirme.* Geçmiş değerler eski adım uzunluğuyla bir ızgara üzerinde durur. Bir program $h$'yi değiştirmek için geçmiş değerleri yeni ızgaraya interpole eder ya da geçmiş adım uzunluklarına bağlı katsayılar kullanır. Üçüncü bir yol, interpolasyon polinomunun kendisini $h^{j} y^{(j)}/j!$ ölçekli türevleriyle saklar: [Nordsieck vektörü]{.idx}. O zaman $h$'nin değişmesi yalnızca bu vektörün elemanlarını yeniden ölçekler. Bunların her biri dikkat ister: adım uzunluğunun sık sık değiştirilmesi sıfır kararlılığı bozabilir [@hairer1993, Bölüm III].

*Mertebeyi değiştirme.* Her mertebeden Adams yöntemi aynı geçmiş değerleri kullanır. Bu yüzden bir program Milne tekniğiyle $p - 1$, $p$ ve $p + 1$ mertebeleri için yerel hatayı kestirebilir. Sonra bir sonraki adımın en büyük olmasına izin veren mertebeyi seçer. Gear'ın programları [@gear1971] ve onların devamı olan programlar adım uzunluğunu ve mertebeyi bu yolla değiştirir. Mertebe 1'den başlarlar ve çözüm pürüzsüz kaldıkça mertebeyi artırırlar.

## Kepler problemi

Bir cisim sabit bir çekim merkezi etrafında hareket eder:
$$ q'' = -\frac{q}{\lvert q \rvert^{3}} , \qquad q(0) = (1 - e, 0) , \quad q'(0) = \Big( 0, \sqrt{\tfrac{1 + e}{1 - e}} \Big) , $$ {#eq:lmm-kepler}
burada $q \in \mathbb{R}^{2}$ ve $\lvert q \rvert$ Öklid uzunluğudur. Yörünge, dış merkezliği $e$ ve periyodu $2 \pi$ olan bir elipstir. Birinci mertebeden bir sistem olarak $d = 4$ olur. Kesin çözüm Kepler denkleminden çıkar, böylece hata her adımda ölçülebilir. Cisim en yakın nokta olan $q(0)$ civarında en hızlı hareket eder; sabit bir adım, başka herhangi bir yerde fazla büyük olmadan önce orada fazla büyük olur.

@fig:lmm-kepler içindeki resim, $e = 0.5$ için AB4'ü ve mertebesi 4 olan PECE çiftini 10 periyot boyunca gösterir. Periyot başına 400 adımla AB4'ün en büyük hatası ilk periyotta $2.8 \cdot 10^{-3}$'ten onuncu periyotta $1.8 \cdot 10^{-2}$'ye çıkar. Bunun büyük kısmı fazdaki bir hatadır: cisim doğru elips üzerinde geç ya da erken kalır. PECE çifti $1.2 \cdot 10^{-4}$ ile $1.2 \cdot 10^{-3}$ arasında kalır: değerlendirme sayısı iki katıdır, ama hata AB4'ün hatasının onda birinden küçüktür. Periyot başına 200 adımla ikisi de zayıftır ve PECE hataları dördüncü periyottan sonra hızla büyür. (a) paneli, periyot başına 100 adımlı AB4 yörüngesinin merkez etrafında yavaşça nasıl döndüğünü gösterir.

::: figure fig:lmm-kepler {fig=c1-lmm-kepler width=0.95}
$e = 0.5$ için Kepler problemi, 10 periyot boyunca. (a) Periyot başına 100 adımlı AB4 yörüngesi (siyah) ve kesin elips (gri); hesaplanan yörünge yavaşça döner. (b) Her periyottaki en büyük hata, logaritmik ölçekte; AB4 ve mertebesi 4 olan PECE çifti için, periyot başına 200 ve 400 adımla. 400 adımla PECE hataları $1.2 \cdot 10^{-3}$'ün altında kalır, AB4 hataları ise $1.8 \cdot 10^{-2}$'ye kadar büyür.
:::

## Çok adımlı yöntemler ve Runge-Kutta yöntemleri

Mertebesi $p$ olan PECE çifti adım başına iki, Dormand-Prince çifti ise kabul edilen adım başına altı değerlendirme yapar. @fig:lmm-work içindeki resim, 10 periyot boyunca hatayı $f$ değerlendirmelerinin sayısıyla karşılaştırır: sabit adımlı, mertebeleri 2, 4 ve 6 olan PECE çiftleri için. Ayrıca adım uzunluğu kontrollü Dormand-Prince'i $10^{-5}$ ile $10^{-12}$ arasındaki toleranslarla gösterir.

$e = 0.2$ için yörünge çembere yakındır ve sabit bir adım ona uyar. Mertebesi 6 olan çift $10^{-8}$ hatasına yaklaşık 8000 değerlendirmeyle ulaşır; Dormand-Prince ise 15 000'den fazla değerlendirme gerektirir. Mertebesi 4 olan çift, mertebesi 5 olan Dormand-Prince'in gerisinde kalır. $e = 0.5$ için en yakın noktadaki hız en uzak noktadakinin üç katıdır ve sabit bir adım yörüngenin hızlı kısmına yetecek kadar küçük olmalıdır. Şimdi dört yöntemin en iyisi Dormand-Prince'tir, çünkü yavaş kısımda büyük adımlar atar. Gerçek bir Adams programı adımı ve mertebeyi değiştirir ve bu kaybın büyük kısmını geri kazanır.

::: figure fig:lmm-work {fig=c1-lmm-work width=0.95}
Kepler probleminin 10 periyot boyunca en büyük hatası, $f$ değerlendirmelerinin sayısına karşı. İki ölçek de logaritmiktir. Çizgiler, periyot başına 100 ile 3200 arasında sabit adımla mertebeleri 2, 4 ve 6 olan PECE çiftlerini gösterir. DoPri, adım uzunluğu kontrollü Dormand-Prince'tir. (a) Dış merkezlik 0.2: mertebesi 6 olan çiftin çizgisi en alttadır. (b) Dış merkezlik 0.5: en alttaki çizgi Dormand-Prince'e aittir.
:::

Bu resimler yaygın öğüdü destekler. Yüksek mertebeden Adams programları, $f$'nin pahalı olduğu ve zaman aralığının uzun olduğu pürüzsüz problemlerde verimlidir. Gezegen yörüngeleri buna örnektir: her değerlendirme birçok cismin kuvvetlerini toplar. Runge-Kutta programları daha basittir, yardım almadan başlar ve adım uzunluğunu bedavaya değiştirir. Bu yüzden ani değişimli ya da $f$'si ucuz problemlere uygundur. Katı problemlerde ikisi de yavaştır ve geriye doğru türev formülü yöntemleri devreye girer. Bu, Bölüm 12'nin konusudur.

::: pitfall pit:lmm-fixed-step
Adımı sabit olan çok adımlı bir yöntem, çözümün hızlı bir evresine tepki veremez. $e = 0.9$ için Kepler probleminde en yakın noktadaki hız, en uzak noktadaki hızın 19 katıdır. Yörüngenin çoğuna uyan bir adım, en yakın noktanın yakınında çok büyüktür. Adım uzunluğu kontrollü bir program kullanın ya da en azından farklı adımlarla yapılmış iki denemeyi karşılaştırın.
:::

::: check chk:lmm-practice
1. AB4, Kepler probleminde periyot başına 400 adımla çalıştırılıyor. 10 periyotta kaç $f$ değerlendirmesi yapar? Mertebesi 4 olan PECE çifti kaç değerlendirme yapar?
2. Bir Runge-Kutta yönteminin adım uzunluğunu değiştirmesi neden kolay, çok adımlı bir yöntemin değiştirmesi neden zordur?
3. Mertebesi 6 olan bir yöntemin başlangıç değerleri neden dikkatle hesaplanmalıdır?
:::

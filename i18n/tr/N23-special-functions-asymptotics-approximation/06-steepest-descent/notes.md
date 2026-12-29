---
title: Notlar
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/notes.md
source_hash: "4c6b4570"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1774'te Pierre-Simon Laplace, gözlenen bir olayın bilinmeyen nedeni hakkında ne söylediğini sordu [@laplace1774]. Birçok gözlemden sonra yanıt, sivri bir tepesi olan bir integraldir ve Laplace onun yerine Gauss fonksiyonunun integralini koydu. Yöntem onun adını taşır.

Durağan faz yöntemi, George Gabriel Stokes'a ve sonradan Lord Kelvin olan William Thomson'a aittir. Stokes onu, Airy integrali üzerine 1850 tarihli bir makalede kullandı [@stokes1883]. Bir dipnotta integrali, fazın durağan olduğu noktanın çevresinde üç parçaya ayırır ve baş terimi orta parçadan alır. Thomson'ın dört sayfalık makalesi Şubat 1887'de okundu [@thomson1887]. Tek bir itmenin suda hangi dalgaları oluşturduğunu sordu. Stokes'un ve Lord Rayleigh'nin dalga grupları için kullandığı girişim ilkesinden yola çıkar. İntegralin, küçük bir aralığın iki yanındaki parçalarının “birbirini yok eden girişimle sıfırlandığını” yazar. Bu aralıkta Taylor formülünün ikinci mertebeye kadar olan terimlerini tutar ve sınırları $-\infty$'dan $\infty$'a alır. Bu, bir derste görülen ilk ispat olmayı sürdürüyor. Fazın durağan olduğu yer, dalgaların grup hızıyla hareket eder.

Peter Debye en dik iniş yöntemini 1909'da, büyük argümanlar ve mertebeler için Bessel fonksiyonları üzerine bir makalede yayımladı [@debye1909]. @thm:sdpt-debye ve @exr:sdpt-debye-oscillating onun sonuçlarıdır. Bernhard Riemann'ın bu düşünceye kendisinden önce, hipergeometrik fonksiyonlar üzerine 1863 tarihli, Riemann'ın yayımlamadığı bir notta sahip olduğunu belirtti. Riemann onu zeta fonksiyonu için de kullandı. Carl Ludwig Siegel, Riemann'ın kâğıtlarını inceledi ve bunu 1932'de bildirdi [@siegel1932].

Clive Chester, Bernard Friedman ve Fritz Ursell, buluşan iki eyer noktasını 1957'de ele aldı [@chesterfriedmanursell1957]. Değişkeni, üs üçüncü dereceden bir polinom olacak şekilde değiştirirler ve o zaman Airy integrali ortaya çıkar.

## Buradan nereye

Bölüm 9, Bessel fonksiyonlarının büyük argümanlar için davranışını gerektirir ve oradaki integrallerin eyer noktaları bu bölümünkilerdir. N13'ün Bölüm 10'u çok değişkenli durağan fazı içerir. D2'de aynı yöntem, bu bölümün son kısmının gösterdiği gibi, bir kuvvet serisinin katsayılarının büyüklüğünü verir.

Fizikte parametre çoğu zaman $\frac1\hbar$'dır. Bütün yollar üzerinde bir toplam olan $\int e^{iS/\hbar}$ bu bölümün bir integrali değildir, çünkü yolların uzayı sonsuz boyutludur. Biçimsel hesabın baş terimi $S' = 0$ olan yollardan gelir ve bunlar klasik mekaniğin yollarıdır.

Karmaşık bir parametrenin argümanı değişirse, bir eyer noktasından çıkan en dik iniş yolu öteki eyer noktasıyla karşılaşabilir. Oradan sonra ikinci bir terim de sayılır. Bu yine @sec:asxp-stokes kısmındaki Stokes olayıdır. $\mathrm{Ai}$ için bu, sağda neden bir, solda neden iki üstel fonksiyon bulunduğunu açıklar.

## Başka kitaplar

[@olver1974], Laplace yöntemini ve Watson lemmasını 3. bölümde, eyer noktalarını ve en dik iniş yollarını 4. bölümde, hatalar için sınırlarla ele alır. Airy fonksiyonlarıyla düzgün açılımlar oradaki 9. bölümdedir. [@debruijn1958] kitabı, Laplace yöntemini ve eyer noktası yöntemini 4. bölümden 6. bölüme kadar, önce yanlış giden, sonra onarılan örneklerle içerir. [@wong2001] yalnızca integraller üzerinedir: 2. bölüm klasik yöntemleri, 7. bölüm düzgün olanları içerir. Airy fonksiyonları ve büyük mertebeli Bessel fonksiyonları için formüller [@olver2026] içindedir. [@watson1922] kitabının 8. bölümü büyük mertebeli Bessel fonksiyonları üzerinedir.

Mathlib'de [@mathlib2026] `integral_gaussian` Gauss integralidir ve `Stirling.tendsto_stirlingSeq_sqrt_pi` Stirling formülüdür. Riemann-Lebesgue lemması `Real.zero_at_infty_fourier`'dir. Mathlib'de Laplace, durağan faz ya da en dik iniş yöntemleri için genel bir teorem ve Airy fonksiyonları yoktur. @exr:sdpt-lean alıştırmasının çözümü, @eq:sdpt-peak integrallerinin indirgeme bağıntısını ispatlar.

---
title: Notlar
source: content/N24-integral-equations/06-cauchy-plemelj/notes.md
source_hash: "59940c3b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yulian Sokhotski, 1873'te St. Petersburg'daki doktora tezinde Cauchy integrallerini inceledi ve orada, bir eğrinin iki tarafındaki limitleri için formülleri buldu [@oconnor2007so]. 1908'de Josip Plemelj formülleri kısa bir makalede yayımladı [@plemelj1908] ve onları, Riemann'ın diferansiyel denklemler üzerine bir problemi için kullandı. Bu yüzden formüller iki adı da taşır ve İngilizce kitapların çoğu onlara Plemelj formülleri der.

Ivan Privalov, Cauchy integrallerinin sınır değerleri üzerine sonuçlarını 1918'de çıkan “Cauchy İntegrali” adlı bir monografide topladı [@oconnor2010pr]. $S$'nin Hölder sınıflarını koruduğunu söyleyen teorem onun adını taşır.

İki esas değerin sırasını değiştirme formülü Henri Poincaré ve Gaston Bertrand'ın adlarını taşır. Bertrand, gelgit teorisi için esas değerli integral denklemlerini inceledi ve bunlar üzerine uzun makalesi 1923 tarihlidir [@bertrand1923].

Marcel Riesz 1928'de, eşlenik fonksiyonun $1 < p < \infty$ için $L^p$ üzerinde sınırlı bir operatör olduğunu ispatladı [@riesz1928]. Köşeleri olan eğriler için soru, $L^2$'de bile, zor kaldı. Alberto Calderón 1977'de onu, sabiti küçük olan Lipschitz eğrileri için çözdü [@calderon1977]. Ronald Coifman, Alan McIntosh ve Yves Meyer 1982'de koşulu kaldırdı [@coifman1982].

## Buradan nereye

$S^2 = I$ olan $S$ operatörü, Bölüm 7'deki $a\varphi + bS\varphi = f$ tekil integral denklemlerinin ana parçasıdır. $P_+$ ve $P_-$ izdüşümleri ve @sec:plem-circle kısmındaki kompakt farklar orada araçlardır. İnce kanat ve çatlaklar için eğri bir yaydır ve @sec:plem-arcs kısmındaki, uçlardaki davranış gerekir.

Bölüm 8'de formüller sınır değer problemlerini çözer. Verilen bir sıçraması ya da $\Phi^+$ ile $\Phi^-$'nin verilen bir bölümü olan bir holomorf $\Phi$ fonksiyonu aranır. Logaritma ikinci problemi birincisine dönüştürür ve @thm:plem-sokhotski-plemelj çözümü verir.

Fizikte $\frac{1}{x - i0} = \operatorname{PV} \frac1x + \pi i \delta$ formülü, küçük bir sönümün 0'a gittiği her yerde ortaya çıkar. O zaman @cor:plem-half-plane bir dağılma (dispersiyon) bağıntısı adını alır: ışığın kırılmasını soğurulmasından hesaplar.

Bölüm 12, @alg:plem-singular içindeki kuadratür kuralına ve tabaka potansiyellerinin eğriye yakın noktalardaki değerlerine geri döner.

## Başka kitaplar

[@muskhelishvili1977], Hölder yoğunluklu Cauchy integralleri ve Bölüm 7'nin denklemleri üzerine klasik kitaptır. Yayları ve uçlarını da ele alır. [@kress2014], kapalı eğriler için daha kısa bir anlatım verir ve onu sayısal yöntemlerle birleştirir. $L^p$ üzerindeki operatörler ve hemen hemen her nokta için N13'e ve onun andığı kitaplara bakın.

Mathlib'de [@mathlib2026] `circleIntegral.integral_sub_center_inv`, $\frac{1}{\tau - a}$'nın, merkezi $a$ olan bir çember üzerindeki integralidir. Çember üzerinde bir yoğunluğun Cauchy integrali, `cauchyPowerSeries` kuvvet serisi olarak yer alır. Hölder koşulu `HolderWith`, Fourier serileri için Parseval eşitliği `hasSum_sq_fourierCoeff`'tir. Mathlib'de eğriler üzerinde esas değerler, tekil Cauchy operatörü ve sıçrama formülleri yoktur.

---
title: "Adi diferansiyel denklemler için tek adımlı yöntemler: Euler ve Runge-Kutta"
source: content/C1-numerical-analysis/10-one-step-methods/index.md
source_hash: "52e88955"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y' = y$, $y(0) = 1$ problemini $t = 1$ noktasına kadar üç yöntemle ve çok sayıda adım uzunluğuyla çözün, sonucu $e$ ile karşılaştırın. Hatalar @fig:osm-opening içindeki resimdedir. Euler yöntemi, adım 10 kat küçüldüğünde bir basamak kazanır. Heun yöntemi iki, klasik Runge-Kutta yöntemi dört basamak kazanır. 1024 adımla Euler yönteminin hatası $1.3 \cdot 10^{-3}$, Runge-Kutta yönteminin hatası ise yuvarlama düzeyine yakın olan $2 \cdot 10^{-14}$'tür. Her Runge-Kutta adımı sağ tarafın dört kez değerlendirilmesini, bir Euler adımı ise bir kez değerlendirilmesini gerektirir; yani fark maliyette değildir. Fark, bu bölümün konusu olan yöntemin mertebesindedir.

::: figure fig:osm-opening {fig=c1-osm-opening width=0.8}
$y' = y$, $y(0) = 1$ için $t = 1$ noktasındaki hata, $h = 2^{-1}, \dots, 2^{-12}$ adımına karşı, logaritmik ölçeklerde: Euler yöntemi, Heun yöntemi ve klasik Runge-Kutta yöntemi (RK4). Doğruların eğimleri 1, 2 ve 4'tür. $h = 2^{-10}$ için hatalar $1.3 \cdot 10^{-3}$, $4.3 \cdot 10^{-7}$ ve $2.0 \cdot 10^{-14}$'tür.
:::

N1, Euler ve Heun yöntemlerini tanıttı ve Euler yönteminin hatasının en çok $h$'nin bir sabit katı olduğunu ispatladı. Burada bu yöntemleri tek bir çerçeveye yerleştireceğiz. Tek adımlı bir yöntem, bir sonraki değeri yalnızca şimdiki değerden hesaplar. Böyle bir yöntemin yerel hatasını ve mertebesini tanımlayacak, mertebesi $p$ olan bir yöntemin global hatasının $h^{p}$ büyüklüğünde olduğunu bütün yöntemler için bir kerede ispatlayacağız. Sonra yüksek mertebeli yöntemler kuracağız: $f$'nin türevini alan Taylor yöntemleri ve $f$'yi her adımda birkaç noktada değerlendiren Runge-Kutta yöntemleri. Bir Runge-Kutta yöntem çifti kendi hatasını kestirir ve bu, bir programın adımı kendiliğinden seçmesini sağlar. Kapalı yöntemler her adımda bir denklem çözer; bunlar, Bölüm 12'deki katı problemlerin incelenmesinin başlangıcıdır. Bölüm, mertebenin her şey olmadığı uzun zamanlardaki davranışla sona erer.

Programlar `examples/C1/ode/` içindedir, şekil programları ise `figs/C1/` içindedir. Bölüm 11, daha önceki birkaç değeri kullanan çok adımlı yöntemlerle devam eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir mertebeden bir başlangıç değer problemini $\mathbb{R}^{n}$ içinde birinci mertebeden bir sistem olarak yazmak;
- bir tek adımlı yöntemin yerel kesme hatasını hesaplamak ve artım fonksiyonu Lipschitz olan, mertebesi $p$ olan bir yöntemin global hatasının $O(h^{p})$ olduğunu ispatlamak;
- yuvarlama hatalarının baskın olmaya başladığı adımı kestirmek;
- Taylor yöntemlerini yazmak, bir Butcher tablosunu okumak ve kullanmak;
- Runge-Kutta yöntemlerinin 3. mertebeye kadar mertebe koşullarını türetmek ve klasik yöntemin mertebesinin 4 olduğunu kontrol etmek;
- yerel hatayı gömülü bir çiftle kestirmek ve adım uzunluğunu kontrol etmek;
- kapalı Euler ya da yamuk yönteminin bir adımını Newton yöntemiyle yapmak ve bunun katı bir problemde neden işe yaradığını açıklamak;
- Euler, Runge-Kutta, yamuk ve simplektik Euler yöntemlerinin uzun zamanlardaki enerji davranışını karşılaştırmak.

## Ön koşullar

N1'den [[initial-value-problem|başlangıç değer problemlerini]] (@eq:ode-ivp), [[lipschitz-condition|Lipschitz koşulunu]] (@def:lipschitz), Picard ve Lindelöf teoremini (@thm:picard-lindelof) ve Grönwall eşitsizliğini (@thm:gronwall) bilmeniz gerekir. Ayrıca hata sınırıyla birlikte [[euler-method|Euler yöntemini]] (@prop:euler-method-error), Heun yöntemini (@alg:heun-method), Taylor teoremini (@thm:taylor-lagrange), [[trapezoidal-rule|yamuk kuralını]] ve [[contraction|büzülme dönüşümlerini]] bilmeniz gerekir. N2'den $\mathbb{R}^{n}$ üzerinde bir [[norm]] ve [[jacobian-matrix|Jacobi matrisini]] bilmeniz gerekir. Bu ciltten Bölüm 1'deki [[unit-roundoff|birim yuvarlamayı]], Bölüm 2'den [[newton-method-systems|sistemler için Newton yöntemini]] (@def:nle-newton-system) ve $\mathbb{R}^{n}$ içindeki büzülme dönüşümlerini (@prop:nle-contraction-rn), Bölüm 7'den de Gauss yok etmesini bilmeniz gerekir.

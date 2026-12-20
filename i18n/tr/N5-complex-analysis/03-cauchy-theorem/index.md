---
title: Eğriler boyunca integraller ve Cauchy teoremi
source: content/N5-complex-analysis/03-cauchy-theorem/index.md
source_hash: "835bd3ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karmaşık değişkenli bir fonksiyonun düzlemdeki bir eğri boyunca integrali alınabilir. $1/z$ fonksiyonunun $0$ merkezli bir çember boyunca integrali $2\pi i$'dir. $z^2$ fonksiyonunun aynı çember boyunca integrali ise $0$'dır. Cauchy teoremi bu farkı açıklar. Holomorf bir fonksiyonun kapalı bir eğri boyunca integrali, eğri fonksiyonun holomorf olduğu bölge içinde bir noktaya büzülebiliyorsa $0$'dır ve $1/z$ fonksiyonu $0$'da tanımlı değildir. @fig:cint-opening bir kapalı eğriyi ve üç noktayı gösteriyor. Eğri boyunca $1/(z - a)$ integralinin $2\pi i$'ye bölümü, eğrinin $a$ noktasının çevresinde kaç kez dolandığını, yönü işaretle belirterek sayar.

::: figure fig:cint-opening {fig=n5-cint-opening width=0.55}
$\gamma(t) = \frac32 \sin t + \frac{i}{2} \sin 2t$, $0 \le t \le 2\pi$ ile verilen sekiz şekli ve üç nokta. Eğri $a_1 = -0.75$ noktasının çevresinde saat yönünün tersine bir kez, $a_2 = 0.75$ noktasının çevresinde saat yönünde bir kez döner ve $a_3 = 1 + i$ noktasının çevresinde dönmez. $\frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a_k}$ sayıları $1$, $-1$ ve $0$'dır. Bunlar eğrinin üç noktaya göre indisleridir.
:::

Bölüm, teoriyi ispatlarının sırasına göre kurar. Önce eğriler ve onlar boyunca integral gelir. Bu integral, N2 Bölüm 12'deki eğrisel integrallerden oluşan bir çifttir. İlkeli olan bir fonksiyonun her kapalı eğri boyunca integrali $0$'dır. Goursat teoremi, holomorf bir fonksiyonun her üçgenin sınırı boyunca integralinin $0$ olduğunu gösterir. Üçgenlerden disklere ve yıldız biçimli bölgelere geçeriz. Bu bölgelerde her holomorf fonksiyonun bir ilkeli vardır. Bu, Cauchy teoreminin ilk biçimidir.

Sonra iki kavram, bir eğrinin bir bölge içinde nasıl durduğunu ölçer. Bir kapalı eğrinin bir noktaya göre indisi, N2 Bölüm 12'deki dolanım sayısının kontur integrali olarak yazılmış hâlidir. Homotopi, bölge içinde bir kapalı eğriyi bir başkasına dönüştürür. Homotopik eğriler eşit integraller verir. Basit bağlantılı bir bölgede her holomorf fonksiyonun bir ilkeli vardır ve sıfırı yoksa bir logaritması vardır. Son kısım, Bölüm 4'ün ispatladığı, kapalı eğrilerin toplamları için Cauchy teoreminin genel biçimini ifade eder.

Bölümle birlikte iki program gelir. Biri çemberler üzerindeki integralleri yamuk kuralıyla hesaplar, öbürü bir çokgenin bir noktaya göre indisini hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kontur integrallerini tanımdan ya da bir ilkelden hesaplamak ve uzunluk kestirimiyle sınırlamak;
- Goursat teoremini üçgenler için bölme yoluyla, Cauchy teoremini diskler ve yıldız biçimli bölgeler için ispatlamak;
- bir kapalı eğrinin bir noktaya göre indisini hesaplamak ve integral eğrilerini kaydırmak için homotopiyi kullanmak;
- basit bağlantılı bölgelerde holomorf fonksiyonların ilkellerini, logaritmalarını ve kareköklerini bulmak;
- çemberler üzerindeki kontur integrallerini yamuk kuralıyla hesaplamak ve hatasını kestirmek.

## Ön koşullar

N2'den parçalı pürüzsüz eğrileri ve eğrisel integralleri (@def:piecewise-smooth-curve, @def:line-integral-vector, @thm:line-integral-reparametrization), gradyan teoremini ve yıldız biçimli kümeleri (@thm:gradient-theorem, @def:star-shaped), dolanım sayısını (@def:winding-number, @thm:winding-integer) ve Green teoremini (@thm:green-general) bilmeniz gerekir. N3'ten Cantor kesişim teoremini (@thm:cmpl-cantor-intersection), kompakt kümeleri ve düzgün sürekliliği (@thm:mcont-extreme-value, @thm:mcont-heine-cantor), Lebesgue sayısı lemmasını (@thm:cpt-lebesgue-number) ve bir açık kümenin bileşenlerini (@thm:mcon-components) bilmeniz gerekir. Bölüm 1'den [[complex-derivative]], [[holomorphic-function]] ve [[cauchy-riemann-equations]] kavramlarını (@def:hol-holomorphic, @thm:hol-cauchy-riemann) bilmeniz gerekir. Bölüm 2'den kuvvet serilerini ve karmaşık üstel fonksiyonu (@thm:cps-holomorphic, @thm:cps-exp-periodic) ve logaritmaları (@def:cps-branch-log) bilmeniz gerekir.

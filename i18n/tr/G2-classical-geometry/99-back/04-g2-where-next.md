---
title: Sonraki adım
source: content/G2-classical-geometry/99-back/04-g2-where-next.md
source_hash: "e05fe2b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık beş geometride çalışabilirsiniz: Öklid düzlemi ve uzayı, afin düzlem, küre, projektif düzlem ve hiperbolik düzlem. Bunların izometrilerini ve dönüşümlerini bulup sınıflandırabilirsiniz. $\mathrm{E}^2$, $S^2$ ve $\mathbf{H}^2$ içindeki her izometrinin en çok üç yansımanın çarpımı olduğunu da ispatladınız. Çapraz oranla, homojen koordinatlarla ve Lorentz formuyla hesap yapabilir, hiperbolik düzlemi diskte ve yarı düzlemde çizebilirsiniz. Klein'ın programı bütün bunları tek bir çerçeveye koyar: bir geometri, bir grubu olan bir uzaydır ve teoremleri grubun koruduğu özelliklerdir. Bu el kitabının birçok cildi buradan başlar.

## G25 Geliş Geometrisi ve Binalar

G25, Bölüm 8'deki projektif düzlem aksiyomlarından başlar ve hangi düzlemlerin bir cisimden geldiğini sorar. Desargues teoremi bir bölme halkasından koordinatlar verir, Pappus teoremi de halkayı değişmeli yapar. @sec:rpp-desargues-pappus bunu $\mathbf{P}^2(D)$ düzlemleri için gösterir. Bölüm 1 ve 8'deki sonlu düzlemler, Bruck-Ryser teoremine ve var olmayan, mertebesi 10 olan düzleme götürür. Bölüm 4'teki döşemelerde ve @sec:pdh-tilings kısmında gördüğünüz, yansımaların ürettiği gruplar Coxeter gruplarına dönüşür; Tits'in binaları da bunları Lie tipindeki gruplara bağlar. G25 için A7 Değişmeli Cebir de gerekir.

## G3 Eğriler ve Yüzeyler

G3, bir yüzeydeki eğriliği birinci ve ikinci temel formlarla ölçer. Bölüm 7'deki kürenin eğriliği $1$, Bölüm 10 ve 11'deki hiperbolik düzlemin eğriliği $-1$'dir. Yarı düzlemin $(dx^2 + dy^2)/y^2$ metriği bir birinci temel formdur. Bir üçgenin alanı, kürede küresel fazlalığına, $\mathbf{H}^2$ içinde eksikliğine eşittir. İkisi de Gauss-Bonnet teoreminin ilk durumudur. G3'teki Hilbert teoremi, $\mathbb{R}^3$ içinde sabit eğriliği $-1$ olan tam bir yüzey bulunmadığını söyler. Bölüm 10'un hiperbolik düzlemi $\mathbb{R}^3$ içine değil, Minkowski uzayına koymasının nedeni budur. G3 için N2 ve A2 gerekir.

## G8 Riemann Geometrisi

G8, herhangi bir boyuttaki bir manifold üzerinde uzunlukları, açıları ve eğriliği inceler. Sabit eğrilikli uzayları küre, Öklid uzayı ve hiperbolik uzaydır. Bunlar, her boyutta, dönüm noktasındaki üç geometridir ve Bölüm 10'daki hiperboloit, $x_1^2 + \cdots + x_n^2 - x_{n+1}^2$ formuyla bunlara genişler. Karşılaştırma teoremleri bir manifoldu bu üç model uzayla kıyaslar. G8 için G3, G4 Manifoldlar ve G5 Cebirsel Topoloji gerekir.

## N5 Karmaşık Analiz

Bölüm 11'deki Möbius dönüşümleri Riemann küresinin konform dönüşümleridir ve N5 onları holomorf fonksiyonların araçlarıyla inceler. N5'in dönüm noktası olan Riemann dönüşüm teoremi, her döngünün bir noktaya büzüldüğü, $U \ne \mathbb{C}$ olan her bağlantılı açık kümeyi $\mathbb{D}$ diskine konform olarak dönüştürür. Schwarz-Pick lemması, $\mathbb{D}$'den kendisine giden her holomorf dönüşümün @sec:pdh-metric kısmındaki hiperbolik uzaklığı artırmadığını söyler. N5'ten sonra G6 Riemann Yüzeyleri, cinsi en az $2$ olan her kompakt Riemann yüzeyinin, $\mathbb{D}$'nin hiperbolik izometrilerden oluşan bir gruba göre bölüm uzayı olduğunu gösterir. Bölüm 11'deki $\{7, 3\}$ döşemesi bunu sezdirir.

## A4 Halkalar

Bu kitap sonlu cisimleri verilmiş kabul etti ya da elle kurdu. @sec:hax-finite-models kısmındaki dört elemanlı cisim bunun bir örneğidir. A4, $f$ indirgenemez olmak üzere $\mathbb{F}_p[x]/(f)$ bölüm halkasının sonlu bir cisim olduğunu gösterir. A5, her asal kuvvet $q$ için $q$ elemanlı bir cismin bulunduğunu ispatlar. Böylece Bölüm 8'deki $\mathbf{P}^2(\mathbb{F}_q)$ düzlemleri böyle her $q$ için vardır. A4'teki Smith normal biçimi, Bölüm 4'teki duvar kâğıdı kafeslerinin alt kafesleri gibi $\mathbb{Z}^2$ içindeki alt grupları betimler. A4 için A2 ve A3 gerekir.

## Diğer ciltler

G7 Cebirsel Varyeteler, projektif uzaydaki polinomların sıfır kümelerini inceler; Bölüm 6 ve 9'daki konikler onun ilk örnekleridir. G4 Manifoldlar, G8'deki uzaylar için ve manifold olarak $\mathrm{O}(3)$ ile $\mathrm{O}^+(2,1)$ grupları için dili verir. G5 Cebirsel Topoloji, @sec:rpp-topology kısmındaki gerçek projektif düzlemin temel grubunu, yani mertebesi $2$ olan bir grubu hesaplar ve bunu kullanarak $\mathbb{RP}^2$ uzayının küreye homeomorf olmadığını gösterir.

## Nereden başlamalı

Aksiyomlar ve sonlu düzlemler sizi çekiyorsa G25'i okuyun. Eğrilik istiyorsanız G3'ü, sonra G8'i okuyun. Disk ve yarı düzlem hoşunuza gittiyse N5'i, sonra G6'yı okuyun. Bu kitabın koordinatlarını mümkün kılan cebiri istiyorsanız A4'ü okuyun.

---
title: "En büyük değer sınırda olduğunda"
source: content/N11-elliptic-equations/05-maximum-principles/01-emx-opening.md
source_hash: "6ff8bb7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir maksimumda ikinci türev

$u$ bir açık küme üzerinde $C^2$ sınıfından olsun ve $x_0$ noktasında bir yerel maksimumu olsun. O zaman $\nabla u(x_0) = 0$'dır ve her $\partial_{ii} u(x_0)$ ikinci türevi en çok $0$'dır. Demek ki $-\Delta u(x_0) \ge 0$'dır. $U$'nun tamamında $-\Delta u < 0$ ise böyle bir nokta yoktur. Bölümün bütün fikri budur. Sürüklenme terimi bunu bozmaz, çünkü $x_0$'da $b \cdot \nabla u = 0$'dır. $cu$ terimi bozar.

Değeri $u(x_0) = M$ olan bir iç maksimumda şu geçerlidir:
$$ -\Delta u(x_0) + b \cdot \nabla u(x_0) + c \, u(x_0) \ge c M . $$ {#eq:emx-at-maximum}
$c \ge 0$ ve $M \ge 0$ ise sağ taraf negatif değildir. Demek ki $c \ge 0$ olan bir operatörün, $Lu < 0$ olan yerde pozitif bir iç maksimumu olamaz. $c < 0$ ise hiçbir şey öğrenmeyiz.

::: example ex:emx-sine (Isı üreten ısı)
$U = (0, \pi)$ üzerinde $-u'' - u = 0$ olsun. $u = \sin x$ fonksiyonu, iki uçta da $u = 0$ olan ve ortada $1$ maksimumunu alan bir çözümdür. Demek ki $c = -1$ ile sınır değerleri çözümü sınırlamaz. Onu belirlemezler bile: her $s \in \mathbb{R}$ için $s \sin x$ bir çözümdür.

$c = +1$ için $-u'' + u = 0$'ın çözümleri $e^x$ ve $e^{-x}$'in doğrusal bileşimleridir. $u'(x_0) = 0$ ve $u(x_0) = M > 0$ olan böyle bir fonksiyon $M \cosh(x - x_0)$'dır ve $x_0$ onun minimum noktasıdır.
:::

İşaretler ne anlama gelir? Durağan durumdaki sıcaklık $-\Delta u + cu = f$'yi sağlar. $c > 0$ ile cisim, $u$ ile orantılı olarak dışarıya ısı kaybeder: soğuk havadaki ince bir levha. $c < 0$ ile $u$ ile orantılı olarak ısı üretir: bir kompost yığını ya da sıcakken daha hızlı işleyen bir kimyasal tepkime. O zaman duvarlara doğru difüzyon ısıyı uzaklaştırmalıdır. İnce bir cisimde bunu yapabilir, kalın bir cisimde yapamaz. $(0, 1)$ üzerinde $-u'' - \mu u$ için sınır $\mu = \pi^2$'dir (@ex:emx-threshold) ve bu, @fig:emx-opening şeklini açıklar.

## Plan

N9 küreler üzerindeki ortalamaları kullandı ve genel bir operatörün böyle ortalamaları yoktur. Karşılaştırma fonksiyonlarına ihtiyacımız vardır. N9'da Perron yöntemi harmonik fonksiyonların varlığını verdi. @sec:emx-iteration kısmı onu doğrusal olmayan denklemler için, @sec:emx-computing kısmı bilgisayarda verir.

::: check chk:emx-opening
1. $u$, $C^2$ sınıfından olsun ve $x_0 \in U$'da bir yerel minimumu olsun. @eq:emx-at-maximum neye dönüşür?
2. $(0, 1)$ üzerinde $-u'' + 5u' = -1$ olsun. $u$'nun bir iç maksimumu olabilir mi?
3. $(0, \pi)^2$ karesinde $-\Delta u - 2u = 0$'ın, sınırda $0$ ve içeride pozitif olan bir çözümünü bulun.
:::

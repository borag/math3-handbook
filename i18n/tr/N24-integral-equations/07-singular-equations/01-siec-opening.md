---
title: İnce kanat
source: content/N24-integral-equations/07-singular-equations/01-siec-opening.md
source_hash: "8bbac660"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzun düz bir levha, çizimin düzlemini $x$ ekseni üzerinde $-1$'den 1'e giden doğru parçası boyunca keser. Hava soldan $U$ süratiyle gelir ve akımın yönü levhayla küçük bir $\alpha$ açısı yapar. Demek ki levhadan uzakta hız $U(\cos\alpha, \sin\alpha)$'dır ve küçük $\alpha$ için $U(1, \alpha)$ alırız. Hava levhanın içinden geçemez, dolayısıyla çevresinden akmak zorundadır. Akışı ve levhaya etki eden kuvveti arıyoruz.

Modelde viskozite yoktur. Böyle bir akışta havanın levhanın üstünde bir teğetsel hızı, altında başka bir teğetsel hızı olabilir. Sıçrama, levhanın üzerinde yan yana duran küçük girdaplardan oluşan bir tabaka, bir *girdap tabakası* gibidir (@fig:siec-wing). $\gamma(t) \, dt$, $t$ ile $t + dt$ arasındaki girdapların şiddeti olsun ve saat yönünde dönüyorlarsa pozitif olsun. Saat yönünde dönen, şiddeti $\kappa$ olan bir girdap, havayı kendi çevresindeki çemberler üzerinde, $r$ uzaklığında $\frac{\kappa}{2\pi r}$ süratiyle hareket ettirir. Demek ki levhanın, $t$'nin sağındaki bir $x$ noktasında $t$'deki girdaplar havayı $\frac{\gamma(t) \, dt}{2\pi (x - t)}$ süratiyle aşağı iter. $t$'nin solundaki $x$ için yukarı iterler ve aynı formül işaretiyle birlikte geçerlidir.

Levhada hız yatay olmalıdır. Akımın düşey bileşeni $\alpha U$'dur ve girdaplar onu yok etmelidir:
$$ \frac{1}{2\pi} \operatorname{PV} \int_{-1}^1 \frac{\gamma(t)}{x - t} \, dt = \alpha U \qquad (-1 < x < 1) . $$ {#eq:siec-airfoil}
Bu, levhanın **kanat profili denklemi**dir (airfoil equation). Esas değerin fizikte bir nedeni vardır: $x$'e yakın girdaplar, $x$'teki havayı iki taraftan aynı kuvvetle zıt yönlerde iter.

::: figure fig:siec-wing {fig=n24-siec-wing width=0.95}
Solda: @ex:siec-plate içindeki birinci çözüm ve $\alpha = 0.2$ için levhanın çevresindeki akım çizgileri. Sağda: bu akışı oluşturan girdap tabakası. Bir dairenin alanı, ön kenarda büyük, arka kenarda 0 olan $\gamma$ şiddetini gösterir.
:::

::: example ex:siec-plate (İki çözüm)
Kısım 6.8'den iki esas değer biliyoruz: @eq:plem-inverse-root gereğince
$$ \operatorname{PV} \int_{-1}^1 \frac{1}{\sqrt{1 - t^2}} \cdot \frac{dt}{t - x} = 0 , \qquad \operatorname{PV} \int_{-1}^1 \frac{t}{\sqrt{1 - t^2}} \cdot \frac{dt}{t - x} = \int_{-1}^1 \frac{dt}{\sqrt{1 - t^2}} = \pi , $$ {#eq:siec-two-integrals}
burada ikincisi, birincisinden ve $\frac{t}{t - x} = 1 + \frac{x}{t - x}$ eşitliğinden çıkar. Demek ki bütün $A$ ve $C$ sayıları için $\gamma(t) = \frac{A t + C}{\sqrt{1 - t^2}}$ fonksiyonu $\frac{1}{2\pi} \operatorname{PV} \int \frac{\gamma(t)}{x - t} \, dt = -\frac A2$ verir. Buradan @eq:siec-airfoil, $A = -2\alpha U$ ve her $C$ için geçerlidir. $C = 2\alpha U$ ve $C = 0$ için şunları elde ederiz:
$$ \gamma_1(x) = 2\alpha U \sqrt{\frac{1 - x}{1 + x}} , \qquad \gamma_2(x) = -2\alpha U \, \frac{x}{\sqrt{1 - x^2}} . $$ {#eq:siec-plate-solutions}
:::

Doğa hangi çözümü seçer? @eq:siec-airfoil denkleminin matematiği buna karar vermez, dolayısıyla bir olgu daha gerekir. Deneylerde hava, keskin arka kenardan düzgünce ayrılır ve orada sürat sonludur. Bu kural *Kutta koşulu*dur. $\frac{A t + C}{\sqrt{1 - t^2}}$ fonksiyonu $x = 1$'in yakınında yalnızca $C = -A$ için sınırlıdır, dolayısıyla koşul $\gamma_1$'i seçer. Ön kenarda $\gamma_1$ sınırlı değildir. Gerçek bir kanat orada yuvarlaktır ve doğrusal model bu noktanın yakınında yanlıştır.

## Kaldırma kuvveti

Levhanın çevresindeki akışın *dolaşımı* bütün girdapların toplamıdır:
$$ \int_{-1}^1 \gamma_1(x) \, dx = 2\alpha U \int_{-1}^1 \frac{1 - x}{\sqrt{1 - x^2}} \, dx = 2\pi \alpha U . $$ {#eq:siec-circulation}
İspatsız aldığımız bir fizik olgusu olan Kutta-Joukowski yasası gereğince kanadın 1 uzunluğundaki bir parçasına etki eden kaldırma kuvveti, $\rho U$ çarpı dolaşımdır. Burada $\rho$ havanın yoğunluğudur. Mühendisler kaldırma kuvvetini $\frac12 \rho U^2$'ye ve kanadın, burada 2 olan genişliğine böler. Bu sayı *kaldırma katsayısı*dır:
$$ C_L = \frac{\rho U \cdot 2\pi\alpha U}{\frac12 \rho U^2 \cdot 2} = 2\pi\alpha . $$ {#eq:siec-lift}
$\alpha = 5^\circ = 0.0873$ için $0.548$'dir. $2\pi$ sayısı levhanın büyüklüğüne ya da sürate bağlı değildir. Formül yalnızca küçük $\alpha$ için geçerlidir. Daha büyük açılarda hava artık levhanın üst yüzünü izlemez ve model yanlıştır. Kanatların teorisi için [@glauert1983] kitabına bakın.

$\gamma_2$ çözümü tek fonksiyondur, dolayısıyla dolaşımı 0'dır ve kaldırma kuvveti vermez. Arka kenardaki koşul olmadan modelin sorumuza verecek bir cevabı yoktur.

## Neyi anlamamız gerekiyor

@eq:siec-airfoil denklemi üç soru doğurur.

1. *Hangi fonksiyonlara izin vardır?* Çözümler sınırlı değildir ve $\gamma_1$, $-1$'in yakınında karesi integrallenebilir değildir.
2. *Kaç çözüm vardır?* $C$ parametresine bağlı, bir parametreli bir aile bulduk. Başka çözümler var mıdır?
3. *Her sağ taraf için bir çözüm var mıdır?* Eğri bir kanat için sağ taraf $x$'in bir fonksiyonudur.

Kapalı bir eğri üzerinde cevaplar daha kolaydır, çünkü uç yoktur ve $S^2 = I$ kullanılabilir. Oradan başlarız. @eq:siec-airfoil için cevaplar Kısım 7.5'te gelir. Orada eğri kanatların kaldırma kuvvetini de buluruz.

::: check chk:siec-opening
1. @ex:siec-plate içindeki hangi $C$, ön kenar $x = -1$'in yakınında sınırlı bir çözüm verir? Bunun kaldırma katsayısı nedir?
2. $\frac{At + C}{\sqrt{1 - t^2}}$ biçiminde, iki kenarda da sınırlı olan bir çözüm var mıdır?
3. Levhanın genişliği 2 yerine $2h$ ise çözümlere ve $C_L$'ye ne olur?
:::

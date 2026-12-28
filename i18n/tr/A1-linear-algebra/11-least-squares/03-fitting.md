---
title: Doğru ve eğri uydurma
source: content/A1-linear-algebra/11-least-squares/03-fitting.md
source_hash: "c78a403e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yaya ağırlık astığınızda yay uzar. 0, 1, 2 ve 3 birim ağırlık asıyor ve 1, 2, 2 ve 4 uzunluklarını okuyorsunuz. Hooke yasası, uzunluğun $t$ ağırlığı için $c + dt$ olduğunu söyler. Ama okumalar hata taşır ve dört noktanın hepsinden geçen bir doğru yoktur. Verinin en iyi desteklediği doğruyu istiyorsunuz. Bu, @eq:lsq-four-points ile verilen problemdir ve cevabı @ex:lsq-normal-line içindeki $y = 0.9 + 0.9t$ doğrusudur. Bu kısım doğruları, polinomları, çemberleri ve yörüngeleri aynı biçimde uydurur.

## Regresyon doğrusu

::: definition def:regression-line (Regresyon doğrusu)
$(t_1, y_1), \dots, (t_m, y_m)$ düzlemin noktaları olsun ve hepsinin $t_i$ değeri aynı olmasın. Noktaların **regresyon doğrusu** (regression line), $(\hat c, \hat d)$ çifti $i = 1, \dots, m$ için $c + d\,t_i = y_i$ sisteminin en küçük kareler çözümü olan $y = \hat c + \hat d\,t$ doğrusudur.
:::

::: lean def:regression-line
:::

Sistemin matrisinin sütunları $\mathbf{1} = (1, \dots, 1)$ ve $\mathbf{t} = (t_1, \dots, t_m)$ vektörleridir. $t_i$'lerin hepsi eşit olmadığı için bu sütunlar bağımsızdır, bu yüzden @thm:least-squares-unique gereğince regresyon doğrusu tektir. Eğimi ve kesim noktası $\bar t = (t_1 + \dots + t_m)/m$ ve $\bar y = (y_1 + \dots + y_m)/m$ ortalamaları cinsinden kısa bir formülle verilir.

::: proposition prop:regression-line (Regresyon doğrusunun formülleri)
$(t_1, y_1), \dots, (t_m, y_m)$ noktalarının regresyon doğrusu $(\bar t, \bar y)$ ortalama noktasından geçer. Eğimi ve kesim noktası şunlardır:
$$ \hat d = \frac{\sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y)}{\sum_{i=1}^{m} (t_i - \bar t)^2}, \qquad \hat c = \bar y - \hat d\,\bar t . $$ {#eq:lsq-regression-line}
$r_i = y_i - \hat c - \hat d\,t_i$ artıklarının toplamı $0$'dır.
:::

::: proof
Normal denklemler, $\mathbf{r}$ artığı için $\mathbf{1} \cdot \mathbf{r} = 0$ ve $\mathbf{t} \cdot \mathbf{r} = 0$ olduğunu söyler. Birincisi, artıkların toplamının 0 olduğunu söyler. Bu, $\sum y_i - m\hat c - \hat d \sum t_i = 0$ demektir ve $m$'ye bölmek $\hat c + \hat d\,\bar t = \bar y$ verir. Demek ki doğru $(\bar t, \bar y)$ noktasından geçer. İkinci denklemden birinci denklemin $\bar t$ katını çıkarın: $\sum (t_i - \bar t)\,r_i = 0$ bulursunuz. $\hat c = \bar y - \hat d\,\bar t$ ile artık $r_i = (y_i - \bar y) - \hat d\,(t_i - \bar t)$ olur, dolayısıyla
$$ \sum_{i=1}^{m} (t_i - \bar t)(y_i - \bar y) - \hat d \sum_{i=1}^{m} (t_i - \bar t)^2 = 0 . $$
$t_i$ değerlerinin hepsi $\bar t$'ye eşit olmadığı için ikinci toplam pozitiftir ve ona bölmek $\hat d$'yi verir.
:::

::: lean prop:regression-line
:::

::: example ex:lsq-regression (Yay)
$(0, 1)$, $(1, 2)$, $(2, 2)$ ve $(3, 4)$ noktaları için ortalamalar $\bar t = 1.5$ ve $\bar y = 2.25$'tir. $t_i - \bar t$ sapmaları $-1.5, -0.5, 0.5, 1.5$, $y_i - \bar y$ sapmaları $-1.25, -0.25, -0.25, 1.75$'tir. Böylece
$$ \hat d = \frac{1.875 + 0.125 - 0.125 + 2.625}{2.25 + 0.25 + 0.25 + 2.25} = \frac{4.5}{5} = 0.9, \qquad \hat c = 2.25 - 0.9 \cdot 1.5 = 0.9 . $$
Artıklar $0.1$, $0.2$, $-0.7$ ve $0.4$'tür. Toplamları 0'dır ve karelerinin toplamı $0.70$'tir. @fig:regression-line doğruyu ve artıkları çizer.
:::

::: figure fig:regression-line {fig=a1-regression-line width=0.7}
$(0, 1)$, $(1, 2)$, $(2, 2)$ ve $(3, 4)$ noktalarının $y = 0.9 + 0.9t$ regresyon doğrusu. Dikey doğru parçaları $0.1$, $0.2$, $-0.7$ ve $0.4$ artıklarıdır. Doğru, $(\bar t, \bar y) = (1.5, 2.25)$ ortalama noktasından geçer.
:::

“En küçük kareler” adının bir resmi vardır. Her artığın üzerine, artığı bir kenar alarak bir kare çizin. Uzunluğun karesi olan $\lVert \mathbf{r} \rVert^2$, karelerin toplam alanıdır ve regresyon doğrusu bu alanı en küçük yapar. Başka her doğru daha çok alan verir. @fig:residuals-squares bunu, artıkları $0$, $0.2$, $-0.6$ ve $0.6$ olan $y = 1 + 0.8t$ doğrusu için gösteriyor.

::: figure fig:residuals-squares {fig=a1-residuals-squares width=0.95}
Artıkların üzerindeki kareler. Solda: regresyon doğrusu, toplam alan $0.70$. Sağda: $y = 1 + 0.8t$ doğrusu, toplam alan $0.76$. Hiçbir doğrunun toplam alanı regresyon doğrusununkinden küçük değildir.
:::

::: example ex:lsq-regression-nonexample (Üst üste duran noktalar)
Bütün $t_i$ eşitse, örneğin $t_i = 2$ ise, $\mathbf{1}$ ve $\mathbf{t} = 2\cdot\mathbf{1}$ sütunları bağımlıdır. $(2, \bar y)$ noktasından geçen her doğru bir en küçük kareler uydurmasıdır, çünkü $t = 2$ için değeri $\bar y$'dir ve @ex:lsq-mean gereğince ortalama en iyi tek değerdir. Bu yüzden tek bir regresyon doğrusu yoktur. Veri, eğim hakkında hiçbir bilgi içermez.
:::

## Polinomlar

Bir doğru veriye uymayabilir. $d + 1$ bilinmeyen katsayılı $y = c_0 + c_1 t + \dots + c_d t^d$ modeli, $t$'de doğrusal olmasa da bilinmeyenlerde hâlâ doğrusaldır. Her nokta bir denklem verir: $c_0 + c_1 t_i + \dots + c_d t_i^d = y_i$. Sistemin matrisinin satırları $(1, t_i, t_i^2, \dots, t_i^d)$'dir. Bu bir [Vandermonde matrisi]{.idx}dir.

::: proposition prop:lsq-vandermonde (Polinom uydurma tektir)
$t_1, \dots, t_m$ sayılarından en az $d + 1$ tanesi farklıysa, satırları $(1, t_i, \dots, t_i^d)$ olan $m \times (d + 1)$ matrisin sütunları bağımsızdır. O zaman $(t_i, y_i)$ noktalarına en küçük kareler anlamında uyan, derecesi en çok $d$ olan tek bir polinom vardır.
:::

::: proof
$A\mathbf{c} = \mathbf{0}$ olsun. O zaman $c_0 + c_1 t + \dots + c_d t^d$ polinomunun her $t_i$'de değeri 0'dır, dolayısıyla en az $d + 1$ farklı kökü vardır. Derecesi en çok $d$ olan sıfırdan farklı bir polinomun en çok $d$ kökü vardır, bu yüzden bütün $c_j$ değerleri 0'dır. Böylece $N(A) = \{\mathbf{0}\}$ olur ve gerisini @thm:least-squares-unique verir.
:::

::: lean prop:lsq-vandermonde
:::

::: algorithm alg:polyfit (Polinom uydurma)
1. $m \le d$ ise: durun, nokta sayısı çok az
2. $i = 1, \dots, m$ ve $j = 0, \dots, d$ için:
3. | $a_{ij} \leftarrow t_i^{\,j}$
4. $A\mathbf{c} = \mathbf{y}$'nin en küçük kareler çözümünü QR ile (@alg:lsq-qr) bulup döndürün
:::

`lsq` paketinin `PolyFit` Go fonksiyonu bu adımları izler. @sec:least-squares-qr kısmındaki `QR` fonksiyonunu çağırır ve testi @ex:lsq-regression içindeki doğruyu uydurur.

```go file=examples/A1/lsq/fit.go region=polyfit
if len(t) <= d {
    return nil, ErrTooFewPoints
}
a := qr.Zero(len(t), d+1)
for i, ti := range t {
    p := 1.0
    for j := 0; j <= d; j++ {
        a[i][j] = p // the entry t_i^j of the matrix
        p *= ti
    }
}
return QR(a, y)
```

$d$ dereceli polinomlar $d + 1$ dereceli polinomların arasında olduğu için daha yüksek bir derece veriye her zaman en az aynı kadar iyi uyar. $m$ nokta ve $m - 1$ dereceyle kare Vandermonde matrisi tersinirdir ve polinom bütün noktalardan geçer, artığı $\mathbf{0}$ olur. @fig:polyfit-degrees bunun her zaman istenen şey olmadığını gösterir.

::: figure fig:polyfit-degrees {fig=a1-polyfit-degrees width=1}
$[0, 1]$ üzerinde $\sin 2\pi t$ fonksiyonunun gürültülü on örneğine uydurulan 1, 3 ve 9 dereceli polinomlar. Artıkların karelerinin toplamları $2.48$, $0.18$ ve $0$'dır. 9 dereceli polinom her noktadan geçer ama noktalar arasında eğriden çok uzaklaşır.
:::

::: pitfall pit:lsq-overfitting
Küçük bir artık, modelin iyi olduğunu ispatlamaz. @fig:polyfit-degrees içindeki 9 dereceli uydurmanın artığı $\mathbf{0}$'dır, ama gürültüyü izler ve noktalar arasındaki değerleri üçüncü dereceden polinomdan daha kötü tahmin eder. Bilinmeyenlerin sayısını veri noktalarının sayısının çok altında tutun ve bir modeli, onu uydurmak için kullanmadığınız veriyle deneyin.
:::

## Çemberler ve yörüngeler

Bir model, bilinmeyenler değiştirildikten sonra bilinmeyenlerde doğrusal olabilir. Merkezi $(a, b)$ ve yarıçapı $\rho$ olan çember, $(x - a)^2 + (y - b)^2 = \rho^2$ koşulunu sağlayan noktalardan oluşur. Bu denklem $a$, $b$ ve $\rho$ için doğrusal değildir. Denklemi açın ve terimleri taşıyın:
$$ 2a\,x + 2b\,y + c = x^2 + y^2, \qquad c = \rho^2 - a^2 - b^2 . $$
Şimdi $a$, $b$ ve $c$ bilinmeyenleri doğrusal olarak girer. Her $(x_i, y_i)$ noktası, satırı $(2x_i, 2y_i, 1)$ ve sağ tarafı $x_i^2 + y_i^2$ olan bir denklem verir.

::: example ex:lsq-circle (Beş noktadan geçen çember)
$(1, 0)$, $(-1, 0)$, $(0, 1)$, $(0, -1)$ ve $(1, 1)$ noktalarına bir çember uydurun. Sistem ve normal denklemleri şunlardır:
$$ \begin{bmatrix} 2 & 0 & 1 \\ -2 & 0 & 1 \\ 0 & 2 & 1 \\ 0 & -2 & 1 \\ 2 & 2 & 1 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 1 \\ 1 \\ 1 \\ 1 \\ 2 \end{bmatrix}, \qquad \begin{bmatrix} 12 & 4 & 2 \\ 4 & 12 & 2 \\ 2 & 2 & 5 \end{bmatrix} \begin{bmatrix} a \\ b \\ c \end{bmatrix} = \begin{bmatrix} 4 \\ 4 \\ 6 \end{bmatrix} . $$
Birinci normal denklemden ikincisini çıkarın: $8a - 8b = 0$ olur, yani $a = b$. O zaman $16a + 2c = 4$ ve $4a + 5c = 6$ denklemleri $a = \tfrac19$ ve $c = \tfrac{10}{9}$ verir. Merkez $(\tfrac19, \tfrac19)$'dir ve $\rho^2 = c + a^2 + b^2 = \tfrac{92}{81}$, yani $\rho = \sqrt{92}/9 \approx 1.066$'dır. @fig:circle-fit içinde görüldüğü gibi beşinci nokta, çemberi ilk dört noktadan geçen birim çemberden biraz yukarı ve sağa çeker.
:::

::: figure fig:circle-fit {fig=a1-circle-fit width=0.6}
$(\pm 1, 0)$, $(0, \pm 1)$ ve $(1, 1)$ noktalarının en küçük kareler çemberi; merkezi $(\tfrac19, \tfrac19)$, yarıçapı $\sqrt{92}/9 \approx 1.066$. Kesikli eğri, ilk dört noktadan geçen birim çemberdir.
:::

Bu uydurma, $x_i^2 + y_i^2 - 2a x_i - 2b y_i - c$ hatalarını küçültür. Bu hataların her biri $d_i^2 - \rho^2$'dir, burada $d_i$ noktanın merkeze uzaklığıdır. Bu, noktanın çembere uzaklığı olan $|d_i - \rho|$ değildir ve iki uydurma birbirinden biraz farklıdır. Gerçek uzaklıkları en küçük yapmak, doğrusal olmayan denklemlere götürür. Doğrusal uydurma iyi bir ilk cevaptır ve bir bilgisayar onu iyileştirebilir.

Aynı fikir bir yörünge de bulur. Bir gezegen bir elips üzerinde hareket eder ve bir elips, orijinden geçmediğinde
$$ a\,x^2 + b\,xy + c\,y^2 + d\,x + e\,y = 1 $$
konik denklemiyle verilir. Gözlenen her $(x_i, y_i)$ konumu, $a, b, c, d, e$ beş bilinmeyeninde bir doğrusal denklem verir. Beşten fazla gözlemle en küçük kareler koniği verir. Gauss'un 1801'de cüce gezegen Ceres için çözdüğü problem bu türdendir. Notlar bu hikâyeyi anlatır. @fig:orbit-fit, bir yörüngenin bir parçası boyunca benzetimle üretilmiş 15 gözleme bir konik uydurur.

::: figure fig:orbit-fit {fig=a1-orbit-fit width=0.7}
Orijindeki güneşin çevresinde $r = 2/(1 + 0.25\cos\theta)$ yörüngesinin 150 derecesi boyunca benzetimle üretilmiş, küçük hatalı 15 gözleme en küçük karelerle uydurulan bir konik. Uydurulan elips (sürekli), gözlemler boyunca gerçek yörüngenin (kesikli) $0.02$ yakınında kalır; veri olmayan uzak tarafta $0.09$'a kadar sapar.
:::

::: check chk:fitting
1. $(0, 0)$, $(1, 1)$ ve $(2, 1)$ noktalarının regresyon doğrusunu bulun.
2. Regresyon doğrusu neden her zaman $(\bar t, \bar y)$ noktasından geçer?
3. $(-1, 2)$, $(0, 0)$, $(1, 1)$ ve $(2, 5)$ noktalarına $y = c_0 + c_1 t + c_2 t^2$ uydurmak için hangi matrisi kullanırsınız?
4. $(0, 0)$, $(2, 0)$, $(0, 2)$ ve $(2, 2)$ noktalarından geçen bir çember için doğrusal sistemi yazın.
:::

---
title: Alternatif
source: content/N4-ordinary-differential-equations/07-boundary-value/02-bvp-alternative.md
source_hash: "0846fd7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısım, doğrusal bir sınır değer problemini $2 \times 2$ boyutlu bir doğrusal denklem sistemine indirgedi. Kare bir doğrusal denklem sisteminin homojen sistemi yalnızca sıfır çözümüne sahipse, sistemin her sağ taraf için tek bir çözümü vardır. Aksi hâlde bazı sağ taraflar için çözüm yoktur, diğerleri için sonsuz sayıda çözüm vardır. Bu kısım bu önermeyi sınır değer problemine aktarır.

## Teorem

$L y = y'' + p y' + q y$ olsun. Burada $p$, $q$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve $B_1$, $B_2$, @def:bvp-problem tanımındaki iki doğrusal form olsun. Şu problemi ele alıyoruz:
$$ L y = g , \qquad B_1 y = \gamma_1 , \qquad B_2 y = \gamma_2 , $$ {#eq:bvp-full}
Ayrıca $L y = 0$, $B_1 y = B_2 y = 0$ homojen problemini de ele alıyoruz.

::: theorem thm:bvp-alternative (Sınır değer problemleri için alternatif)
Aşağıdaki iki durumdan biri ve yalnızca biri geçerlidir.

1. Homojen problemin yalnızca $y = 0$ çözümü vardır. O zaman her sürekli $g$ için ve her $\gamma_1$, $\gamma_2$ sayısı için @eq:bvp-full probleminin tek bir çözümü vardır.
2. Homojen problemin $z \ne 0$ olan bir çözümü vardır. O zaman @eq:bvp-full probleminin çözümü olmayan $g$, $\gamma_1$, $\gamma_2$ verileri vardır ve @eq:bvp-full probleminin bir $y$ çözümü varsa, sonsuz sayıda çözümü vardır: her $c$ sayısı için $y + c z$.
:::

::: proof
$y_1$, $y_2$; $L y = 0$ denkleminin $y_1(a) = 1$, $y_1'(a) = 0$ ve $y_2(a) = 0$, $y_2'(a) = 1$ koşullarını sağlayan çözümleri olsun. $y_p$ de $L y = g$ denkleminin $y_p(a) = y_p'(a) = 0$ koşullarını sağlayan çözümü olsun. @thm:lvar-global gereğince bunlar $[a, b]$ aralığının tamamında vardır. $L y = g$ denkleminin her çözümü, tek bir $(c_1, c_2)$ ikilisi için $y = y_p + c_1 y_1 + c_2 y_2$ biçimindedir; bu ikili $c_1 = y(a)$ ve $c_2 = y'(a)$'dır. $B_j$ formları doğrusal olduğundan, $y$'nin @eq:bvp-full problemini çözmesi için gerek ve yeter koşul şudur:
$$ M \begin{pmatrix} c_1 \\ c_2 \end{pmatrix} = \begin{pmatrix} \gamma_1 - B_1 y_p \\ \gamma_2 - B_2 y_p \end{pmatrix} , \qquad M = \begin{pmatrix} B_1 y_1 & B_1 y_2 \\ B_2 y_1 & B_2 y_2 \end{pmatrix} . $$ {#eq:bvp-matrix}
$g = 0$ için $y_p = 0$ olur. Bu yüzden homojen problemin çözümleri, $M c = 0$ olan $c_1 y_1 + c_2 y_2$ fonksiyonlarıdır ve $c \mapsto c_1 y_1 + c_2 y_2$ dönüşümü birebirdir.

Homojen problemin yalnızca sıfır çözümü varsa, $M c = 0$ yalnızca $c = 0$ için sağlanır. Dolayısıyla $\det M \ne 0$ olur ve @eq:bvp-matrix sisteminin her sağ taraf için tek bir $c$ çözümü vardır. Bu birinci durumdur.

Homojen problemin $z \ne 0$ olan bir çözümü varsa, $\det M = 0$ olur ve $M$'nin görüntü kümesi $\mathbb{R}^2$'nin boyutu en çok $1$ olan bir alt uzayıdır. $g = 0$ alın ve bu görüntü kümesinin dışında bir $(\gamma_1, \gamma_2)$ vektörü seçin. O zaman $y_p = 0$ olur ve @eq:bvp-matrix sisteminin çözümü yoktur. $y$, @eq:bvp-full problemini çözüyorsa, her $c$ için $L(y + c z) = g$ ve $B_j(y + c z) = B_j y = \gamma_j$ olur ve bu fonksiyonlar farklı $c$ değerleri için farklıdır. İki durum birbirini dışlar, çünkü birincisinde homojen problemin çözümü tektir.
:::

::: lean thm:bvp-alternative
:::

Bu iki duruma **sınır değer problemleri için Fredholm alternatifi** (Fredholm alternative for boundary value problems) denir. Ad integral denklemlerden gelir. Fredholm, N3, Bölüm 10'daki gibi bir $K$ integral operatörüyle verilen $f - \lambda K f = g$ denklemi için aynı önermeyi ispatlamıştı. Sonraki kısım, birinci durumdaki bir sınır değer probleminin böyle bir integral denklemine denk olduğunu gösterir.

Teorem, varlık sorusunu homojen problem hakkında bir soruya indirger. $b = \pi$ için @ex:bvp-three-cases örneğinde homojen problemin $\sin t$ çözümü vardır. Bu, oradaki ikinci ve üçüncü durumları açıklar. Homojen çözümler uzayının büyüklüğü koşullara bağlıdır.

::: proposition prop:bvp-kernel-dimension (Ayrık koşullar boyutu en çok bir olan bir çekirdek verir)
Koşullar ayrık ise, homojen problemin çözümleri boyutu $0$ ya da $1$ olan bir vektör uzayı oluşturur.
:::

::: proof
$y$ ve $z$ homojen problemi çözsün. $(y(a), y'(a))$ ve $(z(a), z'(a))$ vektörlerinin ikisi de $\mathbb{R}^2$ içindeki $\alpha_0 x_0 + \alpha_1 x_1 = 0$ doğrusu üzerindedir. Dolayısıyla doğrusal bağımlıdırlar: ikisi birden $0$ olmayan $c, d$ sayıları için $c (y(a), y'(a)) + d (z(a), z'(a)) = 0$ olur. O zaman $c y + d z$, $w(a) = w'(a) = 0$ olacak biçimde $L w = 0$ denklemini çözer ve teklik gereğince (@thm:exu-picard-lindelof) $c y + d z = 0$ olur.
:::

Ayrık olmayan koşullar için uzayın boyutu $2$ olabilir. $[0, 2\pi]$ üzerinde $y'' + y = 0$ denkleminde $y(0) = y(2\pi)$, $y'(0) = y'(2\pi)$ periyodik koşulları varsa, bütün $c_1 \cos t + c_2 \sin t$ çözümleri homojen problemin çözümüdür ve $M = 0$ olur.

## Veriler üzerindeki koşul

İkinci durumda teorem, bazı verilerin çözümü olmadığını söyler ama hangilerinin olmadığını söylemez. $y'$ terimi içermeyen bir denklemin Dirichlet problemi için cevap tek bir integraldir.

::: proposition prop:bvp-solvability (Çözülebilirlik koşulu)
$q$ ve $g$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve $z \ne 0$, $z(a) = z(b) = 0$ olacak biçimde $z'' + q z = 0$ denklemini çözsün. O zaman $y'' + q y = g$, $y(a) = y(b) = 0$ probleminin çözümü olması için gerek ve yeter koşul şudur:
$$ \int_a^b g(t) \, z(t) \, dt = 0 . $$ {#eq:bvp-solvability}
:::

::: proof
$C^2$ sınıfından her $y$, $z$ fonksiyonu için $y' z - y z'$ ifadesinin türevi $y'' z - y z''$ olur. $y$ bir çözümse, $y$ ve $z$ iki uçta da sıfır olduğundan şu bulunur:
$$ \int_a^b g z \, dt = \int_a^b \big( (y'' + q y) z - y (z'' + q z) \big) \, dt = \big[ y' z - y z' \big]_a^b = 0 , $$
Bu, koşulun gerekli olduğunu ispatlar.

Karşıtı için $y_p$, $y_p(a) = y_p'(a) = 0$ olacak biçimde $y'' + q y = g$ denklemini çözsün. $z(a) = 0$ ve $z \ne 0$ olduğundan teklik $z'(a) \ne 0$ ve $z'(b) \ne 0$ verir. $w$, $w(a) = 1$, $w'(a) = 0$ olacak biçimde $w'' + q w = 0$ denklemini çözsün. $z$ ile Wronskiyeni $a$ noktasında $z(a) w'(a) - z'(a) w(a) = -z'(a) \ne 0$'dır. Dolayısıyla $z$, $w$ bir temel sistemdir ve $y'' + q y = g$ denkleminin çözümleri $y_p + c z + d w$ biçimindedir. $y(a) = 0$ koşulu $d = 0$ verir ve sonra $y(b) = y_p(b) + c z(b) = y_p(b)$ olur. Yani çözüm ancak ve ancak $y_p(b) = 0$ ise vardır. İspatın ilk kısmındaki hesap $y_p$'ye uygulanınca şunu verir:
$$ \int_a^b g z \, dt = \big[ y_p' z - y_p z' \big]_a^b = -y_p(b) \, z'(b) , $$
$z'(b) \ne 0$ olduğundan, $y_p(b) = 0$ eşitliği ancak ve ancak @eq:bvp-solvability sağlanıyorsa geçerlidir.
:::

::: lean prop:bvp-solvability
:::

::: example ex:bvp-alternative (Bir telde rezonans)
$[0, \pi]$ üzerinde $y'' + y = g$ denklemini $y(0) = y(\pi) = 0$ ile ele alalım. Homojen problemin $z = \sin t$ çözümü vardır.

$g = \cos t$ için $\int_0^\pi \cos t \sin t \, dt$ integrali $0$'dır, bu yüzden çözümler vardır. Bunlardan biri $y = \frac{t}{2} \sin t$'dir: türevleri $y' = \frac12 \sin t + \frac{t}{2} \cos t$ ve $y'' = \cos t - \frac{t}{2} \sin t$ olduğundan $y'' + y = \cos t$ olur ve $y$, $0$ ile $\pi$'de sıfırdır. Bütün çözümler $\frac{t}{2} \sin t + c \sin t$'dir.

$g = 1$ için $\int_0^\pi \sin t \, dt = 2$ integrali $0$ değildir, bu yüzden çözüm yoktur. Denklemin $y(0) = 0$ koşulunu sağlayan çözümleri $1 - \cos t + c \sin t$'dir ve hepsi $y(\pi) = 2$ değerinde biter.
:::

@fig:bvp-alternative içindeki resim iki durumu gösteriyor. Sabit kuvvet teli her noktada bir yana iter ve $\pi$ noktasındaki uç koşulu sağlanamaz. Bölüm 2'nin diliyle, $\cos t$ kuvveti telin doğal frekansına sahiptir; bu, @prop:lsys-resonance önermesindeki rezonansta olduğu gibidir. Ama $[0, \pi]$ üzerinde bu kuvvet $\sin t$'ye ortogonaldir ve $\frac{t}{2} \sin t$ içindeki büyüyen $t$ çarpanı uçlarda görünmez.

::: figure fig:bvp-alternative {fig=n4-bvp-alternative width=1.0}
$[0, \pi]$ üzerinde $y(0) = y(\pi) = 0$ ile $y'' + y = g$ problemi. (a) $g = \cos t$ için sonsuz sayıda çözüm vardır: $\frac{t}{2} \sin t + c \sin t$; birkaç $c$ için çizilmiştir. (b) $g = 1$ için denklemin $y(0) = 0$ koşulunu sağlayan her çözümü $1 - \cos t + c \sin t$'dir ve hepsi $y(\pi) = 2$ değerinde biter, bu yüzden hiçbir çözüm içi boş $(\pi, 0)$ noktasına ulaşmaz.
:::

::: check chk:bvp-alternative
1. Hangi $\omega > 0$ değerleri için $y'' + \omega^2 y = g$, $y(0) = y(\pi) = 0$ problemi @thm:bvp-alternative teoreminin ikinci durumundadır?
2. $[0, \pi]$ üzerinde $y(0) = y(\pi) = 0$ ile $y'' + y = t$ probleminin çözümü var mıdır?
3. $y'' = 0$, $y'(0) = y'(1) = 0$ homojen probleminin bütün çözümlerini bulun. Bu koşullarla $y'' = g$ probleminin ancak $\int_0^1 g \, dt = 0$ ise çözümü olabileceğini gösterin.
:::

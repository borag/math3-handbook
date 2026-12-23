---
title: Ardışık aşırı gevşetme
source: content/C1-numerical-analysis/08-iterative-methods/04-itm-sor.md
source_hash: "e959c476"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss-Seidel yöntemi her noktada $x_i$ değerini, $i$ numaralı denklemi sağlayan değere doğru taşır. Hata pürüzsüz olduğu için komşular da noktanın kendisi kadar yanlıştır ve bu hareket yetersiz kalır. Çare, 1950 dolaylarında Frankel ve Young tarafından bulunmuştur [@frankel1950; @young1954]: Gauss-Seidel'in söylediğinden daha ileri gitmek.

## Yöntem

::: definition def:itm-sor (Ardışık aşırı gevşetme)
$A$ matrisinin köşegeni sıfırdan farklı olsun ve $\omega$ bir gerçek sayı olsun. $\omega$ [gevşetme parametresi]{.idx} olmak üzere **ardışık aşırı gevşetme** (successive over-relaxation, SOR) yöntemi, $i = 1, \dots, n$ için sırayla şunu hesaplar:
$$ (x_{k + 1})_i = (x_k)_i + \omega \bigl( \tilde{x}_i - (x_k)_i \bigr) , \qquad \tilde{x}_i = \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j < i} a_{ij} (x_{k + 1})_j - \sum_{j > i} a_{ij} (x_k)_j \Bigr) . $$ {#eq:itm-sor}
:::

::: lean def:itm-sor
:::

Burada $\tilde{x}_i$ Gauss-Seidel değeridir ve SOR, o değere giden yolun $\omega$ kesri kadarını alır. $\omega = 1$ için yöntem Gauss-Seidel olur, $\omega > 1$ için hedefi aşar, $\omega < 1$ için de eksik gevşetme adı verilir. @eq:itm-sor denklemini $a_{ii}$ ile çarpın ve yeni değerleri sol tarafta toplayın:
$$ (D - \omega L) x_{k + 1} = \bigl( (1 - \omega) D + \omega U \bigr) x_k + \omega b . $$
Demek ki SOR, $M = \frac{1}{\omega} D - L$ olan matris parçalanışıdır ve yineleme matrisi şudur:
$$ G_\omega = (D - \omega L)^{-1} \bigl( (1 - \omega) D + \omega U \bigr) . $$ {#eq:itm-sor-matrix}
Kod, Gauss-Seidel'inkinden bir satır daha uzundur. Satır satır sırada, bir nokta güncellenirken altındaki ve solundaki komşular yeni değerlerini zaten taşır:

```go file=examples/C1/iterative/iterative.go region=sor
for i := 0; i < m; i++ {
    for j := 0; j < m; j++ {
        k := i*m + j
        s := h2 * b[k]
        if i > 0 {
            s += x[k-m] // already new
        }
        if i < m-1 {
            s += x[k+m] // still old
        }
        if j > 0 {
            s += x[k-1] // already new
        }
        if j < m-1 {
            s += x[k+1] // still old
        }
        x[k] += omega * (s/4 - x[k]) // omega = 1 is Gauss-Seidel
    }
}
```

Bir adım yaklaşık $8n$ flop tutar, Gauss-Seidel'de ise $6n$ flop tutar. Örnek: $m = 16$ olan model problemde Gauss-Seidel artığı $10^{8}$'de birine indirmek için 533 adım ister, $\omega = 1.69$ olan SOR ise 64 adım ister.

Karşı örnek: $\omega = 2$ olan SOR, hiçbir simetrik pozitif tanımlı matris için yakınsak bir yöntem değildir ve $\omega \le 0$ da değildir. Sonraki sonuç bunun nedenini gösterir.

## Hangi parametreler işe yarayabilir

::: proposition prop:itm-kahan-bound (Kahan sınırı) {lean="none: the proof needs the determinant of the SOR matrix as the product of its eigenvalues with multiplicity, and it is long"}
Köşegeni sıfırdan farklı her $A$ için ve her $\omega$ için $\rho(G_\omega) \ge \lvert \omega - 1 \rvert$ olur. Yani SOR her başlangıç için ancak $0 < \omega < 2$ ise yakınsayabilir.
:::

::: proof
$D - \omega L$ ve $(1 - \omega) D + \omega U$ matrisleri üçgendir ve köşegenleri sırasıyla $D$ ve $(1 - \omega) D$ matrisleridir. Dolayısıyla
$$ \det G_\omega = \frac{\det\bigl( (1 - \omega) D \bigr)}{\det D} = (1 - \omega)^{n} . $$
Determinant $n$ özdeğerin çarpımıdır, bu yüzden en az biri için $\lvert \lambda \rvert \ge \lvert 1 - \omega \rvert$ olur. $\omega \le 0$ veya $\omega \ge 2$ ise $\rho(G_\omega) \ge 1$ olur ve @thm:itm-splitting-converges, SOR'un yakınsamadığı bir başlangıç verir.
:::

Simetrik pozitif tanımlı matrisler için bu koşul aynı zamanda yeterlidir. İspat, @prop:itm-gauss-seidel-spd ispatının bir parametre daha eklenmiş hâlidir.

::: theorem thm:itm-ostrowski-reich (Ostrowski-Reich teoremi) {lean="none: the proof needs the energy norm of a positive definite matrix and the spectral radius of a matrix, and it is long"}
$A$ gerçek simetrik pozitif tanımlı ise ve $0 < \omega < 2$ ise $\rho(G_\omega) < 1$ olur ve SOR her başlangıç için yakınsar.
:::

::: proof
Daha önceki gibi $U = L^{\mathsf T}$ olur. $v \ne 0$ için $G_\omega v = \lambda v$ olsun, $\delta = v^{*} D v > 0$ ve $\alpha = v^{*} L v = a + \mathrm{i} c$ alalım. Böylece $v^{*} L^{\mathsf T} v = \bar{\alpha}$ ve $v^{*} A v = \delta - 2a > 0$ olur. $\bigl( (1 - \omega) D + \omega L^{\mathsf T} \bigr) v = \lambda (D - \omega L) v$ eşitliğini $v^{*}$ ile çarpın:
$$ (1 - \omega) \delta + \omega \bar{\alpha} = \lambda (\delta - \omega \alpha) . $$
Sol tarafa $p$, sağdaki çarpana $q$ deyin. İkisinin de sanal kısmı $-\omega c$ olduğundan
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = (\delta - \omega a)^{2} - \bigl( (1 - \omega) \delta + \omega a \bigr)^{2} . $$
Bu, iki kare farkıdır. Çarpanları $\delta - \omega a - (1 - \omega)\delta - \omega a = \omega(\delta - 2a)$ ve $\delta - \omega a + (1 - \omega)\delta + \omega a = (2 - \omega)\delta$ olur. Dolayısıyla
$$ \lvert q \rvert^{2} - \lvert p \rvert^{2} = \omega (2 - \omega) \, \delta \, (\delta - 2a) > 0 . $$
Özellikle $q \ne 0$ olur, bu yüzden $\lambda = p/q$ ve $\lvert \lambda \rvert < 1$ bulunur.
:::

Teorem, $\omega = 1$ için Reich'a, $(0, 2)$ aralığındaki bütün $\omega$ için Ostrowski'ye aittir [@reich1949; @ostrowski1954].

## En iyi parametre

Model problem için @prop:itm-model-rates içindeki düzey argümanı, SOR'un özdeğerleriyle Jacobi'nin özdeğerleri arasında kesin bir bağıntı verir.

::: proposition prop:itm-optimal-omega (Young bağıntısı ve en iyi parametre) {lean="none: the proof needs all the eigenvalues of the model problem and Young's relation for consistently ordered matrices, and it is long"}
Model problemi satır satır sırada ele alın ve $0 < \omega < 2$, $\omega \ne 1$ olsun.

1. $\lambda \ne 0$ sayısı, ancak ve ancak $G_J$ matrisinin bir $\mu$ özdeğeri için $(\lambda + \omega - 1)^{2} = \lambda \omega^{2} \mu^{2}$ ise $G_\omega$ matrisinin özdeğeridir.
2. $\bar{\mu} = \rho(G_J) = \cos \pi h$ olmak üzere $\rho(G_\omega)$ spektral yarıçapı en küçük değerini şu noktada alır:
$$ \omega_{\mathrm{opt}} = \frac{2}{1 + \sqrt{1 - \bar{\mu}^{2}}} = \frac{2}{1 + \sin \pi h} , \qquad \rho(G_{\omega_{\mathrm{opt}}}) = \omega_{\mathrm{opt}} - 1 = \frac{1 - \sin \pi h}{1 + \sin \pi h} . $$ {#eq:itm-omega-opt}
:::

::: proof
1. $B_L = D^{-1} L$ ve $B_U = D^{-1} U$ ile $\lambda (D - \omega L) - (1 - \omega) D - \omega U = D \bigl( (\lambda + \omega - 1) I - \omega (\lambda B_L + B_U) \bigr)$ olur. $t^{2} = \lambda$ olacak şekilde $t$ seçin. @prop:itm-model-rates ispatında $\lambda B_L + B_U$ matrisinin $t\, G_J$ matrisine benzer olduğunu görmüştük. Dolayısıyla $\lambda$, ancak ve ancak $G_J$ matrisinin bir $\mu$ özdeğeri için $\lambda + \omega - 1 = \omega t \mu$ ise $G_\omega$ matrisinin özdeğeridir. $\pm\mu$ ikisi de özdeğer olduğundan bu, $(\lambda + \omega - 1)^{2} = \omega^{2} \lambda \mu^{2}$ ile aynı şeydir.

2. $\mu \in [0, \bar{\mu}]$ aralığından bir özdeğer seçin ve madde 1'deki bağıntıyı $t = \sqrt{\lambda}$ için ikinci dereceden bir denklem olarak yazın:
$$ t^{2} - \omega \mu t + (\omega - 1) = 0 . $$
Diskriminantı $\omega^{2} \mu^{2} - 4(\omega - 1)$, $\omega_\mu = 2 / (1 + \sqrt{1 - \mu^{2}})$ noktasında sıfır olur. $\omega \ge \omega_\mu$ için iki kök karmaşık eşleniktir ve çarpımları $\omega - 1$ olur, dolayısıyla $\lvert \lambda \rvert = \lvert t \rvert^{2} = \omega - 1$ bulunur. $\omega < \omega_\mu$ için kökler gerçektir ve büyük olanı $t = \frac{1}{2} \bigl( \omega\mu + \sqrt{\omega^{2}\mu^{2} - 4(\omega - 1)} \bigr)$ olur. Bu kök $\mu$ ile birlikte artar, bu yüzden $\rho(G_\omega)$ değerini $\mu = \bar{\mu}$ verir ve $\omega_{\bar{\mu}}$, $\omega_\mu$ değerlerinin en büyüğüdür. $[\omega_{\bar{\mu}}, 2)$ aralığında her özdeğer için $\lvert \lambda \rvert \le \omega - 1$ olur ve $\mu = \bar{\mu}$ için eşitlik sağlanır, dolayısıyla $\rho(G_\omega) = \omega - 1$ orada artar. $(0, \omega_{\bar{\mu}})$ aralığında $t^{2}$ kökü $\omega$ büyüdükçe azalır; bu, bir kalkülüs alıştırmasıdır [@young1954, Kısım 4]. Böylece en küçük değer $\omega_{\bar{\mu}}$ noktasındadır ve bu, $\sqrt{1 - \cos^{2} \pi h} = \sin \pi h$ ile @eq:itm-omega-opt sonucudur.
:::

Bağıntı, Jacobi özdeğerleri gerçek olan her tutarlı sıralı matris için geçerlidir ve Young bunu 1950 tarihli tezinde bu genellikte ispatlamıştır [@young1954]. @fig:itm-sor-omega, $h = 1/16$ için $\rho(G_\omega)$ değerini gösterir. Eğrinin $\omega_{\mathrm{opt}} \approx 1.67$ noktasında keskin bir köşesi vardır.

::: figure fig:itm-sor-omega {fig=c1-itm-sor-omega width=0.8}
Model problem için $h = 1/16$ iken SOR'un spektral yarıçapının $\omega$ değerine göre grafiği. Eğri, @prop:itm-optimal-omega içindeki Young formülüdür. Noktalar, $m = 15$ için numpy ile hesaplanan $G_\omega$ matrisinin en büyük özdeğerleridir. $\omega = 1$ noktasında (Gauss-Seidel) yarıçap $\cos^{2}(\pi/16) \approx 0.96$'dır. $\omega_{\mathrm{opt}} \approx 1.67$ noktasında (kesikli çizgi) yaklaşık $0.67$'dir.
:::

Eğri solda dik olduğu için $\omega$ değerini biraz küçük tahmin etmektense biraz büyük tahmin etmek daha iyidir. $h = 1/16$ için $\omega = 1.6$ değeri $\rho \approx 0.83$ verir, $\omega = 1.75$ ise $0.75$ verir.

Küçük $h$ için $\sin \pi h \approx \pi h$ olur ve
$$ \rho(G_{\omega_{\mathrm{opt}}}) \approx 1 - 2\pi h . $$
$1 - \rho$ farkı SOR için $h$ mertebesinde, Gauss-Seidel için $h^{2}$ mertebesindedir. @fig:itm-spectral-radius üç farkı logaritmik ölçeklerde gösterir. $h = 1/1000$ için en iyi parametreli SOR'un bir adımı, yaklaşık $2/(\pi h) \approx 640$ Gauss-Seidel adımına denktir.

::: figure fig:itm-spectral-radius {fig=c1-itm-spectral-radius width=0.8}
Jacobi ($1 - \cos \pi h$), Gauss-Seidel ($1 - \cos^{2} \pi h$) ve $\omega_{\mathrm{opt}}$ ile SOR ($1 - \rho \approx 2\pi h$) için $1 - \rho$ farkının $h$ değerine göre logaritmik ölçeklerde grafiği. Noktalar, $m = 3$, 7 ve 15 için hesaplanmış özdeğerlerdir. Eğimler 2, 2 ve 1'dir. Bu yüzden adım sayısı ilk iki yöntemde $h^{-2}$ gibi, SOR'da $h^{-1}$ gibi artar.
:::

$h$ yarıya indirilince adım sayısı artık iki katına çıkar: $m = 16, 32, 64, 128$ için Go kodu 64, 124, 248 ve 501 SOR adımı atar. Toplam iş $n h^{-1} = n^{3/2}$ mertebesindedir ve ek bellek gerekmez. Model problemin dışında $\omega_{\mathrm{opt}}$ değerini kestirmek gerekir.

::: pitfall pit:itm-sor-count
$m = 16$ için 64 sayısı, @eq:itm-steps denkleminin öngördüğünden büyüktür: $\rho = 0.69$ değeri sekiz basamak için yaklaşık 50 adım önerir. $\omega_{\mathrm{opt}}$ noktasında ikinci dereceden denklemin iki kökü çakışır, $G_\omega$ köşegenleştirilebilir değildir ve hata $\rho^{k}$ gibi değil, $k \rho^{k}$ gibi davranır. Spektral yarıçap uzun vadede doğru kılavuzdur ama ilk adımlar daha yavaş olabilir (@pit:itm-transient).
:::

::: check chk:itm-sor
1. $\omega = 1.5$ ve $n = 4$ için $\det G_\omega$ kaçtır? Bu, $\rho(G_\omega)$ hakkında ne söyler?
2. $h = 1/100$ için $\omega_{\mathrm{opt}}$ ve $\rho$ değerlerini hesaplayın. Sekiz basamak için yaklaşık kaç adım gerekir?
3. $\omega_{\mathrm{opt}}$ ile SOR, $m = 10^{4}$ olan bir ızgara için neden hâlâ yeterli değildir?
:::

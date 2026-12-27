---
title: "İdealleri saymak"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/04-dzet-ideals.md
source_hash: "8e74e3ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dzet-opening kısmında $\mathbb{Z}[i]$'nin her ideali, dört birim farkıyla, bir kafesin bir noktasıydı. Genel bir cisimde iki şey değişir. Bir ideal esas olmayabilir ve sonsuz sayıda birim olabilir. Birinci problemi ters sınıfın bir ideali çözer. İkincisi için, her aileden tek bir üreteç içeren geometrik bir cisme ihtiyacımız vardır ve onu Dirichlet birim teoremi verir.

$K$, derecesi $n$ ve imzası $(r_1, r_2)$ olan bir sayı cismi ve $r = r_1 + r_2 - 1$ olsun. Bölüm 7'deki gibi $i \leq r_1$ için $e_i = 1$, $r_1 < i \leq r_1 + r_2$ için $e_i = 2$ olsun. $\mathbb{R}^n = \mathbb{R}^{r_1} \times \mathbb{C}^{r_2}$'nin bir noktasını, $x_i$, $i \leq r_1$ için gerçek ve $i > r_1$ için karmaşık olmak üzere, $x = (x_1, \dots, x_{r_1+r_2})$ olarak yazıyoruz. Şunu koyun:
$$ \mathcal{N}(x) = \prod_{i=1}^{r_1+r_2} \lvert x_i \rvert^{e_i} . $$
@eq:geon-norm gereğince $\alpha \in K$ için $\mathcal{N}(j_K(\alpha)) = \lvert\operatorname{N}(\alpha)\rvert$ olur. Bir $\alpha \in K$ elemanı $\mathbb{R}^n$ üzerinde $\alpha x = (\sigma_1(\alpha)x_1, \dots, \sigma_{r_1+r_2}(\alpha)x_{r_1+r_2})$ ile etki eder. O zaman $j_K(\alpha\beta) = \alpha\,j_K(\beta)$ olur.

## Birimler için bir koni

$\varepsilon_1, \dots, \varepsilon_r$ temel birimlerini seçiyor (@cor:unth-fundamental) ve $v_k = \operatorname{Log}_K(\varepsilon_k)$ koyuyoruz. Bu vektörler, koordinatlarının toplamı $0$ olan vektörlerin $H$ hiperdüzleminin bir tabanıdır. $e = (e_1, \dots, e_{r_1+r_2})$ vektörünün koordinatlarının toplamı $n \neq 0$'dır. Demek ki $e, v_1, \dots, v_r$, $\mathbb{R}^{r+1}$'in bir tabanıdır. $\mathcal{N}(x) \neq 0$ ise hiçbir $x_i$ $0$ değildir ve şu, tek bir biçimde yazılabilir:
$$ (e_1\log\lvert x_1\rvert, \dots, e_{r+1}\log\lvert x_{r+1}\rvert) = \frac{\log\mathcal{N}(x)}{n}\,e + c_1(x)v_1 + \dots + c_r(x)v_r . $$ {#eq:dzet-log-coordinates}
$e$'nin katsayısı doğrudur, çünkü soldaki koordinatların toplamı $\log\mathcal{N}(x)$'tir. Şimdi şu olsun:
$$ F = \{ x \in \mathbb{R}^n : \mathcal{N}(x) \neq 0 \text{ ve } 0 \leq c_k(x) < 1 \text{, şunlar için: } k = 1, \dots, r \} . $$

::: lemma lem:dzet-cone (Birimler için bir koni)
1. $\mathcal{N}(x) \neq 0$ ise tam olarak $w_K$ tane $u \in \mathcal{O}_K^{\times}$ birimi için $ux \in F$ olur.
2. $t > 0$ için $tF = F$ olur.
3. $F_1 = \{ x \in F : \mathcal{N}(x) \leq 1 \}$ kümesi sınırlıdır, bir Lipschitz sınırı vardır ve hacmi şudur:
$$ v(F_1) = 2^{r_1}\pi^{r_2}R_K . $$
:::

::: proof
*Madde 1.* Her birim, $\zeta \in \mu_K$ ve $k_i$ tam sayılarıyla, tek bir biçimde $u = \zeta\varepsilon_1^{k_1}\cdots\varepsilon_r^{k_r}$'dir. $u$ ile çarpmak $\mathcal{N}(x)$'i değiştirmez ve @eq:dzet-log-coordinates eşitliğinin sol tarafına $\operatorname{Log}_K(u) = k_1v_1 + \dots + k_rv_r$ ekler. Demek ki $c_i(ux) = c_i(x) + k_i$ olur. $k_1, \dots, k_r$'nin, her $i$ için $0 \leq c_i(ux) < 1$ olan tek bir seçimi vardır ve $\zeta$ serbesttir. Bu, $w_K$ birim verir.

*Madde 2.* $t$ ile çarpmak @eq:dzet-log-coordinates eşitliğinin sol tarafına $(\log t)e$ ekler. Demek ki $c_i(tx) = c_i(x)$ olur.

*Madde 3, koordinatlar.* $c \in \mathbb{R}^r$ için $E_i(c) = \prod_{k=1}^{r} \lvert\sigma_i(\varepsilon_k)\rvert^{c_k} > 0$ olsun. $\sum c_kv_k$'nin $i$-inci koordinatı $e_i\log E_i(c)$'dir. Demek ki $x \in F_1$ demek, $0 < \rho \leq 1$, $c \in [0,1)^r$ ve $\rho^n = \mathcal{N}(x)$ ile her $i$ için $\lvert x_i\rvert = \rho E_i(c)$ demektir. Geriye her gerçek koordinat için bir işaret ve her karmaşık koordinat için bir açı kalır. İşaretlerin bir $\eta = (\eta_1, \dots, \eta_{r_1})$ seçimi için şu olsun:
$$ \Phi_\eta(\rho, c, \theta) = \bigl(\eta_1\rho E_1(c), \dots, \eta_{r_1}\rho E_{r_1}(c), \ \rho E_{r_1+1}(c)e^{2\pi i\theta_1}, \dots, \rho E_{r_1+r_2}(c)e^{2\pi i\theta_{r_2}}\bigr) . $$
Bu, $1 + r + r_2 = n$ gerçek değişkene bağlıdır. $\Phi_\eta$ dönüşümü $\mathbb{R}^n$'nin tamamında tanımlı ve pürüzsüzdür. $F_1$ kümesi şu $2^{r_1}$ kümenin ayrık birleşimidir:
$$ F_\eta = \{ \Phi_\eta(\rho, c, \theta) : 0 < \rho \leq 1, \ c \in [0,1)^r, \ \theta \in [0,1)^{r_2} \} . $$

*Madde 3, Jacobi determinantı.* $y_i = \rho E_i(c)$ ve $l_i = e_i\log y_i$ olsun. $l$ vektörü $(\log\rho)e + \sum c_kv_k$'dir. Demek ki $\log\rho, c_1, \dots, c_r$'ye göre türevi, sütunları $e, v_1, \dots, v_r$ olan matristir. Bütün satırları son satıra ekleyin. Son satır $(n, 0, \dots, 0)$ olur ve determinant, $n$ ile, mutlak değeri $R_K$ olan bir $r \times r$ determinantın çarpımıdır (@def:unth-regulator). $dl_i = e_i\,dy_i/y_i$ ve $d(\log\rho) = d\rho/\rho$ olduğundan şunu elde ederiz:
$$ \left\lvert\det\frac{\partial(y_1, \dots, y_{r+1})}{\partial(\rho, c_1, \dots, c_r)}\right\rvert = \frac{y_1 \cdots y_{r+1}}{2^{r_2}} \cdot \frac{nR_K}{\rho} . $$
Açısı $2\pi\theta_j$ olan kutupsal koordinatlarda her karmaşık koordinatın alan elemanı $2\pi y_i\,dy_i\,d\theta_j$'dir. Demek ki $\Phi_\eta$'nın Jacobi determinantının mutlak değeri şudur:
$$ (2\pi)^{r_2} \cdot \frac{\prod_i y_i^{e_i}}{2^{r_2}} \cdot \frac{nR_K}{\rho} = \pi^{r_2}nR_K\rho^{n-1} , $$ {#eq:dzet-jacobian}
çünkü $\prod_i y_i^{e_i} = \rho^n$'dir. $\rho > 0$ için $0$ değildir.

*Madde 3, sınır.* $W = [0,1]^n$ olsun. $\Phi_\eta$ dönüşümü $W^\circ$ içi üzerinde birebirdir: $x$ noktası $\rho$'yu, sonra $c_k$'leri, sonra $\theta_j$'leri belirler. Ters fonksiyon teoremi gereğince (N2, @thm:inverse-function) $\Phi_\eta(W^\circ)$ kümesi açıktır ve $F_\eta$'nın içindedir. $\Phi_\eta(W)$ kümesi kompakttır ve $F_\eta$'yı içerir. Demek ki $F_\eta$ sınırlıdır ve sınırı $\Phi_\eta(W \setminus W^\circ)$'nin içindedir. Bu, $W$'nin $2n$ yüzünün görüntülerinin birleşimidir. Her yüz, boyutu $n - 1$ olan bir küptür. $W$ üzerinde $\Phi_\eta$'nın türevi sınırlıdır ve $W$ dışbükeydir, dolayısıyla $\Phi_\eta$ orada bir Lipschitz dönüşümüdür. Dolayısıyla $F_\eta$'nın bir Lipschitz sınırı vardır. $F_1$'in sınırı $F_\eta$'ların sınırlarının birleşiminin içindedir, dolayısıyla $F_1$'in de bir Lipschitz sınırı vardır.

*Madde 3, hacim.* $F_\eta$ ve $\Phi_\eta(W)$ kümeleri, içeriği sıfır olan bir küme kadar farklıdır. Değişken değiştirme (N2, @cor:cov-boundary) ve @eq:dzet-jacobian gereğince şu geçerlidir:
$$ v(F_\eta) = v(\Phi_\eta(W)) = \int_W \pi^{r_2}nR_K\rho^{n-1} = \pi^{r_2}R_K . $$
İşaretlerin $2^{r_1}$ seçimi vardır.
:::

::: lean lem:dzet-cone
:::

$F_1$ kümesi, logaritmanın bir Lipschitz dönüşümü olmadığı $0$'a yaklaşır. $\rho$ koordinatı bundan kaçınır, çünkü $\Phi_\eta$, $\rho = 0$'da da pürüzsüzdür.

::: example ex:dzet-cones (Üç koni)
1. $K = \mathbb{Q}$ için $r = 0$'dır ve $F_1$, $0$ çıkarılmış $[-1, 1]$'dir. Hacmi $2 = 2^1\pi^0 \cdot 1$'dir.
2. Bir sanal kuadratik cisim için yine $r = 0$'dır ve $F_1$, merkezi çıkarılmış birim disktir; alanı $\pi$'dir.
3. $K = \mathbb{Q}(\sqrt2)$ ve $\varepsilon = 1 + \sqrt2$ için $F$ kümesi, karşılıklı iki dilim çiftinden oluşur (@fig:dzet-cone). $v_1 = (\log\varepsilon, -\log\varepsilon)$'dur, dolayısıyla $x \in F$ demek, $0 \leq c < 1$ ile $\log\lvert x_1/x_2\rvert = 2c\log\varepsilon$ demektir. Bu, $1 \leq \lvert x_1/x_2\rvert < \varepsilon^2$'dir. $\lvert x_1x_2\rvert \leq 1$ olan parçanın alanı $4\log\varepsilon = 3.52\ldots$'dir.
:::

::: figure fig:dzet-cone {fig=t2-dzet-cone width=0.7}
$\mathbb{Q}(\sqrt2)$ için $F$ konisi ve $j_K(\mathbb{Z}[\sqrt2])$ kafesi. Daha koyu parça, $x_1x_2 = \pm1$ hiperbolleri arasındaki $F_1$'dir. İşaretli noktalar, $\alpha = 3 + \sqrt2$ için, $\pm\alpha$ ve aynı $(\alpha)$ idealini veren başka elemanlardır. Bunlardan tam olarak ikisi, $\alpha$ ve $-\alpha$, $F$'nin içindedir.
:::

## Bir sınıfın ideallerinin sayısı

::: definition def:dzet-counting-function (İdeal sayma fonksiyonu)
Bir $K$ sayı cismi ve bir $X > 0$ gerçek sayısı için $I_K(X)$, $\mathcal{O}_K$'nin $\operatorname{N}\mathfrak{a} \leq X$ olan sıfırdan farklı $\mathfrak{a}$ ideallerinin sayısı olsun. $I_K$ fonksiyonuna $K$'nin **ideal sayma fonksiyonu** (ideal counting function) denir. Bir $C$ ideal sınıfı için $I_C(X)$, bunlardan $C$'nin içinde olanların sayısı olsun.
:::

::: lean def:dzet-counting-function
:::

Bu sayılar @prop:idfn-finite gereğince sonludur. Şunu koyuyoruz:
$$ \kappa_K = \frac{2^{r_1}(2\pi)^{r_2}R_K}{w_K\sqrt{\lvert d_K\rvert}} . $$ {#eq:dzet-kappa}

::: theorem thm:dzet-ideal-count (İdeallerin sayısı) {lean="none: Mathlib has the limit, but not the error term"}
$K$, derecesi $n$ olan bir sayı cismi olsun. Bir $A$ sabiti vardır, öyle ki $K$'nin her $C$ ideal sınıfı ve bütün $X \geq 1$ için şu geçerlidir:
$$ \lvert I_C(X) - \kappa_KX \rvert \leq A\,X^{1 - 1/n} . $$
Demek ki $\lvert I_K(X) - h_K\kappa_KX \rvert \leq h_KA\,X^{1-1/n}$ olur.
:::

::: proof
$C^{-1}$ sınıfında $\mathcal{O}_K$'nin bir $\mathfrak{b} \neq 0$ idealini seçin. $\mathfrak{a}$, $C$'de $\operatorname{N}\mathfrak{a} \leq X$ olan bir ideal ise, $\alpha \in \mathfrak{b}$ ve $\lvert\operatorname{N}(\alpha)\rvert \leq X\operatorname{N}\mathfrak{b}$ ile $\mathfrak{a}\mathfrak{b} = (\alpha)$ esastır. Tersine, $\alpha \neq 0$, $\mathfrak{b}$'nin içindeyse ve normu böyleyse $\mathfrak{b}$, $(\alpha)$'yı böler ve $\mathfrak{a} = (\alpha)\mathfrak{b}^{-1}$ bu türden bir idealdir. Demek ki $I_C(X)$, $\lvert\operatorname{N}(\alpha)\rvert \leq X\operatorname{N}\mathfrak{b}$ olan sıfırdan farklı $(\alpha) \subseteq \mathfrak{b}$ esas ideallerinin sayısıdır.

$(\alpha)$'nın üreteçleri, $u \in \mathcal{O}_K^{\times}$ olan $u\alpha$ elemanlarıdır. @lem:dzet-cone lemmasının 1. maddesi gereğince bunlardan tam olarak $w_K$ tanesi için $j_K(u\alpha) \in F$ olur. Dolayısıyla şu geçerlidir:
$$ w_K\,I_C(X) = \#\{ \alpha \in \mathfrak{b} : j_K(\alpha) \in F \text{ ve } \mathcal{N}(j_K(\alpha)) \leq X\operatorname{N}\mathfrak{b} \} . $$
$t = (X\operatorname{N}\mathfrak{b})^{1/n}$ olsun. O zaman $t \geq 1$'dir. $\mathcal{N}(tx) = t^n\mathcal{N}(x)$ ve $tF = F$ olduğundan sağdaki küme $j_K(\mathfrak{b}) \cap tF_1$'dir. Şimdi @thm:dzet-lattice-count, $F_1$'e ve eş hacmi $2^{-r_2}\sqrt{\lvert d_K\rvert}\operatorname{N}\mathfrak{b}$ olan (@thm:geon-covolume) $j_K(\mathfrak{b})$ kafesine uygulanır. Ana terim şudur:
$$ \frac{2^{r_1}\pi^{r_2}R_K}{2^{-r_2}\sqrt{\lvert d_K\rvert}\operatorname{N}\mathfrak{b}} \cdot X\operatorname{N}\mathfrak{b} = w_K\kappa_KX . $$
Hata en çok bir sabit çarpı $t^{n-1} = (X\operatorname{N}\mathfrak{b})^{1-1/n}$'dir. $w_K$'ye bölüyoruz. Sonlu sayıda sınıf vardır (@thm:fcls-finite), dolayısıyla tek bir $A$ sabiti hepsi için yeter. Son iddia, $h_K$ sınıf üzerinden toplamdır.
:::

Ana terim sınıfa bağlı değildir. Demek ki limitte $h_K$ sınıfın her biri, ideallerden aynı payı içerir.

::: example ex:dzet-cbrt2-count ($\mathbb{Z}[\sqrt[3]2]$'nin idealleri)
$K = \mathbb{Q}(\sqrt[3]2)$ olsun. Burada $r_1 = r_2 = 1$, $w_K = 2$, $d_K = -108$ ve $R_K = 1.347\ldots$ (@ex:unth-pure-cubics) ve $h_K = 1$'dir. Demek ki $\kappa_K = 2\pi \cdot 1.347\ldots/\sqrt{108} = 0.8146\ldots$'dır. Bir bilgisayar, normu en çok $X$ olan ideallerin sayısını bulur:

| $X$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- | --- |
| $I_K(X)$ | $9$ | $82$ | $820$ | $8144$ | $81\,471$ |
| $0.8146\ldots \cdot X$ | $8.1\ldots$ | $81.4\ldots$ | $814.6\ldots$ | $8146.2\ldots$ | $81\,462.4\ldots$ |

Teorem, $X^{2/3}$ büyüklüğünde bir hataya izin verir. Bütün $X \leq 10^5$ için fark en çok $89$'dur ve $(10^5)^{2/3} = 2154.4\ldots$'tür. @fig:dzet-ideals başlangıcı gösterir.
:::

::: figure fig:dzet-ideals {fig=t2-dzet-ideals width=0.85}
$X \leq 60$ için, $\mathbb{Z}[\sqrt[3]2]$'nin normu en çok $X$ olan ideallerinin sayısı ve $0.8146X$ doğrusu. $X$'teki basamak, normu $X$ olan ideallerin sayısıdır.
:::

Sayım ideallerin bir listesini gerektirmez. Asal idealleri birbiri ardına yerleştiren bir kalbur, normu $m$ olan ideallerin $a_m$ sayısını bütün $m \leq X$ için bir defada bulur.

::: algorithm alg:dzet-ideal-count (Her norm için ideallerin sayısı) {lean="none: the specification of the algorithm is the count of the ideals of bounded norm with its error term, and the Lean statement leaves the error term out"}
Girdi: $\mathbb{Z}[a]$, $K = \mathbb{Q}(a)$'nın tam sayılar halkası olacak biçimde bir $a$ kökü olan monik ve indirgenemez bir $f \in \mathbb{Z}[x]$ polinomu ve bir $X \geq 1$ tam sayısı. Çıktı: normu $1, \dots, X$ olan ideallerin $a_1, \dots, a_X$ sayıları.

```go file=examples/T2/zeta/zeta.go region=ideals
// Ideals returns a list a in which a[m] is the number of ideals of norm m
// for 1 <= m <= x, in the ring Z[a] = O_K given by the root a of f.
func Ideals(f splitting.Poly, x int64) []int64 {
    a := make([]int64, x+1)
    a[1] = 1 // the ideal (1)
    for p := int64(2); p <= x; p++ {
        if !Prime(p) {
            continue
        }
        for _, q := range norms(f, p, x) {
            for m := int64(1); q*m <= x; m++ {
                a[q*m] += a[m]
            }
        }
    }
    return a
}
```
:::

`norms` listesi, @thm:ramk-kummer-dedekind gereğince, $p$'nin üstündeki, $\operatorname{N}\mathfrak{p} \leq X$ olan her $\mathfrak{p}$ asal ideali için $\operatorname{N}\mathfrak{p}$'yi içerir. Normu $q$ olan $\mathfrak{p}$'nin adımından önce $a_m$, önceki asal ideallerin çarpımı olan, normu $m$ olan ideallerin sayısı olsun. $\mathfrak{p}$'yi de içerebilen bir ideal ya onu içermez ya da $\mathfrak{p}$ ile böyle bir idealin çarpımıdır. Demek ki $qm$'deki yeni sayı, eski sayı artı $m$'deki yeni sayıdır. Döngü $m$'yi artan sırada dolaşır, dolayısıyla $m$'deki eleman kullanıldığında yenidir.

::: check chk:dzet-ideals
1. $\mathbb{Q}(\sqrt{-5})$ için $\kappa_K$'yi hesaplayın. $\mathbb{Z}[\sqrt{-5}]$'in normu en çok $1000$ olan yaklaşık kaç ideali vardır ve bunların kaçı esastır?
2. $\mathbb{Q}(\sqrt5)$ için $F$ kümesini $\lvert x_1/x_2\rvert$ üzerine bir koşulla betimleyin.
3. @thm:dzet-ideal-count teoreminin ispatı neden $w_K$'ye böler?
:::

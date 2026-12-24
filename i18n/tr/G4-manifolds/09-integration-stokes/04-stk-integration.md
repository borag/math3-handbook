---
title: Formların integrali
source: content/G4-manifolds/09-integration-stokes/04-stk-integration.md
source_hash: "92d88150"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8'de $\eta = x \, dy$ formunu birim çember üzerinde $c(t) = (\cos t, \sin t)$ ile geri çektik ve $c^*\eta = \cos^2 t \, dt$ bulduk. Bunun bir periyot üzerindeki integrali $\pi$'dir. Bu sayı, parametrelendirme saat yönünün tersine işlediği sürece parametrelendirmeye bağlı değildir. Parametrelendirme saat yönünde işlerse sayı $-\pi$ olur. Bu kısımda yönlendirilmiş bir manifold üzerinde en yüksek dereceli bir formun integrali bu yolla, harita harita tanımlanır ve bir birimin ayrışımı ile yapıştırılır.

## Tek bir haritada

$\mathbb{R}^n$ ya da $\mathbb{H}^n$ içindeki açık bir $U$ kümesinde bir $n$-form, tek bir $f$ fonksiyonu için $\omega = f \, dx^1 \wedge \dots \wedge dx^n$ biçimindedir. $\omega$'nın desteği kompaktsa $\int_U \omega = \int_U f$ yazın; bu, N2'deki integraldir. $G \colon U' \to U$ bir difeomorfizma olsun. O zaman @prop:dfm-top-pullback gereğince $G^*\omega = (f \circ G) \det(dG) \, dy^1 \wedge \dots \wedge dy^n$ olur ve @thm:change-of-variables içinde $|\det dG|$ çarpanı vardır. Dolayısıyla
$$ \int_{U'} G^*\omega = \pm \int_U \omega , $$ {#eq:stk-change-sign}
olur; $U'$ üzerinde $\det dG > 0$ ise $+$, $U'$ üzerinde $\det dG < 0$ ise $-$ alınır. Bir formun integrali, yönlendirmeyi kaydeden bir işaretle birlikte bir fonksiyonun integralidir. Çember için $t \mapsto c(t)$ haritası ve $t \mapsto c(-t)$ haritası $\pi$ ve $-\pi$ verir.

## Bir manifold üzerinde

::: definition def:stk-integral (Formun integrali) {lean="none: Mathlib has no integral of a differential form over a manifold"}
$M$, sınırı olan ya da olmayan, $n$ boyutlu yönlendirilmiş bir manifold olsun ve $\omega$, $M$ üzerinde kompakt destekli bir $n$-form olsun.

1. $\operatorname{supp} \omega$, pozitif ya da negatif olan bir $x$ haritasının $U$ tanım kümesi içinde yer alıyorsa ve işareti $\epsilon = \pm 1$ ise $\int_M \omega = \epsilon \int_{x(U)} (x^{-1})^*\omega$ olur.
2. Genel durumda pozitif ya da negatif haritalardan oluşan bir $\{(U_\alpha, x_\alpha)\}$ atlası ve $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$ olan bir $\{\rho_\alpha\}$ birimin ayrışımı alın ve şunu yazın:
$$ \int_M \omega = \sum_\alpha \int_M \rho_\alpha \, \omega . $$ {#eq:stk-integral-sum}

Bu sayıya $M$ üzerinde $\omega$ için **diferansiyel formun integrali** (integral of a differential form) denir. $n = 0$ için $\int_M f$, noktalar üzerinde işaretleriyle birlikte $\pm f(p)$ değerlerinin toplamıdır.
:::

@eq:stk-integral-sum içindeki toplam sonludur: kompakt $\operatorname{supp} \omega$ kümesi, $\rho_\alpha$ desteklerinden yalnızca sonlu sayıda olanıyla kesişir, çünkü bu destekler yerel sonlu bir aile oluşturur. Her terim, 1. madde gereğince tek bir haritadaki integraldir. @fig:stk-partition-integral, $S^2$'nin alan formu ve iki stereografik harita için toplamı gösteriyor.

::: theorem thm:stk-integral-well-defined (İntegral iyi tanımlıdır) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
@def:stk-integral içindeki integral, haritaların ve birimin ayrışımının seçimine bağlı değildir. $\omega$'ya göre doğrusaldır ve $\int_{-M} \omega = -\int_M \omega$ olur. $F \colon N \to M$ yönlendirmeyi koruyan bir difeomorfizma ise $\int_N F^*\omega = \int_M \omega$ olur. $\omega$, pozitif bir hacim formunun negatif olmayan bir katı ise $\int_M \omega \ge 0$ olur ve kat bir noktada pozitifse $\int_M \omega > 0$ olur.
:::

::: proof
Tanımın 1. maddesinde $y$, $V \supseteq \operatorname{supp} \omega$ üzerinde işareti $\epsilon'$ olan ikinci bir harita olsun. $G = x \circ y^{-1}$ geçişinin $\det dG$ değeri $\epsilon \epsilon'$ işaretini taşır ve $y(U \cap V)$ üzerinde $(y^{-1})^*\omega = G^*(x^{-1})^*\omega$ olur. Her iki formun desteği $U \cap V$'nin görüntülerindedir. Bu yüzden $\epsilon \epsilon'$ işaretiyle @eq:stk-change-sign eşitliği $\epsilon' \int (y^{-1})^*\omega = \epsilon \int (x^{-1})^*\omega$ verir.

$\{\sigma_\beta\}$, benzer ikinci bir atlas için ikinci bir birimin ayrışımı olsun. Her $\rho_\alpha \sigma_\beta \omega$ çarpımının desteği kompakttır ve iki atlasın her birinden bir haritanın tanım kümesinde kalır; bu çarpımlardan yalnızca sonlu sayıda olanı $0$ değildir. 1. madde ve tek haritadaki doğrusallık gereğince
$$ \sum_\alpha \int_M \rho_\alpha \omega = \sum_\alpha \sum_\beta \int_M \rho_\alpha \sigma_\beta \omega = \sum_\beta \int_M \sigma_\beta \omega . $$
Doğrusallık, her haritadaki doğrusallıktan çıkar. $M$'nin pozitif bir haritası $-M$'nin negatif haritasıdır ve tersi de geçerlidir. Bu yüzden her $\epsilon$ işareti değişir, her terim de değişir. $F$ yönlendirmeyi koruyorsa, $M$'nin her $x$ haritası için $x \circ F$, $N$'nin $x$ ile aynı işaretli bir haritasıdır. $\rho_\alpha \circ F$ fonksiyonları bu haritalar için bir birimin ayrışımı oluşturur. $F^*(\rho_\alpha \omega)$'nın $x \circ F$ haritalarındaki integrali ile $\rho_\alpha \omega$'nın $x$ haritasındaki integrali aynı integraldir. Son olarak, $\epsilon$ işaretli bir haritada pozitif bir hacim formunun negatif olmayan bir katının $f$ katsayısı için $\epsilon f \ge 0$ olur. Kat $p$ noktasında pozitifse $\rho_\alpha(p) > 0$ olan bir $\alpha$ alın. $\rho_\alpha \omega$ teriminin integrali, açık bir kümede pozitif olan sürekli bir $\epsilon \rho_\alpha f \ge 0$ fonksiyonunun integralidir, dolayısıyla terim pozitiftir.
:::

## Sıfır ölçülü kümeler

Küresel koordinatlar küreyi, kapalı bir yarım çember dışında örter. Bir harita, eksik bıraktığı kısım ince olduğu sürece her şeyi örtmek zorunda değildir. Kapalı bir $K \subseteq M$ kümesi, her $(U, x)$ haritasında $x(K \cap U)$ sıfır ölçülü ise sıfır ölçülüdür. Örneğin daha düşük boyutlu bir altmanifoldun kompakt bir parçası böyledir.

::: lemma lem:stk-null-sets (Sıfır ölçülü bir kümeyi kaçıran haritalar) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
$(U, x)$, yönlendirilmiş bir $M$ manifoldunun pozitif bir haritası olsun ve $K = M \setminus U$ sıfır ölçülü olsun. O zaman kompakt destekli her $n$-form $\omega$ için $\int_M \omega = \int_{x(U)} (x^{-1})^*\omega$ olur; burada sağ taraf, mutlak yakınsak olan bir has olmayan integral olabilir.
:::

::: proof
@eq:stk-integral-sum toplamını alın. Her $x_\alpha$ haritasında $x_\alpha(K \cap U_\alpha)$ kümesi sıfır ölçülüdür. Bu yüzden $\int_M \rho_\alpha \omega$ terimi, $U_\alpha \setminus K = U_\alpha \cap U$ kümesinin görüntüsü üzerindeki integraldir. $U_\alpha \cap U$ üzerinde @eq:stk-change-sign ile $x$ haritasına geçin. Terimlerin toplamı o zaman $(x^{-1})^*(\sum_\alpha \rho_\alpha \omega) = (x^{-1})^*\omega$ formunun $x(U)$ üzerindeki integralidir.
:::

::: proposition prop:stk-sphere-area (Kürenin alanı) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
$S^2$'nin alan formu $\omega$ (@eq:dfm-area-form) için dış yönlendirmede $\int_{S^2} \omega = 4\pi$ olur.
:::

::: proof
$(\varphi, \theta) \in (0, \pi) \times (0, 2\pi)$ küresel haritası pozitiftir ve sıfır ölçülü olan kapalı bir yarım çemberi kaçırır. Bu haritada $\omega = \sin\varphi \, d\varphi \wedge d\theta$ olur (@eq:dfm-area-spherical). @lem:stk-null-sets gereğince
$$ \int_{S^2} \omega = \int_0^{2\pi} \int_0^\pi \sin\varphi \, d\varphi \, d\theta = 2\pi \cdot 2 = 4\pi . $$
:::

$\varphi_N$ haritası aynı sayıyı daha fazla işle verir. Yalnızca kuzey kutbunu kaçırır, negatiftir ve @eq:dfm-area-stereo eşitliğinden $\int_{S^2} \omega = -\int_{\mathbb{R}^2} \big(-4(1 + u^2 + v^2)^{-2}\big) \, du \, dv = 2\pi \int_0^\infty 4 r (1 + r^2)^{-2} \, dr = 4\pi$ elde edilir.

::: figure fig:stk-partition-integral {fig=g4-stk-partition-integral width=1.0}
Haritalar üzerinde bir toplam olarak integral. (a) Birimin ayrışımının $\rho_N$ fonksiyonuyla küre; $z = -1/2$ altında $1$, $z = 1/2$ üstünde $0$, gölgelendirme olarak gösterilmiştir. (b) $\rho_N \omega$ integrandının $\varphi_N$ haritasındaki büyüklüğü, $u^2 + v^2 \le 3$ diskinde desteklenen bir gölgelendirme olarak. (c) Aynı integrandın $r$ ile çarpımı, $r = \sqrt{u^2 + v^2}$ değerine karşı. Eğrinin altındaki alan $1$'dir, dolayısıyla $\rho_N \omega$ parçası $2\pi$'dir. $\rho_S \omega$'nın $\varphi_S$ içindeki parçası $z \mapsto -z$ simetrisi gereğince aynıdır ve toplam $4\pi$'dir.
:::

::: proposition prop:stk-torus-area (Simidin alanı) {lean="none: the statement uses the integral of a form over a manifold, which this library has not defined yet"}
$T$, yarıçapları $R > r > 0$ olan dönel simit, yani $\psi(u, v) = \big((R + r\cos v)\cos u, \ (R + r\cos v)\sin u, \ r\sin v\big)$ dönüşümünün görüntüsü olsun ve dış normali $N$ olsun. Alan formu $\mu = (i_N \, dx \wedge dy \wedge dz)|_T$ için $\int_T \mu = 4\pi^2 R r$ olur.
:::

::: proof
Kısmi türevler $\psi_u \times \psi_v = r(R + r\cos v) N$ verir ve $R + r\cos v > 0$'dır. Dolayısıyla $\psi^*\mu = \det(N, \psi_u, \psi_v) \, du \wedge dv = N \cdot (\psi_u \times \psi_v) \, du \wedge dv = r(R + r\cos v) \, du \wedge dv$ olur ve $(0, 2\pi)^2$ üzerindeki harita pozitiftir. İki çemberi kaçırır. @lem:stk-null-sets gereğince $\int_T \mu = \int_0^{2\pi}\!\int_0^{2\pi} r(R + r\cos v) \, du \, dv = 4\pi^2 R r$.
:::

## Altmanifoldlar üzerinde integraller

Bir $N$ manifoldu üzerindeki bir $k$-form $\omega$'nın, $N$'nin sınırı olan ya da olmayan, yönlendirilmiş, kompakt, $k$ boyutlu bir $S \subseteq N$ altmanifoldu üzerindeki integrali alınabilir: $\iota$ içerme dönüşümü için $\int_S \omega = \int_S \iota^*\omega$ yazın. $\mathbb{R}^n$ içindeki bir eğri için bu, N2'deki eğrisel integraldir. $\mathbb{R}^3$ içindeki bir yüzey için bu, N2'deki akıdır; çünkü ikisi de pozitif bir haritada bir geri çekmenin integralidir. @prop:dfm-angle-form içindeki $d\theta$ açı formu için $(0, 2\pi)$ üzerindeki $c(t)$ haritası bir noktayı kaçırır ve $d\theta$'yı $dt$'ye geri çeker. Böylece
$$ \int_{S^1} d\theta = 2\pi . $$ {#eq:stk-angle-integral}
Açılarının $d\theta \wedge d\varphi$ formuyla $T^2$ simidi aynı yolla $\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$ verir.

## Bilgisayarla integraller

Haritalar ve bir birimin ayrışımı bir hesaplama yöntemi de verir. @eq:stk-integral-sum içindeki her terim, $\mathbb{R}^n$ içinde kompakt destekli pürüzsüz bir fonksiyonun integralidir ve bir kuadratür kuralı bunu iyi hesaplar.

::: algorithm alg:stk-integrate (Bir 2-formun $S^2$ üzerindeki integrali, haritalarla)
girdi: $\mathbb{R}^3$ üzerinde, $\Phi_F = F_1 \, dy \wedge dz + F_2 \, dz \wedge dx + F_3 \, dx \wedge dy$ $2$-formunu temsil eden bir $F$ vektör alanı; panel sayısı ve Gauss-Legendre düğüm sayısı.

1. $[0, 1]$ üzerinde @eq:pou-step içindeki pürüzsüz $h$ basamağıyla $\rho_S = h(z + 1/2)$ ve $\rho_N = 1 - \rho_S$ olsun. O zaman $\rho_N$, $z \ge 1/2$ için, $\rho_S$ ise $z \le -1/2$ için sıfırdır.
2. $\varphi_N$ haritasında $\rho_N$'nin desteği $u^2 + v^2 \le 3$ diskidir. $\psi = \varphi_N^{-1}$ olmak üzere $\rho_N \, F(\psi) \cdot (\psi_u \times \psi_v)$ ifadesinin bu disk üzerinde kutupsal koordinatlarla integralini alın ve haritanın $-1$ işaretiyle çarpın.
3. Aynısını $\rho_S$ için $\varphi_S$ haritasında, $+1$ işaretiyle yapın.

çıktı: iki parça ve toplamları, $\int_{S^2} \Phi_F$.
:::

```go file=examples/G4/integrate/integrate.go region=chart
// ChartPart is the integral of rho * Phi_F over S^2 in the chart from the pole s, where rho is the function of the
// partition of unity that vanishes near that pole. The support lies in the disc u^2 + v^2 <= 3, which the
// computation covers in polar coordinates. The sign of the chart is applied.
func ChartPart(F Field, s float64, m, n int) float64 {
    rho := func(p Vec) float64 {
        if s > 0 {
            return 1 - RhoSouth(p)
        }
        return RhoSouth(p)
    }
    sg := StereoSign(s)
    return sg * Quad2(func(r, t float64) float64 {
        u, v := r*math.Cos(t), r*math.Sin(t)
        p, pu, pv := Stereo(s, u, v)
        return rho(p) * F(p).Dot(Cross(pu, pv)) * r
    }, 0, math.Sqrt(3), 0, 2*math.Pi, m, n)
}

// SphereIntegral is the integral of Phi_F over S^2 with the outward orientation, as the sum of the two chart parts
// (alg:stk-integrate). It returns the total and the parts from the north and the south charts.
func SphereIntegral(F Field, m, n int) (total, north, south float64) {
    north, south = ChartPart(F, 1, m, n), ChartPart(F, -1, m, n)
    return north + south, north, south
}
```

$F(p) = p$ için $\Phi_F$ alan formuna kısıtlanır ve program iki parçayı $2\pi$ ve $2\pi$, toplamı da $10^{-10}$ doğrulukla $4\pi$ olarak döndürür. Rastgele bir $G$ polinom alanı için $F = \operatorname{curl} G$ olduğunda toplam, @sec:stk-stokes kısmının öngördüğü gibi $10^{-10}$ doğrulukla $0$'dır. @prop:stk-torus-area içindeki simit tek bir harita ister ve program $4\pi^2 R r$ değerini döndürür.

::: check chk:stk-integration
1. $\int_{S^1} (x \, dy - y \, dx)$ integralini önce $c(t)$ haritasıyla, sonra saat yönündeki $c(-t)$ haritasıyla hesaplayın.
2. Birim disk üzerinde standart yönlendirmeyle $\omega = dx \wedge dy$ ve $(0, 1) \times (0, 2\pi)$ üzerinde $G(r, t) = (r\cos t, r\sin t)$ olsun. $\int \omega$ değerini bulmak için @eq:stk-change-sign ve @lem:stk-null-sets kullanın.
3. Tanım neden $\omega$'nın kompakt destekli olmasını istiyor? $\mathbb{R}$ üzerinde, @eq:stk-integral-sum toplamının $0$ olmayan sonsuz sayıda terimi olduğu bir form verin.
:::

---
title: "Değişkenlere ayırma"
source: content/C8-classical-mechanics/09-hamilton-jacobi/04-hjac-separation.md
source_hash: "f2c708c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir serbestlik derecesi için bir integral Hamilton-Jacobi denklemini çözer. Daha fazlası için genel bir yöntem yoktur. Ama bazı sistemler için, iyi seçilmiş koordinatlarda, denklem bir değişkenli $n$ probleme ayrılır [@landau1976, §48].

## Düşünce

$S(q, P) = S_1(q^1, P) + \dots + S_n(q^n, P)$ biçiminde bir çözüm ararız. Bu, **toplamsal değişken ayırma** (additive separation of variables) yöntemidir. Her $S_j$ konumlardan birine bağlıdır, ama $P$ parametrelerinin hepsine bağlı olabilir. O zaman $p_j = \partial S/\partial q^j$, kendi konumunun ve parametrelerin bir $w_j(q^j, P)$ fonksiyonudur.

::: proposition prop:hjac-separation (Değişkenlere ayırma)
$I_1, \dots, I_n$ açık aralıklar ve $V \subseteq \mathbb{R}^n$ açık olsun. $w_j(q^j, P)$, $I_j \times V$ üzerinde ve $K$, $V$ üzerinde pürüzsüz olsun ve
$$ H\bigl( q, w_1(q^1, P), \dots, w_n(q^n, P) \bigr) = K(P) , \qquad \det\Bigl( \frac{\partial w_i}{\partial P_j} \Bigr) \ne 0 $$ {#eq:hjac-separated}
eşitlikleri bütün $q \in I_1 \times \dots \times I_n$ ve $P \in V$ için geçerli olsun. $c_j \in I_j$ seçin. O zaman
$$ S(q, P) = \sum_{j = 1}^n\int_{c_j}^{q^j}w_j(s, P)\,ds $$ {#eq:hjac-quadratures}
durağan denklemin bir tam integralidir. Böyle $w_j$ fonksiyonları, yerel olarak, iki durumda vardır.

1. $H$ bir zincirdir: $j < n$ için $H_j = H_j(q^j, p_j, H_{j + 1})$ ve $H_n = H_n(q^n, p_n)$ olmak üzere $H = H_1$'dir ve $\partial H_j/\partial p_j$ kısmi türevlerinin hiçbiri ele alınan noktada $0$ değildir. Parametreler $H_j$'lerin $P_j$ değerleridir ve $K = P_1$'dir.
2. $n = 2$'dir ve $A_j(q^j, p_j)$ ve $B_j(q^j)$ fonksiyonlarıyla $H = (A_1 + A_2)/(B_1 + B_2)$'dir; burada, ele alınan noktada, $B_1 + B_2 \ne 0$ ve $\partial A_j/\partial p_j \ne 0$'dır. Parametreler $E$ ve bir $\beta$ sabitidir ve $w_1$, $w_2$ şunları çözer:
$$ A_1(q^1, w_1) - E\,B_1(q^1) = \beta , \qquad A_2(q^2, w_2) - E\,B_2(q^2) = -\beta . $$ {#eq:hjac-quotient}
:::

::: proof
Analizin temel teoremi gereğince $\partial S/\partial q^j = w_j$'dir ve $S$ pürüzsüzdür. Demek ki @eq:hjac-separated, @eq:hjac-kp eşitliğini verir ve $S$'nin karışık türevlerinin matrisi $(\partial w_i/\partial P_j)$'dir.

*Durum 1.* @thm:implicit-function gereğince $H_n(q^n, w_n) = P_n$ denkleminin pürüzsüz bir $w_n(q^n, P_n)$ çözümü vardır. Aynı yolla $H_j(q^j, w_j, P_{j + 1}) = P_j$, $w_j(q^j, P_j, P_{j + 1})$'i verir. Bütün $i$'ler için $p_i = w_i$ alınca bütün $j$'ler için $H_j = P_j$ ve $H = P_1$ elde ederiz. $(\partial w_i/\partial P_j)$ matrisi üçgenseldir ve köşegen elemanları $1/(\partial H_j/\partial p_j) \ne 0$'dır.

*Durum 2.* $w_j$ fonksiyonları aynı teorem gereğince vardır. @eq:hjac-quotient denklemlerinin toplamı $A_1 + A_2 = E(B_1 + B_2)$'dir, dolayısıyla $H = E$'dir. $a_j = \partial A_j/\partial p_j$ ile matrisin satırları $(B_1/a_1, 1/a_1)$ ve $(B_2/a_2, -1/a_2)$'dir. Determinantı $-(B_1 + B_2)/(a_1a_2) \ne 0$'dır.
:::

::: lean prop:hjac-separation
:::

$H$'de bulunmayan bir $q^j$ koordinatı hemen ayrılır: $w_j = P_j$ sabittir. Önerme bir test değil, yeterli koşullar verir. $\mathbb{R}^n$'deki serbest parçacık ve osilatörlerin bir toplamı Kartezyen koordinatlarda değişkenlerine ayrılır.

## Merkezî alan

::: example ex:hjac-central (Kutupsal koordinatlarda bir merkezî alan)
Hareket düzleminde, $U(r)$ potansiyel enerjisindeki bir $m$ kütlesi için
$$ H = \frac1{2m}\Bigl( p_r^2 + \frac{p_\theta^2}{r^2} \Bigr) + U(r) , \qquad p_r = mr' , \quad p_\theta = mr^2\theta' . $$
Bu, $H_2 = p_\theta$ olan bir zincirdir. Demek ki $w_\theta = M$ açısal momentumdur ve
$$ w_r = \pm\sqrt{2m(E - U(r)) - \frac{M^2}{r^2}} , \qquad S = M\theta + \int w_r\,dr . $$ {#eq:hjac-central}
Kökün içinde, etkin potansiyelle (@def:nwtn-effective-potential), $2m(E - U_{\mathrm{eff}}(r))$ vardır. $r$ büyürken $w_r > 0$'dır ve @eq:hjac-jacobi-stationary, $P = (E, M)$ ve $K = E$ ile şunları verir:
$$ \int\frac{m\,dr}{w_r} = t + \text{sabit} , \qquad \theta - \int\frac{M\,dr}{r^2w_r} = \text{sabit} . $$ {#eq:hjac-central-motion}
:::

@fig:hjac-separation, $m = 1$, $U = -1/r$, $E = -0.28$ ve $M = 1.2$ ile, @ex:nwtn-running-elements örneğindeki örnek yörüngenin iki momentumunu gösteriyor.

::: figure fig:hjac-separation {fig=c8-hjac-separation width=0.95}
Örnek yörüngenin ayrılmış momentumları. (a) $r = 1$ ve $r = 18/7$ dönüş noktaları arasında $p_r^2 = 2(E + 1/r) - M^2/r^2$ eğrisi. (b) $p_\theta = 1.2$ momentumu $\theta$'ya bağlı değildir.
:::

## Dönüş noktaları

$w_r$'nin integralini bir dönüş noktasında başlatmak istiyoruz. Bu nokta parametrelere bağlıdır ve orada $w_r = 0$'dır. Sonraki lemma bunun bir sorun çıkarmadığını söyler.

::: lemma lem:hjac-turning (Bir dönüş noktasında başlamak)
$g(r, P)$ pürüzsüz olsun ve $\rho(P)$, $r = \rho(P)$'de $g(\rho(P), P) = 0$ ve $\partial g/\partial r > 0$ olmak üzere pürüzsüz olsun. $\rho(P) < r < R$ için $g > 0$ olsun. O zaman $F(r, P) = \int_{\rho(P)}^r\sqrt{g(s, P)}\,ds$, $\rho(P) < r < R$ için pürüzsüzdür ve
$$ \frac{\partial F}{\partial P_j} = \int_{\rho(P)}^r\frac{\partial g/\partial P_j}{2\sqrt g}\,ds . $$ {#eq:hjac-turning}
:::

::: lean lem:hjac-turning
:::

Bunu @exr:hjac-turning alıştırmasında ispatlarsınız. Bir üst dönüş noktasında, işaretler değiştirilerek, aynısı geçerlidir. $r = \rho$'nun yakınında $F$ fonksiyonu $(r - \rho)^{3/2}$ gibi davranır. Hareket orada döner ve $-w_r$ ile sürer.

## Kuadratürle hareket

Bir bilgisayar @eq:hjac-central-motion integrallerini herhangi bir $U$ için hesaplayabilir. Uçlarda $1/w_r$ sonsuzdur. Şu değişken değiştirme
$$ r = \frac{r_{\min} + r_{\max}}2 - \frac{r_{\max} - r_{\min}}2\cos s , \qquad 0 \le s \le \pi , $$ {#eq:hjac-substitution}
bunu giderir, çünkü $dr/ds$ de uçlarda, $w_r$ ile aynı hızla, sıfır olur.

::: algorithm alg:hjac-quadrature (Bir merkezî yörünge boyunca süre ve açı)
1. girdi: $m > 0$, $U$, $E$, $M > 0$, ikisinde de $U_{\mathrm{eff}} = E$ ve $U_{\mathrm{eff}}' \ne 0$, aralarında ise $U_{\mathrm{eff}} < E$ olan $r_{\min} < r_{\max}$ dönüş noktaları, bir $0 < s_1 \le \pi$ ucu ve bir $N$ adım sayısı
2. $t = 0$ ve $\theta = 0$ koyun
3. $[0, s_1]$'i $N$ eşit parçaya bölün ve her parçanın üç $s$ Gauss noktasını $w$ ağırlıklarıyla alın
4. bu noktaların her biri için: @eq:hjac-substitution ile $r$'yi, $\dfrac{dr}{ds} = \dfrac{r_{\max} - r_{\min}}2\sin s$'yi ve $w_r = \sqrt{2m(E - U(r)) - M^2/r^2}$'yi hesaplayın
5. $w\,\dfrac{m}{w_r}\dfrac{dr}{ds}$'yi $t$'ye, $w\,\dfrac{M}{r^2w_r}\dfrac{dr}{ds}$'yi $\theta$'ya ekleyin
6. $r_{\min}$'den $r(s_1)$'e kadarki süre ve açı olan $t$ ve $\theta$'yı döndürün
:::

```go file=examples/C8/hamjac/hamjac.go region=quadrature

// Quadrature returns the time and the angle along a central orbit from the
// turning point rmin to the point r(s1), for the mass m, the potential energy
// u, the energy e and the angular momentum mm. It uses n equal steps with
// three Gauss points each.
func Quadrature(m float64, u func(float64) float64, e, mm, rmin, rmax, s1 float64, n int) (t, theta float64) {
    node := [3]float64{-math.Sqrt(0.6), 0, math.Sqrt(0.6)}
    weight := [3]float64{5.0 / 9, 8.0 / 9, 5.0 / 9}
    mid, half := (rmin+rmax)/2, (rmax-rmin)/2
    step := s1 / float64(n)
    for k := 0; k < n; k++ {
        for i, x := range node {
            s := step * (float64(k) + (1+x)/2)
            w := step / 2 * weight[i]
            r := mid - half*math.Cos(s)
            dr := half * math.Sin(s)
            wr := math.Sqrt(2*m*(e-u(r)) - mm*mm/(r*r))
            t += w * m / wr * dr
            theta += w * mm / (r * r * wr) * dr
        }
    }
    return t, theta
}

```

Hiçbir Gauss noktası parçasının bir ucu değildir. Demek ki kullandığımız her noktada $w_r > 0$'dır. Çembersel bir yörünge için $r_{\min} = r_{\max}$'tır ve buna izin verilmez. $s_1 = \pi$ için sonuçlar, radyal periyodun yarısı ve bir radyal periyottaki açının yarısıdır.

::: example ex:hjac-quadrature (İki yörünge)
Örnek yörünge için $s_1 = \pi$ ve $N = 20$, @ex:nwtn-running-elements örneğindeki periyot olan $2t = 14.993321$'i ve $10^{-12}$ duyarlıkla $2\theta = 2\pi$'yi verir. @fig:nwtn-rosette içindeki, $U = -1/r - 0.05/r^2$, $E = -0.33$ ve $M = 1.2$ olan rozetin dönüş noktaları $1$ ve $67/33$'tür. Sonuçlar $2t = 11.718283$ ve $2\theta = 6.513414$'tür. Açı $2\pi$'den $0.230229$ kadar büyüktür; bu, en yakın noktanın her radyal periyottaki dönmesidir.
:::

::: check chk:hjac-separation
1. İki osilatör, $H = \frac12(p_1^2 + p_2^2) + \frac12(\nu_1^2(q^1)^2 + \nu_2^2(q^2)^2)$, için parametreleri ve $w_j$ fonksiyonlarını yazın.
2. Düzlemdeki bir nokta için $H = \frac12(p_x^2 + p_y^2) + by$'dir. Değişkenleri ayırın ve bir tam integral bulun.
3. @prop:hjac-separation önermesinin 1. durumunda $\partial H_j/\partial p_j$ neden $0$'dan farklı olmalıdır? Merkezî alan için bir dönüş noktasında ne olur?
:::

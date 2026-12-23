---
title: Theorema Egregium
source: content/G3-curves-and-surfaces/07-theorema-egregium/03-egr-theorem.md
source_hash: "d6c82e37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:egr-compatibility içindeki Gauss denklemi, Gauss eğriliğini Christoffel sembolleri üzerinden verir. Bu semboller de birinci temel formdan gelir. Bu kısım sonucu ifade eder, Brioschi'nin yayımladığı bir formülle onu ikinci kez ispatlar ve formülü ortogonal ve izotermal koordinatlara uyarlar.

## Teorem

::: theorem thm:egr-theorema-egregium (Theorema Egregium)
Regüler bir yüzeyin Gauss eğriliği yalnızca birinci temel forma bağlıdır. Bir haritada $K$, $E$, $F$, $G$ fonksiyonlarının ve bunların birinci ve ikinci türevlerinin bir fonksiyonudur. $\boldsymbol{\varphi} \colon V \to \bar S$, $V \subseteq S$ açık kümesinin bir yerel izometrisi ise
$$ \bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p}) \quad\text{şu değerlerin her biri için: } \mathbf{p} \in V . $$ {#eq:egr-keeps-k}
:::

::: proof
@eq:egr-gauss ile $K = -\frac1E\big( (\Gamma^2_{12})_u - (\Gamma^2_{11})_v + \Gamma^1_{12}\Gamma^2_{11} + \Gamma^2_{12}\Gamma^2_{12} - \Gamma^1_{11}\Gamma^2_{12} - \Gamma^2_{11}\Gamma^2_{22} \big)$ olur. @prop:egr-christoffel-formulas ile semboller $E$, $F$, $G$ fonksiyonlarının ve bunların birinci türevlerinin fonksiyonlarıdır. Dolayısıyla $K$, $E$, $F$, $G$ fonksiyonlarının ve bunların ikinci mertebeye kadar türevlerinin bir fonksiyonudur. Şimdi $\mathbf{p} \in V$ alalım. @def:ffm-local-isometry sonrasında gördüğümüz gibi, $\boldsymbol{\varphi}$, $\mathbf{p}$ noktasının bir $V_0 \subseteq V$ açık komşuluğundan $\bar S$ içindeki bir açık küme üzerine bir difeomorfizmadır. $\mathbf{p}$ noktasında bir $\mathbf{x} \colon U \to V_0$ haritası alın. O zaman $\bar{\mathbf{x}} = \boldsymbol{\varphi} \circ \mathbf{x}$, $\bar S$ yüzeyinin bir haritasıdır ve @thm:ffm-isometry-criterion ile $\mathbf{x}$ ile aynı $E$, $F$, $G$ değerlerine sahiptir. Bu yüzden formül her iki harita için $\mathbf{x}^{-1}(\mathbf{p})$ noktasında aynı değeri verir ve $\bar K(\boldsymbol{\varphi}(\mathbf{p})) = K(\mathbf{p})$ olur.
:::

Bu teoreme **Theorema Egregium** denir. Demek ki $K$, yüzeyin sakinlerinin gördüğü hâliyle yüzeyin bir özelliğidir. Yüzey üzerindeki eğrilerin uzunluklarını, bunlardan da herhangi bir haritada $E$, $F$, $G$ fonksiyonlarını ve sonra $K$ değerini ölçebilirler. Asli eğrilikler böyle özellikler değildir: düzlem ve silindir yerel olarak izometriktir (@sec:ffm-isometries), ama düzlemde $k_1 = k_2 = 0$, silindirde ise $k_2 = -1/r$ olur. Yalnızca çarpımları sabittir. @fig:egr-helicoid-catenoid içindeki resim, @prop:ffm-helicoid-catenoid içindeki aileyi gösterir. Bütün yüzeyleri yerel olarak izometriktir ve $K$, karşılık gelen noktalarda aynı değeri alır.

::: figure fig:egr-helicoid-catenoid {fig=g3-egr-helicoid-catenoid width=1.0}
@eq:ffm-family içindeki $\mathbf{x}_t$ yüzeyleri; $t = 0$ (katenoit), $t = \pi/4$ ve $t = \pi/2$ (helikoit) için, $0 \le u \le 2\pi$ ve $-1.2 \le v \le 1.2$ üzerinde. Renk $K = -1/\cosh^4 v$ değerini gösterir ve üçünde de aynıdır. $\pm 1/\cosh^2 v$ asli eğrilikleri de aynıdır, ama doğrultuları $t$ büyüdükçe döner.
:::

## Brioschi formülü

Gauss denklemi üzerinden yapılan ispat Christoffel sembollerine ihtiyaç duyar. Brioschi, $K$ eğriliğini $E$, $F$, $G$ ile tek bir formülde yazdı ve onun formülünün ispatı teoremin ikinci bir ispatıdır.

::: theorem thm:egr-brioschi (Brioschi formülü)
$D = EG - F^2$ olmak üzere bir haritada
$$ K = \frac{1}{D^2} \left( \begin{vmatrix} -\frac12 E_{vv} + F_{uv} - \frac12 G_{uu} & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} - \begin{vmatrix} 0 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} \right) . $$ {#eq:egr-brioschi}
:::

::: proof
Satırları $\mathbf{a}$, $\mathbf{b}$, $\mathbf{c}$ olan determinanta $[\mathbf{a}, \mathbf{b}, \mathbf{c}]$ diyelim. Bu, $\langle \mathbf{a}, \mathbf{b} \times \mathbf{c} \rangle$ değeridir. Haritanın normali $\mathbf{N} = \mathbf{x}_u \times \mathbf{x}_v / \sqrt{D}$ olur, çünkü $\lvert \mathbf{x}_u \times \mathbf{x}_v \rvert^2 = EG - F^2$. Böylece @eq:gmap-efg, $e = [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]/\sqrt{D}$ verir; $f$ ve $g$ için de aynısı geçerlidir. @eq:gcv-formulas ile
$$ K = \frac{eg - f^2}{D} = \frac{[\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] - [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2}{D^2} . $$
İki $P$ ve $Q$ matrisi için $\det P \det Q = \det(PQ^{\mathsf T})$ olur ve $PQ^{\mathsf T}$, $P$ satırlarının $Q$ satırlarıyla iç çarpımlarının matrisidir. @eq:egr-second-products ve ondan önceki dört çarpımla bu,
$$ \begin{gathered} [\mathbf{x}_{uu}, \mathbf{x}_u, \mathbf{x}_v]\,[\mathbf{x}_{vv}, \mathbf{x}_u, \mathbf{x}_v] = \begin{vmatrix} \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle & \frac12 E_u & F_u - \frac12 E_v \\ F_v - \frac12 G_u & E & F \\ \frac12 G_v & F & G \end{vmatrix} , \\[6pt] [\mathbf{x}_{uv}, \mathbf{x}_u, \mathbf{x}_v]^2 = \begin{vmatrix} \lvert \mathbf{x}_{uv} \rvert^2 & \frac12 E_v & \frac12 G_u \\ \frac12 E_v & E & F \\ \frac12 G_u & F & G \end{vmatrix} . \end{gathered} $$
verir. İki determinant da sol üst elemanlarına göre doğrusaldır ve ikisinde de bu elemanın kofaktörü $EG - F^2$ olur. Bu yüzden iki sol üst elemandan da $\lvert \mathbf{x}_{uv} \rvert^2$ çıkarırsak farkları değişmez. Birinci eleman $\langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2$ olur, ikincisi $0$ olur. Geriye şunu göstermek kalır:
$$ \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle - \lvert \mathbf{x}_{uv} \rvert^2 = -\tfrac12 E_{vv} + F_{uv} - \tfrac12 G_{uu} . $$
$\langle \mathbf{x}_{uu}, \mathbf{x}_v \rangle = F_u - \frac12 E_v$ ifadesinin $v$'ye göre türevi $\langle \mathbf{x}_{uuv}, \mathbf{x}_v \rangle + \langle \mathbf{x}_{uu}, \mathbf{x}_{vv} \rangle = F_{uv} - \frac12 E_{vv}$ olur. $\langle \mathbf{x}_{uv}, \mathbf{x}_v \rangle = \frac12 G_u$ ifadesinin $u$'ya göre türevi $\langle \mathbf{x}_{uvu}, \mathbf{x}_v \rangle + \lvert \mathbf{x}_{uv} \rvert^2 = \frac12 G_{uu}$ olur. @thm:schwarz ile $\mathbf{x}_{uuv} = \mathbf{x}_{uvu}$ olduğundan iki denklemin farkı istenen eşitliktir.
:::

Bu sonuca **Brioschi formülü** (Brioschi's formula) denir. Uzundur, ama $E$, $F$, $G$ ile bunların birinci ve ikinci türevlerinden ve $3 \times 3$ [[determinant|determinant]] kurallarından başka bir şeye ihtiyaç duymaz. Ortogonal koordinatlarda çok daha kısa olur.

::: theorem thm:egr-orthogonal (Ortogonal koordinatlarda K)
$F = 0$ ise
$$ K = -\frac{1}{2\sqrt{EG}} \left[ \left( \frac{E_v}{\sqrt{EG}} \right)_v + \left( \frac{G_u}{\sqrt{EG}} \right)_u \right] . $$ {#eq:egr-orthogonal}
:::

::: proof
$F = 0$ iken @eq:egr-brioschi içindeki iki determinantın ilk satırlarına göre açılımı şunu verir:
$$ \det{}_1 - \det{}_2 = -\tfrac12 (E_{vv} + G_{uu})\,EG + \tfrac14 \big( E_uG_uG + E_vG_vE + E_v^2G + G_u^2E \big) . $$
$D^2 = E^2G^2$ ile böleriz:
$$ K = -\frac{1}{2EG} \left[ E_{vv} + G_{uu} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G} \right] . $$
Öbür tarafta $W = \sqrt{EG}$ olsun. O zaman $W_v/W = \frac12(E_v/E + G_v/G)$ olur, dolayısıyla $(E_v/W)_v = \frac1W\big(E_{vv} - \frac{E_v^2}{2E} - \frac{E_vG_v}{2G}\big)$. Aynı biçimde $(G_u/W)_u = \frac1W\big(G_{uu} - \frac{E_uG_u}{2E} - \frac{G_u^2}{2G}\big)$ olur. Bunların toplamının $-1/(2W)$ ile çarpımı, yukarıdaki köşeli parantezin $-1/(2EG)$ ile çarpımıdır.
:::

::: lean thm:egr-orthogonal
:::

::: theorem thm:egr-isothermal (İzotermal koordinatlarda K)
$E = G = \lambda$ ve $F = 0$ ise
$$ K = -\frac{\Delta (\log\lambda)}{2\lambda} , \qquad \Delta = \frac{\partial^2}{\partial u^2} + \frac{\partial^2}{\partial v^2} . $$ {#eq:egr-isothermal}
:::

::: proof
Burada $\sqrt{EG} = \lambda$, $E_v/\lambda = (\log\lambda)_v$ ve $G_u/\lambda = (\log\lambda)_u$ olur. Böylece @eq:egr-orthogonal, $K = -\frac{1}{2\lambda}\big( (\log\lambda)_{vv} + (\log\lambda)_{uu} \big)$ olur.
:::

::: lean thm:egr-isothermal
:::

@thm:ffm-isothermal-existence ile her noktanın izotermal koordinatlı bir haritası vardır, bu yüzden [[laplacian|Laplace operatörü]] formülü her yüzeyde uygulanır. Özellikle, bir izotermal haritada bir noktada ancak ve ancak $\Delta(\log\lambda) = 0$ ise $K = 0$ olur. Yani bunlar arasındaki düz metrikler [[harmonic-function|harmonik fonksiyonlar]]dan gelir.

::: example ex:egr-sphere-stereo (Stereografik koordinatlarda küre)
Stereografik haritada $r^2 = u^2 + v^2$ olmak üzere $E = G = \lambda = 4/(1 + r^2)^2$ ve $F = 0$ olur. Dolayısıyla $\log\lambda = \log 4 - 2\log(1 + r^2)$. Yalnızca $r$'nin bir fonksiyonu olan $h$ için $\Delta h = \frac1r (r h')'$ olur ve
$$ \Delta \log(1 + r^2) = \frac1r \left( \frac{2r^2}{1 + r^2} \right)' = \frac1r \cdot \frac{4r}{(1 + r^2)^2} = \frac{4}{(1 + r^2)^2} . $$
Böylece $\Delta(\log\lambda) = -8/(1 + r^2)^2$ olur ve @eq:egr-isothermal, $K = \frac{8}{(1 + r^2)^2} \cdot \frac{(1 + r^2)^2}{8} = 1$ verir.
:::

## Bilgisayarla eğrilik

Brioschi formülü yalnızca metriğe ihtiyaç duyan bir algoritma verir. $E_{vv}$, $F_{uv}$ ve $G_{uu}$ ikinci türevleri gerekir ve bunlar ikinci farklardan elde edilir.

::: algorithm alg:egr-brioschi (Bir metrikten Gauss eğriliği)
Girdi: $U$ üzerinde $E$, $F$, $G$ fonksiyonları, bir $(u, v)$ noktası ve bir $h$ adımı.

1. $E$, $F$, $G$ fonksiyonlarını $i, j \in \{ -1, 0, 1 \}$ olmak üzere dokuz $(u + ih, v + jh)$ noktasında hesaplayın.
2. Birinci türevleri merkezî farklarla, $E_{vv}$, $G_{uu}$ ve $F_{uv}$ türevlerini ise $(a_{+} - 2a_0 + a_{-})/h^2$ ve $(a_{++} - a_{+-} - a_{-+} + a_{--})/(4h^2)$ ikinci farklarıyla hesaplayın.
3. @eq:egr-brioschi değerini döndürün.
:::

::: lean alg:egr-brioschi
:::

```go file=examples/G3/surface/intrinsic.go region=brioschi
// BrioschiK returns the Gauss curvature at (u, v) from E, F, G and their first and second derivatives, by
// Brioschi's formula. The derivatives are central differences with the step h, so the error is of order h^2
// plus the rounding error of the second differences, of order eps/h^2.
func BrioschiK(m Metric, u, v, h float64) float64 {
    s := sample(m, u, v, h)
    E, F, G := s[1][1][0], s[1][1][1], s[1][1][2]
    Eu, Fu, Gu := s.du(0, h), s.du(1, h), s.du(2, h)
    Ev, Fv, Gv := s.dv(0, h), s.dv(1, h), s.dv(2, h)
    Evv := (s[1][2][0] - 2*E + s[1][0][0]) / (h * h)
    Guu := (s[2][1][2] - 2*G + s[0][1][2]) / (h * h)
    Fuv := (s[2][2][1] - s[2][0][1] - s[0][2][1] + s[0][0][1]) / (4 * h * h)
    a := det3([3][3]float64{
        {-Evv/2 + Fuv - Guu/2, Eu / 2, Fu - Ev/2},
        {Fv - Gu/2, E, F},
        {Gv / 2, F, G},
    })
    b := det3([3][3]float64{
        {0, Ev / 2, Gu / 2},
        {Ev / 2, E, F},
        {Gu / 2, F, G},
    })
    d := E*G - F*F
    return (a - b) / (d * d)
}

func det3(m [3][3]float64) float64 {
    return m[0][0]*(m[1][1]*m[2][2]-m[1][2]*m[2][1]) -
        m[0][1]*(m[1][0]*m[2][2]-m[1][2]*m[2][0]) +
        m[0][2]*(m[1][0]*m[2][1]-m[1][1]*m[2][0])
}
```

$h$ seçimi önemlidir. İkinci farkların Taylor serisinden gelen hatası $h^2$ mertebesindedir. Ayrıca $\varepsilon \approx 10^{-16}$ mertebesindeki yuvarlama hatasını $h^2$ ile bölerler. Tablo, $E = (2 + 0.8\cos v)^2$, $F = 0$, $G = 0.64$ simit metriği için `BrioschiK` hatasını $(0.3, 2.0)$ noktasında verir.

| $h$ | $10^{-1}$ | $10^{-2}$ | $10^{-3}$ | $10^{-4}$ | $10^{-5}$ | $10^{-6}$ |
|---|---|---|---|---|---|---|
| hata | $7.0 \cdot 10^{-4}$ | $7.0 \cdot 10^{-6}$ | $7.0 \cdot 10^{-8}$ | $6.9 \cdot 10^{-9}$ | $8.2 \cdot 10^{-7}$ | $2.1 \cdot 10^{-4}$ |

$h = 10^{-3}$ değerine kadar $h$ her $10$'a bölündüğünde hata $100$'e bölünür ve $10^{-4}$ değerinin altında $\varepsilon/h^2$ gibi büyür. En iyi adım $\varepsilon^{1/4} \approx 10^{-4}$ civarındadır. Paketin testleri $K$ değerini bu yolla $E = G = 1/v^2$ olan yarı düzlem, kutupsal düzlem, küre ve bir eyer için hesaplar. Ayrıca kürenin, bir simidin, katenoidin, helikoidin ve bir elipsoidin indüklenmiş metriğini alır ve @alg:gcv-curvatures ile karşılaştırır. Hepsi $10^{-4}$ hassasiyetle uyuşur.

::: check chk:egr-theorem
1. $E = 1$, $F = 0$, $G = r^2$ için $K$ değerini bulmak üzere @eq:egr-orthogonal kullanın.
2. Bir haritada $E = G = e^{2\mu(u, v)}$ ve $F = 0$ olsun. $K$ değerini $\mu$ ile yazın. Hangi $\mu$ için $K = 0$ olur?
:::

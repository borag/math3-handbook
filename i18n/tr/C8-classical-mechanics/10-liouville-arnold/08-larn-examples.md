---
title: "Sarkaç, merkezî alanlar ve rezonans"
source: content/C8-classical-mechanics/10-liouville-arnold/08-larn-examples.md
source_hash: "7402ce60"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sarkaç

Silindir üzerinde $H = \frac12p^2 - \cos q$ olsun. Bölüm 1'in $k$ dediği modül olan $\kappa = \sqrt{(1 + E)/2}$'yi ve @eq:nwtn-k içindeki $K(\kappa) = \int_0^{\pi/2}du/\sqrt{1 - \kappa^2\sin^2u}$ integralini kullanırız.

::: proposition prop:larn-pendulum (Sarkacın etkisi)
$-1 < E < 1$ için salınımın etkisi şudur:
$$ I(E) = \frac8\pi\int_0^{\pi/2}\frac{\kappa^2\cos^2u}{\sqrt{1 - \kappa^2\sin^2u}}\,du , $$ {#eq:larn-pendulum-action}
ve $T(E) = 2\pi\,dI/dE = 4K(\kappa)$'dır. $E \to 1$ iken $I(E) \to 8/\pi = 2.546479\ldots$'dur. $E > 1$ için iki dönmeden her birinin etkisi, işaret farkıyla, $\frac1{2\pi}\int_{-\pi}^\pi\sqrt{2(E + \cos q)}\,dq$'dur ve $E \to 1$ iken $4/\pi$'ye yakınsar.
:::

::: proof
$A$ genliği için $E = -\cos A$ ve $\kappa = \sin(A/2)$'dir. Simetri gereğince $I = \frac4{2\pi}\int_0^A\sqrt{2(\cos q - \cos A)}\,dq$'dur. @prop:nwtn-pendulum-period önermesinin ispatındaki gibi $\sin(q/2) = \kappa\sin u$ koyun. Kök $2\kappa\cos u$ olur ve $dq = 2\kappa\cos u\,du/\sqrt{1 - \kappa^2\sin^2u}$'dur. Bu, @eq:larn-pendulum-action formülünü verir. $T$ formülü, @prop:nwtn-pendulum-period ile birlikte @cor:larn-period sonucudur.

$0 \le \kappa \le 1$ için integrand $0$ ile $\cos^2u/\sqrt{1 - \sin^2u} = \cos u$ arasındadır. Demek ki $[0, 1] \times [0, \frac\pi2]$ üzerinde, $u = \frac\pi2$ için $0$ değeriyle, $(\kappa, u)$'ya göre süreklidir. Dolayısıyla limit integralin içine girer ve $\frac8\pi\int_0^{\pi/2}\cos u\,du = \frac8\pi$'dir. Son formülde integrand $\sqrt{2(1 + \cos q)} = 2\cos(q/2)$'ye düzgün yakınsar. Bunun $[-\pi, \pi]$ üzerindeki integrali $8$'dir.
:::

::: lean prop:larn-pendulum
:::

Demek ki ayırıcı eğrinin içindeki alan, @eq:hmec-sixteen içindeki gibi, $16$'dır. Ayırıcı eğride etki $8/\pi$'den $4/\pi$'ye sıçrar, çünkü eğri, $p = 0$'a kadar her biri alanın yarısını çevreleyen iki eğriye ayrılır. Ayırıcı eğrinin bir komşuluğu üzerinde etki-açı değişkenleri yoktur. Periyot iki yandan da sonsuza ıraksar (@fig:larn-pendulum-action, @fig:larn-period).

::: figure fig:larn-pendulum-action {fig=c8-larn-pendulum-action width=0.85}
Enerjiye karşı sarkacın etkisi. Salınımlar için $0$'dan $8/\pi = 2.546479$'a büyür. Bir dönme için (kesikli) $4/\pi = 1.273240$'ta başlar. Eğim $T/(2\pi)$'dir ve $E = 1$'de sonsuzdur.
:::

$K$ integrali iki ortalamayla hesaplanır. $0 < b_0 \le a_0$ için $a_{j + 1} = \frac12(a_j + b_j)$ ve $b_{j + 1} = \sqrt{a_jb_j}$ olsun. İki dizi de aynı limite, $a_0$ ve $b_0$'ın aritmetik-geometrik ortalamasına yakınsar. Gauss, $a$, $a_0 = 1$, $b_0 = \sqrt{1 - \kappa^2}$ için bu limit olmak üzere, $K(\kappa) = \pi/(2a)$ olduğunu ispatladı [@cox1984]. N5'te bir ispat vardır.

::: algorithm alg:larn-agm (İki ortalamayla $K$ integrali)
1. girdi: $0 \le \kappa < 1$ olan bir $\kappa$ modülü
2. $a = 1$ ve $b = \sqrt{(1 - \kappa)(1 + \kappa)}$ koyun
3. $a - b > 10^{-15}a$ olduğu sürece: $(a, b)$'nin yerine, sağda eski değerler olmak üzere, $\bigl( \frac12(a + b), \sqrt{ab} \bigr)$ koyun
4. $\pi/(2a)$'yı döndürün
:::

```go file=examples/C8/actionangle/actionangle.go region=agm
a, b := 1.0, math.Sqrt((1-x)*(1+x))
n := 0
for a-b > 1e-15*a && n < 60 {
    a, b = (a+b)/2, math.Sqrt(a*b)
    n++
}
return math.Pi / (2 * a), n
```

Yeni fark $\frac12(\sqrt a - \sqrt b)^2 \le (a - b)^2/(8b)$'dir. Demek ki doğru basamakların sayısı her adımda yaklaşık iki katına çıkar. $\kappa = 1$ için başlangıç $b = 0$'dır ve $a$, $0$'a giderdi. İntegral orada ıraksaktır.

::: example ex:larn-pendulum (Genliği $\pi/2$ olan sarkaç)
Burada $E = 0$ ve $\kappa = 1/\sqrt2$'dir. Ortalamalar şunlardır:

| Adım | $a$ | $b$ | $\pi/(2a)$ |
| --- | --- | --- | --- |
| 0 | 1 | 0.7071067812 | 1.570796 |
| 1 | 0.8535533906 | 0.8408964153 | 1.840302 |
| 2 | 0.8472249029 | 0.8472012667 | 1.854049 |
| 3 | 0.8472130848 | 0.8472130848 | 1.854075 |

Demek ki $K = 1.854075$ ve $T = 4K = 7.416299$'dur. Şimdi alanları kullanırız. $64$ düğümle @alg:larn-action ve $h = 10^{-4}$ ile @alg:larn-frequency şu değerleri verir:

| $E$ | $I(E)$ | $4K(\kappa)$ | $2\pi\,dI/dE$ |
| --- | --- | --- | --- |
| $-0.9$ | 0.100637 | 6.364014 | 6.364014 |
| $-0.5$ | 0.517316 | 6.743001 | 6.743001 |
| $0$ | 1.078705 | 7.416299 | 7.416299 |
| $0.5$ | 1.711048 | 8.626063 | 8.626063 |
| $0.9$ | 2.330173 | 11.633349 | 11.633349 |

Bu enerjiler için $16$ düğüm bile etkiyi $10^{-11}$'den küçük bir hatayla verir.
:::

::: figure fig:larn-period {fig=c8-larn-period width=0.85}
Enerjiye karşı sarkacın periyodu. Eğri, salınımlar için $4K(\kappa)$, dönmeler için $\kappa_1^2 = 2/(1 + E)$ ile $2\kappa_1K(\kappa_1)$'dir. Noktalar, alanlardan bulunan $2\pi\,dI/dE$'dir. Program bunların $10^{-6}$ duyarlıkla uyuştuğunu kontrol eder. $E = 1$'de periyot sonsuzdur.
:::

## Merkezî alanlar

::: proposition prop:larn-central-frequencies (Bir merkezî alanın etkileri ve frekansları) {lean="none: it takes the action-angle variables from the theorem on them, which is not in Lean"}
Düzlemde $M > 0$ olsun ve $r_{\min} < r_{\max}$, ikisinde de $U_{\mathrm{eff}} = E$ ve $U_{\mathrm{eff}}' \ne 0$, aralarında ise $U_{\mathrm{eff}} < E$ olan dönüş noktaları olsun. Bu $E$, $M$ ve $r_{\min} \le r \le r_{\max}$ ile verilen durumlar bir değişmez tor oluşturur. Etkileri şunlardır:
$$ I_\theta = M , \qquad I_r = \frac1\pi\int_{r_{\min}}^{r_{\max}}\sqrt{2m\bigl( E - U_{\mathrm{eff}}(r) \bigr)}\,dr . $$ {#eq:larn-radial-action}
$T_r$, bir en yakın noktadan sonrakine kadar geçen süre ve $\Delta\theta$, $\theta$'nın bu süredeki büyümesi olsun. O zaman frekanslar şunlardır:
$$ \nu_r = \frac{2\pi}{T_r} , \qquad \nu_\theta = \frac{\Delta\theta}{T_r} . $$ {#eq:larn-central-frequencies}
:::

::: proof
Durumlar, $(r, p_r)$ düzlemindeki kapalı bir eğri ile $\theta$ çemberinin çarpımını oluşturur. Bu çarpım kompakttır, bağlantılıdır ve $(H, M)$'nin bir seviye kümesinin bir bileşenidir. @ex:larn-central gereğince bütün noktaları regülerdir.

$M = p_\theta$'nın akışı $\theta$'ya $s$ ekler. $H$'nin $T_r$ süreli akışı $(r, p_r)$'yi geri getirir ve $\theta$'ya $\Delta\theta$ ekler. Demek ki $(H, M)$ integralleri için $v_r = (T_r, -\Delta\theta)$ ve $v_\theta = (0, 2\pi)$ vektörleri $\Gamma$'dadır. Bunlar bir tabandır. $(\tau_1, \tau_2) \in \Gamma$ ise $(r, p_r)$, $\tau_1$ süresinden sonra geri gelir, dolayısıyla $\tau_1$, $T_r$'nin bir katıdır. $v_r$'nin bir katını çıkardıktan sonra $\tau_1 = 0$ ve o zaman $\tau_2 \in 2\pi\mathbb{Z}$ olur.

$v_\theta$ eğrisi üzerinde yalnızca $\theta$, bir kez dolanarak, hareket eder ve $I_\theta = \frac1{2\pi}\oint M\,d\theta = M$'dir. $v_r$ eğrisi üzerinde $(r, p_r)$ çifti kendi eğrisini bir kez dolanır ve $\theta$ tur atmadan geri döner. Demek ki $2\pi I_r = \oint p_r\,dr$'dir ve bu, $\sqrt{2m(E - U_{\mathrm{eff}})}$'nin integralinin iki katıdır. @eq:larn-action-derivative gereğince
$$ dI_r = \frac{T_r}{2\pi}\,dE - \frac{\Delta\theta}{2\pi}\,dM , \qquad dI_\theta = dM . $$ {#eq:larn-central-derivatives}
Bunu $dE = \nu_r\,dI_r + \nu_\theta\,dI_\theta$'da yerine koyun ve $dE$ ile $dM$'nin katsayılarını karşılaştırın.
:::

::: example ex:larn-rosette (Rozet)
$m = 1$, $U = -1/r - 0.05/r^2$, $M = 1.2$ ve $E = -0.33$ olsun; bu, @fig:nwtn-rosette içindeki, $r_{\min} = 1$ ve $r_{\max} = 67/33$ olan yörüngedir. @alg:larn-action, $I_r = 0.073331$ verir. Radyal periyot $T_r = 11.718283$'tür, dolayısıyla $\nu_r = 0.536187$'dir. @exr:nwtn-rosette gereğince $\Delta\theta = 2\pi\sqrt{72/67}$'dir. Demek ki $\nu_\theta/\nu_r = \sqrt{72/67} = 1.036642$ ve $\nu_\theta = 0.555834$'tür. Oran irrasyoneldir. Demek ki yörünge torunda yoğundur ve düzlemdeki eğri $1 \le r \le 67/33$ halkasında yoğundur (@fig:larn-central).
:::

::: figure fig:larn-central {fig=c8-larn-central width=0.95}
Rozet yörüngesi. (a) Düzlemde $r = 1$ ile $r = 67/33$ arasındaki halkayı doldurur. (b) Uzun açısı $\theta$, dik kesiti $(r, p_r)$ eğrisi olan torun yandan görünüşü ve üzerindeki yörüngenin bir parçası. Halka, torun yukarıdan görünüşüdür.
:::

## Kepler problemi

::: proposition prop:larn-kepler-degenerate (Kepler problemi dejeneredir)
Düzlemde $k > 0$ ile $U = -k/r$ olsun ve $M > 0$ ve $-\frac{mk^2}{2M^2} < E < 0$ olsun. O zaman
$$ I_r + I_\theta = \sqrt{\frac{mk^2}{-2E}} , \qquad E(I_r, I_\theta) = -\frac{mk^2}{2(I_r + I_\theta)^2} , \qquad \nu_r = \nu_\theta = \frac{2\pi}T . $$ {#eq:larn-kepler-energy}
Demek ki bu torlar üzerindeki bütün hareketler periyodiktir ve $\det(\partial^2E/\partial I_i\,\partial I_j) = 0$'dır.
:::

::: proof
@thm:nwtn-kepler-orbit gereğince yörünge, kuvvet merkezi bir odakta olan bir elipstir, dolayısıyla $\Delta\theta = 2\pi$ ve $T_r = T$'dir. $a = k/(-2E)$ ve @prop:nwtn-third-law ile $T/(2\pi) = \sqrt{ma^3/k} = \sqrt m\,k\,(-2E)^{-3/2}$'dir. Demek ki @eq:larn-central-derivatives şu olur:
$$ dI_r = \sqrt m\,k\,(-2E)^{-3/2}\,dE - dM = d\bigl( \sqrt m\,k\,(-2E)^{-1/2} - M \bigr) . $$
$(E, M)$ çiftlerinin kümesi bağlantılıdır, dolayısıyla bir $c$ sabitiyle $I_r = \sqrt m\,k\,(-2E)^{-1/2} - M + c$'dir. $M$'yi sabit tutun ve $E \to -mk^2/(2M^2)$ olsun. Yörünge bir çembere yakınsar. @eq:larn-radial-action içinde aralık ve integrand $0$'a yakınsar, dolayısıyla $I_r \to 0$'dır. Formül $c$'ye yakınsar. Demek ki $c = 0$'dır. Enerji yalnızca $I_r + I_\theta$'ya bağlıdır. Demek ki iki kısmi türevi eşittir ve ikinci türevlerinin hepsi de eşittir.
:::

::: lean prop:larn-kepler-degenerate
:::

Örnek yörünge için $m = k = 1$, $E = -0.28$ ve $M = 1.2$'dir. Demek ki $I_r + I_\theta = 1/\sqrt{0.56} = 1.336306$ ve $I_r = 0.136306$'dır. Frekans $0.56^{3/2} = 0.419066$'dır; bu da $2\pi/14.993321$'dir.

Uzayda üçüncü bir etki vardır. Küresel koordinatlarla etkiler $I_r$, $I_\vartheta = M - \lvert M_3\rvert$ ve $I_\varphi = M_3$'tür ve enerji yalnızca $I_r + I_\vartheta + \lvert I_\varphi\rvert$'ye bağlıdır [@goldsteinpoolesafko2002, Bölüm 10]. Demek ki $M_3 > 0$ için üç frekansın hepsi eşittir. Başka açılarda bunların çoğu $0$'dır. @def:hjac-delaunay tanımındaki Delaunay değişkenlerinin etkileri $\Lambda = I_r + I_\vartheta + \lvert I_\varphi\rvert$, $M$ ve $M_3$'tür. Bunlarda enerji $-mk^2/(2\Lambda^2)$, frekans vektörü ise $(2\pi/T, 0, 0)$'dır. İki betimleme de doğrudur. @thm:larn-liouville-arnold teoreminin 3. iddiasındaki gibi, birinden ötekine geçişi $\mathrm{GL}_3(\mathbb{Z})$'deki bir matris verir. Düzlemde değişim, $(I_r + I_\theta, I_\theta)$ etkileriyle, $(\varphi_r, \varphi_\theta) \mapsto (\varphi_r, \varphi_\theta - \varphi_r)$'dir.

Bu dejenereliğin bir nedeni vardır. Kepler probleminin $n$'den çok integrali vardır, örneğin Runge-Lenz vektörü (@def:nwtn-runge-lenz), dolayısıyla yörüngeleri torlardan küçük kümeler üzerindedir.

## Rezonans ve frekans dönüşümü

::: definition def:larn-resonant (Rezonanslı tor) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
Frekans vektörü rezonanslı olan, yani bir $z \in \mathbb{Z}^n$, $z \ne 0$ için $\langle z, \nu\rangle = 0$ olan bir değişmez tora **rezonanslı tor** (resonant torus) denir.
:::

$\langle z, A\nu\rangle = \langle A^{\mathsf T}z, \nu\rangle$ olduğundan bu, açıların seçimine bağlı değildir. Rezonanslı bir tor üzerinde hiçbir yörünge yoğun değildir. $n = 2$ ve $\nu \ne 0$ için bütün yörüngeleri kapalıdır.

::: definition def:larn-frequency-map (Frekans dönüşümü)
$W$ üzerindeki etki-açı değişkenlerinde şu dönüşüme
$$ \nu \colon D \to \mathbb{R}^n , \qquad \nu(I) = \frac{\partial E}{\partial I}(I) $$ {#eq:larn-frequency-map}
**frekans dönüşümü** (frequency map) denir. $D$'nin her noktasında $\det(\partial\nu_i/\partial I_j) = \det(\partial^2E/\partial I_i\,\partial I_j) \ne 0$ ise sistem $D$ üzerinde dejenere değildir.
:::

::: lean def:larn-frequency-map
:::

::: proposition prop:larn-resonant-dense (Dejenere olmayan bir sistemde rezonanslı torlar)
$n \ge 2$ olsun ve sistem $D$ üzerinde dejenere olmasın. O zaman $\nu(I)$'sı rezonanslı olan $I \in D$'lerin kümesi $D$'de yoğundur ve sıfır ölçülüdür.
:::

::: proof
@thm:inverse-function gereğince $\nu$ dönüşümü bir yerel difeomorfizmadır. Demek ki $D$, $\nu$'nün her biri üzerinde bir açık küme üzerine bir difeomorfizma olduğu $D_k$ açık yuvarlarının sayılabilir bir birleşimidir. Rezonanslı vektörler, sayılabilir çoklukta $\langle z, \nu\rangle = 0$ hiperdüzleminin birleşimini oluşturur. Bu birleşim sıfır ölçülüdür ve @prop:pou-measure-zero-invariant gereğince $D_k$'deki ters görüntüsü de sıfır ölçülüdür. $\mathbb{R}^n$'de yoğundur, çünkü elemanları rasyonel olan bütün vektörleri içerir. Demek ki ters görüntüsü yoğundur.
:::

::: lean prop:larn-resonant-dense
:::

$n = 1$ için yalnızca $0$ frekansı rezonanslıdır ve yoğunluk bozulur.

::: example ex:larn-frequency-maps (Üç sistem)
Bağlaşık olmayan osilatörler için $E = \sum\nu_jI_j$'dir. Frekans dönüşümü sabittir ve torların ya hepsi rezonanslıdır ya da hiçbiri. Düzlemsel Kepler probleminin yalnızca rezonanslı torları vardır. $c \ne 0$ ile $-k/r + c/r^2$ alanında, @exr:larn-central-actions alıştırmasında bulacağınız gibi, sistem dejenere değildir. Alanın küçük bir değişikliği yeter.
:::

@fig:larn-resonance, dejenere olmayan bir sistemin rezonanslı torlarını gösteriyor. Etkiler düzleminin her noktası bir tordur. Verilen bir $z$ rezonansı olan torlar bir eğri üzerindedir.

::: figure fig:larn-resonance {fig=c8-larn-resonance width=0.95}
Frekansları genliğe bağlı olan iki osilatör: $E = I_1 + \frac32I_2 - \frac18(I_1^2 + I_2^2)$. (a) Etkiler düzleminde, $a, b \le 6$ için $\nu_2/\nu_1 = a/b$ olan torlar. Daha kalın çizgilerde $a + b$ daha küçüktür. (b) Frekans dönüşümü onları $0$'dan geçen doğrulara götürür. Bunların dördü $\nu_2/\nu_1$ ile işaretlidir.
:::

Sistem biraz bozulursa bu torlardan geriye ne kalır? Rezonanslı olanlar kırılgandır (@prop:kam-resonance-pendulum), ötekilerin birçoğu ise varlığını korur (@thm:kam-kam). Dejenere olmama koşulu orada bir varsayımdır (@def:kam-nondegenerate).

::: check chk:larn-examples
1. $H = \frac12(p_1^2 + p_2^2)$ ile $T^2$ üzerindeki serbest parçacık için $\nu(I)$'yı bulun. Sistem dejenere olmayan bir sistem midir? Hangi torlar rezonanslıdır?
2. @prop:larn-central-frequencies çembersel yörüngeleri neden dışarıda bırakır?
3. Düzlemdeki $U = \frac12r^2$ harmonik alanında $m = 1$'dir. $\nu_\theta/\nu_r$ nedir?
:::

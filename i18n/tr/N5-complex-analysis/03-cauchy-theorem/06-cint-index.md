---
title: Bir eğrinin indisi
source: content/N5-complex-analysis/03-cauchy-theorem/06-cint-index.md
source_hash: "b3fedf39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1/(z - a)$ fonksiyonunun kapalı bir eğri boyunca integrali, $2\pi i$ ile bir tam sayının çarpımıdır. Bu tam sayı, eğrinin $a$ noktası etrafında kaç kez döndüğünü sayar ve N2, Bölüm 12'deki [[winding-number|dolanım sayısıdır]]. Karmaşık analizde ona indis denir.

## Tanım

::: definition def:cint-index (Kapalı eğrinin indisi)
$\gamma$ kapalı ve parçalı pürüzsüz bir eğri olsun ve $a \in \mathbb{C} \setminus \gamma^*$ olsun. $\gamma$ eğrisinin $a$ noktasına göre **indis**i (index of a closed curve) şudur:
$$ n(\gamma, a) = \frac{1}{2\pi i} \oint_\gamma \frac{dz}{z - a} . $$ {#eq:cint-index}
:::

::: lean def:cint-index
:::

@prop:cint-circle-powers gereğince $n(C(a, r), a) = 1$ olur. Bir $k$ tam sayısı için $[0, 2\pi]$ üzerinde $a + r e^{ikt}$ eğrisinin $a$ noktasına göre indisi $k$'dır. Ters eğrinin indisi ters işaretlidir. Birleştirilmiş kapalı bir eğrinin indisi, @prop:cint-reparametrization gereğince indislerin toplamıdır.

Eğri boyunca $z - a = X + iY$ yazın. O zaman $\frac{dz}{z - a} = \frac{X \, dX + Y \, dY}{X^2 + Y^2} + i \, \frac{X \, dY - Y \, dX}{X^2 + Y^2}$ olur. Gerçek kısım $\log |z - a|$ fonksiyonunun gradyanıdır, bu yüzden kapalı bir eğri boyunca integrali @thm:gradient-theorem gereğince $0$'dır. Sanal kısım, merkezi $a$ olan N2'deki açı alanıdır (@def:angle-field). Dolayısıyla şunu buluruz:
$$ n(\gamma, a) = w(\gamma, a) , $$ {#eq:cint-index-winding}
burada $w$, @def:winding-number içindeki dolanım sayısıdır ve indis @thm:winding-integer gereğince bir tam sayıdır. Aşağıdaki ispat N2'ye ihtiyaç duymaz.

## Üç özellik

::: theorem thm:cint-index-integer (İndisin özellikleri) {lean="none: Mathlib has no winding number of a closed curve in the plane"}
$\gamma$ kapalı ve parçalı pürüzsüz bir eğri olsun.

1. Her $a \notin \gamma^*$ için $n(\gamma, a)$ indisi bir tam sayıdır.
2. $a \mapsto n(\gamma, a)$ fonksiyonu, $\mathbb{C} \setminus \gamma^*$ açık kümesinin her bileşeni üzerinde sabittir.
3. $\mathbb{C} \setminus \gamma^*$ kümesinin sınırsız bileşeninde değeri $0$'dır.
:::

::: proof
Madde 1. $\gamma \colon [\alpha, \beta] \to \mathbb{C}$ olsun ve şunları tanımlayalım:
$$ h(t) = \int_\alpha^t \frac{\gamma'(s)}{\gamma(s) - a} \, ds , \qquad \varphi(t) = e^{-h(t)} \big( \gamma(t) - a \big) . $$
$h$ fonksiyonu süreklidir ve her pürüzsüz parçada $h' = \gamma'/(\gamma - a)$ olur. Orada
$$ \varphi'(t) = e^{-h(t)} \big( -h'(t) (\gamma(t) - a) + \gamma'(t) \big) = 0 . $$
Yani $\varphi$ her parçada sabittir ve sürekli olduğu için $[\alpha, \beta]$ üzerinde sabittir. O zaman $e^{-h(\beta)} (\gamma(\beta) - a) = \gamma(\alpha) - a$ olur. $\gamma(\beta) = \gamma(\alpha) \ne a$ olduğundan $e^{h(\beta)} = 1$ buluruz. @thm:cps-exp-periodic gereğince $h(\beta) \in 2\pi i \mathbb{Z}$ ve $h(\beta) = 2\pi i \, n(\gamma, a)$ olur.

Madde 2. $\gamma^*$ kompakt olduğu için $V = \mathbb{C} \setminus \gamma^*$ kümesi açıktır. $a \in V$ olsun ve $\delta$, $a$ noktasının $\gamma^*$ kümesine uzaklığı olsun; bu sayı pozitiftir. $|b - a| < \delta/2$ ve $z \in \gamma^*$ için $|z - b| > \delta/2$ olur ve
$$ \Big| \frac{1}{z - b} - \frac{1}{z - a} \Big| = \frac{|b - a|}{|z - b| \, |z - a|} \le \frac{2 |b - a|}{\delta^2} . $$
Uzunluk kestirimi ile $|n(\gamma, b) - n(\gamma, a)| \le \frac{L(\gamma)}{2\pi} \cdot \frac{2|b - a|}{\delta^2}$ olur. Yani indis, $V$ üzerinde tam sayı değerli sürekli bir fonksiyondur. $V$'nin bir $E$ bileşeni bağlantılıdır (@thm:mcon-components). İndis $E$ üzerinde iki değer alsaydı, bunların arasında tam sayı olmayan bir değer de alırdı (@cor:mcon-ivt). Bu yüzden $E$ üzerinde sabittir.

Madde 3. $\gamma^* \subseteq D(0, R)$ olsun. $\{ |a| > R \}$ kümesi bağlantılıdır ve $V$ içindedir, bu yüzden tek bir bileşenin, yani sınırsız bileşenin içindedir. Diğer her bileşen $D(0, R)$ içindedir. $|a| > R$ için $\gamma^*$ üzerinde $|z - a| \ge |a| - R$ olur ve
$$ |n(\gamma, a)| \le \frac{L(\gamma)}{2\pi (|a| - R)} \to 0 \qquad (|a| \to \infty) . $$
Bileşen üzerinde sabit olan ve $0$'a yakınsayan bir tam sayı $0$'dır.
:::

İspattaki $h$ fonksiyonu, $\log(\gamma(\alpha) - a)$ sabiti farkıyla, $\gamma(t) - a$ ifadesinin eğri boyunca sürekli değişen bir logaritmasıdır. Sanal kısmı açının sürekli bir seçimidir ve toplam değişimi indisin $2\pi$ katıdır. @fig:cint-index bir eğriyi ve tümleyeninin bileşenlerinin indislerini gösteriyor.

::: figure fig:cint-index {fig=n5-cint-index width=0.5}
$0 \le t \le 2\pi$ için $\gamma(t) = e^{2it} + 0.8 \, e^{it}$ eğrisi, $0$ etrafında iki kez döner. Tümleyeninin üç bileşeni vardır. İndis, $0$'ı içeren küçük iç ilmekte $2$, ilmekler arasındaki bölgede $1$, sınırsız bileşende $0$'dır. Gölge, indisle birlikte koyulaşır.
:::

::: example ex:cint-index-circle (Bir çemberin indisi)
$C(c, r)$ çemberi için $D(c, r)$ açık diski tümleyenin bağlantılı bir alt kümesidir ve $c$ noktasını içerir. Bu yüzden $|a - c| < r$ için $n(C(c, r), a) = n(C(c, r), c) = 1$ olur. $|a - c| > r$ kümesi sınırsız bileşendir ve orada indis $0$'dır. Dolayısıyla çemberin içindeki her $a$ için, yalnızca merkezi için değil, $\oint_{C(c, r)} \frac{dz}{z - a} = 2\pi i$ olur.
:::

Basit kapalı bir eğri için Jordan eğri teoremi (@thm:jordan-curve) tümleyenin tam iki bileşeni olduğunu söyler. O zaman indis dışarıda $0$, içeride $1$ ya da $-1$'dir. Bu ciltte bu olguya ihtiyaç yoktur. Örneklerimizdeki eğriler için indis bir resimden okunabilir. $a$ noktasından, eğriyi sonlu sayıda noktada ve hiçbir noktada teğet olmadan kesen bir ışın çizin. $a$ noktasından bakıldığında eğrinin sağdan sola geçtiği kesişimleri $+1$, diğerlerini $-1$ sayın. Toplam indistir.

## Bir çokgenin indisi

$a$ noktasından geçmeyen $[v_0, v_1, \dots, v_{m-1}, v_0]$ kapalı çokgeni için indis, integral almadan hesaplanabilir. $[v_j, v_{j+1}]$ doğru parçası boyunca $z - a$ açısı mutlak değerce $\pi$'den az değişir. Bu yüzden değişim, esas argümandır:
$$ \theta_j = \operatorname{Arg} \frac{v_{j+1} - a}{v_j - a} \in (-\pi, \pi) . $$
İndis $\frac{1}{2\pi} \sum_j \theta_j$ değeridir ve bir tam sayıdır.

::: algorithm alg:cint-index (Dönme açılarıyla bir çokgenin indisi)
1. girdi: bir kapalı çokgenin $v_0, \dots, v_{m-1}$ köşeleri ve bir $a$ noktası
2. $s = 0$ olsun
3. $v_m = v_0$ olmak üzere $j = 0, 1, \dots, m - 1$ için:
4. | $a$, $[v_j, v_{j+1}]$ üzerindeyse bir hatayla durun
5. | $\operatorname{Arg} \big( (v_{j+1} - a)/(v_j - a) \big)$ değerini $s$'ye ekleyin
6. $s / 2\pi$ değerine en yakın tam sayıyı döndürün
:::

Döngü, esas argümanı `cmplx.Phase` ile alır.

```go file=examples/N5/contour/contour.go region=index
total := 0.0
for j := 0; j < n; j++ {
    p, q := v[j]-a, v[(j+1)%n]-a
    if onSegment(p, q) {
        return 0, ErrOnCurve
    }
    total += cmplx.Phase(q / p)
}
return int(math.Round(total / (2 * math.Pi))), nil
```

Sondaki yuvarlama, toplamın yuvarlama hatalarını giderir. Bir eğri, üzerindeki çok sayıda noktadan geçen bir çokgenle değiştirilebilir. Çokgen eğriye, $a$ noktasının eğriye uzaklığından daha az bir uzaklıkta yakın kalırsa, @exr:cint-close-curves gereğince ikisinin indisi aynıdır. @fig:cint-index içindeki resimdeki eğri için $400$ köşeli bir çokgen, $0$, $1.2$ ve $3$ noktalarında $2$, $1$ ve $0$ indislerini verir.

::: check chk:cint-index
1. $0 \le t \le 2\pi$ için $\gamma(t) = 2e^{-3it}$ eğrisinin $n(\gamma, 0)$ indisini bulun.
2. $\gamma = C(0, 1)$ olsun. $\oint_\gamma \frac{dz}{z - \frac12}$ ve $\oint_\gamma \frac{dz}{z - 2}$ integrallerini parametrizasyon kullanmadan hesaplayın.
3. $[1, i, -1, -i, 1]$ kare çokgeni ve $a = 0$ için @alg:cint-index içindeki dört $\theta_j$ açısını yazın.
:::

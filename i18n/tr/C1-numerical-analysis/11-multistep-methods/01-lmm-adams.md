---
title: Adams yöntemleri
source: content/C1-numerical-analysis/11-multistep-methods/01-lmm-adams.md
source_hash: "e63cfb5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y$, $\mathbb{R}^{d}$ içinde @eq:osm-ivp başlangıç değer problemini çözsün. Adım uzunluğu $h$, noktalar $t_n = t_0 + nh$ ve $y(t_n)$ değerlerine yaklaşımlar $y_n$ olsun. $f_n = f(t_n, y_n)$ yazarız. Tek adımlı bir yöntem, $f_{n - 1}, f_{n - 2}, \dots$ değerlerini kullandıktan sonra unutur. Adams yöntemleri bu değerleri saklar. Denklemin integral biçiminden başlarlar:
$$ y(t_{n + k}) = y(t_{n + k - 1}) + \int_{t_{n + k - 1}}^{t_{n + k}} f(t, y(t)) \, dt , $$ {#eq:lmm-integral}
ve integrali alınan fonksiyonu, $f$'nin bilinen değerlerinden geçen bir polinomla değiştirirler.

## Adams-Bashforth yöntemleri

$y_n, \dots, y_{n + k - 1}$ ve dolayısıyla $f_n, \dots, f_{n + k - 1}$ bilinsin. $p$, derecesi en çok $k - 1$ olan ve $j = 0, \dots, k - 1$ için $p(t_{n + j}) = f_{n + j}$ koşulunu sağlayan polinom olsun (@eq:itp-problem). $p$'yi @eq:lmm-integral içinde integrali alınan fonksiyonun yerine koyun. $s = (t - t_n)/h$ değişkeninde düğümler $0, 1, \dots, k - 1$ olur. Bu düğümlerin Lagrange tabanı $\ell_0, \dots, \ell_{k - 1}$ ile (@eq:itp-lagrange) interpolasyon polinomu $p(t_n + sh) = \sum_j f_{n + j} \ell_j(s)$ olur. Böylece
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k - 1} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds . $$ {#eq:lmm-ab}
Bu yönteme $k$ adımlı **Adams-Bashforth yöntemi** (Adams-Bashforth method) denir. Yöntem açıktır: $y_{n + k}$ bilinen değerlerle verilir. @fig:lmm-adams-interpolant içindeki resim, $k = 3$ için fikri gösteriyor. $f$'nin üç geçmiş değerinden geçen interpolasyon polinomu bir sonraki adımın üzerine uzatılır ve altındaki alan artımdır.

::: figure fig:lmm-adams-interpolant {fig=c1-lmm-adams-interpolant width=0.75}
$k = 3$ ve $h = 1$ ile Adams-Bashforth yöntemi. İkinci dereceden $p$ polinomu (vurgulu), $g(t) = f(t, y(t))$ fonksiyonunu (gri) $t_n$, $t_{n + 1}$ ve $t_{n + 2}$ noktalarında interpole eder. $[t_{n + 2}, t_{n + 3}]$ üzerinde $p$'nin altında kalan gölgeli alan $h (5 f_n - 16 f_{n + 1} + 23 f_{n + 2})/12$'dir; bu, $y_{n + 3} - y_{n + 2}$ artımıdır.
:::

$k = 3$ için taban $\ell_0(s) = \frac{1}{2} (s - 1)(s - 2)$, $\ell_1(s) = -s (s - 2)$ ve $\ell_2(s) = \frac{1}{2} s (s - 1)$'dir. $u = s - 2$ ile,
$$ \beta_0 = \int_0^1 \tfrac{1}{2} u (u + 1) \, du = \tfrac{5}{12} , \quad \beta_1 = -\int_0^1 u (u + 2) \, du = -\tfrac{16}{12} , \quad \beta_2 = \int_0^1 \tfrac{1}{2} (u + 1)(u + 2) \, du = \tfrac{23}{12} . $$
Aynı hesap $k = 1, 2, 4$ için aşağıdaki tablonun ilk satırlarını verir. $k = 1$ için interpolasyon polinomu $f_n$ sabitidir ve yöntem Euler yöntemidir. Ağırlıklar toplamı 1'dir, çünkü $f = 1$ sabiti hatasız interpole edilir ve bir adım üzerindeki integrali $h$'dir.

| Yöntem | Formül |
| --- | --- |
| AB1 | $y_{n + 1} = y_n + h f_n$ |
| AB2 | $y_{n + 2} = y_{n + 1} + \frac{h}{2} (3 f_{n + 1} - f_n)$ |
| AB3 | $y_{n + 3} = y_{n + 2} + \frac{h}{12} (23 f_{n + 2} - 16 f_{n + 1} + 5 f_n)$ |
| AB4 | $y_{n + 4} = y_{n + 3} + \frac{h}{24} (55 f_{n + 3} - 59 f_{n + 2} + 37 f_{n + 1} - 9 f_n)$ |
| AM1 | $y_{n + 1} = y_n + h f_{n + 1}$ |
| AM2 | $y_{n + 1} = y_n + \frac{h}{2} (f_{n + 1} + f_n)$ |
| AM3 | $y_{n + 2} = y_{n + 1} + \frac{h}{12} (5 f_{n + 2} + 8 f_{n + 1} - f_n)$ |
| AM4 | $y_{n + 3} = y_{n + 2} + \frac{h}{24} (9 f_{n + 3} + 19 f_{n + 2} - 5 f_{n + 1} + f_n)$ |

Program ağırlıkları kesirlerle, kesin olarak hesaplar. Lagrange tabanını `math/big` ile kurar, integralini alır ve herhangi bir $k$ için tabloyu elde eder. Yöntemleri tablodaki gibi mertebelerine göre adlandırırız: ABp, $p$ adımlıdır.

```go file=examples/C1/multistep/multistep.go region=adams-bashforth
nodes := make([]int, p) // f is interpolated at t_n, ..., t_{n+p-1}
for j := range nodes {
    nodes[j] = j
}
return adams("AB"+itoa(p), p, nodes) // and the interpolant is integrated over [t_{n+p-1}, t_{n+p}]
```

## Adams-Moulton yöntemleri

Adams-Bashforth yönteminin interpolasyon polinomu, düğümlerinin dışında kullanılır; interpolasyonun doğruluğu en düşük orada olur (@thm:itp-error). Yeni noktayı da düğüm olarak ekleyen yönteme $k$ adımlı **Adams-Moulton yöntemi** (Adams-Moulton method) denir. İnterpolasyon polinomu $p$'nin derecesi en çok $k$, düğümleri $t_n, \dots, t_{n + k}$'dir ve
$$ y_{n + k} = y_{n + k - 1} + h \sum_{j = 0}^{k} \beta_j f_{n + j} , \qquad \beta_j = \int_{k - 1}^{k} \ell_j(s) \, ds , $$ {#eq:lmm-am}
bu kez $0, \dots, k$ düğümlerinin $k + 1$ elemanlı tabanıyla. $f_{n + k} = f(t_{n + k}, y_{n + k})$ değeri bilinmeyen $y_{n + k}$'ya bağlıdır, bu yüzden yöntem kapalıdır. $k = 1$ için bu, [[trapezoidal-method|yamuk yöntemi]]dir. [[implicit-euler-method|Kapalı Euler yöntemi]] ise tek düğümü $t_{n + 1}$ olan durumdur. Tablo AMp'yi, yani $p - 1$ adımlı $p$ mertebeli yöntemi listeler ($p = 1$ için bir adım).

```go file=examples/C1/multistep/multistep.go region=adams-moulton
k := max(p-1, 1)
nodes := make([]int, p) // f is interpolated at the p points t_{n+k-p+1}, ..., t_{n+k}, the new one included
for j := range nodes {
    nodes[j] = k - p + 1 + j
}
return adams("AM"+itoa(p), k, nodes)
```

$y_{n + k}$ için denklem, bilinen bir $g$ ile $z = g + h \beta_k f(t_{n + k}, z)$ biçimindedir. @prop:osm-implicit-solvable içindeki gibi, $h \lvert \beta_k \rvert L < 1$ olduğunda tek bir çözümü vardır ve sabit nokta yinelemesi ona yakınsar. Newton yöntemi daha büyük $h$ için de çalışır.

## Yerel hata

Bir adımın hatası, interpolasyon polinomunun hatasından gelir. $y_n, \dots, y_{n + k - 1}$ değerleri kesin olsun, yani $y_{n + j} = y(t_{n + j})$. O zaman $f$ değerleri $y'$ değerleridir ve yeni değerin hatası, $y'$ için interpolasyon hatasının integralidir.

::: proposition prop:lmm-adams-coefficients (Adams yöntemlerinin hatası) {lean="none: the proof needs the error of polynomial interpolation, which this library has not stated yet"}
$y$ skaler bir çözüm olsun ve $y_n, \dots, y_{n + k - 1}$ değerleri kesin olsun. $y \in C^{k + 1}$ ise Adams-Bashforth yöntemi @eq:lmm-ab için
$$ y(t_{n + k}) - y_{n + k} = \gamma_k h^{k + 1} y^{(k + 1)}(\xi) , \qquad \gamma_k = \frac{1}{k!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds , $$
olacak şekilde bir $\xi \in (t_n, t_{n + k})$ vardır. $y \in C^{k + 2}$ ise ve $y_{n + k}$, @eq:lmm-am denklemini çözerse, $y(t_{n + k}) - y_{n + k} - h \beta_k (f(t_{n + k}, y(t_{n + k})) - f_{n + k}) = \gamma_{k + 1}^{*} h^{k + 2} y^{(k + 2)}(\xi)$ olur, burada $\gamma_{k + 1}^{*} = \frac{1}{(k + 1)!} \int_{k - 1}^{k} s (s - 1) \cdots (s - k) \, ds$'dir. Özellikle Adams-Bashforth yöntemi, $y$ derecesi en çok $k$ olan bir polinom olduğunda, Adams-Moulton yöntemi ise $y$'nin derecesi en çok $k + 1$ olduğunda kesin sonuç verir.
:::

::: proof
Adams-Bashforth durumunu alalım. Değerler kesin olduğundan $f_{n + j} = y'(t_{n + j})$ olur ve $p$, $g = y'$ fonksiyonunu interpole eder. @eq:lmm-integral denkleminden @eq:lmm-ab denklemini çıkarın: $y(t_{n + k}) - y_{n + k} = \int (g - p) \, dt$, integral $[t_{n + k - 1}, t_{n + k}]$ üzerindedir. @thm:itp-error gereğince, $\ell(t) = \prod_{j < k} (t - t_{n + j})$ düğüm polinomu ile $g(t) - p(t) = g^{(k)}(\xi_t) \, \ell(t) / k!$ olur. Son adımın içinde $\ell$'nin sıfırı yoktur, bu yüzden işareti değişmez. $(g - p)/\ell$ bölümü orada süreklidir ve $g^{(k)}/k!$'nin $[t_n, t_{n + k}]$ üzerindeki en küçük ve en büyük değeri arasında kalır. İntegraller için ortalama değer teoremiyle, bu iki değer arasında bir $c$ için $\int (g - p) = c \int \ell$ olur ve ara değer teoremiyle bir $\xi$ için $c = g^{(k)}(\xi)/k!$ olur. Son olarak $g^{(k)} = y^{(k + 1)}$ ve $\int \ell \, dt = h^{k + 1} \int_{k - 1}^{k} s (s - 1) \cdots (s - k + 1) \, ds$'dir. Adams-Moulton durumu, fazladan $t_{n + k}$ düğümü dışında aynıdır; soldaki ek terimin nedeni, $f_{n + k}$'nın $y(t_{n + k})$'dan değil $y_{n + k}$'dan hesaplanmasıdır.
:::

Demek ki $f$'nin $k$ geçmiş değerini kullanan yöntemin yerel hatası $O(h^{k + 1})$, aynı $k$ ile kapalı yöntemin yerel hatası $O(h^{k + 2})$'dir. Sabitler, AB1-AB4 için $\gamma_1, \dots, \gamma_4 = \frac{1}{2}, \frac{5}{12}, \frac{3}{8}, \frac{251}{720}$ ve AM1-AM4 için $\gamma^{*} = -\frac{1}{2}, -\frac{1}{12}, -\frac{1}{24}, -\frac{19}{720}$'dir. Aynı mertebede kapalı yöntemin sabiti daha küçüktür: açık yöntemin sabiti 2. mertebede onun 5 katı, 3. mertebede 9 katı, 4. mertebede yaklaşık 13 katıdır. @fig:lmm-adams-errors içindeki resim bunu, çözümü $e^{\sin t}$ olan $y' = y \cos t$, $y(0) = 1$ problemi üzerinde ölçer. Doğruların eğimleri $-1$, $-2$, $-3$ ve $-4$'tür, yani ABp ve AMp, $p$ mertebesiyle yakınsar. Tek adımlı yöntemlerde olduğu gibi, global hatadaki $h$ kuvveti yerel hatadakinden bir eksiktir; bu, @sec:lmm-equivalence kısmında ispatlanır.

::: figure fig:lmm-adams-errors {fig=c1-lmm-adams-errors width=0.8}
$y' = y \cos t$, $y(0) = 1$ için $t = 1$ noktasında AB1-AB4 (düz çizgi) ve AM1-AM4 (kesikli çizgi) yöntemlerinin hatası, $n$ adım sayısına karşı. Başlangıç değerleri klasik Runge-Kutta yönteminden alınmıştır. Aynı renkteki doğrular aynı $p = 1, 2, 3, 4$ mertebesine ve $-p$ eğimine sahiptir. $n = 320$ için AB4 ve AM4 hataları $7.2 \cdot 10^{-11}$ ve $5.5 \cdot 10^{-12}$'dir.
:::

## Öngörücü ve düzeltici

Kapalı bir yöntem her adımda bir çözücü gerektirir. İyi bir başlangıç değeri çözücüyü kısaltır ve aynı mertebeden açık yöntem bunu verir. Bu, **öngörücü-düzeltici yöntem**in (predictor-corrector method) fikridir. ABp ve AMp çiftinin bir adımı, harfleriyle adlandırılan dört parçadan oluşur:

1. P (öngör): geçmiş değerlerden ABp ile $y^{P}$.
2. E (değerlendir): $f^{P} = f(t_{n + k}, y^{P})$.
3. C (düzelt): bilinmeyen $f_{n + k}$ yerine $f^{P}$ ile AMp'den $y^{C}$.
4. E (değerlendir): $f_{n + k} = f(t_{n + k}, y^{C})$, sonraki adımlar için değer.

Bu PECE düzeni, düzeltici denklemi için öngörücüden başlayan tek bir sabit nokta adımıdır. Açıktır ve adım başına $f$'nin iki değerlendirmesine mal olur. Değerler kesin ise öngörücünün hatası $O(h^{p + 1})$'dir. O zaman $f^{P}$, kesin değerden $O(h^{p + 1})$ kadar farklıdır ve düzeltici onu $h \beta_k$ çarpanıyla kullanır. Böylece $y^{C}$, düzeltici denklemin çözümünden $O(h^{p + 2})$ kadar farklıdır ve çift $p$ mertebesine ve neredeyse düzeltici kadar hataya sahip olur.

```go file=examples/C1/multistep/multistep.go region=pece
yp := append([]float64(nil), ys[m-1]...) // P: y^P = y_{m-1} + h sum beta*_j f_{m-p+j}
for j := 0; j < p; j++ {
    for i := range yp {
        yp[i] += h * bp[j] * fs[m-p+j][i]
    }
}
fp := f(t, yp)                           // E
yc := append([]float64(nil), ys[m-1]...) // C: y^C = y_{m-1} + h (sum beta_j f_{m-kc+j} + beta_kc f^P)
for j := 0; j < kc; j++ {
    for i := range yc {
        yc[i] += h * bc[j] * fs[m-kc+j][i]
    }
}
for i := range yc {
    yc[i] += h * bc[kc] * fp[i]
}
ys = append(ys, yc)
fs = append(fs, f(t, yc)) // E
```

Çift, ek bir maliyet olmadan kendi hatasını da kestirir. $C^{*} = \gamma_p$ ve $C = \gamma_p^{*}$, ABp ve AMp'nin sabitleri olsun. Kesin geçmiş değerler için,
$$ y(t_{n + k}) - y^{P} \approx C^{*} h^{p + 1} y^{(p + 1)} , \qquad y(t_{n + k}) - y^{C} \approx C h^{p + 1} y^{(p + 1)} . $$
İkisini çıkarın: $y^{C} - y^{P} \approx (C^{*} - C) h^{p + 1} y^{(p + 1)}$. Böylece
$$ y(t_{n + k}) - y^{C} \approx \frac{C}{C^{*} - C} \, (y^{C} - y^{P}) . $$ {#eq:lmm-milne}
Bu, Milne tekniğidir. Çarpan $p = 2$ için $-\frac{1}{6}$, $p = 4$ için $-\frac{19}{270}$'dir. Aynı mertebeden iki sonucun farkı, Bölüm 10'daki adım yarılamada olduğu gibi hatayı kestirir. Bir test probleminde Go testleri, kestirimin gerçek yerel hatanın 0.7 ile 1.4 katı arasında kaldığını kontrol eder. Bir program bu kestirimi toleransla karşılaştırır ve adımı kabul eder ya da reddeder.

## Runge-Kutta yöntemlerine göre maliyet

4\. mertebeden klasik Runge-Kutta yöntemi adım başına $f$'nin dört değerlendirmesini gerektirir; AB4 bir, 4. mertebeden PECE çifti iki değerlendirme gerektirir. Maliyetin büyük kısmını değerlendirmeler oluşturduğunda, örneğin çok cisimli gezegen yörüngelerinde ya da $f$'nin büyük bir simülasyonla verildiği durumlarda, bu 2 ile 4 arasında bir çarpandır. Bedeli şudur: yöntem $k$ başlangıç değeri ister ve adımı değiştirmek bedava değildir, çünkü geçmiş değerler eski ızgara üzerindedir. @sec:lmm-practice kısmında iki noktaya da döneceğiz. Önce genel yöntemin teorisine ihtiyacımız var; bu teori, işe yaramayan katsayı seçimlerinin de bulunduğunu gösterecek.

::: pitfall pit:lmm-start-order
$y_1, \dots, y_{k - 1}$ başlangıç değerleri yöntem kadar doğru olmalıdır. AB4 Euler adımlarıyla başlarsa, başlangıç değerlerinin $O(h^{2})$ hatası sonraki bütün değerlerin 4. mertebesini bozar. $p$ mertebeli bir Runge-Kutta yöntemi ya da birkaç başlangıç adımı için $p - 1$ mertebeli bir yöntem mertebeyi korur.
:::

::: check chk:lmm-adams
1. @eq:lmm-ab denklemindeki $\beta_j$ ağırlıklarının her $k$ için toplamının 1 olduğunu gösterin.
2. $y' = -y$ için $h = 0.1$, $y_0 = 1$ ve $y_1 = e^{-0.1}$ ile AB2'nin bir adımını yapın. $y_2$'yi $e^{-0.2}$ ile karşılaştırın.
3. 2\. mertebeden bir PECE adımında $y^{P} = 1.2340$ ve $y^{C} = 1.2316$'dır. $y^{C}$'nin hatasını kestirin.
:::

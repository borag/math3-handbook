---
title: Katsayının indeksi
source: content/N24-integral-equations/08-riemann-hilbert/02-rhpr-index.md
source_hash: "ebdaf444"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t$, $\Gamma$'yı bir kez dolaşırken $G(t)$, 0'ın çevresini kaç kez dolaşır? Parçalı pürüzsüz bir eğri için cevap N2'nin dolanım sayısıdır (@def:winding-number), ama bunun için bir türev gerekir. Bizim $G$ fonksiyonumuz yalnızca süreklidir. Bu yüzden $\Gamma$ boyunca $G$'nin bir logaritmasını izliyoruz.

## Eğri boyunca bir logaritma

::: lemma lem:rhpr-logarithm (Sürekli bir logaritma) {lean="none: Mathlib has the lifting of paths to a covering, but no index of a curve"}
$f \colon \mathbb{R} \to \mathbb{C} \setminus \{0\}$ sürekli olsun. Bütün $s$'ler için $e^{\ell(s)} = f(s)$ olan sürekli bir $\ell \colon \mathbb{R} \to \mathbb{C}$ fonksiyonu vardır. $\ell_1$ böyle bir başka fonksiyonsa, sabit bir $k$ tam sayısıyla $\ell_1 - \ell = 2\pi i k$'dir.
:::

::: proof
Önce $s$ sınırlı bir $[-r, r]$ aralığında olsun. Orada $|f| \ge m > 0$'dır ve $f$ düzgün süreklidir. Demek ki $s_{j-1} \le s \le s_j$ için $|f(s) - f(s_{j-1})| < m$ olacak biçimde $-r = s_0 < s_1 < \dots < s_n = r$ noktaları vardır. Bu $s$'ler için $\frac{f(s)}{f(s_{j-1})}$ sayısı, merkezi 1 ve yarıçapı 1 olan disktedir; orada $\operatorname{Log}$ esas logaritması süreklidir. $e^{\ell(s_0)} = f(s_0)$ olacak biçimde $\ell(s_0)$'ı seçin ve adım adım şöyle tanımlayın:
$$ \ell(s) = \ell(s_{j-1}) + \operatorname{Log} \frac{f(s)}{f(s_{j-1})} \qquad (s_{j-1} \le s \le s_j) . $$ {#eq:rhpr-log-steps}
Bu fonksiyon $[-r, r]$ üzerinde süreklidir ve $e^\ell = f$'dir.

$\ell$ ve $\ell_1$ bir aralık üzerinde böyle iki fonksiyonsa $\frac{\ell_1 - \ell}{2\pi i}$ süreklidir ve değerleri tam sayıdır. Demek ki sabittir. Bu, ikinci iddiadır. $[-r, r]$ üzerindeki fonksiyona, bütün bu fonksiyonların $s = 0$'daki değeri aynı olacak biçimde bir sabit ekleriz. O zaman ikisinin de tanımlı olduğu yerde çakışırlar ve birlikte $\mathbb{R}$ üzerinde bir fonksiyon verirler.
:::

Şimdi $\gamma$, $\Gamma$'nın, periyodu $2\pi$ olan parametrizasyonu ve $f = G \circ \gamma$ olsun. O zaman $e^{\ell(s + 2\pi)} = e^{\ell(s)}$'dir, dolayısıyla $s \mapsto \ell(s + 2\pi)$, $f$'nin bir başka logaritmasıdır. Lemma gereğince, $s$'ye bağlı olmayan bir $\kappa$ tam sayısıyla $\ell(s + 2\pi) - \ell(s) = 2\pi i \kappa$'dır. Bu sayı $\ell$'nin seçimine de bağlı değildir, çünkü sabitler farkta birbirini götürür. $\ell$'nin $\log |f|$ gerçek kısmının periyodu $2\pi$'dir. Demek ki $2\pi\kappa$, $G$'nin argümanının $\Gamma$ boyunca değişimidir.

::: definition def:rhpr-index (Katsayının indeksi) {lean="none: Mathlib has no index of a continuous function on a closed curve"}
$G$, $\Gamma$ üzerinde sürekli ve sıfırı olmayan bir fonksiyon, $\ell$ de $G \circ \gamma$'nın sürekli bir logaritması olsun. Aşağıdaki tam sayıya, $G$ katsayı olmak üzere, **Riemann-Hilbert probleminin katsayısının indeksi** (index of the coefficient) denir:
$$ \kappa = \operatorname{wind} G = \frac{\ell(s + 2\pi) - \ell(s)}{2\pi i} . $$ {#eq:rhpr-index}
:::

Buradan @sec:rhpr-dominant kısmının sonuna kadar $\kappa$ harfi her zaman bu tam sayıdır. @sec:rhpr-arcs ve @sec:rhpr-hilbert kısımları onu benzer bir tam sayı için kullanır ve orada tanımlar. "İndeks" sözcüğünün bu kitapta başka anlamları da vardır ve @sec:rhpr-dominant kısmı bunların üçünü bir araya getirir. $\Gamma$'nın öteki yönünde $\kappa$'nın işareti değişirdi. Bizde $D$ her zaman soldadır. @fig:rhpr-winding üç örnek gösteriyor.

::: figure fig:rhpr-winding {fig=n24-rhpr-winding width=0.95}
Birim çember üzerinde üç katsayı için $G(\Gamma)$ eğrileri. Solda: $G(t) = \frac{2t - 1}{t + 3}$, 0'ın çevresini bir kez dolaşır, dolayısıyla $\kappa = 1$'dir. Ortada: $G(t) = 2 + t$, 0'ın çevresini dolaşmaz, dolayısıyla $\kappa = 0$'dır. Sağda: $G(t) = \frac{1}{t^2} + \frac{2}{5t}$, 0'ın çevresini öteki yönde iki kez dolaşır, dolayısıyla $\kappa = -2$'dir.
:::

## Onunla nasıl hesap yapılır?

::: proposition prop:rhpr-index (İndeksin özellikleri) {lean="none: rests on def:rhpr-index"}
$G$ ve $H$, $\Gamma$ üzerinde sürekli ve sıfırı olmayan fonksiyonlar olsun.

1. $\operatorname{wind}(GH) = \operatorname{wind} G + \operatorname{wind} H$'dir. Özel olarak $\operatorname{wind} \frac1G = -\operatorname{wind} G$'dir. Ayrıca $\operatorname{wind} \overline{G} = -\operatorname{wind} G$'dir.
2. Her $t \in \Gamma$ için $|H(t) - G(t)| < |G(t)|$ ise $\operatorname{wind} H = \operatorname{wind} G$'dir.
3. $G_x(t)$, $(x, t) \in [0, 1] \times \Gamma$'ya göre sürekliyse ve hiçbir yerde 0 değilse $\operatorname{wind} G_x$, $x$'e bağlı değildir.
4. $G \circ \gamma$ parçalı pürüzsüzse $\operatorname{wind} G$, $G \circ \gamma$ eğrisinin 0 çevresindeki dolanım sayısıdır. $F$, $D \cup \Gamma$'yı içeren açık bir küme üzerinde meromorf olsun ve $\Gamma$ üzerinde sıfırı ve kutbu olmasın. $\Gamma$ üzerinde $G = F$ ise $\operatorname{wind} G$, $F$'nin $D$'deki sıfırlarının sayısı eksi kutuplarının sayısıdır; her biri mertebesi kadar sayılır.
5. Ancak ve ancak $\Gamma$ üzerinde $G = e^h$ olan sürekli bir $h$ fonksiyonu varsa $\operatorname{wind} G = 0$'dır. Bu durumda $0 < \alpha \le 1$ ile $G \in C^\alpha(\Gamma)$ ise $h \in C^\alpha(\Gamma)$'dır.
:::

::: proof
*Madde 1.* $\ell_G$ ve $\ell_H$, $G \circ \gamma$ ve $H \circ \gamma$'nın logaritmalarıysa $\ell_G + \ell_H$, $(GH) \circ \gamma$'nın, $\overline{\ell_G}$ de $\overline{G} \circ \gamma$'nın bir logaritmasıdır. $2\pi i \kappa$'nın karmaşık eşleniği $-2\pi i \kappa$'dır.

*Madde 2.* $\frac HG$ fonksiyonunun değerleri, merkezi 1 ve yarıçapı 1 olan disktedir. Demek ki $\operatorname{Log} \frac{H}{G} \circ \gamma$, periyodu $2\pi$ olan sürekli bir logaritmadır. Bu yüzden $\operatorname{wind} \frac HG = 0$'dır ve madde 1 iddiayı verir.

*Madde 3.* $|G_x(t)|$ fonksiyonunun kompakt $[0, 1] \times \Gamma$ kümesi üzerinde bir $m > 0$ minimumu vardır ve $G_x(t)$ orada düzgün süreklidir. Demek ki $|x - y|$ yeterince küçükse $\Gamma$ üzerinde $|G_x - G_y| < m$'dir. Madde 2 gereğince indeks kısa aralıklar üzerinde, dolayısıyla $[0, 1]$ üzerinde sabittir.

*Madde 4.* $f = G \circ \gamma$ parçalı pürüzsüz olsun. $e^{\ell(0)} = f(0)$ ile $\ell(s) = \ell(0) + \int_0^s \frac{f'(u)}{f(u)} \, du$ fonksiyonu her pürüzsüz parça üzerinde $(f e^{-\ell})' = 0$'ı sağlar, dolayısıyla sürekli bir logaritmadır. Bu yüzden
$$ \kappa = \frac{1}{2\pi i} \int_0^{2\pi} \frac{f'(u)}{f(u)} \, du . $$ {#eq:rhpr-index-integral}
$\kappa$ gerçek olduğundan sağ tarafın gerçek kısmıdır. $f = x + iy$ için bu gerçek kısım $\frac{1}{2\pi} \int \frac{x y' - y x'}{x^2 + y^2} \, du$'dur; bu, @def:winding-number tanımındaki dolanım sayısıdır. $G = F|_\Gamma$ ise @eq:rhpr-index-integral eşitliğinin sağ tarafı $\frac{1}{2\pi i} \int_\Gamma \frac{F'(z)}{F(z)} \, dz$'dir. $\Gamma$ eğrisinin indisi $D$'nin her noktası çevresinde 1, dışarıdaki her nokta çevresinde 0'dır. Demek ki iddia, argüman ilkesidir (@thm:argp-argument-principle).

*Madde 5.* $\kappa = 0$ ise $\ell$'nin periyodu $2\pi$'dir, dolayısıyla $h(\gamma(s)) = \ell(s)$, $\Gamma$ üzerinde bir $h$ fonksiyonu tanımlar. Bu fonksiyon süreklidir, çünkü $\gamma$, $\mathbb{R} / 2\pi\mathbb{Z}$ çemberinden $\Gamma$'nın üzerine bir homeomorfizmadır. Sürekli bir $h$ ile $G = e^h$ ise $\ell = h \circ \gamma$'nın periyodu $2\pi$'dir ve $\kappa = 0$'dır.

$G = e^h$, $C^\alpha(\Gamma)$'da olsun ve $|G| \ge m > 0$ olsun. $|u| \le \frac12$ için $|e^u - 1| \ge |u| - \sum_{k \ge 2} \frac{|u|^k}{k!} \ge \frac12 |u|$'dur. $|t - \tau| \le \delta$ için $|h(t) - h(\tau)| \le \frac12$ olan bir $\delta > 0$ vardır. Böyle noktalar ve $u = h(t) - h(\tau)$ için
$$ |h(t) - h(\tau)| \le 2 \left| \frac{G(t)}{G(\tau)} - 1 \right| \le \frac{2}{m} \, |G(t) - G(\tau)| \le \frac{2 \lVert G \rVert_\alpha}{m} \, |t - \tau|^\alpha . $$
$|t - \tau| > \delta$ için $|h(t) - h(\tau)| \le 2 \max |h| \, \delta^{-\alpha} \, |t - \tau|^\alpha$'dır.
:::

Madde 4 gereğince $t - z_0$ fonksiyonunun indeksi $z_0 \in D$ ise 1, $z_0$ dışarıdaysa 0'dır. Rasyonel bir fonksiyon için sayarız: birim çember üzerinde $\frac{2t - 1}{t + 3}$'ün içeride $\frac12$ sıfırı ve dışarıda $-3$ kutbu vardır, dolayısıyla $\kappa = 1$'dir. $t^2 e^{t + 1/t}$ fonksiyonu, $h(t) = t + \frac1t$ ile, $t^2$ ve $e^h$'nin çarpımıdır. Demek ki madde 1 ve 5, $\kappa = 2$ verir.

Madde 2, indeksin kararlı olduğunu söyler. $G$'yi en küçük modülünden daha az değiştirirsek $\kappa$ aynı kalır. $G(\Gamma)$ eğrisi 0'ın yakınından geçiyorsa küçük bir değişiklik onu 0'ın öteki tarafına taşıyabilir. O zaman $\kappa$ sıçrar; eğrinin bir parçası 0'dan geçerse 1 kadar. Bir çözümün yitirildiğini ya da kazanıldığını göreceğiz.

::: algorithm alg:rhpr-index (Bir programla indeks)
Girdi: kapalı `g` eğrisi, yani $s$ parametresinin, $G \circ \gamma$ olan bir fonksiyonu ve adımların $n$ sayısı. Çıktı: indeks. Program argümanın değişimlerini toplar. Her adımda $G$'nin argümanı mutlak değerce $\pi$'den az değişmelidir ve $n$ yeterince büyükse bu sağlanır. Bu, `examples/N24/rhp` paketinin `Winding` fonksiyonudur.

```go file=examples/N24/rhp/rhp.go region=winding
sum, last := 0.0, g(0)
for j := 1; j <= n; j++ {
    next := g(2 * math.Pi * float64(j) / float64(n))
    sum += cmplx.Phase(next / last)
    last = next
}
return int(math.Round(sum / (2 * math.Pi)))
```
:::

Toplam, her $n$ için, yuvarlama farkıyla $2\pi$'nin bir tam sayı katıdır. Demek ki çıktı her zaman bir tam sayıdır, ama yanlış tam sayı olabilir.

::: pitfall pit:rhpr-steps (Çok az adım)
Birim çember üzerinde $G = t^5$ için program 4 adımla 1, 6 adımla $-1$, 8 adımla $-3$ verir ve bütün $n \ge 11$ için doğru değer olan 5'i verir. $n = 8$ için argüman her adımda $\frac{5\pi}{4}$ kadar büyür ve program bunu $-\frac{3\pi}{4}$ sanır. Hiçbir çıktı hatayı göstermez. Yalnızca örnek noktalarda yapılan bir test ispat değildir: $n = 5$ için bütün oranlar 1'dir ve program 0 verir. Türev için bir sınır yeterlidir. $|G| \ge m > 0$ ve $\big| \frac{d}{ds} G(\gamma(s)) \big| \le L$ ise $n > \frac{2\pi L}{m}$ alın. O zaman her adımda $G$, $m$'den az, argüman $\frac\pi2$'den az değişir. Çıktı aynı kalana kadar $n$'yi iki katına çıkarmak yararlıdır, ama ispat değildir.
:::

::: check chk:rhpr-index
1. $\frac{1}{t^2 - 4}$'ün birim çember üzerindeki ve $|t| = 3$ çemberi üzerindeki indeksini bulun.
2. $G$, $\Gamma$ üzerinde sürekli olsun ve her $t$ için $\operatorname{Re} G(t) > 0$ olsun. $\operatorname{wind} G = 0$ olduğunu gösterin.
3. Birim çember üzerinde neden $e^{h(t)} = t$ olan sürekli bir $h$ fonksiyonu yoktur?
:::

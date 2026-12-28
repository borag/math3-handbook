---
title: Kapalı ve tam formlar
source: content/G4-manifolds/08-forms-on-manifolds/06-dfm-closed-exact.md
source_hash: "bbf1b61f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde orijinin çevresinde bir kez dolaşın ve açıyı izleyin. Başlangıç noktanıza dönersiniz ama açı $2\pi$ kadar artmıştır. Orijini çevrelemeyen bir döngüde dolaşırsanız açı ilk değerine geri döner. @fig:dfm-angle iki döngüyü de gösteriyor. $d\theta$ açı formu için $d(d\theta) = 0$ olur, ama bu form delinmiş düzlemde bir fonksiyonun diferansiyeli değildir. “Kapalı” ile “tam” arasındaki bu fark manifoldun deliklerini ölçer.

::: figure fig:dfm-angle {fig=g4-dfm-angle width=1.0}
$\mathbb{R}^2 \setminus \{0\}$ üzerinde açı formu. (a) $\theta$ açısının $\pi/6$ katlarındaki seviye ışınları ve iki kapalı döngü. $A$ döngüsü, orijini çevreleyen $(0.2 + 1.3 \cos s, -0.1 + 0.9 \sin s)$ elipsidir. $B$ döngüsü, $(1.6, 1.2)$ noktası çevresindeki $0.5$ yarıçaplı çemberdir ve orijini çevrelemez. (b) Her döngü boyunca sürekli ölçülen açı, $s \in [0, 2\pi]$ için bir fonksiyon olarak. $A$ boyunca açı $2\pi$ artar, bu da $d\theta$'nın $A$ üzerindeki integralidir. $B$ boyunca açı bir artıp bir azalır ve başlangıç değerine döner, bu yüzden $B$ üzerindeki integral $0$'dır.
:::

## Kapalı ve tam

İki sözcük N2'deki sözcüklerdir (@def:closed-form, @def:exact-form), şimdi bir manifold üzerinde.

::: definition def:dfm-closed (Kapalı form) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
$\omega \in \Omega^k(M)$ formu için $d\omega = 0$ ise $\omega$ formuna kapalı denir.
:::

::: definition def:dfm-exact (Tam form) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
$k \ge 1$ olmak üzere $\omega \in \Omega^k(M)$ formu için bir $\eta \in \Omega^{k-1}(M)$ ile $\omega = d\eta$ ise $\omega$ formuna tam denir.
:::

Her tam form kapalıdır, çünkü @thm:dfm-dd-zero gereğince $d(d\eta) = 0$ olur. İki özellik de geri çekmede korunur: $d\omega = 0$ ise $d(F^*\omega) = F^*(d\omega) = 0$ olur, $\omega = d\eta$ ise @thm:dfm-pullback-d gereğince $F^*\omega = d(F^*\eta)$ olur. $k = \dim M$ olan her $k$-form kapalıdır, çünkü daha yüksek dereceden sıfırdan farklı form yoktur. Bu yüzden $S^2$'nin alan formu $\omega$ ve $T^2$'nin $d\theta \wedge d\varphi$ formu kapalıdır. Kapalı bir $0$-form, $df = 0$ olan bir fonksiyondur ve $M$'nin her bileşeninde sabittir.

$k$ dereceli kapalı formlar bir vektör uzayı oluşturur ve tam formlar bir alt uzay oluşturur. Bu kısmın sorusu, bu iki uzayın ne zaman eşit olduğudur.

## Açı formu

$\mathbb{R}^2 \setminus \{0\}$ üzerinde $d\theta = (-y \, dx + x \, dy)/(x^2 + y^2)$ açı formu kapalıdır ve tam değildir (@prop:tlie-angle-form). Onun $S^1$ çemberine geri çekmesi, çemberin $d\theta$ $1$-formudur. $S^1$ üzerinde her $1$-form kapalıdır ve kapalı formların listesi verilebilir.

::: proposition prop:dfm-angle-form (Çemberin kapalı formları) {lean="none: this library has not stated it yet"}
$\eta$, $S^1$ üzerinde bir $1$-form olsun ve $c = \frac{1}{2\pi} \int_{S^1} \eta$ olsun. Burada integral, @def:tlie-line-integral tanımındaki eğrisel integraldir ve $\theta$'nın arttığı yönde bir tur alınır. O zaman $S^1$ üzerinde, bir sabit farkıyla tek olan ve şu eşitliği sağlayan pürüzsüz bir $f$ fonksiyonu vardır:
$$ \eta = c \, d\theta + df . $$ {#eq:dfm-circle-forms}
Yani $\eta$ ancak ve ancak integrali $0$ ise tamdır ve $d\theta$ tam değildir.
:::

::: proof
$d\theta$ hiçbir yerde sıfır olmadığı için, $S^1$ üzerinde pürüzsüz bir $g$ fonksiyonuyla $\eta = g \, d\theta$ olur. $\gamma(t) = (\cos t, \sin t)$ yazalım. O zaman $\int_{S^1} \eta = \int_0^{2\pi} g(\gamma(t)) \, dt$ ve $\int_0^{2\pi} \big( g(\gamma(t)) - c \big) \, dt = 0$ olur. $f(\gamma(t)) = \int_0^t \big( g(\gamma(s)) - c \big) \, ds$ alalım. İntegrand $2\pi$ periyotludur ve bir periyot üzerindeki integral $0$'dır. Bu yüzden sağ taraf $2\pi$ periyotludur ve $f$, $S^1$ üzerinde iyi tanımlı bir fonksiyondur. $f \circ \gamma$ pürüzsüz olduğu ve $\gamma$'nın $S^1$'in her noktası yakınında pürüzsüz bir yerel tersi (bir açı haritası) bulunduğu için $f$ pürüzsüzdür. O zaman $df = (g - c) \, d\theta$ olur ve bu @eq:dfm-circle-forms eşitliğini verir. $df_1 = df_2$ ise $S^1$ bağlantılı olduğundan $f_1 - f_2$ sabittir. @def:tlie-line-integral gereğince $df$'nin kapalı döngü üzerindeki integrali $0$'dır, bu yüzden $\eta$ ancak ve ancak $c = 0$ ise tamdır. $d\theta$ için $c = 1$ olur.
:::

Böylece $S^1$'in kapalı $1$-formları, tam olanlar modülünde, $d\theta$'nın sınıfının gerdiği bir doğru oluşturur. $c$ sayısı, @fig:dfm-angle içindeki (b) panelinin bir döngü boyunca okuduğu sayıdır. $T^2 = S^1 \times S^1$ simidinde aynı argüman her çarpan üzerinde uygulanırsa, $d\theta$ ve $d\varphi$'nin kapalı olduğu ve $(a, b) \ne (0, 0)$ olan hiçbir $a \, d\theta + b \, d\varphi$ bileşiminin tam olmadığı görülür. Simidin iki çemberi üzerindeki integraller $2\pi a$ ve $2\pi b$ verir. Bölüm 10, bu sayımları $S^1$ ve $T^2$'nin de Rham kohomolojisine dönüştürür.

## Kürenin alan formu

$S^2$'nin alan formu $\omega$ kapalıdır. Bu form, $\mathbb{R}^3 \setminus \{0\}$ üzerinde, bir nokta yükün $p/\lvert p \rvert^3$ alanının akı formu olan kapalı bir formun geri çekmesidir.

::: proposition prop:dfm-area-form-closed (Alan formu kapalıdır) {lean="none: this library has not stated it yet"}
$r = \lvert p \rvert$ olsun ve $\mathbb{R}^3 \setminus \{0\}$ üzerinde $\sigma = \Phi / r^3$ olsun. Burada $\Phi$, @eq:dfm-area-form-r3 içindeki gibidir.

1. $\sigma$ kapalıdır.
2. $\sigma$'nın $S^2$'ye geri çekmesi, kapalı olan $\omega$ alan formudur.
3. $h \colon S^3 \to S^2$ Hopf dönüşümü ile $h^*\omega$ geri çekmesi $S^3$ üzerinde tamdır:
$$ h^*\omega = d\alpha , \qquad \alpha = -2 \, (x_1 \, dy_1 - y_1 \, dx_1 + x_2 \, dy_2 - y_2 \, dx_2) . $$ {#eq:dfm-hopf-exact}
:::

::: proof
Madde 1 için $d(r^{-3}) = -3 r^{-5} (x \, dx + y \, dy + z \, dz)$ olur ve $(x \, dx + y \, dy + z \, dz) \wedge \Phi = r^2 \, dx \wedge dy \wedge dz$ olur. @eq:dfm-d-phi eşitliğindeki $d\Phi = 3 \, dx \wedge dy \wedge dz$ ile çarpım kuralı şunu verir:
$$ d\sigma = -3 r^{-3} \, dx \wedge dy \wedge dz + 3 r^{-3} \, dx \wedge dy \wedge dz = 0 . $$
Madde 2 için $S^2$ üzerinde $r = 1$ olduğundan $\sigma$'nın geri çekmesi $\Phi$'nin geri çekmesidir ve bu, @sec:dfm-forms gereğince $\omega$'dır. Hem kapalı bir formun geri çekmesi hem de bir üst form olduğu için kapalıdır. Madde 3 için $d(x_j \, dy_j - y_j \, dx_j) = 2 \, dx_j \wedge dy_j$ olur, bu yüzden $\mathbb{R}^4$ üzerinde $d\alpha = -4 (dx_1 \wedge dy_1 + dx_2 \wedge dy_2)$ olur. Bunun $S^3$'e geri çekmesi, @eq:dfm-hopf-pullback gereğince $h^*\omega$'dır.
:::

$\omega$, $S^2$ üzerinde tam mıdır? $\omega = d\eta$ olsaydı, Bölüm 9'daki Stokes teoremi $\int_{S^2} \omega = 0$ verirdi. Ama $S^2$'nin alanı $4\pi$'dir. Demek ki $\omega$ kapalıdır ve tam değildir. Delinmiş düzlemin $1$ boyutlu bir deliği olduğu gibi, kürenin de $2$ boyutlu bir deliği vardır. Aynı argüman $\sigma$'nın $\mathbb{R}^3 \setminus \{0\}$ üzerinde tam olmadığını gösterir. Madde 3, Hopf dönüşümünün deliği yok ettiğini gösterir: $S^2$ üzerinde tam olmayan kapalı $\omega$ formu, $S^3$ üzerinde tam bir forma geri çekilir. Bölüm 10, $S^3$ üzerindeki her kapalı $2$-formun tam olduğunu ispatlar.

## Poincaré lemması {#sec:dfm-closed-exact-link-n2 link=N2}

$\mathbb{R}^n$'nin yıldız biçimli bir açık kümesinde, $k \ge 1$ olan her kapalı $k$-form tamdır (@thm:poincare-lemma-forms). N2 bunu, merkezden çıkan ışınlar boyunca integral alan bir $K$ koni operatörüyle ifade eder ve $k = 1$ durumunu ispatlar. Bölüm 10 onu her $k$ için ispatlar (@thm:drc-poincare-lemma). Bir manifoldun her noktasının bir yuvarın üzerine giden bir haritası olduğundan $M$ üzerindeki kapalı bir form her noktanın yakınında tamdır. $M$'nin tamamında tamlığın önündeki engel globaldir, açı formu ile alan formu bunu gösterir. Bu örneklerde yerel ilkelleri birleştirmek başarısız olur, çünkü ilkeller kesişimlerde tam olması gerekmeyen kapalı formlarla birbirinden ayrılır. N2'deki formlar için [[closed-form|kapalı formlar]] ve [[exact-form|tam formlar]] kavramlarına bakın.

::: check chk:dfm-closed-exact
1. $\eta = x \, dy - y \, dx$ formu $\mathbb{R}^2$ üzerinde kapalı mıdır? Onun $S^1$'e geri çekmesi tam mıdır?
2. $\iota^*\big( (1 + x) \, d\theta \big) = d\theta + df$ olacak şekilde $S^1$ üzerinde bir $f$ fonksiyonu bulun.
3. $x \, dy \wedge dz$ formu $\mathbb{R}^3$ üzerinde tam mıdır? Öyleyse bir ilkel bulun.
:::

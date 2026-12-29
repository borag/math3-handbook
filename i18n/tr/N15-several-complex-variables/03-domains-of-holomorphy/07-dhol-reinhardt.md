---
title: "Yeniden Reinhardt bölgeleri"
source: content/N15-several-complex-variables/03-domains-of-holomorphy/07-dhol-reinhardt.md
source_hash: "07686844"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, bazı $\Omega$ Reinhardt bölgeleri üzerindeki fonksiyonları daha büyük bir $\hat\Omega$ bölgesine genişletir. $\hat\Omega$ son mudur? Ve her tam, logaritmik dışbükey Reinhardt bölgesi bir kuvvet serisinin yakınsaklık bölgesi midir? İki soruyu da örtüler cevaplar. Reinhardt bölgeleri için bir örtüyü sınırlamaya tek terimliler yeter.

::: theorem thm:dhol-reinhardt (Tam Reinhardt bölgeleri) {lean="none: not in Mathlib"}
Bir $\Omega \subseteq \mathbb{C}^n$ tam Reinhardt bölgesi için şu ifadeler denktir.

1. $\Omega$ bir holomorfluk bölgesidir.
2. $\Omega$ logaritmik dışbükeydir.
3. $\Omega$, bir $\sum_\nu c_\nu z^\nu$ kuvvet serisinin yakınsaklık bölgesidir.
:::

::: proof
**(1), (2)'yi gerektirir.** $\Omega$ bölgesi tamdır, dolayısıyla 0'ı içerir. @thm:hart-reinhardt gereğince her $f \in \mathcal{O}(\Omega)$, @eq:hart-hull içindeki logaritmik dışbükey $\hat\Omega$ bölgesine genişler. $\hat\Omega \ne \Omega$ ise $V = \hat\Omega$ ve $W = \Omega$, $\Omega$'nın bir holomorfluk bölgesi olmadığını gösterir. Demek ki $\Omega = \hat\Omega$'dır.

**(2), (1)'i gerektirir.** $\Omega$'nın holomorf dışbükey olduğunu gösteririz. $K \subset \Omega$ kompakt ve boş olmayan bir küme olsun.

*$K$'yi içeren kompakt bir küme.* @lem:hart-tori gereğince her $z \in K$ için, her $j$ için $\rho_j > \lvert z_j \rvert$ olan bir $\rho \in \lvert \Omega \rvert^*$ vardır. Demek ki bu türden $P(0, \rho)$ polidiskleri $K$'yi örter. Bunlardan, yarıçapları $\rho^1, \ldots, \rho^N$ olan sonlu sayıda polidisk yeter. $s^i = (\log \rho^i_1, \ldots, \log \rho^i_n)$ olsun ve $S$, $s^1, \ldots, s^N$'nin dışbükey örtüsü olsun. $S$ kompakttır ve (2) gereğince $\log \lvert \Omega \rvert$'nın içindedir. Şunu koyun:
$$ L = \{ z \in \mathbb{C}^n : \text{öyle bir } s \in S \text{ vardır ki } \lvert z_j \rvert \le e^{s_j} \text{ şunların hepsi için: } j \} . $$ {#eq:dhol-log-compact}
Bu, $S \times \overline{\Delta}^n$ kompakt kümesinin $(s, \omega) \mapsto (e^{s_j} \omega_j)_j$ sürekli dönüşümü altındaki görüntüsüdür, dolayısıyla $L$ kompakttır. $K \subseteq L$'dir ve $\Omega$ tam olduğundan $L \subseteq \Omega$'dır.

*Dışarıdaki her nokta için bir tek terimli.* $a \in \Omega \setminus L$ olsun. $\lvert a^\nu \rvert > \max_K \lvert z^\nu \rvert$ olan bir $\nu$ çoklu indisi arıyoruz. $J$, $a_j \ne 0$ olan bütün $j$'lerin kümesi olsun. $J$ boş değildir, çünkü $0 \in L$'dir. $\mathbb{R}^J$'de $x = (\log \lvert a_j \rvert)_{j \in J}$ olsun ve şunu tanımlayın:
$$ A = \{ (s_j - t_j)_{j \in J} : s \in S , \ t_j \ge 0 \text{ şunlar için: } j \in J \} . $$
$A$ kümesi dışbükeydir ve kompakt bir küme ile kapalı bir kümenin toplamı olarak kapalıdır. $x$'i içermez: aksi hâlde $j \in J$ için $\lvert a_j \rvert \le e^{s_j}$ olurdu ve öteki $j$'ler için bu, $a_j = 0$ olduğundan doğrudur, dolayısıyla $a \in L$ olurdu. @cor:hahn-closed-convex gereğince $\sup_{y \in A} \lambda \cdot y < \lambda \cdot x$ olan bir $\lambda \in \mathbb{R}^J$ vardır. Bir $\lambda_j$ negatif olsaydı supremum $\infty$ olurdu. Demek ki her $j \in J$ için $\lambda_j \ge 0$'dır. Özel olarak şu geçerlidir:
$$ \sum_{j \in J} \lambda_j s^i_j < \sum_{j \in J} \lambda_j \log \lvert a_j \rvert , \qquad i = 1, \ldots, N . $$ {#eq:dhol-separate}
Bunlar sonlu sayıda kesin eşitsizliktir, dolayısıyla $\lambda$'yı biraz değiştirip $\lambda_j \ge 0$ rasyonel sayılarına geçersek doğru kalırlar. Ortak bir payda ile çarpın. O zaman $\lambda_j = \nu_j$'ler $\nu_j \ge 0$ olan tam sayılardır. $j \notin J$ için $\nu_j = 0$ koyun. @eq:dhol-separate gereğince her $i$ için $(\rho^i)^\nu < \lvert a^\nu \rvert$'dür. Her $z \in K$, $P(0, \rho^i)$ polidisklerinden birinin içindedir, dolayısıyla o $i$ için $\lvert z^\nu \rvert \le (\rho^i)^\nu$'dür. Buradan $\max_K \lvert z^\nu \rvert < \lvert a^\nu \rvert$ ve $a \notin \hat K_\Omega$ çıkar.

Demek ki $\hat K_\Omega \subseteq L$'dir ve $\hat K_\Omega$, @prop:dhol-hull gereğince kompakttır. @thm:dhol-cartan-thullen gereğince $\Omega$ bir holomorfluk bölgesidir.

**(1), (3)'ü gerektirir.** @thm:dhol-cartan-thullen gereğince $\Omega$, bir $f \in \mathcal{O}(\Omega)$'nın varlık bölgesidir. @thm:hart-laurent gereğince $f$'nin Laurent serisi, $0 \in \Omega$ olduğundan, bir kuvvet serisidir ve $\Omega$ üzerinde $f$'ye yakınsar. $G$ onun yakınsaklık bölgesi olsun. $G$, $\Omega$'yı içerir. @prop:hart-log-convex gereğince $G$ bağlantılıdır ve $g$ toplamı $G$ üzerinde holomorftur. $G \ne \Omega$ ise $V = G$, $W = \Omega$ ve $g$, $\Omega$'nın $f$'nin varlık bölgesi olmadığını gösterir. Demek ki $G = \Omega$'dır.

**(3), (2)'yi gerektirir.** Bu, @prop:hart-log-convex önermesidir.
:::

Artık ilk sorunun bir cevabı vardır. $\Omega$, her $z_j = 0$ düzlemiyle kesişen bir Reinhardt bölgesi olsun. @thm:hart-reinhardt teoremindeki $\hat\Omega$ bölgesi tam ve logaritmik dışbükeydir. Teorem gereğince bir holomorfluk bölgesidir ve bir $F \in \mathcal{O}(\hat\Omega)$ onun sınırının tamamında durur. Demek ki $F$'nin $\Omega$'ya kısıtlaması $\hat\Omega$'ya genişler ve daha ileri gitmez.

İspat aynı zamanda bir yöntemdir. Bir noktanın bir örtünün dışında olduğunu görmek için bir tek terimli arayın.

```go file=examples/N15/hulls/hulls.go region=separate
// Separate looks for a monomial z^j w^k with 1 <= j+k <= deg that is
// larger at the point a than on each of the tori in K.
func Separate(K []Radii, a Radii, deg int) (j, k int, ok bool) {
    for d := 1; d <= deg; d++ {
        for k := 0; k <= d; k++ {
            top := 0.0
            for _, r := range K {
                top = math.Max(top, monomial(r, d-k, k))
            }
            if monomial(a, d-k, k) > top {
                return d - k, k, true
            }
        }
    }
    return 0, 0, false
}
```

$\Omega$, @ex:hart-bidiscs içindeki, $\lvert z \rvert, \lvert w \rvert, \lvert zw \rvert < 2$ ile verilen örtü olsun. $K$, yarıçapları $(1, 1.9)$ ve $(1.9, 1)$ olan iki simidin birleşimi olsun. $(1.5, 1.5)$ noktası için program $zw$'yi bulur, çünkü $2.25 > 1.9$'dur. $(1.3, 1.4)$ noktası iki simide karşılık gelen $L$ kümesindedir. Demek ki hiçbir tek terimli onu ayırmaz ve program hiçbirini bulmaz.

## Dört resim

@fig:dhol-reinhardt içinde üç küme dışbükeydir, biri değildir.

::: figure fig:dhol-reinhardt {fig=n15-dhol-reinhardt width=0.95 panels=4}
$s = \log \lvert z \rvert$ ve $t = \log \lvert w \rvert$ ile, dört tam Reinhardt bölgesinin $\log \lvert \Omega \rvert$ kümeleri. Soldan sağa: yuvar, $\lvert z \rvert^2 + \lvert w \rvert^4 < 1$ elipsoidi, yarıçapı 2 olan bidiskin $\lvert zw \rvert < 2$ parçası ve $\lvert z \rvert < 1$ ya da $\lvert w \rvert < 1$ bölgesi.
:::

::: example ex:dhol-ellipsoid (Elipsoitler)
$p_1, \ldots, p_n > 0$ ve $E = \{ z : \sum_j \lvert z_j \rvert^{p_j} < 1 \}$ olsun. Bu bir tam Reinhardt bölgesidir ve $\log \lvert E \rvert$, $\sum_j e^{p_j s_j} < 1$ olan bütün $s \in \mathbb{R}^n$'lerin kümesidir. Eşitsizliğin sol tarafındaki fonksiyon dışbükeydir, dolayısıyla küme dışbükeydir. Demek ki $E$ bütün üsler için bir holomorfluk bölgesidir. $p_1 = 2$ ve $p_2 = 4$ için @fig:dhol-reinhardt içindeki elipsoittir. $p_1 = p_2 = \frac12$ için bölge dışbükey değildir: $(0.9, 0)$ ve $(0, 0.9)$ noktaları ona aittir, ama orta noktaları ait değildir, çünkü $2 \sqrt{0.45} \approx 1.34$'tür.
:::

::: example ex:dhol-corner (Fonksiyonu olmayan bir bölge)
$\Omega = \{ (z, w) : \lvert z \rvert < 1 \text{ veya } \lvert w \rvert < 1 \}$ olsun. $\log \lvert \Omega \rvert$ kümesi $s < 0$ ve $t < 0$ yarı düzlemlerinin birleşimidir. Dışbükey örtüsü $\mathbb{R}^2$'dir: $(s, t)$ noktası $(2s + c, -c)$ ile $(-c, 2t + c)$'nin orta noktasıdır ve $c > 0$ için iki nokta da birleşime aittir. Demek ki $\hat\Omega = \mathbb{C}^2$'dir. $\Omega$ üzerindeki her holomorf fonksiyon bir tam fonksiyonun kısıtlamasıdır ve kuvvet serisi $\mathbb{C}^2$ üzerinde yakınsar.
:::

::: example ex:dhol-series (Üçüncü bölge için bir kuvvet serisi)
@ex:hart-bidiscs içindeki iki bidiskin örtüsü $G = \{ \lvert z \rvert < 2, \lvert w \rvert < 2, \lvert zw \rvert < 2 \}$'dir.
$$ \sum_{k \ge 0} \Bigl( \frac z2 \Bigr)^k + \sum_{k \ge 0} \Bigl( \frac w2 \Bigr)^k + \sum_{k \ge 0} \Bigl( \frac{zw}{2} \Bigr)^k $$ {#eq:dhol-three}
kuvvet serisi tam olarak $G$ üzerinde yakınsar: mutlak değerlerin toplamı, oranları $\frac{\lvert z \rvert}2$, $\frac{\lvert w \rvert}2$ ve $\frac{\lvert zw \rvert}2$ olan üç geometrik seriden oluşur. $\frac{2}{2 - z} + \frac{2}{2 - w} + \frac{2}{2 - zw}$ toplamı rasyoneldir. $G$'nin sınır noktalarının çoğunda sınırın ötesine genişler. Demek ki $G$ bu serinin yakınsaklık bölgesidir, ama toplamının varlık bölgesi değildir. Teorem gereğince başka bir seri iki özelliği de taşır.
:::

Teorem tam bir bölgeye ihtiyaç duyar. $\Delta^2 \setminus \{0\}$ kümesinin logaritmalar düzlemindeki görüntüsü $\Delta^2$'ninkiyle aynıdır ve bu görüntü dışbükeydir. Ama @ex:dhol-center gereğince $\Delta^2 \setminus \{0\}$ bir holomorfluk bölgesi değildir.

::: check chk:dhol-reinhardt
1. $\{ (z, w) : \lvert z \rvert^2 \lvert w \rvert < 1 \}$ logaritmik dışbükey midir? Yakınsaklık bölgesi bu küme olan bir kuvvet serisi verin.
2. (2)'nin (1)'i gerektirdiğinin ispatında $\lambda$'yı neden baştan rasyonel seçemeyiz?
3. $\Omega = \Delta^2 \setminus \{0\}$ için ispattaki hangi ifade yanlıştır?
:::

---
title: Gömmeler
source: content/G4-manifolds/03-submersions-immersions/03-sie-embeddings.md
source_hash: "44d1b5a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir birebir daldırma, $M$'nin bir kopyasını $N$ içine köşesiz ve kendini kesmeden yerleştirir. Yine de bu kopya iyi bir kopya olmayabilir. Görüntü kendine yeniden çok yaklaşabilir ve bu durumda görüntünün $N$'nin bir alt kümesi olarak topolojisi $M$'nin topolojisi olmaz. Bu kısım iyi durumu adlandırır ve kötü duruma iki örnek verir.

## Pürüzsüz gömmeler

::: definition def:sie-smooth-embedding (Pürüzsüz gömme)
Hem bir daldırma hem de bir [[top-embedding|topolojik gömme]], yani $M$'den $N$'nin $F(M)$ alt uzayı üzerine bir homeomorfizma (@def:tmap-embedding) olan pürüzsüz bir $F \colon M \to N$ dönüşümüne **pürüzsüz gömme** (smooth embedding) denir.
:::

::: lean def:sie-smooth-embedding
:::

İki koşul birbirinden bağımsızdır. @sec:sie-rank kısmındaki $t \mapsto (t^2, t^3)$ sivri noktalı eğrisi, $\mathbb{R}$'nin $\mathbb{R}^2$ içine topolojik bir gömmesidir, çünkü görüntüsü üzerindeki tersi olan $(x, y) \mapsto y^{1/3}$ süreklidir. Ama $0$ noktasında daldırma değildir. Aşağıdaki iki örnek, topolojik gömme olmayan birebir daldırmalardır.

@ex:sie-figure-eight içindeki sekiz şekli $\beta(t) = (\sin 2t, \sin t)$, $(-\pi, \pi)$ aralığında birebir bir daldırmadır. $E$ görüntüsü eğrinin tamamıdır ve kesişme noktası orijin, yani $\beta(0) = (0, 0)$ noktasıdır. $t \to \pm\pi$ iken $\beta(t)$ noktası öbür kol boyunca orijine geri döner.

::: proposition prop:sie-figure-eight (Sekiz şekli bir gömme değildir) {lean="none: this library has not stated it yet"}
$\beta(t) = (\sin 2t, \sin t)$ ile verilen $\beta \colon (-\pi, \pi) \to \mathbb{R}^2$ birebir daldırması pürüzsüz bir gömme değildir.
:::

::: proof
$\beta(\pm\pi) = (0, 0) = \beta(0)$ olduğundan $E = \beta\big( (-\pi, \pi) \big)$ görüntüsü, kompakt $[-\pi, \pi]$ aralığının $\beta\big( [-\pi, \pi] \big)$ görüntüsüdür. Yani $E$ kompakttır. $(-\pi, \pi)$ aralığı kompakt değildir. Bu yüzden $\beta$, $E$ üzerine bir homeomorfizma değildir.

İkinci bir ispat neyin nerede bozulduğunu gösterir; @fig:sie-figure-eight içindeki resim de bunu çizer. $I = (-0.2, 0.2)$ kümesi $(-\pi, \pi)$ içinde açıktır. $\beta$, $E$ üzerine bir homeomorfizma olsaydı $\beta(I)$ kümesi $E$ içinde açık olurdu. O zaman orijin çevresinde, $D \cap E \subseteq \beta(I)$ olacak şekilde bir $D$ diski bulunurdu. Ama $t \to \pi$ iken $\beta(t) \to (0, 0)$ olduğundan $D$, $t$ değeri $\pi$'ye yakın olan $\beta(t)$ noktalarını içerir. $\beta$ birebir olduğundan bu noktalar $\beta(I)$ içinde değildir.
:::

::: figure fig:sie-figure-eight {fig=g4-sie-figure-eight width=1.0}
Sekiz şekli bir gömme değildir. (a) $\beta(t) = (\sin 2t, \sin t)$ eğrisinin $E$ görüntüsü ve orijin çevresinde bir disk. Disk, $E$ ile $\beta(0)$'dan geçen kısa bir yayda ve ayrıca aralığın uçlarından gelen iki yayda kesişir. (b) Diskin $(-\pi, \pi)$ içindeki ters görüntüsü: biri ortada, ikisi uçlarda olmak üzere üç aralık.
:::

Resimde, orijin çevresindeki her disk $(-\pi, \pi)$ aralığının, ikisi uçlarda olan üç parçasına geri çekilir. Bu yüzden $E$'nin orijin yakınındaki topolojisi aralığın topolojisi değildir.

## Simit üzerindeki yoğun doğru

$T^2 = S^1 \times S^1 \subseteq \mathbb{C}^2$ simidi $2$ boyutlu bir manifolddur. @fig:sie-dense-line içindeki resimde görüldüğü gibi, eğimi irrasyonel olan bir doğru simidin çevresine sarılır ve hiç kapanmaz.

::: proposition prop:sie-dense-line (Yoğun doğru) {lean="none: this library has not stated it yet"}
$\alpha$ irrasyonel bir sayı olsun ve $\gamma \colon \mathbb{R} \to T^2$, $\gamma(t) = \big( e^{2\pi i t}, e^{2\pi i \alpha t} \big)$ olsun. O zaman $\gamma$ birebir bir daldırmadır, görüntüsü $T^2$ içinde yoğundur ve $\gamma$ pürüzsüz bir gömme değildir.
:::

::: proof
*Daldırma.* $\gamma'(t) = \big( 2\pi i e^{2\pi i t}, 2\pi i\alpha e^{2\pi i \alpha t} \big)$ hızı sıfır değildir.

*Birebir.* $\gamma(s) = \gamma(t)$ ise $s - t$ ve $\alpha(s - t)$ tam sayıdır. $s \neq t$ ise $\alpha = \alpha(s - t)/(s - t)$ rasyonel olur ki bu yanlıştır. Demek ki $s = t$.

*Yoğun.* Bir $k$ tam sayısı için $\{k\alpha\}$, $k\alpha$'nın kesirli kısmı olsun. $k \in \mathbb{Z}$ için $\{k\alpha\}$ sayıları aynı argümanla birbirinden farklıdır. $N \ge 1$ sabitleyin. $0 \le k \le N$ için $N + 1$ tane $\{k\alpha\}$ sayısından ikisi, güvercin yuvası ilkesine göre aynı $[j/N, (j+1)/N)$ aralığındadır. Bunların farkı, $0 < |q| \le N$ olan ve $\{q\alpha\}$ değeri $(0, 1/N)$ ya da $(1 - 1/N, 1)$ içinde olan bir $q$ tam sayısı verir. Böylece $q\alpha$'nın $1$ modülündeki katlarının adımları $1/N$'den kısadır ve bu katlar, uzunluğu $1/N$ olan her aralığa düşer. Şimdi $T^2$'nin bir $(e^{2\pi i a}, e^{2\pi i b})$ noktasını alın. $k \in \mathbb{Z}$ için $\gamma(a + k)$ noktaları $(e^{2\pi i a}, e^{2\pi i (\alpha a + \alpha k)})$ noktalarıdır ve ikinci açılar olan $\alpha a + \alpha k$ sayıları $1$ modülünde $b$'ye $1/N$'den daha az uzaklığa gelir. $N$ keyfî olduğundan bu nokta, $\gamma(\mathbb{R})$ noktalarının bir limitidir.

*Gömme değil.* $I = (-1/2, 1/2)$ olsun. O zaman $\gamma(I)$, $\gamma(\mathbb{R})$ görüntüsü içinde açık değildir. $T^2$ içinde $\gamma(0)$'ın her komşuluğu, $|t| \ge 1/2$ olan $\gamma(t)$ noktaları içerir. Yoğunluk argümanını $a = 0$, $b = 0$ ile uygularsak, $\alpha k$ bir tam sayıya istediğimiz kadar yakın olan $k \ne 0$ tam sayıları vardır ve o zaman $\gamma(k)$, $\gamma(0)$'a yakındır.
:::

::: figure fig:sie-dense-line {fig=g4-sie-dense-line width=1.0}
Simit üzerinde eğimi $\alpha = \sqrt{2}$ olan $\gamma(t)$ doğrusu. Açıların $2\pi$'ye bölündüğü $[0, 1)^2$ karesinde, $0 \le t \le 3$, $10$ ve $40$ için çizilmiştir. $t$ büyüdükçe doğru parçaları birbirine yaklaşır ve görüntü karenin her küçük hücresine rastlar.
:::

$\gamma$'nın görüntüsünün noktaları $T^2$'nin yoğun bir alt kümesinin noktalarıdır ama görüntü bir manifold olarak bir doğrudur. $T^2$'nin topolojisi bunu göremez, çünkü $T^2$'nin her açık kümesi görüntüyle sonsuz sayıda kısa yayda kesişir.

## Has birebir daldırmalar

Kompaktlık ya da daha genel olarak has olma, iki örneği de dışarıda bırakır. Her kompakt kümenin ters görüntüsü kompakt olan sürekli dönüşüme [[proper-map|has]] dönüşüm dendiğini hatırlayın (@def:tcpt-proper).

::: theorem thm:sie-proper-embedding (Has birebir daldırmalar gömmedir)
$F \colon M \to N$ birebir bir daldırma olsun. $F$ has ise $F$ pürüzsüz bir gömmedir ve $F(M)$, $N$ içinde kapalıdır. Özellikle, kompakt bir manifoldun her birebir daldırması pürüzsüz bir gömmedir.
:::

::: proof
Bir manifold Hausdorff ve yerel kompakttır. Yerel kompakt bir Hausdorff uzayına giden has bir dönüşüm, @prop:tcpt-proper-closed gereğince kapalıdır. Yani $F$ kapalı kümeleri kapalı kümelere götürür ve $F(M)$ kapalıdır. $F \colon M \to F(M)$ sürekli bir birebir örten dönüşümdür ve $M$'nin kapalı kümelerini $N$ içinde, dolayısıyla $F(M)$ içinde kapalı kümelere götürür. Böylece tersi süreklidir ve $F$, $F(M)$ üzerine bir homeomorfizmadır. $M$ kompaktsa, bir $K$ kompakt kümesinin ters görüntüsü $M$'nin kapalı bir alt kümesidir, çünkü $K$ Hausdorff uzayı $N$ içinde kapalıdır. Dolayısıyla ters görüntü kompakttır ve $F$ hastır.
:::

::: lean thm:sie-proper-embedding
:::

Birebir olma koşulu gereklidir. $e^{it} \mapsto (\sin 2t, \sin t)$ ile verilen $S^1 \to \mathbb{R}^2$ dönüşümü kompakt bir manifoldun daldırmasıdır ama birebir değildir, çünkü $e^{i0}$ ve $e^{i\pi}$ ikisi de orijine gider. $X$, @eq:sie-upright-torus içindeki simit olmak üzere, $S^1 \times S^1$'den $\mathbb{R}^3$'e giden $(e^{iu}, e^{iv}) \mapsto X(u, v)$ dönüşümü birebirdir ve $\partial X/\partial u$ ile $\partial X/\partial v$ bağımsız olduğundan bir daldırmadır. @thm:sie-proper-embedding gereğince bu dönüşüm pürüzsüz bir gömmedir.

Has olma yeterlidir, gerekli değildir. $(0, 1)$ açık aralığının $\mathbb{R}$ içine içerme dönüşümü pürüzsüz bir gömmedir, çünkü $(0, 1)$'in topolojisi alt uzay topolojisidir. Ama has değildir: $[0, 1]$'in ters görüntüsü $(0, 1)$'dir ve bu kompakt değildir.

::: check chk:sie-embeddings
1. $t \mapsto (t, |t|)$ dönüşümü $\mathbb{R}$'nin $\mathbb{R}^2$ içine pürüzsüz bir gömmesi midir?
2. $(0, 2\pi)$'den $\mathbb{R}^2$'ye giden $t \mapsto (\cos t, \sin t)$ dönüşümü pürüzsüz bir gömme midir? Has mıdır?
3. @prop:sie-dense-line içinde $\alpha = 1/2$ olursa ne ters gider?
:::

---
title: Hangi ölçüler düzgündür?
source: content/N20-geometric-measure-theory/05-densities-marstrand/05-mdns-uniform.md
source_hash: "e3b49292"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $m$ doğal sayısı için, boyutu $m$ olan $W$ afin düzlemleri üzerindeki $\mathcal{H}^m \llcorner W$ ölçüleri $m$-düzgündür. Bunlara ve katlarına *düz* deriz. $m = 1$ ve $m = 2$ için, her $\mathbb{R}^n$ uzayında, bunlardan başkası yoktur [@preiss1987]. Düzlemde $m = 1$ durumunu @exr:mdns-plane-lines alıştırmasında ispatlarız. $m = 3$ için cevap değişir. Kowalski ve Preiss bir koni üzerinde düzgün bir ölçü buldu [@kowalskipreiss1987].

## Işık konisi

$\mathbb{R}^4$'ün noktalarını $x' \in \mathbb{R}^3$ olmak üzere $(x', x_4)$ diye yazalım ve şöyle tanımlayalım:
$$ K = \{ (x', x_4) : x_4^2 = x_1^2 + x_2^2 + x_3^2 \} , \qquad \nu = \mathcal{H}^3 \llcorner K . $$ {#eq:mdns-cone}
$K$ ışık konisi, yalnızca $0$'da buluşan iki yapraktan, $x_4 = |x'|$ ve $x_4 = -|x'|$ yapraklarından oluşur.

::: example ex:mdns-vertex (Tepe noktası etrafında bir yuvar)
Her yaprak, $\mathbb{R}^3$ üzerinde tanımlı ve $0$ dışında $|Du| = 1$ olan bir $u$ fonksiyonunun grafiğidir. @prop:arco-surfaces içindeki grafik formülü gereğince, bir yaprağın bir parçasının $\nu$ ölçüsü, bu parçanın $\mathbb{R}^3$ üzerine izdüşümünün hacminin $\sqrt2$ katıdır. $K$'nin bir noktasının $0$'a uzaklığı $\sqrt2 \, |x'|$ olur. Bu yüzden bir yaprağın $\overline{B}(0, r)$ içindeki parçası $|x'| \le r/\sqrt2$ yuvarının üzerinde durur ve şu elde edilir:
$$ \nu(\overline{B}(0, r)) = 2 \cdot \sqrt2 \cdot \frac{4\pi}{3} \Big( \frac{r}{\sqrt2} \Big)^3 = \frac{4\pi}{3} \, r^3 = \omega_3 r^3 . $$
$\nu$'nün tepe noktasındaki yoğunluğu $1$'dir.
:::

Aynı kütle, diğer her noktada ve her yarıçap için ortaya çıkar.

::: proposition prop:mdns-light-cone (Işık konisi düzgündür)
Her $a \in K$ ve her $r > 0$ için $\nu(\overline{B}(a, r)) = \frac{4\pi}{3} r^3$ olur. Dolayısıyla $\nu$ $3$-düzgündür ve düz değildir.
:::

::: proof
$a = 0$ için bu, @ex:mdns-vertex örneğidir. $a = (a', a_4) \ne 0$ olsun. Koni ve formül aynı biçimde ölçeklenir ve $x_4 \mapsto -x_4$ yansıması $K$'yi kendisine gönderir. Bu yüzden $|a'| = 1$ ve $a_4 = 1$ olsun. $x' \ne 0$ için $\varrho = |x'|$ ve $x' \cdot a' = \varrho \cos \beta$ yazalım ve $v = 1 - \cos \beta \in [0, 2]$ olsun. Kutupsal koordinatlarda $\mathbb{R}^3$'ün hacim elemanı, $a'$ ekseni etrafındaki açı üzerinden integral alındıktan sonra, $2\pi \varrho^2 \, d\varrho \, dv$ olur.

$a$'nın üst yapraktaki $(x', \varrho)$ noktasına uzaklığının karesi şudur:
$$ \varrho^2 - 2 \varrho \cos \beta + 1 + (\varrho - 1)^2 = 2 (\varrho - 1)^2 + 2 \varrho v , $$
alt yapraktaki $(x', -\varrho)$ noktasına uzaklığının karesi ise $2(\varrho - 1)^2 + 2\varrho v + 4\varrho$ olur. $A = r/\sqrt2$ ve $D = 2A^2 - 2(\varrho - 1)^2$ yazalım. $D < 0$ ise bu $\varrho$ değerine sahip hiçbir nokta yuvarın içinde değildir. $D \ge 0$ ise üst yaprak $v \le \frac{D}{2\varrho}$ için, alt yaprak $v \le \frac{D}{2\varrho} - 2$ için yuvarın içindedir. $v$, $[0, 2]$ aralığını taradığından, $v$'nin aldığı iki uzunluğun toplamı $\min(4, \frac{D}{2\varrho})$ olur: birinci yaprak tamamlandığında ikincisi başlar. $4$ değerine $D \ge 8 \varrho$ için ulaşılır, bu da $A \ge \varrho + 1$ demektir. $\sqrt2$ çarpanıyla birlikte şunu buluruz:
$$ \nu(\overline{B}(a, r)) = 2 \sqrt2 \, \pi \int_{|\varrho - 1| \le A , \, \varrho > 0} \min \big( 4 \varrho^2, \ \varrho \, (A^2 - (\varrho - 1)^2) \big) \, d\varrho . $$ {#eq:mdns-cone-integral}

$A \le 1$ olsun. Minimum ikinci terimdir ve $\varrho = 1 + t$ ile integral $\int_{-A}^{A} (1 + t)(A^2 - t^2) \, dt = \frac43 A^3$ olur.

$A > 1$ olsun. $(0, A - 1)$ üzerinde minimum $4\varrho^2$'dir ve integrali $\frac43 (A - 1)^3$ olur. Geri kalan kısım $J(A) = \int_{A-2}^{A} (1 + t)(A^2 - t^2) \, dt$ integralidir. İntegrali alınan fonksiyon $t = A$ noktasında $0$'dır, bu yüzden şu geçerlidir:
$$ J'(A) = 2A \int_{A-2}^{A} (1 + t) \, dt - (A - 1) \big( A^2 - (A - 2)^2 \big) = 4A^2 - 4 (A - 1)^2 . $$
$J(1) = \frac43$ ile birlikte bu, $J(A) = \frac43 A^3 - \frac43 (A - 1)^3$ verir. Böylece @eq:mdns-cone-integral içindeki integral yine $\frac43 A^3$ olur. Her iki durumda da ölçü $2\sqrt2 \, \pi \cdot \frac43 A^3 = \frac{4\pi}{3} r^3$ olur.

$\nu$'nün desteği $K$'dir ve $K$, boyutu $3$ olan hiçbir afin düzlemin içinde yer almaz. Dolayısıyla $\nu$ düz değildir.
:::

@fig:mdns-light-cone koninin bir profilini üç yuvarla birlikte gösterir. @sec:mdns-computing kısmındaki programın testleri, formülü dört yarıçapta sayısal integralle kontrol eder.

::: figure fig:mdns-light-cone {fig=n20-mdns-light-cone width=0.95}
(a) $|x'|$ ve $x_4$ koordinatlarında ışık konisi; tepe noktasında bir yuvar, bir yaprakla kesişen küçük bir yuvar ve her iki yaprakla kesişen daha büyük bir yuvar. (b) $|a'| = 1$ olan bir nokta etrafındaki bir yuvar için, kütlenin her yapraktaki parçası, $r$'nin fonksiyonu olarak. Toplam her zaman $\frac{4\pi}{3} r^3$'tür.
:::

Bütün $t > 0$ için $tK = K$ olduğundan, $\nu$'nün $0$'daki her teğet ölçüsü $\nu$'nün bir katıdır. Demek ki yoğunluk her noktada $1$ olabilir ve yine de teğet düzlemi olmayan bir nokta bulunabilir. $K$ kümesi buna rağmen $3$-doğrultulabilirdir, çünkü iki Lipschitz grafiğinin birleşimidir.

$m$-düzgün bir ölçünün $\mathbb{R}^k$ üzerindeki Lebesgue ölçüsüyle çarpımı, yarıçapı $r$ olan bir yuvara $\int_{|t| \le r} c \, (r^2 - |t|^2)^{m/2} \, dt$ kütlesini verir. Bu, $r^{m+k}$'nin bir katıdır. Dolayısıyla $K \times \mathbb{R}^k$ de düzgün bir ölçü taşır. Koboyut bir olduğunda hepsi bunlardır.

::: theorem thm:mdns-kowalski-preiss (Kowalski ve Preiss)
$n \ge 2$ olsun ve $\nu$, $\mathbb{R}^n$ üzerinde $(n-1)$-düzgün bir ölçü olsun. O zaman ya $\nu$ düzdür ya da $n \ge 4$ olur ve $\nu$, $K \times \mathbb{R}^{n-4}$'ün izometrik bir kopyası üzerindeki $\mathcal{H}^{n-1}$ ölçüsünün bir katıdır.
:::

Bu teoremi ve sonraki iki teoremi ispatsız veriyoruz [@kowalskipreiss1987; @delellis2008] ve sonraki hiçbir ispat bunları kullanmaz. Bu teoremler düzgün ölçüleri bütün koboyutlarda listelemez.

## Yoğunluk doğrultulabilirliği gerektirir

$\mu$'nün $m$ boyutlu, pozitif ve sonlu bir yoğunluğu olsun. @prop:mdns-uniform gereğince hemen her noktadaki teğet ölçüler $m$-düzgündür. $m \ge 3$ için bunların düz olması gerekmez. Düzlem olsalar bile, yarıçap $0$'a giderken bu düzlemler dönebilir.

İlk teorem, düzlemdeki sonlu uzunluklu kümeler için Besicovitch'e aittir [@besicovitch1928a; @besicovitch1938]. Marstrand ve Mattila onu genişletti.

::: theorem thm:mdns-marstrand-mattila (Düzenli kümeler doğrultulabilirdir)
$1 \le m \le n$ olsun ve $E \subset \mathbb{R}^n$, $\mathcal{H}^m(E) < \infty$ olan bir Borel kümesi olsun. $\Theta^m(\mathcal{H}^m \llcorner E, x) = 1$ eşitliğinin $\mathcal{H}^m$-hemen her $x \in E$ için sağlandığını varsayalım. O zaman $E$ $m$-doğrultulabilirdir.
:::

@thm:rcfb-tangent ile birlikte, $\mathcal{H}^m$ ölçüsü sonlu ve pozitif olan bir Borel kümesi ancak ve ancak $m$-doğrultulabilir ise düzenlidir [@mattila1995].

::: theorem thm:mdns-preiss (Preiss)
$1 \le m \le n$ olsun ve $\mu$, $\mathbb{R}^n$ üzerinde bir Radon ölçüsü olsun. $\Theta^m(\mu, x)$ yoğunluğunun $\mu$-hemen her $x$ için var olduğunu ve $0 < \Theta^m(\mu, x) < \infty$ koşulunu sağladığını varsayalım. O zaman öyle bir $m$-doğrultulabilir $E$ Borel kümesi vardır ki her $B$ Borel kümesi için $\mu(B) = \int_{B \cap E} \Theta^m(\mu, x) \, d\mathcal{H}^m(x)$ olur.
:::

Buna **Preiss teoremi** (Preiss's theorem) denir [@preiss1987]. Burada yoğunluk noktadan noktaya değişebilir. İspat, başka düzgün ölçüler var olduğu hâlde, hemen her noktadaki teğet ölçülerin düz olduğunu göstermelidir.

::: check chk:mdns-uniform
1. Yalnızca $a$'nın bulunduğu yaprağı sayarsak ve $r$ küçükse, ışık konisinin bir $a$ noktası için $\nu(\overline{B}(a, r))$ nedir?
2. $|a'| = 1$ ve $a_4 = 1$ olan bir nokta etrafındaki yuvar, hangi $r$ değerleri için alt yaprakla kesişir?
3. Her iki yoğunluğun yalnızca pozitif ve sonlu olmasını ister, ama eşit olmalarını istemezsek, @thm:mdns-preiss ile verilen sonucun geçersiz olduğunu hangi küme gösterir?
:::

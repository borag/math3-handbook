---
title: Dönüşümün hesaplanması
source: content/N5-complex-analysis/10-riemann-mapping/08-rmt-computing.md
source_hash: "c34ad439"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:rmt-proof içindeki ispat, Riemann dönüşümünü bir ekstremal problemin çözümü olarak bulur. Ekstremal dönüşümün nasıl bulunacağını söylemez. Koebe ispatı bir inşaya dönüştürdü: @prop:rmt-onto içindeki karekök adımını, her seferinde taban noktasına en yakın sınır noktasında yineleyin. Bu kısım onun yinelemesini anlatır, yakınsadığını ispatlar ve bir kare üzerinde çalıştırır.

## Yineleme

$U \ne \mathbb{C}$ basit bağlantılı olsun ve $a \in U$ olsun. $F_0(a) = 0$ olan birebir bir $F_0 \colon U \to \mathbb{D}$ dönüşümüyle başlayın, örneğin @prop:rmt-nonempty içindeki dönüşümle. Sınırlı bir bölge için bir öteleme ve bir ölçekleme yeter: $F_0(z) = (z - a)/\rho$ ve $\rho > \sup_{z \in U} |z - a|$. Her adım, $U_n = F_n(U) \subseteq \mathbb{D}$ bölgesini, $0$'dan bakıldığında daha “yuvarlak” olan bir $U_{n+1}$ bölgesiyle değiştirir.

::: algorithm alg:rmt-koebe (Koebe yinelemesi)
1. girdi: $F_0(a) = 0$ olan birebir bir $F_0 \colon U \to \mathbb{D}$ dönüşümü ve bir $N$ adım sayısı
2. $n = 0, 1, \dots, N - 1$ için:
3. | $U_n = F_n(U)$ olsun, $r_n$ de $0$'dan $\mathbb{D} \setminus U_n$ kümesine uzaklık ve $c_n \notin U_n$, $|c_n| = r_n$ olan bir nokta olsun
4. | $s_n$, $U_n$ üzerinde $\varphi_{c_n}$ dönüşümünün bir karekökü olsun ve $w_n = s_n(0)$ olsun
5. | $F_{n+1} = \varphi_{w_n} \circ s_n \circ F_n$ olsun
6. $F_N$, $r_N$ ve $|F_N'(a)|$ değerlerini döndürün
:::

$c_n$ noktası vardır, çünkü $\mathbb{D} \setminus U_n$ kümesi $\mathbb{D}$ içinde kapalıdır ve boş değildir ($U_n = \mathbb{D}$ ise dururuz). $s_n$ karekökü @prop:rmt-square-root gereğince vardır: $\varphi_{c_n}$ dönüşümü $U_n$ üzerinde birebirdir ve orada sıfırı yoktur, çünkü tek sıfırı olan $c_n$ noktası $U_n$ içinde değildir.

::: lemma lem:rmt-koebe-step (Bir adım) {lean="none: needs the square root branches of the iteration of Koebe, which are not in the module"}
$T_n = \varphi_{w_n} \circ s_n$ adım dönüşümü $U_n$ üzerinde birebirdir, $U_n$'yi $\mathbb{D}$ içine gönderir, $0$'ı sabit tutar ve şu eşitlik sağlanır:
$$ |T_n'(0)| = \frac{1 + r_n}{2 \sqrt{r_n}} = 1 + \frac{(1 - \sqrt{r_n})^2}{2 \sqrt{r_n}}. $$ {#eq:rmt-koebe-step}
:::

::: proof
İlk üç iddia, @prop:rmt-onto ispatındaki gibi, $f$ yerine $U_n$ üzerindeki birim dönüşüm ve $c$ yerine $c_n$ alınarak çıkar. O ispat birim dönüşümü ayrıca $|Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|}$ olan $Q \circ T_n$ biçiminde yazar (@eq:rmt-koebe-derivative). Böylece $|T_n'(0)| = 1/|Q'(0)|$ olur, bu da ilk ifadedir. İkincisi, $1 + r = 2 \sqrt{r} + (1 - \sqrt{r})^2$ özdeşliğidir.
:::

Demek ki her adım $a$ noktasındaki türevi $1$'den büyük bir çarpanla çarpar ve çarpan yalnızca $r_n$, $1$'e yakın olduğunda $1$'e yakındır. Schwarz lemması, aranan türev için her adımda iki yönlü sınırlar verir.

::: proposition prop:rmt-koebe-bracket (Türev için bir aralık) {lean="none: rests on lem:rmt-koebe-step"}
$f$, $U$ bölgesinin taban noktası $a$ olan Riemann dönüşümü olsun. O zaman her $n$ için şu eşitsizlikler geçerlidir:
$$ |F_n'(a)| \le f'(a) \le \frac{|F_n'(a)|}{r_n}. $$ {#eq:rmt-koebe-bracket}
:::

::: proof
$F_n \circ f^{-1}$ dönüşümü $\mathbb{D}$'yi $\mathbb{D}$ içine, $0$'ı $0$'a gönderir. Schwarz lemması (@thm:conf-schwarz-lemma) gereğince $0$'daki türevi olan $F_n'(a)/f'(a)$ sayısının modülü en çok $1$'dir. Bu, soldaki eşitsizliktir. $D(0, r_n)$ diski $U_n$ içinde yer alır, bu yüzden $z \mapsto f(F_n^{-1}(r_n z))$ dönüşümü $\mathbb{D}$'yi $\mathbb{D}$ içine, $0$'ı $0$'a gönderir. $0$'daki türevi $r_n f'(a) / F_n'(a)$ olur ve Schwarz lemması sağdaki eşitsizliği verir.
:::

::: theorem thm:rmt-koebe-converges (Koebe yinelemesi yakınsar) {lean="none: rests on prop:rmt-koebe-bracket"}
@alg:rmt-koebe içinde $r_n \to 1$ olur. $\theta_n$, $F_n'(a)$ sayısının bir argümanı olsun. O zaman $U$ üzerinde $e^{-i\theta_n} F_n \to f$ yerel düzgün yakınsar; burada $f$, taban noktası $a$ olan Riemann dönüşümüdür.
:::

::: proof
@lem:rmt-koebe-step ve zincir kuralından şu çıkar:
$$ |F_n'(a)| = |F_0'(a)| \prod_{k=0}^{n-1} \left( 1 + \frac{(1 - \sqrt{r_k})^2}{2 \sqrt{r_k}} \right). $$
Kısmi çarpımlar artar ve @eq:rmt-koebe-bracket gereğince en çok $f'(a) / |F_0'(a)|$ olur. Böylece çarpım yakınsar ve çarpanları $1$'e yakınsar. $2 \sqrt{r_k} \le 2$ olduğundan $(1 - \sqrt{r_k})^2 \to 0$ elde ederiz, yani $r_k \to 1$.

O zaman @eq:rmt-koebe-bracket eşitsizliğinin iki yanı da aynı limite yakınsar, dolayısıyla $|F_n'(a)| \to f'(a)$ olur. $G_n = e^{-i\theta_n} F_n$ olsun. Bu dönüşümler @eq:rmt-family içindeki $\mathcal{S}_a$ ailesinde yer alır ve $G_n'(a) = |F_n'(a)| \to f'(a)$ olur. @prop:rmt-extremal gereğince $\mathcal{S}_a$ ailesinin, $|g'(a)|$ ifadesinin en büyük değeri olan $M$'yi alan bir üyesi vardır. Bu üye @prop:rmt-onto gereğince örtendir ve bir dönmeden sonra @thm:rmt-uniqueness gereğince $f$'ye eşittir. Böylece $M = f'(a)$ olur.

$G_n$ dizisinin $f$'ye yerel düzgün yakınsamadığını varsayın. O zaman bir $K \subseteq U$ kompakt kümesi, bir $\varepsilon > 0$ sayısı ve $\sup_K |G_n - f| \ge \varepsilon$ olan bir alt dizi vardır. Montel teoremi gereğince bu alt dizinin de bir alt dizisi, bir $g$ dönüşümüne yerel düzgün yakınsar. O zaman $g'(a) = M > 0$ olur, yani $g$ sabit değildir ve @thm:rmt-injective-limit gereğince $g \in \mathcal{S}_a$ olur. Böylece $g$ ekstremaldir, @prop:rmt-onto gereğince örtendir ve $g'(a) > 0$ olduğundan @thm:rmt-uniqueness gereğince $g = f$ olur. Bu, alt dizinin seçimiyle çelişir.
:::

İspat yakınsamayı gösterir ama bir hız vermez. $\sum_k (1 - \sqrt{r_k})^2$ toplamı sonludur ve bu, $1 - r_n$ değerinin $1/n$ gibi azalmasına izin verir. Aşağıdaki deneyler değerin yaklaşık bu hızla azaldığını gösterir, yani yineleme yavaştır.

## Ayrık bir sürüm

Bir program $U_n$ bölgesini tutamaz ama sınırını tutabilir. $U$, bir Jordan eğrisi $\gamma$'nın içi olsun; böylece @thm:rmt-caratheodory gereğince $U_n$, $F_n \circ \gamma$ eğrisinin içidir. Program $\gamma(t_j)$ örnek noktalarını ve bunların $F_n$ altındaki görüntülerini tutar. $c_n$ olarak $0$'a en yakın görüntüyü alır.

Karekök özen ister. $\varphi_{c_n}$ dönüşümü sınırı, $0$'dan geçen kapalı bir eğriye gönderir, çünkü $\varphi_{c_n}(c_n) = 0$ olur. Bu eğri boyunca, $c_n$'den başlayıp $c_n$'ye dönerken, argüman sürekli değişecek biçimde seçilebilir ve onun yarısı karekökün argümanını verir. Bu, $s_n$ dönüşümünü sınır üzerinde işaret farkıyla tanımlar. Program, görüntü eğrisinin $w_n = \sqrt{-c_n}$ noktası etrafında dolandığı işareti tutar, çünkü $s_n(0)$ görüntünün içinde olmalıdır. Sonra $\varphi_{w_n}$ dönüşümünü uygular ve türevi, modülü @eq:rmt-koebe-step ile verilen $(1 + r_n)/(2 w_n)$ sayısıyla çarpar.

```go file=examples/N5/riemannmap/riemannmap.go region=koebe
// Step does one step of the iteration.
func (k *Koebe) Step() {
    n := len(k.ts)
    jc, r := 0, math.Inf(1)
    for j := 0; j < n; j++ {
        if a := cmplx.Abs(k.current(j)); a < r {
            jc, r = j, a
        }
    }
    c := k.current(jc)
    // Square root along the boundary arc from c back to c, with a
    // continuous argument; the point c itself goes to 0.
    s := make([]complex128, n)
    theta := 0.0
    var prev complex128
    for i := 1; i < n; i++ {
        j := (jc + i) % n
        z := moebius(c, k.current(j))
        if i == 1 {
            theta = cmplx.Phase(z)
        } else {
            theta += cmplx.Phase(z / prev)
        }
        prev = z
        s[j] = cmplx.Rect(math.Sqrt(cmplx.Abs(z)), theta/2)
    }
    // Of the two branches keep the one whose image contains sqrt(-c).
    w := cmplx.Sqrt(-c)
    if math.Abs(winding(s, w)) < 0.5 {
        for j := range s {
            s[j] = -s[j]
        }
    }
    for j := 0; j < n; j++ {
        k.hist[j] = append(k.hist[j], moebius(w, s[j]))
    }
    k.cs = append(k.cs, c)
    k.ws = append(k.ws, w)
    k.deriv *= complex(1+r, 0) / (2 * w)
    k.refine()
}
```

Her adım sınır noktalarını birim çembere doğru çeker ama aynı hızla değil: $c_n$ yakınındaki noktalar birbirinden uzaklaşır. `refine` yöntemi, iki komşu görüntünün birbirinden çok uzak olduğu yerlere yeni $t$ parametreleri ekler ve görüntülerini önceki bütün adımları yineleyerek hesaplar. @eq:rmt-koebe-bracket içindeki sınırlar `Bounds` yönteminden gelir; burada $r_n$, bir örnek görüntünün en küçük modülüdür.

@fig:rmt-koebe-iteration içindeki resim, yinelemeyi $F_0(z) = z$ ile $Q = \{ |\operatorname{Re} z| < \frac12, |\operatorname{Im} z| < \frac12 \}$ karesi üzerinde gösteriyor. $40$ adımdan sonra sınırın görüntüsü birim çembere yakındır ama $0$'a en yakın noktası hâlâ $0.88$ uzaklıktadır.

::: figure fig:rmt-koebe-iteration {fig=n5-rmt-koebe-iteration width=1}
$F_0(z) = z$ ile $Q$ karesi üzerinde Koebe yinelemesi. Solda kare ve sınırının $1$ ve $2$ adımdan sonraki görüntüleri; sağda $5$, $20$ ve $40$ adımdan sonraki görüntüler. $0$'dan eğriye uzaklık $r_n$, $n = 0, 1, 2, 5, 20, 40$ için $0.5$, $0.510$, $0.533$, $0.645$, $0.802$ ve $0.878$'dir.
:::

## Kare

$Q$ karesi için taban noktası $0$ olan Riemann dönüşümü kapalı biçimde bilinir. Schwarz-Christoffel formülünün disk biçimine göre (@exr:conf-lemniscate) tersi şudur:
$$ G(z) = A \int_0^z \frac{dt}{\sqrt{1 + t^4}}, \qquad A = \frac{1}{\sqrt{2} K}, \qquad K = \int_0^1 \frac{dt}{\sqrt{1 - t^4}} = \frac{\Gamma(\frac14)^2}{4 \sqrt{2 \pi}}. $$ {#eq:rmt-square}
$t = e^{i\theta}$, $|\theta| < \frac{\pi}{4}$ yayı üzerinde $1 + t^4 = 2 \cos(2\theta) \, e^{2i\theta}$ olur, dolayısıyla $dG = \frac{A i \, d\theta}{\sqrt{2 \cos 2\theta}}$ bulunur. Böylece $G$ bu yayı düşey bir doğru parçasına ve $G(iz) = i G(z)$ simetrisiyle bir karenin sınırına gönderir. @fig:rmt-square içindeki resim, $G$ dönüşümünün bir kutupsal ızgarayı nasıl taşıdığını gösteriyor. Riemann dönüşümünün $0$'daki türevi $f'(0) = 1/G'(0) = \sqrt{2} K = 1.854075$'tir.

::: figure fig:rmt-square {fig=n5-rmt-square width=1}
$Q$ karesinin Riemann dönüşümü, @eq:rmt-square ile hesaplanmıştır. Solda diskteki $|z| = 0.25, 0.5, 0.75, 0.9$ çemberleri ve on altı yarıçap; sağda bunların $G$ altındaki görüntüleri. $e^{i\pi/4} i^k$ yönündeki yarıçaplar köşegenlere gider ve köşelerde biter.
:::

Tablo, ayrık yinelemeyi bu değerle karşılaştırır. $400$ örnekle başlar ve komşu görüntüler arasındaki uzaklık en çok $0.02$ olana kadar inceltir.

| adım | örnek | $r_n$ | alt sınır | üst sınır |
| --- | --- | --- | --- | --- |
| $50$ | $686$ | $0.892$ | $1.6995$ | $1.9052$ |
| $100$ | $766$ | $0.943$ | $1.7695$ | $1.8775$ |
| $200$ | $786$ | $0.969$ | $1.8094$ | $1.8666$ |
| $400$ | $788$ | $0.984$ | $1.8312$ | $1.8602$ |

Adım sayısı iki katına çıkınca $1 - r_n$ değeri yarıya iner; bu, $1/n$ hızıyla uyumludur. Sınırlar yalnızca örnekleme hatası payıyla güvencelidir. Program $r_n$ değerini örnek noktalarında ölçer ve böylece gerçek uzaklığı biraz büyük bulur. $800$ adımdan sonra bu hata görünür: $1.8536$ olan üst sınır, $1.8541$ olan gerçek değerin altına düşer. Yarıçapı $\frac12$ olan disk için ve $0.2$ merkezli, yarıçapı $\frac12$ olan disk için `riemannmap_test.go` içindeki testler aynı davranışı bulur.

Daha hızlı yöntemler vardır. Çokgenler için sayısal Schwarz-Christoffel yöntemleri önce ön köşeleri denklem çözerek bulur, sonra @eq:rmt-square formülünü ya da benzerlerini yüksek doğrulukla hesaplar. Geometrik bir yöntem çember paketlemelerini kullanır. Thurston, Riemann dönüşümüne, birbirine teğet çemberlerin iki örüntüsü arasındaki bir dönüşümle yaklaşmayı önerdi. Rodin ve Sullivan, çemberler küçüldükçe bu dönüşümlerin Riemann dönüşümüne yakınsadığını ispatladı [@rodinsullivan1987].

::: check chk:rmt-computing
@alg:rmt-koebe içinde bir adımda $r_n = 0.64$ olsun. Bu adımda $|F_n'(a)|$ hangi çarpanla büyür?
:::

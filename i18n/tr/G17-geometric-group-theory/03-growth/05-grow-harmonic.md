---
title: Bir grup üzerinde harmonik fonksiyonlar
source: content/G17-geometric-group-theory/03-growth/05-grow-harmonic.md
source_hash: "4e8f9e1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çözülebilir bir grup için $\mathbb{Z}$'ye giden bir homomorfizma biliyorduk. Polinom büyümeli keyfî bir sonsuz grup için böyle bir homomorfizma bilmiyoruz ve onu bulmamız gerekiyor. Kleiner'in fikri, önce daha geniş bir fonksiyon sınıfı aramaktır [@kleiner2010]. Bir $f \colon G \to \mathbb{R}$ homomorfizması $f(xs) + f(xs^{-1}) = 2f(x)$ eşitliğini sağlar. Demek ki $f(x)$, $x$'in komşularındaki değerlerin ortalamasıdır. Yalnızca bu özelliği koruruz.

Bundan sonra sağ ve sol önem taşır. $x$'in komşuları, sağdan çarpımla elde edilen $xs$ elemanlarıdır. Grup, fonksiyonlar üzerinde soldan, $(g \cdot f)(x) = f(g^{-1}x)$ ile etki eder.

::: definition def:grow-harmonic (Grup üzerinde harmonik fonksiyon)
$S$, $G$'nin sonlu simetrik bir üreteç kümesi olsun. $G$ için $S$'ye göre bir **grup üzerinde harmonik fonksiyon** (harmonic function on a group), şu eşitliği sağlayan bir $f \colon G \to \mathbb{R}$ fonksiyonudur:
$$ f(x) = \frac{1}{|S|} \sum_{s \in S} f(xs) \qquad \text{bütün şu değerler için: } x \in G . $$ {#eq:grow-harmonic}
:::

Bütün $x \in G$ ve $s \in S$ için $|f(xs) - f(x)| \leq L$ ise $f$ fonksiyonu $L$ sabitiyle Lipschitz'tir. O zaman bir jeodezik boyunca $|f(x) - f(y)| \leq L \, d(x, y)$ olur. Böyle $L$'lerin en küçüğünü $\operatorname{Lip}(f)$ ile gösteririz ve şunu yazarız:
$$ |\nabla f|^2(x) = \sum_{s \in S} |f(xs) - f(x)|^2 . $$ {#eq:grow-gradient}
$f$ harmonik ise $g \cdot f$ de harmoniktir ve $\operatorname{Lip}(g \cdot f) = \operatorname{Lip}(f)$ olur. Bunun nedeni $g^{-1}(xs) = (g^{-1}x)s$ olmasıdır. Demek ki $G$, harmonik Lipschitz fonksiyonlarının uzayı üzerinde doğrusal dönüşümlerle etki eder.

::: lemma lem:grow-maximum (Maksimum ilkesi)
1. En büyük değeri olan bir harmonik fonksiyon sabittir. Demek ki sonlu sayıda değer alan bir harmonik fonksiyon sabittir.
2. $G$ sonsuz ve $n \geq 1$ olsun. $f \colon B(n) \to \mathbb{R}$ fonksiyonu bütün $x \in B(n - 1)$ için @eq:grow-harmonic eşitliğini sağlıyorsa, $f$ en büyük değerini uzunluğu $n$ olan bir elemanda alır.
:::

::: proof
En büyük değer $f(x) = m$ olsun. $f(xs) \leq m$ sayılarının ortalaması $m$'dir, bu yüzden hepsi $m$'ye eşittir. Madde 1'de $x$'ten başlayıp ayrıtlar boyunca ilerler ve her elemana ulaşırız. Madde 2'de, $B(n - 1)$ içinde olduğumuz sürece aynısını yaparız. $x$'ten $B(n - 1)$ dışındaki bir elemana giden bir yol vardır. Bu yolda $B(n - 1)$ içinde olmayan ilk elemanın uzunluğu $n$'dir ve $f$ orada $m$ değerini alır.
:::

::: example ex:grow-harmonic (Düzlem ve Heisenberg grubu)
Her iki grupta da $S = \{ x^{\pm 1}, y^{\pm 1} \}$ olsun.

$\mathbb{Z}^2$ üzerinde, $(p, q)$'nun $1$, $p$, $q$, $pq$ ve $p^2 - q^2$ fonksiyonları harmoniktir (@fig:grow-harmonic). İlk üçü Lipschitz'tir, son ikisi değildir. $\alpha + \beta p + \gamma q$ bileşimleri dışında başka Lipschitz olanı yoktur. Gerçekten, harmonik $f$ için $u(p, q) = f(p + 1, q) - f(p, q)$ farkı harmoniktir, çünkü $\mathbb{Z}^2$ değişmelidir. $f$ Lipschitz ise $u$ sınırlıdır ve $\mathbb{Z}^2$ üzerinde sınırlı bir harmonik fonksiyon sabittir (@exr:grow-bounded-harmonic). Aynısı öbür yön için de geçerlidir. Demek ki harmonik Lipschitz fonksiyonları $3$ boyutlu bir uzay oluşturur.

$H(\mathbb{Z})$ üzerinde $(p, q, r)$'nin dört komşusu $(p \pm 1, q, r)$ ve $(p, q \pm 1, r \pm p)$'dir. Demek ki $p$, $q$ ve $r$ fonksiyonları harmoniktir. Ama $r$ Lipschitz değildir, çünkü bir ayrıt boyunca $p$ kadar değişir.
:::

::: figure fig:grow-harmonic {fig=g17-grow-harmonic width=1.0}
$\mathbb{Z}^2$ üzerinde harmonik fonksiyonlar. (a) $pq$'nun değerleri. $(2, 1)$ noktasındaki $2$ değeri, çevresindeki dört değerin, yani $3$, $1$, $4$ ve $0$'ın ortalamasıdır. (b) $B(10)$ üzerinde, küredeki değerleri $1$, $0$, $-1$ olan (sırasıyla $q > 0$, $q = 0$, $q < 0$ için) ve @alg:grow-harmonic ile hesaplanan harmonik fonksiyon. Mavi pozitif, kırmızı negatiftir ve daha büyük bir noktanın mutlak değeri daha büyüktür.
:::

## Ortalama alma operatörü

$\ell^2(G)$, $\|f\|^2 = \sum |f(x)|^2 < \infty$ koşulunu sağlayan $f \colon G \to \mathbb{C}$ fonksiyonlarının Hilbert uzayı olsun. $g \in G$ için $(\rho(g)f)(x) = f(xg)$ olsun. Bu bir üniter operatördür, $\rho(gh) = \rho(g)\rho(h)$ olur ve $\rho(g)$'nin eşlenik operatörü $\rho(g^{-1})$'dir. Şöyle tanımlayalım:
$$ A = \frac{1}{|S|} \sum_{s \in S} \rho(s) , \qquad \Delta = 1 - A . $$
$S$ simetrik olduğu için $A$ ve $\Delta$ öz-eşleniktir. $\|\rho(s)f - f\|^2 = 2\|f\|^2 - 2 \operatorname{Re} \langle f, \rho(s)f \rangle$ eşitliğinden şunu elde ederiz:
$$ \langle f, \Delta f \rangle = \frac{1}{2|S|} \sum_{s \in S} \| \rho(s)f - f \|^2 \geq 0 . $$ {#eq:grow-energy}
Demek ki $\Delta$ pozitiftir. $\Delta f = 0$ ise fonksiyon harmoniktir. Ama $\ell^2(G)$ içinde bu yeni bir şey vermez.

::: lemma lem:grow-laplacian ($\Delta$ operatörü)
$G$ sonsuz olsun.

1. $\Delta$, $\ell^2(G)$ üzerinde birebirdir.
2. $G$'nin büyümesi üstel altı ise, her $\epsilon > 0$ için $\|f\| = 1$ ve $\langle f, \Delta f \rangle < \epsilon$ olacak şekilde bir $f \in \ell^2(G)$ vardır.
:::

::: proof
*1.* $\Delta f = 0$ ise @eq:grow-energy gereğince bütün $s \in S$ için $\rho(s)f = f$ olur. Demek ki $f$ sabittir ve sonsuz bir grup üzerindeki sabit bir fonksiyon yalnızca $0$ ise $\ell^2(G)$ içindedir.

*2.* $1_{B(n)}$, $B(n)$ üzerinde $1$, başka yerlerde $0$ değerini alan fonksiyon olsun. Normunun karesi $b(n)$'dir. $\rho(s)1_{B(n)}$ fonksiyonu $B(n)s^{-1}$ kümesine aittir. Bu küme $B(n + 1)$ içinde kalır ve onun da $b(n)$ elemanı vardır. Demek ki en çok $b(n + 1) - b(n)$ eleman $B(n)s^{-1}$ içindedir ama $B(n)$ içinde değildir ve aynı sayıda eleman $B(n)$ içindedir ama $B(n)s^{-1}$ içinde değildir. @eq:grow-energy gereğince $f = b(n)^{-1/2} \, 1_{B(n)}$ fonksiyonu şunu sağlar:
$$ \langle f, \Delta f \rangle \leq \frac{1}{2|S|} \cdot |S| \cdot \frac{2(b(n + 1) - b(n))}{b(n)} = \frac{b(n + 1)}{b(n)} - 1 . $$
Bu sayı bütün $n$'ler için en az $\epsilon$ olsaydı $b(n) \geq (1 + \epsilon)^n$ olurdu ve $G$'nin büyümesi üstel olurdu.
:::

## Varlık

Madde 2'deki fonksiyonlar norma göre hemen hemen harmoniktir ama düzdürler. Eğimi küçük olmayan fonksiyonlara ihtiyacımız var. Dengeyi $\Delta$'nın karekökü kurar, çünkü $\|\sqrt\Delta f\|^2 = \langle f, \Delta f \rangle$ $\frac{1}{2|S|}$ çarpanı farkıyla eğimlerin karelerinin toplamıdır (@eq:grow-energy).

::: theorem thm:grow-harmonic-exists (Harmonik Lipschitz fonksiyonları vardır)
$G$, büyümesi üstel altı olan sonsuz, sonlu üreteçli bir grup ve $S$ sonlu simetrik bir üreteç kümesi olsun. O zaman sabit olmayan bir harmonik Lipschitz fonksiyonu $F \colon G \to \mathbb{R}$ vardır.
:::

::: proof
*Adım 1: eğimi $1$ ve $\Delta f$'si küçük olan fonksiyonlar.* @prop:gelf-square-root gereğince $\ell^2(G)$ üzerinde $R^2 = \Delta$ olan bir pozitif $R$ operatörü vardır. Demek ki $\|Rf\|^2 = \langle f, \Delta f \rangle$ olur. $Rf = 0$ ise $\Delta f = 0$ ve $f = 0$ olur. Demek ki $R$ öz-eşlenik ve birebirdir ve @prop:sptr-kernel-range gereğince görüntü kümesi yoğundur. İddiamız, her $k \geq 1$ için şunu sağlayan bir $f_k$ olduğudur:
$$ \| R f_k \| = 1 , \qquad \| \Delta f_k \| \leq \frac1k . $$ {#eq:grow-sequence}
Bir $k$ için böyle bir fonksiyon olmadığını varsayalım. Görüntü kümesindeki $h = Rf \neq 0$ için bu, $\|Rh\| = \|\Delta f\| > \frac1k \|h\|$ olduğunu söyler. Görüntü kümesi yoğun ve $R$ süreklidir, bu yüzden bütün $h \in \ell^2(G)$ için $\|Rh\| \geq \frac1k \|h\|$ olur. O zaman bütün $h$'ler için $\langle h, \Delta h \rangle = \|Rh\|^2 \geq k^{-2} \|h\|^2$ olur ve bu, @lem:grow-laplacian içindeki madde 2 ile çelişir.

*Adım 2: $G$ üzerinde fonksiyonlar.* @eq:grow-energy gereğince $\| \rho(s) f_k - f_k \|^2$ sayılarının $s \in S$ üzerinden toplamı $2|S| \cdot \|Rf_k\|^2 = 2|S|$ olur. Demek ki her $k$ için bu sayılardan biri en az $2$'dir. Bir $s_0 \in S$ sonsuz sayıda $k$ için ortaya çıkar ve yalnızca bu $k$'leri tutarız. $v_k$, $\rho(s_0) f_k - f_k$ yönündeki birim vektör olsun ve şöyle tanımlayalım:
$$ F_k(g) = \operatorname{Re} \langle v_k, \rho(g) f_k - f_k \rangle \qquad \text{şu değerler için: } g \in G . $$
O zaman $F_k(1) = 0$ ve $F_k(s_0) = \| \rho(s_0) f_k - f_k \| \geq \sqrt2$ olur. $s \in S$ için şu geçerlidir:
$$ F_k(gs) - F_k(g) = \operatorname{Re} \langle v_k, \rho(g) (\rho(s) f_k - f_k) \rangle . $$
$\rho(g)$ üniter olduğu için bu sayının mutlak değeri en çok $\| \rho(s) f_k - f_k \| \leq \sqrt{2|S|}$ olur. $s$ üzerinden ortalama $-\operatorname{Re} \langle v_k, \rho(g) \Delta f_k \rangle$'dir ve mutlak değeri en çok $\| \Delta f_k \| \leq \frac1k$ olur.

*Adım 3: bir limit.* Her $g$ için $F_k(g)$ sayıları $\sqrt{2|S|} \, |g|$ ile sınırlıdır. $g_1, g_2, \dots$, $G$'nin elemanlarının bir listesi olsun. $F_k$'lerin $g_1$'de yakınsayan bir alt dizisini, onun $g_2$'de yakınsayan bir alt dizisini seçin ve böyle devam edin. Köşegen dizisi her $g$'de bir $F(g)$ sayısına yakınsar. Adım 2'deki üç olgu limite geçer. Demek ki $\operatorname{Lip}(F) \leq \sqrt{2|S|}$ olur, $F$ harmoniktir, $F(1) = 0$ ve $F(s_0) \geq \sqrt2$ olur.
:::

Sonraki kısım, böyle fonksiyonların az olduğunu gösterir.

## Bir yuvar üzerinde harmonik fonksiyonlar

Bir yuvar üzerinde hesap yapabiliriz. $G$ sonsuz olsun ve yarıçapı $n$ olan küre üzerinde istediğiniz değerleri seçin. $B(n)$ üzerinde bu değerleri alan ve $B(n - 1)$'in noktalarında harmonik olan yalnız bir fonksiyon vardır. Bunu görmek için $E(f)$, $|f(xs) - f(x)|^2$ sayılarının bütün $x \in B(n - 1)$ ve $s \in S$ üzerinden toplamı olsun; burada $B(n - 1)$ içindeki bir ayrıt her yön için yarım sayılır. $E$, içerideki değerlerin ikinci dereceden bir fonksiyonudur ve bütün kısmi türevlerinin $0$ olduğu yerde en küçüktür. Bu, @eq:grow-harmonic eşitliğidir. Bir en küçük değer vardır ve iki çözümün farkı küre üzerinde $0$ değerini alır; bu fark @lem:grow-maximum gereğince $0$'dır.

::: algorithm alg:grow-harmonic (Harmonik genişletme)
*Girdi:* sonsuz bir grupta $B(n)$'nin elemanları ve komşuları, $|x| = n$ için $f(x)$ değerleri. *Çıktı:* $B(n)$ üzerinde bu değerleri alan harmonik fonksiyon.

1. $|x| < n$ için başlangıç değerleri seçin. Bu $x$'ler için $r(x) = \sum_s (f(xs) - f(x))$ değerini hesaplayın ve $p = r$ olsun.
2. $\|r\|$ verilen bir sınırdan büyük olduğu sürece $f$'yi $p$ yönünde $E$'nin en küçük olduğu yere götürün ve yeni $r$'yi hesaplayın. Sonra [[conjugate-gradient|eşlenik gradyanlar]] kuralıyla yeni bir $p$ yönü alın.
:::

Adım 2'nin bir turu yaklaşık $|S| \, b(n - 1)$ işlem ister.

```go file=examples/G17/growth/harmonic.go region=harmonic
// Extend changes f[0], ..., f[m-1] so that f is harmonic at these points.
// The other values stay. next[x] has the places of the points xs. It makes
// the sum of the squares (f(xs) - f(x))^2 least by conjugate gradients.
func Extend(next [][]int, m int, f []float64, eps float64) {
    slope := func(f []float64) []float64 {
        r := make([]float64, m)
        for x := range r {
            for _, y := range next[x] {
                r[x] += f[y] - f[x]
            }
        }
        return r
    }
    r := slope(f)
    p := make([]float64, len(f)) // the direction of a step, 0 on the sphere
    copy(p, r)
    for size := dot(r, r); size > eps*eps; {
        q := slope(p)
        step := -size / dot(q, p[:m])
        for x := range r {
            f[x] += step * p[x]
            r[x] += step * q[x]
        }
        last := size
        size = dot(r, r)
        for x := range r {
            p[x] = r[x] + size/last*p[x]
        }
    }
}
```

::: check chk:grow-harmonic
1. $p^2 + q^2$, $\mathbb{Z}^2$ üzerinde harmonik midir? $p^3 - 3pq^2$ harmonik midir?
2. Sonlu bir grubun hangi harmonik fonksiyonları vardır?
3. $u$, $G$ üzerinde harmonik ve $g \in G$ olsun. $x \mapsto u(xg)$ her zaman harmonik midir?
:::

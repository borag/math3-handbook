---
title: "Hiçbir kararlı yöntem çok daha azıyla yetinmez"
source: content/C6-signal-processing/10-compressed-sensing/07-cpsr-lower.md
source_hash: "0ec9b286"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele matrisler yaklaşık $k \log \frac Nk$ satır gerektirir. Akıllıca seçilmiş bir matris daha azıyla yetinebilir mi? Taban takibi için cevap, sabit bir çarpan farkıyla, hayırdır. Ama kararlılıktan vazgeçersek $2k$ sayı yeter.

## Taban takibi için bir alt sınır

Fikir, 1-normunda birbirinden uzak olan birçok seyrek vektör bulmaktır. O zaman görüntüleri de, $\mathbb{R}^m$ üzerindeki uygun bir normda, birbirinden uzak olmak zorundadır. Ama $\mathbb{R}^m$'de böyle yalnızca $3^m$ noktaya yer vardır. İspat [@foucartrauhut2013, Bölüm 10] kaynağını izler.

::: lemma lem:cpsr-packing (Kesişimleri küçük olan birçok küme) {lean="none: the packing of k-sets with small intersections needs a counting argument with binomial coefficients and a greedy choice, which has no short proof from Mathlib"}
$1 \le k \le \frac N2$ olsun. $\{1, \dots, N\}$'den alınan $k$ indislik, herhangi ikisinin ortak indislerinin sayısı $\frac k2$'den az olan en az $\big( \frac{N}{4k} \big)^{k/2}$ küme vardır.
:::

::: proof
Kümeleri birbiri ardına seçin. Her seçimden sonra, seçilen kümeyle en az $\frac k2$ ortak indisi olan, $k$ elemanlı bütün kümelerin üzerini çizin. $p = \lfloor \frac k2 \rfloor$ ve $q = \lceil \frac k2 \rceil$ olsun; o zaman $p + q = k$ olur. Üzeri çizilen bir kümenin, seçilen kümede $j \ge q$ indisi ve dışarıda $k - j \le p$ indisi vardır. Demek ki üzeri çizilen kümelerin sayısı en çok şudur:
$$ \sum_{j=q}^{k} \binom kj \binom{N-k}{k-j} \le 2^k \binom{N-k}{p} . $$
Burada $\binom{N-k}{i}$'nin $\frac{N-k}{2}$'ye kadar $i$ ile büyüdüğünü ve $p \le \frac k2 \le \frac{N-k}{2}$ olduğunu kullandık. Bir küme kaldığı sürece devam edebiliriz. Demek ki seçilen kümelerin sayısı en az şudur:
$$ \frac{\binom Nk}{2^k \binom{N-k}{p}} = \frac{1}{2^k} \cdot \frac{N (N-1) \cdots (N-k+1)}{(N-k) \cdots (N-k-p+1)} \cdot \frac{p!}{k!} \ge \frac{1}{2^k} \prod_{i=0}^{q-1} \frac{N-i}{k-i} \ge \frac{1}{2^k} \Big( \frac Nk \Big)^{q} . $$
Birinci eşitsizlikte payın son $p$ çarpanı en az paydanın $p$ çarpanı kadardır. $q \ge \frac k2$ olduğundan sonuç en az $\big( \frac{N}{4k} \big)^{k/2}$'dir.
:::

::: theorem thm:cpsr-lower-bound (Ölçümler için bir alt sınır) {lean="none: the lower bound for the measurements needs the packing lemma and a volume argument for the images of the 1-balls, which Mathlib does not give in this form"}
$A$, $2k \le N$ olan gerçek bir $m \times N$ matris olsun ve her $2k$-seyrek $x \in \mathbb{R}^N$'nin, $y = Ax$ için taban takibinin bir çözümü olduğunu varsayalım. O zaman şu geçerlidir:
$$ m \ge \frac{1}{\log 9} \, k \log \frac{N}{4k} . $$ {#eq:cpsr-lower}
:::

::: proof
$A$'nın görüntüsündeki $w$ için $\lVert w \rVert_A$, $Az = w$ olan bütün $z$'ler üzerinden $\lVert z \rVert_1$'in en küçük değeri olsun. Bu, görüntü üzerinde bir normdur (@exr:cpsr-quotient). Varsayım, her $2k$-seyrek $x$ için $\lVert Ax \rVert_A = \lVert x \rVert_1$ olduğunu söyler.

$T_1, \dots, T_n$, @lem:cpsr-packing lemmasının kümeleri olsun ve $x_i$'nin elemanları $T_i$ üzerinde $\frac1k$, başka her yerde $0$ olsun. O zaman $\lVert x_i \rVert_1 = 1$'dir. $x_i - x_j$ farkı $2k$-seyrektir ve büyüklüğü $\frac1k$ olan, sıfırdan farklı $2 (k - \frac k2) = k$'den çok elemanı vardır. Buradan şunlar çıkar:
$$ \lVert A x_i \rVert_A = 1 \qquad \text{ve} \qquad \lVert A x_i - A x_j \rVert_A = \lVert x_i - x_j \rVert_1 > 1 \quad (i \ne j) . $$

Görüntünün boyutu bir $r \le m$'dir. $\lVert \cdot \rVert_A$ normunda $n$ tane $Ax_i$ noktasının çevresindeki $\frac12$ yarıçaplı yuvarlar ayrıktır ve $0$'ın çevresindeki $\frac32$ yarıçaplı yuvarın içindedir. $\mathbb{R}^r$'deki hacimleri karşılaştırıp $n \big( \frac12 \big)^r \le \big( \frac32 \big)^r$, dolayısıyla $n \le 3^r \le 3^m$ elde ederiz. Lemmayla şu geçerlidir:
$$ m \log 3 \ge \log n \ge \frac k2 \log \frac{N}{4k} . $$
$\log 3$'e böleriz.
:::

Demek ki @thm:cpsr-gaussian teoremindeki $k \log \frac Nk$ mertebesi iyileştirilemez. $\frac{1}{\log 9} = 0.455$ sabiti küçüktür ve orta büyüklükteki $N$ için basit bir sayım daha güçlüdür. $4k \le N$ olsun. Her $2k$-seyrek vektör biricik çözümse herhangi $4k$ sütun bağımsızdır (@exr:cpsr-injective) ve $m \ge 4k$'dir. $N = 10^6$ ve $k = 10$ için teorem $m \ge 47$, sayım $m \ge 40$ verir. $N = 256$ ve $k = 8$ için $8$ ve $32$ verirler. Logaritma büyük $N$ hakkında bir ifadedir.

## Prony yöntemi

1795'te Prony buharların basıncını inceledi ve ölçülen değerleri üstel fonksiyonların toplamları olarak yazmak istedi [@prony1795]. **Prony yöntemi** (Prony's method) problemimizi $2k$ sayıyla çözer.

::: proposition prop:cpsr-prony ($2k$ sayıdan seyrek vektörler) {lean="none: Prony's method needs the Hankel matrices of the power sums as products of Vandermonde matrices with their ranks and the polynomial with the given zeros, which has no short proof from Mathlib"}
$t_1, \dots, t_N \in \mathbb{K}$ birbirinden farklı, $x \in \mathbb{K}^N$, $2k \le N$ ile $k$-seyrek olsun ve şunları alın:
$$ y_j = \sum_{i=1}^{N} x_i t_i^{\,j} , \qquad j = 0, 1, \dots, 2k - 1 . $$ {#eq:cpsr-powers}
$1 \le n \le k$ için $H_n$, elemanları $0 \le i, j < n$ olmak üzere $y_{i+j}$ olan $n \times n$ matris olsun. $r = \lVert x \rVert_0 \ge 1$ olsun.

1. $H_r$ tersinirdir ve $r < n \le k$ için $H_n$ tersinir değildir.
2. $H_r c = -(y_r, \dots, y_{2r-1})$ sisteminin yalnız bir $c = (c_0, \dots, c_{r-1})$ çözümü vardır. $p(z) = z^r + c_{r-1} z^{r-1} + \dots + c_0$'ın sıfırları, $x_i \ne 0$ olan $t_i$ sayılarıdır.

Demek ki $x$, $2k$ tane $y_0, \dots, y_{2k-1}$ sayısıyla belirlenir.
:::

Fikir, $y_j$ dizisinin, @sec:ztrf-difference kısmındaki gibi, bir fark denklemini sağlamasıdır. $p$, sıfırları $x_i \ne 0$ olan $r$ tane $t_i$ sayısı olan monik polinom olsun. $p(t_i) = 0$'ı $x_i t_i^{\,j}$ ile çarpar ve $i$ üzerinden toplarız:
$$ y_{j+r} + c_{r-1} y_{j+r-1} + \dots + c_0 y_j = 0 , \qquad j = 0, \dots, r - 1 . $$ {#eq:cpsr-recurrence}
Bunlar katsayılar için $r$ doğrusal denklemdir. Sıfırları bildiğimizde $x_i$ değerleri Vandermonde matrisli (@def:itp-vandermonde) bir sistemden gelir. @exr:cpsr-prony ispatı ister.

Parantezin önündeki $i$ sanal birim olmak üzere $t_i = e^{-2\pi i (i-1)/N}$ ile bu $2k$ sayı, $x$'in $\frac{1}{\sqrt N}$ çarpanı olmadan ayrık Fourier dönüşümünün (@def:cip-dft) ilk $2k$ katsayısıdır. Süregelen vektör için, $64$ gerçek sayı yerine $16$ karmaşık sayı yeter.

::: example ex:cpsr-prony (Dört sayı üzerinde Prony yöntemi)
$k = 2$ ve $y = (5, -0.5, 2.75, -1.625)$ olsun. $c$ için sistem şudur:
$$ \begin{aligned} 5 c_0 - 0.5 c_1 &= -2.75 , \\ -0.5 c_0 + 2.75 c_1 &= 1.625 , \end{aligned} $$
çözümü $c_0 = -0.5$, $c_1 = 0.5$'tir. Polinom $z^2 + 0.5 z - 0.5 = (z + 1)(z - 0.5)$'tir. Ağırlıklar $w_1 + w_2 = 5$ ve $-w_1 + 0.5 w_2 = -0.5$'i sağlar, dolayısıyla $w_1 = 2$ ve $w_2 = 3$'tür. Veriler şunlardır:
$$ y_j = 2 \cdot (-1)^j + 3 \cdot 0.5^j . $$

Şimdi son sayının $0.01$'lik bir hatası olsun; o zaman $y_3 = -1.615$ olur. Aynı adımlar $-0.99778$ ve $0.50148$ sıfırlarını, $2.0059$ ve $2.9941$ ağırlıklarını verir. Burada küçük bir hatanın etkisi küçüktür.
:::

::: algorithm alg:cpsr-prony (Prony yöntemi)
$t_i$ sayıları `node`'un elemanlarıdır. `gauss` fonksiyonu bir doğrusal sistemi çözer ve matris yuvarlama hatası farkıyla tekilse `false` bildirir. Program $H_n$ tersinir olana kadar $n = k, k - 1, \dots$'i dener ve $|p|$'nin en küçük olduğu $r$ düğümü seçer.

```go file=examples/C6/sensing/prony.go region=prony

// Prony returns the vector x with at most k entries that are not 0 and with
// y[i] = sum over l of x[l] node[l]^i for i = 0, ..., 2k-1.
func Prony(y, node []complex128, k int) []complex128 {
    x := make([]complex128, len(node))
    for r := k; r > 0; r-- {
        h, b := make([][]complex128, r), make([]complex128, r)
        for i := range h {
            h[i], b[i] = append([]complex128(nil), y[i:i+r]...), -y[i+r]
        }
        c, ok := gauss(h, b)
        if !ok {
            continue // x has fewer than r entries that are not 0
        }
        order, size := make([]int, len(node)), make([]float64, len(node))
        for l, z := range node {
            p := complex(1, 0)
            for i := r - 1; i >= 0; i-- {
                p = p*z + c[i]
            }
            order[l], size[l] = l, cmplx.Abs(p)
        }
        sort.Slice(order, func(i, j int) bool { return size[order[i]] < size[order[j]] })
        v := make([][]complex128, r)
        for i := range v {
            v[i] = make([]complex128, r)
            for j, l := range order[:r] { // the r nodes nearest to a zero
                v[i][j] = cmplx.Pow(node[l], complex(float64(i), 0))
            }
        }
        if w, ok := gauss(v, append([]complex128(nil), y[:r]...)); ok {
            for j, l := range order[:r] {
                x[l] = w[j]
            }
        }
        break
    }
    return x
}

```
:::

Kesin verilerle yöntem kusursuzdur, gürültülü verilerle tümüyle başarısız olabilir. Programı, $\mathbb{R}^{256}$'da sıfırdan farklı $8$ elemanı olan $200$ rastgele vektör ve ilk $16$ Fourier katsayısı üzerinde çalıştırdık. Her sayının gerçek ve sanal kısmına standart sapması $s$ olan normal bir hata ekledik. Tablo desteğin kaç kez doğru olduğunu gösterir.

| $s$ | $0$ | $10^{-9}$ | $10^{-6}$ | $10^{-4}$ | $10^{-2}$ |
| --- | --- | --- | --- | --- | --- |
| $200$ üzerinden doğru destekler | 200 | 196 | 145 | 72 | 4 |

Bunun nedeni $x$'in sıfırdan farklı bazı elemanlarının birbirine yakın olmasıdır. $200$ vektörün $178$'inde bunların ikisi, çember boyunca sayıldığında, birbirine en çok $8$ yer uzaklıktadır. O zaman $t_i$ sayılarının ikisi arasındaki fark $0.2$'den küçüktür, komşular için ise yalnızca $0.025$'tir. $15$. kuvvete kadar kuvvetleri birbirine benzer ve $H_8$ neredeyse tekildir.

Demek ki bu kısmın iki yarısı birbiriyle çelişmez. Alt sınır taban takibi hakkındadır. @eq:cpsr-stable gibi kararlı bir hata sınırı olan her yöntem için benzer bir sınır geçerlidir: yöntem $m \ge c \, k \log \frac Nk$ ölçüm gerektirir [@foucartrauhut2013, Bölüm 10]. $\log \frac Nk$ çarpanı kararlılığın bedelidir.

::: check chk:cpsr-lower
1. @thm:cpsr-lower-bound teoreminin ispatı, sıfırdan farklı yalnızca $k$ değil, $2k$ elemanı olan vektörleri nerede kullanır?
2. $x$'in sıfırdan farklı tek elemanı $x_i = 4$ ve $t_i = 3$ ise $H_1$ ve $H_2$ nedir?
3. Sıfırdan farklı tek bir elemanı olan bir vektörü bulmak için ilk Fourier katsayılarının kaçı gerekir ve elemanın yeri nasıl bulunur?
:::

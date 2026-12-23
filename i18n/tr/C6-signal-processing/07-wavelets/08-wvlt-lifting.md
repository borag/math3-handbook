---
title: "Simetri ve kaldırma"
source: content/C6-signal-processing/07-wavelets/08-wvlt-lifting.md
source_hash: "face5edb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:wvlt-daubechies teoreminin $p \ge 2$ için filtreleri simetrik değildir ve @fig:wvlt-daubechies içindeki fonksiyonlar bir yana yatar. Bir görüntü için bu bir sakıncadır. Simetrik bir filtre sola ve sağa aynı biçimde davranır ve bir kaydı uçlarında yansıtarak devam ettirebilir. Ama simetri ile ortonormal ötelemeler bir arada bulunmaz.

::: proposition prop:wvlt-symmetric (Simetrik filtreler) {lean="none: the case of the symmetric real conjugate mirror filter needs a computation with the Fourier series of the filter and its polynomial factors, which has no short proof from Mathlib"}
$h$, sonlu sayıda katsayısı olan ve toplamı $\sqrt2$ olan gerçek bir eşlenik ayna filtresi olsun. Bir $M$ tam sayısı ve bütün $n$'ler için $h[M - n] = h[n]$ ise $h$'nin sıfırdan farklı tam iki katsayısı vardır ve ikisi de $\frac{1}{\sqrt2}$'dir.
:::

Demek ki böyle bir filtre, @ex:wvlt-stretched örneğindeki gibi belki uzatılmış ve ötelenmiş olarak, Haar'ınkidir. İspatın fikri şudur: tek sayı olan $M$ için tek numaralı yerlerdeki katsayılar, çift numaralı yerlerdekilerin ters sırada alınmış hâlidir. O zaman @eq:wvlt-cmf, tek bir trigonometrik polinomun büyüklüğünü her frekansta belirler. @exr:wvlt-symmetric adımları verir.

## İki filtre çifti

Çıkış yolu, analiz için bir filtre çifti, sentez için başka bir çift kullanmaktır. @prop:wvlt-perfect-reconstruction buna izin verir. $h$ ve $\tilde h$, şu koşulu sağlayan sonlu filtreler olsun:
$$ m_0(\omega) \, \overline{\tilde m_0(\omega)} + m_0(\omega + \pi) \, \overline{\tilde m_0(\omega + \pi)} = 1 , $$ {#eq:wvlt-two-filters}
Ayrıca $g[n] = (-1)^n \overline{\tilde h[1 - n]}$ ve $\tilde g[n] = (-1)^n \overline{h[1 - n]}$ alın. O zaman @eq:wvlt-m1, $m_1$ için $\tilde m_0$ ile ve $\tilde m_1$ için $m_0$ ile geçerlidir ve @eq:wvlt-perfect içindeki iki denklem de çıkar. $\tilde h = h$ için eşlenik ayna filtrelerine geri döneriz.

::: definition def:wvlt-biorthogonal (Biortogonal dalgacıklar) {lean="none: Mathlib has no dilation and translation operators on L^2 of the line, so biorthogonal wavelets have no short definition there"}
$\psi, \tilde\psi \in L^2(\mathbb{R})$ fonksiyonları şu koşulu sağlıyorsa bunlara bir **biortogonal dalgacıklar** (biorthogonal wavelets) çifti denir:
$$ \langle \tilde\psi_{j, k}, \psi_{j', k'} \rangle = \begin{cases} 1 & (j, k) = (j', k') , \\ 0 & \text{aksi durumda} , \end{cases} \qquad f = \sum_{j, k} \langle \tilde\psi_{j, k}, f \rangle \, \psi_{j, k} \quad \text{şu fonksiyonların her biri için: } f \in L^2(\mathbb{R}) . $$ {#eq:wvlt-biorthogonal}
Burada seri $L^2(\mathbb{R})$'de, terimlerinin her sırasında, yakınsar.
:::

$\tilde\psi$ dalgacığı sinyali ölçer, $\psi$ onu kurar. Katsayıların enerjisi artık tam olarak $f$'nin enerjisi değildir.

::: example ex:wvlt-five-three (5 ve 3 katsayılı çift)
$p = 2$ için @eq:wvlt-bezout denklemi $(1 - y)^2 (1 + 2y) + y^2 (3 - 2y) = 1$'dir. Onu bir çarpan ve eşleniğiyle kullandık. Şimdi $1 - y$'yi $m_0$'a, $(1 - y)(1 + 2y)$'yi $\tilde m_0$'a veriyoruz. İkisi de gerçek değerlidir ve çift fonksiyondur. $2 \cos \omega = e^{i\omega} + e^{-i\omega}$ ile katsayılar şunlardır:
$$ h = \tfrac{\sqrt2}{4} \, (1, 2, 1) , \qquad \tilde h = \tfrac{\sqrt2}{8} \, (-1, 2, 6, 2, -1) , $$ {#eq:wvlt-five-three}
burada ikisinin de ortası $n = 0$'dadır ve @eq:wvlt-two-filters geçerlidir. $\varphi$ sentez fonksiyonu, @ex:wvlt-hat örneğindeki şapkanın ortaya ötelenmiş hâlidir. İki dalgacık $\frac12$'ye göre simetriktir ve her birinin iki tane sıfır olan momenti vardır.
:::

Cohen, Daubechies ve Feauveau böyle filtrelerin ne zaman biortogonal dalgacıklar verdiğini buldu ve herhangi bir sayıda sıfır olan momenti olan simetrik çiftler kurdu. @eq:wvlt-five-three çifti onlarınkilerden biridir [@cohendaubechiesfeauveau1992].

## Kaldırma

Başarısız olamayacak filtre bankaları kurmanın basit bir yolu vardır. Bir $x$ dizisini çift ve tek numaralı örneklerine, $e[k] = x[2k]$ ve $o[k] = x[2k + 1]$'e ayırın. Pürüzsüz bir sinyalde çift numaralı komşular her tek numaralı örneği iyi kestirir. Bu yüzden kestirimin hatasını tutar, sonra onu çift numaralı örnekleri düzeltmek için kullanırız:
$$ d = o - P(e) , \qquad s = e + U(d) . $$ {#eq:wvlt-lifting}

::: proposition prop:wvlt-lifting (Kaldırma)
$P$ ve $U$, bütün dizilerin kümesinden kendisine herhangi dönüşümler olsun. O zaman @eq:wvlt-lifting içindeki $x \mapsto (s, d)$ birebir ve örtendir ve tersi şudur:
$$ e = s - U(d) , \qquad o = d + P(e) . $$ {#eq:wvlt-lifting-back}
$P$ ve $U$ tam sayı dizilerini tam sayı dizilerine gönderiyorsa dönüşüm, tam sayı dizileri arasında da birebir ve örtendir.
:::

::: lean prop:wvlt-lifting
:::

İspat şudur: her adım, öbür işaretli aynı adımla geri alınır, çünkü verinin yalnızca bir yarısını, öbür yarının bir fonksiyonuyla değiştirir (@exr:wvlt-lifting). Bu, Sweldens'in **kaldırma şeması**dır (lifting scheme). $P$ ve $U$ dönüşümlerinin doğrusal olması gerekmez, dolayısıyla yuvarlama içerebilirler.

$P$ iki çift numaralı komşunun ortalaması ve $U$ iki komşu ayrıntının toplamının dörtte biri ise şunu elde ederiz:
$$ d[k] = x[2k + 1] - \frac{x[2k] + x[2k + 2]}{2} , \qquad s[k] = x[2k] + \frac{d[k - 1] + d[k]}{4} . $$ {#eq:wvlt-lifting-five-three}
$d$'yi ikinci formüle koyun. O zaman $s$'nin katsayıları $\frac18 (-1, 2, 6, 2, -1)$'dir; bu, $\sqrt2$ çarpanı dışında, @eq:wvlt-five-three içindeki $\tilde h$ filtresidir. $d$'nin katsayıları $(-\frac12, 1, -\frac12)$'dir; bu, $-\sqrt2$ çarpanı dışında $\tilde g$ filtresidir. Demek ki bu, bu çarpanlar dışında, 5 ve 3 katsayılı çiftin dönüşümüdür. İki filtreden daha az işlem gerektirir ve bellekte ikinci bir yer gerektirmez.

::: algorithm alg:wvlt-lifting (5 ve 3 katsayılı tam sayı dönüşümü)
1. girdi: $N$ çift sayı olmak üzere $x[0], \dots, x[N - 1]$ tam sayıları
2. $x[N] = x[N - 2]$ alın; $0 \le k < \frac N2$ için $d[k] = x[2k + 1] - \lfloor (x[2k] + x[2k + 2])/2 \rfloor$ alın
3. $d[-1] = d[0]$ alın; $0 \le k < \frac N2$ için $s[k] = x[2k] + \lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$ alın
4. çıktı: $s$ ve $d$
5. dönüş yolu: önce bütün $k$'ler için $x[2k] = s[k] - \lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$, sonra $x[2k + 1] = d[k] + \lfloor (x[2k] + x[2k + 2])/2 \rfloor$
:::

```go file=examples/C6/wavelet/wavelet.go region=lift

// Lift computes the integer transform with 5 and 3 taps. A shift to the
// right by one bit is a division by 2, rounded down.
func Lift(x []int) (s, d []int) {
    N := len(x)
    s, d = make([]int, N/2), make([]int, N/2)
    for k := range d {
        d[k] = x[2*k+1] - predict(x, k)
    }
    for k := range s {
        s[k] = x[2*k] + correct(d, k)
    }
    return s, d
}

// Unlift undoes Lift.
func Unlift(s, d []int) []int {
    x := make([]int, 2*len(s))
    for k := range s {
        x[2*k] = s[k] - correct(d, k)
    }
    for k := range d {
        x[2*k+1] = d[k] + predict(x, k)
    }
    return x
}

func predict(x []int, k int) int {
    right := min(2*k+2, len(x)-2)
    return (x[2*k] + x[right]) >> 1
}

func correct(d []int, k int) int {
    return (d[max(k-1, 0)] + d[k] + 2) >> 2
}

```

::: example ex:wvlt-lifting (Tam sayılarla blok sinyali)
$x = (3, 5, 4, 8, 13, 11, 7, 5)$ ve $x[8] = x[6] = 7$ için ayrıntılar şunlardır:
$$ d = \big( 5 - 3 , \ 8 - \lfloor \tfrac{17}{2} \rfloor , \ 11 - 10 , \ 5 - 7 \big) = (2, 0, 1, -2) . $$
$\lfloor (d[k - 1] + d[k] + 2)/4 \rfloor$ düzeltmeleri $1$, $1$, $0$, $0$'dır. Demek ki $s = (4, 5, 13, 7)$'dir. 5\. adım aynı düzeltmeleri çıkarır ve $3$, $4$, $13$, $7$ çift numaralı örneklerini geri alır. Sonra aynı $3$, $8$, $10$, $7$ kestirimlerini ekler ve tek numaralı örnekleri elde eder. Yuvarlama yüzünden hiçbir şey yitirilmez.
:::

JPEG 2000 resim biçimi bu dönüşümü kayıpsız sıkıştırma için kullanır. Yöntem geneldir: tam geri kurma sağlayan her sonlu filtre bankası, sabit çarpanlar ve ötelemeler dışında, kaldırma adımlarının bir çarpımıdır. Daubechies ve Sweldens bunu 1998'de, $e^{i\omega}$ ve $e^{-i\omega}$ cinsinden polinomlar için Öklid algoritmasıyla ispatladı [@mallat2009, Kısım 7.8].

::: check chk:wvlt-lifting
1. $h[0] = h[1] = \frac{1}{\sqrt2}$ Haar filtresi hangi $M$ için simetriktir? @prop:wvlt-symmetric önermesindeki başka bir filtre için $M$ çift sayı olabilir mi?
2. @eq:wvlt-lifting içinde $P(e) = e$ ve $U(d) = \frac d2$ olsun. Bu hangi dönüşümdür?
3. $s = (4, 5)$ ve $d = (2, 0)$ için @alg:wvlt-lifting algoritmasını geri alın.
:::

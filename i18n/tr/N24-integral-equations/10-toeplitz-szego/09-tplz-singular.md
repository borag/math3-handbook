---
title: Sıfırları ve sıçramaları olan semboller
source: content/N24-integral-equations/10-toeplitz-szego/09-tplz-singular.md
source_hash: "cb213a26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güçlü limit teoremi, $\sum_k |k| \, |b_k|^2 < \infty$ olan bir $b = \log a$ logaritması gerektirir. $a$'nın çember üzerinde bir sıfırı ya da sıçraması varsa bu sağlanmaz. Böyle bir $a \ge 0$ sembolü için birinci limit teoremi yine geçerlidir, ama $D_n / G^n$'nin 0'dan farklı sonlu bir limiti yoktur. Basit durumlarda $n$'nin bir kuvveti gibi büyür ya da azalır.

## Bir sıfır

::: proposition prop:tplz-singular-example (Çift katlı bir sıfır) {lean="none: the library has no Toeplitz determinants of a symbol; the determinant of the matrix is an exercise of the chapter in Lean"}
$a = |1 - z|^2 = 2 - z - \frac1z$ için $G(a) = 1$'dir ve her $n \ge 0$ için $D_n(a) = n + 1$'dir.
:::

::: proof
@ex:tplz-one-minus-z gereğince $\log a = 2 \log |1 - z|$'nin ortalaması 0'dır, dolayısıyla $G(a) = 1$'dir. $T_n(a)$ matrisinin köşegeninde 2 sayısı, komşu iki köşegeninde $-1$ vardır. @eq:tplz-recursion içindeki gibi birinci satıra göre açılım $n \ge 2$ için $D_n = 2 D_{n-1} - D_{n-2}$ verir. Demek ki $D_n - D_{n-1}$ farklarının hepsi $D_1 - D_0 = 2 - 1 = 1$'e eşittir ve $D_n = n + 1$'dir.
:::

@ex:tplz-first-opening içindeki en küçük değerler ikinci bir ispattır. $n$'nin bir kuvvetinin neden ortaya çıktığını da görebiliriz. Bu sembol için $b = 2 \operatorname{Re} \log(1 - z)$'nin katsayıları $k \ne 0$ için $b_k = - \frac{1}{|k|}$'dir. Demek ki güçlü limit teoremindeki toplam $\sum_{k \ge 1} \frac1k = \infty$'dur. $n$ boyutlu bir matris yalnızca $|k| < n$ olan katsayıları içerir. Toplamı $n$'de durdurursak $e^{1 + 1/2 + \dots + 1/n}$ elde ederiz ve bu, $n$ çarpı yakınsayan bir çarpandır. Bu bir ispat değildir, ama doğru kuvveti verir.

## Bir noktada bir sıfır ve bir sıçrama

İki tür tekil nokta önemlidir. Bir sıfırın ya da bir kutbun biçimi $|1 - z|^{2\alpha}$'dır. Bir sıçramanın biçimi, $0 < \theta < 2\pi$ ile $e^{i\beta(\theta - \pi)}$'dir; bu, $z = 1$'in bir yanında $e^{-i\pi\beta}$, öteki yanında $e^{i\pi\beta}$ değerini alır. İkisi birlikte, $\alpha$ ve $\beta$ karmaşık sayılarıyla, şudur:
$$ \omega_{\alpha, \beta}(e^{i\theta}) = |1 - e^{i\theta}|^{2\alpha} \, e^{i\beta(\theta - \pi)} , \qquad 0 < \theta < 2\pi , $$ {#eq:tplz-pure}
$\operatorname{Re} \alpha > - \frac12$ için bu fonksiyon integrallenebilirdir.

Toplamla yaptığımız hesabı yineliyoruz. Birinci çarpanın logaritmasının katsayıları $- \frac{\alpha}{|k|}$'dir. @ex:tplz-hilbert gereğince $i(\pi - \theta)$ fonksiyonunun katsayıları $\frac1k$'dir, dolayısıyla ikinci çarpanın logaritmasının katsayıları $- \frac{\beta}{k}$'dir. Buradan
$$ k \, b_k \, b_{-k} = k \Big( - \frac{\alpha}{k} - \frac{\beta}{k} \Big) \Big( - \frac{\alpha}{k} + \frac{\beta}{k} \Big) = \frac{\alpha^2 - \beta^2}{k} \qquad (k \ge 1) . $$ {#eq:tplz-exponent}
$n$'ye kadar toplam $(\alpha^2 - \beta^2) \log n$'ye yakındır. Demek ki $D_n / G^n$'nin $n^{\alpha^2 - \beta^2}$ gibi davranmasını bekleriz. Bir sıfır determinantları büyütür, $\beta$'sı gerçek olan bir sıçrama ise küçültür. İki etki birbirini götürebilir. $1 - z$ fonksiyonu $\omega_{1/2, 1/2}$'dir, dolayısıyla üs 0'dır ve gerçekten her $n$ için $D_n(1 - z) = 1$'dir.

::: example ex:tplz-jump (Bir sıçrama)
$\alpha = 0$ ve $\beta = \frac12$ olsun. $e^{i(\theta - \pi)/2}$ sembolü birim çemberin bir yarısını dolaşır ve $z = 1$'de $i$'den $-i$'ye geri sıçrar. Katsayıları $a_k = \frac{1}{\pi (1/2 - k)}$'dir ve $G = e^{b_0} = 1$'dir. Program determinantları verir, son satır da onları beklenen $n^{-1/4}$ kuvvetiyle karşılaştırır.

| $n$ | 4 | 8 | 16 | 32 | 64 | 128 |
| --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 0.45565 | 0.38343 | 0.32248 | 0.27119 | 0.22804 | 0.19176 |
| $n^{1/4} D_n$ | 0.64438 | 0.64485 | 0.64496 | 0.64499 | 0.64500 | 0.64500 |

Demek ki $D_n$, $0.645 \, n^{-1/4}$'e yakındır. @exr:tplz-jump-power, tam sayı olmayan her $\beta$ için $n^{-\beta^2}$ kuvvetini ispatlar.
:::

::: algorithm alg:tplz-power (n'nin kuvveti)
Girdi: $G = 1$ olan bir sembolün Fourier katsayılarını döndüren bir `a` fonksiyonu ve bir $n$ boyutu. Çıktı: $\log n$'nin fonksiyonu olarak $\log |D_n|$'nin, $n$ ve $2n$ boyutlarından hesaplanan eğimi. Bu, `examples/N24/toeplitz` paketinin `Power` fonksiyonudur.

```go file=examples/N24/toeplitz/toeplitz.go region=power
d, e := cmplx.Abs(Det(a, n)), cmplx.Abs(Det(a, 2*n))
return math.Log(e/d) / math.Ln2
```
:::

Sıçrama için eğimler $n = 4$, $16$ ve $64$'te $-0.24896$, $-0.24993$ ve $-0.25000$'dir. Çift katlı sıfır için $0.848$, $0.957$ ve $0.989$'dur. Bunlar 1'e daha yavaş yakınsar, çünkü $D_n = n + 1$ tam olarak $n$'nin bir katı değildir. @fig:tplz-growth üç tür büyümeyi gösterir.

::: figure fig:tplz-growth {fig=n24-tplz-growth width=0.8}
İki eksende de logaritmik ölçekle $D_n / G^n$ sayıları. Yukarıdan aşağıya: çift katlı sıfırı olan bir sembol, $|1 - z|^2$; ne sıfırı ne sıçraması olan bir sembol, $\frac52 - z - \frac1z$; sıçraması olan bir sembol, $e^{i(\theta - \pi)/2}$. Büyük $n$ için eğimler 1, 0 ve $-\frac14$'tür.
:::

## Genel ifade

Michael Fisher ve Robert Hartwig böyle sembolleri fizikten gelen sorular için inceledi ve 1968'de hangi kuvvetin bekleneceğini söyledi [@fisherhartwig1969]. Bir sembolün çember üzerinde birden çok $z_1, \dots, z_R$ tekil noktası olabilir.

::: definition def:tplz-fisher-hartwig (Fisher-Hartwig sembolü)
Aşağıdaki biçimde bir fonksiyona **Fisher-Hartwig sembolü** (Fisher-Hartwig symbol) denir:
$$ a(z) = e^{V(z)} \prod_{j=1}^{R} \omega_{\alpha_j, \beta_j} \Big( \frac{z}{z_j} \Big) , $$ {#eq:tplz-fisher-hartwig}
burada $V$, $\mathbb{T}$ üzerinde her mertebeden türevi olan bir fonksiyondur, $z_1, \dots, z_R$ çemberin farklı noktalarıdır ve $\alpha_j, \beta_j \in \mathbb{C}$ için $\operatorname{Re} \alpha_j > - \frac12$'dir.
:::

Aşağıdaki teorem Torsten Ehrhardt'ındır. Percy Deift, Alexander Its ve Igor Krasovsky ikinci bir ispat verdi. Teoremi [@deiftitskrasovsky2011, Teorem 1.1]'deki biçimiyle ifade ediyoruz.

::: theorem thm:tplz-fisher-hartwig (Fisher-Hartwig sembollerinin determinantları) {lean="none: the library has no Toeplitz determinants of a symbol, and the book states the theorem without a proof"}
$a$, @eq:tplz-fisher-hartwig sembolü olsun. Bütün $j, k$ için $|\operatorname{Re} \beta_j - \operatorname{Re} \beta_k| < 1$ olduğunu ve hiçbir $\alpha_j + \beta_j$ ya da $\alpha_j - \beta_j$ sayısının negatif bir tam sayı olmadığını varsayın. O zaman şunu sağlayan bir $E \ne 0$ sayısı vardır:
$$ \lim_{n \to \infty} \frac{D_n(a)}{G^n \, n^{\delta}} = E , \qquad G = e^{V_0} , \qquad \delta = \sum_{j=1}^{R} (\alpha_j^2 - \beta_j^2) . $$ {#eq:tplz-power-law}
:::

Kaynak $E$'yi de bir formülle verir. $V = 0$ ve $\alpha = 1$, $\beta = 0$ olan bir nokta için @prop:tplz-singular-example gereğince $E = 1$'dir. Bütün $\alpha_j$ ve $\beta_j$'ler 0 ise ifade, pürüzsüz semboller için güçlü limit teoremidir.

$\beta_j$ sayıları üzerindeki koşulun bir nedeni vardır. Bir sembolün farklı @eq:tplz-fisher-hartwig biçimleri olabilir. Bir $\beta_j$'ye 1 ekleyip başka birinden 1 çıkarabiliriz ve bu, fonksiyonu yalnızca sabit bir çarpan kadar değiştirir. Genel olarak $\delta$ üssü değişir, dolayısıyla her biçim doğru kuvveti veremez. $\beta_j$'lerin gerçek kısımları arasındaki farklar 1'den küçükse biçim, bütün biçimler arasında $\delta$'nın en büyük gerçek kısmını verir. Öteki durumda önce $\operatorname{Re} \delta$'sı en büyük olan bir biçime geçeriz. Bu biçimin $\beta_j$'lerinin gerçek kısımları arasındaki farklar 1'den küçükse teoremi bu biçim için kullanabiliriz. İkisi arasındaki fark tam olarak 1 ise birkaç biçimin en büyük değeri aynıdır. O zaman ne bekleneceğini Estelle Basor ve Craig Tracy söyledi, [@deiftitskrasovsky2011] ise bunu ispatlar. Oradaki üs en büyük olanıdır; sabit ise, bu üsse ulaşan her biçim için bir terimi olan, $n$'ye bağlı çarpanlı bir toplamdır.

Bu teoremler bu türden bütün sembolleri kapsamaz. [@deiftitskrasovsky2011] kaynağının onları ifade ettiği biçimde (Aralık 2026'da okundu), sonsuz çoklukta tekil noktayı ve $\alpha_j + \beta_j$ ya da $\alpha_j - \beta_j$'nin negatif bir tam sayı olduğu noktaları dışarıda bırakırlar.

::: pitfall pit:tplz-sign (İşaretler ve sıfırlar)
Başka bir kitaptan bir formül kullanmadan önce işaret anlaşmalarını okuyun. Bazı yazarlar bizim $2\alpha$'mız için $\alpha$ ya da bizim $\beta$'mız için $-\beta$ yazar. $\alpha^2 - \beta^2$ üssü $\beta$'nın işaretini fark etmez, ama birkaç nokta olduğunda $E$ sabiti ona bağlı olabilir. $a$'nın çember üzerindeki bir sıfırı $D_n$'yi küçük yapmaz. $|1 - z|^2$ için, geometrik ortalama 1 olduğu hâlde, determinantlar büyür.
:::

::: check chk:tplz-singular
1. $|1 - z|^4$'e $n$'nin hangi kuvveti, $|1 - z|^{-1/2}$'ye hangi kuvveti karşılık gelir?
2. $a = |1 - z^2|^2 = 2 - z^2 - z^{-2}$ olsun. Tekil noktaları, $\alpha_j$'yi, $\beta_j$'yi ve $\delta$'yı bulun. Çift $n$ sayıları için $D_n = \big( \frac n2 + 1 \big)^2$ ile karşılaştırın.
3. $a(z) = z$ için determinantlar 0'dır. $z$'yi sabit bir çarpanla @eq:tplz-pure biçiminde yazın. @thm:tplz-fisher-hartwig teoreminin hangi varsayımı sağlanmaz?
:::

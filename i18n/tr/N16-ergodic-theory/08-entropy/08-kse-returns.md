---
title: "Tek bir diziden entropi"
source: content/N16-ergodic-theory/08-entropy/08-kse-returns.md
source_hash: "b63710f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ölçüyü bilmediğimizi varsayalım. Durağan bir kaynağın, örneğin bir metnin, tek bir uzun $x_0 x_1 \dots x_{N-1}$ dizisini görüyoruz. Entropiyi ondan okuyabilir miyiz? Kelimelerin sıklıklarını sayabiliriz ya da bir kelimenin geri gelmesinin ne kadar sürdüğünü ölçebiliriz.

## Bir kelimenin dönüş zamanı

Bu kısımda $\mu$, $k$ sembollü bir alfabe üzerindeki tek yönlü diziler üzerinde, kaydırma altında değişmez ergodik bir olasılıktır, $\xi$, $x_0$'a göre bölüntüdür ve $h = h_\mu(\sigma)$'dır. $R_n(x)$, şu eşitliği sağlayan en küçük $r \ge 1$ olsun:
$$ x_r x_{r+1} \dots x_{r+n-1} = x_0 x_1 \dots x_{n-1} . $$ {#eq:kse-return}
İki kelime örtüşebilir. @thm:prc-poincare gereğince hemen hemen her $x$ için, bütün $n$'lerde $R_n(x) < \infty$'dur. Kac teoremi, $R_n$'nin bir $C$ silindiri üzerindeki ortalamasının $1 / \mu(C)$ olduğunu söyler. Tipik bir kelime için $\mu(C)$ yaklaşık $e^{-nh}$'dir, dolayısıyla kelime yaklaşık $e^{nh}$ zaman sonra geri gelmelidir.

::: theorem thm:kse-return-times (Wyner ve Ziv, Ornstein ve Weiss)
Hemen hemen her $x$ için $\frac1n \log R_n(x) \to h$ olur.
:::

::: proof
$\varepsilon > 0$'ı sabit tutun ve ilk $n$ sembolün silindiri için $w(x) = \xi_0^{n-1}(x)$ yazın.

*Üst sınır.* $n$ uzunluğundaki bir $C$ silindiri üzerinde $R_n$ fonksiyonu $C$'ye dönüş zamanıdır. Demek ki @thm:prc-kac gereğince $\int_C R_n \, d\mu = 1$'dir ve Markov eşitsizliği şunu verir:
$$ \mu\Big( C \cap \Big\{ R_n > \frac{e^{n \varepsilon}}{\mu(C)} \Big\} \Big) \le e^{-n\varepsilon} \mu(C) . $$
$C$ silindirleri üzerinden toplayın. $e^{-n\varepsilon}$'ların $n$ üzerinden toplamı sonludur, dolayısıyla @prop:mct-borel-cantelli gereğince hemen hemen her $x$ için, yeterince büyük bütün $n$'lerde $\log R_n(x) \le n\varepsilon - \log \mu(w(x))$'tir. @thm:kse-smb gereğince $\frac1n \log R_n(x)$'in üst limiti en çok $h + \varepsilon$'dur.

*Alt sınır.* $\mathcal{G}_n$, daha sonraki $x_n, x_{n+1}, \dots$ sembollerinin ürettiği σ-cebir olsun. Bu sonraki sembolleri sabit tutun ve ilk $n$ sembol bütün kelimeleri dolaşsın. O zaman her $r$, en çok bir kelimenin dönüş zamanıdır. Gerçekten, $R_n(x) = r$ ise $i = n - 1, n - 2, \dots, 0$ için $x_i = x_{i+r}$'dir. Bu sırada her $x_i$ harfini daha sonraki harfler belirler. $k^n$ kelime vardır, dolayısıyla
$$ \sum_{C} \frac{1}{R_n} \le 1 + \frac12 + \dots + \frac{1}{k^n} \le 1 + n \log k , $$ {#eq:kse-one-word}
burada toplam ilk $n$ sembol üzerindendir ve sonraki semboller sabit tutulur. $D_n$, $\mu(w(x) \mid \mathcal{G}_n)(x) \le e^{-n\varepsilon} / R_n(x)$ olan $x$'lerin kümesi olsun. $D_n$'nin ölçüsü, $\mathcal{G}_n$ verildiğindeki koşullu olasılığının integralidir. Bu, sonraki sembolleri verilenler olan noktaları $D_n$'de bulunan $C$ silindirleri üzerinden $\mu(C \mid \mathcal{G}_n)$'lerin bir toplamıdır. Demek ki @eq:kse-one-word gereğince
$$ \mu(D_n) \le e^{-n\varepsilon} (1 + n \log k) . $$
Bu sayıların toplamı sonludur. Demek ki hemen hemen her $x$ için, yeterince büyük bütün $n$'lerde $\log R_n(x) \ge -n\varepsilon + I(\xi_0^{n-1} \mid \mathcal{G}_n)(x)$'tir.

$g = I(\xi \mid \xi_1^\infty)$ olsun. Bu fonksiyon integrallenebilirdir ve @prop:kse-rate önermesinin 2. maddesi ile @thm:kse-kolmogorov-sinai gereğince integrali $h$'dir. @thm:kse-entropy-rules teoreminin 2. ve 6. maddeleri, $n$ kez kullanıldığında, şunu verir:
$$ I(\xi_0^{n-1} \mid \mathcal{G}_n) = \sum_{j=0}^{n-1} I(\sigma^{-j}\xi \mid \mathcal{G}_{j+1}) = \sum_{j=0}^{n-1} g \circ \sigma^j . $$ {#eq:kse-later}
@thm:bkh-birkhoff gereğince $\frac1n \log R_n(x)$'in alt limiti en az $h - \varepsilon$'dur.
:::

Wyner ve Ziv olasılıkta yakınsamayı ispatladı [@wynerziv1989], Ornstein ve Weiss bunu hemen her yerde ispatladı [@ornsteinweiss1993].

## Üç kestirim

Birinci kestirim, kelimelerin sıklıklarını kullanır.

::: algorithm alg:kse-block-entropy (Bloklardan entropi)
*Girdi:* bir $x_0 \dots x_{N-1}$ dizisi ve bir $n$ uzunluğu. *Çıktı:* $h$'nin iki kestirimi.

1. $n$ uzunluğundaki her $w$ kelimesi için, dizinin $N - n + 1$ yeri arasında onun yerlerini sayın. $f(w)$ sıklığını elde etmek için $N - n + 1$'e bölün.
2. $\widehat{H}_n = -\sum_w f(w) \log f(w)$ alın ve $\widehat{H}_{n-1}$'i aynı biçimde hesaplayın.
3. $\frac1n \widehat{H}_n$ ve $\widehat{H}_n - \widehat{H}_{n-1}$'i döndürün.
:::

```go file=examples/N16/entropy/entropy.go region=block
// BlockEntropy returns the entropy of the frequencies of the words of
// length n in the sequence x.
func BlockEntropy(x []byte, n int) float64 {
    count := map[string]int{}
    total := len(x) - n + 1
    for i := range total {
        count[string(x[i:i+n])]++
    }
    h := 0.0
    for _, c := range count {
        h -= float64(c) * math.Log(float64(c)/float64(total))
    }
    return h / float64(total)
}
```

Sabit tutulan $n$ için ergodik teorem, $N \to \infty$ iken $\widehat{H}_n \to H(\xi_0^{n-1})$ verir. O zaman @prop:kse-rate gereğince $\widehat{H}_n - \widehat{H}_{n-1}$ farkı daha iyi kestirimdir. Ama $n$ uzunluğu serbestçe büyüyemez. $\phi$ içbükey olduğundan $\phi(f(w))$'nin ortalaması en çok ortalamanın $\phi$'sidir. Demek ki $\widehat{H}_n$'nin beklenen değeri en çok $H(\xi_0^{n-1})$'dir: kestirim ortalamada fazla düşüktür. Kelimelerin çoğunun bir kez göründüğü ya da hiç görünmediği andan itibaren hata büyüktür. En çok $N$ yer vardır, dolayısıyla $\widehat{H}_n \le \log N$'dir. $n > \frac{\log N}{h}$ için $\frac1n \widehat{H}_n$ kestirimi entropiyi değil, dizinin uzunluğunu ölçer.

İkinci kestirim, birçok başlangıç yeri üzerinden $\frac1n \log R_n$'nin ortalamasıdır. Üçüncüsü veri sıkıştırmadan gelir. Diziyi soldan sağa öbeklere kesin: her öbek, daha önce öbek olmamış en kısa kelimedir. $0\,0\,1\,0\,1\,1\,0\,1\,0\,0$ dizisi $0 \mid 01 \mid 011 \mid 010 \mid 0$ olur; burada son öbek tamamlanmamıştır.

::: algorithm alg:kse-lempel-ziv (Öbeklerden entropi)
*Girdi:* bir $x_0 \dots x_{N-1}$ dizisi. *Çıktı:* $h$'nin bir kestirimi.

1. İçinde yalnızca boş kelime olan listeyle başlayın ve $w$ boş kelime olsun.
2. Sırayla her $s$ sembolü için: $ws$ kelimesi listedeyse $w$'nin yerine $ws$'yi koyun. Değilse $ws$'yi listeye ekleyin ve $w$ boş kelime olsun.
3. $c$, eklenen kelimelerin sayısı, $w$ boş değilse artı $1$ olsun. $\frac{c \log c}{N}$'yi döndürün.
:::

```go file=examples/N16/entropy/entropy.go region=phrases
// Phrases returns the number of phrases of x. Each phrase is the shortest
// word that was not a phrase before.
func Phrases(x []byte) int {
    type step struct {
        phrase int
        symbol byte
    }
    number := map[step]int{}
    at, count := 0, 0
    for _, s := range x {
        next := number[step{at, s}]
        if next == 0 {
            count++
            number[step{at, s}] = count
        }
        at = next
    }
    if at != 0 {
        count++
    }
    return count
}
```

Bir bilgisayar bir öbeği, daha önceki bir öbeğin numarası ve bir sembol daha olarak, yaklaşık $\log_2 c$ bitle saklayabilir. Bu, Ziv ve Lempel'in 1978 tarihli sıkıştırma yöntemidir [@zivlempel1978]. Sonlu alfabeli ergodik bir kaynak için $N \to \infty$ iken hemen her yerde $\frac{c \log c}{N} \to h$ olur. Bunu ispatsız ifade ediyoruz; bkz. [@shields1996].

::: example ex:kse-estimates (Bir milyon sembol)
@ex:kse-rate örneğindeki, entropisi $0.5575$ bit olan Markov kaydırmasından $N = 10^6$ sembol çekiyoruz (@fig:kse-returns). Dönüş zamanları, başlangıç olarak ilk $10^5$ yeri kullanır.

| $n$ | $\frac1n \widehat{H}_n$ | $\widehat{H}_n - \widehat{H}_{n-1}$ | $\frac1n \log_2 R_n$'nin ortalaması |
| --- | --- | --- | --- |
| $4$ | $0.5799$ | $0.5567$ | $0.4569$ |
| $8$ | $0.5683$ | $0.5566$ | $0.4800$ |
| $12$ | $0.5642$ | $0.5552$ | $0.4933$ |
| $16$ | $0.5606$ | $0.5445$ | $0.4979$ |
| $24$ | $0.5419$ | $0.4611$ | $0.4671$ |

Farklar küçük $n$ için en iyidir. $n = 24$ için dizi fazla kısadır: üç sayı da düşer ve başlangıçların yüzde $12$'sinde dönüş yoktur. Dönüş zamanları her $n$ için düşük değerler verir. Gerçekten, Kac teoremi ve Jensen eşitsizliği gereğince $\log R_n$'nin ortalaması en çok $H(\xi_0^{n-1})$'dir. Bu dizide $\log_2 R_n$'nin ortalaması $H(\xi_0^{n-1}) / \log 2$'nin, $n = 8$ için $0.71$ bit, $n = 16$ için $1.05$ bit altındadır. Demek ki $n = 16$'da düz ortalama hâlâ entropinin $0.06$ bit altındadır, oysa $\frac1{16}H(\xi_0^{15})$ onun üstündedir. Burada da bir fark işe yarar: $\log_2 R_{16}$'nın ortalaması eksi $\log_2 R_8$'in ortalaması, $8$'e bölününce, $0.5158$'dir. İlk $10^3, 10^4, 10^5, 10^6$ sembolün öbekleri $0.7459$, $0.7328$, $0.6851$ ve $0.6556$ bit verir.
:::

::: figure fig:kse-returns {fig=n16-kse-returns width=0.85}
Markov kaydırmasının rastgele bir dizisinin $0, 1000, 2000, 3000, 4000$ başlangıç yerleri için $\frac1n \log_2 R_n$ sayıları ve bunların $0, 100, \dots, 499900$ yerleri üzerinden ortalaması (kalın). Yatay çizgi entropidir: $0.5575$ bit. Bir eğri, kendi yerinden başlayan ilk $n + 1$ sembol eşit olduğu sürece $0$'dadır, çünkü o zaman $R_n = 1$'dir.
:::

::: check chk:kse-returns
1. Semboller bağımsız, hilesiz ve iki değerli olsun. $R_{10}$'un ortalaması nedir?
2. $1\,1\,1\,1\,1\,1\,1\,1\,1\,1$ dizisini @alg:kse-lempel-ziv içindeki gibi öbeklere kesin. $N$ uzunluğundaki sabit bir dizinin öbek sayısı nasıl büyür ve büyük $N$ için kestirim nedir?
3. Bir dizide $27$ sembollü bir alfabeden $10^4$ sembol vardır. Hangi $n$ için $\widehat{H}_n \le \log N$ sınırı $n \log 27$'den küçüktür?
:::

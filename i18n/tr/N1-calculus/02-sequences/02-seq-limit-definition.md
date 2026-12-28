---
title: Limitin tanımı
source: content/N1-calculus/02-sequences/02-seq-limit-definition.md
source_hash: "6a5dc1d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---


$a_n = (2n + 1)/(n + 1)$ dizisini alın. Terimleri olan $\tfrac32, \tfrac53, \tfrac74, \dots, \tfrac{21}{11}, \dots$ sayıları 2'ye yaklaşır ve ne kadar yaklaştıklarını söyleyebiliriz:
$$ \left\lvert a_n - 2 \right\rvert = \left\lvert \frac{2n + 1 - 2n - 2}{n + 1} \right\rvert = \frac{1}{n + 1} . $$ {#eq:seq-error}
Demek ki 2'ye uzaklık, $n + 1 > 4$ olduğunda, yani her $n \ge 4$ için $0.25$'ten küçüktür. Her $n \ge 10$ için $0.1$'den, her $n \ge 1000$ için de $0.001$'den küçüktür. Ne kadar küçük bir tolerans söylerseniz söyleyin, terimler bir indisten itibaren bu toleransın içindedir. Tanımın içeriği budur.

::: definition def:sequence-limit (Dizinin limiti)
$(a_n)$ bir gerçek sayı dizisi ve $L \in \mathbb{R}$ olsun. Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $N$ indisi varsa, $(a_n)$ dizisi $L$'ye yakınsar ve $L$, $(a_n)$ dizisinin **limit**idir:
$$ \lvert a_n - L \rvert < \varepsilon \quad \text{şu değerlerin her biri için: } n \ge N . $$
Bunu $a_n \to L$ ya da $\lim_{n \to \infty} a_n = L$ diye yazarız.
:::

::: lean def:sequence-limit
:::

Sembollerle $a_n \to L$ şu demektir:
$$ \forall \varepsilon > 0 \;\; \exists N \;\; \forall n \ge N : \;\; \lvert a_n - L \rvert < \varepsilon . $$ {#eq:seq-limit-quantifiers}
@eq:reals-abs-interval gereğince $\lvert a_n - L \rvert < \varepsilon$ eşitsizliği $L - \varepsilon < a_n < L + \varepsilon$ demektir: terim, $L$ çevresindeki yarı genişliği $\varepsilon$ olan açık bandın içindedir. @fig:seq-epsilon-band içindeki resim, bandı iki $\varepsilon$ değeri için çiziyor. $\varepsilon$ ne kadar küçükse, terimlerin içeride kaldığı $N$ indisi o kadar geç gelir.

::: figure fig:seq-epsilon-band {fig=n1-epsilon-band width=1}
$a_n = (2n + 1)/(n + 1)$ dizisi ve limiti olan 2'nin çevresindeki, yarı genişliği $\varepsilon$ olan bant. (a) $\varepsilon = 0.25$ için $N = 4$'ten itibaren her terim bandın içindedir. (b) $\varepsilon = 0.1$ için bant daha dardır ve $N = 10$ olur. $N$'den önceki gri terimlerin önemi yoktur.
:::

::: definition def:convergent-sequence (Yakınsak ve ıraksak diziler)
Limiti olan, yani bir $L \in \mathbb{R}$ sayısına yakınsayan bir diziye **yakınsak** (convergent) dizi denir; böyle bir dizi **yakınsar**. Limiti olmayan bir diziye **ıraksak** (divergent) dizi denir; böyle bir dizi **ıraksar**.
:::

::: lean def:convergent-sequence
:::

## Bir oyun olarak tanım

@eq:seq-limit-quantifiers ifadesini iki oyuncu arasında bir oyun olarak okuyun. Meydan okuyan bir $\varepsilon > 0$ toleransı söyler. İspatlayan bir $N$ indisiyle cevap verir. Sonra meydan okuyan herhangi bir $n \ge N$ seçer; $\lvert a_n - L \rvert < \varepsilon$ ise turu ispatlayan kazanır. $a_n \to L$ önermesi, ispatlayanın her turu kazanabileceğini söyler: hangi $\varepsilon$ gelirse gelsin, sonraki bütün $n$ değerleri için işe yarayan bir $N$ cevabı vardır. Bir $a_n \to L$ ispatı, $\varepsilon$'dan kazandıran bir $N$ hesaplayan bir kuraldır. @fig:seq-epsilon-game içindeki resim, her oyuncunun kazandığı birer turu gösteriyor.

::: figure fig:seq-epsilon-game {fig=n1-epsilon-game width=1}
Oyunun her oyuncu tarafından kazanılan birer turu. (a) $a_n = 1/\sqrt{n}$ ve $L = 0$ için meydan okuyan $\varepsilon = 0.2$ der. İspatlayan $N = 26$ cevabını verir: $1/\sqrt{n} < 0.2$ eşitsizliği ancak ve ancak $n > 25$ ise sağlandığından, $n = 26$'dan itibaren her terim bandın içindedir. (b) $a_n = (-1)^n$ ve $L = 1$ iddiası için meydan okuyan $\varepsilon = \tfrac12$ der. İspatlayan hangi $N$ cevabını verirse versin, ondan sonraki ilk tek $n$ sayısı için $a_n = -1$ olur ve bu terim bandın dışındadır.
:::

::: example ex:seq-limit-proofs (Tanımdan limitler)
1. $1/n \to 0$. $\varepsilon > 0$ verilsin. @cor:reals-one-over-n, $1/N < \varepsilon$ olacak biçimde bir $N$ verir. $n \ge N$ için $\lvert 1/n - 0 \rvert = 1/n \le 1/N < \varepsilon$ olur.
2. $(3n + 1)/(n + 2) \to 3$. Burada $\lvert a_n - 3 \rvert = 5/(n + 2) < 5/n$ olur. $\varepsilon > 0$ verilsin ve $N > 5/\varepsilon$ olan bir $N$ tam sayısı alın. $n \ge N$ için $\lvert a_n - 3 \rvert < 5/n \le 5/N < \varepsilon$ olur. $\varepsilon = 0.01$ için bu ispat $N = 501$ cevabını verir. İşe yarayan en küçük cevap $N = 499$'dur, çünkü $5/(n + 2) < 0.01$ eşitsizliği ancak ve ancak $n \ge 499$ ise sağlanır. İspatın en küçük $N$'yi bulması gerekmez; işe yarayan herhangi bir $N$ yeterlidir.
3. Sabit bir $a_n = c$ dizisi $c$'ye yakınsar: $\lvert a_n - c \rvert = 0$ olduğundan her $N$ işe yarar.
4. $1/\sqrt{n} \to 0$. $\varepsilon > 0$ verilsin ve $N > 1/\varepsilon^2$ olan bir $N$ tam sayısı alın. $n \ge N$ için $\sqrt{n} \ge \sqrt{N} > 1/\varepsilon$, dolayısıyla $1/\sqrt{n} < \varepsilon$ olur.
:::

Bu ispatların ortak bir kalıbı var. Önce $\lvert a_n - L \rvert$ ifadesini sadeleştirin ve onu $5/n$ gibi $n$ cinsinden basit bir ifadeyle üstten sınırlayın. Sonra $N$'yi, $n \ge N$ için bu basit ifade $\varepsilon$'dan küçük olacak biçimde seçin. Sınır cömert olabilir: yalnızca 0'a yakınsaması gerekir.

## Bir dizinin ıraksadığı nasıl gösterilir

F1, Bölüm 2'ye göre @eq:seq-limit-quantifiers ifadesinin değillemesini almak için her niceleyiciyi öbür niceleyiciye çevirir ve eşitsizliğin değillemesini alırsınız. Demek ki $(a_n)$ dizisinin $L$'ye yakınsamaması şu demektir:
$$ \exists \varepsilon > 0 \;\; \forall N \;\; \exists n \ge N : \;\; \lvert a_n - L \rvert \ge \varepsilon . $$ {#eq:seq-not-limit}
Sözle: ne kadar geç başlarsanız başlayın, $L$ çevresindeki bir bandın dışına tekrar tekrar çıkılır. @fig:seq-epsilon-game içindeki resmin (b) paneli bunu gösterir.

::: example ex:seq-alternating-diverges ($(-1)^n$ dizisi ıraksar)
$L$ herhangi bir gerçek sayı olsun ve $\varepsilon = 1$ alın. Üçgen eşitsizliğinden şu çıkar:
$$ 2 = \lvert 1 - (-1) \rvert \le \lvert 1 - L \rvert + \lvert L - (-1) \rvert , $$
dolayısıyla $1$ ve $-1$ sayılarından en az birinin $L$'ye uzaklığı en az 1'dir. $(-1)^n$ dizisinin her kuyruğu iki değeri de içerir, bu yüzden her $N$ için $\lvert (-1)^n - L \rvert \ge 1$ olan bir $n \ge N$ vardır. @eq:seq-not-limit gereğince hiçbir $L$ limit değildir ve dizi ıraksar.
:::

::: pitfall pit:seq-quantifier-order
Niceleyicilerin sırası önemlidir. @eq:seq-limit-quantifiers ifadesinde $N$ indisi $\varepsilon$'dan sonra gelir ve ona bağlı olabilir. Sıralarını değiştirip “$\exists N \; \forall \varepsilon > 0 \; \forall n \ge N$” yazarsanız, tek bir $N$ her $\varepsilon$ için işe yaramalıdır. O zaman $\lvert a_n - L \rvert$ her pozitif sayıdan küçüktür, yani her $n \ge N$ için $a_n = L$ olur. Bu çok daha güçlü bir önermedir ve $1/n \to 0$ onu sağlamaz.
:::

## Tanımda küçük değişiklikler

Tanımda yapılan iki değişiklik onun anlamını değiştirmez ve ispatlar bunları sık kullanır.

::: remark rem:seq-c-epsilon (Epsilonun herhangi bir katı yeter)
Öyle bir $C > 0$ sabiti olsun ki her $\varepsilon > 0$ için bir $N$, her $n \ge N$ için $\lvert a_n - L \rvert \le C \varepsilon$ olmasını sağlasın. O zaman $a_n \to L$ olur. Gerçekten, $\varepsilon > 0$ verilsin ve koşulu $\varepsilon' = \varepsilon/(2C)$ için uygulayın: bir indisten itibaren $\lvert a_n - L \rvert \le \varepsilon/2 < \varepsilon$ olur. Demek ki bir ispatı $3\varepsilon$ ile ya da $< \varepsilon$ yerine $\le \varepsilon$ ile bitirebilirsiniz.
:::

::: remark rem:seq-tails (Limitler yalnızca kuyruklara bağlıdır)
$(a_n)$ ve $(b_n)$ dizileri bir $K$ indisinden itibaren aynıysa, $a_n \to L$ ancak ve ancak $b_n \to L$ ise sağlanır: verilen bir $\varepsilon$ için dizilerden birinde işe yarayan bir $N$ indisi varsa, $\max(N, K)$ öbüründe işe yarar. Özel olarak kaydırma limiti değiştirmez: $a_n \to L$ ancak ve ancak $a_{n+1} \to L$ ise sağlanır.
:::

## İndisi hesaplamak

Limiti bilinen bir rasyonel sayı dizisi için bir program $N$ indisini arayabilir. Program sonsuz sayıda terimi kontrol edemez; bu yüzden bir sınıra kadar olan terimlere bakar ve bu terimlerin hepsinin bandın içinde kaldığı en küçük $N$'yi döndürür. Bu cevap bir kanıt göstergesidir, bir ispat değildir: $(-1)^n$ ve $L = 1$ için sınır 50 olduğunda son terim $1$'dir ve arama $N = 50$ cevabını verir; bu cevap yanlıştır.

::: algorithm alg:seq-index (Bir tolerans için indis)
1. girdi: bir $(a_n)$ dizisi, bir $L$ sayısı, bir $\varepsilon > 0$ toleransı ve bir $m$ sınırı
2. $N = m + 1$ olsun
3. $n = m, m - 1, \dots, 1$ için:
4. | $\lvert a_n - L \rvert \ge \varepsilon$ ise durun
5. | $N = n$ olsun
6. $N$ değerini döndürün
:::

Aşağıdaki Go fonksiyonu bunu `math/big` ile kesin rasyonel aritmetikte yapar. $a_n = (3n + 1)/(n + 2)$, $L = 3$ ve $10^5$ sınırı için $\varepsilon = 10^{-1}, 10^{-2}, 10^{-3}$ değerlerinde $49$, $499$ ve $4999$ döndürür. Bunlar, $5/(n + 2) < \varepsilon$ eşitsizliğinden çıkan kesin cevaplarla aynıdır.

```go file=examples/N1/limits/index.go region=index
// Index returns the smallest N <= max such that |a_n - L| < eps for every n with N <= n <= max,
// or max+1 if even a_max fails. It looks only at the terms up to max: a proof must cover the rest.
func Index(a Seq, L, eps *big.Rat, max int64) int64 {
    d := new(big.Rat)
    N := max + 1
    for n := max; n >= 1; n-- {
        d.Sub(a(n), L)
        d.Abs(d)
        if d.Cmp(eps) >= 0 {
            break // a_n is outside the band, so N cannot be n or smaller
        }
        N = n
    }
    return N
}
```

::: check chk:seq-limit-definition
1. $a_n = (2n + 1)/(n + 1)$ için $\varepsilon = 0.02$ değerinde işe yarayan en küçük $N$'yi bulun.
2. $(n - 1)/(2n) \to \tfrac12$ olduğunu tanımdan ispatlayın.
3. “$a_n \to 0$” önermesinin değillemesini niceleyicilerle yazın ve $a_n = 1 + 1/n$ dizisinin onu sağladığını gösterin.
:::

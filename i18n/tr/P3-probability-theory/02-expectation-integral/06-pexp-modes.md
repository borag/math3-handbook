---
title: Yakınsama türleri
source: content/P3-probability-theory/02-expectation-integral/06-pexp-modes.md
source_hash: "29c01619"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, üç yakınsama türünü karşılaştırdı: [[almost-sure-convergence]], [[convergence-in-probability]] ve [[convergence-in-distribution]]. İntegralle birlikte dördüncü bir türü, ortalamada yakınsamayı ekliyoruz ve diyagramı tamamlayabiliriz. Dört dizinin bir simülasyonu her türü ve her türün bozulduğu durumları gösterir.

::: example ex:pexp-four-sequences (Çok sayıda yol üzerinde dört dizi)
Program, dört dizinin her biri için $20\,000$ yol simüle eder. Tohumlar $20$ ile $23$ arasındadır:

- $X_n = n \, \mathbf{1}\{U < 1/n\}$ sivri uçları, limiti $0$;
- P1'in daktilosu (@ex:lln-typewriter), $n = 1$'den başlayarak indekslenmiş: $0 \le j < 2^k$ olmak üzere $n = 2^k + j$ için $X_n$, $[j 2^{-k}, (j + 1) 2^{-k})$ aralığının gösterge fonksiyonudur, limiti $0$;
- $\mathbb{P}(X_n = 1) = 1/n$ olan bağımsız göstergeler, limiti $0$;
- P1'in ters çevirme örneği (@ex:lln-flip): $\{0, 1\}$ değerli hilesiz bir madenî para $X$ için $X_n = 1 - X$, limiti $X$.

Her $n$ için program şunları bildirir: $|X_n - X| > \frac12$ olan yolların oranı, $|X_n - X|$'in örneklem ortalaması ve $n$'den $4n$'ye kadar her $k$ için $|X_k - X| \le \frac12$ olan yolların oranı.

| dizi | $n$ | $\mathbb{P}(\lvert X_n - X\rvert > \frac12)$ | $\mathbb{E}\lvert X_n - X\rvert$ | $[n, 4n]$ üzerinde oturmuş |
| --- | --- | --- | --- | --- |
| sivri uçlar | $16$ | $0.0652$ | $1.0432$ | $0.9348$ |
| sivri uçlar | $256$ | $0.0037$ | $0.9600$ | $0.9962$ |
| daktilo | $16$ | $0.0646$ | $0.0646$ | $0$ |
| daktilo | $256$ | $0.0040$ | $0.0040$ | $0$ |
| bağımsız | $16$ | $0.0622$ | $0.0622$ | $0.2312$ |
| bağımsız | $256$ | $0.0039$ | $0.0039$ | $0.2503$ |
| ters çevirme | $16$ | $1$ | $1$ | $0$ |
| ters çevirme | $256$ | $1$ | $1$ | $0$ |

Sivri uçlar olasılıkta ve hemen hemen kesin yakınsar ama ortalama uzaklığı $1$ civarında kalır. Daktilo ve bağımsız göstergeler olasılıkta ve ortalamada yakınsar, ama oturmaz. Ters çevirme dizisi olasılıkta hiç yakınsamaz.
:::

## Ortalamada yakınsama

::: definition def:pexp-convergence-mean (Ortalamada yakınsama)
$p \ge 1$ olsun. $X_1, X_2, \ldots$ ve $X$, aynı olasılık uzayında tanımlı, $p$ mertebesinden sonlu momentleri olan rastgele değişkenler olsun. Şu koşul sağlandığında $L^p$'de ya da $p$ mertebesinden ortalamada $X_n \to X$ olur:
$$ \mathbb{E}|X_n - X|^p \to 0 . $$
$p = 1$ için buna **ortalamada yakınsama** (convergence in mean), $p = 2$ için kareler ortalamasında yakınsama denir.
:::

N6'nın diliyle bu, olasılık uzayının $L^p$ uzayının normunda yakınsamadır. Bir olasılık uzayında türler sıralıdır: Lyapunov eşitsizliğine (@prop:pexp-lyapunov) göre, $L^p$ içinde yakınsama her $q < p$ için $L^q$ içinde yakınsamayı verir.

Dört tür tek bir diyagramda buluşur. @fig:pexp-modes içindeki resim bu diyagramı, her geri dönüş yolunun koşuluyla ve bu koşulun gerekli olduğunu gösteren karşı örnekle birlikte gösterir.

::: figure fig:pexp-modes {fig=p3-pexp-modes width=1.0}
Yakınsama türleri. Düz bir ok, @thm:pexp-modes teoreminin bir gerektirmesidir. Okun notu, okun ne zaman tersine çevrilebileceğini söyler ve ters okun genel olarak geçersiz olduğunu gösteren, @ex:pexp-four-sequences örneğindeki diziyi belirtir. Hemen hemen kesin yakınsama ile $L^p$ içinde yakınsama arasındaki kesikli oklar her iki yönde de geçersizdir.
:::

::: theorem thm:pexp-modes (Yakınsama türleri)
$X_1, X_2, \ldots$ ve $X$ aynı olasılık uzayında rastgele değişkenler olsun ve $p \ge 1$ olsun.

1. $X_n$ hemen hemen kesin olarak $X$'e yakınsıyorsa olasılıkta da $X$'e yakınsar.
2. $X_n$, $L^p$'de $X$'e yakınsıyorsa olasılıkta da $X$'e yakınsar.
3. $X_n$ olasılıkta $X$'e yakınsıyorsa dağılımda da $X$'e yakınsar.
4. $X_n$ olasılıkta $X$'e yakınsıyorsa bir alt dizisi hemen hemen kesin yakınsar.
5. $X_n$ olasılıkta $X$'e yakınsıyorsa ve $(|X_n|^p)$ düzgün integrallenebilirse $X_n$, $L^p$'de $X$'e yakınsar.
6. Bir $c$ sabiti için $X_n$ dağılımda $c$'ye yakınsıyorsa olasılıkta da $c$'ye yakınsar.

Genel olarak başka hiçbir gerektirme geçerli değildir. Sivri uçlar hemen hemen kesin yakınsar ama $L^1$'de yakınsamaz. Daktilo her $L^p$ içinde yakınsar ama hemen hemen kesin yakınsamaz. Ters çevirme dizisi dağılımda yakınsar ama olasılıkta yakınsamaz.
:::

::: proof
Madde 1, P1, @prop:as-implies-probability önermesidir; madde 3 de @prop:lln-probability-implies-distribution önermesidir. Madde 2 için $|X_n - X|^p$ üzerine uygulanan Markov eşitsizliği şunu verir:
$$ \mathbb{P}(|X_n - X| > \varepsilon) \le \frac{\mathbb{E}|X_n - X|^p}{\varepsilon^p} \to 0 . $$
Madde 4, aşağıdaki @prop:pexp-subsequence önermesidir.

Madde 5 için önce $p = 1$ alalım: bu, Vitali teoremidir (@thm:pexp-vitali). $p > 1$ için $Y_n = |X_n - X|^p$ koyalım. O zaman $Y_n$ olasılıkta $0$'a yakınsar. Bir alt dizi boyunca $X_{n_k} \to X$ hemen hemen kesin olur, dolayısıyla @thm:pexp-vitali ispatındaki gibi Fatou lemmasıyla $|X|^p$ integrallenebilirdir. $x \mapsto x^p$ dışbükey olduğundan $Y_n \le 2^{p - 1}(|X_n|^p + |X|^p)$ olur. Bu yüzden @prop:pexp-ui-forms önermesinin madde 2'si gereğince $(Y_n)$ ailesi düzgün integrallenebilirdir. Vitali teoremi $\mathbb{E}[Y_n] \to 0$ verir.

Madde 6 için $\varepsilon > 0$ olsun. $c$ sabitinin dağılım fonksiyonu $c - \varepsilon$ ve $c + \varepsilon$ noktalarında süreklidir, bu yüzden şu eşitsizlik geçerlidir:
$$ \mathbb{P}(|X_n - c| > \varepsilon) \le F_n(c - \varepsilon) + 1 - F_n(c + \varepsilon) \to 0 + 1 - 1 = 0 . $$

Karşı örnekler: sivri uçlarda $\mathbb{E}|X_n| = 1$ olur ve bunlar hemen hemen kesin olarak $0$'a yakınsar. Daktilo için $\mathbb{E}|X_n|^p = 2^{-k} \to 0$ olur. Her nokta, $2^k \le n < 2^{k + 1}$ bloklarının her birinde bir kez vurulur, bu yüzden hiçbir $\omega$ için $X_n(\omega)$ yakınsamaz. Ters çevirme dizisinde $|X_n - X| = 1$ olur ve $X_n$ değişkeninin dağılımı $X$ ile aynıdır.
:::

@fig:pexp-typewriter içindeki resim daktiloyu, örnek uzayın $n$'ye karşı bir resmi olarak gösterir. Kesikli çizgi bir $\omega$ örnek noktasıdır ve her blokta bir çubukla kesişir.

::: figure fig:pexp-typewriter {fig=p3-pexp-typewriter width=1.0}
$n = 1, \ldots, 63$ için daktilo dizisi. Sütun $n$, $X_n = 1$ olan $\omega$ aralığıdır ve $2^k \le n < 2^{k + 1}$ için uzunluğu $2^{-k}$'dir. Aralıklar her blokta $[0, 1)$ aralığını bir kez tarar. $\omega = 0.3$ noktası (kesikli) altı bloğun her birinde bir kez, noktalarda vurulur. Bu yüzden sonsuz çok $n$ için $X_n(0.3) = 1$ olur.
:::

@ex:pexp-four-sequences örneğindeki simülasyon aşağıdaki algoritmayı izler. Yalnızca her $X_n$'nin dağılımını değil, bütün yolları gerektirir, çünkü hemen hemen kesin yakınsama yolların bir özelliğidir.

::: algorithm alg:pexp-modes (Yakınsama türlerini simüle edin)
Girdi: bir $n \mapsto X_n(\omega)$ yolunu ve limiti $X(\omega)$'yı çekmenin bir yolu, bir $n$ indeksi, $m$ yol sayısı ve bir $\varepsilon$ toleransı.

1. Üç sayacı $0$ yapın: uzak, ortalama ve oturmuş.
2. $m$ kez yineleyin: bir yol çekin. $d = |X_n(\omega) - X(\omega)|$ olsun. $d$'yi ortalamaya ekleyin ve $d > \varepsilon$ ise uzak sayacına $1$ ekleyin. $n$'den $4n$'ye kadar her $k$ için $|X_k(\omega) - X(\omega)| \le \varepsilon$ ise oturmuş sayacına $1$ ekleyin.
3. uzak$/m$, ortalama$/m$ ve oturmuş$/m$ değerlerini döndürün. Bunlar sırasıyla $\mathbb{P}(|X_n - X| > \varepsilon)$, $\mathbb{E}|X_n - X|$ ve yolun $[n, 4n]$ üzerinde yakın kalma olasılığının kestirimleridir.
:::

```go file=examples/P3/integrability/integrability.go region=modes
var st ModeStats
for range m {
    x := md.Path(rng)
    lim := 0.0
    if md.Name == "flip" {
        lim = 1 - x(1) // the coin x itself
    }
    d := math.Abs(x(n) - lim)
    st.Mean += d
    if d > eps {
        st.Far++
    }
    settled := true
    for k := n; k <= 4*n && settled; k++ {
        settled = math.Abs(x(k)-lim) <= eps
    }
    if settled {
        st.Settled++
    }
}
fm := float64(m)
return ModeStats{st.Far / fm, st.Mean / fm, st.Settled / fm}
```

Oturmuş sütunu dikkat ister. $[n, 4n]$ penceresi sonludur, hemen hemen kesin yakınsama ise bütün $k \ge n$ ile ilgilidir. Bağımsız göstergeler için, $n \le k \le 4n$ olan hiçbir $X_k$'nin $1$ olmama olasılığı şudur:
$$ \prod_{k = n}^{4n} \Big(1 - \frac1k\Big) = \frac{n - 1}{4n} , $$
bu, teleskopik bir çarpımdır; değeri $n = 16$ için $0.2344$, $n = 256$ için $0.2490$'dır ve simülasyon değerlerine yakındır. $[n, N]$ penceresinde çarpım $(n - 1)/N$ olur ve $N \to \infty$ iken $0$'a yakınsar. Yani hemen hemen her yolda her indeksten sonra bir $1$ vardır ve dizi hemen hemen kesin yakınsamaz. Bölüm 3 bunu Borel ve Cantelli'nin ikinci lemmasıyla ispatlar.

## Alt diziler

Olasılıkta yakınsama hemen hemen kesin yakınsamayı vermez, ama bir alt dizi boyunca verir. İspat, alt diziyi Borel ve Cantelli'nin birinci lemması uygulanacak kadar hızlı seçer (N6, @prop:mct-borel-cantelli). N6 aynı sonucu ölçüde yakınsaklık için ispatlar (@prop:lsp-riesz-subsequence).

::: proposition prop:pexp-subsequence (Bir alt dizi hemen hemen kesin yakınsar)
1. $X_n$ olasılıkta $X$'e yakınsıyorsa, $X_{n_k}$ hemen hemen kesin olarak $X$'e yakınsayacak şekilde $n_1 < n_2 < \cdots$ indeksleri vardır.
2. $X_n$, ancak ve ancak $(X_n)$ dizisinin her alt dizisinin hemen hemen kesin olarak $X$'e yakınsayan bir alt dizisi varsa olasılıkta $X$'e yakınsar.
:::

::: proof
1. $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) < 2^{-k}$ olacak şekilde $n_k > n_{k - 1}$ seçin. Bu olasılıkların toplamı sonludur, bu yüzden Borel ve Cantelli lemmasına göre olaylardan yalnızca sonlu çoğu hemen hemen kesin olarak gerçekleşir. Olasılığı $1$ olan bu olay üzerinde yeterince büyük her $k$ için $|X_{n_k} - X| \le 2^{-k}$ olur, dolayısıyla $X_{n_k} \to X$.

2. $X_n$ olasılıkta $X$'e yakınsıyorsa her alt dizi de öyledir ve ona madde 1 uygulanır. Tersine, $X_n$ olasılıkta $X$'e yakınsamasın. O zaman bir $\varepsilon > 0$, bir $\eta > 0$ ve her $j$ için $\mathbb{P}(|X_{n_j} - X| > \varepsilon) \ge \eta$ olan bir alt dizi vardır. Bunun bir alt dizisi hemen hemen kesin yakınsar, dolayısıyla @thm:pexp-modes teoreminin madde 1'i gereğince olasılıkta da yakınsar. Bu, $\eta$ sınırıyla çelişir.
:::

Daktilo için $n_k = 2^k$ alt dizisi $[0, 2^{-k})$ aralıklarını verir ve $2^{-k} \le \omega$ olur olmaz $X_{2^k}(\omega) = 0$ olur. Yani her $\omega > 0$ için $X_{2^k} \to 0$.

Madde 2, bir metrik uzaydaki her yakınsamanın sahip olduğu bir özelliktir: her alt dizinin $x$'e yakınsayan bir alt dizisi daha varsa dizi $x$'e yakınsar. Gerçekten de olasılıkta yakınsama bir uzaklıktan gelir.

::: proposition prop:pexp-metric-probability (Olasılıkta yakınsama için bir uzaklık)
$X$ ve $Y$ rastgele değişkenleri için $d(X, Y) = \mathbb{E}\big[\min(|X - Y|, 1)\big]$ koyun. Hemen hemen kesin eşit olan değişkenleri özdeş sayarsak $d$, rastgele değişkenler üzerinde bir uzaklıktır ve $X_n$, ancak ve ancak $d(X_n, X) \to 0$ ise olasılıkta $X$'e yakınsar.
:::

::: proof
$t \mapsto \min(t, 1)$ fonksiyonu $[0, \infty)$ üzerinde azalmayan ve alt toplamsaldır, bu yüzden $\min(|X - Z|, 1) \le \min(|X - Y|, 1) + \min(|Y - Z|, 1)$ olur ve üçgen eşitsizliği ortalamalar alınarak çıkar. $d(X, Y) = 0$ ise $X = Y$ hemen hemen kesin olur. $0 < \varepsilon < 1$ için
$$ \varepsilon \, \mathbb{P}(|X - Y| > \varepsilon) \le d(X, Y) \le \varepsilon + \mathbb{P}(|X - Y| > \varepsilon) . $$
Soldaki eşitsizlik $\min(|X - Y|, 1)$ için Markov eşitsizliğidir. Sağdaki eşitsizlik ortalamayı $\{|X - Y| > \varepsilon\}$ olayı üzerinde böler. Denkliğin her iki yönü de buradan çıkar.
:::

Hemen hemen kesin yakınsama için böyle bir uzaklık yoktur. Bir metrik uzayda, her alt dizinin aynı limitli bir alt dizisi daha varsa dizi yakınsar. Bu yüzden @prop:pexp-subsequence önermesinin madde 2'si gereğince, böyle bir uzaklık daktiloyu hemen hemen kesin olarak $0$'a yakınsatırdı. Ayrıntılar için @exr:pexp-metric-probability alıştırmasına bakın.

::: pitfall pit:pexp-flip (Dağılımda yakınsama değerlerle ilgili değildir)
$X_n = 1 - X$ ters çevirme dizisinin dağılımı her $n$ için $X$ ile aynıdır, bu yüzden dağılımda $X$'e yakınsar. Aynı zamanda $1 - X$'e ve herhangi bir uzaydaki her diğer hilesiz madenî paraya da yakınsar. Dağılımdaki limit bir dağılımdır, bir rastgele değişken değildir. Yalnızca @thm:pexp-modes teoreminin madde 6'sı geri döner, o da yalnızca bir sabite.
:::

::: check chk:pexp-modes
1. $X_n = \sqrt{n} \, \mathbf{1}\{U < 1/n\}$ olsun. $X_n \to 0$ dört türün hangisinde geçerlidir? $L^1$ ve $L^2$ için kontrol edin.
2. Daktilo için her $\omega > 0$ noktasında $X_{2^k} \to 0$ olur. $\omega = 0$ noktasında ne olur? Her $\omega \in [0, 1)$ noktasında $0$'a yakınsayan bir alt dizi bulun.
3. Sivri uçlar için $d(X_n, 0)$ değerini, @prop:pexp-metric-probability önermesindeki $d$ ile hesaplayın.
:::

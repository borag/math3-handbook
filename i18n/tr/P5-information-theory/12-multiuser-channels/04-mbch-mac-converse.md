---
title: Karşıt ve üç bölge
source: content/P5-information-theory/12-multiuser-channels/04-mbch-mac-converse.md
source_hash: "bfdd6d0b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Akıllıca seçilmiş bir kod çifti $\mathcal{R}$ kümesinin dışına çıkabilir mi? Tek gönderici için bu soruyu Fano eşitsizliği kapatmıştı. Burada, bir beşgenin her kenarı için bir tane olmak üzere, üç sınır verir. Yeni nokta, her yer için bir tane olan $n$ beşgenle ne yapılacağıdır.

::: theorem thm:mbch-mac-converse (İki gönderici için karşıt) {lean="none: not in Mathlib"}
İki göndericili ayrık belleksiz bir kanal için bir $(n, M_1, M_2)$ kodunun ortalama hatası $e$ olsun ve $R_j = \frac1n \log M_j$ olsun. O zaman koordinatları
$$ r_j = \max\Big( (1 - e) R_j - \frac1n , \; 0 \Big) , \qquad j = 1, 2 , $$ {#eq:mbch-converse-point}
olan nokta $\mathcal{R}$'dedir. Demek ki kapasite bölgesi $\mathcal{R}$'dir.
:::

::: proof
$X_{1i}$ ve $X_{2i}$, iki kelimenin $i$ yerindeki harfleri olsun. Bunlar $m_1$'in ve $m_2$'nin fonksiyonlarıdır. Mesajlar bağımsızdır, demek ki $X_{1i}$ ve $X_{2i}$ bağımsızdır. $a_i$, $b_i$, $c_i$, bu iki girdi için @eq:mbch-three-bounds içindeki üç sayı olsun.

*$m_1$ için sınır.* Mesajlar bağımsızdır ve düzgün dağılır, demek ki $\log M_1 = H(m_1) = H(m_1 \mid m_2)$'dir. Çift doğru çözülürse $m_1$ de doğru çözülür. Fano eşitsizliği (@thm:cnvs-fano) ve @thm:entr-conditioning, $H(m_1 \mid Y^n, m_2) \le H(m_1 \mid Y^n) \le 1 + e \log M_1$ verir. Bu, $M_1 = 1$ için de geçerlidir, çünkü sol taraf 0'dır. Buradan
$$ (1 - e) \log M_1 - 1 \le I(m_1; Y^n \mid m_2) = H(Y^n \mid m_2) - H(Y^n \mid m_1, m_2) . $$ {#eq:mbch-fano-one}
İki entropide de zincir kuralını (@thm:entr-chain-rule) kullanın. Birincisinde $i$ yerinin terimi $H(Y_i \mid Y^{i-1}, m_2)$'dir. $X_{2i}$ harfi $m_2$'nin bir fonksiyonudur, demek ki bu terim en çok $H(Y_i \mid X_{2i})$'dir. İkincisinde terim $H(Y_i \mid Y^{i-1}, m_1, m_2) = H(Y_i \mid X_{1i}, X_{2i})$'dir, çünkü kanalın belleği yoktur. Demek ki
$$ (1 - e) \log M_1 - 1 \le \sum_{i=1}^n I(X_{1i}; Y_i \mid X_{2i}) = \sum_{i=1}^n a_i . $$ {#eq:mbch-converse-one}

*Öteki iki sınır.* Rolleri değiştirince $(1 - e) \log M_2 - 1 \le \sum_i b_i$ elde ederiz. $(m_1, m_2)$ çifti için Fano eşitsizliği ve aynı adımların koşulsuz biçimi şunu verir:
$$ (1 - e) \log (M_1 M_2) - 1 \le I(m_1, m_2; Y^n) \le \sum_{i=1}^n I(X_{1i}, X_{2i}; Y_i) = \sum_{i=1}^n c_i . $$ {#eq:mbch-converse-sum}

*$n$ beşgenden tek bir noktaya.* $a$, $b$ ve $c$; $a_i$'lerin, $b_i$'lerin ve $c_i$'lerin ortalamaları olsun. Her üçlü sağladığı için bunlar da $\max(a, b) \le c \le a + b$ sağlar. $(r_1, r_2)$'nin $\mathcal{P}(a, b, c)$'de olduğunu gösteriyoruz. @eq:mbch-converse-one gereğince $r_1 \le a$ ve aynı biçimde $r_2 \le b$'dir. $r_1$ ve $r_2$ pozitifse $r_1 + r_2 \le \frac1n (1 - e) \log(M_1 M_2) - \frac2n < c$'dir. Biri 0 ise $r_1 + r_2 \le \max(a, b) \le c$'dir. @lem:mbch-pentagon, madde 3 gereğince nokta, $n$ beşgenin $n$ noktasının, hepsinin ağırlığı $\frac1n$ olan bir ortalamasıdır. Demek ki $\mathcal{R}$ dışbükey örtüsündedir.

*Bölge.* $(R_1, R_2)$, $e_n \to 0$ hatalarıyla ulaşılabilir olsun. @eq:mbch-converse-point içinde kodların oranlarını $R_1$ ve $R_2$'ye indirebiliriz, çünkü $\mathcal{R}$ her noktasıyla birlikte bu nokta ile eksenler arasındaki dikdörtgeni içerir. Her beşgen bunu yapar; beşgenlerin noktalarının bir ortalaması için de bütün bu noktaların koordinatları aynı çarpanlarla ölçeklenir. Noktalar $(R_1, R_2)$'ye yakınsar ve $\mathcal{R}$, @prop:mbch-region-compact gereğince kapalıdır. Demek ki $(R_1, R_2) \in \mathcal{R}$'dir. @thm:mbch-mac-coding ile birlikte bu, bölgenin $\mathcal{R}$ olduğunu ispatlar.
:::

İspat, hangi girdi dağılımlarının en iyi olduğunu hiç sormaz. Her yerin kendi beşgeni vardır ve örtü bunları toplar. Bunu tek göndericiyle karşılaştırın: orada içbükey $I(p, W)$ fonksiyonu, $n$ dağılımın yerine tek bir ortalama dağılım koymamızı sağlıyordu. Çarpım dağılımlarının bir ortalaması genel olarak bir çarpım dağılımı değildir, bu yüzden iki gönderici için bu yol kapalıdır. Zaman paylaşımı cevapta kalmak zorundadır.

## Üç bölge

::: example ex:mbch-adder-region (Toplayıcı)
$Y = X_1 + X_2$ için @fig:mbch-pentagon içindeki beşgenin bütün bölge olduğunu iddia ediyoruz. Her zaman $a \le H(X_1) \le 1$ ve $b \le 1$'dir. Bağımsız bitler için $H(Y) \le 1.5$ olduğunu göstermek kalır.

$\alpha$ ve $\beta$, 1 harfinin olasılıkları, $r = \frac12 (\alpha + \beta)$ ve $s = \alpha + \beta - 2 \alpha \beta$, 1 toplamının olasılığı olsun. $0 < r < 1$ için $Y$'nin dağılımını, Gibbs eşitsizliğinde (@lem:entr-gibbs), $\big( (1 - r)^2, \, 2 r (1 - r), \, r^2 \big)$ dağılımıyla karşılaştırın. $Y$'nin ortalaması $2r$'dir ve terimlerin toplamı şunu verir:
$$ H(Y) \le 2 h(r) - s . $$
Ayrıca $\alpha \beta \le r^2$'dir, demek ki $s \ge 2r - 2r^2$'dir. Buradan $H(Y) \le f(r) = 2 h(r) - 2 r (1 - r)$'dir. İkinci türev olan $4 - \frac{2}{r (1 - r) \ln 2}$ en çok $4 - \frac8{\ln 2} < 0$'dır ve $f(r) = f(1 - r)$'dir. Demek ki $f$ en büyük değerini $r = \frac12$'de alır ve bu değer $2 - \frac12 = 1.5$'tir. $r = 0$ ve $r = 1$ için $H(Y) = 0$'dır.
:::

::: example ex:mbch-product (İki bitin çarpımı)
$Y = X_1 X_2$ olsun. Çıktı bir bittir, demek ki $c \le 1$'dir ve her beşgen $r_1 + r_2 \le 1$ üçgenindedir. Bir gönderici her zaman 1 gönderirse öteki her adımda bir bit gönderebilir. Demek ki $(1, 0)$ ve $(0, 1)$, $\mathcal{R}$'dedir ve $\mathcal{R}$ bu üçgendir. Sırayla konuşmak burada öteki her plan kadar iyidir.

Bu, başka hiçbir şeyin işe yaramadığı anlamına gelmez. $\alpha = \beta = \sqrt{1/2} = 0.707$ için çıktı hilesiz bir bittir. Sınırlar $a = b = 0.617$ ve $c = 1$'dir. Demek ki rastgele kodlarla, iki gönderici de her zaman konuşurken, iki oran da $\frac12$'ye istediğimiz kadar yakın olabilir.
:::

::: example ex:mbch-erasure-region (Karşılaşmayan iki gönderici)
@ex:mbch-two-erasures içinde sınırlar $a = 0.7 \, H(X_1)$ ve $b = 0.5 \, H(X_2)$'dir. Demek ki bölge, kenarları 0.7 ve 0.5, yani iki kapasite olan dikdörtgendir. Hiçbir gönderici ötekini rahatsız etmez.
:::

Bir bilgisayar böyle bölgeleri çizebilir. Bir ızgara üzerindeki her dağılım çifti için beş köşeyi bulur, sonra bütün köşelerin dışbükey örtüsünü alır. Aşağıdaki fonksiyon, bir dağılım çiftinin üç sınırını hesaplar. Geri kalanı `examples/P5/networks/` içindedir.

```go file=examples/P5/networks/networks.go region=bounds
// Bounds returns the numbers a, b and c of the channel w for independent
// inputs with the laws p1 and p2. Here w[x1][x2][y] is the chance of y.
func Bounds(w [][][]float64, p1, p2 []float64) (a, b, c float64) {
    size := len(w[0][0])
    out := make([]float64, size) // the law of Y
    given2 := make([][]float64, len(p2))
    for x2 := range p2 {
        given2[x2] = make([]float64, size)
    }
    var h1, h2, h12 float64 // H(Y|X1), H(Y|X2), H(Y|X1,X2)
    for x1, q1 := range p1 {
        given1 := make([]float64, size)
        for x2, q2 := range p2 {
            for y, v := range w[x1][x2] {
                given1[y] += q2 * v
                given2[x2][y] += q1 * v
                out[y] += q1 * q2 * v
            }
            h12 += q1 * q2 * Entropy(w[x1][x2])
        }
        h1 += q1 * Entropy(given1)
    }
    for x2, q2 := range p2 {
        h2 += q2 * Entropy(given2[x2])
    }
    return h2 - h12, h1 - h12, Entropy(out) - h12
}
```

Adımları 0.01 olan bir ızgarada toplayıcı ve @ex:mbch-clash kanalı için örtüler yukarıdaki sonuçlarla uyuşur. Başka bir kanal için böyle bir örtü bölgenin yalnızca bir parçasını gösterir, çünkü bütün noktaları ulaşılabilirdir.

::: check chk:mbch-mac-converse
1. @eq:mbch-converse-one ispatı kanalın belleksiz olduğunu hangi yerde kullanır?
2. İki bitin çarpımı için bir kodda $n = 100$, $e = 0.01$ ve $M_1 = M_2$'dir. Bütün $c_i \le 1$ ise @eq:mbch-converse-sum, $R_1$ hakkında ne der?
3. İki yönlü bir telsizde iki gönderici de $i$ harfini seçmeden önce $Y^{i-1}$ çıktısını duyar. İspatın hangi cümlesi geçerli olmaz?
4. Toplayıcı için $\alpha = \beta = 0.1$ olsun. $H(Y)$'yi $2 h(r) - s$ sınırıyla karşılaştırın.
:::

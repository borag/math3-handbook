---
title: "İki desteli karma"
source: content/P4-stochastic-processes/04-mixing-first-look/05-mixt-riffle.md
source_hash: "d1dccf6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir iki desteli karma desteyi iki pakete keser ve onları birbirinin içine düşürür. Her sonucun ne kadar olası olduğunu söyleyen bir modele ihtiyacımız var. Kullanılan model Edgar Gilbert ve Claude Shannon tarafından ve onlardan bağımsız olarak Jim Reeds tarafından önerildi [@levin2017].

::: definition def:mixt-riffle (İki desteli karma)
$n$ kartın bir **iki desteli karma**sı (riffle shuffle), yeni destenin her yerine, bağımsız olarak, hilesiz bir bit verir. Bitlerin $M$ tanesi $0$ ise eski destenin en üstteki $M$ kartı birinci pakettir. Bunlar biti $0$ olan yerlere gider ve öteki $n - M$ kart biti $1$ olan yerlere gider. Her paketin içinde sıra değişmez.
:::

::: lean def:mixt-riffle
:::

Demek ki üst paketin büyüklüğü, parametreleri $n$ ve $\frac12$ olan binom dağılımına sahiptir ve bu büyüklük verildiğinde paketleri iç içe geçirmenin bütün yolları eşit olasılıklıdır (@fig:mixt-riffle). $2^n$ bit listesinin her birinin olasılığı $2^{-n}$'dir. $n!$ sıra üzerindeki zincir indirgenemezdir, çünkü tek bir karma herhangi iki komşunun yerini değiştirip geri kalanını olduğu gibi bırakabilir. Aperiyodiktir, çünkü $0 \cdots 0 1 \cdots 1$ bitleri hiçbir şeyi değiştirmez. Permütasyonlar grubu üzerinde rastgele bir yürüyüştür, dolayısıyla düzgün dağılım durağandır.

::: figure fig:mixt-riffle {fig=p4-mixt-riffle width=1.0}
8 kartın, bitleri $0, 1, 0, 0, 1, 1, 0, 1$ olan bir iki desteli karması. 1'den 4'e kadar olan kartlar biti $0$ olan yerlere, 5'ten 8'e kadar olan kartlar biti $1$ olan yerlere gider. Aşağıdan yukarıya okunduğunda resim ters karmadır.
:::

## Ters karma

Bir iki desteli karmanın tersini izlemek daha kolaydır. Destenin her kartına hilesiz bir bit verin, biti $0$ olan kartları üste taşıyın ve iki grubun içindeki sırayı koruyun. Bu, aynı bit listesiyle iki desteli karmayı geri alır. Ters karma farklı bir zincirdir, ama aynı hızla karışır.

::: lemma lem:mixt-inverse (Bir karma ve tersi) {lean="none: this library has not stated the law of the inverse of a product of steps yet"}
$g_1, g_2, \ldots$ aynı dağılımlı, bağımsız rastgele permütasyonlar olsun. O zaman her $t$ için $g_1 g_2 \cdots g_t$ ve $g_1^{-1} g_2^{-1} \cdots g_t^{-1}$ çarpımlarının permütasyonlar üzerindeki düzgün dağılıma toplam varyasyon uzaklığı aynıdır; ayrılma uzaklıkları da aynıdır.
:::

::: proof
İkinci çarpım $h = g_t \cdots g_2 g_1$'in tersidir. $g_i$'ler bağımsız ve aynı dağılımlı olduğundan $h$'nin dağılımı $g_1 g_2 \cdots g_t$'ninkidir. Demek ki ikinci çarpımın dağılımı $(g_1 \cdots g_t)^{-1}$'inkidir. $g \mapsto g^{-1}$ dönüşümü $n!$ permütasyonun birebir örten bir dönüşümüdür. Toplam varyasyon uzaklığının $|\mu(g) - \frac{1}{n!}|$ terimlerinin ve ayrılmanın $n! \, \mu(g)$ oranlarının sırasını değiştirir. Demek ki iki uzaklık da değişmez.
:::

Bir karma desteye, yerlerin rastgele bir permütasyonunu uygular. $t$ karmadan sonra deste, aynı dağılımlı $t$ bağımsız permütasyonun bir çarpımıyla hareket ettirilmiş ilk destedir. Hangi sırayla çarptığımızın dağılım için önemi yoktur. Başka bir başlangıçtan çarpımlar sabit tutulan bir permütasyonla çarpılır ve bu da birebir örten bir dönüşümdür. Demek ki $d(t)$ ve $s(t)$, iki desteli karma için de tersi için de, lemmadaki uzaklıklardır.

::: proposition prop:mixt-riffle-sst ($n$ kartın iki desteli karmaları) {lean="none: the proof needs the full mixing bound by a strong stationary time, which is not in Lean yet"}
Bir kartın $1, \ldots, t$ ters karmalarında aldığı bitleri $t$ uzunluğunda bir dizgi olarak yazın. $\tau$, $n$ dizginin birbirinden farklı olduğu ilk an olsun. O zaman $\tau$, ters karma için bir güçlü durağanlık zamanıdır. İki desteli karma için ve tersi için, $n \ge 2$ iken
$$ d(t) \le s(t) = \mathbb{P}(\tau > t) = 1 - \prod_{k = 1}^{n - 1} \Big( 1 - \frac{k}{2^t} \Big)^+ \le \binom n2 2^{-t} . $$
:::

::: proof
Plan: ters karmalar kartları dizgilerine göre sıralar ve rastgele dizgiler desteyi rastgele sıralar.

*Deste sıralanmıştır.* $t$ ters karmadan sonra kartlar dizgilerine göre sıralanmıştır; burada önce son bit, sonra sondan bir önceki bit karşılaştırılır ve böyle devam edilir. Dizgileri eşit olan kartlar ilk sıralarındadır. Bu tümevarımla çıkar: $t$. karma, son biti $0$ olan kartları öne koyar ve her grubun içinde, önceki bitlerin verdiği sırayı korur.

*Bir güçlü durağanlık zamanı.* $t$ adımdan sonraki dizgiler, $\{0, 1\}^t$'nin düzgün dağılımlı, bağımsız $n$ elemanıdır. Kartlar arasında dizgilerin yerlerini sabit tutulan bir permütasyonla değiştirelim. Bu, onların ortak dağılımını değiştirmez. Yalnızca dizgilerin $t$'de farklı olup daha önce farklı olmadığını soran $\{\tau = t\}$ olayını da değiştirmez. Bu olay üzerinde destenin sırasına dizgiler karar verir ve onların yerlerini değiştirmek kartların yerlerini aynı biçimde değiştirir. Demek ki $\{\tau = t\}$ üzerinde $n!$ sıranın hepsinin olasılığı aynıdır. Bu, bitlerin filtrasyonu için, @eq:mixt-sst koşuludur. Aşağıdaki sınır gereğince, $t \to \infty$ iken bütün dizgilerin farklı olması olasılığı 1'e yakınsar. Demek ki $\tau$ hemen hemen kesin olarak sonludur.

*Kuyruk olasılığı.* İlk $k$ dizginin farklı olduğu verildiğinde, sonraki dizgi onlardan $1 - \frac{k}{2^t}$ olasılıkla farklıdır. Bu, $2^t$ günlü, D1'deki doğum günü problemidir (@prop:birthday). Çarpım, dizgilerin farklı olması olasılığıdır ve $2^t < n$ ise $0$'dır. $\binom n2$ kart çifti vardır ve her birinin dizgileri $2^{-t}$ olasılıkla eşittir, dolayısıyla birleşim sınırı son eşitsizliği verir.

*Ayrılmada eşitlik.* @thm:mixt-sst-bound gereğince $s(t) \le \mathbb{P}(\tau > t)$'dir. Karşıtı için sırası ters çevrilmiş desteye bakın. Dizgileri eşit olan kartlar ilk sıralarındadır, dolayısıyla ters çevrilmiş deste $n$ farklı dizgi gerektirir. @eq:mixt-after-tau gereğince olasılığı $\mathbb{P}(\tau \le t) \frac{1}{n!}$'dir. Demek ki düzgün dağılıma oranı tam olarak $\mathbb{P}(\tau \le t)$'dir ve $s(t) \ge \mathbb{P}(\tau > t)$'dir. @lem:mixt-inverse gereğince iki zincirin uzaklıkları aynıdır.
:::

$n = 52$ için $1326$ çift vardır. $1326 \cdot 2^{-t}$ sınırı $t = 12$ için $0.324$, $t = 13$ için $0.162$'dir. Demek ki 13 karma uzaklığı $\frac14$'ün altına indirir. Kesin çarpım $0.278$ ve $0.150$ verir ve bu yanıtı değiştirmez. Genel olarak sınır $t \ge 2 \log_2 n + \log_2 \frac{1}{2 \varepsilon}$ için en çok $\varepsilon$'dur.

Önerme gereğince 13, $s(t) \le \frac14$ olan ilk $t$'dir de. Demek ki ayrılmada deste 13 karmanın hepsine ihtiyaç duyar: 10 karmadan sonra ters çevrilmiş destenin olasılığı hâlâ adil olasılığının yalnızca $0.27$ katıdır. Toplam varyasyonda Kısım 4.1'deki tablo 8 der. 8 karmadan sonra olasılığı çok fazla düşük olan nadir sıraların birlikte ağırlığı azdır.

## Yükselen dizileri saymak

İlk dört karma neden hiçbir şey yapmıyor gibi görünür? Bir destenin bir yükselen dizisi, yukarıdan aşağıya bu sırada duran, yan yana olmaları gerekmeyen $a, a + 1, \ldots, b$ kartlarının en uzun bir dizisidir. @fig:mixt-riffle içindeki $1, 5, 2, 3, 6, 7, 4, 8$ destesinin iki tane vardır: $1, 2, 3, 4$ ve $5, 6, 7, 8$. Her sıranın bir ya da daha çok yükselen dizisi vardır ve bunlar kartları bölüştürür.

Tek bir iki desteli karma yükselen dizilerin sayısını en çok ikiye katlar, çünkü her birini en çok iki parçaya keser. Demek ki 4 karmadan sonra en çok 16 tane vardır. Ama 52 kartlık düzgün dağılımlı bir destede $c$ ve $c + 1$ sayıları $\frac12$ olasılıkla ters sıradadır, dolayısıyla ortalama $26.5$ yükselen dizi vardır. En çok 16 tane olan sıraların payı $4.67 \cdot 10^{-7}$'dir. Dolayısıyla $d(4) > 0.999999$'dur. Yükselen dizilerin sayısı, karmaların ne yaptığının tam bir kaydıdır:

::: proposition prop:mixt-bayer-diaconis (Bayer ve Diaconis) {lean="none: the Bayer-Diaconis formula needs the count of orders by rising sequences, a long combinatorial proof that is not in Lean yet"}
$n$ kartın $k$ iki desteli karmasından sonra, $r$ yükselen dizisi olan her sıranın olasılığı şudur:
$$ \frac{1}{2^{nk}} \binom{2^k + n - r}{n} . $$
$a(n, r)$, $n$ kartın $r$ yükselen dizisi olan sıralarının sayısı ise
$$ d(k) = \frac12 \sum_{r = 1}^{n} a(n, r) \, \Big| \frac{1}{2^{nk}} \binom{2^k + n - r}{n} - \frac{1}{n!} \Big| . $$ {#eq:mixt-bd-distance}
:::

Bu sonucu ispatsız veriyoruz. Bayer ve Diaconis'in makalesinin ana teoremidir [@bayerdiaconis1992]. Levin, Peres ve Wilmer'in kitabında Alıştırma 8.10 ve Açıklama 8.14 olarak bulunur [@levin2017]. @exr:mixt-bayer-diaconis, ters karmayla kısa bir ispatı adım adım yaptırır. $n = 3$ ve tek bir karma için formül, ilk sıra için $\frac{4}{8}$, iki yükselen dizisi olan dört sıranın her biri için $\frac18$ verir. Ters çevrilmiş sıranın olasılığı $0$'dır. Bunların toplamı 1'dir ve $d(1) = \frac12 (\frac13 + 4 \cdot \frac1{24} + \frac16) = \frac13$'tür.

$a(n, r)$ sayıları kısa bir indirgeme bağıntısını sağlar. $n - 1$ kartlık bir deste alın ve en alta, 1'den $n$'ye kadar herhangi bir $c$ sayısını taşıyan yeni bir kart koyun. Sayısı en az $c$ olan eski kartların sayısı bir artar. $c$'nin bazı değerleri için bu bir yükselen dizi daha verir, ötekiler için sayı aynı kalır. @exr:mixt-eulerian alıştırmasındaki sayım şunu verir:
$$ a(n, r) = r \, a(n - 1, r) + (n - r + 1) \, a(n - 1, r - 1) . $$ {#eq:mixt-eulerian}

::: algorithm alg:mixt-riffle ($k$ iki desteli karmadan sonraki kesin uzaklık)
@eq:mixt-bd-distance toplamının yalnızca $n$ terimi vardır. Terimleri çok büyük ve çok küçük sayıların çarpımlarıdır, dolayısıyla program kesin kesirler kullanır ve yalnızca son sonucu yuvarlar.

```go file=examples/P4/mixing/mixing.go region=riffle
// Eulerian returns a[r], the number of orders of n cards with exactly r rising sequences, for r = 1, ..., n.
func Eulerian(n int) []*big.Int {
    a := []*big.Int{big.NewInt(0), big.NewInt(1)}
    for m := 2; m <= n; m++ {
        b := make([]*big.Int, m+1)
        b[0] = big.NewInt(0)
        for r := 1; r <= m; r++ {
            b[r] = new(big.Int).Mul(big.NewInt(int64(m-r+1)), a[r-1])
            if r < m {
                b[r].Add(b[r], new(big.Int).Mul(big.NewInt(int64(r)), a[r]))
            }
        }
        a = b
    }
    return a
}

// RiffleTV returns the exact total variation distance between n cards after k riffle shuffles and the uniform law.
// Each order with r rising sequences has the probability C(2^k + n - r, n) / 2^(nk).
func RiffleTV(n, k int) *big.Rat {
    uniform := new(big.Rat).SetFrac(big.NewInt(1), new(big.Int).MulRange(1, int64(n)))
    all := new(big.Int).Lsh(big.NewInt(1), uint(n*k))
    sum := new(big.Rat)
    for r, count := range Eulerian(n) {
        if r == 0 {
            continue
        }
        ways := new(big.Int)
        if top := int64(1)<<k + int64(n-r); top >= int64(n) {
            ways.Binomial(top, int64(n))
        }
        q := new(big.Rat).SetFrac(ways, all)
        q.Sub(q, uniform).Abs(q)
        sum.Add(sum, q.Mul(q, new(big.Rat).SetInt(count)))
    }
    return sum.Mul(sum, big.NewRat(1, 2))
}
```
:::

::: lean alg:mixt-riffle
:::

$n = 52$ ile bu, Kısım 4.1'deki tabloyu verir. Testi, fonksiyonu 4 ve 5 kartın karmalarının tam matrisleriyle, ileri karma ve ters karma için, karşılaştırır. Makalenin özeti, $n$ kartı karıştırmak için $\frac32 \log_2 n + \theta$ karmanın gerekli ve yeterli olduğunu söyler [@bayerdiaconis1992]. $n = 52$ için birinci terim $8.55$'tir. Demek ki büyük $n$ için uzaklık bu andan önce 1'e yakın kalır ve onun çevresindeki, genişliği sınırlı bir pencerede 0'ın yakınına düşer. Böyle ani bir düşüşün kendi teorisi vardır ve P14 onunla devam eder.

::: check chk:mixt-riffle
1. Çiftlerle olan sınıra göre, 52 kart için kaç iki desteli karma $s(t) \le 0.01$ olmasını kesinleştirir?
2. $3, 1, 4, 2, 5$ destesinin kaç yükselen dizisi vardır?
3. Her sıranın olanaklı olması için 52 kartlık bir deste neden en az 6 kez karılmalıdır?
:::

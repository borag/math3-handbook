---
title: "Çözme genel olarak zordur"
source: content/D5-coding-theory/02-linear-codes/07-lcod-hard.md
source_hash: "227f7e17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bütün kod kelimeleri üzerinde aramadan ve @sec:lcod-syndrome kısmındaki tablodan daha iyi bir yöntem vardır. Her doğrusal kod için işler, ama yine de yavaştır.

## Hataların olmadığı yerleri tahmin etmek

$c$ gönderilsin ve az hatayla $y = c + e$ alınsın. Hatasız $k$ konum tahmin edersek ve bunlar bir bilgi kümesi oluşturursa, $y$ ile $c$ orada uyuşur ve kod kelimesi belirlenir. Bu, bilgi kümesiyle çözmedir.

::: algorithm alg:lcod-isd (Bilgi kümesiyle çözme)
Girdi: bir $[n, k]_q$ kodunun bir $G$ üreteç matrisi, bir $y$ kelimesi, hata sayısı için bir $t$ sınırı ve tahmin sayısı için bir üst sınır.

1. üst sınıra kadar tekrarlayın
2. | $k$ konumdan oluşan bir $I$ kümesini düzgün dağılımla rastgele seçin
3. | $G_I$ tersinir değilse sonraki tahmine geçin
4. | $y$ ile $I$ üzerinde uyuşan kod kelimesi $c' = y_I G_I^{-1} G$'yi hesaplayın
5. | $d(y, c') \le t$ ise $c'$'yü döndürün
6. “bulunamadı” döndürün
:::

```go file=examples/D5/linear/linear.go region=isd
k := len(g)
for guess := 1; guess <= limit; guess++ {
    set := rng.Perm(n)[:k]
    c, ok := Agree(g, y, set) // the codeword that equals y on set
    if ok && bits.OnesCount64(c^y) <= t {
        return c, guess, true
    }
}
return 0, limit, false
```

`Agree` fonksiyonu $I$'deki sütunlar üzerinde Gauss yok etmesi yapar, dolayısıyla bir tahminin maliyeti $\mathbb{F}_q$'da yaklaşık $k^2 n$ işlemdir.

::: proposition prop:lcod-information-set-decoding (Bilgi kümesiyle çözme) {lean="none: the expected number of tries over random information sets; there is no probability model of the algorithm in the module"}
$C$, $d \ge 2t + 1$ olan bir $[n, k, d]_q$ kodu, $c \in C$ ve $w = \operatorname{wt}(e) \le t$ olmak üzere $y = c + e$ olsun.

1. @alg:lcod-isd bir kelime döndürürse bu kelime $c$'dir. Bir $I$ tahmini ancak ve ancak $I$ bir bilgi kümesiyse ve $e$, $I$ üzerinde sıfırsa $c$'yi döndürür.
2. $P$, böyle bir tahminin olasılığı olsun. O zaman $P > 0$'dır. En çok $m$ tahminle algoritma $(1 - P)^m$ olasılıkla başarısız olur ve tahminlerin beklenen sayısı $(1 - (1 - P)^m)/P \le 1/P$'dir.
3. Şu eşitsizlik geçerlidir:
$$ P \le \binom{n - w}{k} \Big/ \binom{n}{k} , $$ {#eq:lcod-isd-bound}
$k$ konumlu her küme bir bilgi kümesi olduğunda eşitlik sağlanır.
:::

::: proof
1\. madde için: döndürülen bir $c'$ kelimesi, $d(y, c') \le t$ olan bir kod kelimesidir. @thm:chan-correct-detect gereğince $c$, $y$'ye uzaklığı en çok $t$ olan tek kod kelimesidir, dolayısıyla $c' = c$. $I$ bir bilgi kümesi olsun. $e$, $I$ üzerinde sıfırsa $c$, $I$ üzerinde $y$ ile uyuşur ve bunu yapan tek kod kelimesidir, dolayısıyla $c' = c$ olur ve $c$ testi geçer. $c' = c$ ise $c$, $I$ üzerinde $y$ ile uyuşur, dolayısıyla $e$, $I$ üzerinde sıfırdır.

2\. madde için bir iyi küme bulmalıyız. $S$, $e$'nin sıfır olduğu $n - w$ konumun kümesi olsun. $S$ üzerinde sıfır olan bir kod kelimesinin ağırlığı en çok $w \le t < d$'dir, dolayısıyla o kelime sıfırdır. Demek ki $u \mapsto u G_S$ dönüşümü birebirdir, $G_S$ matrisinin rankı $k$'dir ve sütunlarından $k$ tanesi bağımsızdır. Onların konumları $S$'nin içinde bir bilgi kümesidir. Demek ki $P > 0$. Tahminler bağımsızdır. İlk $j$ tahminin hepsi $(1 - P)^j$ olasılıkla başarısız olur ve $j + 1$. tahmin ancak ve ancak bu durumda yapılır. Tahminlerin beklenen sayısı, bu olasılıkların $j = 0, \dots, m - 1$ için toplamıdır (@thm:linearity-expectation-finite); bu, değeri $(1 - (1 - P)^m)/P$ olan bir geometrik toplamdır.

3\. madde için: $\binom{n}{k}$ kümeden $\binom{n - w}{k}$ tanesi $w$ hata konumundan hiçbirini içermez ve iyi bir tahmin bunlardan biridir.
:::

Rastgele bir ikili üreteç matrisi için her $G_I$, düzgün dağılımlı rastgele bir $k \times k$ matristir. @eq:lcod-full-rank gereğince büyük $k$ için yaklaşık $0.29$ olasılıkla tersinirdir. Demek ki tipik bir ikili kod için $P$, @eq:lcod-isd-bound sınırının yaklaşık $0.29$ katıdır.

::: example ex:lcod-isd (Tahminlerin sayısı)
$n = 100$ ve $k = 50$ alın. $w = 5$ hata için sınır $\binom{95}{50}/\binom{100}{50} = 0.0281$'dir. $0.2888$ çarpanıyla beklenen sayı, $2^{50}$ kod kelimesine karşılık, yaklaşık 123 tahmindir. 10 hata için yaklaşık 5800 tahmindir. 20 hata için gönderilen kod kelimesini bulan bir tahmin ortalama yaklaşık 39 milyon tahminden sonra gelir, ama algoritma bundan çok önce yanlış bir kelime döndürür. Hiçbir $[100, 50]$ kodu için $d \ge 41$ değildir, çünkü kod kelimelerinin etrafındaki 20 yarıçaplı yuvarlar $\mathbb{F}_2^{100}$'e sığmazdı. Rastgele bir kod için $y$'ye uzaklığı en çok 20 olan başka birçok kod kelimesi vardır ve $t = 20$ ile bunlardan biri kısa sürede testi geçer. @fig:lcod-isd sınırı en çok 25 hata için gösteriyor.

Programı, $d = 12$ olan rastgele bir $[60, 20]$ kodu üzerinde 5 rastgele hatayla 1000 kez de çalıştırdık. Program gönderilen kod kelimesini, ortalama $28.9$ tahminden sonra, her zaman buldu. $1/P$ formülü $28.7$ verir.
:::

::: figure fig:lcod-isd {fig=d5-lcod-isd width=1}
$n = 100$ ve $k = 50$ için, 100 konumdan 50'sinin rastgele bir kümesinin $e$ hatadan hiçbirini içermemesi olasılığı (noktalar). Ölçek logaritmiktir. Eklenen her hata olasılığı yarısına ya da daha azına indirir, dolayısıyla hiçbir nokta $2^{-e}$ çizgisinin yukarısında değildir.
:::

@eq:lcod-isd-bound sınırı, $i = 0, \dots, w - 1$ için $(n - k - i)/(n - i)$ çarpanlarının çarpımıdır. Her çarpan en çok birincisi kadardır, dolayısıyla sınır en çok $(1 - k/n)^w$'dir. Sabit bir $R = k/n$ oranı için, bir tahmin $c$'yi bulana kadar yapılan tahminlerin beklenen sayısı en az $(1 - R)^{-w}$'dir. $w$, $n$ ile orantılı büyürse bu, $n$'ye göre üsteldir. Genel kodlar için bilinen hiçbir yöntem üstel büyümeyi ortadan kaldırmaz.

## NP-zor

Her “evet” yanıtının polinom zamanda kontrol edilebilen bir ispatı olduğunda bir karar problemi NP sınıfındadır. Bir problem için polinom zamanlı bir algoritma, NP'deki her problem için de böyle bir algoritma verecekse, o problem NP-zordur. Hiçbir NP-zor problem için böyle bir algoritma bilinmemektedir [@garey1979].

::: proposition prop:lcod-hard (Çözme NP-zordur) {lean="none: Mathlib has no NP-hardness"}
Şu karar problemi NP-zordur. $\mathbb{F}_2$ üzerinde $r \times n$ boyutlu bir $H$ matrisi, bir $s \in \mathbb{F}_2^r$ sütunu ve bir $w \ge 0$ tam sayısı verildiğinde, $H e^{\mathsf T} = s$ ve $\operatorname{wt}(e) \le w$ olan bir $e \in \mathbb{F}_2^n$ kelimesi var mıdır?
:::

Bu, Berlekamp, McEliece ve van Tilborg'un bir teoremidir [@berlekamp1978] ve @exr:lcod-hardness bir ispatın ana adımını verir. Problem, bir yan küme liderinin ağırlığını sorar. Her doğrusal kod için en yakın bir kod kelimesini bulan bir çözücü onu çözerdi: $H y^{\mathsf T} = s$'nin bir $y$ çözümünü yok etmeyle arayın. Çözüm yoksa yanıt hayırdır. Varsa $y$'yi $D(y)$'ye çözün ve $y - D(y)$'nin ağırlığını $w$ ile karşılaştırın.

::: remark rem:lcod-hard-limits (İfadenin söylemediği)
Problem, matris girdinin bir parçası olduğunda zordur. Sabit bir kod ailesi için, Hamming kodlarında olduğu gibi, hızlı bir çözücü olabilir. Ayrıca ifade en kötü durum hakkındadır ve rastgele kodlar hakkında hiçbir şey söylemez.
:::

## Zor problemler sır saklar {#sec:lcod-link-d12 link=D12}

McEliece 1978'de bu zor probleme dayanan bir şifreleme sistemi önerdi. Alıcı, hızlı bir çözücüsü olan bir kod seçer ve onu gizli tutar. Herkes yalnızca, tersinir bir matrisle ve bir permütasyonla karıştırılmış bir üreteç matrisi görür. Gönderen, iletiyi onunla kodlar ve bilerek hatalar ekler. Doğal saldırı, bilgi kümesiyle çözmedir. D12, böyle bir sistemin güvenli olmasının ne demek olduğunu tanımlar.

::: check chk:lcod-hard
1. $n = 7$, $k = 4$ ve bir hata için @eq:lcod-isd-bound sınırını hesaplayın. Hamming kodu ve 1. konumdaki bir hata için $P$'nin kendisini hesaplayın.
2. @alg:lcod-isd neden bir üreteç matrisine ihtiyaç duyar da bir sendrom tablosuna duymaz?
3. Hamming kodlarının hızlı bir çözücüsü vardır. Bu neden @prop:lcod-hard ile çelişmez?
:::

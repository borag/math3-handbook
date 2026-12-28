---
title: Bu küme ne kadar büyük?
source: content/D14-computational-complexity/10-interactive-proofs/05-ipsp-set-size.md
source_hash: "b98bb9f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Büyük bir küme isteyen bir ispatlayıcı

Bir kutudaki kum tanelerini sayamazsınız. Ama kutunun rastgele bir parçasını işaretleyebilir ve sahibinden bu parçadan bir tane isteyebilirsiniz. Az tane varsa çoğu zaman başarısız olur.

Burada rastgele parçayı rastgele denklemler verir. $S \subseteq \{0, 1\}^m$, eleman olmanın sertifikaları olan bir küme olsun. İspatlayıcı $|S| \geq K$ olduğunu iddia eder. Gerçekte $|S| \leq \frac K2$ ise reddetmek isteriz. Bu sayılar arasında hiçbir şey vaat edilmez. Arthur $2$ modülüne göre $k$ rastgele $a \cdot y = b$ denklemi seçer (@sec:shrp-unique) ve Merlin bunların hepsini çözen bir $y \in S$ kelimesini sertifikasıyla birlikte göndermelidir. $a \cdot y + b$ bitleri $\{0, 1\}^m$'den $\{0, 1\}^k$'ye rastgele bir afin dönüşüm oluşturur ve $y$, $0$'a gitmelidir. @fig:ipsp-hash içinde dönüşüm $S$'nin kelimelerini $2^k$ hücreye atar ve sabit bir hücre sorulur.

::: figure fig:ipsp-hash {fig=d14-ipsp-hash width=0.95}
Aynı üç rastgele denklem altında @ex:ipsp-four-words kümeleri. Kelimeler $2^3 = 8$ hücreye düşer. Büyük küme kalın hücreye isabet eder, küçük küme etmez.
:::

::: lemma lem:ipsp-one-run (Bir çalıştırma) {lean="none: a sum over pairs of words; Mathlib has no such statement"}
$K \geq 1$ bir tam sayı olsun, $k \geq 1$, $2^{k-2} < K \leq 2^{k-1}$ koşulunu sağlasın ve $p = K / 2^k$ koyun, dolayısıyla $\frac14 < p \leq \frac12$ olur. $S \subseteq \{0, 1\}^m$ olsun ve $k$ bağımsız rastgele denklem verilmiş olsun.

1. $|S| \geq K$ ise $S$'nin en az bir kelimesi en az $\frac34 p$ olasılıkla bütün denklemleri çözer.
2. $|S| \leq \frac K2$ ise bu olasılık en çok $\frac12 p$'dir.
:::

::: proof
@lem:shrp-survivor gereğince bir kelime bütün denklemleri $2^{-k}$ olasılıkla çözer ve iki farklı kelimenin ikisi birden bunu $2^{-2k}$ olasılıkla yapar.

*Madde 2.* Birleşim sınırı en çok $|S| \, 2^{-k} \leq \frac p2$ verir.

*Madde 1.* $S$'nin $K$ elemanını alın. $K$ olasılığın toplamından bütün ikililer üzerinden toplam çıkarılırsa, bu $K$ elemandan en az birinin bir çözüm olması olasılığı için bir alt sınır elde edilir. Bu alt sınır şudur:
$$ \frac{K}{2^k} - \frac{K(K-1)}{2} \cdot \frac{1}{2^{2k}} \geq p - \frac{p^2}{2} = p \Bigl( 1 - \frac p2 \Bigr) \geq \frac34 p . $$
:::

::: example ex:ipsp-four-words (İkiye karşı dört kelime)
$m = 3$ ve $K = 4$ olsun. O zaman $k = 3$ ve $p = \frac12$ olur. Demek ki en az dört kelimeli bir küme en az $\frac38$ olasılıkla, en çok iki kelimeli bir küme ise en çok $\frac14$ olasılıkla bir çözüm verir.

Üç bitli kelimeler için üç denklemlik $2^{12} = 4096$ liste vardır. $\{000, 001, 010, 100\}$ kümesinin bunlardan $1695$'i için bir çözümü vardır; bu $0.413\ldots$ oranıdır. $\{000, 001\}$ kümesinin $960$'ı için bir çözümü vardır; bu $\frac{15}{64} = 0.234\ldots$ oranıdır.
:::

## Protokol

::: theorem thm:ipsp-set-lower-bound (Goldwasser, Sipser) {lean="none: a statement about games with coins"}
$m$ bir polinom ve $D \in \mathrm{P}$ olsun. Uzunluğu $n$ olan bir $x$ girdisi için $S_x$, en az bir $c \in \{0, 1\}^{m(n)}$ için $\langle x, yc \rangle \in D$ olan bütün $y \in \{0, 1\}^{m(n)}$ kelimelerinin kümesi olsun. $K_x \geq 1$, $x$'ten polinom zamanda hesaplanan bir tam sayı olsun. AM sırasında, her iki durumda da en az $\frac23$ olasılıkla doğru sonuç veren bir protokol vardır:

1. $|S_x| \geq K_x$ ise en iyi Merlin, Arthur'un kabul etmesini sağlar;
2. $|S_x| \leq \frac12 K_x$ ise Arthur her Merlin'i reddeder.
:::

Buna S. Goldwasser ve M. Sipser'in **küme alt sınırı protokolü** (set lower bound protocol) denir [@goldwassersipser1986].

::: proof
Arthur $K_x$'ten $k$'yi hesaplar ve $k$ denklemlik $t = 600$ bağımsız liste için paraları gönderir. Merlin her liste için bir $(y, c)$ ikilisi gönderir. Arthur *isabetleri* sayar: $\langle x, yc \rangle \in D$ olan ve $y$'nin bütün denklemleri çözdüğü listeler. İsabetlerin oranı en az $\frac58 p$ ise kabul eder.

En iyi Merlin için isabetler, her liste için bir tane olmak üzere, bağımsız olaylardır. @lem:ipsp-one-run gereğince her birinin olasılığı Durum 1'de en az $\frac34 p$, Durum 2'de en çok $\frac12 p$'dir. $\frac58 p$'ye uzaklık $\frac18 p > \frac{1}{32}$'dir. @thm:hoeffding gereğince hata en çok şudur:
$$ e^{-2t / 1024} = e^{-1200/1024} = 0.309\ldots < \frac13 . $$
$k$ ve $t$ sayılarının ve bütün kelimelerin uzunluğu polinomdur.
:::

Bu ispat görelileşir: $D \in \mathrm{P}^A$ ile hiçbir şey değişmez.

Aşağıdaki program, bir liste olarak verilen bir kümeyle bir protokolü oynar. Bir $y$ kelimesi, bitleri kendi harfleri olan bir sayıdır. Bir `Equation`'ın $a$ için `A` maskesi ve $b$ için `B` biti vardır; `bits.OnesCount64(e.A&y)%2` ise $a \cdot y$'dir. `rng` argümanı paraların kaynağıdır. `Hits` bir çalıştırmadır ve en iyi Merlin'in yerini tutar. `AtLeast`, $k$'yi bulur ve isabetlerin oranını, tam sayılarla yazılmış olarak, $\frac58 \cdot K / 2^k$ ile karşılaştırır.

```go file=examples/D14/interactive/setsize.go region=setsize
// Equation says that the bits of A.y have the sum B modulo 2.
type Equation struct{ A, B uint64 }

// Hits draws k random equations for words of m bits, and tells if some word of the set solves all of
// them. Then the prover can send this word.
func Hits(set []uint64, m, k int, rng *rand.Rand) bool {
    eq := make([]Equation, k)
    for i := range eq {
        eq[i] = Equation{rng.Uint64N(1 << m), rng.Uint64N(2)}
    }
    for _, y := range set {
        good := true
        for _, e := range eq {
            good = good && uint64(bits.OnesCount64(e.A&y)%2) == e.B
        }
        if good {
            return true
        }
    }
    return false
}

// AtLeast is the set lower bound protocol with t runs. It accepts most of the time if the set has at
// least K >= 1 elements, and it rejects most of the time if the set has at most K/2 elements.
func AtLeast(set []uint64, m, K, t int, rng *rand.Rand) bool {
    k := 1
    for 1<<(k-1) < K { // now 2^(k-2) < K <= 2^(k-1)
        k++
    }
    hits := 0
    for range t {
        if Hits(set, m, k, rng) {
            hits++
        }
    }
    return 8*hits<<k >= 5*K*t // the fraction of the hits is at least 5/8 of K / 2^k
}
```

İki büyüklük arasındaki aralık $2$ çarpanından küçükse $S$'nin $s$ elemanından oluşan bütün listelerin $S^s$ kümesini kullanın. $|S| \leq \frac{K}{1 + \varepsilon}$'a karşı $|S| \geq K$'den, en çok $K^s / (1 + \varepsilon)^s$'ye karşı $K^s$ elde ederiz ve $s \geq 1 / \varepsilon$ için $(1 + \varepsilon)^s \geq 2$ olur. $\frac1\varepsilon$, $n$'nin bir polinomuyla sınırlı olduğu sürece bu polinom kalır.

## Kopyaları simetrileriyle birlikte saymak

$\{1, \dots, n\}$ üzerinde $G_0$'a ya da $G_1$'e izomorf olan bütün $H$ çizgelerini ele alın. $G_0 \not\cong G_1$ ise böyle iki kopya ailesi, aksi hâlde bir aile vardır. Ama büyüklükleri simetrilere bağlıdır: yolun $12$, yıldızın $4$ kopyası vardır. Bu yüzden her kopyayı simetrileriyle birlikte sayarız.

::: corollary cor:ipsp-gni-am (Açık paralarla GNI) {lean="none: Mathlib has no such classes"}
$\mathrm{GNI} \in \mathrm{AM}$.
:::

::: proof
Arthur bir çizge ikilisi olmayan bir kelimeyi reddeder. Köşe sayıları farklıysa kabul eder. Aksi hâlde $S$, $H$'nin $\{1, \dots, n\}$ üzerinde $H \cong G_0$ ya da $H \cong G_1$ olan bir çizge ve $\sigma$'nın $H$'nin bir simetrisi, yani $\sigma(H) = H$ olduğu bütün $(H, \sigma)$ ikililerinin kümesi olsun.

$s$ simetrisi olan bir $G$ çizgesini sabitleyin. İki $\pi$ ve $\rho$ permütasyonu, ancak ve ancak $\rho^{-1} \circ \pi$, $G$'nin bir simetrisi ise aynı $\pi(G) = \rho(G)$ kopyasını verir. Demek ki $G$'nin $\frac{n!}{s}$ kopyası vardır. Her $\pi(G)$ kopyasının da $s$ simetrisi vardır: $G$'nin $\sigma$ simetrileri için $\pi \circ \sigma \circ \pi^{-1}$. Demek ki $s$ ne olursa olsun, $H \cong G$ olan ikililer tam olarak $n!$ tanedir.

Bu, $G_0 \not\cong G_1$ ise $|S| = 2 \cdot n!$ ve $G_0 \cong G_1$ ise $|S| = n!$ verir. İkilileri sabit uzunlukta kelimeler olarak yazın. $(H, \sigma) \in S$ için bir sertifika, bir $i$ indisi ve $\pi(G_i) = H$ olan bir $\pi$ permütasyonudur ve Arthur $\sigma(H) = H$ olduğunu kendisi denetler. @thm:ipsp-set-lower-bound teoremini, $n \geq 2$ için $O(n \log n)$ bitli bir sayı olan $K = 2 \cdot n!$ ile kullanın.
:::

::: example ex:ipsp-pairs (Yeniden yol ve yıldız)
Yol ve yıldız için, bir yol içeren $12 \cdot 2 = 24$ ikili ve bir yıldız içeren $4 \cdot 6 = 24$ ikili, toplam $48$ ikili vardır. İki yol için $24$ ikili vardır. Simetriler olmasaydı sayılar $12$'ye karşı $12 + 4 = 16$ olurdu. $K = 48$ ile, $2^5 < 48 \leq 2^6$ olduğundan $k = 7$ ve $p = \frac{48}{128} = \frac38$ olur. Bir çalıştırma, en çok $\frac{3}{16}$'ya karşı en az $\frac{9}{32}$ olasılıkla bir isabet verir.
:::

Goldwasser ve Sipser alt sınırı çok daha fazlası için kullanır: her etkileşimli ispat, açık paralı ve tur sayısı neredeyse aynı olan bir ispata dönüştürülebilir [@goldwassersipser1986]. Bunu ispatlamıyoruz.

## Çizge izomorfizması NP-tam mıdır?

::: theorem thm:ipsp-gi-not-complete (Boppana, Håstad, Zachos) {lean="none: Mathlib has no such classes and no polynomial hierarchy"}
$\mathrm{GI}$ $\mathrm{NP}$-tam ise $\mathrm{PH} = \Sigma_2^p$ olur.
:::

::: proof
*Önce, coNP, AM içindedir.* $\mathrm{GI}$ $\mathrm{NP}$-tam olsun ve $B \in \mathrm{coNP}$ olsun. O zaman polinom zamanda hesaplanan ve $w \in B$ olması ancak ve ancak $f(w) \notin \mathrm{GI}$ ise doğru olan bir $f$ fonksiyonu vardır. Arthur $f(w)$'yi hesaplar. Bu bir çizge ikilisi değilse kabul eder. Aksi hâlde $f(w)$ ikilisi için @cor:ipsp-gni-am protokolü çalışır. Bütün mesajlar yalnızca $|w|$'ye bağlı bir uzunluğa kadar doldurulur. Demek ki $B \in \mathrm{AM}$ olur.

*Sonra, $\Sigma_2^p$, AM içindedir.* $A \in \Sigma_2^p$ olsun. @def:phie-hierarchy gereğince öyle bir $q$ polinomu ve öyle bir $B \in \mathrm{coNP}$ kümesi vardır ki $x \in A$ olması, ancak ve ancak en az bir $y \in \{0, 1\}^{q(|x|)}$ için $\langle x, y \rangle \in B$ ise doğrudur. Merlin $y$'yi gönderir ve sonra Arthur ile Merlin $\langle x, y \rangle \in B$ için protokolü oynar. $x \in A$ için doğru $y$ en az $\frac23$ olasılıkla kabule götürür. $x \notin A$ için her $y$'nin olasılığı en çok $\frac13$'tür. Sıra, üç mesajlı MAM'dir. @thm:ipsp-babai-moran gereğince $A \in \mathrm{AM}$ olur.

*Çöküş.* @thm:ipsp-am-pi-two gereğince $\Sigma_2^p \subseteq \mathrm{AM} \subseteq \Pi_2^p$ olur. $k = 2$ ile @thm:phie-collapse gereğince $\mathrm{PH} = \Sigma_2^p$ olur.
:::

İkinci ve üçüncü adım yalnızca $\mathrm{coNP} \subseteq \mathrm{AM}$ kapsamasını kullanır ve R. B. Boppana, J. Håstad ve S. Zachos teoremi bu biçimde ispatladı [@boppanahastadzachos1987]. Bu kitap ne $\mathrm{GI} \in \mathrm{P}$ olduğunu ne de tersini ispatlar. Babai 2016'da $\mathrm{GI}$ için, bir $c$ sabiti ve büyük $n$ için en çok $2^{(\log n)^{c}}$ adım atan bir algoritma yayımladı (@thm:npcr-babai, ispatsız ifade edilmiştir) [@babai2016].

::: check chk:ipsp-set-size
1. @cor:ipsp-gni-am ispatındaki $S$ kümesinin elemanları $(H, \sigma)$ ikilileridir. Merlin neden $H \cong G_0$ ya da $H \cong G_1$ olduğunu ispatlamak zorundadır da $\sigma$'nın bir simetri olduğunu ispatlamak zorunda değildir?
2. $K = 5$ olsun. $k$ ve $p$ nedir ve @lem:ipsp-one-run içindeki iki sınır nedir?
3. @thm:ipsp-gi-not-complete ispatı açık paralı bir protokolü nerede kullanır?
:::

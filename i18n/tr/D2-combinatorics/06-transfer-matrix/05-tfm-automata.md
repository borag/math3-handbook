---
title: Sonlu otomatlar ve örüntüler
source: content/D2-combinatorics/06-transfer-matrix/05-tfm-automata.md
source_hash: "854cf54b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kelimeyi her seferinde bir harf okuyan durumlar çizgesine sonlu otomat denir. Bu kısım otomatları ve kabul ettikleri dilleri tanımlar, bu dillerin her birinin rasyonel bir üreteç fonksiyonu olduğunu gösterir, sonra verilen bir örüntüden kaçınan kelimeleri sayar. Örüntüler için cevabın Guibas ve Odlyzko'nun bulduğu kapalı bir biçimi vardır ve bu biçim bir yazı tura oyununu çözer.

## Otomatlar ve düzenli diller

$q$ harfli sonlu bir $\Sigma$ alfabesi seçin. Dil, $\Sigma$ üzerindeki kelimelerin bir kümesidir ve dilin üreteç fonksiyonu $\sum_n \ell_n x^n$ ifadesidir; burada $\ell_n$, dilin $n$ uzunluğundaki kelimelerinin sayısıdır.

::: definition def:tfm-automaton (Sonlu otomat)
$\Sigma$ üzerinde bir **sonlu otomat** (finite automaton), durumların sonlu bir $S$ kümesinden, bir $s_0 \in S$ başlangıç durumundan, kabul durumlarının bir $F \subseteq S$ kümesinden ve geçişler olan bir $\delta : S \times \Sigma \to S$ fonksiyonundan oluşur. Otomat bir $a_1 a_2 \cdots a_n$ kelimesini $s_0$ durumundan başlayarak $s_i = \delta(s_{i-1}, a_i)$ durumları üzerinden okur ve $s_n \in F$ olduğunda kelimeyi kabul eder.
:::

::: lean def:tfm-automaton
:::

Bir otomatı, her $s$ durumu ve her $a$ harfi için $a$ ile etiketlenmiş bir $s \to \delta(s, a)$ ayrıtı olan yönlü bir çizge olarak çizeriz. Her durumdan her harf için bir tane olmak üzere $q$ ayrıt çıkar. Bu yüzden bir kelime, $s_0$ durumundan başlayan aynı uzunlukta bir yürüyüşle aynıdır. Bu tür otomatlara deterministik denir ve yalnızca bunları kullanırız.

::: definition def:tfm-regular-language (Düzenli dil)
Bir dil, bir sonlu otomatın kabul ettiği kelimelerin kümesi olduğunda **düzenli dil** (regular language) adını alır.
:::

::: lean def:tfm-regular-language
:::

Yan yana iki 1 içermeyen kelimeler düzenli bir dil oluşturur. Bu dilin otomatının durumları, @fig:tfm-state-graph içindeki resimde görülen ve son harfi gösteren 0 ve 1 durumları ile üçüncü bir durumdur. 0 ve 1 kabul durumlarıdır; üçüncü durum kabul durumu değildir, otomat ilk 11 görüldüğünde bu duruma girer ve bir daha çıkmaz. Başlangıç durumu 0'dır, sanki kelime bir 0'dan sonra gelmiş gibi.

::: theorem thm:tfm-automaton-rational (Düzenli dillerin rasyonel üreteç fonksiyonları vardır) {lean="none: needs Cramer's rule over power series for the DFA matrix"}
$L$, $1, \dots, m$ durumlarına sahip bir sonlu otomatın dili olsun. $A$, $a_{st}$ elemanı $\delta(s, a) = t$ koşulunu sağlayan $a$ harflerinin sayısı olan $m \times m$ matris olsun. O zaman şu eşitlik geçerlidir:
$$ \sum_{n \ge 0} \ell_n x^n = \mathbf{e}^{\mathsf T} (I - xA)^{-1} \mathbf{f} , $$
Burada $\mathbf{e}$ başlangıç durumunu, $\mathbf{f}$ kabul durumlarını işaretler. Bu yüzden $L$ dilinin üreteç fonksiyonu, paydası $\det(I - xA)$ olan iki polinomun oranıdır.
:::

::: proof
$n$ uzunluğundaki her kelime, $s_0$ durumundan başlayan $n$ uzunluğunda bir yürüyüş verir. Böyle her yürüyüş de tek bir kelimeden gelir, çünkü bir durumdan çıkan ayrıtların harfleri farklıdır. Yürüyüş $F$ içinde bitiyorsa kelime $L$ içindedir. Böylece $\ell_n = \sum_{t \in F} (A^n)_{s_0 t}$ olur ve gerisini @thm:tfm-transfer verir.
:::

Karşıtı doğru değildir: rasyonel bir üreteç fonksiyonu düzenli bir dilden gelmek zorunda değildir. Kleene 1956'da düzenli dillerin, harflerden birleşim, art arda ekleme ve tekrarla kurulan düzenli ifadelerle tanımlanan diller olduğunu ispatladı. Rabin ve Scott 1959'da, birkaç geçiş arasında seçim yapabilen otomatların @def:tfm-automaton tanımındaki otomatlardan daha fazla dil kabul etmediğini gösterdi. Bu kitap iki teoremi de ispatlamaz; makaleler [@kleene1956] ve [@rabinscott1959] kaynaklarıdır.

## Bir örüntünün otomatı

$w = w_1 w_2 \cdots w_k$ bir kelime, yani örüntü olsun. $w$, $u$ kelimesinin ardışık harflerinden oluşan bir blok ise $u$ kelimesi $w$'yi içerir, değilse $u$ kelimesi $w$'den kaçınır. Bunu $u$'yu okurken karara bağlamak için otomat, $w$'nin şimdiye kadar okunan harflerin soneki olan en uzun önekinin uzunluğunu hatırlar. Bu, $0, 1, \dots, k$ durumlarını verir; $k$ durumu, $w$'nin görüldüğü anlamına gelir.

$j < k$ durumundan $w_{j+1}$ harfi $j + 1$ durumuna götürür. Başka her $a$ harfi daha küçük bir duruma götürür ve bu durumu daha küçük bir hâlden buluruz. $f(j)$, otomatın $w_2 \cdots w_j$ kelimesini, yani ilk harfi atılmış öneki okuduktan sonraki durumu olsun. $w_1 \cdots w_j a$ metnini bitiren en uzun $w$ öneki $j + 1$'den kısadır, dolayısıyla $w_2 \cdots w_j a$ metninin bir sonekidir ve $\delta(j, a) = \delta(f(j), a)$ olur. $f(j)$ durumları Knuth, Morris ve Pratt'ın başarısızlık bağlantılarıdır ve $f(j + 1) = \delta(f(j), w_{j+1})$ eşitliğini sağlarlar. 0110 örüntüsünün otomatı @fig:tfm-automaton içindeki resimde çizilmiştir.

::: figure fig:tfm-automaton {fig=d2-tfm-automaton width=0.95}
0 ve 1 harfleri üzerinde 0110 örüntüsünün otomatı. $j$ durumu, okunan metni bitiren en uzun 0110 önekinin uzunluğudur. İleri ayrıtlar örüntünün sonraki harfini okur, renkli ayrıtlar ise başarısızlık bağlantılarından bulunan geri adımlardır. 4 durumu artık yeni bir şey kabul etmez ve bütün ayrıtları kendisine döner.
:::

::: algorithm alg:tfm-pattern-automaton (Bir örüntünün otomatı)
1. girdi: $\Sigma$ üzerinde bir $w_1 \cdots w_k$ örüntüsü; çıktı: $0 \le j \le k$ için $\delta(j, a)$ geçişleri
2. $f \leftarrow 0$
3. $j = 0, 1, \dots, k$ için:
4. | her $a$ harfi için: $j = k$ ise $\delta(j, a) \leftarrow k$; değilse ve $a = w_{j+1}$ ise $\delta(j, a) \leftarrow j + 1$; değilse ve $j = 0$ ise $\delta(0, a) \leftarrow 0$; aksi hâlde $\delta(j, a) \leftarrow \delta(f, a)$
5. | $1 \le j < k$ ise: $f \leftarrow \delta(f, w_{j+1})$
6. $\delta$ döndürün
:::

`examples/D2/transfer` içindeki `Automaton` fonksiyonu, harfler 0'dan başlayarak numaralanmak üzere bu algoritmadır:

```go file=examples/D2/transfer/transfer.go region=kmp
fail := 0 // the state of the automaton on w[1:q]
for q := 0; q <= k; q++ {
    delta[q] = make([]int, len(alphabet))
    for a := range alphabet {
        switch {
        case q == k:
            delta[q][a] = k
        case w[q] == alphabet[a]:
            delta[q][a] = q + 1
        case q == 0:
            delta[q][a] = 0
        default:
            delta[q][a] = delta[fail][a]
        }
    }
    if q > 0 && q < k {
        fail = delta[fail][indexOf(alphabet, w[q])]
    }
}
```

$w$'den kaçınan kelimeler, $0, \dots, k - 1$ durumlarında kalan ve 0'dan başlayan yürüyüşlerdir. Bu yüzden @thm:tfm-automaton-rational gereğince üreteç fonksiyonları rasyoneldir. Bu fonksiyonun, $w$'nin kendi üzerine nasıl bindiğine bağlı olan kapalı bir formu vardır.

## Korelasyon polinomu

::: definition def:tfm-correlation-polynomial (Korelasyon polinomu)
$w$, $k$ uzunluğunda bir kelime olsun. $w$'nin **korelasyon polinomu** (correlation polynomial) şudur:
$$ c_w(x) = \sum_{i=0}^{k-1} c_i x^i , $$
burada $w$'nin son $k - i$ harfi ilk $k - i$ harfi ise $c_i = 1$, değilse $c_i = 0$ olur.
:::

::: lean def:tfm-correlation-polynomial
:::

Yani $w$, sağa $i$ yer kaydırılmış kendi kopyasıyla üst üste geldikleri kısımda uyuşuyorsa $c_i = 1$ olur. Her zaman $c_0 = 1$ olur. 0110 için 3 yer kaydırılmış kopya 0 harfinde üst üste biner, dolayısıyla $c_{0110}(x) = 1 + x^3$ olur. 0101 için 2 yer kaydırılmış kopya 01'de üst üste biner, dolayısıyla $c_{0101}(x) = 1 + x^2$ olur. 0000 için her kaydırma uyar ve $c(x) = 1 + x + x^2 + x^3$ olur.

::: theorem thm:tfm-pattern-avoid (Guibas ve Odlyzko) {lean="none: the Guibas-Odlyzko equations, long"}
$w$, $q$ harfli bir alfabe üzerinde $k$ uzunluğunda bir kelime olsun. $w$'den kaçınan kelimelerin üreteç fonksiyonu şudur:
$$ f(x) = \frac{c_w(x)}{x^k + (1 - qx) \, c_w(x)} . $$ {#eq:tfm-pattern-avoid}
:::

::: proof
$g(x)$, $w$ ile biten ve $w$'yi başka hiçbir yerde içermeyen kelimelerin üreteç fonksiyonu olsun. $w$'den kaçınan bir kelimenin ardına bir harf eklenirse ya yine $w$'den kaçınan bir kelime ya da $w$'yi yalnızca sonunda taşıyan bir kelime elde edilir. Her iki türden boş olmayan her kelime bu yolla bir kez ortaya çıkar. Bu yüzden şu eşitlik geçerlidir:
$$ f(x) + g(x) = 1 + q x f(x) . $$
Şimdi $w$'den kaçınan bir $u$ kelimesi alın ve sonuna $w$ ekleyin. $uw$ kelimesinde $w$'nin ilk görülüşü, $0 \le i < k$ olan bir $i$ için $\lvert u \rvert + k - i$ konumunda biter, çünkü $u$'nun içinde bitemez. O zaman bu görülüşün son $k - i$ harfi $w$'nin ilk $k - i$ harfidir, yani $c_i = 1$ olur ve $uw$, $g$ ile sayılan bir kelimenin ardına $w$'nin son $i$ harfinin gelmesiyle oluşur. $g$ ile sayılan her kelime ve $c_i = 1$ olan her $i$, bu yolla bir $u$ verir. Bu yüzden şu eşitlik geçerlidir:
$$ x^k f(x) = g(x) \, c_w(x) . $$
$g = x^k f / c_w$ ifadesini ilk denklemde yerine koyun ve $f$ için çözün.
:::

$w = 11$ için korelasyon polinomu $1 + x$'tir ve @eq:tfm-pattern-avoid eşitliği $(1 + x)/(1 - x - x^2)$ verir; bu yine $1, 2, 3, 5, \dots$ Fibonacci sayılarıdır. 0110 ve 0101 için paydalar $1 - 2x + x^3 - x^4$ ve $1 - 2x + x^2 - 2x^3 + x^4$'tür. Bu yüzden iki örüntü aynı uzunlukta olsa da onlardan kaçınan kelimelerin sayıları farklıdır. Testler @eq:tfm-pattern-avoid eşitliğini, uzunluğu en fazla 5 olan örüntüler için otomatla ve bütün kelimelerin sayımıyla karşılaştırır.

## Bir örüntüyü beklemek

Hilesiz bir madenî para atın ve tura için 0, yazı için 1 yazın. $T$, $w$ örüntüsünün ilk kez görüldüğü ana kadar yapılan atış sayısı olsun. $n$ uzunluğundaki kelimelerin hepsi eşit olasılıklıdır, bu yüzden $P(T > n) = a_n / 2^n$ olur. Burada $a_n$, $w$'den kaçınan $n$ uzunluğundaki kelimelerin sayısıdır. $T$'nin beklenen değeri $\sum_{n \ge 1} n P(T = n)$ toplamıdır ve $P(T = n)$ terimleri $j = 0, \dots, n - 1$ satırlarına yazılıp satır satır toplanırsa bu, $\sum_{n \ge 0} P(T > n)$ olur.

::: proposition prop:tfm-waiting-time (Bir örüntü için bekleme süresi) {lean="none: needs probability on words; rests on thm:tfm-pattern-avoid"}
$q$ harfli bir alfabe üzerinde $k$ uzunluğunda bir $w$ örüntüsü verilsin. Harfler rastgele çekildiğinde, $w$'nin ilk kez görülmesine kadar çekilen harflerin beklenen sayısı şudur:
$$ q^k c_w(1/q) = \sum_{i \,:\, c_i = 1} q^{k - i} . $$ {#eq:tfm-waiting-time}
:::

::: proof
Beklenen değer $\sum_n a_n q^{-n} = f(1/q)$ değeridir. Seri yakınsar, çünkü $k$ harflik her blokta örüntü $q^{-k}$ olasılıkla görülür ve bu yüzden $P(T > jk) \le (1 - q^{-k})^j$ olur. $x = 1/q$ noktasında $1 - qx$ çarpanı 0'dır, dolayısıyla @eq:tfm-pattern-avoid eşitliği $f(1/q) = c_w(1/q) / q^{-k}$ verir.
:::

Hilesiz bir madenî para için 0110 örüntüsü ortalama $16 + 2 = 18$ atış, 0101 ise $16 + 4 = 20$ atış isterken 0011 yalnızca 16 atış ister. Kendi üzerine binen bir örüntü daha geç görülür. Görülüşleri 01010'daki gibi kümeler hâlinde gelir ve uzun bir atış dizisinde uzunluğu 4 olan her örüntü ortalama 16 yerde bir görüldüğü için kümelerin birbirinden daha uzak olması gerekir.

## Penney oyunu

İki oyuncunun her biri uzunluğu 3 olan bir örüntü seçer ve örüntülerden biri görülene kadar bir madenî para atılır. Örüntüsü önce gelen oyuncu kazanır. Penney bu oyunu 1969'da ortaya attı; şaşırtıcı olan, ikinci oyuncunun her zaman kazanma şansı daha yüksek bir örüntü seçebilmesidir. $k$ uzunluğundaki iki $u$ ve $v$ kelimesi için Conway sayısı şudur:
$$ uv = \sum_{m=1}^{k} 2^{m-1} \, [\text{şu ikisi aynıdır: son } m \text{ harf, kelime } u \text{; ilk } m \text{ harf, kelime } v] . $$

::: corollary cor:tfm-penney (Conway kuralı) {lean="none: rests on the waiting time"}
$A$ ve $B$, $k$ uzunluğunda iki farklı örüntü olsun. Hilesiz madenî para atışlarında $B$'nin $A$'dan önce görülmesinin bahis oranı $(AA - AB) : (BB - BA)$'dır.
:::

::: proof
$f$, iki örüntüden de kaçınan kelimeleri, $g_A$ ve $g_B$ ise sırasıyla $A$ ile ya da $B$ ile biten ve daha önce iki örüntüden hiçbirini içermeyen kelimeleri saysın. $f$ ile sayılan bir $u$ kelimesine $A$ ekleyin. @thm:tfm-pattern-avoid teoreminin ispatındaki gibi, $uA$ kelimesinde iki örüntüden herhangi birinin ilk görülüşü, son $k - i$ harfi $A$'nın ilk $k - i$ harfi olan bir $A$ ya da bir $B$'dir. Bu yüzden şu eşitlikler geçerlidir:
$$ x^k f = g_A \, c_{AA} + g_B \, c_{BA} , \qquad x^k f = g_A \, c_{AB} + g_B \, c_{BB} , $$
burada ikincisi $B$ eklenerek elde edilir. Burada $c_{UV}(x)$, $U$'nun son $k - i$ harfinin $V$'nin ilk $k - i$ harfi olduğu $i$ değerleri üzerinden $x^i$ toplamıdır. $x = 1/2$ noktasında $2^k c_{UV}(1/2) = 2 \, UV$ olur ve $g_A(1/2)$ ile $g_B(1/2)$, $A$'nın ya da $B$'nin önce gelme olasılıkları olan $p_A$ ve $p_B$ değerleridir. Böylece $p_A \, AA + p_B \, BA = p_A \, AB + p_B \, BB$ olur ve bu $p_B (BB - BA) = p_A (AA - AB)$ eşitliğini verir.
:::

$A = 111$ karşısında $B = 011$ yanıtı için $AA = 7$, $AB = 0$, $BB = 4$ ve $BA = 3$ olur. Böylece $B$, $7 : 1$ bahis oranıyla önce gelir. Gerçekten de 111 ancak ilk üç atış 111 ise önce gelir, çünkü daha önceki herhangi bir 0'ı 11 izlerse 011 önce görülür. @fig:tfm-penney içindeki resim her örüntü için en iyi yanıtı listeliyor. Yanıtlar bir devir içinde döner: 001'i 100, 100'ü 110, 110'u 011, 011'i 001 yener, bu yüzden hiçbir örüntü en iyi değildir.

::: figure fig:tfm-penney {fig=d2-tfm-penney width=0.9}
Uzunluğu 3 olan sekiz örüntü ve Penney oyununda her birine karşı en iyi yanıt, yanıtın lehine bahis oranıyla birlikte. $a b c$ örüntüsüne yanıt $\bar b a b$'dir. Burada $\bar b$ öbür harftir. Renkli oklar $001 \to 100 \to 110 \to 011 \to 001$ devrini oluşturur. Bu devirde her örüntüyü bir sonraki yener.
:::

::: check chk:tfm-automata
1. 0010 örüntüsünün korelasyon polinomunu ve ondan kaçınan ikili kelimelerin üreteç fonksiyonunu bulun.
2. Hilesiz bir madenî para atışında 111'in görülmesine kadar geçen atışların beklenen sayısı kaçtır? 101'in görülmesine kadar?
3. 100'ün 000'den önce görülmesinin bahis oranını bulmak için Conway kuralını kullanın.
:::

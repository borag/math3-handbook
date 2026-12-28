---
title: "Çoğunluk oyuyla çözme"
source: content/D5-coding-theory/09-reed-muller/05-rmc-majority.md
source_hash: "b2fc871a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{RM}(r, m)$'nin bir kelimesi gönderilir ve bazı harfler yanlış ulaşır. Reed'in çözücüsü bir kod kelimesi aramaz. Katsayıları birbiri ardına, her birini bir oylamayla bulur.

## Bir katsayı için birçok toplam

@lem:rmc-sum gereğince $c$'nin bütün uzay üzerindeki toplamı, $x_1 x_2 \cdots x_m$'nin katsayısıdır. Aynısı bir alt küp üzerinde de işler. $S \subseteq \{1, \dots, m\}$ ve her $i \in S$ için $b_i = 0$ olan bir $b$ noktası için $Q_S(b)$ şöyle tanımlansın:
$$ Q_S(b) = \{ x \in \mathbb{F}_2^m : x_i = b_i \text{, şu değerlerin her biri için: } i \notin S \} . $$ {#eq:rmc-subcube}
$S$'deki koordinatlar serbesttir, dolayısıyla $Q_S(b)$'nin $2^{|S|}$ noktası vardır. $b$ için $2^{m - |S|}$ seçim vardır. Bu $b$'ler için $Q_S(b)$ kümeleri ayrıktır ve bütün noktaları örter.

::: proposition prop:rmc-votes (Oylar) {lean="none: needs the sums of monomials over the subcubes; the proof is long"}
$c$, $\sum_T a_T x_T$ indirgenmiş polinomunun kelimesi olsun. $S$, $S$'yi içeren ve $S$'den büyük olan her $T$ için $a_T = 0$ olacak biçimde bir küme olsun. O zaman $2^{m - |S|}$ tane $b$ noktasının her biri için
$$ \sum_{x \in Q_S(b)} c(x) = a_S . $$ {#eq:rmc-votes}
:::

::: proof
$Q_S(b)$ üzerinde $S$'nin dışındaki değişkenler sabittir. Demek ki $c$ orada, $i \in S$ olan $x_i$ değişkenlerinin bir polinomudur. Bir $a_T x_T$ terimi, yalnızca $T$ kümesi $S$'yi içeriyorsa $x_S$'nin bir katını verir ve varsayım gereğince geriye yalnızca $T = S$ kalır. Demek ki bu polinomda $x_S$'nin katsayısı $a_S$'dir. Ona, $|S|$ değişkenle, @lem:rmc-sum lemmasını uygulayın.
:::

$c$, $\operatorname{RM}(r, m)$'deyse varsayım $|S| = r$ olan her $S$ için geçerlidir. Daha küçük bir $S$ için bozulabilir, dolayısıyla çözücü en büyük dereceyle başlar.

Şimdi $y$ alınan kelime olsun. @eq:rmc-votes toplamlarını $c$ yerine $y$ ile hesaplarız ve her toplama bir oy deriz. Alt küpler ayrıktır, dolayısıyla yanlış bir harf tek bir oyu bozar.

## Reed algoritması

Birinci tur, $|S| = r$ olan bütün $S$'ler için $a_S$'yi bulur. Sonra bu tek terimlileri $y$'den çıkarırız. Katsayıları doğruysa geri kalan, aynı hatalarla $\operatorname{RM}(r - 1, m)$'nin bir kelimesidir ve $r - 1$ derecesiyle devam ederiz. Buna **çoğunluk mantığıyla çözme** (majority logic decoding) denir.

::: algorithm alg:rmc-majority (Reed algoritması)
1. girdi: uzunluğu $2^m$ olan bir $y$ kelimesi ve $r$ mertebesi
2. $s = r, r - 1, \dots, 0$ için:
3. | $|S| = s$ olan her $S$ için: $2^{m-s}$ tane $\sum_{x \in Q_S(b)} y(x)$ oyunu hesaplayın
4. | $|S| = s$ olan her $S$ için: oylarının yarısından çoğu 1 ise $a_S \leftarrow 1$, değilse $a_S \leftarrow 0$
5. | $y \leftarrow y - {}$ $\sum_{|S| = s} a_S x_S$'nin kelimesi
6. çıktı: $|S| \le r$ olan $a_S$ katsayıları
:::

Oy eşitliği 0 sayılır. Programda `Votes(y, S)` oyları listeler.

```go file=examples/D5/reedmuller/reedmuller.go region=majority
for s := r; s >= 0; s-- {
    top := make([]int, len(y)) // the part of degree s
    for S := range y {
        if bits.OnesCount(uint(S)) != s {
            continue
        }
        ones := 0
        for _, v := range Votes(y, S) {
            ones += v
        }
        if 2*ones > 1<<(m-s) {
            a[S], top[S] = 1, 1
        }
    }
    for x, v := range Encode(top) { // subtract this part
        y[x] ^= v
    }
}
```

::: theorem thm:rmc-majority (Reed algoritması uzaklığın yarısına kadar düzeltir) {lean="none: rests on prop:rmc-votes"}
$0 \le r < m$ ve $c \in \operatorname{RM}(r, m)$ olsun. $y$, $c$'den en çok $2^{m-r-1} - 1$ konumda farklıysa @alg:rmc-majority $c$'nin katsayılarını döndürür.
:::

::: proof
$e \le 2^{m-r-1} - 1$ yanlış konumların sayısı olsun. Turlar üzerinde tümevarımla şunu gösteriyoruz: $s$ turunun başında $y$ kelimesi, $c$'nin derecesi en çok $s$ olan terimlerinin kelimesinden $e$ konumda farklıdır. $s = r$ için bu, varsayımdır.

$s$ turunda $|S| = s$ olsun. Derecesi en çok $s$ olan terimlerin kelimesi @prop:rmc-votes önermesinin varsayımını sağlar, dolayısıyla hatalar olmasaydı $2^{m-s}$ oyun hepsi $a_S$ olurdu. En çok $e$ oy bozulmuştur ve $e < 2^{m-r-1} \le 2^{m-s-1}$'dir. Demek ki oyların yarısından azı yanlıştır ve çoğunluk $a_S$'dir. Bu, $|S| = s$ olan her $S$ için geçerlidir. O zaman çıkarma, tam olarak $c$'nin derecesi $s$ olan terimlerini kaldırır ve $e$ hata yerinde kalır.
:::

Hiçbir çözücü, $2^{m-r-1}$ hatadan oluşan her örüntüyü düzeltemez (@exr:rmc-beyond).

::: example ex:rmc-vote ($\operatorname{RM}(2, 4)$'te bir hata)
Kod için $d = 4$'tür ve kod bir hatayı düzeltir. $x_1 x_2 + x_1 x_4 + x_3$'ün $0001 \; 1110 \; 0100 \; 1011$ kelimesini gönderin. $x = (0, 1, 1, 0)$'daki harf yanlış olsun; böylece alıcının elinde $0001 \; 1100 \; 0100 \; 1011$ vardır. $S = \{1, 2\}$ için dört alt küp, dörder harflik bloklardır (@fig:rmc-majority). Toplamları $1, 0, 1, 1$'dir, dolayısıyla bire karşı üç oyla $a_{\{1,2\}} = 1$ olur.

$S = \{1, 4\}$ için oylar $1, 1, 1, 0$'dır. Öteki ikililerin her birinde üç tane 0 oyu ve bir tane 1 oyu vardır. $x_1 x_2 + x_1 x_4$'ü çıkarırız. Şimdi her değişkenin 8 oyu vardır. $x_3$ için bunların yedisi, öteki değişkenlerin her biri için yalnızca biri 1'dir. $x_3$'ü çıkarırız. 16 harf arasında bir tane 1 harfi kalır, dolayısıyla $a_{\varnothing} = 0$'dır.
:::

::: figure fig:rmc-majority {fig=d5-rmc-majority width=1}
@ex:rmc-vote örneğinde $x_1 x_2$'nin katsayısı için oylar. $S = \{1, 2\}$ olan dört paralel $Q_S(b)$ alt küpü, her $(x_3, x_4)$ ikilisi için bir tane olmak üzere, karelerdir. Dolu bir nokta, alınmış bir 1'dir. Yanlış harf kendi karesinin oyunu bozar.
:::

## Program ne gösteriyor

$\operatorname{RM}(2, 5)$ kodu için $d = 8$'dir. 3 hatadan oluşan $\binom{32}{3} = 4960$ örüntü vardır. @thm:rmc-majority teoreminin söylediği gibi, program bunların hepsini düzeltir. 4 hata için teorem hiçbir şey söylemez. 35 960 örüntünün her birinde en az bir katsayıda oy eşitliği ya da yanlış bir çoğunluk vardır, dolayısıyla sonuç yanlış olabilir ve çıktıda bunu gösteren hiçbir şey yoktur.

Bir katsayının oyları, $y$'nin her harfini bir kez kullanır. Demek ki bütün oylar birlikte $k \, 2^m$'den az toplama gerektirir; burada $k$ boyuttur. Bir arama $y$'yi $2^k$ kod kelimesiyle karşılaştırır.

::: check chk:rmc-majority
1. $\operatorname{RM}(1, 4)$ kodunu alın. Her $x_i$'nin kaç oyu vardır, her oy kaç nokta kullanır ve @thm:rmc-majority kaç hataya izin verir?
2. Algoritma neden $\operatorname{RM}(2, 4)$'ün bir kelimesinin $a_{\{1\}}$ katsayısını ilk olarak bulamaz?
3. $\operatorname{RM}(2, 4)$'te iki hatanın oy eşitliğine yol açabileceğini $S = \{1, 2\}$ ile gösterin.
:::

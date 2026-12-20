---
title: Ayrıt boyamaları
source: content/D1-discrete-mathematics/13-colorings-planar/08-edge-colorings.md
source_hash: "8d3ce4f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz takım, her takımın diğer her takımla bir kez karşılaştığı bir turnuva oynuyor. Her turda her takım bir maç yapıyor. Kaç tur gerekir? Takımları $K_8$'in köşeleri, maçları da ayrıtları yapın. Bir tur, hiçbir takımın iki kez oynamadığı maçlardan oluşan bir kümedir, yani bir eşlemedir (@def:matching). Bir fikstür, $K_8$'in 28 ayrıtını eşlemelere böler ve her eşleme bir turdur. Her takım 7 maç yapar, her turda bir maç oynar, bu yüzden en az 7 tur gerekir. 7 turun yettiğini göstereceğiz.

## Ayrıtların boyanması

::: definition def:edge-coloring (Ayrıt boyama)
$G$ bir çizge ve $k \ge 1$ olsun. $G$'nin $k$ renkli bir **ayrıt boyama**sı (edge coloring), $G$'nin ayrıtlarından $\{1, \dots, k\}$ kümesine giden ve ortak bir ucu olan iki ayrıtın farklı renkler aldığı bir fonksiyondur. $G$'nin $k$ renkli bir ayrıt boyamasının var olduğu en küçük $k$ sayısına $G$'nin **kromatik indeks**i (chromatic index) denir ve bu sayı $\chi'(G)$ ile gösterilir.
:::

Bir ayrıt boyamasının her renk sınıfı bir eşlemedir ve $k$ renkli bir ayrıt boyaması, ayrıtların $k$ eşlemeye bölüntüsüdür. Derecesi $d$ olan bir köşede $d$ ayrıt $d$ farklı renk ister. Bu yüzden şu eşitsizlik geçerlidir:
$$ \chi'(G) \ge \Delta(G) . $$ {#eq:col-index-lower}
Açgözlü bir yöntem her ayrıtı, iki ucunda kullanılmayan en küçük renkle boyar. Bir ayrıt en çok $2\Delta(G) - 2$ başka ayrıtla uç paylaşır, bu yüzden bu yöntem en çok $2\Delta(G) - 1$ renk kullanır. Gerçek değer alt sınıra çok daha yakındır. V. G. Vizing bunu 1964'te ispatlamıştır.

::: theorem thm:col-vizing (Vizing teoremi)
Her $G$ çizgesi için $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$ olur.
:::

::: lean thm:col-vizing
:::

Teoremi ispatlamıyoruz; bkz. [@west2001, Kısım 7.1]. İki değer de ortaya çıkar. Çift uzunlukta bir döngüde $\chi' = 2 = \Delta$ olur. Tek uzunlukta bir $C_n$ döngüsünde $\chi' = 3 = \Delta + 1$ olur, çünkü her renk sınıfı $n$ ayrıttan en çok $(n - 1)/2$ tanesini içeren bir eşlemedir, bu yüzden iki sınıf hepsini alamaz.

## Herkesin herkesle oynadığı turnuva

::: proposition prop:col-round-robin (Tam çizgelerin ayrıt boyamaları)
$n \ge 2$ olsun. O zaman $n$ çift ise $\chi'(K_n) = n - 1$, $n$ tek ise $\chi'(K_n) = n$ olur.
:::

::: proof
$n$ çift olsun ve $m = n - 1$ olsun; $m$ tektir. Köşeleri $0, 1, \dots, m - 1$ ve $\infty$ diye adlandırın. Her $r \in \{0, \dots, m - 1\}$ turu için $M_r$ kümesi, $i \ne j$, $i, j < m$ ve $i + j \equiv 2r \pmod{m}$ koşullarını sağlayan $\{i, j\}$ ayrıtlarından ve $\{r, \infty\}$ ayrıtından oluşsun.

$M_r$'nin bir mükemmel eşleme olduğunu gösterelim. $m$ tek olduğu için 2'nin $m$ modülünde tersi vardır. $i < m$ olan bir köşe alın. $M_r$ içindeki eşi, $j \equiv 2r - i \pmod m$ koşulunu sağlayan $j$ olmak zorundadır ve bu $j$ tektir. Bu $j$, ancak ve ancak $2i \equiv 2r$ ise, yani $i = r$ ise $i$'ye eşittir. Böylece $r$'den farklı her $i$'nin $m$'nin altında $i$'den farklı tek bir eşi vardır, $r$'nin ise orada eşi yoktur; $r$, $\infty$ ile eşlenir. Her ayrıt tek bir $M_r$ içinde yer alır, çünkü $r$, $2r \equiv i + j$ ile belirlenir, $\{i, \infty\}$ ayrıtı için ise $r = i$ ile belirlenir. Böylece $m$ tur, $m = n - 1$ renkli bir ayrıt boyaması verir. @eq:col-index-lower eşitsizliğinden $\chi'(K_n) \ge \Delta = n - 1$ olur.

$n$ tek olsun. $K_n$ içindeki bir eşleme en çok $(n - 1)/2$ ayrıt içerir, bu yüzden $k$ eşleme en çok $k(n - 1)/2$ ayrıt içerir. $n(n - 1)/2$ ayrıtın hepsi örtülmelidir, bu yüzden $k \ge n$ olur. Üst sınır için bir köşe ekleyerek $K_{n+1}$'i elde edin, ayrıtlarını $n$ renkle boyayın ve yeni köşeyi yeniden silin.
:::

Aşağıdaki Go fonksiyonu fikstürü kurar. $(m + 1)/2$ sayısının 2'nin $m$ modülündeki tersi olduğunu kullanır, çünkü $2 \cdot (m + 1)/2 = m + 1 \equiv 1$.

```go file=examples/D1/coloring/coloring.go region=roundrobin
m := n - 1 // the number of rounds; n is even
col := make([][]int, n)
for i := range col {
    col[i] = make([]int, n)
}
for i := 0; i < m; i++ {
    for j := i + 1; j < m; j++ {
        r := (i + j) * (m + 1) / 2 % m // the r with 2r = i + j mod m
        col[i][j], col[j][i] = r, r
    }
    col[i][m], col[m][i] = i, i // i meets m in round i, the one round without a partner
}
return col
```

Girişteki sekiz takım için $m = 7$ olur ve 7 numaralı takım $\infty$ rolünü oynar. 0 numaralı turda 0 numaralı takım 7 numaralı takımla oynar; diğer maçlar $\{1, 6\}$, $\{2, 5\}$ ve $\{3, 4\}$'tür, yani toplamı 7, dolayısıyla 7 modülünde 0 olan çiftler.

::: example ex:col-index-examples (Kromatik indeksler)
1. $d$ yapraklı bir yıldızda $\chi' = d$ olur: bütün ayrıtlar merkezi paylaşır ve $d$ renk yeter.
2. $K_{3,3}$ tam iki parçalı çizgesinde $\chi' = 3$ olur. Parçaları $\{u_0, u_1, u_2\}$ ve $\{w_0, w_1, w_2\}$ diye adlandırın ve $u_i w_j$ ayrıtına $i + j \bmod 3$ rengini verin.
:::

İkinci örnek, D. Kőnig'in 1916 tarihli bir teoreminin bir durumudur: her iki parçalı $G$ çizgesinde $\chi'(G) = \Delta(G)$ olur. Bu teorem, Bölüm 12'deki eşlemelerle ilgilidir ve @exr:col-konig-edge alıştırması sizden bunu düzenli iki parçalı çizgeler için ispatlamanızı ister.

::: pitfall pit:col-index-not-chromatic (Kromatik indeks, kromatik sayı değildir)
$\chi(G)$ ve $\chi'(G)$ sembolleri birbirine benzer ama farklı şeyleri ölçer. $d$ yapraklı yıldızda $\chi = 2$ ve $\chi' = d$ olur. $K_4$ tam çizgesinde $\chi = 4$ ve $\chi' = 3$ olur. İki sayıdan biri için bulunan sınırlar diğerine aktarılmaz.
:::

::: check chk:col-edge
1. $\chi'(K_6)$ kaçtır? İspattaki fikstürün 0 numaralı turunu yazın.
2. $\chi'(C_7)$ ve $\chi'(K_7)$ değerlerini bulun.
3. Bir çizgenin derecesi 5 olan bir köşesi var. Kromatik indeksi hakkında ne söyleyebilirsiniz?
:::

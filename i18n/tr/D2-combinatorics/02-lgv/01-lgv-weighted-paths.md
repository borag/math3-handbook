---
title: Bir çizgede ağırlıklı yollar
source: content/D2-combinatorics/02-lgv/01-lgv-weighted-paths.md
source_hash: "e012b15b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, iki nokta arasındaki kafes yollarını tek bir binom katsayısıyla saymıştı. Bu bölüm yol ailelerini, yani aynı anda birkaç yolu, ailedeki hiçbir iki yolun birbirine değmemesi koşuluyla sayar. Ortam, ayrıtları ağırlıklı bir yönlü çizgedir ve ana örnek kafes yollarıdır. Bu kısım çizgeyi, bir yolun ağırlığını ve ağırlıkların toplamlarını bir araya getiren matrisi kurar.

## Döngüsüz yönlü çizgeler

Bir $G$ [yönlü çizge]{.idx}sinin sonlu bir $V$ köşe kümesi ve bir ayrıt kümesi vardır ve her ayrıt bir $u$ köşesinden farklı bir $v$ köşesine gider. $u$'dan $v$'ye en çok bir ayrıta izin veririz ve bunu $u \to v$ diye yazarız. $u$'dan $v$'ye bir [yönlü yol]{.idx}, her $i$ için bir $v_{i-1} \to v_i$ ayrıtı bulunan bir $u = v_0, v_1, \dots, v_r = v$ köşe dizisidir. Uzunluğu $r$'dir ve her $u$ köşesi için $u$'dan $u$'ya uzunluğu 0 olan bir yol vardır. Çizgede bir köşeden yine kendisine giden, uzunluğu en az 1 olan hiçbir yol yoksa çizge [döngüsüz]{.idx} olur.

Döngüsüz bir çizgede bir yol hiçbir köşeyi yinelemez, çünkü iki uğrama arasındaki parça, köşeden yine kendisine giden bir yol olurdu. Dolayısıyla bir yolun en çok $\lvert V \rvert$ köşesi vardır ve yalnızca sonlu sayıda yol vardır. Döngüsüz bir çizgenin ayrıca bir [topolojik sıra]{.idx}sı vardır: her ayrıtın daha önceki bir köşeden daha sonraki bir köşeye gittiği bir köşe listesi. Bir tane bulmak için, içine hiç ayrıt girmeyen bir köşe olduğunu fark edin. Yoksa ayrıtlar boyunca sonsuza kadar geriye yürüyebilirdik ve bir köşe yinelenirdi. Böyle bir köşeyi başa koyun, çıkarın ve işlemi yineleyin.

$R$, $\mathbb{Z}$ ya da polinomlar halkası gibi bir değişmeli halka olsun. Bir ağırlık fonksiyonu, her $u \to v$ ayrıtına $w(u \to v) \in R$ ağırlığını verir.

::: definition def:lgv-path-matrix (Yol matrisi)
$G$, ağırlıkları $R$ değişmeli halkasında olan sonlu ve döngüsüz bir yönlü çizge olsun. Bir $P$ yolunun $w(P)$ [ağırlık]{.idx} değeri, ayrıtlarının ağırlıklarının çarpımıdır ve uzunluğu 0 olan bir yolun ağırlığı 1'dir. $u$ ve $v$ köşeleri için
$$ m(u, v) = \sum_{P \colon u \to v} w(P) , $$
olsun. Toplam, $u$'dan $v$'ye giden bütün yollar üzerinden alınır. $a_1, \dots, a_k$ kaynakları ve $b_1, \dots, b_k$ hedefleri için $M = \bigl( m(a_i, b_j) \bigr)_{i,j=1}^{k}$ ile verilen $k \times k$ matrise **yol matrisi** (path matrix) denir.
:::

::: lean def:lgv-path-matrix
:::

Bütün ağırlıklar 1 olduğunda $m(u, v)$, $u$'dan $v$'ye giden yolların sayısıdır. Değişken olan ağırlıklar, Bölüm 1'de ağırlıklı kümenin ağırlıklarının yaptığı gibi, bir yolun attığı adımları kaydeder.

::: example
@fig:lgv-path-matrix içindeki resim $a_1, a_2, a_3$ kaynaklarını, $v_1, v_2$ iç köşelerini ve $b_1, b_2, b_3$ hedeflerini içeren bir çizgeyi gösteriyor. $a_2 \to v_1$ ayrıtının ağırlığı 2'dir, diğer bütün ayrıtların ağırlığı 1'dir. $a_2$'den $b_2$'ye iki yol vardır: ağırlığı 2 olan $v_1$ üzerinden geçen yol ve ağırlığı 1 olan $v_2$ üzerinden geçen yol. Bu yüzden $m(a_2, b_2) = 3$'tür. $a_1$'den $b_3$'e hiç yol yoktur, bu yüzden $m(a_1, b_3) = 0$'dır. Yol matrisinin tamamı resimde yazılıdır ve determinantı $2 \cdot 5 - 1 \cdot 4 + 0 = 6$'dır.
:::

::: figure fig:lgv-path-matrix {fig=d2-lgv-path-matrix width=1.0}
Üç kaynaklı ve üç hedefli döngüsüz bir çizge. Renkli ayrıtın ağırlığı 2'dir, diğer bütün ayrıtların ağırlığı 1'dir. Sağda $M = \bigl(m(a_i, b_j)\bigr)$ yol matrisi yer alıyor.
:::

## Kafes yolları

Ana örnek $\mathbb{Z}^2$ kafesidir. Bu kafeste $(x, y)$'den $(x + 1, y)$'ye bir ayrıt, yani bir E adımı, ve $(x, y)$'den $(x, y + 1)$'e bir ayrıt, yani bir N adımı vardır. Bu çizgedeki bir yol, @def:lattice-path içindeki gibi bir [[lattice-path|kafes yolu]]dur. Kafes sonsuzdur ama $u$'dan $v$'ye giden bir yol, köşeleri $u$ ve $v$ olan dikdörtgenin içinde kalır. Bu yüzden her sonlu nokta kümesi için yeterince büyük sonlu bir dikdörtgende çalışabiliriz. Her adım $x + y$ değerine 1 ekler, dolayısıyla çizge döngüsüzdür. Bütün ağırlıklar 1 iken @eq:bin-paths-count yol matrisini verir:
$$ m\bigl((a, b), (c, d)\bigr) = \binom{(c - a) + (d - b)}{c - a} , $$ {#eq:lgv-lattice-count}
bu sayı $c < a$ ya da $d < b$ olduğunda 0'dır. Her E adımına $x$, her N adımına $y$ ağırlığı verilirse bu sayının $x^{c-a} y^{d-b}$ katı elde edilir. Adımın konumuna bağlı ağırlıklar ise daha ince sayımlar verir (@exr:lgv-small-matrices).

## Yol matrisini hesaplamak

$a$'dan $v$'ye giden ve uzunluğu en az 1 olan her yol bir $u \to v$ ayrıtıyla biter ve bu ayrıt çıkarılınca $a$'dan $u$'ya giden bir yol kalır. Dolayısıyla
$$ m(a, v) = \sum_{u \to v} m(a, u)\, w(u \to v) \qquad (v \ne a) , $$ {#eq:lgv-recurrence}
ve $m(a, a) = 1$'dir. Bir topolojik sırada, $u \to v$ ayrıtı bulunan bütün $u$ köşeleri $v$'den önce gelir. Bu yüzden köşeler üzerinde bu sırayla yapılan tek bir geçiş, bütün $v$ için $m(a, v)$ değerini hesaplar. `examples/D2/lgv` içindeki `PathMatrix` fonksiyonu köşeleri bir topolojik sıraya göre numaralandırır ve ayrıtlar üzerinde, ilk köşelerine göre sıralanmış hâlde dolaşır:

```go file=examples/D2/lgv/lgv.go region=path-matrix
f := make([]*big.Int, n) // f[v]: the sum of the weights of the paths from s to v
for v := range f {
    f[v] = new(big.Int)
}
f[s].SetInt64(1)
for _, e := range es { // all edges into e.From come earlier
    f[e.To].Add(f[e.To], new(big.Int).Mul(f[e.From], e.W))
}
```

Her kaynak için geçiş, ayrıt sayısıyla orantılı zaman alır, dolayısıyla matrisin tamamı $k$ geçiş alır. Fonksiyonun testi @fig:lgv-path-matrix içindeki çizgeyi kurar ve oradaki matrisi kontrol eder.

Kısım 2, yol matrisinin determinantının yol ailelerini saydığını gösterir. Bir tam sayı matrisinin determinantını kesin olarak isteriz. Rasyonel sayılar üzerinde Gauss yok etmesi işe yarar ama kesirler büyür. Bareiss'in [kesirsiz yok etme]{.idx} yöntemi her elemanı tam sayı olarak tutar. $k$. adımda pivotun altındaki ve sağındaki her elemanı, bir önceki pivota bölünmüş bir $2 \times 2$ determinantla değiştirir. Bölme her zaman tam çıkar, çünkü her yeni eleman özgün matrisin bir minörüdür [@bareiss1968].

::: algorithm alg:lgv-bareiss (Kesirsiz yok etmeyle determinant)
1. girdi: elemanları tam sayı olan $n \times n$ bir $A = (a_{ij})$ matrisi
2. $s \leftarrow 1$, $p \leftarrow 1$
3. $k = 1, 2, \dots, n - 1$ için:
4. | $a_{kk} = 0$ ise: $k$. satır ile $a_{rk} \ne 0$ olan daha sonraki bir $r$ satırının yerini değiştirin ve $s \leftarrow -s$ yapın; böyle bir satır yoksa 0 döndürün
5. | $i, j = k + 1, \dots, n$ için: $a_{ij} \leftarrow (a_{ij} a_{kk} - a_{ik} a_{kj}) / p$
6. | $p \leftarrow a_{kk}$
7. $s \, a_{nn}$ değerini döndürün
:::

```go file=examples/D2/lgv/lgv.go region=bareiss
sign, prev := 1, big.NewInt(1)
for k := 0; k < n-1; k++ {
    if a[k][k].Sign() == 0 { // find a row with a nonzero pivot
        p := k + 1
        for p < n && a[p][k].Sign() == 0 {
            p++
        }
        if p == n {
            return new(big.Int)
        }
        a[k], a[p] = a[p], a[k]
        sign = -sign
    }
    for i := k + 1; i < n; i++ {
        for j := k + 1; j < n; j++ {
            t := new(big.Int).Mul(a[i][j], a[k][k])
            t.Sub(t, new(big.Int).Mul(a[i][k], a[k][j]))
            a[i][j] = t.Quo(t, prev) // exact
        }
    }
    prev = a[k][k]
}
d := new(big.Int).Set(a[n-1][n-1])
if sign < 0 {
    d.Neg(d)
}
```

Algoritma tam sayılar üzerinde $O(n^3)$ işlem kullanır ve tam sayılar $A$'nın minörleri kadar küçük kalır. Test, `Det` sonucunu bilinen determinantlarla, satır değişimi gerektirenler de dahil olmak üzere karşılaştırır.

::: check chk:lgv-weighted-paths
1. @fig:lgv-path-matrix içinde $a_2$'den $b_1$'e giden yolları listeleyin ve $m(a_2, b_1)$ değerini bulun.
2. Kafeste $(0, 0), (1, 0)$ kaynaklarının ve $(2, 2), (3, 2)$ hedeflerinin yol matrisini ve determinantını bulun.
:::

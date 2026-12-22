---
title: AVL ağaçları
source: content/D12-algorithms/04-data-structures/04-dst-avl.md
source_hash: "410fe5b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ düğümlü bir arama ağacının yüksekliği en az $\log_2(n + 1) - 1$'dir (@prop:tree-binary-height) ve bir yolun yüksekliği $n - 1$'dir. Dengeli bir arama ağacı, her ekleme ve silmeden sonra yüksekliğini $O(\log n)$ düzeyinde tutar. Biçimini döndürmelerle değiştirir ve döndürmeler anahtarların sırasını korur. Adelson-Velsky ve Landis'in AVL ağacı [@adelson1962] ilk dengeli arama ağacıdır.

## Döndürmeler

$y$, sol çocuğu $x$ olan bir arama ağacı düğümü olsun. $A$ ve $B$, $x$'in sol ve sağ alt ağacı, $C$ de $y$'nin sağ alt ağacı olsun. $y$ düğümünde yapılan sağa döndürme, $x$'i $y$'nin yerine koyar, $y$'yi $x$'in sağ çocuğu yapar ve $B$'yi $y$'nin sol alt ağacı yapar. $x$ düğümünde yapılan sola döndürme bunu geri alır. İkisinin her birine **ağaç döndürme** (tree rotation) denir. @fig:dst-rotation ikisini de gösteriyor.

::: figure fig:dst-rotation {fig=d12-dst-rotation width=0.85}
$y$ düğümünde sağa döndürme ve onu geri alan, $x$ düğümünde sola döndürme. $A$, $B$ ve $C$ alt ağaçları blok olarak taşınır. Sıralı gezinti dizisi her iki yanda da $A, x, B, y, C$'dir. Sağa döndürmede $A$'nın düğümleri bir düzey yukarı çıkar, $C$'nin düğümleri bir düzey aşağı iner.
:::

::: proposition prop:dst-rotation (Döndürmeler sırayı korur)
Bir döndürme üç bağlantıyı $O(1)$ adımda değiştirir. Ağacın sıralı gezinti dizisini korur. Bu yüzden bir ikili arama ağacında yapılan döndürme, aynı anahtarlara sahip bir ikili arama ağacı verir.
:::

::: proof
Sağa döndürme, $y$'nin üst bağlantısını $x$'e, $x$'in sağ bağlantısını $y$'ye ve $y$'nin sol bağlantısını $B$'ye çevirir. Döndürmeden önce alt ağacın sıralı gezinti dizisi $A, x, B, y, C$'dir: $y$'nin sol alt ağacı $A, x, B$ dizisini verir. Döndürmeden sonra $x$, sol alt ağacı $A$'dan sonra ve dizisi $B, y, C$ olan sağ alt ağacından önce gelir. Yani dizi yine $A, x, B, y, C$'dir ve ağacın geri kalanı değişmez. Son iddia @prop:dst-inorder önermesinden çıkar.
:::

::: lean prop:dst-rotation
:::

## Denge koşulu

::: definition def:dst-avl (AVL ağacı)
Her düğümde sol ve sağ alt ağacın yüksekliklerinin en çok 1 farklı olduğu ikili arama ağacına **AVL ağacı** (AVL tree) denir. Boş alt ağacın yüksekliği $-1$'dir.
:::

::: lean def:dst-avl
:::

Her düğüm yüksekliğini saklar, böylece bir düğümdeki dengeyi kontrol etmek $O(1)$ adım sürer. Soru, yüksekliği $h$ olan bir AVL ağacının en az kaç düğümlü olabileceğidir. $N(h)$, yüksekliği $h$ olan bir AVL ağacının en az düğüm sayısı olsun. O zaman $N(0) = 1$ ve $N(1) = 2$. Yüksekliği $h \ge 2$ olan en küçük ağacın bir alt ağacının yüksekliği $h - 1$'dir. Küçük kalması için öbür alt ağacın yüksekliği $h - 2$'dir ve ikisi de kendi yüksekliklerinin en küçük AVL ağaçlarıdır. Böylece
$$
N(h) = N(h - 1) + N(h - 2) + 1 \quad (h \ge 2) .
$$
Değerler $1, 2, 4, 7, 12, 20, 33, \dots$'tür ve @fig:dst-avl-fibonacci, $h \le 4$ için ağaçları gösteriyor.

::: figure fig:dst-avl-fibonacci {fig=d12-dst-avl-fibonacci width=1.0}
Yükseklikleri 0'dan 4'e kadar olan en küçük AVL ağaçları; düğüm sayıları $n = 1, 2, 4, 7, 12$. $h \ge 2$ için kökün solunda yüksekliği $h - 1$ olan ağaç, sağında yüksekliği $h - 2$ olan ağaç vardır. Her ağacın kökü gölgelidir. Büyüklükler $F_{h+3} - 1$'dir.
:::

::: theorem thm:dst-avl-height (AVL ağacının yüksekliği)
Yüksekliği $h$ olan bir AVL ağacının en az $F_{h+3} - 1$ düğümü vardır. Burada $F_k$, $k$. [[fibonacci-number|Fibonacci sayısı]]dır. Bu yüzden $n$ düğümlü bir AVL ağacının yüksekliği şu koşulu sağlar:
$$
h < 1.4405 \log_2(n + 2) - 1.3277 < 1.45 \log_2(n + 2) .
$$
:::

::: proof
İndirgeme bağıntısının iki yanına 1 ekleyin: $N(h) + 1 = (N(h-1) + 1) + (N(h-2) + 1)$. $N(0) + 1 = 2 = F_3$ ve $N(1) + 1 = 3 = F_4$ ile tümevarım $N(h) + 1 = F_{h+3}$ verir. [[golden-ratio|Altın oran]] $\phi = (1 + \sqrt5)/2$ ve $\psi = (1 - \sqrt5)/2$ olsun. Binet formülü (@thm:binet) gereğince $F_k = (\phi^k - \psi^k)/\sqrt5 > \phi^k/\sqrt5 - 1$'dir, çünkü $|\psi| < 1$. Böylece
$$
n + 2 \ge N(h) + 2 = F_{h+3} + 1 > \phi^{h+3}/\sqrt5 .
$$
$\phi$ tabanında logaritma alın: $h < \log_\phi(n + 2) + \log_\phi \sqrt5 - 3$. Burada $\log_\phi x = \log_2 x / \log_2 \phi$ ve $1/\log_2 \phi = 1.44042\ldots$, ayrıca $\log_\phi \sqrt5 - 3 = -1.32772\ldots$. Bu da sınırı verir.
:::

::: lean thm:dst-avl-height
:::

Sınır gerçeğe yakındır: @fig:dst-avl-fibonacci içindeki ağaçların yüksekliği $h$ ve düğüm sayısı $F_{h+3} - 1$'dir. Yani bir AVL ağacı mükemmel bir ağaçtan yaklaşık $\%44$ daha yüksek olabilir, ama daha fazla değil. Search, Min ve Successor işlemleri $O(\log n)$ adım tutar.

## Ekleme

Bir ekleme bir yaprak ekler ve yeni yapraktan köke giden yoldaki düğümlerin yüksekliklerini artırabilir. Böyle bir düğümde iki alt ağacın yüksekliği 2 farklı olabilir. Bir ya da iki döndürme, dengesi bozulan en alttaki düğümü onarır ve sonra bütün ağaç yeniden dengelidir.

::: algorithm alg:dst-avl-insert (AVL ağacına ekleme)
Girdi: her düğümde yüksekliği saklanan bir AVL ağacı ve bir $k$ anahtarı.

1. $k$'yi ikili arama ağacındaki gibi, yüksekliği 0 olan yeni bir yaprak olarak ekleyin
2. yeni yapraktan köke giden yoldaki her $x$ düğümü için:
3. $\quad$ $x$'in yüksekliğini çocuklarının yüksekliklerinden yeniden hesaplayın
4. $\quad$ $x$'in sol alt ağacı 2 daha yüksekse, $\ell$, $x$'in sol çocuğu olsun:
5. $\quad\quad$ $\ell$'nin sağ alt ağacı soldakinden daha yüksekse $\ell$ düğümünde sola döndürün
6. $\quad\quad$ $x$ düğümünde sağa döndürün ve durun
7. $\quad$ $x$'in sağ alt ağacı 2 daha yüksekse, 4'ten 6'ya kadar olan satırları sol ile sağın yerini değiştirerek uygulayın
:::

$x$, 1. satırdan sonra dengesi bozulan en alttaki düğüm olsun ve yüksek alt ağaç solda olsun. Eklemeden önce sol alt ağacın yüksekliği $h + 1$, sağ alt ağaç $R$'nin yüksekliği $h$ idi. Şimdi sol çocuk $\ell$'nin yüksekliği $h + 2$'dir. $\ell$'nin bir alt ağacının yüksekliği $h + 1$, ötekinin yüksekliği $h$'dir, çünkü $\ell$ dengededir ve yüksekliği artmıştır. Yüksek olan $\ell$'nin sol alt ağacıysa, $x$ düğümündeki sağa döndürme $\ell$'yi en üste koyar. Sol alt ağacının yüksekliği $h + 1$'dir ve yeni sağ çocuğu $x$, yüksekliği $h$ olan iki alt ağaç taşır. Yüksek olan sağ alt ağaçsa ve kökü $g$ ise, iki döndürme $g$'yi en üste koyar. Çocukları $\ell$ ve $x$'in her biri, yükseklikleri $h$ ile $h$ ya da $h - 1$ olan iki alt ağaç alır. Her iki durumda da her düğüm dengededir ve alt ağacın yüksekliği, eklemeden önce olduğu gibi $h + 2$'dir. Bu yüzden onun üstündeki düğümler yüksekliklerini korur ve ekleme en çok bir tek döndürme ya da bir çift döndürme yapar.

```go file=examples/D12/dict/avl.go region=avl-insert
func (t *AVL) insert(x *avlNode, k int) *avlNode {
    if x == nil {
        t.n++
        return &avlNode{key: k}
    }
    switch {
    case k < x.key:
        x.left = t.insert(x.left, k)
    case k > x.key:
        x.right = t.insert(x.right, k)
    default:
        return x
    }
    return t.rebalance(x)
}

func (t *AVL) rebalance(x *avlNode) *avlNode {
    fix(x)
    switch ht(x.left) - ht(x.right) {
    case 2: // the left side is too high
        if ht(x.left.left) < ht(x.left.right) {
            x.left = t.rotateLeft(x.left) // first half of a double rotation
        }
        return t.rotateRight(x)
    case -2: // the right side is too high
        if ht(x.right.right) < ht(x.right.left) {
            x.right = t.rotateRight(x.right)
        }
        return t.rotateLeft(x)
    }
    return x
}
```

Go metodu, yukarı dönüş yolundaki her düğümde `rebalance` çağırır ve dengede olan bir düğümün yalnızca yüksekliği yeniden hesaplanır. @thm:dst-avl-height ve @prop:dst-rotation gereğince bir ekleme $O(\log n)$ adım tutar ve arama ağacı özelliğini korur. Test, 20 000 sıralı anahtar ve 20 000 rastgele anahtar ekler. Her eklemeden sonra sırayı, dengeyi ve saklanan yükseklikleri kontrol eder, en çok 2 döndürme yapıldığını kontrol eder ve $n \ge F_{h+3} - 1$ koşulunu kontrol eder. Silme, bir düğümü @alg:dst-bst-delete ile aynı biçimde kaldırır ve köke giden yolu aynı biçimde onarır. Bir silme, onarılan alt ağacın yüksekliğini azaltabilir, bu yüzden onarım yol boyunca yukarı sürebilir ve toplamda $O(\log n)$ döndürme yapılır (@exr:dst-avl-paper).

::: check chk:dst-avl
1. Kökü 5, çocukları 3 ve 8 olan, 3'ün altında 1, 8'in altında 9 ve 10 yaprakları bulunan ağaç bir AVL ağacı mıdır? Bir arama ağacı mıdır?
2. Yüksekliği 6 olan bir AVL ağacının en az düğüm sayısı kaçtır?
3. Boş bir AVL ağacına 3, 2, 1 anahtarlarını ekleyin. Hangi döndürme, hangi düğümde olur?
:::

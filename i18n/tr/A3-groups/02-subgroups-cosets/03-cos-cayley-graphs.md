---
title: Cayley çizgeleri
source: content/A3-groups/02-subgroups-cosets/03-cos-cayley-graphs.md
source_hash: "87503903"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Cayley tablosu bir grubun bütün $n^2$ çarpımını listeler ve $n = 24$ için bu şimdiden 576 eleman eder. Bir üreteç kümesi daha azıyla daha çok şey söyler. Her eleman için bir nokta çizin ve her üreteç $s$ için $x$'ten $xs$'e bir ok çizin. Ortaya grubun bir haritası çıkar: $e$'den başlayıp oklar boyunca yapılan bir yürüyüş, üreteçlerle bir kelime yazar ve kelimenin adlandırdığı elemanda biter.

## Tanım

::: definition def:cos-cayley-graph (Cayley çizgesi)
$G$ bir grup ve $S$, $G$'nin bir alt kümesi olsun. $G$'nin $S$ için **Cayley çizgesi** (Cayley graph), $G$'nin her elemanı için bir köşeye sahiptir. $G$'nin her $x$ elemanı ve $S$'nin her $s$ elemanı için de $x$'ten $xs$'e giden, $s$ etiketli bir ok vardır.
:::

::: lean def:cos-cayley-graph
:::

Her üretece kendi rengini ya da çizgi biçimini veririz. $s^2 = e$ olduğunda, $x$'ten $xs$'e giden ok ile $xs$'ten $xs \cdot s = x$'e geri dönen ok çift olarak gelir ve bu çifti okbaşsız tek bir çizgi olarak çizeriz. $x$'ten başlayıp $s_1, \dots, s_k$ etiketli okları izleyen ve $s_i^{-1}$ kullanmak için $s_i$ etiketli bir oku geriye doğru da katedebilen bir yürüyüş, $x s_1^{\pm 1} \cdots s_k^{\pm 1}$ elemanında biter. Böylece @prop:cos-words bu çizgeler hakkındaki ilk olguyu verir.

::: proposition prop:cos-cayley-connected (Üreteçler ve bağlantılı çizgeler)
$G$'nin $S$ için Cayley çizgesi, okların yönleri yok sayıldığında, ancak ve ancak $S$, $G$'yi üretiyorsa bağlantılıdır.
:::

::: proof
$e$'ye bir yürüyüşle bağlanan köşeler $S$'deki kelimelerdir, bu yüzden @prop:cos-words gereğince $\langle S \rangle$'yi oluştururlar. $\langle S \rangle = G$ ise her köşe $e$'ye bağlıdır, dolayısıyla herhangi iki köşe $e$ üzerinden bağlıdır. Çizge bağlantılı ise her eleman $e$'ye bağlıdır, yani $\langle S \rangle = G$.
:::

::: lean prop:cos-cayley-connected
:::

Çizge her köşeden aynı görünür. Bir $g$ elemanıyla soldan çarpmak $x$ köşesini $gx$'e, $x$'ten $xs$'e giden oku da $gx$'ten $gxs$'e giden, aynı etiketli oka gönderir. Böylece her $g$ bütün çizgeyi etiketleri koruyarak kendi üzerine taşır ve $e$'yi $g$'ye götürür.

## Örnekler

$\mathbb{Z}/n$'nin $S = \{1\}$ için Cayley çizgesi $n$ oktan oluşan bir döngüdür: $0 \to 1 \to \dots \to n - 1 \to 0$. Bu, Bölüm 1'deki saattir ve devirli gruplara adını verir.

$r$ ve $s$ üreteçleriyle $D_n$ için $r^k$ elemanlarını iç bir $n$-genin köşelerine, $r^k s$ elemanlarını aynı açıdaki dış bir $n$-genin köşelerine koyun. $r$ okları iç $n$-gende $r^k$'den $r^{k+1}$'e gider. Dış $n$-gende geriye doğru giderler: @prop:grp-dihedral-relations içindeki $sr = r^{-1}s$ bağıntısı gereğince $(r^k s) r = r^k (s r) = r^k r^{-1} s = r^{k-1} s$. $s$ çizgileri $r^k$'yi $r^k s$'e bağlar. @fig:cos-cayley-dihedral içindeki resim $D_6$'yı gösterir.

::: figure fig:cos-cayley-dihedral {fig=a3-cos-cayley-dihedral width=0.55}
$D_6$'nın $r$ (oklar) ve $s$ (kesikli) üreteçleri için Cayley çizgesi. Oklar, dönmelerin oluşturduğu iç altıgende saat yönünün tersine, yansımaların oluşturduğu dış altıgende saat yönünde gider.
:::

Bir grubun çok sayıda üreteç kümesi vardır ve her biri kendi çizgesini verir. @fig:cos-cayley-s3 içindeki resim $S_3$'ü iki kez çizer. $(1\ 2\ 3)$ ve $(1\ 2)$ için çizge, $D_3$'ün çizgesidir: zıt yönlü oklara sahip iki üçgen. $(1\ 2)$ ve $(2\ 3)$ transpozisyonları için çizge, kenarları iki üreteç arasında dönüşümlü olan bir altıgendir. Altıgenin çevresinde bir tur yürüyüş $(1\ 2)(2\ 3)(1\ 2)(2\ 3)(1\ 2)(2\ 3) = e$ verir ve bu, üreteçler arasında bir bağıntıdır.

::: figure fig:cos-cayley-s3 {fig=a3-cos-cayley-s3 width=0.95}
$S_3$'ün iki Cayley çizgesi. Solda üreteçler $(1\ 2\ 3)$ (oklar) ve $(1\ 2)$ (kesikli). Sağda $(1\ 2)$ (düz) ve $(2\ 3)$ (kesikli). Bir ayrıt $x$'i, $x$ ile üretecin çarpımına bağlar.
:::

Toplama altında tam sayı ikililerinden oluşan $\mathbb{Z}^2$ grubu $(1, 0)$ ve $(0, 1)$ ile üretilir. Cayley çizgesi @fig:cos-cayley-z2 içindeki kare ızgaradır. Izgaranın her küçük karesi kapanır, çünkü $x + (1, 0) + (0, 1) = x + (0, 1) + (1, 0)$. @fig:cos-cayley-s3 içindeki soldaki $S_3$ çizgesinde “önce $(1\ 2\ 3)$, sonra $(1\ 2)$” yürüyüşü ile ters sıradaki yürüyüş farklı köşelerde biter: grup değişmeli değildir.

::: figure fig:cos-cayley-z2 {fig=a3-cos-cayley-z2 width=0.85}
$\mathbb{Z}^2$'nin $(1, 0)$ (sağa oklar) ve $(0, 1)$ (yukarı kesikli oklar) için Cayley çizgesinden bir pencere. $(0, 0)$'dan çıkan iki kalın yürüyüş aynı adımları farklı sıralarla kullanır ve aynı $(2, 1)$ noktasında biter.
:::

## Kuaterniyon grubu

Hamilton'un kuaterniyonları, $D_4$ olmayan, mertebesi 8 olan bir grup verir.

::: definition def:cos-quaternion (Kuaterniyon grubu)
Çarpımı şu kurallarla verilen $\{1, -1, i, -i, j, -j, k, -k\}$ kümesine **kuaterniyon grubu** (quaternion group) denir ve bu grup $Q_8$ ile gösterilir:
$$ i^2 = j^2 = k^2 = -1, \qquad ij = k, \quad jk = i, \quad ki = j, \qquad ji = -k, \quad kj = -i, \quad ik = -j , $$ {#eq:cos-quaternion-rules}
Burada $1$ birim elemandır, $-1$ her elemanla değişmelidir, $(-1)^2 = 1$ ve $-x$, $(-1)x$ demektir.
:::

::: lean def:cos-quaternion
:::

Kurallardan çarpımın birleşmeli olduğu açık değildir. Bir model bunu çözer. Karmaşık elemanlı şu $2 \times 2$ matrisleri alın:
$$ \mathbf{1} = \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \quad \mathbf{i} = \begin{bmatrix} i & 0 \\ 0 & -i \end{bmatrix}, \quad \mathbf{j} = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \quad \mathbf{k} = \begin{bmatrix} 0 & i \\ i & 0 \end{bmatrix} , $$
Burada matrislerin içinde $i^2 = -1$'dir. Kısa bir hesap $\mathbf{i}^2 = \mathbf{j}^2 = \mathbf{k}^2 = -\mathbf{1}$, $\mathbf{i}\mathbf{j} = \mathbf{k}$, $\mathbf{j}\mathbf{k} = \mathbf{i}$ ve $\mathbf{k}\mathbf{i} = \mathbf{j}$ sonuçlarını verir, diğer kurallar bunlardan çıkar. Böylece $\pm\mathbf{1}$, $\pm\mathbf{i}$, $\pm\mathbf{j}$, $\pm\mathbf{k}$ ile gösterilen sekiz matris @eq:cos-quaternion-rules kurallarıyla çarpılır. Çarpım altında kapalıdırlar ve matris çarpımı birleşmelidir. Demek ki $Q_8$ bir gruptur ve tersinir karmaşık $2 \times 2$ matrislerin bir alt grubudur.

$Q_8$'de $-1$ elemanının mertebesi 2'dir ve $\pm i$, $\pm j$, $\pm k$ altı elemanının mertebesi 4'tür, çünkü kareleri $-1$'dir. Yani $Q_8$'in mertebesi 2 olan tek bir elemanı varken $D_4$'ün böyle beş elemanı vardır. @prop:grp-isomorphism-invariants gereğince $Q_8 \not\cong D_4$. İki grubun da mertebesi 8'dir ve ikisi de değişmeli değildir, çünkü $ij = k \neq -k = ji$. Grup $i$ ve $j$ ile üretilir, çünkü $k = ij$ ve $-1 = i^2$.

## Üretilen alt grubu hesaplamak

Cayley çizgesi, sonlu bir grupta $\langle S \rangle$ için bir algoritma verir: $e$'den başlayın ve yeni bir şey çıkmayana kadar okları izleyin. Bu, çizgede bir genişlik öncelikli aramadır. Bölüm 1'de kapanış soldan çarpıyordu; `subgroups` paketi, çizgenin okları gibi sağdan çarpar ve bir Cayley tablosunun indeksleriyle çalışır.

::: algorithm alg:cos-closure (Bir kümenin ürettiği alt grup)
1. $e$'yi bir $L$ listesine koyun ve görüldü diye işaretleyin
2. $L$'nin her $x$ elemanı için, sırayla
3. | $S$'deki her $g$ üreteci için $y = xg$ olsun
4. | | $y$ görülmediyse onu işaretleyin ve $L$'nin sonuna ekleyin
5. $L$'yi döndürün
:::

```go file=examples/A3/subgroups/subgroups.go region=closure
seen := map[int]bool{0: true}
found := []int{0}
for next := 0; next < len(found); next++ {
    x := found[next]
    for _, g := range gens {
        y := t[x][g] // first g, then x
        if !seen[y] {
            seen[y] = true
            found = append(found, y)
        }
    }
}
```

$L$'nin her elemanı üreteçlerin bir çarpımıdır, dolayısıyla $L \subseteq \langle S \rangle$. Üreteçlerin her $g_1 \cdots g_k$ çarpımına, $g_1 \cdots g_{k-1}$'den bir ok boyunca ulaşılır, bu yüzden $k$ üzerinde tümevarımla çarpım $L$'dedir. Grup sonlu olduğundan @prop:cos-finite-subgroup bu çarpımların $\langle S \rangle$'yi oluşturduğunu gösterir. Yapılan iş, $\langle S \rangle$'nin bir elemanı ile bir üreteçten oluşan her ikili için tablodan bir okumadır.

::: check chk:cos-cayley-graphs
1. $\mathbb{Z}/6$'nın $S = \{2, 3\}$ için Cayley çizgesini çizin. Bağlantılı mıdır?
2. @fig:cos-cayley-dihedral içindeki $D_6$ çizgesinde $e$'den başlayarak $r, r, s, r$ yürüyüşünü izleyin. Nerede biter?
3. $Q_8$'de $ij$, $ji$ ve $(ij)^2$ değerlerini hesaplayın.
:::

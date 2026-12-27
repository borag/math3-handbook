---
title: Kompleksler ve homoloji
source: content/A6-modules/02-exact-sequences/07-exsq-homology.md
source_hash: "0571d557"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Zincir kompleksleri

Bir tam dizide her dönüşümün görüntüsü, bir sonrakinin çekirdeğidir. Çoğu zaman yalnızca görüntünün çekirdeğin içinde kaldığını biliriz ve ikisi arasındaki aralık bilgi taşır.

::: definition def:exsq-chain-complex (Zincir kompleksi ve homoloji)
Sol $R$-modüllerin bir **zincir kompleksi** (chain complex) $C$, her $k$ için $d_k d_{k+1} = 0$ koşulunu sağlayan, modüllerden ve homomorfizmalardan oluşan şu dizidir:
$$ \cdots \to C_{k+1} \xrightarrow{d_{k+1}} C_k \xrightarrow{d_k} C_{k-1} \to \cdots $$
$d_k$ dönüşümlerine *sınır dönüşümleri* denir. $\operatorname{im} d_{k+1} \subseteq \ker d_k$ olduğundan şu bölüm modülünü kurabiliriz:
$$ H_k(C) = \ker d_k / \operatorname{im} d_{k+1}, $$ {#eq:exsq-homology}
bu bölüm modülüne, $C$ için $k$ derecesinde **kompleksin homolojisi** (homology of a complex) denir. Komplekslerin bir *zincir dönüşümü* $f: A \to B$, her $k$ için $d_k f_k = f_{k-1} d_k$ koşulunu sağlayan $f_k: A_k \to B_k$ homomorfizmalarından oluşan bir ailedir.
:::

::: lean def:exsq-chain-complex
:::

Bir kompleks ancak ve ancak $H_k(C) = 0$ ise $C_k$ teriminde tamdır. Bir zincir dönüşümü $\ker d_k$ modülünü $\ker d_k$ içine, $\operatorname{im} d_{k+1}$ modülünü $\operatorname{im} d_{k+1}$ içine gönderir. Bu yüzden bir $H_k(f): H_k(A) \to H_k(B)$ homomorfizması doğurur ve $H_k(f)[x] = [f_k(x)]$ olur. Aşağıdaki komplekslerin çoğunda $k < 0$ için ve büyük $k$ için $C_k = 0$ olur.

## Çember ve üçgen

İlk kompleksler şekillerden gelir. Köşeleri $v_0, v_1, v_2$, ayrıtları $e_{01}, e_{02}, e_{12}$ olan ve $e_{ij}$ ayrıtı $v_i$'den $v_j$'ye giden üçgeni ve bir $f$ yüzünü alın. $C_0 = \mathbb{Z}^3$ olsun ve tabanı köşeler olsun. $C_1 = \mathbb{Z}^3$ olsun ve tabanı ayrıtlar olsun. $C_2 = \mathbb{Z}$ olsun ve tabanı $f$ olsun. Bir ayrıtın sınırı, bitiş noktası eksi başlangıç noktasıdır. Yüzün sınırı, ayrıtlarının toplamıdır ve her ayrıt, yüzün çevresindeki yönünün işaretini taşır:
$$ d_1(e_{ij}) = v_j - v_i, \qquad d_2(f) = e_{12} - e_{02} + e_{01}. $$ {#eq:exsq-triangle}
O hâlde $d_1 d_2(f) = (v_2 - v_1) - (v_2 - v_0) + (v_1 - v_0) = 0$ olur, yani bu bir komplekstir. @fig:exsq-triangle içindeki resim üçgeni ve matrislerini gösteriyor. Yüz olmadan $C_2 = 0$ olur ve kompleks *çemberdir*: üçgenin üç ayrıtı ve köşeleri kapalı bir ilmek oluşturur.

::: figure fig:exsq-triangle {fig=a6-exsq-triangle width=0.9}
Köşeleri $v_0, v_1, v_2$ olan, $i < j$ için $v_i$'den $v_j$'ye giden $e_{ij}$ ayrıtlarına ve $f$ yüzüne sahip üçgen. Sınır matrisleri $d_1(e_{ij}) = v_j - v_i$ ve $d_2(f) = e_{12} - e_{02} + e_{01}$ ile verilir.
:::

::: proposition prop:exsq-circle-homology (Çember ve üçgen) {lean="none: the homology needs the cellular chain complex of the circle and its maps, which are not in Lean yet"}
Çemberde $H_0 \cong \mathbb{Z}$ ve $H_1 \cong \mathbb{Z}$ olur ve $H_1$, $z = e_{01} + e_{12} - e_{02}$ ilmeğinin sınıfı tarafından üretilir. Dolu üçgende $H_0 \cong \mathbb{Z}$, $H_1 = 0$ ve $H_2 = 0$ olur.
:::

::: proof
*0 derecesi.* $d_1$'in görüntüsü $v_1 - v_0$ ve $v_2 - v_0$ ile gerilir, çünkü $v_2 - v_1$ bunların farkıdır. $\varepsilon(a v_0 + b v_1 + c v_2) = a + b + c$ ile tanımlanan $\varepsilon: \mathbb{Z}^3 \to \mathbb{Z}$ dönüşümü örtendir ve ikisini de sıfırlar. Çekirdeği $\operatorname{im} d_1$'dir: $a + b + c = 0$ ise $a v_0 + b v_1 + c v_2 = b(v_1 - v_0) + c(v_2 - v_0)$ olur. Böylece iki komplekste de $H_0 = \mathbb{Z}^3 / \operatorname{im} d_1 \cong \mathbb{Z}$ olur.

*1 derecesi.* $x = a e_{01} + b e_{02} + c e_{12}$ olsun. O zaman $d_1(x) = -(a + b) v_0 + (a - c) v_1 + (b + c) v_2$ olur ve bu, ancak ve ancak $c = a$ ve $b = -a$ ise $0$'dır. Yani $\ker d_1 = \mathbb{Z} z$ olur. Çemberde $\operatorname{im} d_2 = 0$ ve $H_1 = \mathbb{Z} z \cong \mathbb{Z}$ olur. Üçgende $d_2(f) = z$ olduğundan $H_1 = 0$ olur.

*2 derecesi.* Üçgende $d_2$ birebirdir, bu yüzden $H_2 = \ker d_2 = 0$ olur.
:::

Çemberin $H_1$ grubunun üreteci, çemberin çevresini dolaşan ilmektir. Üçgeni doldurmak ilmeği bir sınır yapar ve sınıf yok olur. Homoloji delikleri böyle sayar ve G5 Cebirsel Topoloji bunun üzerine kurulur.

## Smith normal biçiminden homoloji

$\mathbb{Z}$ üzerinde, sonlu serbest modüllerden oluşan bir kompleksin homolojisi, matrislerinin Smith normal biçimlerinden okunabilir (A4, @thm:snf-smith).

::: proposition prop:exsq-homology-smith (Smith biçimlerinden homoloji) {lean="none: the proof needs the Smith form of a matrix as a product with invertible matrices, which Mathlib does not have"}
$C$, $C_k = \mathbb{Z}^{n_k}$ olan bir kompleks olsun ve $r_k$, $d_k$'nin rankı olsun. $s_1, \dots, s_{r_{k+1}}$, $d_{k+1}$'in Smith normal biçiminin sıfırdan farklı köşegen elemanları olsun. O zaman şu izomorfizma vardır:
$$ H_k(C) \cong \mathbb{Z}^{\,n_k - r_k - r_{k+1}} \oplus \mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}}. $$ {#eq:exsq-homology-smith}
:::

::: proof
$d_k$'nin görüntüsü $\mathbb{Z}^{n_{k-1}}$'in bir alt modülüdür, bu yüzden serbesttir (@thm:snf-submodule-free) ve rankı $r_k$'dir. $0 \to \ker d_k \to C_k \to \operatorname{im} d_k \to 0$ dizisi serbest bir modülde bittiği için parçalanır (@prop:modh-free-splits): $C_k = \ker d_k \oplus W$ ve $W \cong \mathbb{Z}^{r_k}$ olur. $\operatorname{im} d_{k+1} \subseteq \ker d_k$ olduğundan
$$ C_k / \operatorname{im} d_{k+1} \cong H_k(C) \oplus \mathbb{Z}^{r_k}. $$
Smith normal biçimi, $C_k$ için bir $e_1, \dots, e_{n_k}$ tabanı verir ve $s_1 e_1, \dots, s_{r_{k+1}} e_{r_{k+1}}$ elemanları $\operatorname{im} d_{k+1}$ için bir tabandır. @cor:snf-quotient-of-stacked ile sol taraf $\mathbb{Z}/s_1 \oplus \cdots \oplus \mathbb{Z}/s_{r_{k+1}} \oplus \mathbb{Z}^{n_k - r_{k+1}}$ olur. İki tarafı @thm:snf-uniqueness ile karşılaştırın. $H_k(C)$'nin burulması $\mathbb{Z}/s_i$ gruplarının toplamıdır ve rankı $n_k - r_{k+1} - r_k$'dir.
:::

$s_i = 1$ elemanları sıfır toplam terimleri verir. $n_k - r_k - r_{k+1}$ sayısı, $C$'nin $k$-inci *Betti sayısıdır*.

::: algorithm alg:exsq-homology (Serbest ℤ-modüllerden oluşan bir kompleksin homolojisi) {lean="none: the proof that the method is correct rests on homology from the Smith form, which is not in Lean yet"}
Girdi: $n_0, \dots, n_t$ rankları ve $d_1, \dots, d_t$ dönüşümlerinin tam sayı matrisleri; $d_k$ matrisinin $n_{k-1}$ satırı ve $n_k$ sütunu vardır. Çıktı: her $H_k$ için Betti sayısı ve burulma.

1. Boyutları kontrol edin ve her $k$ için $d_{k-1} d_k = 0$ olduğunu kontrol edin.
2. Her $k$ için $d_k$'nin Smith normal biçimini hesaplayın. $r_k$ rankını ve $1$'den büyük köşegen elemanlarını kaydedin.
3. Her $k$ için Betti sayısını $n_k - r_k - r_{k+1}$ olarak döndürün; burada $r_0 = r_{t+1} = 0$ alınır. $H_k$'nin burulması olarak da adım 2'de bulunan $d_{k+1}$ elemanlarını döndürün.
:::

Adım 2 ve 3 `examples/A6/exact` içindedir ve bu kod `examples/A4/smith` içindeki Smith normal biçimini çağırır:

```go file=examples/A6/exact/exact.go region=homology
rank := make([]int, top+2) // rank[k] is the rank of d_k
torsion := make([][]int64, top+2)
for k := 1; k <= top; k++ {
    if dims[k] == 0 || dims[k-1] == 0 {
        continue // the zero map has rank 0
    }
    s := smith.Smith(smith.Int{}, smith.Ints(d[k-1]))
    rank[k] = s.Rank
    for _, t := range s.Diagonal() {
        if t.Cmp(big.NewInt(1)) > 0 {
            torsion[k] = append(torsion[k], t.Int64())
        }
    }
}
h := make([]Homology, top+1)
for k := 0; k <= top; k++ {
    h[k] = Homology{Betti: dims[k] - rank[k] - rank[k+1], Torsion: torsion[k+1]}
}
```

Testler çemberi, üçgeni ve bir ya da iki köşeli iki kompleksi çalıştırır: $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2$, $H_2 = \mathbb{Z}$ olan bir simit ve $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}/2$, $H_2 = 0$ olan bir projektif düzlem. @exr:exsq-compute-homology aynı sayıları elle ister. $d_1 d_2 \neq 0$ olan bir matris çifti reddedilir.

## Uzun tam dizi

Komplekslerin bir kısa tam dizisi, her $k$ için $0 \to A_k \to B_k \to C_k \to 0$ dizisinin tam olduğu $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ biçiminde bir zincir dönüşümü çiftidir.

::: theorem thm:exsq-long-exact (Homolojinin uzun tam dizisi)
Komplekslerin bir kısa tam dizisi $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ bir tam dizi verir:
$$ \cdots \to H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\ \delta\ } H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) \to \cdots $$ {#eq:exsq-long-exact}
Adı verilmeyen dönüşümler $H(f)$ ve $H(g)$'dir.
:::

::: proof
Bir $X$ kompleksi için $\bar X_k = X_k / \operatorname{im} d_{k+1}$ ve $Z_{k-1} X = \ker d_{k-1}$ yazın. $d_k$ dönüşümü $\operatorname{im} d_{k+1}$ modülünü sıfırlar ve değerleri $\ker d_{k-1}$ içine düşer, bu yüzden bir $\bar d_k: \bar X_k \to Z_{k-1} X$ dönüşümü doğurur. Çekirdeği $\ker d_k / \operatorname{im} d_{k+1} = H_k(X)$'tir ve koçekirdeği $\ker d_{k-1} / \operatorname{im} d_k = H_{k-1}(X)$'tir.

Şimdi yılan lemmasını, satırları
$$ \bar A_k \to \bar B_k \to \bar C_k \to 0 \quad \text{ve} \quad 0 \to Z_{k-1} A \to Z_{k-1} B \to Z_{k-1} C $$
olan ve düşey dönüşümleri $\bar d_k$ olan diyagrama uygulayın. $f$ ve $g$ zincir dönüşümleri olduğu için kareler değişmelidir. Üst satır tamdır. $g_k$ örten olduğundan $\bar C_k$'ye giden dönüşüm örtendir. $g(b) \in \operatorname{im} d_{k+1}$ ise, yani $g(b) = d(g(b'))$ ise, $g(b - d b') = 0$ olur. Bu yüzden $b - d b' = f(a)$ olur ve $b$'nin sınıfı, $a$'nın sınıfının görüntüsüdür. Alt satır tamdır. $f$ birebirdir ve $b \in Z_{k-1} B$ için $g(b) = 0$ ise $b = f(a)$ olur ve $f(da) = d f(a) = 0$ olduğundan $da = 0$ ve $a \in Z_{k-1} A$ olur.

@thm:exsq-snake gereğince şu dizi tamdır:
$$ H_k(A) \to H_k(B) \to H_k(C) \xrightarrow{\delta} H_{k-1}(A) \to H_{k-1}(B) \to H_{k-1}(C) $$
Çekirdekler arasındaki ve koçekirdekler arasındaki dönüşümler, $f$ ve $g$ tarafından doğurulan dönüşümlerdir. $k$ ve $k + 1$ için diziler üç terimde örtüşür ve birlikte @eq:exsq-long-exact dizisinin her yerinde tamlığı verir.
:::

::: lean thm:exsq-long-exact
:::

@sec:exsq-snake kısmındaki dört adım $\delta$'yı doğrudan verir. Bir $[z] \in H_k(C)$ sınıfı için $z$'yi bir $y \in B_k$ elemanına kaldırın, $d$ uygulayın ve $f(x) = d y$ olan $x \in A_{k-1}$ elemanını bulun. O zaman $\delta[z] = [x]$ olur. Uzun tam dizi, homolojinin ana aracıdır. @exr:exsq-mod-two onu $2$ modülünde homoloji hesaplamak için kullanır ve A10, Ext ve Tor için onun sürümlerini ispatlar.

::: check chk:exsq-homology
1. $C_1 = C_0 = \mathbb{Z}$ olmak üzere $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$ kompleksinin homolojisini hesaplayın.
2. Bir kompleksin $n_0 = n_1 = n_2 = 2$, $d_1 = 0$ ve $d_2 = \operatorname{diag}(2, 0)$ değerleri var. $H_0$, $H_1$ ve $H_2$ gruplarını bulun.
3. $0 \to A \to B \to C \to 0$ kısa tam dizisi bir kompleks olarak okunduğunda neden homolojisi sıfır olan bir kompleks olur?
:::

---
title: De Rham teoremi
source: content/G4-manifolds/10-de-rham/07-drc-de-rham-theorem.md
source_hash: "ae23203d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simit üzerinde kapalı bir $1$-form $\omega$ için, $\int_a \omega$ ve $\int_b \omega$ sayıları $\omega$'nın sınıfını belirler (@prop:drc-torus). $a$ ve $b$ döngüleri hiçbir forma bağlı değildir. Bunlar simidin iki bağımsız çevrimidir, yani hiçbir şeyin sınırı olmayan kapalı eğrilerdir. De Rham teoremi bunun her manifoldda geçerli olduğunu söyler. De Rham grupları, çevrimlerden kurulan ve yalnızca topolojiye bağlı olan gruplara dualdir.

## Zincirler üzerinde integral

N2'de formların tekil küpler ve küp zincirleri üzerinde integrali alındı (@def:singular-cube) ve bunlar için Stokes teoremi ispatlandı (@thm:stokes-cube). Aynı tanımlar bir $M$ manifoldu üzerinde de çalışır. $M$ içinde pürüzsüz bir tekil $k$-küp, pürüzsüz bir $c \colon [0, 1]^k \to M$ dönüşümüdür. Bir $k$-zincir ise bu tür küplerin gerçek katsayılı biçimsel toplamıdır. Bir $k$-formun bir küp üzerindeki integrali $\int_c \omega = \int_{[0,1]^k} c^*\omega$ ile verilir. Sınır $\partial c$, yüzlerin alterne toplamıdır. $c^*$, $d$ ile değişmeli olduğu için küpler için Stokes teoremi, $M$ içindeki her $c$ zinciri için şunu verir:
$$ \int_c d\eta = \int_{\partial c} \eta $$ {#eq:drc-chain-stokes}
$\partial z = 0$ ise $z$ zincirine çevrim, $z = \partial c$ ise sınır denir. Küpsel teoride ayrıca dejenere küpler, yani değişkenlerinden birine bağlı olmayan küpler, bölüm alınarak atılır. Bunların integralleri $0$'dır.

$\omega$ kapalı ve $z$ bir çevrim olsun. @eq:drc-chain-stokes gereğince $\int_z (\omega + d\eta) = \int_z \omega + \int_{\partial z} \eta = \int_z \omega$ ve $\int_{z + \partial c} \omega = \int_z \omega + \int_c d\omega = \int_z \omega$ olur. Demek ki integral yalnızca $[\omega]$ sınıfına ve $z$'nin pürüzsüz tekil homoloji $H_k(M; \mathbb{R})$ içindeki sınıfına bağlıdır. Bu homoloji, çevrimlerin sınırlara göre bölüm uzayıdır. Çevrimler üzerindeki $\int_z \omega$ integrallerine $\omega$'nın periyotları denir (@fig:drc-chains).

::: figure fig:drc-chains {fig=g4-drc-chains width=1.0}
Simit üzerinde periyotlar. (a) $a$ ve $b$ çevrimleriyle, her yönde bir kez dolanan üçüncü bir $a + b$ döngüsüyle birlikte simit. Hepsi homolog konumlarda çizilmiştir. (b) Döngülerin doğru parçaları olduğu, açıların $[0, 2\pi]^2$ karesi. $\omega = (2 + \cos\theta) \, d\theta - d\varphi$ kapalı formu için periyotlar $a$ üzerinde $4\pi$, $b$ üzerinde $-2\pi$ ve toplamları olan $a + b$ üzerinde $2\pi$'dir.
:::

## De Rham dönüşümü

Bu eşleşme, de Rham dönüşümünü verir:
$$ I \colon H^k(M) \to \operatorname{Hom}\big( H_k(M; \mathbb{R}), \mathbb{R} \big), \qquad I[\omega](z) = \int_z \omega . $$ {#eq:drc-de-rham-map}
$S^1$ üzerinde $H_1$ homolojisini çember gerer ve $I$, @eq:drc-circle izomorfizmasıdır. $T^2$ üzerinde onu $a$ ve $b$ gerer ve $I$, @prop:drc-torus içindeki izomorfizmadır. Genel durumun ispatı, bütün parçaların ve bütün kesişimlerinin bir yuvar kadar basit olduğu örtüleri kullanır.

::: definition def:drc-good-cover (İyi örtü)
$M$, $n$ boyutlu bir manifold olsun. Boş olmayan her $U_{\alpha_1} \cap \dots \cap U_{\alpha_r}$ sonlu kesişimi $\mathbb{R}^n$'ye difeomorf olan bir $\{U_\alpha\}$ açık örtüsüne $M$'nin bir **iyi örtü**sü (good cover) denir.
:::

::: lean def:drc-good-cover
:::

Her manifoldun bir iyi örtüsü vardır. Bir Riemann metriği seçin ve $M$'yi küçük, jeodezik olarak dışbükey yuvarlarla örtün. Bu tür yuvarların kesişimi yine jeodezik olarak dışbükeydir ve jeodezik olarak dışbükey bir açık küme $\mathbb{R}^n$'ye difeomorftur [@bott1982, Teorem 5.1]. Kompakt bir manifoldun sonlu bir iyi örtüsü vardır. Çemberin üç yaydan oluşan bir iyi örtüsü vardır ama iki yaydan oluşan yoktur, çünkü iki yay iki parçada kesişir.

::: theorem thm:drc-de-rham (De Rham teoremi) {lean="none: Mathlib has no de Rham cohomology"}
Her $M$ manifoldu ve her $k$ için @eq:drc-de-rham-map de Rham dönüşümü bir izomorfizmadır. Bu dönüşüm @eq:drc-wedge kama çarpımını tekil kohomolojinin kup çarpımına götürür.
:::

Buna **de Rham teoremi** (de Rham theorem) denir. Bunu ispatlamıyoruz [@lee2013, Bölüm 18]. Fikir, bir iyi örtünün açık kümelerinin sayısı üzerinden tümevarımdır. Her iki tarafın da bir Mayer-Vietoris dizisi vardır ve $I$, işaret farkıyla bu iki diziyle değişmelidir. $\mathbb{R}^n$ için her iki taraf da $0$ derecesinde $\mathbb{R}$, daha yüksek derecelerde $0$'dır. Bu, solda @thm:drc-poincare-lemma ile, sağda bir koni inşasıyla görülür. Homolojik cebirin beş lemması, izomorfizmayı $U$, $V$ ve $U \cap V$'den $U \cup V$'ye taşır.

Mayer-Vietoris ile aynı tümevarım teoremin bir kısmını ispatlar. $M$'nin sonlu bir iyi örtüsü varsa her $H^k(M)$ sonlu boyutludur, çünkü @eq:drc-mayer-vietoris dizisinden $\dim H^k(U \cup V) \le \dim H^k(U) + \dim H^k(V) + \dim H^{k-1}(U \cap V)$ çıkar. Böylece kompakt bir manifoldun Betti sayıları sonludur. Tekil homoloji sürekli dönüşümlerle tanımlanır ve homeomorf uzaylar için aynıdır. O hâlde @thm:drc-de-rham gereğince kompakt manifoldların Betti sayıları topolojik değişmezlerdir: homeomorf manifoldların Betti sayıları, pürüzsüz yapıları farklı olsa bile aynıdır.

## Poincaré dualitesi

@fig:drc-betti-table içindeki Betti sayıları yönlendirilebilir manifoldlar için simetriktir: $S^2$ için $1, 0, 1$, $T^2$ için $1, 2, 1$ ve $SO(3)$ için $1, 0, 0, 1$. Bunu kama çarpımı açıklar.

::: proposition prop:drc-poincare-duality (Poincaré dualitesi) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$M$, sınırı olmayan, $n$ boyutlu, kompakt, bağlantılı ve yönlendirilmiş bir manifold olsun. O zaman şu eşleşme iyi tanımlıdır ve dejenere değildir:
$$ H^k(M) \times H^{n-k}(M) \to \mathbb{R}, \qquad \big( [\omega], [\eta] \big) \mapsto \int_M \omega \wedge \eta $$ {#eq:drc-poincare-pairing}
Dolayısıyla her $k$ için $b_k(M) = b_{n-k}(M)$ olur.
:::

Eşleşme, @eq:drc-wedge ve @prop:stk-exact-zero gereğince iyi tanımlıdır. Dejenere olmamasına **Poincaré dualitesi** (Poincaré duality) denir ve bunu ispatlamıyoruz [@bott1982, Kısım 5]. İspat, @thm:drc-de-rham için olduğu gibi bir iyi örtü üzerinde Mayer-Vietoris kullanır ve açık kümeler üzerinde kompakt destekli formlarla yürür. $S^2$ üzerinde eşleşme, $1$ sabitini alan formuyla eşleştirir. $T^2$ üzerinde $\int_{T^2} d\theta \wedge d\varphi = 4\pi^2$ iken $d\theta \wedge d\theta = 0$ olur, dolayısıyla $[d\theta]$, $[d\varphi]$ ile eşleşir. $\mathbb{R}P^2$ için dualite bozulur, çünkü $b_0 = 1$ ve $b_2 = 0$'dır. Yönlendirme gereklidir.

$n$ tek sayı ise @eq:drc-euler-characteristic içindeki $(-1)^k b_k$ ve $(-1)^{n-k} b_{n-k}$ terimleri birbirini götürür, dolayısıyla boyutu tek sayı olan her kompakt yönlendirilebilir manifold için $\chi(M) = 0$ olur. $\mathbb{R}P^3$ ve $T^3$ için bu, yukarıdaki değerlerle uyuşur.

## Bilgisayarla Betti sayıları

De Rham teoremi, Betti sayılarını bulmak için sonlu bir yol da verir. $M$ üçgenlenmiş olsun, G3'teki yüzeyler gibi. Simpleksel zincirlerin tabanı simpleksler, sınır dönüşümleri ise tam sayılı matrislerdir. Bunların $\mathbb{R}$ üzerindeki homolojisi tekil homolojidir [@hatcher2002, Teorem 2.27]. Dolayısıyla $b_k(M)$, $k$ derecesinde çevrimlerin sınırlara göre bölümünün boyutudur ve bunu rank ile sıfırlık verir.

::: algorithm alg:drc-betti (Sınır matrislerinden Betti sayıları)
Girdi: $d$ boyutlu sonlu bir simpleksel kompleksin en üst simpleksleri; bir cisim, yani rasyonel sayılar ya da $2$ modülünde tam sayılar.

1. Simplekslerin bütün yüzlerini listeleyin ve her $k$ için $k$-simpleksleri sıralayın. Sayılarına $n_k$ deyin.
2. $1 \le k \le d$ için $\partial_k$ sınır matrisini kurun. $v_i$ köşesi olmayan yüzün satırına $(-1)^i$ girin.
3. $r_k = \operatorname{rank} \partial_k$ değerini Gauss yok etmesiyle cisim üzerinde hesaplayın. $r_0 = r_{d+1} = 0$ alın.

Çıktı: $0 \le k \le d$ için $b_k = n_k - r_k - r_{k+1}$ değerlerini döndürün.
:::

```go file=examples/G4/cohomology/cohomology.go region=betti
// Boundary is the matrix of the boundary map from the k-chains to the (k-1)-chains, for k >= 1. The column of the
// k-simplex [v0, ..., vk] has the entry (-1)^i in the row of the face without vi, and 0 elsewhere.
func (c Complex) Boundary(k int) [][]int {
    row := map[string]int{}
    for i, f := range c.Faces[k-1] {
        row[key(f)] = i
    }
    m := make([][]int, len(c.Faces[k-1]))
    for i := range m {
        m[i] = make([]int, len(c.Faces[k]))
    }
    for j, s := range c.Faces[k] {
        for i := range s {
            face := append(append(Simplex(nil), s[:i]...), s[i+1:]...)
            m[row[key(face)]][j] = 1 - 2*(i%2)
        }
    }
    return m
}

// Betti returns b_0, ..., b_d over the field of the rank function: b_k = n_k - r_k - r_(k+1), where n_k is the
// number of k-simplices, r_k is the rank of the boundary matrix of degree k, and r_0 = r_(d+1) = 0.
func (c Complex) Betti(rank func([][]int) int) []int {
    d := len(c.Faces) - 1
    r := make([]int, d+2)
    for k := 1; k <= d; k++ {
        r[k] = rank(c.Boundary(k))
    }
    b := make([]int, d+1)
    for k := 0; k <= d; k++ {
        b[k] = len(c.Faces[k]) - r[k] - r[k+1]
    }
    return b
}
```

Çıktıdaki formül rank ve sıfırlıktan gelir: çevrimlerin boyutu $n_k - r_k$, sınırların boyutu $r_{k+1}$'dir. $\mathbb{Q}$ üzerinde testler, dörtyüzlü için $1, 0, 1$, $9$ köşeli bir simit için $1, 2, 1$, $16$ köşeli bir Klein şişesi için $1, 1, 0$ ve $6$ köşeli $\mathbb{R}P^2$ için $1, 0, 0$ verir. Bunlar de Rham Betti sayılarıdır. $2$ modülünde tam sayılar üzerinde son ikisi $1, 2, 1$ ve $1, 1, 1$ olur. Yönlendirilemez yüzeylerin sınır matrislerinin bazı elemanları $2$ modülünde birbirini götürür ve rank düşer. De Rham kohomolojisi $\mathbb{R}$ üzerinde çalışır, bu yüzden bu farkı görmez.

::: check chk:drc-de-rham-theorem
1. @fig:drc-chains içindeki $\omega = (2 + \cos\theta) \, d\theta - d\varphi$ formunun $a$, $b$ ve $a + b$ üzerindeki periyotlarını bulun.
2. $S^2 \setminus \{N\}$ ve $S^2 \setminus \{S\}$ kümelerinden oluşan $S^2$ örtüsü neden bir iyi örtü değildir?
3. $4$ boyutlu, kompakt, bağlantılı ve yönlendirilmiş bir manifoldun Betti sayıları $b_1 = 0$ ve $b_2 = 5$ olsun. $b_3$, $b_4$ ve $\chi$ değerlerini bulun.
:::

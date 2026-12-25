---
title: El ile grup cebirleri
source: content/A6-modules/11-artin-wedderburn/06-artw-group-algebras.md
source_hash: "57c0ea08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Rasyonel ve gerçek sayılar üzerinde devirli gruplar

Sonlu bir $G$ grubu ve $\operatorname{char} k \nmid |G|$ olan bir $k$ cismi için Maschke teoremi, $k[G]$'nin yarı basit olduğunu söyler [@maschke1899]. Bölüm 10 bunu ifade etti, A8 ise ispatlar. Böylece @thm:artw-artin-wedderburn gereğince $k[G]$ matris halkalarının bir çarpımıdır. Bu kısım, küçük gruplar için çarpımı el ile ve `examples/A6/wedderburn` programlarıyla bulur.

Devirli bir grup için @thm:ssm-cyclic-group şunu verir: $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$. $\Phi_d$, $\zeta_d$'nin minimal polinomu olduğundan (@thm:cycl-irreducible) her çarpan bir cisimdir:
$$ \mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}(\zeta_d) , \qquad n = \sum_{d \mid n} \varphi(d) . $$ {#eq:artw-qcn}
Bütün $n_i$ değerleri $1$'dir ve $D_i$'ler cisimdir. $n = 12$ için dereceler $1, 1, 2, 2, 2, 4$'tür (@fig:artw-qcn). $\mathbb{Q}(\zeta_3)$ ve $\mathbb{Q}(\zeta_6)$ cisimleri eşittir, çünkü $\zeta_6 = -\zeta_3^2$. Yine de bunlar iki çarpandır ve birbirine izomorf olmayan iki basit modüle karşılık gelir: $C_{12}$'nin bir $g$ üretecinin biri üzerindeki etkisi $\zeta_3$, ötekinin üzerindeki etkisi $\zeta_6$ gibidir. Yani @thm:artw-artin-wedderburn içindeki $D_i$'ler tekrar edebilir.

::: figure fig:artw-qcn {fig=a6-artw-qcn width=1.0}
$\mathbb{Q}[C_{12}]$ halkası, $12$'nin her böleni $d$ için bir tane olmak üzere altı $\mathbb{Q}(\zeta_d)$ cisminin çarpımı olarak; $\zeta_1 = 1$, $\zeta_2 = -1$ ve $\zeta_4 = i$. Her kutunun genişliği $\varphi(d)$ derecesidir ve genişlikler toplamı $12$ eder.
:::

$\mathbb{R}$ üzerinde $x^n - 1$ polinomunun gerçek kökleri $1$'dir, $n$ çiftse bir de $-1$'dir. Öteki kökler $\zeta, \bar\zeta$ çiftleri oluşturur. Her çiftin indirgenemez çarpanı $x^2 - 2\cos(2\pi j/n) x + 1$'dir ve $\mathbb{R}[x]$'in böyle bir çarpana göre bölüm halkası $\mathbb{C}$'dir. Çin kalan teoremi (@thm:rcrt-crt) gereğince
$$ \mathbb{R}[C_n] \cong \mathbb{R}^a \times \mathbb{C}^b , \qquad a + 2b = n , $$
olur; $n$ tek sayı ise $a = 1$, $n$ çift sayı ise $a = 2$'dir. Örneğin $\mathbb{R}[C_{12}] \cong \mathbb{R}^2 \times \mathbb{C}^5$. @eq:artw-qcn içindeki $d \geq 3$ olan her $\mathbb{Q}(\zeta_d)$ çarpanı $\varphi(d)/2$ tane $\mathbb{C}$ çarpanı verir.

## $S_3$ simetrik grubu

$S_3$, $k^3$'ün koordinatlarını permüte etsin ve $V = \{ v \in k^3 : v_1 + v_2 + v_3 = 0 \}$ olsun. $k^3$'ün standart tabanı $b_1, b_2, b_3$, $V$'nin tabanı ise $u_1 = b_1 - b_2$, $u_2 = b_2 - b_3$ olsun. $t = (1\,2)$ transpozisyonu ve $c = (1\,2\,3)$ 3-devri için $tu_1 = -u_1$, $tu_2 = u_1 + u_2$, $cu_1 = u_2$ ve $cu_2 = -u_1 - u_2$ buluruz. Yani
$$ \rho(t) = \begin{bmatrix} -1 & 1 \\ 0 & 1 \end{bmatrix} , \qquad \rho(c) = \begin{bmatrix} 0 & -1 \\ 1 & -1 \end{bmatrix} , \qquad \rho(tc) = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} . $$
Öteki iki modülün boyutu $1$'dir. Aşikâr modülde her $g$ için $\varepsilon(g) = 1$'dir. İşaret modülünde $g$, $\operatorname{sgn}(g) = \pm 1$ olarak etki eder.

::: proposition prop:artw-cs3 ($S_3$'ün grup cebiri) {lean="none: the isomorphism needs explicit matrices for the representation of dimension 2 and a dimension count, a long computation that is not in Lean yet"}
$k$, $\mathbb{Q}$, $\mathbb{R}$ ya da $\mathbb{C}$ olsun. $\theta : x \mapsto (\varepsilon(x), \operatorname{sgn}(x), \rho(x))$ dönüşümü bir izomorfizmadır:
$$ k[S_3] \cong k \times k \times M_2(k) . $$
Aşikâr, işaret ve $2$ boyutlu modüller basit $k[S_3]$-modülleridir ve $6 = 1^2 + 1^2 + 2^2$.
:::

::: proof
$\varepsilon$, $\operatorname{sgn}$ ve $\rho$ çarpımları koruduğundan $\theta$ bir halka homomorfizmasıdır. $e_1 = \tfrac{1}{6} \sum_g g$, $e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$ ve $e_3 = 1 - e_1 - e_2 = \tfrac{1}{3}(2 - c - c^2)$ olsun. $v \in V$ için $w = \sum_g gv$ vektörü $c$ tarafından sabit tutulur, yani $w_1 = w_2 = w_3$ olur. $w \in V$ olduğundan $w = 0$'dır. Demek ki $\rho(\sum_g g) = 0$. Aynı biçimde $w = \sum_g \operatorname{sgn}(g) gv$ için $hw = \operatorname{sgn}(h) w$ olur, dolayısıyla $c$, $w$'yi sabit tutar ve $w = 0$'dır. $\sum_g \operatorname{sgn}(g) = 0$ ile birlikte bu şunu verir:
$$ \theta(e_1) = (1, 0, 0) , \qquad \theta(e_2) = (0, 1, 0) , \qquad \theta(e_3) = (0, 0, I) . $$
$I$, $\rho(t)$, $\rho(c)$, $\rho(tc)$ matrisleri doğrusal bağımsızdır: $(a_{11}, a_{12}, a_{21}, a_{22})$ vektörleri olarak determinantları $-3 \neq 0$'dır. Böylece $\rho$, $k[S_3]$'ü $M_2(k)$ üzerine gönderir ve $\theta(e_3 x) = (0, 0, \rho(x))$ üçüncü çarpanı doldurur. $\theta(e_1)$ ve $\theta(e_2)$ ile birlikte $\theta$ örtendir. İki tarafın da boyutu $6$ olduğundan $\theta$ bir izomorfizmadır. Çarpımın basit modülleri $k$, $k$ ve $k^2$'dir (@thm:artw-artin-wedderburn) ve bunlar yukarıdaki üç modüldür.
:::

$\mathbb{C}$ üzerinde bu, @fig:artw-opening içindeki resimdir. İspat ayrıca $V$'nin basit olduğunu gösterir, çünkü $M_2(k)$, $k^2$ üzerinde değişmez doğrusu olmadan etki eder. İdempotentler $1/6$ ister, bu yüzden $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde çalışmazlar. $\mathbb{F}_3$ üzerinde $-3$ determinantı da $0$ olur, bu yüzden dört matris artık bir taban değildir. Gerçekten $\mathbb{F}_2[S_3]$ ve $\mathbb{F}_3[S_3]$ yarı basit değildir (@sec:artw-nilpotent).

## Kuaterniyon grubu

$Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ kuaterniyon grubu olsun (@def:cos-quaternion) ve $z = -1 \in Q_8$ yazalım. $\mathbb{R}[Q_8]$ içinde $z$ bir taban vektörüdür, $-1$ sayısı değildir. $z$ merkezîdir ve $z^2 = 1$'dir. $\tfrac{1}{2}(1 \pm z)$ idempotentleri cebiri iki parçaya ayırır (@fig:artw-rq8).

::: proposition prop:artw-rq8 ($Q_8$'in gerçek grup cebiri) {lean="none: the isomorphism needs the quaternion representation and a dimension count, a long computation that is not in Lean yet"}
$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$. Yani $\mathbb{R}[Q_8]$'in beş basit modülü vardır: dördünün boyutu $1$, $\mathbb{H}$'nin boyutu $4$'tür.
:::

::: proof
$e_{\pm} = \tfrac{1}{2}(1 \pm z)$ olsun. Bunlar $e_+ + e_- = 1$ ve $e_+ e_- = 0$ olan merkezî idempotentlerdir, dolayısıyla halka olarak $\mathbb{R}[Q_8] = \mathbb{R}[Q_8] e_+ \times \mathbb{R}[Q_8] e_-$ olur. $Q_8$'den kuaterniyonlara giden $g \mapsto g$ dönüşümü, $z$'yi $-1$ sayısına gönderen bir cebir dönüşümüne $\psi : \mathbb{R}[Q_8] \to \mathbb{H}$ genişler. $1, i, j, k$ görüntüde olduğundan $\psi$ örtendir ve $\psi(e_+) = 0$'dır. Şimdi $e_-(zg) = -e_- g$ olduğundan $\mathbb{R}[Q_8] e_-$, $e_-$, $e_- i$, $e_- j$, $e_- k$ ile gerilir. Yani $\psi$, boyutu en çok $4$ olan bu çarpanı $\mathbb{H}$ üzerine gönderir ve bir izomorfizmadır.

Öteki çarpan $\mathbb{R}[Q_8] e_+ \cong \mathbb{R}[Q_8/\langle z \rangle]$'dir, çünkü $g \mapsto g\langle z \rangle$ örtendir ve çekirdeği $\mathbb{R}[Q_8] e_-$'dir. Bölüm grubu $C_2 \times C_2$'dir ve $i$ ile $j$'nin görüntüleri onu üretir. $\chi(i), \chi(j) \in \{\pm 1\}$ olan dört işaret karakteri $\chi$, bir $\mathbb{R}[C_2 \times C_2] \to \mathbb{R}^4$ dönüşümü verir. Matrisi, satırları ortogonal olan $4 \times 4$ bir işaret matrisidir, dolayısıyla tersinirdir ve $\mathbb{R}[Q_8] e_+ \cong \mathbb{R}^4$ olur.
:::

::: figure fig:artw-rq8 {fig=a6-artw-rq8 width=0.85}
$\mathbb{R}[Q_8]$'in beş çarpanı. $e_+$ idempotenti, $i$ ve $j$ için her işaret seçimine bir tane olmak üzere dört $\mathbb{R}$ kopyası verir. $e_-$ idempotenti, boyutu $4$ olan $\mathbb{H}$'yi verir.
:::

Karenin dihedral grubu $D_4$'ün mertebesi de $8$'dir ve @exr:artw-d4-q8 alıştırması $\mathbb{R}[D_4] \cong \mathbb{R}^4 \times M_2(\mathbb{R})$ olduğunu gösterir. Yani iki gerçek grup cebiri farklıdır: $M_2(\mathbb{R})$'in sıfırdan farklı nilpotent elemanı $E_{12}$ vardır, $\mathbb{R}^4 \times \mathbb{H}$'nin ise yoktur. $\mathbb{C}$ üzerinde bu fark ortadan kalkar, sonraki teorem bunu gösterir.

## Kareler toplamı

::: theorem thm:artw-sum-of-squares (Kareler toplamı)
$G$ sonlu bir grup olsun. O zaman $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$ olur; burada $r$, $G$'nin eşlenik sınıflarının sayısıdır ve
$$ |G| = n_1^2 + \dots + n_r^2 . $$ {#eq:artw-sum-of-squares}
Her $C$ sınıfı için bir tane olan $z_C = \sum_{g \in C} g$ sınıf toplamları, $\mathbb{C}[G]$'nin merkezinin bir tabanını oluşturur.
:::

::: proof
Maschke teoremi gereğince $\mathbb{C}[G]$ yarı basit bir $\mathbb{C}$-cebiridir. @cor:artw-closed gereğince bir $r$ için $\prod_{i=1}^{r} M_{n_i}(\mathbb{C})$'dir ve $|G| = \sum n_i^2$'dir. $M_n(\mathbb{C})$'nin merkezi $\mathbb{C} I$'dır (@prop:rng-matrix-center), dolayısıyla çarpımın merkezinin boyutu $r$'dir. $x = \sum_g a_g g$ olsun. $h \in G$ için $hxh^{-1} = \sum_g a_g \, hgh^{-1}$. $G$, $\mathbb{C}[G]$'yi gerdiğinden $x$ ancak ve ancak her $h \in G$ ile değişmeliyse merkezîdir. $G$ bir taban olduğundan bu, ancak ve ancak her $g$ ve $h$ için $a_{hgh^{-1}} = a_g$ ise, yani $g \mapsto a_g$ her eşlenik sınıfı üzerinde sabit ise doğrudur (@def:act-conjugacy-class). Sınıf toplamları bu $x$'lerin bir tabanıdır, dolayısıyla $r$ sınıf sayısıdır.
:::

::: lean thm:artw-sum-of-squares
:::

Aşikâr modül bir tane $n_i = 1$ verir. 3 sınıfı olan $S_3$ için $6 = 1 + n_2^2 + n_3^2$ eşitliği $1 + 1 + 4$'ü zorunlu kılar. $D_4$ ve $Q_8$ gruplarının ikisinin de büyüklükleri $1, 1, 2, 2, 2$ olan $5$ sınıfı vardır. O zaman $8 = 1 + n_2^2 + \dots + n_5^2$ eşitliği $8 = 1 + 1 + 1 + 1 + 4$'ü zorunlu kılar, yani
$$ \mathbb{C}[D_4] \cong \mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C}) . $$
Gruplar izomorf değildir, çünkü $D_4$'ün mertebesi $2$ olan $5$ elemanı, $Q_8$'in ise tek bir elemanı vardır (@fig:artw-dimensions). Demek ki karmaşık grup cebiri grubu belirlemez.

::: figure fig:artw-dimensions {fig=a6-artw-dimensions width=0.95}
$D_4$ ve $Q_8$ grupları. Solda eşlenik sınıflarının büyüklükleri $1, 1, 2, 2, 2$. Sağda $\mathbb{C}[G]$'nin blokları: dört $1 \times 1$ blok ve bir $2 \times 2$ blok. $D_4$'ün mertebesi $2$ olan $5$ elemanı, $Q_8$'in $1$ elemanı olmasına rağmen iki satır aynıdır.
:::

## İki algoritma

@thm:artw-sum-of-squares ispatı, bir grup cebirinin merkezini sınıflardan verir. $\mathbb{Q}$ üzerinde de çalışır.

::: algorithm alg:artw-center (Bir grup cebirinin merkezi) {lean="none: the proof that the method is correct needs that the class sums form a basis of the center of the group algebra, which is not in Lean yet"}
Girdi: sonlu bir $G$ grubunun çarpım tablosu. Çıktı: $\mathbb{Q}[G]$'nin merkezinin bir tabanı.

1. $G$'yi $C_1, \dots, C_r$ eşlenik sınıflarına ayırın
2. her $j$ için $z_j = \sum_{g \in C_j} g$ sınıf toplamını oluşturun
3. $z_1, \dots, z_r$ değerlerini döndürün
:::

`examples/A6/wedderburn` içindeki `Center` yöntemi algoritmayı izler. Ayrıca her sınıf toplamının her $h \in G$ ile değişmeli olduğunu ve $r$'nin, rank olarak hesaplanan merkez boyutuna eşit olduğunu kontrol eder:

```go file=examples/A6/wedderburn/wedderburn.go region=center
var sums []Elem
for _, c := range g.Classes() {
    z := g.Zero()
    for _, a := range c {
        z[a].SetInt64(1) // the coefficients are constant on the class
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), z), g.Prod(z, g.Basis(h))) {
            panic("wedderburn: a class sum is not central")
        }
    }
    sums = append(sums, z)
}
if g.CenterDim() != len(sums) {
    panic("wedderburn: the center has the wrong dimension")
}
return sums
```

$G = C_{n_1} \times \dots \times C_{n_k}$ değişmeli grubu için $\mathbb{Q}[G]$ halkası değişmelidir, dolayısıyla bütün çarpanları cisimdir. Her $K$ çarpanı, $K^\times$'in sonlu bir alt grubu olan $G$'nin görüntüsüyle gerilir. Bu alt grup devirlidir (@prop:fab-field-cyclic), mertebesine $d$ diyelim. Böylece ilkel bir $d$. birim kök $\zeta \in K$ için $K = \mathbb{Q}(\zeta)$ olur. $\Phi_d$ indirgenemez olduğundan (@thm:cycl-irreducible) $K \cong \mathbb{Q}(\zeta_d)$'dir. $\mathbb{Q}[G] \to \mathbb{C}$ halka dönüşümlerini sayalım. Bunlar, $C_{n_i}$'nin her üretecini bir $n_i$. dereceden birim köke gönderen $G \to \mathbb{C}^\times$ grup dönüşümleridir. Dolayısıyla $G$'ye izomorf bir grup oluştururlar ve görüntüsünün mertebesi $d$ olan dönüşümlerin sayısı, mertebesi $d$ olan elemanların sayısı kadardır. Öte yandan böyle her dönüşüm, $\mathbb{C}$ içine $\varphi(d)$ gömmesi olan tek bir $\mathbb{Q}(\zeta_d)$ cisminden geçer. Böylece $\mathbb{Q}(\zeta_d)$, $a_d$ kez bulunur; burada $a_d \varphi(d)$, $G$'deki mertebesi $d$ olan elemanların sayısıdır.

::: algorithm alg:artw-blocks (Küçük grup cebirlerinin blokları) {lean="none: the proof needs the splitting of the rational group algebra of a cyclic group by cyclotomic polynomials, a long argument that is not in Lean yet"}
Girdi: $G = C_{n_1} \times \dots \times C_{n_k}$ değişmeli grubu ya da $G = S_3$. Çıktı: $\mathbb{Q}[G]$'nin çarpanları.

1. $G$ değişmeli ise: her $d$ için $a_d$, mertebesi $d$ olan elemanların sayısının $\varphi(d)$'ye bölümü olsun ve $\mathbb{Q}(\zeta_d)^{a_d}$ çarpanlarını döndürün
2. $G = S_3$ ise: $e_1 = \tfrac{1}{6} \sum_g g$, $e_2 = \tfrac{1}{6} \sum_g \operatorname{sgn}(g) g$ ve $e_3 = 1 - e_1 - e_2$ elemanlarını oluşturun ve $\mathbb{Q}[S_3] e_i$ bloklarını döndürün
3. sonucu kontrol edin: değişmeli $G$ için $a_d$ aynı zamanda mertebesi $d$ olan devirli alt grupların sayısıdır, çünkü her birinin $\varphi(d)$ üreteci vardır; $G = S_3$ için boyutlar toplamı $|G|$ eder
:::

`AbelianQ` fonksiyonu 1. adımı yapar. $C_3 \times C_3$ için $\mathbb{Q} \times \mathbb{Q}(\zeta_3)^4$ döndürür, çünkü $8$ elemanın mertebesi $3$'tür ve $\varphi(3) = 2$'dir. 3. adım için devirli alt grupları ayrıca sayar ve $\varphi(d)$ derecelerinin sıralanmış iki listesini karşılaştırır. `CyclicQ`, sıralanmış dereceleri `examples/A6/semisimple` içindeki `Dims` fonksiyonundan gelen derecelerle karşılaştırır.

```go file=examples/A6/wedderburn/wedderburn.go region=abelian
order := 1
for _, n := range ns {
    order *= n
}
count := map[int]int{} // count[d] = the number of elements of order d
for x := range order {
    count[elemOrder(x, ns)]++
}
blocks := map[int]int{}
for d, c := range count {
    if c%phi(d) != 0 {
        panic("wedderburn: phi(d) does not divide the count")
    }
    blocks[d] = c / phi(d)
}
err := sameDegrees(degrees(blocks), degrees(cyclicSubgroups(ns)))
if err != nil {
    panic(err)
}
return blocks
```

`S3Blocks` fonksiyonu 2. adımı yapar. $e_i$ elemanlarının merkezî ortogonal idempotentler olduğunu kontrol eder ve blokların $1, 1, 4$ boyutlarını rank olarak bulur:

```go file=examples/A6/wedderburn/wedderburn.go region=s3
e[0], e[1], e[2] = g.Zero(), g.Zero(), g.Basis(0)
for a, p := range g.Elems {
    e[0][a].SetFrac64(1, 6)
    e[1][a].SetFrac64(int64(sign(p)), 6)
}
for a := range e[2] {
    e[2][a].Sub(e[2][a], new(big.Rat).Add(e[0][a], e[1][a]))
}
total := 0
for i := range 3 {
    for j := range 3 {
        want := g.Zero()
        if i == j {
            want = e[i]
        }
        if !Equal(g.Prod(e[i], e[j]), want) {
            panic("wedderburn: the idempotents are not orthogonal")
        }
    }
    for h := range g.Elems {
        if !Equal(g.Prod(g.Basis(h), e[i]), g.Prod(e[i], g.Basis(h))) {
            panic("wedderburn: an idempotent is not central")
        }
    }
    dims[i] = g.LeftRank(e[i])
    total += dims[i]
}
if dims != [3]int{1, 1, 4} || total != g.Order() {
    panic("wedderburn: the blocks of Q[S_3] are not 1, 1, 4")
}
return e, dims
```

::: check chk:artw-group-algebras
1. $\mathbb{Q}[C_8]$ ve $\mathbb{R}[C_8]$ halkalarını cisimlerin çarpımı olarak yazın.
2. $\mathbb{C}[G] \cong \mathbb{C}^2 \times M_2(\mathbb{C})^2$ olan, mertebesi $10$ olan bir grubun kaç eşlenik sınıfı vardır? $G$ değişmeli midir?
3. Mertebesi $12$ olan hiçbir grubun neden tam olarak $2$ eşlenik sınıfı olamaz?
:::

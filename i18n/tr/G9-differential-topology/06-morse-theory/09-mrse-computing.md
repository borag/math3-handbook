---
title: Hesaplama
source: content/G9-differential-topology/06-morse-theory/09-mrse-computing.md
source_hash: "572662c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar bu bölümü iki yolla kullanabilir. Formülü olan bir fonksiyonun bütün kritik noktalarını indeksleriyle birlikte bulabilir. Yalnızca bir ızgaranın köşelerinde bilinen bir fonksiyonun türevleri yoktur, ama oklardan yapılmış bir gradyan ve kritik hücrelerden oluşan bir kompleks vardır.

## Simit üzerinde bir fonksiyonun bütün kritik noktaları

$f$, $\mathbb{R}^2/(2\pi\mathbb{Z})^2$ üzerinde bir trigonometrik polinom, yani $a \cos(jx + ky + \varphi)$ biçimindeki terimlerin bir toplamı olsun. Bir terimin ikinci ve üçüncü türevleri norm olarak en çok $|a|(j^2 + k^2)$ ve $|a|(j^2 + k^2)^{3/2}$ olur. $B$ ve $L$, bu sınırların bütün terimler üzerinden toplamları olsun. Böylece $\nabla f$'nin Lipschitz sabiti $B$'dir ve $H$ Hesse matrisinin operatör normunda Lipschitz sabiti $L$'dir. $H(m)$'nin özdeğerlerinin mutlak değerlerinin en küçüğü için $s(m)$ yazarız.

::: algorithm alg:mrse-critical-points (Bir trigonometrik polinomun kritik noktaları)
Girdi: $f$ ve bir en büyük derinlik. $[0, 2\pi]^2$ karesiyle başlayın.

1. $m$ karenin merkezi, $R$ de $m$'den bir köşeye uzaklık olsun. $|\nabla f(m)| > BR$ ise kareyi atın.
2. $s(m) > 6LR$ ise $T(x) = x - H(m)^{-1}\nabla f(x)$ olsun. $|T(m) - m| > \frac32 R$ ise kareyi atın. Değilse $T$'yi $m$'den başlayarak yineleyin, $p$ limitini, zaten orada değilse, listeye ekleyin ve $H(m)$'nin indeksini saklayın.
3. Diğer bütün durumlarda kareyi dörde bölün ve her birini ele alın. Derinlik tükendiyse bir hatayla durun.

Çıktı: indeksleriyle birlikte kritik noktalar. Test: $c_0 - c_1 + c_2 = 0$.
:::

*Neden doğrudur.* Kare bir $q$ kritik noktası içeriyorsa $|\nabla f(m)| \leq B|m - q| \leq BR$ olur, bu yüzden adım 1 hiçbir kritik noktayı atmaz. Adım 2'de $x$, $m$ çevresindeki $3R$ yarıçaplı diskte olsun. Orada $\lVert H(x) - H(m) \rVert \leq 3LR < \frac12 s(m)$ olur. Böylece $T$'nin türevinin, yani $I - H(m)^{-1}H(x)$'in normu $\frac12$'den küçüktür. $T$'nin sabit noktaları $f$'nin kritik noktalarıdır. Kare bunlardan birini, diyelim $q$'yu, içeriyorsa şu geçerlidir:
$$ |T(m) - m| \leq |T(m) - T(q)| + |q - m| \leq \tfrac12 R + R . $$
Demek ki ikinci test hiçbir kritik noktayı atmaz. $|T(m) - m| \leq \frac32 R$ ise $T$ diski kendi içine gönderir, çünkü $|T(x) - m| \leq \frac12 \cdot 3R + \frac32 R$ olur. Böylece büzülme ilkesi gereğince diskte tek bir $p$ kritik noktası vardır ve hata her adımda yarıya iner. Hesse matrisinin diskte $0$ özdeğeri yoktur, bu yüzden indeksi $p$'de ve $m$'de aynıdır.

*Neden sona erer.* $f$ bir Morse fonksiyonu olsun. O zaman $\nabla f$ ile $s$'nin ortak sıfırı yoktur. Böylece $|\nabla f|/B$ ile $s/(6L)$'nin maksimumunun simit üzerinde pozitif bir minimumu vardır ve $R$'si bundan küçük olan kareler yeniden bölünmez. $\cos x$ fonksiyonunun kritik noktalardan oluşan çemberleri vardır ve program bir hatayla durur.

```go file=examples/G9/morse/trig.go region=critical
// CriticalPoints returns all critical points of f on the torus. It fails if
// a square of the given depth passes neither test.
func (f TrigPoly) CriticalPoints(depth int) ([]Critical, error) {
    b2, l3 := f.bounds()
    var list []Critical
    var search func(x, y, h float64, depth int) error
    search = func(x, y, h float64, depth int) error {
        r := h * math.Sqrt2
        g1, g2, a, b, c := f.jet(x, y)
        if math.Hypot(g1, g2) > b2*r {
            return nil // no critical point in the square
        }
        if smin(a, b, c) > 6*l3*r {
            det := a*c - b*b
            step := func(u, v float64) (float64, float64) {
                g1, g2, _, _, _ := f.jet(u, v)
                return u - (c*g1-b*g2)/det, v - (a*g2-b*g1)/det
            }
            u, v := step(x, y)
            if math.Hypot(u-x, v-y) > 1.5*r {
                return nil
            }
            for i := 0; i < 50; i++ {
                u, v = step(u, v)
            }
            list = add(list, Critical{u, v, f.Value(u, v), index(a, b, c)})
            return nil
        }
        if depth == 0 {
            return ErrDegenerate
        }
        for _, s := range [4][2]float64{{-1, -1}, {-1, 1}, {1, -1}, {1, 1}} {
            if err := search(x+s[0]*h/2, y+s[1]*h/2, h/2, depth-1); err != nil {
                return err
            }
        }
        return nil
    }
    err := search(math.Pi, math.Pi, math.Pi, depth)
    return list, err
}
```

$\cos x + \cos y$ için program $1, 2, 1$ sayılarını bulur. @ex:mrse-torus içindeki halka için, $R = 1$ ve $r = 0.4$ ile, tablodaki dört değeri $\sin\alpha = 0.15$, $0.7$ ve $1$ için $10^{-12}$'nin altında bir hatayla bulur. Hesaplama yuvarlanmış sayılar kullanır, bu yüzden bir ispat değildir. $\chi$ ile yapılan test, kaybolan tek bir noktayı fark ederdi.

## Oklardan yapılmış bir gradyan

Şimdi $K$ sonlu bir hücre kompleksi, örneğin karelerden yapılmış bir yüzey olsun; hücresel zincir grupları $C_k$, bunların tabanları da $k$-hücreler olsun. Bir $\sigma$ $k$-hücresi ve bir $\tau$ $(k-1)$-hücresi için $[\sigma : \tau]$, $\tau$'nun $\partial\sigma$ içindeki katsayısı olsun.

::: definition def:mrse-discrete (Ayrık gradyan) {lean="none: Mathlib has no discrete Morse theory"}
$K$ üzerinde bir **ayrık gradyan** (discrete gradient), $\dim\sigma = \dim\tau + 1$ ve $[\sigma : \tau] = \pm 1$ koşullarını sağlayan $(\tau, \sigma)$ hücre ikililerinin bir kümesidir. Her hücre en çok bir ikilidedir ve kapalı yol yoktur. Bir *yol*, kümenin farklı ikililerinden oluşan ve bütün $i$ için $[\sigma_i : \tau_{i+1}] \neq 0$ koşulunu sağlayan bir $(\tau_1, \sigma_1), (\tau_2, \sigma_2), \dots, (\tau_l, \sigma_l)$ dizisidir; $l \geq 2$ ve $[\sigma_l : \tau_1] \neq 0$ ise yol *kapalı*dır. Hiçbir ikilide olmayan bir hücre *kritik*tir.
:::

Bir ikiliyi, @fig:mrse-discrete içindeki gibi, $\tau$'dan $\sigma$'nın içine giden bir ok olarak çizeriz. Bir yol okları izler ve aşağı iner.

::: figure fig:mrse-discrete {fig=g9-mrse-discrete width=0.95}
(a) Simit üzerinde $6 \times 6$ kareden oluşan bir ızgara ve bir ayrık gradyan. Karşılıklı kenarlar birbirine aittir. Kritik hücreler bir köşe, iki ayrıt ve bir karedir. (b) Kritik kareden her kritik ayrıta iki yol gider. İşaretleri zıttır, bu yüzden sınır $0$'dır.
:::

Bir $\sigma$ kritik $k$-hücresi ve bir $\tau$ kritik $(k-1)$-hücresi için $[\sigma : \tau_1] \neq 0$ ve $[\sigma_l : \tau] \neq 0$ olan bütün yolları, $[\sigma : \tau] \neq 0$ ise boş yolu da ele alalım. $n(\sigma, \tau) \in \mathbb{Z}$ bunların ağırlıklarının toplamı olsun; ağırlık şudur:
$$ [\sigma : \tau_1] \cdot \prod_{i=1}^{l} \bigl( -[\sigma_i : \tau_i] \, [\sigma_i : \tau_{i+1}] \bigr) , \qquad \tau_{l+1} = \tau , $$ {#eq:mrse-path-weight}
burada boş yolun ağırlığı $[\sigma : \tau]$'dur.

::: theorem thm:mrse-discrete (Kritik hücrelerin kompleksi) {lean="none: Mathlib has no discrete Morse theory"}
$M_k$, kritik $k$-hücreler üzerindeki serbest Abel grubu olsun. $\sigma \mapsto \sum_\tau n(\sigma, \tau)\, \tau$ dönüşümleri $M$'yi bir zincir kompleksi yapar ve bütün $k$ için $H_k(M) \cong H_k(K; \mathbb{Z})$ olur.
:::

::: proof
$L_k$, bir ikilinin alt hücresi olan $k$-hücrelerin, $U_k$ da üst hücresi olanların gerdiği grup olsun. Böylece $C_k = M_k \oplus U_k \oplus L_k$ olur. $A \colon U_{k+1} \to L_k$, $\partial$ ile ardından $L_k$ üzerine izdüşümün bileşkesi olsun; $P \colon L_k \to U_{k+1}$ de her $(\tau, \sigma)$ ikilisi için $P(\tau) = [\sigma : \tau]\, \sigma$ olsun. O zaman şu geçerlidir:
$$ AP(\tau) = \tau - N(\tau) , \qquad N(\tau) = -\sum_{\tau' \neq \tau} [\sigma : \tau] \, [\sigma : \tau'] \, \tau' , $$
burada $\tau'$ alt hücreler üzerinde değişir. $N^i(\tau)$'nun bir terimi $i + 1$ ikiliden oluşan bir yola aittir. Kapalı yol yoktur, bu yüzden bir yolun ikililerinin hepsi farklıdır ve büyük $i$ için $N^i = 0$ olur. Dolayısıyla $AP$ tersinirdir. $P$ dönüşümü de tersinirdir ve $A^{-1} = P \sum_i N^i$ olur.

$E_k = U_k + \partial U_{k+1} \subseteq C_k$ olsun. Bu, $C$'nin bir alt kompleksidir. $C_k = M_k \oplus E_k$ olduğunu ve $E$'nin homolojisinin olmadığını iddia ediyoruz. $x \in C_k$ verilsin; $l$, $x$'in $L_k$ içindeki kısmı olmak üzere $\partial A^{-1}(l)$'yi çıkaralım. Kalan, $M_k \oplus U_k$ içindedir. Böylece $C_k = M_k + E_k$ olur. $u \in U_k$ ve $u' \in U_{k+1}$ olmak üzere $u + \partial u' \in M_k$ ise bunun $L_k$ içindeki kısmı $A(u') = 0$'dır. Böylece $u' = 0$ olur ve $u \in M_k \cap U_k$ elemanı $0$'dır. Homoloji için $u + \partial u' \in E_k$ bir çevrim olsun. O zaman $\partial u = 0$ olur, dolayısıyla $A(u) = 0$ ve $u = 0$ olur. $\partial u'$ çevrimi $E$ içinde bir sınırdır.

Uzun tam dizi gereğince $C \to C/E$, homolojide izomorfizmalar doğurur. Kritik hücreler $C/E$'nin bir tabanıdır. Kritik bir $\sigma$ için $l$, $\partial\sigma$'nın $L$ içindeki kısmı olsun. Mod $E$ alındığında $\partial\sigma$, $\partial\sigma - \partial P\sum_i N^i(l)$ ifadesinin $M$ içindeki kısmıdır. Bu ifadeyi açık yazdığımızda her terim bir yola aittir ve katsayısı @eq:mrse-path-weight ile verilen ağırlıktır.
:::

Demek ki kritik hücrelerin sayısı, aynı ispatla, @thm:mrse-inequalities içindeki eşitsizlikleri sağlar. Regüler bir CW kompleksi için Forman daha fazlasını ispatladı: $K$, her kritik $k$-hücre için bir $k$-hücresi olan bir CW kompleksine homotopi denktir [@forman1998]. Bunu ispatlamıyoruz.

## Yüksekliklerden bir ayrık gradyan

$K$, karelerden yapılmış kapalı bir yüzey olsun. Her karenin dört köşesi birbirinden farklıdır ve iki köşeyi en çok bir ayrıt birleştirir. $h$, köşeler üzerinde farklı değerler alan bir fonksiyon olsun. Her ayrıt ve her kare, en yüksek köşesine aittir. Her $v$ köşesi için ona ait olan ayrıtları ve kareleri ele alırız.

::: algorithm alg:mrse-discrete-gradient (Köşelerdeki değerlerden ikililer)
Girdi: yukarıdaki gibi karelerden yapılmış bir $K$ yüzeyi ve köşeleri için farklı $h(v)$ sayıları. Her $v$ köşesi için aşağıdakileri yapın.

1. $v$'ye ait ayrıt yoksa $v$ kritik kalır. Varsa $v$'yi en alçak komşusuna giden ayrıtla eşleyin ve bu ayrıta *işlenmiş* deyin.
2. $v$'nin eşi olmayan bir karesinin, $v$'ye ait olan ve işlenmemiş tek bir ayrıtı olduğu sürece: kareyi bu ayrıtla eşleyin ve ayrıta işlenmiş deyin.
3. $v$'nin işlenmemiş bir ayrıtı varsa, öbür ucu en alçak olanı alın. Bu ayrıt kritik kalır. Ona işlenmiş deyin ve adım 2'ye gidin.

Çıktı: ikililer. Eşi olmayan kareler kritiktir.
:::

*Neden kapalı yol yoktur.* $\tau_{i+1}$ hücresi $\sigma_i$ içindedir ve $\sigma_i$ ile $\tau_i$ aynı köşeye aittir. Bu yüzden en yüksek köşe bir yol boyunca yukarı çıkamaz. Kapalı bir yolda bütün hücreler aynı $v$ köşesine ait olurdu. Yol, $v$ ile ayrıtının ikilisini kullanamaz, çünkü bu ayrıtın öbür ucu daha alçaktır. $v$'nin bir karesi $\tau$ eşini aldığında, karenin $v$'deki öbür ayrıtı zaten işlenmiştir. Böylece bir yol boyunca ayrıtlar gitgide daha önce işlenmiştir ve yol kapanamaz.

$v$'deki aşağı inen ayrıtlar gruplara ayrılır: komşu iki ayrıt, kareleri $v$'ye aitse aynı gruptadır. $v$ çevresindeki bütün ayrıtlar ve kareler $v$'ye aitse bir kritik kare vardır; bu, bir maksimumun ayrık biçimidir. $g \geq 1$ grup varsa ve karelerden en az biri $v$'ye ait değilse $g - 1$ kritik ayrıt vardır. Olağan bir eyer için $g = 2$, maymun eyeri için $g = 3$ olur. Kritik hücrelerin sayıları, bir Morse fonksiyonunda olduğu gibi, $\chi(K)$'yi verir.

Sıradaki fonksiyon, kritik hücrelerin kompleksinde $\partial\sigma$'yı hesaplar. Bu, @thm:mrse-discrete ispatının program hâlidir: bir $\tau$ alt hücresi bulunduğu sürece, $\tau$'nun eşinin sınırının bir katını çıkarır.

```go file=examples/G9/morse/discrete.go region=boundary
// Boundary returns the boundary of the critical cell s in the complex of the
// critical cells: the signed numbers of paths to each critical cell.
func (k *Complex) Boundary(pair []int, s int) map[int]int {
    chain := map[int]int{} // the coefficients that wait
    var queue []int
    push := func(cell, times int) {
        for _, f := range k.Bd[cell] {
            chain[f.Cell] += times * f.Sign
            queue = append(queue, f.Cell)
        }
    }
    push(s, 1)
    for len(queue) > 0 {
        t := queue[0]
        queue = queue[1:]
        c, up := chain[t], pair[t]
        if c == 0 || up < 0 {
            continue
        }
        if k.Dim[up] < k.Dim[t] {
            delete(chain, t) // t is the upper cell of a pair
            continue
        }
        for _, f := range k.Bd[up] {
            if f.Cell == t {
                push(up, -c*f.Sign) // now the coefficient of t is 0
                break
            }
        }
    }
    for t, c := range chain {
        if c == 0 {
            delete(chain, t)
        }
    }
    return chain
}
```

Testler $20 \times 20$ kareli bir simit, bir Klein şişesi ve bir kutunun yüzeyi üzerinde rastgele yükseklikler alır. Birçok kritik hücre vardır: ilk örnekte $73$ köşe, $118$ ayrıt ve $45$ kare. Bunların kompleksinden elde edilen homolojinin Betti sayıları, olması gerektiği gibi, simit için $1, 2, 1$, kutu için $1, 0, 1$'dir. Klein şişesi için bu sayılar $\mathbb{Z}/2$ üzerinde $1, 2, 1$, $\mathbb{Z}/3$ üzerinde $1, 1, 0$'dır. Biraz kaydırılmış $\cos x + 1.1\cos y$ pürüzsüz yüksekliği için $40 \times 40$ kare üzerinde yalnızca dört hücre kritiktir.

::: check chk:mrse-computing
1. @alg:mrse-critical-points içindeki adım 2'de $s(m) > 6LR$ testinin yerine $s(m) > 0$ konabilirdi. Ne yanlış gidebilirdi?
2. Bir çember $n$ köşe ve $n$ ayrıttan yapılmıştır. Bir kritik köşesi ve bir kritik ayrıtı olan bir ayrık gradyan betimleyin. Neden kritik hücresi olmayan bir ayrık gradyan olamaz?
3. Bir ızgaranın iki köşesinin yüksekliği aynıdır. @alg:mrse-discrete-gradient yine de nasıl kullanılabilir?
:::

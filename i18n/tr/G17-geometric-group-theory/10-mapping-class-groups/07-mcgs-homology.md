---
title: Homoloji üzerindeki etki
source: content/G17-geometric-group-theory/10-mapping-class-groups/07-mcgs-homology.md
source_hash: "6940723d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$g \geq 2$ için $H_1$ üzerindeki etki yine tam sayı matrisleri verir, ama bir şey kaybolur.

::: lemma lem:mcgs-transvection (Homoloji üzerinde burgular) {lean="none: not in Mathlib"}
$a$, kapalı bir $S_g$ yüzeyinde yönlendirilmiş bir eğri ve $k \in \mathbb{Z}$ olsun. Her $x \in H_1(S_g)$ için şu eşitlik geçerlidir:
$$ (T_a^k)_*(x) = x + k\, (x \cdot a)\, a . $$ {#eq:mcgs-transvection}
:::

::: proof
Yönlendirilmiş kapalı bir eğri $x$'i temsil etsin. Burgu, $a$ ile her kesişmede $a$ boyunca $k$ dolanım ekler. $a$, $x$'i sağdan sola keserse bu kesişme $x \cdot a$ içinde $+1$ sayılır. O zaman sola dönüş $a$'nın yönünü izler, bu yüzden her dolanım $a$ ekler. Öteki kesişmelerde ise $a$ çıkarır.
:::

$a$ yerine $-a$ koyarsak sağ taraf değişmez. Bu formül simit üzerinde yeniden @eq:mcgs-torus-twists eşitliğini verir.

$a_1, b_1, \dots, a_g, b_g$, $S_g$ üzerinde @fig:mcgs-curves içindeki gibi yönlendirilmiş eğriler olsun; $b_i \cdot a_i = 1$ olsun ve diğer bütün ikililer ayrık olsun. Bu eğrilerin sınıfları $H_1(S_g) = \mathbb{Z}^{2g}$ için bir tabandır. Yönlendirmeyi koruyan bir homeomorfizma $x \cdot y$ formunu korur. Bu yüzden matrisi, bu formu koruyan tam sayı matrislerinin grubu olan $\mathrm{Sp}(2g, \mathbb{Z})$ simplektik grubunda bulunur. $g = 1$ için bu grup $\mathrm{SL}(2, \mathbb{Z})$'dir.

::: theorem thm:mcgs-symplectic (Simplektik temsil) {lean="none: not in Mathlib"}
$\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$, $f \mapsto f_*$ homomorfizması her $g \geq 1$ için örtendir.
:::

::: proof
$u \in \mathbb{Z}^{2g}$ için $\tau_u(x) = x + (x \cdot u)u$ olsun. Simplektik gruptaki bir $M$ matrisi için $M\tau_uM^{-1} = \tau_{Mu}$ olur. $c_i$, @fig:mcgs-chain içindeki, sınıfı $b_i - b_{i+1}$ olan eğri olsun ve $\Gamma$, bütün $\tau_{a_i}, \tau_{b_i}, \tau_{c_i}$ ile üretilsin. @eq:mcgs-transvection eşitliği gereğince $\Gamma$ görüntünün içindedir. $\Gamma = \mathrm{Sp}(2g, \mathbb{Z})$ olduğunu gösteririz. Bir vektörü $(p_i; q_i)$ ikililerinin bir listesi olarak yazarız; bu ikililer $p_ia_i + q_ib_i$ yerine geçer.

*Adım 1: $u$'nun elemanlarının ortak böleni yoksa, bir $\gamma \in \Gamma$ için $\gamma(u) = a_1$ olur.* $\tau_{a_i}, \tau_{b_i}$ dönüşümleri yalnızca $i$ ikilisi üzerinde, $\mathrm{SL}(2, \mathbb{Z})$ olarak etki eder. Bu yüzden her ikiliyi $(d; 0)$ biçimine getirebiliriz; burada $d \geq 0$ ikilinin en büyük ortak bölenidir. İki komşu $i, i + 1$ ikilisi $(d; 0)$ ve $(d'; 0)$ olsun. O zaman $x \cdot c_i = d' - d$ olur ve $\tau_{c_i}$ onları $(d; d' - d)$ ve $(d'; d - d')$ ikililerine dönüştürür. Her ikisinin en büyük ortak böleni $m = \gcd(d, d')$'dür, bu yüzden $(m; 0), (m; 0)$ ikililerine, sonra da $(m; 0), (0; m)$ ikililerine ulaşırız. Şimdi $x \cdot c_i = -m$ olur ve $\tau_{c_i}^{-1}$, $m(b_i - b_{i+1})$ ekler. Sonuç $(m; m), (0; 0)$, ardından $(m; 0), (0; 0)$ olur. Bunu $i = g - 1, \dots, 1$ için yaparsak geriye yalnızca ilk ikili kalır ve bu ikili $(1; 0)$'dır.

Böylece bütün bu $u$ vektörleri için $\tau_u = \gamma^{-1}\tau_{a_1}\gamma \in \Gamma$ olur.

*Adım 2: simplektik gruptaki her $M$, $\Gamma$'nın içindedir.* Adım 1 gereğince $M(a_1) = a_1$ olduğunu varsayabiliriz. $y = M(b_1)$ olsun. O zaman $y \cdot a_1 = 1$ olur, bu yüzden $y = b_1 + pa_1 + dv$ yazılır; burada $v$, diğer taban vektörlerinin, elemanlarının ortak böleni olmayan bir bileşimidir. $u = a_1 + v$ vektörü için $a_1 \cdot u = 0$ ve $y \cdot u = 1$ olur. Bu yüzden $\tau_u^{-d}$, $a_1$'i korur ve $y$'yi $y - d(a_1 + v) = b_1 + (p - d)a_1$ vektörüne gönderir; $\tau_{a_1}^{d - p}$ de bunu $b_1$'e gönderir. Dolayısıyla $M$'nin $a_1$ ve $b_1$'i sabit bıraktığını varsayabiliriz. O zaman $M$, diğer taban vektörlerinin germesini korur ve bu germe üzerinde simplektiktir. Aynı akıl yürütmeyi orada tekrarlarız. $g$ turdan sonra geriye hiçbir şey kalmaz.
:::

::: algorithm alg:mcgs-symplectic (Burguların matrisleri)
**Girdi:** $g$ cinsi. **Çıktı:** Humphries'in $2g + 1$ burgusunun $a_1, b_1, \dots, a_g, b_g$ tabanındaki matrisleri.

$b_1$, $b_2$, bütün $a_i$ ve bütün $b_i - b_{i+1}$ arasındaki her $c$ sınıfı için ve her $x$ taban vektörü için $x + (x \cdot c)c$ sütununu hesaplayın.
:::

```go file=examples/G17/mapping_class/symplectic.go region=symplectic
// Dot returns the algebraic intersection number in the basis a_1, b_1, ..., a_g, b_g.
func Dot(x, y []int) int {
    s := 0
    for i := 0; i < len(x); i += 2 {
        s += x[i+1]*y[i] - x[i]*y[i+1]
    }
    return s
}

// Twist returns the matrix of the twist about a curve of the class c.
func Twist(c []int) [][]int {
    m := make([][]int, len(c))
    for i := range m {
        m[i] = make([]int, len(c))
    }
    for j := range c {
        e := make([]int, len(c))
        e[j] = 1
        k := Dot(e, c)
        for i := range c {
            m[i][j] = e[i] + k*c[i]
        }
    }
    return m
}
```

Testler formu ve bağıntıları $g = 2, 3$ için kontrol eder.

::: definition def:mcgs-torelli (Torelli grubu)
$\mathcal{I}(S_g)$ ile gösterilen **Torelli grubu** (Torelli group), $\operatorname{Mod}(S_g) \to \mathrm{Sp}(2g, \mathbb{Z})$ homomorfizmasının çekirdeğidir.
:::

::: example ex:mcgs-torelli (Torelli grubunun elemanları)
$g = 1$ için Torelli grubu @thm:mcgs-torus gereğince aşikârdır. $g \geq 2$ için, @fig:mcgs-curves içindeki $s$ gibi esaslı ve ayıran bir $c$ eğrisinin sınıfı $0$'dır. Bu yüzden @eq:mcgs-transvection eşitliği gereğince $T_c \in \mathcal{I}(S_g)$ olur ve $T_c$'nin mertebesi sonsuzdur. $g \geq 3$ için, izotop olmayan ama birlikte yüzeyi ayıran, ayrık ve ayırmayan iki $a, b$ eğrisi vardır. Uygun yönlerle bu eğrilerin sınıfları aynıdır. Bu yüzden $T_aT_b^{-1} \in \mathcal{I}(S_g)$ olur ve bu eleman @cor:mcgs-twist-facts gereğince $1$ değildir.
:::

Powell, Birman'ın çalışmasının ardından, bu elemanların Torelli grubunu ürettiğini gösterdi [@powell1978]. Johnson'a göre $g \geq 3$ için $T_aT_b^{-1}$ çarpımları yeterlidir [@johnson1979].

$\mathrm{Sp}(2g, \mathbb{Z})$ grubu @prop:wmet-integer-matrices gereğince rezidüel sonludur. Bu yüzden Torelli grubunun dışındaki her dönüşüm sınıfını sonlu bir grupta saptayabiliriz. Grossman bunun bütün sınıflar için işe yaradığını ispatladı: $\operatorname{Mod}(S_g)$ rezidüel sonludur [@grossman1974]. İspat, $\pi_1(S_g)$ içindeki eşlenikliğin daha ince bir incelemesini gerektirir. @thm:wmet-malcev ile birlikte buradan $\operatorname{Mod}(S_g)$'nin Hopf özellikli olduğu çıkar.

::: check chk:mcgs-homology
1. $T_{c_1}$'in matrisini $g = 2$ için yazın.
2. $a$ ve $b$ ayrık olsun ve sınıfları aynı olsun. $T_a$ ve $T_b$'nin homoloji üzerinde aynı biçimde etki ettiğini gösterin. Bunlar eşit midir?
:::

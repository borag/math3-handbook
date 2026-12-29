---
title: "Hartogs şekli"
source: content/N15-several-complex-variables/02-hartogs-extension/02-hart-figure.md
source_hash: "466d7b9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Delta^2$ bidiskinde başlarız. 0 ile 1 arasında $a$ ve $b$ sayılarını alın ve $\Delta^2$'den, bir noktadan çok daha büyük bir küme çıkarın.

::: definition def:hart-figure (Hartogs şekli) {lean="none: not in Mathlib"}
$0 < a, b < 1$ olsun. Bu sayılarla **Hartogs şekli** (Hartogs figure) şudur:
$$ H = \{ (z, w) \in \Delta^2 : \lvert z \rvert < a \ \text{ ya da } \ \lvert w \rvert > b \} . $$ {#eq:hart-figure}
$n \ge 2$ ile $\Delta^n$ içinde Hartogs şekli, $\lvert z' \rvert_\infty < a$ ya da $\lvert w \rvert > b$ olan bütün $(z', w) \in \Delta^{n-1} \times \Delta$ noktalarının kümesidir.
:::

@fig:hart-figure, $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde $H$'yi gösterir. Eksik kısım $a \le \lvert z \rvert < 1$ ve $\lvert w \rvert \le b$ ile verilir. @eq:hsev-volume gereğince hacmi $\pi^2 (1 - a^2) b^2$'dir, bidiskin hacmi ise $\pi^2$'dir. $a = 0.1$ ve $b = 0.9$ için bidiskin yaklaşık %80'i eksiktir.

::: figure fig:hart-figure {fig=n15-hart-figure width=0.95 panels=2}
Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde $a = b = \frac12$ için Hartogs şekli. $c$ yüksekliğindeki kesikli çizgi, her $z$ için bir tane olmak üzere, integral alınan çemberleri temsil eder. Sağda: $\lvert z \rvert \ge a$ olan bir $z$ için $w$ düzlemi. Fonksiyon halkada bilinir ve $\lvert \zeta \rvert = c$ çemberi üzerindeki integral $w$'deki değeri verir.
:::

## Genişleme

Sabit $z$ için, $b < c < 1$ olan bir $\lvert \zeta \rvert = c$ çemberi $H$'nin diliminin içindedir. Demek ki $f(z, \cdot)$ bütün diskte tanımlı olmasa bile, her $z \in \Delta$ için Cauchy integralini yazabiliriz. Bunu, sonraki kısımların gerektirdiği bir biçimde ispatlarız. Bütün $z$'lerin diski bir $D$ bölgesi olur, küçük $\lvert z \rvert < a$ diski ise onun herhangi bir açık $D_0$ parçası olur.

::: theorem thm:hart-figure (Bir Hartogs şeklinden genişletme) {lean="none: not in Mathlib; the Lean exercise of this chapter has the first step"}
$n \ge 2$ olsun, $D \subseteq \mathbb{C}^{n-1}$ bir bölge, $D_0 \subseteq D$ açık ve boş olmayan bir küme ve $0 \le b < R \le \infty$ olsun. Şunu koyun:
$$ H = \{ (z', w) \in D \times \mathbb{C} : \lvert w \rvert < R \text{ ve } ( z' \in D_0 \text{ ya da } \lvert w \rvert > b ) \} . $$ {#eq:hart-general}
Her $f \in \mathcal{O}(H)$'nin tam olarak bir $F \in \mathcal{O}(D \times D(0, R))$ genişlemesi vardır; burada $D(0, \infty) = \mathbb{C}$'dir. $b < c < R$ olmak üzere $z' \in D$ ve $\lvert w \rvert < c$ için genişleme şudur:
$$ F(z', w) = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = c} \frac{f(z', \zeta)}{\zeta - w} \, d\zeta . $$ {#eq:hart-integral}
Özel olarak, $\Delta^n$ içindeki Hartogs şekli üzerindeki her holomorf fonksiyon $\Delta^n$'ye genişler.
:::

::: proof
*İntegral holomorftur.* $b < c < R$ olan $c$'yi sabitleyin ve $F_c(z', w)$, $z' \in D$ ve $\lvert w \rvert < c$ için integral olsun. $\lvert \zeta \rvert = c$ olan bütün $(z', \zeta)$ noktaları $H$ içindedir. İntegrand $(z', w, \zeta)$'ya göre süreklidir, dolayısıyla @thm:mct-parameter-continuity gereğince $F_c$ süreklidir. @prop:cif-integral-holomorphic gereğince $F_c$, $z_1, \ldots, z_{n-1}, w$ değişkenlerinin her birine göre holomorftur. Demek ki @thm:hsev-equivalent gereğince $F_c \in \mathcal{O}(D \times D(0, c))$'dir.

*Çembere bağlı değildir.* $b < c < c' < R$ ve $\lvert w \rvert < c$ olsun. Sabit $z'$ için $\zeta \mapsto f(z', \zeta) / (\zeta - w)$ fonksiyonu, $\max(b, \lvert w \rvert) < \lvert \zeta \rvert < R$ dairesel halkası üzerinde holomorftur. @thm:laur-laurent gereğince bu halkadaki bir $\lvert \zeta \rvert = s$ çemberi üzerindeki integrali $s$'ye bağlı değildir. Demek ki ikisinin de tanımlı olduğu yerde $F_c = F_{c'}$'dür. Bütün bu fonksiyonlar birlikte bir $F \in \mathcal{O}(D \times D(0, R))$ fonksiyonu verir.

*$f$'yi genişletir.* $z' \in D_0$ olsun. O zaman $f(z', \cdot)$ bütün $D(0, R)$ diski üzerinde holomorftur ve @thm:cif-integral-formula, $F(z', w) = f(z', w)$ verir. Demek ki $D_0 \times D(0, R)$ üzerinde $F = f$'dir. $H$'nin geri kalanı $H_1 = D \times \{ b < \lvert w \rvert < R \}$ içindedir. Bu küme iki bölgenin çarpımıdır, dolayısıyla bir bölgedir. Onun $z' \in D_0$ olan açık parçası üzerinde $F = f$'dir. @thm:hsev-identity gereğince $H_1$ üzerinde, dolayısıyla bütün $H$ üzerinde $F = f$'dir.

*Tam olarak bir genişleme vardır.* $D \times D(0, R)$ kümesi bir bölgedir ve $H$ onun boş olmayan açık bir parçasıdır. @thm:hsev-identity teoremini yeniden kullanın. Son iddia için $D = \Delta^{n-1}$, $D_0 = P(0, (a, \ldots, a))$ ve $R = 1$ alın.
:::

İspatın küçük $\lvert z \rvert < a$ diskine yalnızca bir kez ihtiyacı vardır: orada $F = f$'dir. O olmadan integral yine holomorf bir fonksiyon verir, ama bu fonksiyon $f$'yi genişletmek zorunda değildir. Halka üzerinde $f = \frac1w$ için integral 0'dır.

Genişlemenin büyüklüğü artmaz. $H$ üzerinde $\lvert f \rvert \le M$ olduğunu varsayın. Sabit $z'$ için $\lvert F(z', \cdot) \rvert$'nin $\lvert w \rvert \le c$ üzerindeki maksimumu, $H$ içinde olan $\lvert w \rvert = c$ çemberi üzerinde alınır. Demek ki $\lvert F \rvert \le M$'dir.

::: example ex:hart-circle (Sekiz, on altı ve otuz iki nokta)
$a = b = \frac12$ olan Hartogs şekli üzerinde $f(z, w) = \frac{e^{zw}}{2 - z - w}$ olsun. $(0.8, 0.3)$ noktası $H$ içinde değildir. $f$'nin yalnızca $\lvert \zeta \rvert = 0.6$ çemberi üzerindeki $(0.8, \zeta)$ noktalarındaki değerlerini kullanırız. $\zeta_k = 0.6 \, e^{2\pi i k / N}$ ve $d\zeta = i \zeta \, dt$ ile @eq:hart-integral integrali şu toplama dönüşür:
$$ F_N(z, w) = \frac1N \sum_{k=0}^{N-1} f(z, \zeta_k) \, \frac{\zeta_k}{\zeta_k - w} . $$ {#eq:hart-sum}
$f$'nin formülü $(0.8, 0.3)$'te de anlamlıdır ve $e^{0.24} / 0.9 = 1.412499$ verir. Bu, genişlemenin değeridir.

| $N$ | $F_N(0.8, 0.3)$ | hata |
|---|---|---|
| 8 | 1.429418 | $1.7 \cdot 10^{-2}$ |
| 16 | 1.412565 | $6.6 \cdot 10^{-5}$ |
| 32 | 1.412499 | $1.0 \cdot 10^{-9}$ |

@prop:cif-trapezoid-error içindeki gibi, hatayı iki oran belirler. Çekirdeğin kutbu $\lvert w \rvert / c = 0.3 / 0.6 = \frac12$ verir. $\zeta \mapsto f(0.8, \zeta)$ fonksiyonunun kutbu $\zeta = 1.2$'dedir ve bu, $0.6 / 1.2 = \frac12$ verir. Demek ki, sabit bir çarpan farkıyla, $2^{-N}$ gibi azalan hatalar bekleriz.
:::

```go file=examples/N15/hartogs/hartogs.go region=extend
// Extend returns the sum for Cauchy's integral of f(z, .) at w.
// It uses N points on the circle of radius c around 0.
func Extend(f Func, c float64, N int, z, w complex128) complex128 {
    var sum complex128
    for k := 0; k < N; k++ {
        t := cmplx.Rect(c, 2*math.Pi*float64(k)/float64(N))
        sum += f(z, t) * t / (t - w)
    }
    return sum / complex(float64(N), 0)
}
```

## Noktalar ve kabuklar

Yuvarlak bir delik için çemberin yarıçapı $z'$ ile birlikte değişmelidir. @fig:hart-shell bunu bir kabuk için gösterir.

::: figure fig:hart-shell {fig=n15-hart-shell width=0.6}
$\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde $r < \lvert (z, w) \rvert < R$ kabuğu. Her birinin çemberleri için kendi yükseklikleri olan üç ince Hartogs şekli daha koyu çizilmiştir. Sağdaki kabuğun içindedir ve genişlemesi deliğin bir şeridini doldurur. Bir sonraki bu şeridi kullanır ve sola doğru böyle sürer.
:::

::: corollary cor:hart-isolated (Yalıtılmış nokta yok, kabuklarda delik yok) {lean="none: not in Mathlib"}
$n \ge 2$ olsun.

1. $0 \le r < R \le \infty$ olsun. $S = \{ z \in \mathbb{C}^n : r < \lvert z \rvert < R \}$ kabuğu üzerindeki her holomorf fonksiyonun, $B(0, \infty) = \mathbb{C}^n$ olmak üzere, $B(0, R)$ yuvarına tam olarak bir holomorf genişlemesi vardır.
2. $\Omega \subseteq \mathbb{C}^n$ açık ve $a \in \Omega$ olsun. Her $f \in \mathcal{O}(\Omega \setminus \{a\})$'nın $\mathcal{O}(\Omega)$ içinde tam olarak bir genişlemesi vardır. Demek ki holomorf bir fonksiyonun yalıtılmış tekil noktası yoktur.
3. $f \in \mathcal{O}(\Omega)$ ve $f(a) = 0$ olsun. O zaman $a$, $f$'nin yalıtılmış bir sıfırı değildir.
:::

::: proof
*Madde 1.* $\lvert z' \rvert < R$ olan $z' \in \mathbb{C}^{n-1}$ için $J(z')$, $r^2 < \lvert z' \rvert^2 + c^2 < R^2$ olan bütün $c > 0$'ların aralığı olsun. Bu aralık boş değildir. $c \in J(z')$ için $\lvert \zeta \rvert = c$ olan $(z', \zeta)$ noktaları $S$ içindedir. $\lvert w \rvert < c$ için $F(z', w)$, @eq:hart-integral integrali olsun. Son ispattaki gibi, bu integral $c \in J(z')$'nin seçimine bağlı değildir. $\lvert z' \rvert^2 + \lvert w \rvert^2 < R^2$ olan her $w$ için $c > \lvert w \rvert$ olan bir $c \in J(z')$ vardır. Demek ki $F$, $B(0, R)$ üzerinde tanımlıdır. $c \in J(z')$ ise $z'$ yakınındaki bütün $\tilde z'$'ler için $c \in J(\tilde z')$'dür. Demek ki her noktanın yakınında aynı $c$'yi kullanabiliriz ve $F$, önceki gibi, holomorftur.

$r < \lvert z' \rvert < R$ için $f(z', \cdot)$ fonksiyonu bütün $\lvert w \rvert^2 < R^2 - \lvert z' \rvert^2$ diski üzerinde holomorftur ve Cauchy formülü gereğince orada $F = f$'dir. Bu noktalar $S$'nin boş olmayan açık bir parçasını oluşturur. Kabuk bağlantılıdır, dolayısıyla $S$ üzerinde $F = f$'dir. Yuvar bağlantılıdır, dolayısıyla tam olarak bir genişleme vardır.

*Madde 2.* $B(a, \varepsilon) \subseteq \Omega$ olan bir $\varepsilon > 0$ seçin. $r = 0$ ve $R = \varepsilon$ ile, $a$ merkezine taşınan madde 1, $f$'yi $B(a, \varepsilon)$'a genişletir. $a$'daki değer $f$'nin $a$'daki limitidir, dolayısıyla tek türlü belirlidir.

*Madde 3.* $f$'nin $B(a, \varepsilon) \subseteq \Omega$ içinde başka sıfırı olmadığını varsayın. Madde 2 gereğince $B(a, \varepsilon) \setminus \{a\}$ üzerindeki $\frac1f$ fonksiyonunun bir $g$ genişlemesi vardır. O zaman $a$ dışında ve süreklilikle $a$'da da $fg = 1$'dir. Ama $f(a) g(a) = 0$'dır.
:::

$n = 1$ için üç maddenin üçü de yanlıştır: $\frac1z$ ve $z$ alın. İspat “$r < \lvert z' \rvert < R$ için” sözlerinde bozulur, çünkü delikten çıkabilecek bir $z'$ değişkeni yoktur.

::: check chk:hart-figure
1. $a = b$ olsun. Hangi $a$ için Hartogs şeklinin eksik kısmının hacmi en büyüktür ve bu, $\Delta^2$'nin hacminin kaçta kaçıdır?
2. $\frac{1}{z - \frac34}$ fonksiyonu $\lvert z \rvert < \frac12$ için holomorftur. $a = \frac12$ ile @thm:hart-figure teoremiyle neden çelişmez?
3. $\frac12 < \lvert w \rvert < 1$ kümesi üzerinde $f(z, w) = \frac zw + w^2$ için @eq:hart-integral integralini hesaplayın. Bu integral $f$'yi genişletir mi?
:::

---
title: Bir asal modülünde indirgeme
source: content/A4-rings/06-irreducibility/02-irrt-mod-p.md
source_hash: "031ade41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ üzerindeki bir çarpanlara ayırma, her katsayıyı bir $p$ asalı modülünde okuduğumuzda yine bir çarpanlara ayırma olarak kalır. Bu yüzden bir polinom $p$ modülünde çarpanlara ayrılmıyorsa, $\mathbb{Z}$ üzerinde de çarpanlara ayrılamaz. Böylece sonsuz sayıda aday çarpan hakkındaki soru, $\mathbb{F}_p$ üzerinde sonlu bir aramaya dönüşür.

## İndirgeme dönüşümü

::: definition def:irrt-reduction (Mod p indirgeme)
$p$ bir asal olsun. $\mathbb{Z}[x]$ içindeki $f = a_n x^n + \dots + a_1 x + a_0$ için şu polinoma $f$'nin **mod p indirgeme**si (reduction modulo $p$) denir:
$$ \overline{f} = \overline{a_n} x^n + \dots + \overline{a_1} x + \overline{a_0} \quad \text{şu halkada: } \mathbb{F}_p[x] , $$
burada $\overline{a}$, $a$ tam sayısının $p$ modülündeki sınıfıdır.
:::

::: lean def:irrt-reduction
:::

İki polinomun toplamı ve çarpımı, katsayılarının toplamlarından ve çarpımlarından hesaplanır. $\mathbb{Z}$'den $\mathbb{F}_p$'ye giden $a \mapsto \overline{a}$ dönüşümü bir halka homomorfizması olduğundan
$$ \overline{f + g} = \overline{f} + \overline{g} , \qquad \overline{fg} = \overline{f} \, \overline{g} , \qquad \overline{1} = 1 . $$
Böylece $f \mapsto \overline{f}$, $\mathbb{Z}[x]$'ten $\mathbb{F}_p[x]$'e giden örten bir halka homomorfizmasıdır. Çekirdeği, bütün katsayıları $p$ ile bölünen polinomlardan oluşan $p\mathbb{Z}[x]$ idealidir. Derece yalnızca düşebilir: $\deg \overline{f} \leq \deg f$ olur ve eşitlik ancak ve ancak $p$, $a_n$ baş katsayısını bölmüyorsa geçerlidir.

Örneğin $f = 3x^3 + 5x^2 - x + 4$ polinomunun $2$ modülündeki indirgemesi $\overline{f} = x^3 + x^2 + x$, $3$ modülündeki indirgemesi $\overline{f} = 2x^2 + 2x + 1$'dir. İlk indirgeme dereceyi korur, ikincisi dereceyi kaybeder.

## Test

::: theorem thm:irrt-mod-p (Mod p indirgenemez)
$f \in \mathbb{Z}[x]$, $n \geq 1$ dereceli bir ilkel polinom olsun ve $p$, $f$'nin baş katsayısını bölmeyen bir asal olsun. $\overline{f}$, $\mathbb{F}_p[x]$ içinde indirgenemezse, $f$ hem $\mathbb{Z}[x]$ içinde hem $\mathbb{Q}[x]$ içinde indirgenemezdir.
:::

::: proof
$\mathbb{Z}[x]$ içinde $f = gh$ olsun ve $g$ ile $h$'nin hiçbiri tersinir olmasın. $g$ bir $c$ sabiti olsaydı, $c$, $f$'nin her katsayısını bölerdi. $f$ ilkel olduğundan $c = \pm 1$ olurdu ve $g$ tersinir olurdu. Demek ki $\deg g \geq 1$ ve aynı biçimde $\deg h \geq 1$.

$f$'nin baş katsayısı $a_n$, $g$ ile $h$'nin baş katsayılarının çarpımıdır. $p \nmid a_n$ olduğundan $p$ bunların hiçbirini bölmez. Böylece $\deg \overline{g} = \deg g \geq 1$ ve $\deg \overline{h} = \deg h \geq 1$ olur. İndirgeme bir homomorfizma olduğundan $\overline{f} = \overline{g} \, \overline{h}$, daha küçük dereceli iki polinomun çarpımıdır. Bu, $\overline{f}$'nin indirgenemez olmasıyla çelişir. Demek ki $f$, $\mathbb{Z}[x]$ içinde indirgenemezdir ve @prop:pring-irreducible-over-fraction-field gereğince $\mathbb{Q}[x]$ içinde de indirgenemezdir.
:::

::: lean thm:irrt-mod-p
:::

Baş katsayı için konan varsayım gereklidir.

::: pitfall pit:irrt-leading-coefficient (Derece korunmalıdır)
$f = 2x^2 + 3x + 1 = (2x + 1)(x + 1)$ polinomu ilkeldir ve indirgenebilirdir. $2$ modülündeki indirgemesi $\overline{f} = x + 1$ olur ve bu indirgenemezdir. @thm:irrt-mod-p ile bir çelişki yoktur, çünkü $2$ baş katsayıyı böler: $2x + 1$ çarpanı $1$ tersinir elemanına dönüştü. Derece düştüğünde bir çarpan tersinir elemana dönüşebilir ve test bir şey söylemez.
:::

Teoremin karşıtı yanlıştır. $x^2 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir, ama $2$ modülünde $(x + 1)^2$, $5$ modülünde $(x - 2)(x + 2)$ olur. Bir polinom bazı asallar modülünde indirgenebilir, başka asallar modülünde indirgenemez olabilir. @sec:irrt-x4-plus-1, $\mathbb{Q}$ üzerinde indirgenemez olduğu hâlde her asal modülünde indirgenebilir olan bir polinom verir.

::: example ex:irrt-mod-3 (3 modülünde bir beşinci derece polinom)
$f = x^5 - x - 1$ olsun. $f$ monik olduğundan her asal derecesini korur. $2$ modülünde $x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1)$ olur, yani 2 asalı işe yaramaz. $3$ modülünde $x^5 + 2x + 2$ olur. Bunun $\mathbb{F}_3$ içinde kökü yoktur ve 2. dereceden indirgenemez çarpanı yoktur. Sonraki başlıktaki test bunu kontrol eder ve @alg:irrt-finite-field bunu bir aramayla yapar. Böylece $\overline{f}$, $\mathbb{F}_3$ üzerinde indirgenemezdir ve $f$, $\mathbb{Q}$ üzerinde indirgenemezdir.
:::

## $p$ elemanlı cisim üzerinde indirgenemezlik testi

Teorem, $\mathbb{F}_p$ üzerinde bir indirgenemezlik testine ihtiyaç duyar. En basit test deneme bölmesidir. $\deg g \leq \deg h$ olmak üzere $f = gh$ ise $\deg g \leq n/2$ olur. Baş katsayısını $h$'ye aktararak $g$'yi monik de alabiliriz. Bu yüzden derecesi en çok $n/2$ olan monik polinomları denemek yeter.

::: algorithm alg:irrt-finite-field (Deneme bölmesiyle $\mathbb{F}_p$ üzerinde indirgenemezlik)
1. $n = \deg f$ olsun
2. $d = 1, 2, \dots, \lfloor n/2 \rfloor$ için:
3. | $\mathbb{F}_p$ üzerinde $d$ dereceli her monik $g$ için:
4. | | $g$, $f$'yi bölüyorsa “indirgenebilir” döndürün
5. “indirgenemez” döndürün
:::

`irreducible` paketi, $d$ dereceli monik polinomları `Monics` fonksiyonuyla listeler ve Bölüm 2'deki `fpoly` paketinin `Mod` fonksiyonuyla böler.

```go file=examples/A4/irreducible/irreducible.go region=trial
// IsIrreducibleFp reports whether f of degree n >= 1 is irreducible over
// F_p, by trial division: f is reducible exactly when some monic g with
// 1 <= deg g <= n/2 divides f, since a factorization f = gh has a factor of
// degree at most n/2.
func IsIrreducibleFp(f fpoly.Poly) bool {
    n := f.Deg()
    if n < 1 {
        return false
    }
    for d := 1; 2*d <= n; d++ {
        for _, g := range Monics(f.P, d) {
            if f.Mod(g).IsZero() {
                return false
            }
        }
    }
    return true
}
```

$d$ dereceli $p^d$ tane monik polinom vardır, bu yüzden arama en kötü durumda yaklaşık $p^{n/2}$ bölme yapar. Bu bölümdeki küçük asallar ve dereceler için bu hızlıdır. @sec:irrt-factoring, maliyeti yalnızca $n$ ve $\log p$'nin bir kuvveti gibi artan yöntemleri anlatır.

## Çarpanların dereceleri

$\overline{f}$ indirgenebilir olduğunda bile, onun çarpanlara ayrılışı bize bir şey söyler. $f$'nin $\mathbb{Z}$ üzerindeki bir çarpanı, $\overline{f}$'nin aynı dereceli bir çarpanına indirgenir ve $\overline{f}$'nin çarpanlara ayrılışı tektir. Böylece $p$ modülündeki dereceler, $\mathbb{Z}$ üzerindeki dereceleri sınırlar.

::: proposition prop:irrt-mod-p-degrees (Mod p çarpan dereceleri)
$f \in \mathbb{Z}[x]$, $n$ dereceli bir ilkel polinom olsun ve $p$, $f$'nin baş katsayısını bölmeyen bir asal olsun. $\overline{f} = c\, g_1 g_2 \cdots g_r$ olsun; burada $c \in \mathbb{F}_p$ ve $g_i$ polinomları dereceleri $d_1, \dots, d_r$ olan monik indirgenemez polinomlardır. $f$'nin $\mathbb{Z}[x]$ içinde $k$ dereceli bir çarpanı varsa, $k$ sayısı $d_1, \dots, d_r$ sayılarından bazılarının toplamıdır.
:::

::: proof
$\deg g = k$ olmak üzere $f = gh$ olsun. @thm:irrt-mod-p ispatındaki gibi, $p$ iki baş katsayıdan hiçbirini bölmez, dolayısıyla $\deg \overline{g} = k$ olur ve $\overline{g}$, $\overline{f}$'yi böler. $\overline{g}$'yi bir sabitle monik indirgenemezlerin çarpımı olarak yazın. Bunların her biri $\overline{f}$'yi böler. Bu yüzden $\mathbb{F}_p[x]$ içindeki tek türlü çarpanlama (@prop:minp-unique-factorization) gereğince $\overline{g}$'nin çarpanları, her biri $\overline{f}$'dekinden fazla kullanılmamak üzere, $g_i$'lerden bazılarıdır. Böylece $k = \deg \overline{g}$, bunların derecelerinin toplamıdır.
:::

Demek ki her asal, bir çarpan için olası derecelerden oluşan bir küme verir ve $\mathbb{Z}$ üzerindeki bir çarpanın derecesi bu kümelerin hepsinde bulunmalıdır. Kümelerin, $1 \leq k \leq n - 1$ olan ortak bir $k$ derecesi yoksa $f$ indirgenemezdir. Paketin `FactorDegrees` fonksiyonu, $d_1, \dots, d_r$ listesini artan sırada döndürür.

::: example ex:irrt-degree-patterns (İki asal birlikte)
Yine $f = x^5 - x - 1$ alın. $2$ modülünde çarpan dereceleri $2, 3$'tür, yani $f$'nin $\mathbb{Z}$ üzerindeki bir çarpanının derecesi $2$ ya da $3$'tür. $23$ modülünde çarpan dereceleri $1, 4$'tür, yani bir çarpanın derecesi $1$ ya da $4$'tür. Hiçbir derece iki kümede birden bulunmaz, bu yüzden $f$ indirgenemezdir. Asallardan hiçbiri bunu tek başına ispatlamaz. @fig:irrt-mod-p-degrees içindeki resim, 50'nin altındaki bütün asallar modülünde dereceleri gösteriyor.
:::

::: figure fig:irrt-mod-p-degrees {fig=a4-irrt-mod-p-degrees width=0.95}
$x^5 - x - 1$ polinomunun, $p < 50$ olan her asal modülünde indirgenemez çarpanlarının dereceleri. Her satır bir asaldır ve her çubuk bir çarpandır; uzunluğu çarpanın derecesine eşittir. 50'nin altında dört örüntü görülür: $5$; $2, 3$; $1, 4$ ve $1, 1, 3$. Tek çubuklu her satır indirgenemezliği tek başına ispatlar, $2, 3$ ve $1, 4$ satırları ise birlikte ispatlar.
:::

Resimdeki örüntüler rastgele değildir. İndirgemeleri tekrarlı çarpan içermeyen, $n$ dereceli bir monik $f$ için $p$ modülündeki örüntü, $f$'nin $n$ karmaşık kökünün bir permütasyonunun devir tipidir. A5, bunu $f$'nin Galois grubuyla açıklar. Frobenius'un bir teoremi, grupta bulunan her devir tipinin asalların pozitif bir oranı için ortaya çıktığını söyler.

::: check chk:irrt-mod-p
1. $f = 6x^3 + 4x^2 - 3x + 9$ polinomunu $2$, $3$ ve $5$ modülünde indirgeyin. Bu asallardan hangileri için $\deg \overline{f} = \deg f$ olur?
2. @thm:irrt-mod-p yardımıyla, $2$ modülünde indirgeyerek $x^3 + 3x^2 + 4x + 7$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin.
3. $6$ dereceli ilkel bir $f$ polinomunun bir asal modülünde çarpan dereceleri $3, 3$, başka bir asal modülünde $1, 5$'tir. $f$ indirgenemez midir?
4. $f = 2x^3 + x + 1$ için @thm:irrt-mod-p içinde neden $p = 2$ kullanamayız?
:::

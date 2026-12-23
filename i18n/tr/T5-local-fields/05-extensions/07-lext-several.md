---
title: "Birden çok genişlemesi olan bir cisim"
source: content/T5-local-fields/05-extensions/07-lext-several.md
source_hash: "d8d84f13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $K$, aşikâr olmayan, Arşimetçi olan ya da olmayan bir $\lvert x \rvert_v$ mutlak değeri olan herhangi bir cisim ve $K_v$ onun tamlaması olsun. $K$ cisminin tam olması gerekmez. $L$, $K$'nin $n$ dereceli sonlu ayrılabilir bir genişlemesi olsun. $L$'nin bir $w$ yeri, $\lvert x \rvert_v$'yi genişleten bir mutlak değer içeriyorsa $v$'nin *üstündeki* bir yerdir. $w$'de böyle yalnız bir mutlak değer vardır ve onu $\lvert x \rvert_w$ olarak yazıyoruz. $L$'nin tamlaması $L_w$'dir ve $K$'nin $L_w$'deki kapanışı olan $K_v$'yi içerir.

İlkel eleman teoremi (@thm:sepn-primitive-element) gereğince $L = K(a)$'dır. $h(x)$, $a$'nın $K$ üzerindeki minimal polinomu olsun. Daha büyük $K_v$ cismi üzerinde bu polinom, monik indirgenemez $h_j \in K_v[x]$ ile
$$ h(x) = h_1(x) \cdots h_g(x) , $$ {#eq:lext-local-factors}
biçiminde indirgenebilir olabilir. Bunlar birbirinden farklıdır, çünkü $h(x)$ ayrılabilirdir.

::: theorem thm:lext-tensor ($v$'nin üstündeki yerler) {lean="none: Mathlib has the places of a number field and their completions, but not the decomposition of the tensor product"}
$K$, $v$ ve $L = K(a)$ yukarıdaki gibi olsun.

1. Her $j$ için $L$'nin $v$'nin üstünde, şu özelliği olan yalnız bir $w_j$ yeri vardır: $K_v$ üzerinde, $x$'i $a$'ya gönderen bir $K_v[x]/(h_j) \cong L_{w_j}$ izomorfizması vardır. $w_1, \dots, w_g$ yerleri birbirinden farklıdır ve $L$'nin $v$'nin üstündeki bütün yerleridir.
2. $y \otimes c \mapsto (cy)_w$ dönüşümü, $K_v$-cebirlerinin şu izomorfizmasıdır:
$$ L \otimes_K K_v \cong \prod_{w \mid v} L_w . $$ {#eq:lext-tensor}
Özel olarak $\sum_{w \mid v} [L_w : K_v] = [L : K]$'dir.
:::

::: proof
**Bir çarpandan bir yere.** $E_j = K_v[x]/(h_j)$ cismi $K_v$'nin sonlu bir genişlemesidir, dolayısıyla $E_j$'nin tam olarak bir mutlak değeri $K_v$'ninkini genişletir. Bu, @thm:lext-extension teoremidir ve Arşimetçi bir $K_v$ için @sec:lext-extension kısmının başıdır. $a \mapsto x$ dönüşümü $L$'yi $E_j$'ye $K$ üzerinde gömer ve mutlak değeri $L$'ye kısıtlıyoruz. Bu, $v$'nin üstündeki bir $w_j$ yerini verir. $x$'in kuvvetleri $E_j$'nin $K_v$ üzerindeki bir tabanıdır ve $K$, $K_v$'de yoğundur. Demek ki @thm:lext-norms gereğince $L$'nin görüntüsü $E_j$'de yoğundur. Dolayısıyla $E_j$, $L_{w_j}$ tamlamasıdır (@cor:lcmp-recognize).

**Farklı yerler.** $L_{w_j}$ cisminde $a$ elemanının $K_v$ üzerindeki minimal polinomu $h_j(x)$'tir. Demek ki yer çarpanı belirler ve 1. maddede her $j$ için yalnız bir yer vardır.

**Bütün yerler.** $w$, $v$'nin üstündeki bir yer olsun. $L_w$'nin $K_v(a)$ alt cismi $K_v$'nin sonlu bir genişlemesidir, dolayısıyla $L_w$'de kapalıdır (@cor:lext-unique). Yoğun $L$ alt cismini içerir. Dolayısıyla $L_w = K_v(a)$'dır. $a$'nın $K_v$ üzerindeki minimal polinomu $h(x)$'in indirgenemez bir çarpanıdır; bu, $h_j(x)$ olsun. Demek ki $a \mapsto x$ ile $L_w \cong E_j$'dir. Bu izomorfizma mutlak değeri korur, çünkü $E_j$'nin yalnız bir mutlak değeri vardır. Demek ki $w = w_j$'dir.

**Çarpım.** @thm:tnsm-fields gereğince $L \otimes_K K_v$ cebri $K_v[x]/(h)$'ye ve $E_j$ cisimlerinin çarpımına izomorftur. $a \otimes 1$ elemanı her çarpanda $x$'e gider, dolayısıyla $E_j \cong L_{w_j}$ ile bu, 2. maddedeki dönüşümdür. $K_v$ üzerindeki dereceler son iddiayı verir.
:::

$K = \mathbb{Q}$ ve $v = p$ için bu, @thm:padl-factors teoremidir. Burada, bir mutlak değeri olan bütün cisimler için geçerlidir. $K = \mathbb{Q}$ ve $v = \infty$ için $h_j(x)$ çarpanlarının derecesi $1$ ya da $2$'dir ve bir sayı cisminin gerçek yerlerini ve karmaşık yerlerini elde ederiz.

::: corollary cor:lext-local-norm (Yerel dereceler, normlar ve izler) {lean="none: the proof needs the decomposition of the tensor product into completions, which Mathlib does not have"}
$y \in L$ olsun.

1. Norm ve iz $N_{L/K}(y) = \prod_{w \mid v} N_{L_w/K_v}(y)$ ve $\operatorname{Tr}_{L/K}(y) = \sum_{w \mid v} \operatorname{Tr}_{L_w/K_v}(y)$'dir.
2. $\prod_{w \mid v} \lvert y \rvert_w^{[L_w : K_v]} = \lvert N_{L/K}(y) \rvert_v$'dir.
3. $v$ değerlemesi ayrık ise $\sum_{w \mid v} e_wf_w = [L : K]$'dir; burada $e_w$ ve $f_w$, $w$'nin $v$ üzerindeki dallanma indeksi ve kalan sınıfı derecesidir.
:::

::: proof
1. $L$'nin $K$ üzerindeki bir tabanı, $L \otimes_K K_v$'nin $K_v$ üzerindeki bir tabanıdır da. $y$ ile çarpmanın matrisi ikisi için de aynıdır. @eq:lext-tensor gereğince bu matris, başka bir tabanda, her $w$ için bir bloğu olan blok köşegen bir matristir. Blok, $L_w$ üzerinde $y$ ile çarpmanın matrisidir.
2. Bu, 1. maddeden ve $\lvert y \rvert_w^{[L_w : K_v]} = \lvert N_{L_w/K_v}(y) \rvert_v$ eşitliğinden çıkar.
3. Bir tamlamanın değer grubu ve kalan sınıfı cismi aynıdır (@prop:lcmp-invariants). Demek ki $e_w$ ve $f_w$, $L_w/K_v$'ye aittir ve @thm:lext-ef gereğince $[L_w : K_v] = e_wf_w$'dir.
:::

Şimdi açılıştaki uyarıyı (@pit:lext-formula) anlıyoruz. $\mathbb{Q}_7$ üzerinde $x^2 - 2$ polinomunun iki çarpanı vardır, dolayısıyla $\mathbb{Q}(\sqrt2)$'nin $7$'nin üstünde iki yeri vardır. Normlu formül $(\lvert y \rvert_{w_1}\lvert y \rvert_{w_2})^{1/2}$'yi verir.

::: pitfall pit:lext-inseparable (Genişleme ayrılabilir olmalıdır)
@ex:lext-defect örneğinde $L = K(u)$'dur ve $x^p - u^p$, $u$'nun minimal polinomudur. $K$'nin tamlaması $\mathbb{F}_p((t))$'dir ve $u$'yu içerir. Demek ki $K_v$ üzerinde polinom $(x - u)^p$'dir. $v$'nin üstünde $L_w = K_v$ olan yalnız bir yer vardır ve yerel derece $p$ değil $1$'dir. $L \otimes_K K_v$ cebrinin nilpotent elemanları vardır, dolayısıyla cisimlerin bir çarpımı değildir.
:::

::: example ex:lext-cube-root-ten ($\mathbb{Q}(\sqrt[3]{10})$'un yerleri)
$h(x) = x^3 - 10$'u $\mathbb{Q}_p$ üzerinde çarpanlarına ayırıyoruz. Sonuç @fig:lext-several içindedir.

- $p = 2$ ve $p = 5$. Newton çokgeninin eğimi $-\frac13$ olan yalnız bir kenarı vardır. Demek ki $h(x)$, $e = 3$ ve $f = 1$ ile indirgenemezdir.
- $p = 3$. $x = z + 1$ yerine koyması, köşeleri $(0, 2)$, $(1, 1)$, $(3, 0)$ olan $z^3 + 3z^2 + 3z - 9$'u verir. Demek ki $\mathbb{Q}_3$'te bir kök ve $e = 2$ olan bir kuadratik çarpan vardır. $c$ bu kök ise öteki kökler, mertebesi $3$ olan $\zeta$ ile $c\zeta$ ve $c\zeta^2$'dir. Demek ki iki tamlama $\mathbb{Q}_3$ ve $\mathbb{Q}_3(\zeta)$'dır.
- $p = 7$. $7$ modülündeki küpler $0, 1, 6$'dır ve $10 \equiv 3$'tür. Demek ki $h(x)$, $7$ modülünde indirgenemezdir ve $f = 3$ olan yalnız bir yer vardır.
- $p = 11$. $11$ modülündeki her sınıf tek bir biçimde bir küptür, çünkü $3$, $10$'u bölmez. Demek ki $f = 1$ ve $f = 2$ olan iki yer vardır.
- $p = 37$. Burada $3^3 = 27 \equiv -10$'dur, dolayısıyla $-3$, $10$'un bir küpköküdür. Ayrıca $3 \mid 36$'dır, dolayısıyla üç kök ve $e = f = 1$ olan üç yer vardır.
- $v = \infty$. Yalnız bir gerçek kök ve bir karmaşık kök çifti vardır, dolayısıyla yalnız bir gerçek yer ve yalnız bir karmaşık yer vardır.
:::

::: figure fig:lext-several {fig=t5-lext-several width=0.95}
$\mathbb{Q}(\sqrt[3]{10})$'un $p = 2, 3, 5, 7, 11$'in üstündeki yerleri. Her kutu, $x^3 - 10$'un $\mathbb{Q}_p$ üzerindeki bir indirgenemez çarpanıdır ve genişliği $ef$ derecesidir. Her satırda genişliklerin toplamı $3$'tür. Daha koyu kutularda $e > 1$'dir.
:::

::: example ex:lext-all-places (Bütün yerlerde tek bir eleman)
$L = \mathbb{Q}(\sqrt[3]{10})$'da $y = \sqrt[3]{10} - 2$ olsun. Bu, $(z + 2)^3 - 10 = z^3 + 6z^2 + 12z - 2$'nin bir köküdür, dolayısıyla $N_{L/\mathbb{Q}}(y) = 2$'dir.

- $p \neq 2$ olan bir $p$'nin üstünde katsayılar $\mathbb{Z}_p$'dedir ve sonuncusu bir birimdir. Demek ki bütün köklerin büyüklüğü $1$'dir ve $p$'nin üstündeki her $w$ için $\lvert y \rvert_w = 1$'dir.
- $2$'nin üstünde, yerel derecesi $3$ olan yalnız bir yer vardır. Demek ki $\lvert y \rvert_w = \lvert 2 \rvert_2^{1/3} = 2^{-1/3}$ ve $\lvert y \rvert_w^3 = \frac12$'dir.
- Gerçek yerde $\lvert y \rvert = 0.1544\dots$'tür ve karmaşık yerde büyüklüğün karesi $12.95\dots$'tir. $v = \infty$ ile sonucun 2. maddesi gereğince bu iki sayının çarpımı kesin olarak $2$'dir.

Demek ki bütün $\lvert y \rvert_w^{[L_w : \mathbb{Q}_v]}$ sayılarının çarpımı $\frac12 \cdot 2 = 1$'dir. Bu kısmın sonundaki “Kendinizi sınayın”, bunun bir sayı cismindeki her $y \neq 0$ için geçerli olduğunun bir ispatını ister.
:::

@prop:lext-residual örneği bir yönteme dönüştürür. $g(x)$'i $p$ modülünde çarpanlarına ayırıyoruz ve her çok katlı kök için bir kaydırmadan sonra Newton çokgenine bakıyoruz.

::: algorithm alg:lext-places (Newton çokgenlerinden yerler)
Girdi: çok katlı kökü olmayan monik bir $g \in \mathbb{Z}[x]$ polinomu ve bir $p$ asalı. Çıktı: $g(x)$'in $\mathbb{Q}_p$ üzerindeki indirgenemez çarpanlarının $(e, f)$ ikilileri ya da “karar verilmedi” cevabı. $g(x)$, $\mathbb{Q}$ üzerinde indirgenemez ise bunlar, $\mathbb{Q}[x]/(g)$'nin $p$'nin üstündeki $w$ yerleri için $(e_w, f_w)$ ikilileridir.

1. $\bar g(x)$'i $p$ modülünde çarpanlarına ayırın. $d$ dereceli basit bir çarpan, $e = 1$ ve $f = d$ olan bir yer verir. Çok katlı bir çarpanın derecesi $1$'den büyükse karar vermeden durun.
2. Çok katlı bir $x - \bar c$ çarpanı için, $v(\alpha - c) > 0$ olan $\alpha$ köklerine ait yerleri, $n = 0$ ile 3. adımla bulun.
3. $v(\alpha - c) > n$ olan kökleri ele almak için önce $g(c)$'ye bakın. $g(c) = 0$ ise $c$, $e = f = 1$ olan bir yer verir ve $g(x)$'i $x - c$'ye böleriz. Sonra $g(x + c)$'nin çokgeninin, eğimleri $-m$ ve $m > n$ olan kenarlarını hesaplayın. Her kenar için kalan polinomunu çarpanlarına ayırın. $d$ dereceli basit bir çarpan, $e$'si $m = \frac he$'den gelen ve $f = d$ olan bir yer verir. Çok katlı bir çarpan $y - \bar u$ ve $e = 1$ ise, $c$ ve $n$'nin yerine $c + up^m$ ve $m$ ile 3. adımı yeniden yapın. Öteki her çok katlı çarpan algoritmayı karar vermeden durdurur.

```go file=examples/T5/newton/newton.go region=places
// Places returns the places over p of Q[x]/(g) for a monic g without multiple
// roots. The second result is false if the method does not decide.
func Places(g []*big.Int, p int64) ([]Place, bool) {
    r := make([]int64, len(g))
    for i, a := range g {
        r[i] = new(big.Int).Mod(a, big.NewInt(p)).Int64()
    }
    var out []Place
    for _, u := range FactorMod(r, p) {
        if u.M == 1 { // Hensel's lemma: an unramified extension
            out = append(out, Place{1, len(u.R) - 1})
        } else if len(u.R) > 2 { // a multiple factor of degree 2 or more
            return nil, false
        } else if t, ok := near(g, p, big.NewInt((p-u.R[0])%p), 0); ok {
            out = append(out, t...)
        } else {
            return nil, false
        }
    }
    return out, true
}

// near returns the places that belong to the roots a with v(a - c) > n.
func near(g []*big.Int, p int64, c *big.Int, n int) (out []Place, ok bool) {
    g = Shift(g, c)
    if g[0].Sign() == 0 { // c is a root
        out, g = append(out, Place{1, 1}), g[1:]
    }
    for _, s := range Polygon(g, p) {
        if s.H <= n*s.E {
            break // the other roots are farther from c
        }
        for _, u := range FactorMod(Residual(g, p, s), p) {
            if u.M == 1 {
                out = append(out, Place{s.E, len(u.R) - 1})
            } else if s.E > 1 || len(u.R) > 2 {
                return nil, false
            } else { // a multiple root u of the residual polynomial
                w := new(big.Int).Exp(big.NewInt(p), big.NewInt(int64(s.H)), nil)
                w.Mul(w, big.NewInt(p-u.R[0]))
                t, ok := near(g, p, w, s.H)
                if !ok {
                    return nil, false
                }
                out = append(out, t...)
            }
        }
    }
    return out, true
}
```
:::

Algoritma sona erer. $c$'nin bir $\alpha$ köküne uzaklığı kökler arasındaki uzaklıklardan küçükse yalnızca $\alpha$ kalır ve onun kenarının uzunluğu $1$'dir. Algoritma bir cevap verdiğinde cevap, Hensel lemması ve @prop:lext-residual gereğince doğrudur. $x^3 - 10$ için bütün asallara karar verir. Guàrdia, Montes ve Nart'ın yöntemi kalan durumları da ele alır. Bu yöntem, $x - c$'nin yerine daha yüksek dereceli polinomlarla, daha yüksek mertebeden çokgenler kullanır [@guardia2012].

::: check chk:lext-several
1. $\mathbb{Q}(\sqrt[3]{10})$'un $13$'ün üstündeki yerlerini $e$ ve $f$'leriyle bulun.
2. $m$ kare çarpanı olmayan bir sayı olmak üzere $L = \mathbb{Q}(\sqrt m)$ olsun. $2$'nin üstündeki yerleri $m$'nin $8$ modülündeki sınıfıyla betimleyin.
3. Çarpım formülü $\mathbb{Q}$ için geçerlidir. $\lvert y \rvert_w^{[L_w : \mathbb{Q}_v]}$ mutlak değerlerini kullanırsak her $L$ sayı cismi için geçerli olduğunu @cor:lext-local-norm ile ispatlayın.
:::

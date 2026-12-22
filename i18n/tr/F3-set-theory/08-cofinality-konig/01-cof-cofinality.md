---
title: Kofinalite
source: content/F3-set-theory/08-cofinality-konig/01-cof-cofinality.md
source_hash: "4708f0bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\alpha$ ordinalinin bazı alt kümeleri $\alpha$'nın tepesine kadar uzanır, bazıları ise onun altında kalır. $\alpha$'nın kofinalitesi, tepeye ulaşan alt kümelerin sıra tiplerinin en küçüğüdür.

::: definition def:cof-cofinal (Kofinal alt küme)
$\alpha$ bir ordinal olsun. Her $\beta < \alpha$ için $\beta \le \gamma$ olacak şekilde bir $\gamma \in X$ varsa, $X \subseteq \alpha$ alt kümesine $\alpha$'nın **kofinal alt küme**si (cofinal subset) denir. Değerlerini $\alpha$'da alan bir fonksiyonun görüntü kümesi $\alpha$'nın kofinal alt kümesi ise, fonksiyon $\alpha$'da kofinaldir.
:::

::: lean def:cof-cofinal
:::

Yani $\alpha$'nın hiçbir elemanı $X$'in tamamının üstünde değilse $X$, $\alpha$'da kofinaldir. Boş küme $0$'da kofinaldir. $\alpha = \beta + 1$ ise $\alpha$'nın bir alt kümesi ancak ve ancak $\beta$'yı içeriyorsa kofinaldir. $\alpha$ bir limit ise $X$ alt kümesi ancak ve ancak $\sup X = \alpha$ ise kofinaldir.

::: definition def:cof-cofinality (Kofinalite)
Bir $\alpha$ ordinalinin **kofinalite**si (cofinality), $\operatorname{cf} \alpha$ ile yazılır ve $\alpha$'nın kofinal alt kümelerinin sıra tiplerinin en küçüğüdür.
:::

::: lean def:cof-cofinality
:::

$\alpha$ ordinali kendisinin kofinal bir alt kümesidir, bu yüzden $\operatorname{cf} \alpha \le \alpha$. $X$, $\operatorname{cf} \alpha$ tipinde kofinal bir alt küme ise, $X$'in artan sırayla sıralanışı, $\operatorname{cf} \alpha$'dan $\alpha$'ya kesin artan ve kofinal bir dönüşümdür.

::: example ex:cof-small (Küçük kofinaliteler)
1. $\operatorname{cf} 0 = 0$, çünkü $\emptyset$, $0$'da kofinaldir.
2. $\operatorname{cf} (\beta + 1) = 1$, çünkü $\{\beta\}$ kofinaldir ve $\beta + 1$'in kofinal bir alt kümesi boş değildir.
3. $\operatorname{cf} \omega = \omega$. $\omega$'nın sonlu ve boş olmayan bir alt kümesinin bir en büyük elemanı $n$ vardır ve $n + 1$ onun üstündedir. Bu yüzden $\omega$'nın her kofinal alt kümesi sonsuzdur ve sıra tipi $\omega$'dır.
4. $\operatorname{cf} (\omega + \omega) = \omega$. $\{\omega + n : n < \omega\}$ kümesi kofinaldir ve sonlu bir küme, madde 3'teki gibi kofinal değildir.
5. $\operatorname{cf} \omega_\omega = \omega$. $\omega_\omega$, $\omega_n$ ordinallerinin supremumu olduğu için $\{\omega_n : n < \omega\}$ kümesi $\omega_\omega$'da kofinaldir.
:::

@fig:cof-cofinal içindeki resim madde 4'ü gösteriyor. $\omega + \omega$ ordinalinin çok sayıda kofinal alt kümesi vardır ve her birinin sıra tipi $\omega$ ya da daha büyüktür.

::: figure fig:cof-cofinal {fig=f3-cof-cofinal width=0.85}
$\omega + \omega$ ordinali. Renkli gösterilen $\omega + 2n$ noktaları, sıra tipi $\omega$ olan kofinal bir alt küme oluşturur. İlk blok $\omega$ kofinal değildir, çünkü $\omega$ onun tamamının üstündedir.
:::

Kofinal bir dönüşümün artan olması gerekmez. Sonraki lemma, her kofinal dönüşümü, tipi daha büyük olmayan kofinal bir alt kümeye çevirir.

::: lemma lem:cof-any-map (Kofinal bir dönüşüm kofinal bir alt küme verir)
$\beta$ ve $\alpha$ ordinal olsun. $h : \beta \to \alpha$ fonksiyonu $\alpha$'da kofinal ise $\operatorname{cf} \alpha \le \beta$.
:::

::: proof
Her $\eta < \xi$ için $h(\eta) < h(\xi)$ ise $\xi < \beta$ elemanına rekor diyelim ve rekorların kümesine $R$ diyelim. $h$ fonksiyonu $R$ üzerinde kesin artandır. Bu yüzden $h[R]$, $R$'nin sıra tipine sahiptir ve $R \subseteq \beta$ olduğu için bu tip en çok $\beta$'dır.

$h[R]$'nin $\alpha$'da kofinal olduğunu gösterelim. $\gamma < \alpha$ olsun. $h$ kofinal olduğu için $h(\xi) \ge \gamma$ olan bir $\xi$ vardır. Böyle en küçük $\xi$'yi alın. Her $\eta < \xi$ için $h(\eta) < \gamma \le h(\xi)$ olur, bu yüzden $\xi$ bir rekordur ve $h(\xi) \in h[R]$ elemanı $\gamma$'ya eşit ya da ondan büyüktür. Böylece $\operatorname{cf} \alpha$ en çok $h[R]$'nin tipidir ve bu tip en çok $\beta$'dır.
:::

::: lean lem:cof-any-map
:::

::: proposition prop:cof-cof-cof (Kofinalite bir kardinaldir)
$\alpha$ bir ordinal olsun.

1. $\operatorname{cf} \alpha$ bir kardinaldir.
2. $\operatorname{cf} \operatorname{cf} \alpha = \operatorname{cf} \alpha$.
3. $\alpha$ bir limit ise $\operatorname{cf} \alpha \ge \omega$.
:::

::: proof
1. $\theta = \operatorname{cf} \alpha$ olsun ve $f : \theta \to \alpha$ kesin artan ve kofinal olsun. $g : |\theta| \to \theta$ bir birebir örten fonksiyon olsun. $f \circ g$ dönüşümü $f$ ile aynı görüntü kümesine sahiptir, bu yüzden $\alpha$'da kofinaldir ve @lem:cof-any-map gereğince $\theta \le |\theta|$ olur. Böylece $\theta = |\theta|$ olur ve $\theta$ bir kardinaldir.
2. Bu, @exr:cof-cof-cof alıştırmasıdır.
3. Bir $\alpha$ limitinin sonlu ve boş olmayan bir alt kümesinin bir en büyük elemanı $\gamma$ vardır ve $\gamma + 1 < \alpha$ onun üstündedir. Bu yüzden $\alpha$'nın kofinal bir alt kümesi sonsuzdur.
:::

::: lean prop:cof-cof-cof
:::

Bir $\kappa$ kardinali için $\operatorname{cf} \kappa$ yazdığımızda, $\kappa$'nın Bölüm 6'daki başlangıç ordinali olarak kofinalitesini kastederiz. Madde 1 gereğince $\operatorname{cf} \kappa$ bir kardinaldir ve $\operatorname{cf} \kappa \le \kappa$.

## Epsilon sıfırın altındaki ordinaller

$\alpha < \varepsilon_0$ olan her ordinalin bir normal biçimi vardır (@thm:oar-cantor-normal-form) ve normal biçimin son terimi kofinaliteyi verir. Sıfırdan farklı bir $\alpha$'yı $\alpha = \beta + \omega^\gamma$ diye yazın; burada $\omega^\gamma$ son terimin bir kopyasıdır. $\gamma = 0$ ise $\alpha = \beta + 1$ bir ardıldır ve $\operatorname{cf} \alpha = 1$. $\gamma > 0$ ise $\alpha$ bir limittir ve şu $\alpha[n]$ terimleri kofinal bir dizi oluşturur:

$$\alpha[n] = \beta + \omega^\delta \cdot n \text{ eğer } \gamma = \delta + 1, \qquad \alpha[n] = \beta + \omega^{\gamma[n]} \text{ eğer } \gamma \text{ bir limitse}.$$

$\gamma = \delta + 1$ için $\omega^{\delta + 1} = \omega^\delta \cdot \omega$ ordinali, $\omega^\delta \cdot n$ ordinallerinin supremumudur. $\gamma$ limit ise $\omega^\gamma$ ordinali, $\xi < \gamma$ olan $\omega^\xi$ ordinallerinin supremumudur (@def:oar-exponentiation) ve $\gamma[n]$ terimleri, $\gamma$ üzerinde tümevarımla, $\gamma$'da kofinaldir. Toplama sağ argümanında süreklidir, bu yüzden her iki durumda da $\alpha[n]$ terimleri $\alpha$'da kofinaldir. Böylece $\alpha < \varepsilon_0$ olan her limit $\alpha$ için $\operatorname{cf} \alpha = \omega$.

::: algorithm alg:cof-ordinal (Epsilon sıfırın altında kofinalite)
Girdi: normal biçimde bir $\alpha < \varepsilon_0$ ordinali. Çıktı: $\operatorname{cf} \alpha$ ve bir limit $\alpha$ için kofinal bir dizinin $\alpha[n]$ terimleri.

1. $\alpha = 0$ ise $0$ döndürün. $\alpha$'nın son üssü $0$ ise $1$ döndürün.
2. Aksi hâlde $\omega$ döndürün. $\alpha[n]$ terimini yukarıdaki iki kuralla hesaplayın ve $\gamma$ bir limit ise kuralları $\gamma$'ya yeniden uygulayın.
:::

Go kodu, normal biçimler için Bölüm 5'teki `cnf` paketini kullanır.

```go file=examples/F3/cof/cof.go region=cof
// Cof returns the cofinality of a below ε₀: 0 for 0, 1 for a successor and ω for a limit.
func Cof(a cnf.Ord) cnf.Ord {
    switch {
    case a.IsZero():
        return cnf.Nat(0)
    case a.IsSucc():
        return cnf.Nat(1)
    default:
        return cnf.Omega()
    }
}

// Seq returns term n of a cofinal sequence of the limit a. Write a = β + ω^γ. Then term n is β + ω^δ·n when
// γ = δ + 1, and β + ω^(γ[n]) when γ is a limit, where γ[n] is term n of the sequence of γ.
func Seq(a cnf.Ord, n uint64) cnf.Ord {
    last := a[len(a)-1]
    beta := append(cnf.Ord{}, a[:len(a)-1]...)
    if last.Coef > 1 {
        beta = append(beta, cnf.Term{Exp: last.Exp, Coef: last.Coef - 1})
    }
    g := last.Exp
    if g.IsSucc() {
        if n == 0 {
            return beta
        }
        return cnf.Add(beta, cnf.Ord{{Exp: pred(g), Coef: n}})
    }
    return cnf.Add(beta, cnf.OmegaPow(Seq(g, n)))
}

// pred returns δ for a successor γ = δ + 1.
func pred(g cnf.Ord) cnf.Ord {
    d := append(cnf.Ord{}, g[:len(g)-1]...)
    if c := g[len(g)-1].Coef; c > 1 {
        d = append(d, cnf.Term{Coef: c - 1})
    }
    return d
}
```

Örneğin $\alpha = \omega^2 \cdot 3$ için $\beta = \omega^2 \cdot 2$ ve $\gamma = 2$ olur, bu yüzden $\alpha[n] = \omega^2 \cdot 2 + \omega \cdot n$. $\alpha = \omega^\omega$ için $\alpha[n] = \omega^n$. Testler, Bölüm 5'teki normal biçimlerin kofinalitesini kontrol eder. Rastgele 3000 normal biçim için $\alpha[n]$ terimlerinin $\alpha$'nın altında kaldığını, arttığını ve rastgele seçilen her daha küçük ordinali geçtiğini kontrol ederler.

::: check chk:cof-cofinality
1. $\operatorname{cf} (\omega \cdot 3 + 2)$, $\operatorname{cf} \omega^2$ ve $\operatorname{cf} (\omega^\omega + \omega^2)$ değerlerini bulun.
2. $\omega + 1$'in hangi alt kümeleri kofinaldir?
3. Çift sayılar kümesi $\omega$'da kofinal midir? Asal sayılar kümesi kofinal midir?
:::

---
title: Mod p indirgeme
source: content/A5-galois-theory/10-computing-galois-groups/04-cgal-reduction.md
source_hash: "413390da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rezolventler 3. ve 4. dereceyi çözüme bağlar, ama 5. ve daha yüksek derecelerde hızla büyür. Daha ucuz bir bilgi kaynağı, $f$ polinomunun asal modüllerde çarpanlarına ayrılışıdır. $\mathbb{F}_p$ üzerinde Galois grubu devirlidir ve $a \mapsto a^p$ Frobenius dönüşümü tarafından üretilir (@thm:ffld-galois-cyclic). Dedekind, bu dönüşümün $\mathbb{Q}$ üzerindeki grupta bir iz bıraktığını gördü.

$f = x^3 - 2$ polinomunu alın. 31 modülünde üç kökü vardır: 4, 7 ve 20, çünkü $4^3 = 64 \equiv 2$. 5 modülünde $(x - 3)(x^2 + 3x + 4)$ olur. 7 modülünde indirgenemezdir, çünkü 7 modülünde küpler $0$ ve $\pm 1$'dir. Her durumda Frobenius dönüşümü, $\mathbb{F}_p$ üzerindeki bir parçalanma cisminde $\bar f$ polinomunun köklerini permüte eder. @prop:ffld-conjugates gereğince $d$ dereceli indirgenemez bir çarpanın kökleri $d$ uzunluğunda tek bir devir oluşturur. Böylece üç durum birim permütasyonu, bir transpozisyonu ve bir 3-devri verir (@fig:cgal-frobenius). Üç devir tipinin hepsi, $x^3 - 2$ polinomunun grubu olan $S_3$ içinde bulunur.

::: figure fig:cgal-frobenius {fig=a5-cgal-frobenius width=0.95}
31, 5 ve 7 modülünde $x^3 - 2$ kübiği ve $a \mapsto a^p$ dönüşümünün $\bar f$ polinomunun üç kökü üzerindeki etkisi. Üç doğrusal çarpan birim permütasyonu verir. Bir doğrusal çarpanla indirgenemez bir ikinci dereceden çarpanın çarpımı bir transpozisyon verir. İndirgenemez bir kübik bir 3-devri verir.
:::

## Dedekind teoremi

Bir permütasyonun devir tipi, devirlerinin uzunluklarının listesidir (@def:alt-cycle-type). $\bar f$ polinomunun çarpan derecelerini artan sırayla yazın. Bu listeye $f$ polinomunun $p$ modülündeki *örüntüsü* denir. Yukarıdaki hesap, bu listenin $\bar f$ köklerinin Frobenius permütasyonunun artan sırayla yazılmış devir tipi olduğunu söyler. **Dedekind'in mod p indirgeme teoremi** (Dedekind's theorem on reduction modulo p), bu devir tipinin $f$ polinomunun grubunda bulunduğunu söyler.

::: theorem thm:cgal-dedekind (Dedekind'in mod p indirgeme teoremi) {lean="none: Dedekind's theorem on reduction modulo p is not in Mathlib, and its proof needs algebraic number theory beyond this volume"}
$f \in \mathbb{Z}[x]$, $\mathbb{Q}$ üzerindeki grubu $G \leq S_n$ olan, $n$ dereceli, monik ve ayrılabilir bir polinom olsun ve $p$, $\Delta(f)$ sayısını bölmeyen bir asal olsun. O zaman $G$, devir tipi $f$ polinomunun $p$ modülündeki örüntüsü olan bir permütasyon içerir.
:::

::: proof
$\alpha_1, \dots, \alpha_n$, $f$ polinomunun $L$ parçalanma cismindeki kökleri olsun ve @sec:cgal-discriminant içindeki gibi numaralansın. $\beta_1, \dots, \beta_n$, $\bar f$ polinomunun $\mathbb{F}_p$ üzerindeki bir $F$ parçalanma cismindeki kökleri olsun. $\bar f$ polinomunun diskriminantı $\Delta(f) \bmod p \neq 0$'dır, çünkü $\Delta$, katsayıların tam sayı katsayılı bir polinomudur. Bu yüzden $\beta_i$'ler farklıdır ve yukarıdaki gibi, devir tipi örüntü olan bir $\pi$ permütasyonu için $\beta_i^p = \beta_{\pi(i)}$ olur.

*İki polinom.* $u_1, \dots, u_n$ yeni değişkenler olsun ve şunları yazın:
$$ \Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big), \qquad \Psi = \prod_{\tau \in G} \Big(x - \sum_i u_i\alpha_{\tau(i)}\Big) . $$
$\Theta$ polinomunun, $x$ ve $u_i$ cinsinden bir polinom olarak katsayıları, $\alpha_i$ cinsinden tam sayı katsayılı simetrik polinomlardır. $\mathbb{Z}$ halkası üzerinde @thm:splf-symmetric-fundamental gereğince bunlar, $\alpha_i$'lerin temel simetrik polinomlarının tam sayı katsayılı polinomlarıdır. Bunlar işaret farkıyla $f$ polinomunun katsayılarıdır, bu yüzden $\Theta \in \mathbb{Z}[u][x]$ olur. $\rho \in G$ elemanını $\Psi$ polinomunun katsayılarına uygulamak, $\tau$ çarpanını $\rho\tau$ çarpanına gönderir, yani $\Psi$ sabit kalır. Böylece @thm:ftgt-galois-equiv gereğince $\Psi \in \mathbb{Q}[u][x]$ olur. Şimdi $\Psi$, monik $\Theta$ polinomunun monik bir çarpanıdır ve $\mathbb{Z}[u]$ bir tek türlü çarpanlama bölgesidir (@cor:pring-z-ufd). Gauss lemması (@thm:pring-gauss-lemma) gereğince içerikler çarpılır ve $\mathbb{Z}[u][x]$ içindeki monik bir polinomun $\mathbb{Q}(u)[x]$ içindeki monik bir çarpanı $\mathbb{Z}[u][x]$ içinde yer alır. Böylece $\Psi \in \mathbb{Z}[u][x]$ olur.

*İndirgeme.* Katsayıları $p$ modülünde indirgeyin. $\bar f$ polinomunun katsayıları cinsinden aynı tam sayı katsayılı polinomlar şunu verir:
$$ \bar\Theta = \prod_{\tau \in S_n} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) , $$
bu, $F[u][x]$ içinde $n!$ tane farklı doğrusal çarpanın çarpımıdır, çünkü $\beta_i$'ler farklıdır. Monik $\bar\Psi$, $\bar\Theta$ polinomunu böler. Bu yüzden $F(u)[x]$ içindeki tek türlü çarpanlamaya göre, $\lvert T\rvert = \lvert G\rvert$ olan bir $T \subseteq S_n$ kümesi vardır ve şu eşitlik geçerlidir:
$$ \bar\Psi = \prod_{\tau \in T} \Big(x - \sum_i u_i\beta_{\tau(i)}\Big) . $$

*$T$, $G$ grubunun bir yan kümesidir.* $\sigma \in G$ için her $u_i$ yerine $u_{\sigma(i)}$ koyun. $\Psi$ içindeki $\tau$ çarpanı $x - \sum_j u_j\alpha_{\tau\sigma^{-1}(j)}$ olur, yani $\tau\sigma^{-1}$ çarpanı. Bu yüzden $\Psi$ değişmez, $\bar\Psi$ de değişmez. $\bar\Psi$ içinde aynı yerine koyma, $\tau$ çarpanını $\tau\sigma^{-1}$ çarpanına gönderir, yani $T\sigma^{-1} = T$ olur. O zaman $T$, her $\tau_0 \in T$ için $\tau_0 G$ kümesini içerir ve iki küme aynı büyüklükte olduğundan $T = \tau_0 G$ olur.

*Frobenius.* $F$ içindeki katsayıların $p$. kuvvetini almak, $F[u][x]$ üzerinde $\mathbb{F}_p[u][x]$ halkasını sabit bırakan bir halka otomorfizmasıdır. Bu otomorfizma $\bar\Psi$ polinomunu sabit bırakır ve $\tau$ çarpanını $x - \sum_i u_i\beta_{\tau(i)}^p$ çarpanına, yani $\pi\tau$ çarpanına gönderir. Böylece $\pi T = T$ olur ve bir $\sigma \in G$ için $\pi\tau_0 = \tau_0\sigma$ olur. O zaman $\sigma = \tau_0^{-1}\pi\tau_0$, $\pi$ ile eşleniktir ve aynı devir tipine sahiptir (@thm:alt-conjugacy).
:::

$\sigma$ permütasyonu $\tau_0$ seçimine bağlıdır, ama $G$ içindeki eşlenik sınıfı bağlı değildir. Bu sınıf, $p$ asalının *Frobenius sınıfı*dır. Teorem yalnızca tek yönlü bir testtir. Bir örüntü, $G$ grubunun bir devir tipi içerdiğini ispatlar. Ama kaç asala bakılırsa bakılsın, bunlar $G$ grubunun bir devir tipini içermediğini ispatlamaz. @sec:cgal-chebotarev içindeki Chebotarev teoremi bunu istatistiksel bir teste çevirir.

$\Phi_n$ siklotomik polinomu ve $q \nmid n$ olan bir $q$ asalı için @thm:cycl-mod-q, $e, e, \dots, e$ örüntüsünü buldu. Burada $e$, $q$'nun $n$ modülündeki mertebesidir. Bu, $\zeta \mapsto \zeta^q$ otomorfizmasının $\Phi_n$ köklerindeki devir tipidir ve bu otomorfizma $q$ modülünde indirgenince Frobenius dönüşümü olur.

İlk sonuç, A4'teki bir sözü yerine getirir. $x^4 + 1$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir ve @prop:irrt-x4-plus-1, onun her asal modülünde indirgenebilir olduğunu elle göstermişti.

::: proposition prop:cgal-x4-plus-1 (x⁴ + 1 neden her asal modülünde indirgenebilirdir) {lean="none: the statement rests on Dedekind's theorem on reduction modulo p, which is not in Mathlib"}
$x^4 + 1$ polinomunun $\mathbb{Q}$ üzerindeki grubu $V_4$'tür ve $V_4$ içinde 4-devir yoktur. Bu yüzden $x^4 + 1$, tek sayı olan her $p$ asalı için $p$ modülünde indirgenebilirdir. 2 modülünde $(x + 1)^4$ olur.
:::

::: proof
@ex:cgal-quartic-groups örneğine göre grup $V_4$'tür ve $\Delta = 256 = 2^8$'dir. Tek sayı olan bir $p$ asalı için $\bar f$ indirgenemez olsaydı örüntü $4$ olurdu ve @thm:cgal-dedekind gereğince $V_4$ içinde bir 4-devir bulunurdu. Böyle bir devir yoktur. 2 modülünde, Frobenius dönüşümü sayesinde $(x + 1)^4 = x^4 + 1$ olur.
:::

Aynı argüman, grubunda $n$-devir bulunmayan, $n$ dereceli her indirgenemez $f$ için işler. Böyle bir $f$, $\mathbb{Q}$ üzerinde indirgenemezdir ve $\Delta(f)$ sayısını bölmeyen her asal modülünde indirgenebilirdir. @ex:cgal-quartic-groups örneğindeki dördüncü dereceden polinomlar arasında bu, $V_4$ ve $A_4$ grupları için geçerlidir.

## Örüntüyü hesaplamak

Örüntü, en büyük ortak bölenlerden gelir. @thm:ffld-factor-xq gereğince $x^{p^d} - x$, $\mathbb{F}_p$ üzerinde derecesi $d$'yi bölen monik indirgenemez polinomların çarpımıdır. Bu yüzden $\gcd(\bar f, x^{p^d} - x)$, $\bar f$ polinomunun derecesi $d$'yi bölen çarpanlarını toplar. Derecesi $d$'den küçük çarpanlar önceden bölünerek atılmışsa, derecesi tam $d$ olan çarpanları toplar.

::: algorithm alg:cgal-patterns (f polinomunun p modülündeki örüntüsü)
1. Girdi: monik bir $f \in \mathbb{Z}[x]$ ve $p \nmid \Delta(f)$ olan bir $p$ asalı
2. $g \gets \bar f$, $h \gets x$ ve $d \gets 1$ alın
3. $2d \leq \deg g$ olduğu sürece:
4. $\quad h \gets h^p \bmod g$ hesaplayın; böylece $h = x^{p^d} \bmod g$ olur
5. $\quad c \gets \gcd(g, h - x)$ hesaplayın ve $d$'nin $\deg c / d$ kopyasını kaydedin
6. $\quad g \gets g/c$, $h \gets h \bmod g$ ve $d \gets d + 1$ alın
7. $\deg g > 0$ ise $\deg g$ değerini kaydedin
:::

Son adım doğrudur, çünkü derecesi en çok $\deg g / 2$ olan hiçbir çarpanı bulunmayan bir $g$ indirgenemezdir. `FactorDegrees` fonksiyonu döngüyü çalıştırır, `Pattern` ise sonucu `1+2` biçiminde yazar.

```go file=examples/A5/galoisgroup/galoisgroup.go region=patterns
g := f.Reduce(p)
x := fpoly.X(p)
h := x // h = x^(p^d) mod g
var out []int
for d := 1; 2*d <= g.Deg(); d++ {
    h = fpoly.PowMod(h, p, g)
    c := fpoly.GCD(g, h.Sub(x)) // the product of the factors of degree d
    for k := 0; k < c.Deg()/d; k++ {
        out = append(out, d)
    }
    if c.Deg() > 0 {
        g, _ = g.DivMod(c)
        h = h.Mod(g)
    }
}
if g.Deg() > 0 {
    out = append(out, g.Deg()) // no factor of degree <= deg g / 2 is left
}
```

::: example ex:cgal-quintic-s5 (Grubu S5 olan bir beşinci dereceden polinom)
$f = x^5 - 4x + 2$ olsun. Polinom 2 için Eisenstein ölçütüyle indirgenemezdir ve $\Delta(f) = -212144 = -2^4 \cdot 13259$'dur, burada 13259 asaldır. 3 modülünde $f$, indirgenemez olan $x^5 - x - 1$ olur, bu yüzden $G$ bir 5-devir içerir. 7 modülünde şu çarpanlanma vardır:
$$ f \equiv (x^2 - 3x - 1)(x^3 + 3x^2 + 3x - 2) , $$
ve iki çarpan da indirgenemezdir. Bu yüzden $G$, bir transpozisyon ile ondan ayrık bir 3-devrin çarpımı olan bir $\sigma$ içerir. O zaman $\sigma^3$ bir $(a\ b)$ transpozisyonudur.

Bir 5-devir ve bir transpozisyon $S_5$ grubunu üretir. 5-devrin bir kuvveti, $a$'yı $b$'ye gönderen bir 5-devirdir. Kökleri, bu devir $(1\ 2\ 3\ 4\ 5)$ ve transpozisyon $(1\ 2)$ olacak biçimde yeniden numaralayın. $(1\ 2)$ elemanını $(1\ 2\ 3\ 4\ 5)$ devrinin kuvvetleriyle eşlemek $(2\ 3)$, $(3\ 4)$ ve $(4\ 5)$ verir ve komşu transpozisyonlar $S_5$ grubunu üretir (@prop:alt-transpositions-generate). Böylece $G = S_5$ olur.
:::

Bu $f$ için $S_5$ grubunun her devir tipini gösteren ilk asallar şunlardır:

| örüntü | $1^5$ | $1^3\,2$ | $1\,2^2$ | $1^2\,3$ | $2\,3$ | $1\,4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ilk $p$ | 769 | 257 | 5 | 13 | 7 | 11 | 3 |

Burada $1^3\,2$ üç doğrusal çarpan ve bir ikinci dereceden çarpan demektir. Birim permütasyon ve transpozisyonlar nadirdir ve geç görünür. @sec:cgal-chebotarev bunların ne kadar nadir olduğunu ölçer.

::: check chk:cgal-reduction
1. $x^3 - 2$ polinomunu 11 ve 13 modülünde çarpanlarına ayırın ve Frobenius permütasyonlarını adlandırın.
2. $x^4 - 10x^2 + 1$ polinomu için $\Delta = 2^{14} \cdot 3^2$ olur ve grubu $V_4$'tür. Bu polinomun $p \geq 5$ olan her $p$ asalı için $p$ modülünde indirgenebilir olduğunu gösterin.
3. $x^4 + 5x + 5$ polinomu için $\Delta = 5^3 \cdot 11^2$ olur ve grubu $C_4$'tür. $p \neq 5, 11$ olan bir $p$ asalı modülünde bu polinomun hangi örüntüleri olabilir ve derece 4'ün hangi örüntüleri hiç görülmez?
:::

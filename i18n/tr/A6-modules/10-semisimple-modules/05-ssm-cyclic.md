---
title: Devirli grupların grup cebirleri
source: content/A6-modules/10-semisimple-modules/05-ssm-cyclic.md
source_hash: "67c98fe8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Grup cebiri ne zaman yarı basittir?

$C_n = \langle g \rangle$, $n$ mertebeli devirli grup ve $k$ bir cisim olsun. Bölüm 1'e göre $k[C_n] \cong k[x]/(x^n - 1)$ ve $g \mapsto x$ olur (@def:lmod-group-algebra). Bir $k[C_n]$-modülü, $g$'nin etkisi olan bir $A$ operatörüyle birlikte bir $V$ vektör uzayıdır ve $A^n = I$ sağlanır (@prop:lmod-group-action). Alt modülleri, $A$-değişmez alt uzaylardır. Bu yüzden operatörlerle ilgili sonuçlar burada da geçerlidir.

::: theorem thm:ssm-cyclic-group (Devirli bir grubun grup cebiri) {lean="none: this library has only one direction of part 1, and not the splitting over the rational numbers"}
$k$ bir cisim ve $n \geq 1$ olsun.

1. $k[C_n]$, ancak ve ancak $\operatorname{char} k$ sayısı $n$'yi bölmüyorsa kendi üzerinde yarı basit bir modüldür.
2. $\operatorname{char} k \nmid n$ ise $k$ üzerinde sonlu boyutlu her $k[C_n]$-modülü yarı basittir.
3. $\mathbb{Q}$ üzerinde $\mathbb{Q}[C_n] \cong \prod_{d \mid n} \mathbb{Q}[x]/(\Phi_d)$ olur. Çarpanlar $\varphi(d)$ boyutlu cisimlerdir ve bunlar basit $\mathbb{Q}[C_n]$-modülleridir. Hiçbir ikisi izomorf değildir.
:::

Burada $\Phi_d$ siklotomik polinomdur. Mertebesi tam olarak $d$ olan bütün karmaşık $\zeta$ birim kökleri üzerinden $x - \zeta$ çarpanlarının çarpımıdır. İspat, bu polinom hakkında gereken bilgileri hatırlatır.

::: proof
1. $f = x^n - 1$ olsun. $k[x]/(f)$ üzerinde $x$ ile çarpma, minimal polinomu $f$ olan bir operatördür, çünkü $(f)$, $k[x]/(f)$ modülünün sıfırlayanıdır (@prop:canf-annihilator-minpoly). Alt modülleri $k[x]$ üzerinde ve $k[C_n]$ üzerinde aynıdır. Bu yüzden @thm:ssm-operator gereğince $k[C_n]$, ancak ve ancak $f$ kare çarpana sahip değilse yarı basittir.

$\operatorname{char} k \nmid n$ ise $k$ içinde $n \neq 0$ olur ve $f' = n x^{n-1}$ bulunur. $x f' - n f = n$ eşitliğinden $\gcd(f, f') = 1$ elde ederiz. $f$'nin bir $q^2$ kare çarpanı olsaydı $q$, $f'$'yi bölerdi (@lem:irrt-squarefree). Dolayısıyla $f$'nin kare çarpanı yoktur. $\operatorname{char} k = p$ sayısı $n = pm$'yi bölüyorsa, $p$ karakteristiğinde $p$. kuvvet toplamsal olduğundan $x^n - 1 = (x^m - 1)^p$ olur. Böylece $x^m - 1$, $f$'nin bir kare çarpanıdır.

2. $V$ böyle bir modül ve $A$, $g$'nin etkisi olsun. $A^n = I$ olduğundan minimal polinom $m_A$, $x^n - 1$'i böler. 1. madde gereğince bunun kare çarpanı yoktur, dolayısıyla $V_A$, @thm:ssm-operator gereğince yarı basittir. $V$'nin $k[C_n]$-alt modülleri, onun $k[x]$-alt modülleridir.

3. $x^n - 1$'in her karmaşık kökünün bir $d$ mertebesi vardır ve $d \mid n$ olur. Kökleri mertebelerine göre gruplamak $x^n - 1 = \prod_{d \mid n} \Phi_d$ verir ve $\deg \Phi_d = \varphi(d)$ olur. $\Phi_d$ polinomlarının katsayıları rasyoneldir ve $\mathbb{Q}$ üzerinde indirgenemezdir (@thm:cycl-irreducible). Birbirinden farklıdırlar, dolayısıyla ikişer ikişer aralarında asaldırlar. Çin kalan teoremi (@thm:rcrt-crt) halkaların izomorfizmasını verir. Her $\mathbb{Q}[x]/(\Phi_d)$ çarpanı bir cisimdir ve basit bir $\mathbb{Q}[x]$-modülüdür. Sıfırlayanı $(\Phi_d)$ olduğundan hiçbir iki çarpan izomorf değildir.
:::

Madde 1'in ispatı daha fazlasını söyler: $x^n - 1$'in indirgenemez $q$ çarpanları için $k[x]/(q)$ modülleri, $k[C_n]$'nin basit toplam terimleridir. @fig:ssm-cyclic bunları, açılıştaki durum olan $n = 6$ için gösterir:
$$ x^6 - 1 = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1) , $$ {#eq:ssm-x6}
dolayısıyla $\omega = e^{2\pi i/3}$ olmak üzere $\mathbb{Q}[C_6] \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(\omega) \times \mathbb{Q}(\omega)$ olur. Son çarpan $\mathbb{Q}[x]/(\Phi_6)$'dır ve $\Phi_6$'nın bir kökü olan $-\omega$ da $\mathbb{Q}(\omega)$'yı üretir. Cisimler eşittir ama modüller izomorf değildir: $g$, üçüncü çarpan üzerinde $g^3 = 1$ ile, dördüncü üzerinde $g^3 = -1$ ile etki eder.

::: figure fig:ssm-cyclic {fig=a6-ssm-cyclic width=0.75}
$x^6 - 1$'in altı kökü birim çember üzerinde, $d$ mertebelerine göre gruplanmış hâlde. $\Phi_1$'in $1$ kökü ve $\Phi_2$'nin $-1$ kökü, her biri $1$ boyutlu bir toplam terimi verir. $\Phi_3$'ün $\omega, \omega^2$ kökleri ve $\Phi_6$'nın $-\omega, -\omega^2$ kökleri, her biri $2$ boyutlu bir toplam terimi verir.
:::

$\mathbb{C}$ üzerinde $x^n - 1$ polinomunun, $\zeta = e^{2\pi i/n}$ olmak üzere $n$ tane farklı $\zeta^j$ kökü vardır. Dolayısıyla $\mathbb{C}[C_n] \cong \mathbb{C}^n$ olur ve basit modüller, $g$'nin $\zeta^j$ olarak etki ettiği doğrulardır. Bu doğrular açıkça yazılabilir. $0 \leq j < n$ için $e_j$ şöyle tanımlansın:
$$ e_j = \frac{1}{n} \sum_{t=0}^{n-1} \zeta^{-jt} g^t . $$ {#eq:ssm-fourier}
$t$ indisini kaydırmak $g e_j = \zeta^j e_j$ verir. Böylece $g^t e_l = \zeta^{lt} e_l$ ve $e_j e_l = \frac{1}{n} \sum_t \zeta^{(l - j)t} e_l = \delta_{jl} e_l$ olur. $\sum_j \zeta^{-jt}$ toplamı $t = 0$ için $n$, diğer durumlarda $0$'dır, dolayısıyla $\sum_j e_j = 1$ olur. Böylece $\mathbb{C}[C_n] = \bigoplus_j \mathbb{C} e_j$ olur ve bir elemanın $e_j$ tabanındaki koordinatları onun ayrık Fourier dönüşümüdür. $n = 2$ için iki idempotent $(1 + g)/2$ ve $(1 - g)/2$'dir. $p \nmid n$ olmak üzere $\mathbb{F}_p$ üzerinde çarpanları A4'te bulmuştuk: $\Phi_d$, $e$ dereceli $\varphi(d)/e$ tane indirgenemez çarpana ayrılır; burada $e$, $p$'nin $d$ modülündeki mertebesidir (@prop:irrt-cyclotomic-mod-q). Örneğin $\mathbb{F}_2$ üzerinde $x^7 - 1 = (x + 1)(x^3 + x + 1)(x^3 + x^2 + 1)$ olur, dolayısıyla $\mathbb{F}_2[C_7] \cong \mathbb{F}_2 \times \mathbb{F}_8 \times \mathbb{F}_8$ bulunur.

::: algorithm alg:ssm-cyclic (Devirli bir grup cebirinin basit toplam terimleri) {lean="none: the proof that the method is correct needs the factors of x^n - 1 by cyclotomic polynomials over the rationals and over finite fields, a long argument that is not in Lean yet"}
Girdi: $n \geq 1$ ve $\mathbb{Q}$ cismi için $p = 0$ ya da $\mathbb{F}_p$ için bir $p$ asalı. Çıktı: $k[C_n]$'nin basit toplam terimlerinin boyutları ya da “yarı basit değil”.

1. $p > 0$ ve $p \mid n$ ise: “yarı basit değil” döndürün
2. $p = 0$ ise: $d \mid n$ için $\varphi(d) = \deg \Phi_d$ listesini döndürün
3. $x^n - 1$'i $\mathbb{F}_p$ üzerinde çarpanlara ayırın ve çarpanların derecelerini döndürün
:::

`examples/A6/semisimple` içindeki `Dims` fonksiyonu algoritmayı izler. $\Phi_d$'yi A4'teki bölmeyle (`irreducible.Cyclotomic`) bulur ve $\mathbb{F}_p$ üzerinde A4'teki aramayla (`irreducible.FactorFp`) çarpanlara ayırır:

```go file=examples/A6/semisimple/semisimple.go region=cyclic
if p > 0 && n%p == 0 {
    return nil, false // x^n - 1 = (x^(n/p) - 1)^p has a square factor
}
if p == 0 {
    for d := 1; d <= n; d++ {
        if n%d == 0 {
            dims = append(dims, irreducible.Cyclotomic(d).Deg()) // phi(d)
        }
    }
    return dims, true
}
f := fpoly.Monomial(p, 1, n).Sub(fpoly.New(p, 1))
for _, g := range irreducible.FactorFp(f) {
    dims = append(dims, g.Deg())
}
return dims, true
```

Testler, $n \leq 30$ için $\mathbb{Q}$ üzerindeki boyutları ve $\mathbb{F}_2$, $\mathbb{F}_3$ ile $\mathbb{F}_5$ üzerindeki dereceleri $p$'nin mertebeleriyle karşılaştırarak kontrol eder.

## Bozulan en küçük durum

::: proposition prop:ssm-f2-c2 ($C_2$'nin $\mathbb{F}_2$ üzerindeki grup cebiri) {lean="none: the list of all submodules needs the group algebra as a concrete type and a case check, a long computation that is not in Lean yet"}
$\mathbb{F}_2[C_2] = \{0, 1, g, 1 + g\}$ halkasının kendi üzerinde bir modül olarak tam olarak üç alt modülü vardır: $0$, $L = \{0, 1 + g\}$ ve halkanın kendisi. Dolayısıyla $L$'nin tümleyeni yoktur ve $\mathbb{F}_2[C_2]$ yarı basit değildir.
:::

::: proof
$1$ ya da $g$ içeren bir alt modül $g \cdot g = 1$ elemanını da içerir, dolayısıyla halkanın kendisidir. Bu yüzden has bir alt modül $\{0, 1 + g\}$ içinde kalır ve $g(1 + g) = g + 1$ olduğundan $L$ bir alt modüldür. $L$'nin bir tümleyeni, $N \cap L = 0$ ve $N \neq 0$ olan bir $N$ alt modülü olurdu ve böyle bir alt modül yoktur.
:::

Teoremin diliyle, $\mathbb{F}_2$ üzerinde $x^2 - 1 = (x + 1)^2$ ve $\mathbb{F}_2[C_2] \cong \mathbb{F}_2[x]/((x + 1)^2)$ olur. $g$'nin $1, g$ tabanındaki etkisi $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisidir ve tek değişmez doğru $1 + g$ ile gerilir (@fig:ssm-not-semisimple). Bu matris, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ Jordan bloğuna benzerdir, çünkü $g$, $(g - 1)^2 = 0$ ve $g \neq 1$ olacak biçimde etki eder.

::: figure fig:ssm-not-semisimple {fig=a6-ssm-not-semisimple width=0.8}
Solda: $\mathbb{F}_2[C_2]$'nin dört elemanı. $g$ ile çarpma $1$ ile $g$'nin yerini değiştirir, $0$ ve $1 + g$'yi sabit bırakır. Sağda: üç alt modül, bir zincir. Ortadaki $L = \{0, 1 + g\}$ basittir ve tümleyeni yoktur.
:::

Her sonlu $G$ grubu için Maschke teoremi, $\operatorname{char} k$ sayısı $|G|$'yi bölmediğinde $k[G]$'nin yarı basit olduğunu söyler [@maschke1899]. @thm:ssm-cyclic-group teoreminin 1. maddesi, bunun devirli grup için hâlidir ve karşıtını da içerir. A8 teoremi her sonlu grup için ispatlar ve @exr:ssm-maschke1899 ana adımı verir.

::: check chk:ssm-cyclic
1. $\mathbb{C}[C_3]$ ve $\mathbb{Q}[C_3]$'ü cisimlerin çarpımı olarak yazın.
2. $\mathbb{F}_3[C_3]$ yarı basit midir? $\mathbb{F}_2[C_3]$ yarı basit midir?
3. $\mathbb{Q}[C_8]$'in basit toplam terimlerinin boyutlarını bulun.
:::

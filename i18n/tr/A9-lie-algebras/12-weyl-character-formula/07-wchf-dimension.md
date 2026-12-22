---
title: "Weyl boyut formülü"
source: content/A9-lie-algebras/12-weyl-character-formula/07-wchf-dimension.md
source_hash: "82e1191a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L(\lambda)$'nın boyutu, karakterinin katsayılarının toplamıdır. Bu nedenle karakter formülünde bütün $\mu$'ler için $e^\mu = 1$ koymak isteriz. Ama o zaman iki alterne toplam da $0$ olur, çünkü $W$'de işareti $+$ olan elemanların sayısı işareti $-$ olanlarınki kadardır. Bu noktaya $\rho$ yönü boyunca yaklaşırız.

::: theorem thm:wchf-dimension (Weyl boyut formülü) {lean="none: needs the Weyl character formula, which Mathlib does not have"}
$\lambda \in \Lambda^+$ olsun. O zaman
$$ \dim L(\lambda) = \prod_{\alpha \in \Phi^+} \frac{(\lambda + \rho, \alpha)}{(\rho, \alpha)} = \prod_{\alpha \in \Phi^+} \frac{\langle\lambda + \rho, \alpha\rangle}{\langle\rho, \alpha\rangle} . $$ {#eq:wchf-dimension}
:::

::: proof
Bu, **Weyl boyut formülü**dür (Weyl dimension formula). Plan, $e^\mu$'nün yerine $e^{t(\mu, \rho)}$ sayısını koymaktır. Bu özel seçim için iki alterne toplam da, payda özdeşliği gereğince, çarpımdır. Sonra $t \to 0$ alırız.

*İki homomorfizma.* $\nu \in E$ ve $t \in \mathbb{R}$ için $\psi_{\nu,t} : \mathbb{Z}[\tfrac12\Lambda] \to \mathbb{R}$, $\psi_{\nu,t}(e^\mu) = e^{t(\mu, \nu)}$ olan halka homomorfizması olsun; burada sağ taraf artık üstel fonksiyonun bir değeridir. $e^{t(\mu + \mu', \nu)} = e^{t(\mu, \nu)}e^{t(\mu', \nu)}$ olduğundan bu homomorfizma vardır. $\nu \in \Lambda$ olsun. Form $W$ altında değişmezdir ve $\varepsilon(w) = \varepsilon(w^{-1})$'dir. Demek ki
$$ \psi_{\rho,t}(A_\nu) = \sum_{w \in W} \varepsilon(w)e^{t(w\nu, \rho)} = \sum_{w \in W} \varepsilon(w^{-1})e^{t(w^{-1}\rho, \nu)} = \psi_{\nu,t}(A_\rho) . $$
$\psi_{\nu,t}$'yi payda özdeşliğine uygulayın:
$$ \psi_{\rho,t}(A_\nu) = \prod_{\alpha \in \Phi^+} \bigl(e^{t(\nu, \alpha)/2} - e^{-t(\nu, \alpha)/2}\bigr) . $$ {#eq:wchf-specialized}

*Oran.* $\psi_{\rho,t}$'yi $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$'ya uygulayın ve @eq:wchf-specialized eşitliğini $\nu = \rho$ ve $\nu = \lambda + \rho$ için kullanın. $\alpha \in \Phi^+$ için $(\rho, \alpha) > 0$'dır. Demek ki $t \neq 0$ için $\psi_{\rho,t}(A_\rho)$'nun hiçbir çarpanı $0$ değildir ve bölebiliriz:
$$ \sum_{\mu} m_\lambda(\mu)\, e^{t(\mu, \rho)} = \prod_{\alpha \in \Phi^+} \frac{e^{t(\lambda + \rho, \alpha)/2} - e^{-t(\lambda + \rho, \alpha)/2}}{e^{t(\rho, \alpha)/2} - e^{-t(\rho, \alpha)/2}} . $$ {#eq:wchf-principal}

*Limit.* Sol taraf, $t$'nin sürekli fonksiyonlarının sonlu bir toplamıdır. $t \to 0$ için $\sum_\mu m_\lambda(\mu) = \dim L(\lambda)$'ya yakınsar. Gerçek $a$ için $(e^{ta/2} - e^{-ta/2})/t$ oranı $a$'ya yakınsar. Demek ki sağdaki her çarpan $(\lambda + \rho, \alpha)/(\rho, \alpha)$'ya yakınsar. Pay ve paydayı $2/(\alpha, \alpha)$ ile çarptığımızda çarpımın ikinci biçimi çıkar.
:::

Yön, ispat için önemlidir. Bir $\alpha$ kökü için $(\nu, \alpha) = 0$ olan bir $\nu$ yönü, paydayı bütün $t$'ler için $0$ yapardı. $\rho$ vektörü temel odadadır ve iki tarafta da bir çarpım verir.

## Rank iki

$\alpha = \sum_j a_j\alpha_j$ bir pozitif kök ve $\lambda = \sum p_j\omega_j$ olsun. $d_j = \tfrac12(\alpha_j, \alpha_j)$ koyun. O zaman $(\omega_j, \alpha_j) = d_j$ ve $i \neq j$ için $(\omega_i, \alpha_j) = 0$'dır, dolayısıyla
$$ (\lambda + \rho, \alpha) = \sum_{j=1}^{\ell} (p_j + 1)a_jd_j . $$ {#eq:wchf-pairing}

::: example ex:wchf-dimension-rank-two (Üç formül)
$\lambda = (a, b)$ için $A = a + 1$ ve $B = b + 1$ yazın.

- $A_2$: bütün $d_j$'ler eşittir ve kökler $A$, $B$ ve $A + B$'yi verir. $\lambda = 0$'da bunlar $1$, $1$, $2$'dir. Demek ki $\dim L(a, b) = \tfrac12AB(A + B)$'dir; bu, @eq:wchf-sl3-dimension formülünü ispatlar.
- $B_2$: $d_1 = 2$ ve $d_2 = 1$'dir. $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$ kökleri $2A$, $B$, $2A + B$ ve $2A + 2B$'yi verir. Demek ki
$$ \dim L(a, b) = \tfrac16AB(A + B)(2A + B) . $$
- $G_2$: $d_1 = 1$ ve $d_2 = 3$'tür. $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ ve $3\alpha_1 + 2\alpha_2$ kökleri şunu verir:
$$ \dim L(a, b) = \tfrac1{120}AB(A + B)(A + 2B)(A + 3B)(2A + 3B) . $$ {#eq:wchf-g2-dimension}

$B_2$ için bu, $\dim L(1, 0) = 5$, $\dim L(0, 1) = 4$ ve $\dim L(0, 2) = 10$ verir. Bunlar $\mathfrak{so}_5$'in vektör modülü, spin modülü ve adjoint modülüdür. Formül ayrıca $\dim L(1, 1) = 16$ ve $\dim L(2, 0) = 14$ verir. $G_2$ için $(1, 0)$, $(0, 1)$, $(2, 0)$ ve $(1, 1)$'de $7$, $14$, $27$ ve $64$ elde ederiz. @fig:wchf-g2-27, boyutu $27$ olan modülün ağırlıklarını gösterir.
:::

::: figure fig:wchf-g2-27 {fig=a9-wchf-g2-27 width=0.8}
$G_2$'nin $L(2, 0)$ modülünün $19$ ağırlığı, katlılıklarıyla. Kısa köklerin iki katlarının ve uzun köklerin katlılığı $1$, kısa köklerin katlılığı $2$, $0$'ın katlılığı $3$'tür. Boyut $6 + 6 + 6 \cdot 2 + 3 = 27$'dir.
:::

$\mathfrak{sl}_n$ için, $l_1 > \dots > l_n$ olmak üzere $\lambda + \rho = \sum l_i\varepsilon_i$ olsun. O zaman $\langle\lambda + \rho, \varepsilon_i - \varepsilon_j\rangle = l_i - l_j$ ve $\langle\rho, \varepsilon_i - \varepsilon_j\rangle = j - i$'dir. Demek ki
$$ \dim L(\lambda) = \prod_{1 \leq i < j \leq n} \frac{l_i - l_j}{j - i} . $$ {#eq:wchf-sl-n-dimension}

## İstisnai cebirler

::: algorithm alg:wchf-dimension (Weyl boyut formülü)
Girdi: $\langle\alpha_i, \alpha_j\rangle$ tam sayıları ve bir $\lambda = \sum p_j\omega_j$ baskın ağırlığı. Çıktı: $\dim L(\lambda)$.

1. $\alpha = \sum a_j\alpha_j$ pozitif köklerini ve, ortak bir çarpan farkıyla, $d_j$ sayılarını bulun.
2. Her $\alpha$ için $\sum (p_j + 1)a_jd_j$ ve $\sum a_jd_j$'yi hesaplayın ve oranlarını çarpın.
:::

```go file=examples/A9/characters/characters.go region=dimension
d := big.NewRat(1, 1)
for _, alpha := range s.positive {
    numerator, denominator := 0, 0
    for j, a := range alpha {
        numerator += (lambda[j] + 1) * a * s.lengths[j] // (lambda + rho, alpha)
        denominator += a * s.lengths[j]                 // (rho, alpha)
    }
    d.Mul(d, big.NewRat(int64(numerator), int64(denominator)))
}
return d
```

Çarpım bir tam sayıdır, ama kısmi çarpımların tam sayı olması gerekmez. Bu nedenle program kesirler kullanır. Beş istisnai cebir için $L(\omega_i)$ modüllerinin @fig:wchf-dimensions içindeki boyutlarını, Bölüm 9'un numaralamasıyla, verir.

::: figure fig:wchf-dimensions {fig=a9-wchf-dimensions width=0.98}
İstisnai basit Lie cebirlerinin $L(\omega_i)$ modüllerinin boyutları. Her sayı Dynkin diyagramının $i$ köşesinde durur ve küçük sayı $i$'dir. İşaretli köşeler, boyutları $14$, $52$, $78$, $133$ ve $248$ olan adjoint modüllere aittir.
:::

Aşikâr olmayan en küçük modüllerin boyutları $G_2$, $F_4$, $E_6$, $E_7$ ve $E_8$ için $7$, $26$, $27$, $56$ ve $248$'dir. İlk dördü, $G_2$'nin $\omega_1$'ine, $F_4$'ün $\omega_4$'üne, $E_6$'nın $\omega_1$'ine ve $\omega_6$'sına ve $E_7$'nin $\omega_7$'sine aittir. $E_8$ için en küçüğü, en yüksek ağırlığı $\omega_8$ olan adjoint modüldür. Sıradaki temel modül, boyutu $3875$ olan $L(\omega_1)$'dir. Bunlar temel ağırlıklardaki değerlerdir ve yeterlidirler: $\lambda' \in \Lambda^+$ olmak üzere $\lambda = \lambda' + \omega_i$ ise @eq:wchf-dimension formülünün $\lambda$ için her çarpanı, en az $\omega_i$ için olan çarpan kadardır.

::: check chk:wchf-dimension
1. $G_2$ için $L(3, 0)$'ın boyutunu bulun.
2. $\mathfrak{sl}_2$ için teoremin formülünü ve @eq:wchf-principal eşitliğini yazın.
3. $\dim L(k\rho)$, $k \geq 0$ tam sayısına nasıl bağlıdır?
:::

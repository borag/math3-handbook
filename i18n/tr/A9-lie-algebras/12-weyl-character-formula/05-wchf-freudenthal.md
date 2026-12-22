---
title: "Freudenthal formülü"
source: content/A9-lie-algebras/12-weyl-character-formula/05-wchf-freudenthal.md
source_hash: "33b7a65c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Casimir elemanı $L(\lambda)$ üzerinde bir sayı olarak etki eder. Onun bir ağırlık uzayı üzerindeki izini iki yolla hesaplarız. Bu, her katlılığı daha yüksek ağırlıkların katlılıklarından bulan bir kural verir.

## Casimir elemanının değeri

$c$, $\mathfrak{g}$'nin $\kappa$ Killing formunun Casimir elemanı olsun. Köklere uyan tabanı seçeriz. @prop:rtsp-orthogonality gereğince $\kappa$, $L_\alpha$'yı $L_{-\alpha}$ ile eşler ve $H$ bütün kök uzaylarına ortogonaldir. $\alpha \in \Phi^+$ için, $\kappa(x_\alpha, y_\alpha) = 1$ olacak biçimde $x_\alpha \in L_\alpha$ ve $y_\alpha \in L_{-\alpha}$ seçin. O zaman @lem:rtsp-root-facts gereğince $[x_\alpha, y_\alpha] = t_\alpha$'dır; burada $t_\alpha \in H$, her $\mu \in H^*$ için $\mu(t_\alpha) = (\mu, \alpha)$'yı sağlar. $H$'nin $h_1, \dots, h_\ell$ ve $h'_1, \dots, h'_\ell$ dual tabanlarını seçin. O zaman
$$ c = \sum_{i=1}^{\ell} h_ih'_i + \sum_{\alpha \in \Phi^+} (x_\alpha y_\alpha + y_\alpha x_\alpha) . $$ {#eq:wchf-casimir}

Birinci toplam, ağırlığı $\mu$ olan bir vektör üzerinde $\sum_i \mu(h_i)\mu(h'_i)$ olarak etki eder. Bu sayı $(\mu, \mu)$'dür. Çünkü $\mu(h) = \kappa(t_\mu, h)$ ve $t_\mu = \sum_i \kappa(t_\mu, h'_i)h_i$'dir, dolayısıyla $\kappa(t_\mu, t_\mu) = \sum_i \kappa(t_\mu, h'_i)\kappa(h_i, t_\mu)$'dür.

::: proposition prop:wchf-casimir-value (Bir en yüksek ağırlık modülü üzerindeki değer) {lean="none: Mathlib has no Casimir element of a semisimple Lie algebra"}
$\lambda \in H^*$ olsun. Killing formunun $c$ Casimir elemanı, en yüksek ağırlığı $\lambda$ olan her en yüksek ağırlık modülü üzerinde şu sayı olarak etki eder:
$$ \chi_\lambda(c) = (\lambda, \lambda + 2\rho) = (\lambda + \rho, \lambda + \rho) - (\rho, \rho) . $$
:::

::: proof
@prop:wchf-center-scalar gereğince bir $v$ en yüksek ağırlık vektörüne bakmak yeter. $x_\alpha v = 0$'dır, dolayısıyla
$$ (x_\alpha y_\alpha + y_\alpha x_\alpha)v = [x_\alpha, y_\alpha]v = \lambda(t_\alpha)v = (\lambda, \alpha)v . $$
$\alpha \in \Phi^+$ üzerinden toplam $(\lambda, 2\rho)v$'dir. $H$'den gelen parçayla birlikte $(\lambda, \lambda) + (\lambda, 2\rho)$ elde ederiz. Sayının ikinci biçimi çift doğrusallıktan çıkar.
:::

Killing formunun başka bir $t\kappa$ katı için hem Casimir elemanı hem de $H^*$ üzerindeki form $t^{-1}$ ile çarpılır. Demek ki ikisi aynı forma ait olduğunda formül doğru kalır.

::: example ex:wchf-casimir-two-forms (İki form)
$\mathfrak{sl}_2$ için $\operatorname{tr}(xy)$ formu $(\alpha, \alpha) = 2$ verir. $\lambda = \lambda(h)\rho$ ve $\rho = \tfrac12\alpha$ ile değer, @eq:wchf-sl2-scalar eşitliğindeki gibi, $\tfrac12\lambda(h)(\lambda(h) + 2)$'dir. Killing formu bunun dörtte birini verir.

$\mathfrak{sl}_3$ için $\operatorname{tr}(xy)$ formu bütün kökler için $(\alpha, \alpha) = 2$ verir. O zaman $(a\omega_1 + b\omega_2, a\omega_1 + b\omega_2) = \tfrac23(a^2 + ab + b^2)$'dir ve $L(a, b)$ üzerindeki değer şudur:
$$ \tfrac23(a^2 + ab + b^2) + 2(a + b) . $$ {#eq:wchf-casimir-sl3}
Bu; $L(1, 0)$, $L(1, 1)$ ve $L(2, 0)$ üzerinde $\tfrac83$, $6$ ve $\tfrac{20}{3}$'tür. Bunlar @ex:ssla-casimir-sl3 ve @ex:ssla-casimir-tensor örneklerindeki sayılardır. Killing formunun Casimir elemanının değerleri bunların altıda biridir.
:::

## Norm küçülür

::: lemma lem:wchf-norm (En yüksek ağırlık $-\rho$ noktasına en uzak olandır) {lean="none: needs the theorem of the highest weight and the Weyl group action on weights; Mathlib has neither"}
$\lambda \in \Lambda^+$ ve $\mu \neq \lambda$, $L(\lambda)$'nın bir ağırlığı olsun. O zaman $\lvert\mu + \rho\rvert < \lvert\lambda + \rho\rvert$'dur.
:::

::: proof
$\mu'$, $\mu$'nün yörüngesindeki baskın ağırlık olsun. $L(\lambda)$'nın bir ağırlığıdır, dolayısıyla @eq:hwm-norm eşitsizliği $(\mu, \mu) = (\mu', \mu') \leq (\lambda, \lambda)$ verir. Ayrıca, en az biri $0$'dan farklı olan $k_i \geq 0$ tam sayılarıyla $\lambda - \mu = \sum k_i\alpha_i$'dir. @prop:wchf-rho gereğince $(\rho, \alpha_i) = \tfrac12(\alpha_i, \alpha_i) > 0$'dır. Demek ki $(\lambda, \rho) - (\mu, \rho) > 0$'dır. Şimdi $\lvert\mu + \rho\rvert^2 = (\mu, \mu) + 2(\mu, \rho) + (\rho, \rho)$'dur ve iddia çıkar.
:::

## Formül

::: theorem thm:wchf-freudenthal (Freudenthal formülü) {lean="none: needs the Casimir element and the theorem of the highest weight, which Mathlib does not have"}
$\lambda \in \Lambda^+$ ve $\mu \in \Lambda$ olsun; $m(\mu) = \dim L(\lambda)_\mu$ yazın. O zaman
$$ \bigl(\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2\bigr)\, m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-freudenthal}
:::

Bu, **Freudenthal formülü**dür (Freudenthal's formula). Toplam sonludur, çünkü $L(\lambda)$'nın sonlu sayıda ağırlığı vardır. $\mu$ bir ağırlık ve $\mu \neq \lambda$ ise @lem:wchf-norm gereğince soldaki çarpan pozitiftir. Demek ki formül $m(\mu)$'yü, hepsi $\mu$'den yüksek olan $\mu + k\alpha$ ağırlıklarının katlılıklarından belirler. Form pozitif bir sayıyla çarpıldığında formül değişmez.

::: proof
Plan, $V = L(\lambda)$ olmak üzere $c$'nin $V_\mu$ üzerindeki izini hesaplamaktır. Her pozitif kök için $x_\alpha y_\alpha$'nın $V_\mu$ üzerindeki izi, $\mu, \mu + \alpha, \mu + 2\alpha, \dots$ doğrusu boyunca bir toplamdır.

*Tek bir kök.* $\alpha \in \Phi^+$ olsun. $y_\alpha$ operatörü $V_\nu$'yü $V_{\nu - \alpha}$'ya götürür, $x_\alpha$ ise geri götürür. $g_\alpha(\nu)$, $x_\alpha y_\alpha$'nın $V_\nu$ üzerindeki izi olsun; $V_\nu = 0$ ise $g_\alpha(\nu) = 0$ koyun. Sonlu boyutlu uzaylar arasındaki $A : X \to Y$ ve $B : Y \to X$ doğrusal dönüşümleri için $\operatorname{tr}(BA) = \operatorname{tr}(AB)$'dir. $X = V_\nu$, $Y = V_{\nu + \alpha}$, $A = x_\alpha$ ve $B = y_\alpha$ ile, $y_\alpha x_\alpha$'nın $V_\nu$ üzerindeki izinin $g_\alpha(\nu + \alpha)$ olduğunu görürüz. $x_\alpha y_\alpha - y_\alpha x_\alpha = t_\alpha$ farkı $V_\nu$ üzerinde $(\nu, \alpha)$ sayısı olarak etki eder. Demek ki
$$ g_\alpha(\nu) - g_\alpha(\nu + \alpha) = (\nu, \alpha)\, m(\nu) . $$ {#eq:wchf-trace-step}
Bu eşitlikleri $\nu = \mu, \mu + \alpha, \mu + 2\alpha, \dots$ için toplayın. Bir noktadan sonra bütün terimler $0$'dır, dolayısıyla
$$ g_\alpha(\mu) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-trace-sum}

*Bütün kökler.* @prop:wchf-casimir-value gereğince $c$'nin $V_\mu$ üzerindeki izi $(\lambda, \lambda + 2\rho)\,m(\mu)$'dür. @eq:wchf-casimir gereğince bu iz aynı zamanda şudur:
$$ (\mu, \mu)\, m(\mu) + \sum_{\alpha \in \Phi^+} \bigl(g_\alpha(\mu) + g_\alpha(\mu + \alpha)\bigr) . $$
@eq:wchf-trace-step ve @eq:wchf-trace-sum gereğince parantezin içi $(\mu, \alpha)m(\mu) + 2\sum_{k \geq 1} (\mu + k\alpha, \alpha)m(\mu + k\alpha)$'dır. $(\mu, \alpha)$ sayılarının toplamı $(\mu, 2\rho)$'dur. Demek ki
$$ \bigl((\lambda, \lambda + 2\rho) - (\mu, \mu + 2\rho)\bigr)m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
Soldaki çarpan $\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2$'dir.
:::

İspat, $\mu$'nün bir ağırlık olduğunu ya da $\mu \neq 0$ olduğunu varsaymaz. $\mu = 0$ için sağdaki toplam $2\sum_\alpha\sum_{k \geq 1} k(\alpha, \alpha)m(k\alpha)$'dır.

::: example ex:wchf-freudenthal-22 ($\mathfrak{sl}_3$'ün $L(2, 2)$ modülü)
$(\alpha, \alpha) = 2$ alırız. O zaman $\lvert(a, b)\rvert^2 = \tfrac23(a^2 + ab + b^2)$'dir ve $(\nu, \alpha_1)$, $(\nu, \alpha_2)$, $\nu$'nün koordinatlarıdır. $\theta = \alpha_1 + \alpha_2 = (1, 1)$ koyun. Burada $\lambda + \rho = (3, 3)$'ün normu $18$ ve $m(2, 2) = 1$'dir. $W$ katlılıkları koruduğundan baskın ağırlıkları ele almak yeter.

- $\mu = (3, 0) = \lambda - \alpha_2$. Çarpan $18 - 14 = 4$'tür. Üç doğru üzerindeki biricik daha yüksek ağırlık, $((2, 2), \alpha_2) = 2$ olan $\mu + \alpha_2 = (2, 2)$'dir. Demek ki $4m = 2 \cdot 2$ ve $m(3, 0) = 1$'dir. Simetriden $m(0, 3) = 1$'dir.
- $\mu = (1, 1)$. Çarpan $18 - 8 = 10$'dur. Daha yüksek ağırlıklar $\mu + \alpha_1 = (3, 0)$, $\mu + \alpha_2 = (0, 3)$ ve $\mu + \theta = (2, 2)$'dir. Demek ki $10m = 2(3 + 3 + 4) = 20$ ve $m(1, 1) = 2$'dir.
- $\mu = 0$. Çarpan $18 - 2 = 16$'dır. Üç pozitif kökün her biri için $\alpha$, $(1, 1)$'in yörüngesinde, $2\alpha$ ise $(2, 2)$'nin yörüngesindedir. Demek ki $16m = 2 \cdot 3 \cdot (2 \cdot 2 + 4 \cdot 1) = 48$ ve $m(0) = 3$'tür.

@fig:wchf-freudenthal-steps adımları gösterir. Aynı yöntem @fig:wchf-64 içindeki sayıları verir.
:::

::: figure fig:wchf-freudenthal-steps {fig=a9-wchf-freudenthal-steps width=0.98}
$L(2, 2)$'nin katlılıkları, hesabın sırasıyla. Birinci panelde $(2, 2)$'nin yörüngesi vardır. İkincisi $(3, 0)$'ın ve $(0, 3)$'ün yörüngelerini, üçüncüsü $(1, 1)$'in yörüngesini, sonuncusu $0$'ı ekler. Yeni ağırlıklar kalın bir çember içine alınmıştır. Doğrular, yeni bir baskın ağırlık için toplama giren ağırlıkları gösterir.
:::

::: figure fig:wchf-64 {fig=a9-wchf-64 width=0.72}
$\mathfrak{sl}_3$'ün $L(3, 3)$ modülünün $37$ ağırlığı, $1, 2, 3, 4$ katlılıklarıyla. Dört kabukta $18$, $12$, $6$ ve $1$ ağırlık vardır. Demek ki boyut $18 \cdot 1 + 12 \cdot 2 + 6 \cdot 3 + 1 \cdot 4 = 64$'tür.
:::

## Algoritma

::: algorithm alg:wchf-freudenthal (Yukarıdan aşağıya katlılıklar)
Girdi: $\langle\alpha_i, \alpha_j\rangle$ tam sayıları ve bir $\lambda$ baskın ağırlığı. Çıktı: bütün baskın $\mu \leq \lambda$'lar için $m(\mu)$.

1. $\mu \leq \lambda$ baskın ağırlıklarını @alg:hwm-dominant ile, $\lambda - \mu$'nün katsayılarının toplamı azalmayacak biçimde listeleyin. $m(\lambda) = 1$ koyun.
2. Listenin her $\mu \neq \lambda$ elemanı için, sırayla, ve her $\alpha \in \Phi^+$ için, $\nu$ bir ağırlık olduğu sürece $\nu = \mu + \alpha, \mu + 2\alpha, \dots$'yı dolaşın. $m(\nu)$'yü, $\nu$'nün yörüngesindeki $\nu'$ baskın ağırlığı için $m(\nu')$ olarak bulun. Bir toplama $2(\nu, \alpha)m(\nu)$'yü ekleyin.
3. $m(\mu)$'yü elde etmek için toplamı $(\lambda + \mu + 2\rho, \lambda - \mu)$'ye bölün.
:::

Bölen, @eq:wchf-freudenthal eşitliğindeki çarpandır. Bir ağırlık olmayan ilk $\nu$'de durabiliriz. Çünkü $V_{\mu + k\alpha}$ uzaylarının toplamı, $\mathfrak{sl}_2$'nin $\alpha$'ya ait kopyasının bir modülüdür ve ağırlıkları $\langle\mu, \alpha\rangle + 2k$'dir. @prop:sltw-symmetric gereğince katlılıklar ortaya kadar yükselir, sonra düşer, dolayısıyla ağırlıklarda boşluk yoktur. $\nu'$ baskın ağırlığı listede $\mu$'den önce gelir: @prop:hwm-weight-set gereğince yörüngesindeki bütün ağırlıklar $\leq \nu'$'dür, dolayısıyla $\mu < \nu \leq \nu'$'dür.

```go file=examples/A9/characters/characters.go region=freudenthal
m := map[string]int{fmt.Sprint(lambda): 1}
for _, x := range dominant[1:] { // from the top down
    sum := 0
    for k, alpha := range s.positive {
        nu := plus(x.mu, s.asWeight[k])
        for m[fmt.Sprint(top(c, nu))] > 0 { // nu is a weight
            sum += 2 * s.form(nu, alpha) * m[fmt.Sprint(top(c, nu))]
            nu = plus(nu, s.asWeight[k])
        }
    }
    factor := 0 // (lambda + mu + 2 rho, lambda - mu)
    for j, g := range x.gamma {
        factor += (lambda[j] + x.mu[j] + 2) * g * s.lengths[j]
    }
    m[fmt.Sprint(x.mu)] = sum / factor
}
return m
```

$E_8$ için $L(\omega_1)$'in baskın ağırlıkları $\omega_1$, $\omega_8$ ve $0$'dır. Yörüngelerin $2160$, $240$ ve $1$ elemanı vardır ve program $1$, $7$ ve $35$ katlılıklarını bulur. Demek ki $\dim L(\omega_1) = 2160 + 7 \cdot 240 + 35 = 3875$'tir.

::: check chk:wchf-freudenthal
1. Killing formunun Casimir değeri, basit bir cebirin adjoint modülü üzerinde $1$'dir. Buradan $\theta$ en yüksek kökü için hangi eşitlik çıkar?
2. $V(m)$'nin bütün ağırlıklarının katlılığının $1$ olduğunu göstermek için $\mathfrak{sl}_2$'de @eq:wchf-freudenthal formülünü kullanın.
3. @alg:wchf-freudenthal algoritmasının 2. adımında, $\mathfrak{sl}_3$, $\lambda = (1, 1)$ ve $\mu = 0$ için hangi $\nu$'ler ortaya çıkar?
:::

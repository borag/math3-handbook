---
title: Kronecker kurulumu
source: content/A5-galois-theory/02-splitting-fields/02-splf-kronecker.md
source_hash: "10edc073"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde bir polinomun kökleri zaten $\mathbb{C}$ içinde yaşar ve yalnızca bir alt cisim seçmemiz gerekir. $\mathbb{F}_2$ üzerinde ya da soyut bir $K$ cismi üzerinde bakılacak bir $\mathbb{C}$ yoktur. Kronecker kurulumu, elde hiç kök yokken bir kök üretir. A4 bunu ispatladı (@cor:rquo-root-exists). $f \in K[x]$, derecesi en az 1 olan bir polinom olsun ve $p$, $f$'nin indirgenemez bir çarpanı olsun. O zaman $K[x]/(p)$, $K$'yi içeren bir cisimdir ve $x$'in sınıfı bu cisimde $f$'nin bir köküdür. Bu cismin $K$ üzerindeki derecesi $\deg p \le \deg f$ olur.

Bütün köklere ulaşmak için kurulumu yineleyin. Bir $\alpha_1$ kökü ekleyin. $K(\alpha_1)$ üzerinde çarpan teoremi $x - \alpha_1$ çarpanını ayırır ve geriye kalan çarpanın derecesi bir azdır. Bu çarpanın bir kökünü ekleyin ve böyle sürdürün. @fig:splf-kronecker cisimler zincirini gösteriyor.

::: figure fig:splf-kronecker {fig=a5-splf-kronecker width=0.95}
$n$ dereceli bir $f$ polinomu için Kronecker kurulumu. Her adım, $f$'den geriye kalanın bir kökünü ekler. $K_{i-1}$'den $K_i = K_{i-1}(\alpha_i)$'ye geçen adımda geriye kalan polinomun derecesi $n - i + 1$'dir, bu yüzden adımın derecesi en çok $n - i + 1$'dir. Derecelerin çarpımı en çok $n!$ olur.
:::

::: theorem thm:splf-existence (Bütün köklerin bulunduğu bir cismin varlığı)
$f \in K[x]$, derecesi $n \geq 1$ olan bir polinom olsun. $f = c(x - \alpha_1) \cdots (x - \alpha_n)$ olacak biçimde $f$'nin $L$ üzerinde parçalandığı ve $L = K(\alpha_1, \dots, \alpha_n)$ olan bir $L/K$ genişlemesi vardır. Böyle her $L$ için $[L : K] \le n!$ olur.
:::

::: proof
$n$ üzerinden tümevarım uygulayalım. $n = 1$ için $f = c(x - \alpha_1)$ ve $\alpha_1 \in K$ olur, $L = K$ alınabilir. $n \geq 2$ olsun. A4, @cor:rquo-root-exists gereğince, $f$'nin bir $\alpha_1$ kökünün bulunduğu bir $K_1 = K(\alpha_1)$ genişlemesi vardır ve $[K_1 : K] \le n$ olur. Çarpan teoremine göre $f = (x - \alpha_1)g$ olur ve $g \in K_1[x]$ polinomunun derecesi $n - 1$'dir. $K_1$ üzerinde $g$'ye uygulanan tümevarım varsayımıyla, $g$'nin $c(x - \alpha_2) \cdots (x - \alpha_n)$ olarak parçalandığı bir $L = K_1(\alpha_2, \dots, \alpha_n)$ genişlemesi vardır. O zaman $f$, $L$ üzerinde parçalanır ve $L = K(\alpha_1, \dots, \alpha_n)$ olur.

Sınır için, $L = K(\alpha_1, \dots, \alpha_n)$ böyle herhangi bir cisim olsun ve $K_i = K(\alpha_1, \dots, \alpha_i)$ olsun. $K_{i-1}$ üzerinde $f_i = f/(c(x - \alpha_1) \cdots (x - \alpha_{i-1}))$ polinomunun derecesi $n - i + 1$'dir ve $\alpha_i$ onun köküdür. Böylece $[K_i : K_{i-1}] = \deg m_{\alpha_i, K_{i-1}} \le n - i + 1$ olur. Kule yasası (A2, @thm:fld-tower) şunu verir:
$$ [L : K] = \prod_{i=1}^{n} [K_i : K_{i-1}] \le n(n-1)\cdots 1 = n! . $$
:::

::: lean thm:splf-existence
:::

İspat, köklerin zaten bulunduğu bir cisme ihtiyaç duymaz. Her $K_i$, $K_{i-1}$ üzerindeki bir polinom halkasının bölüm halkasıdır, bu yüzden kurulum $\mathbb{Q}$ üzerinde, $\mathbb{F}_p$ üzerinde ve $\mathbb{F}_p(t)$ üzerinde aynı biçimde işler.

::: example ex:splf-kronecker-cbrt2 (x³ − 2 için Kronecker kurulumu)
$\mathbb{Q}$ üzerinde $x^3 - 2$ indirgenemezdir, bu yüzden ilk adım, derecesi 3 olan $K_1 = \mathbb{Q}[x]/(x^3 - 2)$ cismidir. $x$'in bu cisimdeki sınıfına $t$ deyin. $K_1$ üzerinde şu eşitlik vardır:
$$ x^3 - 2 = (x - t)(x^2 + tx + t^2) . $$
$K_1$ cismi, $t \mapsto \sqrt[3]{2}$ dönüşümüyle $\mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{R}$ cismine izomorftur ve @sec:splf-roots ikinci dereceden polinomun orada kökü olmadığını gösterdi. Yani bu ikinci dereceden polinom $K_1$ üzerinde indirgenemezdir ve $K_2 = K_1[x]/(x^2 + tx + t^2)$ cisminin $K_1$ üzerindeki derecesi 2'dir. $K_2$ içinde ikinci dereceden polinom parçalanır, bu yüzden $K_3 = K_2$ olur. Derecelerin çarpımı $3 \cdot 2 \cdot 1 = 6 = 3!$ olur ve teoremdeki sınıra ulaşılır.
:::

::: example ex:splf-kronecker-f2 ($\mathbb{F}_2$ üzerinde Kronecker kurulumu)
$\mathbb{F}_2$ üzerinde $x^2 + x + 1$ indirgenemezdir. İlk adım, $x$'in sınıfı $\alpha$ olan $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$ cismini verir. O zaman $x^2 + x + 1 = (x - \alpha)(x - \alpha - 1)$ olur, bu yüzden ikinci adımın derecesi 1'dir ve $[L : \mathbb{F}_2] = 2 = 2!$ bulunur. $\mathbb{F}_2$ üzerinde $x^3 + x + 1$ için ilk adımın derecesi 3, ikinci adımın derecesi 1'dir: $\beta$ bir kökse $\beta^2$ ve $\beta^4 = \beta^2 + \beta$ de köktür. Yani derece, $3! = 6$ sınırının çok altında kalır. Bölüm 5 nedenini açıklar: sonlu bir cisim üzerinde bir kök her zaman diğerlerinin hepsini verir.
:::

::: pitfall pit:splf-factor-first (İndirgenemez bir çarpanın kökünü ekleyin)
$K[x]/(f)$ halkası yalnızca $f$ indirgenemez olduğunda bir cisimdir. $f = (x^2 - 2)(x^2 - 3)$ için $\mathbb{Q}[x]/(f)$ halkasında sıfır bölenler vardır: $x^2 - 2$ ve $x^2 - 3$ sınıfları sıfırdan farklıdır ve çarpımları sıfırdır. Kronecker kurulumu önce $f$'nin indirgenemez bir $p$ çarpanını seçer, sonra $K[x]/(p)$ cismini kurar.
:::

::: check chk:splf-kronecker
1. $(a + b)^2 = a^2 + b^2$ özelliğini kullanarak, $\beta$ bir kök olduğunda $\beta^2$'nin de $\mathbb{F}_2$ üzerinde $x^3 + x + 1$'in kökü olduğunu kontrol edin.
2. $\mathbb{Q}$ üzerinde $f = (x^2 - 2)(x^3 - 2)$ için Kronecker kurulumunun ilk adımının $[K_1 : K]$ derecesi hangi değerleri alabilir?
3. $\mathbb{Q}$ üzerinde, Kronecker kurulumunun bütün adımlarının derecesi 1 olan 4. dereceden bir polinom verin.
:::

---
title: "Étale ve dallanmamış morfizmalar"
source: content/G13-schemes/10-smooth-morphisms/08-smo-etale.md
source_hash: "8601092b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Göreli boyut sıfır

$\mathbb{C}$'nin $z \mapsto z^2$ dönüşümü $0$'ın dışında bir örtüdür: her küçük diskin üzerinde iki kopyası vardır. Zariski topolojisinde böyle kopyalar yoktur, çünkü açık kümeler çok büyüktür. Türev yine de hiçbir şeyin katlanmadığını görür.

::: definition def:smo-etale (Étale ve dallanmamış)
Bir $f : X \to S$ morfizması, $x$'te göreli boyutu $0$ olan pürüzsüz bir morfizma ise $x$'te *étaledir*. $x$'in yakınında yerel olarak sonlu tipli ve $(\Omega_{X/S})_x = 0$ ise $x$'te *dallanmamıştır*. Her noktada böyle ise bir **étale morfizma**dır (étale morphism) ya da bir **şemaların dallanmamış morfizması**dır (unramified morphism of schemes).
:::

::: lean def:smo-etale
:::

Demek ki étale, $X$'in yerel olarak $n$ bilinmeyenli $n$ denklemle, tersinir bir Jacobi determinantıyla verildiği anlamına gelir. @prop:smo-locally-free gereğince bir étale morfizma dallanmamıştır. Stacks Project “dallanmamış” için, bizim gibi, “yerel olarak sonlu tipli” olmasını ister [@stacksproject2026], [@grothendieck1967] ise “yerel olarak sonlu sunumlu” olmasını ister. Yerel olarak Noether olan bir taban üzerinde bu aynıdır.

::: proposition prop:smo-unramified (Bir noktada dallanmamış) {lean="none: the proof is long and is left to a later pass"}
$f : X \to S$ yerel olarak sonlu tipli, $x \in X$ ve $s = f(x)$ olsun. O zaman $f$, ancak ve ancak $\mathfrak{m}_x = \mathfrak{m}_s\mathcal{O}_{X,x}$ ve $\kappa(x)$, $\kappa(s)$'nin sonlu ayrılabilir bir genişlemesi ise $x$'te dallanmamıştır. $S$ bir cismin spektrumu ise $x$'te dallanmamış ve $x$'te étale aynı şeydir.
:::

::: proof
$X_s$ lif olsun. $\Omega_{X/S}$ demeti sonlu tiplidir. Demek ki @prop:qcoh-nakayama ve @prop:smo-sheaf-rules gereğince $f$, ancak ve ancak $\operatorname{rk}_x\Omega_{X_s/\kappa(s)} = 0$ ise $x$'te dallanmamıştır. Ayrıca $\mathcal{O}_{X_s,x} = \mathcal{O}_{X,x}/\mathfrak{m}_s\mathcal{O}_{X,x}$'tir. Demek ki bir $k$ cismi için $S = \operatorname{Spec} k$ ve $X = X_s$ alabiliriz.

$\operatorname{rk}_x\Omega_{X/k} = 0$ ise @eq:smo-jacobian-criterion eşitsizliğinin iki tarafı da $0$'dır. Demek ki $X$, $x$'te göreli boyutu $0$ olan pürüzsüz bir şemadır ve $\mathcal{O}_{X,x}$ boyutu $0$ olan düzenli bir halka, yani bir cisimdir. Bu cisim $\kappa(x)$'tir ve $\Omega_{\kappa(x)/k} = 0$'dır. @prop:smo-fields gereğince $\kappa(x)/k$ sonlu ve ayrılabilirdir. Tersine, $\mathcal{O}_{X,x} = \kappa(x)$, $k$ üzerinde sonlu ve ayrılabilir ise $(\Omega_{X/k})_x = \Omega_{\kappa(x)/k} = 0$'dır.
:::

Sayı teorisi “dallanmamış” sözünü $\mathfrak{m}_x$ ve $\kappa(x)$ üzerindeki koşul için kullanır ve bu aynı kavramdır.

::: example ex:smo-etale (Étale ve dallanan)
1. *Cisimler.* $K/k$ sonlu ve ayrılabilir, $K = k[x]/(g)$ olsun. $g'$ türevi $K$'de tersinirdir. Demek ki $\operatorname{Spec} K \to \operatorname{Spec} k$ étaledir.
2. *Gauss tam sayıları.* $\mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$'dir ve türev $2i$'dir. Demek ki $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$, $2$ üzerindeki nokta dışında étaledir. $2$ üzerinde maksimal ideal $(1 + i)$'dir ve $2 = -i(1 + i)^2$'dir. Demek ki $\mathfrak{m}_x \neq 2\mathcal{O}$'dur ve morfizma orada dallanır (@ex:smo-gaussian).
3. *Kuvvetler.* $n \ge 1$ ve $f : \mathbb{G}_{m, A} \to \mathbb{G}_{m, A}$, $x \mapsto x^n$ olsun. Kaynak, $nx^{n - 1}$ türeviyle, $A[t, 1/t][x]/(x^n - t)$'dir. Demek ki $f$, ancak ve ancak $n$, $A$'da tersinir ise étaledir. $\mathbb{A}^1_A$ üzerinde morfizma, $n \ge 2$ ve $A \neq 0$ için, $x = 0$ boyunca dallanır (@fig:smo-etale).
:::

::: figure fig:smo-etale {fig=g13-smo-etale width=0.8}
Doğrunun $x \mapsto x^2 = t$ çift örtüsü, $t > 0$ için gerçek noktalarla. (a)'da $0$ noktası çıkarılmıştır ve örtü étaledir. (b)'de geri konmuştur. İki yaprak $t = 0$ üzerinde birleşir ve oradaki teğet düşeydir.
:::

$\Omega = 0$ olduğundan bir kapalı daldırma dallanmamıştır. Yalnızca her noktanın yakınında ayrıca bir açık daldırma ise étaledir (@exr:smo-open-diagonal). Demek ki bir cisim olmayan bir taban üzerindeki şemalar için dallanmamış, étaleden daha zayıftır.

## Étale koordinatlar

Pürüzsüz bir manifoldun yerel koordinatları vardır. Pürüzsüz bir şema üzerinde bu özelliği taşıyan fonksiyonlarımız vardır, ama tanımladıkları dönüşüm étaledir ve birebir olmak zorunda değildir.

::: theorem thm:smo-etale-local (Étale koordinatlar) {lean="none: the proof is long and is left to a later pass"}
$f : X \to S$ bir morfizma ve $x \in X$ olsun.

1. $f$, $x$'te göreli boyutu $d$ olan pürüzsüz bir morfizma ve $g_1, \dots, g_d$, $x$'in bir komşuluğunda, $dg_1, \dots, dg_d$'nin $\Omega_{X/S} \otimes \kappa(x)$'in bir tabanı olduğu fonksiyonlar olsun. O zaman $x$'in, üzerinde $g = (g_1, \dots, g_d) : U \to \mathbb{A}^d_S$'nin étale olduğu bir $U$ açık komşuluğu vardır.
2. $f$ morfizması, ancak ve ancak $x$'in bir $U$ komşuluğundan $S$ üzerinde bir $U \to \mathbb{A}^d_S$ étale morfizması varsa $x$'te göreli boyutu $d$ olan pürüzsüz bir morfizmadır.
:::

::: proof
1. $S = \operatorname{Spec} A$ ve $B$, @eq:smo-standard biçiminde, $n - r = d$ ve $g_i \in B$ olmak üzere $X = \operatorname{Spec} B$ alabiliriz. $G_i \in A[x_1, \dots, x_n]$, $g_i$'nin bir kaldırması olsun. $g$ morfizması $B$'yi $A' = A[t_1, \dots, t_d]$ üzerinde bir cebir yapar ve
$$ B = A'[x_1, \dots, x_n]/(f_1, \dots, f_r,\ G_1 - t_1, \dots, G_d - t_d) . $$
$n$ bilinmeyenli $r + d = n$ denklem vardır. Jacobi matrisinin satırları $df_1, \dots, df_r, dG_1, \dots, dG_d$ vektörleridir. $\kappa(x)^n$'de $df_i$ vektörleri bağımsızdır ve gerdikleri uzaya göre bölüm uzayı $\Omega_{X/S} \otimes \kappa(x)$'tir. $dG_i$'ler bölüm uzayının bir tabanını verir. Demek ki determinant $x$'te $0$ değildir ve @lem:smo-minor gereğince $g$, $x$'in yakınında étaledir.
2. $f$, $x$'te pürüzsüz olsun. $dx_i$'ler arasında $\Omega_{X/S} \otimes \kappa(x)$'in bir tabanı vardır, dolayısıyla 1. madde koordinat fonksiyonlarına uygulanır. Tersine, @prop:smo-permanence gereğince bir étale morfizma ile $\mathbb{A}^d_S \to S$'nin bileşkesi göreli boyutu $0 + d$ olan pürüzsüz bir morfizmadır.
:::

$g_i$ fonksiyonlarına $x$'te *étale koordinatlar* denir. Bir cisim üzerindeki pürüzsüz bir şemanın bir $x$ rasyonel noktasında $g_i$'leri bir düzenli parametre sistemi olarak alabiliriz, çünkü o zaman $\mathfrak{m}_x/\mathfrak{m}_x^2 \to \Omega_{X/k} \otimes \kappa(x)$ birebir örtendir.

::: example ex:smo-cubic-coordinates (Bir kübik eğri üzerinde koordinatlar)
$k$'nin karakteristiği $2$'den farklı ve $X$, $y^2 = x^3 - x$ eğrisi olsun. Bağıntı $2y\,dy = (3x^2 - 1)\,dx$'tir. $y \neq 0$ olduğu yerde $dx$, $\Omega_{X/k}$'nin bir tabanıdır ve $x$ bir étale koordinattır. $3x^2 - 1 \neq 0$ olduğu yerde $y$ bir étale koordinattır.
$$ \omega = \frac{dx}{2y} = \frac{dy}{3x^2 - 1} $$
formu iki küme üzerinde de $\Omega_{X/k}$'nin bir tabanıdır, dolayısıyla $\Omega_{X/k}$ rankı $1$ olan bir serbest demettir. $x$ étale dönüşümü birebir değildir: $(x, y)$ ve $(x, -y)$ noktalarının görüntüsü aynıdır.
:::

::: check chk:smo-etale
1. $x \mapsto x^3 - 3x$, $\mathbb{A}^1_{\mathbb{C}} \to \mathbb{A}^1_{\mathbb{C}}$ morfizması olarak nerede étaledir? Öteki noktaların görüntülerini bulun.
2. $\operatorname{Spec}\mathbb{F}_p[x]/(x^p - x) \to \operatorname{Spec}\mathbb{F}_p$ étale midir? Ya $\mathbb{F}_p[x]/(x^p - 1)$?
3. $x^2 - x + 5$'in $\mathbb{F}_p$ üzerinde bir étale morfizma verdiği bütün $p$ asallarını bulun.
4. $k$ üzerinde $xy = 1$'de ve orijini çıkarılmış düzlemde étale koordinatlar verin.
:::

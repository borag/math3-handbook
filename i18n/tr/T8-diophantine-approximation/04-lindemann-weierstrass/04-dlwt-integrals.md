---
title: İntegraller
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/04-dlwt-integrals.md
source_hash: "91ebdb25"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3'te üsler $0, 1, \dots, m$ idi. Bir $f$ polinomu yetiyordu ve onun $0$'daki sıfırının mertebesi ötekilerden küçüktü. Şimdi üsler cebirsel sayılardır. Bir eşlenikler kümesinin bir üssünü öne çıkarırsak simetriyi kaybederiz. Bu yüzden her üs için bir polinom alırız ve sonuçları çarparız.

Bu kısımda ve bir sonrakinde şu verileri sabit tutuyoruz.
$$ C = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n] $$ {#eq:dlwt-complete-sum}
ifadesi, $n \geq 2$ farklı üssü ve sıfırdan farklı $\beta_i$ tam sayıları olan bir tam biçimsel toplam olsun. $K \subset \mathbb{C}$, $\mathbb{Q}$ üzerinde Galois olan ve $\alpha_i$ sayılarını içeren bir sayı cismi olsun. @prop:nfld-fractions gereğince öyle bir $l \geq 1$ tam sayısı vardır ki bütün $l\alpha_i$ sayıları cebirsel tam sayıdır. Böyle bir sayıyı sabit tutuyoruz, örneğin her $\alpha_i$ için birer paydanın çarpımını.

::: definition def:dlwt-integrals ($J_i$ sayıları)
$p$ bir asal sayı olsun. $1 \leq i \leq n$ için $f_i$ polinomunu şöyle tanımlayalım:
$$ f_i(x) = l^{np}\,\frac{\bigl((x-\alpha_1) \cdots (x-\alpha_n)\bigr)^p}{x - \alpha_i} . $$ {#eq:dlwt-auxiliary}
$F_i = f_i + f_i' + f_i'' + \dots$ olsun ve şunları tanımlayalım:
$$ I_i(t) = \int_0^te^{t-u}f_i(u)\,du, \qquad J_i = \beta_1I_i(\alpha_1) + \dots + \beta_nI_i(\alpha_n) , $$
burada integral $0$'dan $t$'ye giden doğru parçası boyunca alınır.
:::

$f_i$ polinomunun derecesi $np - 1$'dir. @fig:dlwt-polynomials içindeki gibi, $\alpha_i$'de mertebesi $p - 1$ olan bir sıfırı, bütün öteki $\alpha_k$'lerde ise mertebesi $p$ olan sıfırları vardır. Bütün bu nesneler $p$'ye bağlıdır. İspatın sonunda büyük bir $p$ seçeriz.

::: figure fig:dlwt-polynomials {fig=t8-dlwt-polynomials width=0.95}
$\alpha_1 = 0$, $\alpha_2 = \sqrt2$, $\alpha_3 = -\sqrt2$ üsleri için $p = 3$ ve $l = 1$ ile $f_1$ ve $f_2$ polinomları. Sıfırların yanındaki sayılar onların mertebeleridir. Mertebesi $2$ olan bir sıfır, polinoma ait olan üssü gösterir.
:::

## Bir bağıntı üstel terimleri yok eder

::: lemma lem:dlwt-values (Değerlerin toplamı olarak $J_i$ sayıları) {lean="none: Mathlib has a related statement in LindemannWeierstrass.exp_polynomial_approx"}
Her $i$ için şu eşitlik vardır:
$$ J_i = \operatorname{ev}(C)F_i(0) - \sum_{k=1}^n\beta_kF_i(\alpha_k) . $$ {#eq:dlwt-values}
Dolayısıyla $\operatorname{ev}(C) = 0$ ise $J_i = -\sum_k\beta_kF_i(\alpha_k)$ olur.
:::

::: proof
Hermite özdeşliği (@lem:dliu-hermite-identity) karmaşık polinomlar ve karmaşık $t$ için doğrudur. Bu özdeşlik $I_i(\alpha_k) = e^{\alpha_k}F_i(0) - F_i(\alpha_k)$ verir. $\beta_k$ ile çarpın ve toplayın.
:::

$F_i(0)$ sayısı büyük olabilir ve onun hakkında hiçbir şey bilmiyoruz. Bu sayı sıfırla çarpılır. Geriye kalan bir cebirsel sayıdır ve büyük bir ortak çarpanı vardır.

::: lemma lem:dlwt-divisible (Değerlerdeki faktöriyeller) {lean="none: a step of the proof on paper"}
$D_i = \prod_{k \neq i}(l\alpha_i - l\alpha_k)$ olsun. Bu, $K$'nin bir cebirsel tam sayısıdır ve sıfır değildir.

1. $k \neq i$ için $F_i(\alpha_k)$ sayısı, $p!$ ile $K$'nin bir cebirsel tam sayısının çarpımıdır.
2. $K$'nin bir $\theta$ cebirsel tam sayısı ile $F_i(\alpha_i) = (p-1)!\,l^pD_i^p + p!\,\theta$ olur.
:::

::: proof
$f_i$'yi $\alpha_k$'de açın ve $f_i(\alpha_k + y) = \sum_jc_jy^j$ yazın. @eq:dlwt-auxiliary gereğince $y$'ye göre bu polinom, $l$ ile şu biçimdeki $np - 1$ çarpanın çarpımıdır:
$$ l(\alpha_k - \alpha_m + y) = (l\alpha_k - l\alpha_m) + ly . $$
Her doğrusal çarpan için bir $l$ çarpanı vardır ve bir tane de artar. Bütün çarpanların katsayıları cebirsel tam sayıdır, bu yüzden bütün $c_j$'ler de öyledir. @lem:dliu-factorials içinde olduğu gibi, Taylor formülü $f_i^{(j)}(\alpha_k) = j!\,c_j$ ve $F_i(\alpha_k) = \sum_jj!\,c_j$ verir.

(1) $k \neq i$ için $f_i$'nin $\alpha_k$'deki sıfırının mertebesi $p$'dir. Dolayısıyla $j < p$ için $c_j = 0$ olur ve $j \geq p$ için $p!$, $j!$'i böler.

(2) $\alpha_i$'de sıfırın mertebesi $p - 1$'dir. Dolayısıyla $j < p - 1$ için $c_j = 0$ olur. $j \geq p$ olan terimler $p!\,\theta$ verir. $y^{p-1}$'in katsayısı şudur:
$$ c_{p-1} = l^{np}\prod_{k \neq i}(\alpha_i - \alpha_k)^p = l^p\prod_{k \neq i}(l\alpha_i - l\alpha_k)^p = l^pD_i^p . $$
Üsler birbirinden farklıdır, bu yüzden $D_i \neq 0$ olur.
:::

## İntegraller küçüktür

İntegral yolları, @fig:dlwt-paths içindeki gibi, $0$'dan üslere giden doğru parçalarıdır. $R = \max_k\lvert\alpha_k\rvert$ olsun. Bütün doğru parçaları $\lvert z\rvert \leq R$ diskinin içindedir. $R > 0$ olur, çünkü en az iki üs vardır.

::: figure fig:dlwt-paths {fig=t8-dlwt-paths width=0.6}
$\pm1 \pm i$, $\sqrt[3]{2}$ ve $\sqrt[3]{2}$'nin eşlenikleri olan üsler için integral yolları. Yarıçapı $R = \sqrt2$ olan disk bunların hepsini içerir ve diskin iki noktası arasındaki uzaklık en çok $2R$'dir.
:::

::: lemma lem:dlwt-small (Üst sınır) {lean="none: an estimate on paper"}
$n$'ye, $l$'ye, $\alpha_i$'lere ve $\beta_i$'lere bağlı olan, ama $p$'ye ve $i$'ye bağlı olmayan öyle bir $c \geq 1$ sabiti vardır ki her $i$ ve her $p$ asalı için $\lvert J_i\rvert \leq c^p$ olur.
:::

::: proof
$\lvert u\rvert \leq R$ için her $u - \alpha_m$ çarpanının mutlak değeri en çok $2R$'dir. Dolayısıyla doğru parçaları üzerinde $\lvert f_i(u)\rvert \leq l^{np}(2R)^{np-1}$ olur. $S = \sum_k\lvert\beta_k\rvert$ ile, @lem:dliu-hermite-identity içindeki sınır $\lvert J_i\rvert \leq S\,Re^R\,l^{np}(2R)^{np-1}$ verir. $l$ ve $1 + 2R$ sayılarının her ikisi de en az $1$'dir. Dolayısıyla sağ taraf, $c = (1 + S\,Re^R)\bigl(l(1 + 2R)\bigr)^n$ için en çok $c^p$'dir.
:::

Bu sınır, değeri sıfır olsun ya da olmasın, her tam toplam için doğrudur. $J_i$ için bir alt sınır cebirden gelecektir ve yalnızca değer sıfırsa gelecektir.

::: example ex:dlwt-pair (Bir çift için sayılar)
$\alpha_1 = \sqrt2$, $\alpha_2 = -\sqrt2$, $l = 1$ ve $p = 2$ ile $C = [\sqrt2] + [-\sqrt2]$ alın. O zaman $f_1(x) = (x - \sqrt2)(x + \sqrt2)^2 = x^3 + \sqrt2\,x^2 - 2x - 2\sqrt2$ olur. $\alpha_1$'de $f_1 = 0$, $f_1' = 8$, $f_1'' = 8\sqrt2$, $f_1''' = 6$ olur. $\alpha_2$'de $f_1 = f_1' = 0$, $f_1'' = -4\sqrt2$, $f_1''' = 6$ olur. Dolayısıyla $F_1(\sqrt2) = 14 + 8\sqrt2$ ve $F_1(-\sqrt2) = 6 - 4\sqrt2$ bulunur. İkinci sayının her iki terimi de $2! = 2$ ile bölünür. Birinci sayı, $D_1 = 2\sqrt2$ olmak üzere $1!\,D_1^2 + 2\theta$, yani $8 + 2(3 + 4\sqrt2)$ sayısıdır. $e^{\sqrt2} + e^{-\sqrt2}$ sayısı $0$ olsaydı $J_1$, $-(20 + 4\sqrt2)$ olurdu.
:::

$20 + 4\sqrt2$ sayısı rasyonel değildir, bu yüzden “sıfırdan farklı bir tam sayı en az $1$'dir” sözü ona uygulanamaz. Eşlenik sayı $J_2$'ye aittir. İkisinin çarpımı $400 - 32 = 368$'dir, yani bir tam sayıdır.

::: check chk:dlwt-integrals
1. $n = 3$, $p = 5$ için $f_i$'nin derecesini ve sıfırlarının mertebelerini verin.
2. @lem:dlwt-divisible için verilen ispat $l^{np}$ çarpanını nerede kullanır?
3. @ex:dlwt-pair için $J_1$'in gerçek değerini, $F_1(0) = 4$ ile @eq:dlwt-values eşitliğinden hesaplayın.
:::

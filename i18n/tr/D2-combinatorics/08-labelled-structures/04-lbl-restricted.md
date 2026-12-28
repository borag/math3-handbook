---
title: Kısıtlı yapılar
source: content/D2-combinatorics/08-labelled-structures/04-lbl-restricted.md
source_hash: "211e02b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parçaların büyüklüklerine konan bir koşul, üstel formüldeki $\mathcal{C}$ sınıfına konan bir koşuldur. Uzunluğu 1 olan hiçbir devri olmayan permütasyonları ya da ikili bloklara ayrılan küme bölüntülerini saymak için yalnızca izin verilen büyüklükteki parçaları alırız ve gerisini formül yapar. Parça sayısı için ikinci bir değişken, iki türden Stirling sayılarının her birini tek bir seride verir.

## Büyüklükleri kısıtlı parçalar

::: proposition prop:lbl-restricted-blocks (Kısıtlı devirler ve bloklar) {lean="none: rests on the exponential formula"}
$R$, pozitif tam sayılardan oluşan bir küme olsun.

1. $[n]$ kümesinin her devir uzunluğu $R$ içinde olan permütasyonlarının üstel üreteç fonksiyonu $\exp \bigl( \sum_{k \in R} x^k/k \bigr)$'dir.
2. $[n]$ kümesinin her blok büyüklüğü $R$ içinde olan bölüntülerinin üstel üreteç fonksiyonu $\exp \bigl( \sum_{k \in R} x^k/k! \bigr)$'dir.
:::

::: proof
$[k]$ üzerindeki $k$ uzunluklu devirler $(k - 1)!$ nesnedir ve serileri $x^k/k$'dır. Böylece uzunlukları $R$ içinde olan devirlerin serisi $\sum_{k \in R} x^k/k$'dır ve madde 1, @thm:lbl-exponential-formula teoreminden çıkar. Madde 2'de $[k]$ üzerinde tek bir blok vardır ve serisi $x^k/k!$'dir.
:::

Madde 1'de $R = \{1, 2\}$ için permütasyonların yalnızca sabit noktaları ve 2-devirleri vardır. Bunlar involüsyonlardır, yani $\sigma \circ \sigma$ birim permütasyon olan $\sigma$ permütasyonları.

::: proposition prop:lbl-involutions (İnvolüsyonlar) {lean="none: rests on the exponential formula; the recurrence needs a bijection on `Perm (Fin n)`"}
$t_n$, $[n]$ kümesinin involüsyonlarının sayısı olsun. O zaman
$$ \sum_{n \ge 0} t_n \frac{x^n}{n!} = \exp \Bigl( x + \frac{x^2}{2} \Bigr) , \qquad t_n = \sum_{j \ge 0} \frac{n!}{j! \, 2^j \, (n - 2j)!} , $$ {#eq:lbl-involutions}
ve $n \ge 2$ için $t_n = t_{n-1} + (n - 1) t_{n-2}$.
:::

::: proof
Seri, @prop:lbl-restricted-blocks önermesinin 1. maddesidir. @lem:smb-exp-log lemmasının 1. maddesi gereğince bu seri $\exp x \cdot \exp(x^2/2) = \sum_i \frac{x^i}{i!} \sum_j \frac{x^{2j}}{2^j j!}$'dir. $x^n$ teriminin katsayısı $i + 2j = n$ üzerinden toplamdır ve bu, $t_n$ için verilen toplamı verir. Seri $T(x)$ olsun. O zaman $T' = (1 + x) T$ ve $x^{n-1}/(n-1)!$ teriminin katsayısı $t_n = t_{n-1} + (n - 1) t_{n-2}$ verir.
:::

İlk değerler $1, 1, 2, 4, 10, 26, 76, 232$'dir. Bu, D1'deki @exr:gf-involutions alıştırmasını tamamlar; o alıştırma aynı seriye daha uzun bir yoldan varmıştı. @eq:lbl-involutions içindeki $j$ çiftli terimin doğrudan bir anlamı da vardır: yeri değişen $2j$ noktayı seçin ve onları ikişer ikişer eşleyin.

::: corollary cor:lbl-derangements-egf (Düzensiz sıralamalar)
[[derangement|Düzensiz sıralamaların]] üstel üreteç fonksiyonu şudur:
$$ D(x) = \exp \Bigl( \log \frac{1}{1 - x} - x \Bigr) = \frac{\exp(-x)}{1 - x} . $$
:::

::: proof
Düzensiz sıralama, uzunluğu 1 olan hiçbir devri olmayan bir permütasyondur. Bu yüzden $R = \{2, 3, \dots\}$ ve @prop:lbl-restricted-blocks önermesinin 1. maddesindeki toplam $\log \frac{1}{1 - x} - x$'tir. @lem:smb-exp-log lemmasının 1. maddesi üstel fonksiyonu bir çarpıma ayırır.
:::

::: lean cor:lbl-derangements-egf
:::

Bu, D1'deki @eq:gf-derangement-egf serisidir; orada sabit noktalardan bulunmuştu, burada ise devirlerden gelir. Uzunluğu tek sayı olan devirler karekök içeren bir seri ve seriden daha kolay kullanılan bir indirgeme bağıntısı verir.

::: proposition prop:lbl-odd-cycles (Uzunluğu tek sayı olan devirler) {lean="none: rests on the exponential formula"}
$a_n$, $[n]$ kümesinin bütün devirlerinin uzunluğu tek sayı olan permütasyonlarının sayısı olsun. Bunların serisi $A(x) = \exp \sum_{k \text{ tek}} x^k/k$, $A(x)^2 = \frac{1 + x}{1 - x}$ eşitliğini sağlar ve şu eşitlikler vardır:
$$ a_{2m} = \bigl( 1 \cdot 3 \cdots (2m - 1) \bigr)^2 , \qquad a_{2m+1} = (2m + 1) \, a_{2m} . $$ {#eq:lbl-odd-cycles}
:::

::: proof
$L = \sum_{k \text{ tek}} x^k/k$ olsun. O zaman $L' = \sum_{j \ge 0} x^{2j} = 1/(1 - x^2)$, dolayısıyla @lem:smb-exp-log lemmasının 2. maddesi gereğince $A' = A/(1 - x^2)$. Bunun $(1 - x^2) A' = A$ biçiminde $x^n/n!$ teriminin katsayıları şunu verir:
$$ a_{n+1} = a_n + n (n - 1) \, a_{n-1} \qquad (n \ge 1) , $$
burada $a_0 = a_1 = 1$. $d_m = 1 \cdot 3 \cdots (2m - 1)$ olsun. $a_{2m} = d_m^2$ ve $a_{2m-1} = (2m - 1) d_{m-1}^2$ ise $a_{2m+1} = d_m^2 + 2m (2m - 1)^2 d_{m-1}^2 = (2m + 1) d_m^2$. Aynı biçimde $a_{2m+2} = (2m + 1) d_m^2 + (2m + 1)(2m) d_m^2 = d_{m+1}^2$ ve tümevarım @eq:lbl-odd-cycles eşitliklerini verir.

Kare için $2L = \log \frac{1}{1 - x} - \log \frac{1}{1 + x}$, çünkü çift dereceli terimler birbirini götürür ve tek dereceli terimler toplanır. Böylece @lem:smb-exp-log lemmasının 1. ve 3. maddeleri gereğince $A^2 = \exp(2L) = \frac{1}{1 - x} (1 + x)$.
:::

$n = 4$ için @eq:lbl-odd-cycles eşitliği $a_4 = 9$ verir: birim permütasyon ve bir 3-devri ile bir sabit noktası olan 8 permütasyon.

## Tek bir seriden Stirling sayıları

@eq:lbl-exp-bivariate içindeki ikinci değişken parçaları sayar. Permütasyonlarda parçalar devirler, küme bölüntülerinde bloklardır. Böylece D1'in Stirling sayıları iki tane iki değişkenli serinin katsayılarıdır.

::: theorem thm:lbl-stirling-bgf (Stirling serileri) {lean="none: this library has only the rising factorial formula, not the two series"}
$c(n, k)$ ve $S(n, k)$, birinci ve ikinci tür [[stirling-first-kind|Stirling sayıları]] olsun. O zaman
$$ \sum_{n, k \ge 0} c(n, k) \, u^k \frac{x^n}{n!} = \exp \Bigl( u \log \frac{1}{1 - x} \Bigr) , \qquad \sum_{n, k \ge 0} S(n, k) \, u^k \frac{x^n}{n!} = \exp \bigl( u (\exp x - 1) \bigr) . $$ {#eq:lbl-stirling-bgf}
Ayrıca birinci serideki $x^n/n!$ teriminin katsayısı $u^{\overline{n}} = u (u + 1) \cdots (u + n - 1)$ artan faktöriyelidir.
:::

::: proof
İki seri, permütasyonların devirleri ve küme bölüntülerinin blokları için @thm:lbl-exponential-formula teoreminin 4. maddesidir. Birinci seri $F$, onun $x^n/n!$ teriminin katsayısı $f_n(u)$ olsun. @lem:smb-exp-log lemmasının 2. maddesi gereğince $F' = \frac{u}{1 - x} F$, yani $(1 - x) F' = u F$. $x^n/n!$ teriminin katsayıları $f_{n+1} - n f_n = u f_n$ verir; böylece $f_0 = 1$ ile $f_{n+1} = (u + n) f_n$ ve $f_n = u^{\overline{n}}$.
:::

Son iddia D1'deki @eq:ptn-rising eşitliğidir ve ikinci serideki $u^k$ teriminin katsayısı D1'deki @eq:gf-stirling-egf serisidir. İki değişkenli seri ortalamaları da verir. @thm:smb-mean-variance içindeki gibi, $[n]$ kümesinin bir permütasyonunun ortalama devir sayısı, $u^{\overline{n}}$ ifadesinin $u$'ya göre türevinin $u = 1$ noktasındaki değerinin $n!$'e bölümüdür. Bu, $1 + \frac12 + \dots + \frac1n$ harmonik sayısıdır; @exr:lbl-mean-cycles bunu göstermenizi ister.

## Dobiński formülü

$u = 1$ iken @eq:lbl-stirling-bgf içindeki ikinci seri $\exp(\exp x - 1)$'dir. $\exp$'i bir gerçek sayının fonksiyonu olarak ele alırsak $\exp(\exp x - 1) = e^{-1} \sum_m \exp(mx)/m!$ olur ve $\exp(mx)$ içindeki $x^n/n!$ teriminin katsayısı $m^n$'dir. Bu, $B_n$ için sonsuz bir toplam olarak bir formül akla getirir. İspat biraz özen ister, çünkü formal seri ile gerçek toplam farklı dünyalarda yaşar.

::: theorem thm:lbl-dobinski (Dobiński formülü) {lean="none: needs the Bell series `exp(e^x - 1)`, not in Mathlib"}
Her $n \ge 0$ için şu eşitlik vardır:
$$ B_n = \frac{1}{e} \sum_{m \ge 0} \frac{m^n}{m!} . $$ {#eq:lbl-dobinski}
:::

::: proof
Binom teoremi gereğince formal seriler olarak $(\exp x - 1)^k = \sum_{j=0}^{k} \binom{k}{j} (-1)^{k-j} \exp(jx)$ ve $\exp(jx)$ serisinin katsayıları $j^n/n!$'dir. Böylece $(\exp x - 1)^k/k!$ içindeki $x^n/n!$ teriminin katsayısı şudur:
$$ S(n, k) = \sum_{j=0}^{k} \frac{j^n}{j!} \cdot \frac{(-1)^{k-j}}{(k - j)!} . $$
$k > n$ için bu 0'dır. Bir $K \ge n$ için $k \le K$ üzerinden toplayın ve $i = k - j$ koyun:
$$ B_n = \sum_{k=0}^{K} S(n, k) = \sum_{j + i \le K} \frac{j^n}{j!} \cdot \frac{(-1)^i}{i!} . $$
Sağ taraf, $\sum_j j^n/j!$ ve $\sum_i (-1)^i/i!$ serilerinin Cauchy çarpımının ilk $K + 1$ teriminin toplamıdır. İki seri de mutlak yakınsaktır ve toplamları $\sum_j j^n/j!$ ile $e^{-1}$'dir. N1'deki (Analiz) Cauchy çarpımı için Mertens teoremi gereğince bu kısmi toplamlar, $K \to \infty$ iken iki toplamın çarpımına yakınsar. Sol taraf $K$'ya bağlı değildir, bu yüzden bu çarpıma eşittir.
:::

$n = 3$ için $\sum_m m^3/m!$ toplamı $1 + 4 + 4.5 + 2.667 + 1.042 + \dots$'dır ve bu $5e$'dir, dolayısıyla $B_3 = 5$. Bu, D1'deki @exr:ptn-dobinski alıştırmasını tamamlar. Formül ayrıca $B_n$'nin, ortalaması 1 olan ve $m$ değerini $e^{-1}/m!$ olasılığıyla alan Poisson dağılımının $n$. momenti olduğunu söyler.

::: check chk:lbl-restricted
1. @prop:lbl-involutions önermesindeki indirgeme bağıntısını kullanarak $t_8$'i hesaplayın.
2. 2 elemanlı bloklara ayrılan küme bölüntülerinin serisini yazın ve $n = 6$ için sayılarını bulun.
3. $c(4, 2)$ değerini $u (u + 1)(u + 2)(u + 3)$ çarpımındaki $u^2$ teriminin katsayısından okuyun.
:::

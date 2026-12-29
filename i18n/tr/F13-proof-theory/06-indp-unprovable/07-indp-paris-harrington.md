---
title: Ordinallerden bir boyama
source: content/F13-proof-theory/06-indp-unprovable/07-indp-paris-harrington.md
source_hash: "c1565d2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{PA}$'nın ilkeyi ispatlamadığını göstermek için, $N$'nin devasa olmasını gerektiren boyamalara ihtiyacımız vardır. Demek ki uzun bir sayı aralığı ve bu aralığın $k$ elemanlı alt kümelerinin, hiçbir homojen kümenin görece büyük olmadığı bir boyaması gerekir. Böyle bir aralıktaki sayıların, bir rengin görebileceği bir yapısı olmalıdır. Böyle bir yapının bir kaynağı elimizde vardır: bir Goodstein dizisi. Her $x$ tabanına bir ordinal verir, bu ordinaller düşer ve dizi istediğimiz kadar uzundur.

Bu, bölümün en uzun ispatıdır. Planın dört parçası vardır.

1. İki koda bakın ve ilk farklı oldukları üssü adlandırın.
2. Bunu, bir kod listesindeki komşularla tekrar tekrar yapın. Ortaya çıkan $<$, $=$, $>$ işaretleri renktir.
3. En küçük elemanı $x$ olan homojen bir kümenin $x + 2d$'den az elemanı olduğunu gösterin; burada $d$, başlangıçtaki kulenin yüksekliğidir.
4. Sayıları $2d$ kadar kaydırın, $d$'yi seçin ve $F_{\varepsilon_0}$ ile karşılaştırın.

## İlk fark

Bir kodu, üsleri azalan ve katsayıları $a_i \ge 1$ olan bir $\omega^{\xi_1} \cdot a_1 + \dots + \omega^{\xi_r} \cdot a_r$ toplamı olarak yazarız. Geçmeyen bir üssün katsayısı 0'dır. $\alpha$ ve $\beta$ iki kod olsun. Farklıysalar $\delta(\alpha, \beta)$, $\alpha$'daki ve $\beta$'daki katsayıları farklı olan en büyük üs olsun. $\delta(\alpha, \alpha) = 0$ deriz. Demek ki
$$ \delta(\omega^2 \cdot 2 + \omega + 1, \; \omega^2 \cdot 2 + \omega) = 0 , \qquad \delta(\omega^2 \cdot 2 + \omega, \; \omega^2 \cdot 2) = 1 . $$ {#eq:indp-two-differences}
@fig:indp-first-difference bu üç kodu gösterir. Kodları karşılaştırma kuralı gereğince büyük kod, $\delta(\alpha, \beta)$'daki katsayısı büyük olandır. Demek ki $\alpha > \beta$ ve $\delta = \delta(\alpha, \beta)$ ise

- (D1) $\alpha$'da $\omega^\delta$'nın katsayısı $\beta$'dakinden büyüktür ve daha büyük bütün üslerde katsayılar eşittir;
- (D2) $\delta$, $\alpha$'da bir üs olarak geçer. Demek ki $\alpha < \omega^\zeta$ ise $\delta < \zeta$ ve $K(\delta) \le K(\alpha)$ olur.

Burada $K$, @sec:indp-cichon kısmındaki gibi, herhangi bir derinlikteki en büyük katsayıdır.

::: figure fig:indp-first-difference {fig=f13-indp-first-difference width=0.95}
2, 1 ve 0 üslerindeki katsayılarıyla üç kod. Bunlar, 4'ten başlayan dizinin 10, 11 ve 23 tabanlarındaki ordinalleridir. İlk iki kodun ilk farkı 0 üssünde, son ikisininki 1 üssündedir. İlk üs ikincisinden küçüktür, demek ki üç tabanın rengi $<$ işaretidir.
:::

Neden üslere bakarız? $\omega^{\omega^\omega}$'dan küçük bir kodun üsleri $\omega^\omega$'dan küçüktür. Bunların üsleri $\omega$'dan küçüktür ve onlar sayıdır. Her fark turunda kodlar kulenin bir katını yitirir. Yeterince turdan sonra sayılara varırız. 0 ile bir sınır arasındaki sayılar da uzun süre yükselemez ya da alçalamaz.

## Bir kümenin rengi

$d \ge 1$ ve $n \ge 2$ olsun. $n$ tabanındaki kalıtsal yazımı $e_d$ olan sayıyı, yani $d + 1$ tane $n$'den oluşan bir kuleyi alın ve Goodstein dizisi $n$ tabanında ondan başlasın. $n$'den $L$ son tabanına kadar her $x$ tabanı için $\alpha_x$, $x$ tabanındaki terimin ordinali olsun. Şunları biliyoruz:

- $\alpha_n = e_d$ ve $\alpha_n > \alpha_{n + 1} > \dots > \alpha_L = 0$, demek ki $x > n$ için $\alpha_x < e_d$;
- $K(\alpha_x) \le x - 1$, çünkü $\alpha_x$, $x$ tabanındaki bir yazımdan gelir;
- @thm:indp-cichon ve @thm:ptot-hardy gereğince $L = H_{e_d}(n) = F_{e_{d - 1}}(n)$.

$Q = \{n + 1, \dots, L\}$ kümesinin $d + 2$ elemanlı alt kümelerini boyarız. Herhangi bir $h \ge 2$ için $x_1 < x_2 < \dots < x_h$, $Q$'da sayılar olsun. Bunlardan kod satırları yaparız. 0 numaralı satırda $h$ tane $c^0_j = \alpha_{x_j}$ kodu vardır. Ondan sonraki her satırda, bir önceki satırdaki komşuların farkları vardır:
$$ c^{r + 1}_j = \delta(c^r_j, \; c^r_{j + 1}) . $$ {#eq:indp-rows}
Demek ki $r$ numaralı satırın $h - r$ elemanı vardır. $h = d + 2$ elemanlı bir küme için $d$ numaralı satırın iki elemanı vardır. Kümenin *rengi* $d$ işaretten oluşur. $r = 1, \dots, d$ için $r$ numaralı işaret, $c^r_1$ ile $c^r_2$'nin karşılaştırılmasına göre $<$, $=$ ya da $>$'dir. Bu $3^d$ renk eder.

::: example ex:indp-colours ($\omega^\omega$'nın altında iki yürüyüş)
$d = 1$ olsun. Kümeler üçlülerdir ve üç renk vardır. $n = 2$ için dizi $2^2 = 4$ ile, $n = 3$ için $3^3 = 27$ ile başlar. İşte kod olarak yazılmış birkaç terim.

| Taban $x$ | 2 tabanında 4'ten | Taban $x$ | 3 tabanında 27'den |
| --- | --- | --- | --- |
| 3 | $\omega^2 \cdot 2 + \omega \cdot 2 + 2$ | 4 | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3 + 3$ |
| 4 | $\omega^2 \cdot 2 + \omega \cdot 2 + 1$ | 7 | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 3$ |
| 5 | $\omega^2 \cdot 2 + \omega \cdot 2$ | 8 | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 2 + 7$ |
| 6 | $\omega^2 \cdot 2 + \omega + 5$ | 9 | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega \cdot 2 + 6$ |
| 11 | $\omega^2 \cdot 2 + \omega$ | 16 | $\omega^3 \cdot 3 + \omega^2 \cdot 3 + \omega + 15$ |

Soldaki dizide $\{3, 4, 5\}$ üçlüsünün farkları 0 ve 0'dır, demek ki rengi $=$'dir. $\{3, 4, 6\}$ üçlüsünün farkları 0 ve 1, rengi $<$'dir. $\{4, 6, 11\}$ üçlüsünün farkları 1 ve 0, rengi $>$'dir. Sağdaki dizide $\{4, 7, 8\}$'in farkları 0 ve 1, rengi $<$'dir. $\{4, 8, 9\}$ üçlüsünün farkları 1 ve 0, rengi $>$; $\{7, 8, 16\}$'nın farkları 1 ve 1, rengi $=$'dir.

Büyük bir homojen küme var mıdır? Soldaki dizide $6, 7, \dots, 11$ tabanlarının kodları, $i = 5, 4, \dots, 0$ için $\omega^2 \cdot 2 + \omega + i$'dir. Bütün farklar 0'dır, demek ki her üçlünün rengi $=$'dir. Kümenin 6 elemanı vardır ve daha ileri gidemez, çünkü 0 üssündeki katsayı 0'a inmiştir. Rengi $=$ olan homojen bir küme bir katsayıyı tüketir. Rengi $>$ ya da $<$ olan homojen bir küme üsleri tüketir.
:::

$d = 2$ için kümelerin 4 elemanı, rengin iki işareti vardır. Düşen dört kod alın:
$$ \omega^{\omega^2} + \omega^\omega + \omega , \quad \omega^{\omega^2} + \omega^\omega + 5 , \quad \omega^{\omega^2} + \omega^3 , \quad \omega^{\omega \cdot 2} . $$
1 numaralı satır $1, \omega, \omega^2$, 2 numaralı satır $1, 2$'dir. İkisi de yukarı bir adımla başlar, demek ki renk $(<, <)$'dir. 0 numaralı satırın kodları $\omega^{\omega^\omega}$'dan, 1 numaralı satırınkiler $\omega^\omega$'dan küçüktür, 2 numaralı satırınkiler ise sayıdır. 1 numaralı satır yükselir ve bütün elemanları, 0 numaralı satırın ilk kodunda üstür. İspat bunu kullanır.

::: lemma lem:indp-colouring (Homojen kümeler kısadır) {lean="none: planned in math3-lean on the codes of Chapter 3"}
$d \ge 1$ ve $n \ge 2$ olsun ve $H \subseteq Q$, $d + 2$ elemanlı alt kümelerin bu boyaması için homojen olsun. $H$'nin en az $d + 2$ elemanı varsa ve $x_1$ en küçük elemanıysa $|H| \le x_1 - 1 + 2d$ olur.
:::

::: proof
$H = \{x_1 < \dots < x_h\}$ olsun. $h < 2d$ ise ispatlanacak bir şey yoktur, çünkü $x_1 \ge 1$'dir. Bu yüzden $h \ge 2d$ olsun. $c^r_j$, bütün $H$ kümesi için @eq:indp-rows satırlarının elemanları ve $K_0 = K(\alpha_{x_1}) \le x_1 - 1$ olsun. $h \le K_0 + 2d$ olduğunu gösteririz.

*Adım 1: her satır bir yöne gider.* $1 \le r \le d$ ve $1 \le j \le h - d - 1$ olsun. $c^r_j$ ve $c^r_{j + 1}$ yalnızca $x_j, \dots, x_{j + r + 1}$ elemanlarına bağlıdır. Demek ki bunlar, $\{x_j, x_{j + 1}, \dots, x_{j + d + 1}\}$ kümesi için $r$ numaralı satırın ilk iki elemanıdır. Bütün bu kümeler aynı renktedir. Demek ki $c^r_j$ ile $c^r_{j + 1}$ arasındaki işaret bütün $j \le h - d - 1$ için aynıdır. $c^r_1, \dots, c^r_{h - d}$ elemanları ya kesin artar ya kesin azalır ya da hepsi eşittir. $r$ numaralı satır *yükselendir*, *azalandır* ya da *sabittir* deriz.

Aşağıda her satırda bir eleman yitiririz. $h_0 = h$ ve $1 \le r \le d$ için $h_r = h - d - r + 1$ olsun ve $r$ numaralı satırın yalnızca ilk $h_r$ elemanına bakın. O zaman $h_{r + 1} + 1 \le h_r$ ve $h_d = h - 2d + 1 \ge 1$ olur.

*Adım 2: satırlar hakkındaki iddia.* $r \le d$ olsun ve 1'den $r$'ye kadar hiçbir satırın sabit olmadığını varsayalım. Şunu iddia ediyoruz: *$r$ numaralı satırın ilk $h_r$ elemanı $e_{d - r}$'den küçüktür ve iki durumdan biri geçerlidir.*

- (a) *Kesin azalırlar ve $K(c^r_1) \le K_0$.*
- (b) *Kesin artarlar ve bütün $j \le h_r$ için $K(c^r_j) \le K_0$.*

$r$ üzerinde tümevarım kullanırız. 0 numaralı satırda $\alpha_{x_j}$ kodları $e_d$'den küçüktür ve kesin azalır, ayrıca $K(c^0_1) = K_0$'dır. Demek ki (a) durumu geçerlidir.

Şimdi iddia $r < d$ için geçerli olsun ve $r + 1$ numaralı satır sabit olmasın. $j \le h_{r + 1}$ için $c^{r + 1}_j$ elemanı, ikisi de $r$ numaralı satırın ilk $h_r$ elemanı arasında olan $c^r_j$ ile $c^r_{j + 1}$'in farkıdır. Bunlar $e_{d - r} = \omega^{e_{d - r - 1}}$'den küçük, farklı kodlardır. Demek ki (D2) gereğince $c^{r + 1}_j < e_{d - r - 1}$.

*$r$ numaralı satır (b) durumundadır.* O zaman iki kodun büyüğü $c^r_{j + 1}$'dir ve $c^{r + 1}_j$ onda bir üstür. Demek ki bütün $j \le h_{r + 1}$ için $K(c^{r + 1}_j) \le K(c^r_{j + 1}) \le K_0$. Bu, $r + 1$ numaralı satır için (a)'yı ya da (b)'yi verir.

*$r$ numaralı satır (a) durumundadır.* O zaman $c^r_1$, $c^r_2$'den büyüktür ve $c^{r + 1}_1$, $c^r_1$'de bir üstür. Demek ki $K(c^{r + 1}_1) \le K(c^r_1) \le K_0$. $r + 1$ numaralı satır azalansa bu (a)'dır. $r + 1$ numaralı satır yükselen olsun ve $\delta_j = c^{r + 1}_j$ yazalım; demek ki $\delta_1 < \delta_2 < \dots$. Her $j \le h_{r + 1}$ için $\delta_j$'nin ilk kod olan $c^r_1$'de bir üs olduğunu gösteririz. (D1) gereğince $c^r_1$ ve $c^r_2$ kodlarının $\delta_1$'in üstündeki bütün üslerde, $c^r_2$ ve $c^r_3$'ün $\delta_2$'nin üstündeki bütün üslerde katsayıları aynıdır ve böyle devam eder. Demek ki $c^r_1$ ve $c^r_j$'nin $\delta_{j - 1}$'in üstündeki bütün üslerde katsayıları aynıdır. $\delta_j$ üssü $\delta_{j - 1}$'in üstündedir ve (D2) gereğince $c^r_j$'de geçer. Demek ki $c^r_1$'de de aynı katsayıyla geçer. Dolayısıyla $K(\delta_j) \le K(c^r_1) \le K_0$ ve bu (b)'dir.

*Adım 3: sabit bir satır.* En az bir satırın sabit olduğunu varsayalım ve $r + 1$, böyle ilk satırın numarası olsun. $\xi$, onun ilk $h_{r + 1}$ elemanının değeri olsun. (D1) gereğince $c^r_1, \dots, c^r_{h_{r + 1} + 1}$ kodlarındaki $\omega^\xi$ katsayıları, $r$ numaralı satır (a) durumundaysa kesin azalır, (b) durumundaysa kesin artar. (a) durumunda ilki, (b) durumunda hepsi en çok $K_0$'dır. Demek ki bunlar 0 ile $K_0$ arasında $h_{r + 1} + 1$ farklı sayıdır ve
$$ h - d - (r + 1) + 2 = h_{r + 1} + 1 \le K_0 + 1 , \quad \text{demek ki} \quad h \le K_0 + d + r < K_0 + 2d . $$

*Adım 4: sabit satır yok.* O zaman iddia $r = d$ için geçerlidir. $d$ numaralı satırın ilk $h_d$ elemanı $e_0 = \omega$'dan küçüktür, demek ki bunlar sayıdır. Bir $c$ sayısı için $K(c) = c$'dir. Her iki durumda da elemanlar 0 ile $K_0$ arasında farklı sayılardır. Demek ki $h - 2d + 1 = h_d \le K_0 + 1$ ve $h \le K_0 + 2d$.
:::

2\. adımda ordinallere özgü olanı kullandık: en büyük üs karar verir. 3. ve 4. adımlarda Goodstein dizilerine özgü olanı kullandık: $x$ tabanına ait koddaki katsayılar $x$'ten küçüktür. $x_1$ sayısı kendisinden sonra gelen her şeyi sınırlar, çünkü sonraki kodlar daha küçüktür ve farklar ilk koddan okunabilir. “Görece büyük” koşulunun kökeni buradadır. Kümenin büyüklüğü en küçük elemanıyla karşılaştırılır.

## Alt sınır

Lemma, $x_1 - 1 + 2d$ elemanlı homojen kümelere izin verir ve bu biraz fazladır. $2d$'yi bir kaydırmayla kaldırırız. $\{n + 1 + 2d, \dots, L + 2d\}$'nin bir alt kümesi, her elemandan $2d$ çıkarınca elde edilen kümenin rengini alır. $H$, yeni boyama için homojen olsun, en az $d + 2$ elemanı ve en küçük elemanı $y_1$ olsun. Lemma, en küçük elemanı $y_1 - 2d$ olan kaydırılmış küme için geçerlidir. Demek ki
$$ |H| \le (y_1 - 2d) - 1 + 2d = y_1 - 1 < y_1 , $$ {#eq:indp-too-short}
ve $H$ görece büyük değildir. Demek ki $L + 2d$'ye kadarki aralık ilke için çok kısadır.

| $d$ | Kümelerin büyüklüğü | Renkler | İlk sayı | $N$ şundan büyüktür |
| --- | --- | --- | --- | --- |
| 1 | 3 | 3 | $n + 3$ | $F_\omega(n)$ |
| 2 | 4 | 9 | $n + 5$ | $F_{\omega^\omega}(n)$ |
| 3 | 5 | 27 | $n + 7$ | $F_{e_2}(n)$ |
| $n + 1$ | $n + 3$ | $3^{n + 1}$ | $3n + 3$ | $F_{\varepsilon_0}(n)$ |

İlk satıra bakın. Üçlüler ve üç renkle $N$, @prop:ptot-primitive-recursive gereğince, daha şimdiden her ilkel özyinelemeli fonksiyondan daha hızlı büyür. Bize gereken son satırdır.

::: theorem thm:indp-paris-harrington (İlkenin $\mathsf{PA}$ içinde ispatı yoktur) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$n \ge 2$ olsun ve $N$ şunu sağlayan bir sayı olsun:
$$ [3n + 3, \; N] \to_* (n + 4)^{n + 3}_{c} , \qquad c = 3^{n + 1} . $$
O zaman $N > F_{\varepsilon_0}(n)$.

Paris-Harrington ilkesi doğrudur ve $\mathsf{PA}$ onu ispatlamaz.
:::

::: proof
$d = n + 1$ alın. O zaman $L = F_{e_{d - 1}}(n) = F_{e_n}(n) = F_{\varepsilon_0}(n)$, kümelerin eleman sayısı $d + 2 = n + 3$ ve ilk sayı $n + 1 + 2d = 3n + 3$'tür. @eq:indp-too-short gereğince $\{3n + 3, \dots, L + 2d\}$'nin $(n + 3)$ elemanlı alt kümelerinin boyamasının, görece büyük olan ve en az $n + 3$ elemanı bulunan homojen bir kümesi yoktur. Demek ki en az $n + 4$ elemanlısı da yoktur. Aynısı daha kısa aralıklara kısıtlamaları için de doğrudur. Demek ki $N > L + 2d > F_{\varepsilon_0}(n)$.

Şimdi $\mathsf{PA}$'nın ilkeyi ispatladığını varsayalım. $R(n, N)$, $c = 3^{n + 1}$ ile $[3n + 3, N] \to_* (n + 4)^{n + 3}_c$ olduğunu söyleyen formül olsun. Verilen $n$ ve $N$ için sonlu sayıda boyama ve sonlu sayıda $H$ kümesi vardır ve kod numaralarının ilkel özyinelemeli bir sınırı vardır. Demek ki $R$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü olarak yazılabilir ve $\mathsf{PA}$, $\forall n \, \exists N \, R(n, N)$ cümlesini ispatlar. @lem:ptot-search gereğince $N$'yi arayan ve yazdıran program $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır. Çıktısı her $n \ge 2$ için $F_{\varepsilon_0}(n)$'den büyüktür. Bu, @cor:ptot-epsilon sonucunun 1. ve 2. maddeleriyle çelişir.

@thm:indp-paris-harrington-true gereğince ilke doğrudur.
:::

$m = n + 4$ sayısının burada bir rolü yoktur. İlk sayı $3n + 3$'tür, demek ki görece büyük her kümenin en az $3n + 3$ elemanı vardır ve bu $n + 4$'ten fazladır. $n + 4$'ü yalnızca ilke bir $m$ istediği için yazarız.

Teoremde $n$ üç yerde geçer: kümelerin büyüklüğü, renklerin sayısı ve ilk sayı. Önemli olan kümelerin büyüklüğüdür. Her sabit $k$ büyüklüğü için $\mathsf{PA}$ ilkeyi bütün renk sayıları, bütün $m$ ve bütün ilk sayılar için ispatlar. @exr:indp-ph-pairs yöntemi ikililer için gösterir. Demek ki bir kez daha $\mathsf{PA}$'nın her $k$ için bir ispatı vardır ve bütün $k$ için ortak bir ispatı yoktur.

Kullanılan araçlara dönüp bakın. Boyama ve lemma sonlu kombinatoriktir. Lemmadaki tümevarım bir satırın numarası üzerindedir ve ordinal tümevarımı yoktur. Demek ki $\mathsf{PA}$, ilkeden bir Goodstein dizisinin sonuna giden argümanı izleyebilir ve @exr:indp-ph-goodstein bu yolu ayrıntılı olarak yürür. $\mathsf{PA}$'nın gözünde ilke en az Goodstein teoremi kadar güçlüdür.

::: check chk:indp-paris-harrington

1. $\delta(\omega^\omega + \omega^3 \cdot 2, \; \omega^\omega + \omega^3 + \omega^2 \cdot 5)$ ve $\delta(\omega^{\omega + 1}, \omega^\omega \cdot 7)$'yi hesaplayın.
2. 4'ten başlayan dizide $\{5, 6, 7\}$'nin ve $\{3, 5, 6\}$'nın rengi nedir?
3. Tabanları neden $n + 1$'den başlayarak boyar ve $n$ tabanını dışarıda bırakırız?
4. Lemmanın ispatı, $H$'nin $d + 2$ elemanlı alt kümelerinden yalnızca bazılarının rengine bakar. Bunlar hangileridir?
:::

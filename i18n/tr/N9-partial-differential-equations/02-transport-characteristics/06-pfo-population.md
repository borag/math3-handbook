---
title: "Yaşlara ayrılmış bir nüfus"
source: content/N9-partial-differential-equations/02-transport-characteristics/06-pfo-population.md
source_hash: "f21720c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u(a, t)$ bir nüfusun yaşa göre yoğunluğu olsun: $\int_{a_1}^{a_2} u(a, t) \, da$, $t$ anında yaşı $a_1$ ile $a_2$ arasında olan bireylerin sayısıdır. Bir yıl sonra yaşayan herkes bir yaş daha büyüktür. Demek ki yoğunluk yaş ekseni boyunca $1$ hızıyla taşınır. $a$ yaşındaki bireyler $\mu(a)$ hızıyla ölüyorsa şu elde edilir:
$$ u_t + u_a = -\mu(a) u , \qquad a > 0 , \; t > 0 . $$ {#eq:pfo-age}
$0$ anında $u(a, 0) = g(a)$ yoğunluğu bilinir. $a = 0$ yaşında ikinci bir sınır vardır. Bireyler oraya doğumla girer ve doğumların sayısı nüfusun kendisine bağlıdır:
$$ u(0, t) = \int_0^\infty \beta(a) u(a, t) \, da , $$ {#eq:pfo-births}
burada $\beta(a)$, $a$ yaşındaki bir bireyin doğum yapma hızıdır.

Karakteristikler $a - t = \text{sabit}$ doğruları, yani bireylerin yaşam çizgileridir. @fig:pfo-ages içindeki resim, bunların iki ayrı eksende başladığını gösteriyor. Köşegenin üstündeki bir doğru $0$ anından sonra doğmuş birine, altındaki bir doğru ise $0$ anında yaşayan birine aittir. Her doğru boyunca $z' = -\mu(a)z$ olur. Şunu tanımlayalım:
$$ S(a) = \exp \Big( -\int_0^a \mu(s) \, ds \Big) , $$
bu, yenidoğanların $a$ yaşına ulaşan oranıdır.

::: figure fig:pfo-ages {fig=n9-pfo-ages width=0.7}
$(a, t)$ düzleminde yaşam çizgileri. $a = t$ köşegeninin altında, $t = 0$'daki başlangıç nüfusundan başlarlar. Üstünde, $a = 0$'daki doğumlardan başlarlar. Her doğru, doğum zamanı aynı $t - a$ olan bireylerin kümesidir.
:::

::: proposition prop:pfo-population (Yaş ve büyüme) {lean="none: Mathlib has no solution of the age-structured population model with the renewal equation"}
$\mu, \beta \colon [0, \infty) \to [0, \infty)$ ve $\mu$ sürekli olsun. $\beta$ sınırlı, parçalı sürekli, bir $[0, A]$ dışında sıfır ve $\int \beta > 0$ olsun.

1. $u$, @eq:pfo-age denkleminin $[0, \infty) \times [0, \infty)$ üzerinde $u(a, 0) = g(a)$ olan bir $C^1$ çözümü ve $B(t) = u(0, t)$ olsun. O zaman şu geçerlidir:
$$ u(a, t) = \begin{cases} g(a - t) \, \dfrac{S(a)}{S(a - t)} & \text{eğer } a \ge t , \\ B(t - a) \, S(a) & \text{eğer } a < t . \end{cases} $$ {#eq:pfo-age-solution}
2. $r \in \mathbb{R}$ olsun ve $w \in C^1([0, \infty))$, $w(0) = 1$'i sağlasın. $e^{rt}w(a)$ fonksiyonu @eq:pfo-age ve @eq:pfo-births denklemlerini ancak ve ancak $w(a) = e^{-ra}S(a)$ ise ve şu eşitlik geçerliyse sağlar:
$$ \int_0^\infty e^{-ra} \beta(a) S(a) \, da = 1 . $$ {#eq:pfo-lotka}
3. @eq:pfo-lotka denkleminin tek bir gerçek $r_0$ kökü vardır. Bu kök, $R_0 = \int_0^\infty \beta(a) S(a) \, da$ olmak üzere, $R_0 - 1$ ile birlikte pozitif, sıfır ya da negatiftir.
4. $w_0(a) = e^{-r_0 a} S(a)$ olsun. $u$, 1. maddedeki gibiyse ve @eq:pfo-births denklemini sağlıyorsa ve $0 \le c_1 \le c_2$ sabitleriyle $c_1 w_0 \le g \le c_2 w_0$ ise, bütün $a, t \ge 0$ için $c_1 e^{r_0 t}w_0(a) \le u(a, t) \le c_2 e^{r_0 t}w_0(a)$ olur.
:::

::: proof
Madde 1. Bir yaşam çizgisi boyunca $z(s) = u(a_0 + s, t_0 + s)$ fonksiyonu $z' = -\mu(a_0 + s)z$'yi sağlar, dolayısıyla $z(s) = z(0) \frac{S(a_0 + s)}{S(a_0)}$ olur. $a \ge t$ için $(a_0, t_0) = (a - t, 0)$ ve $s = t$ alın. $a < t$ için $(a_0, t_0) = (0, t - a)$ ve $s = a$ alın ve $S(0) = 1$'i kullanın.

Madde 2. $u = e^{rt} w(a)$ için @eq:pfo-age denklemi $w' = -(r + \mu(a))w$'dir. $w(0) = 1$ ile çözümü $w = e^{-ra}S(a)$'dır. O zaman @eq:pfo-births denkleminin $e^{rt}$'ye bölünmüş hâli @eq:pfo-lotka denklemidir.

3\. ve 4. maddeler @exr:pfo-population alıştırmasıdır.
:::

$R_0$ sayısı, bir yenidoğanın yaşamı boyunca yaptığı doğumların ortalama sayısıdır. 4. madde, nüfusun, $w_0$'ın iki pozitif katı arasında başladığında $e^{r_0 t}$ gibi büyüdüğünü söyler. Demek ki büyüme hızı, bir sayı için olan bir denklemden, @eq:pfo-lotka denkleminden gelir ve @eq:pfo-age denklemini çözmemiz gerekmez.

::: example ex:pfo-constant-death (Sabit bir ölüm hızı)
$\mu > 0$ sabit olsun, dolayısıyla $S(a) = e^{-\mu a}$'dır. Önce $\beta = \beta_0$ bütün yaşlarda sabit olsun. Bu $\beta$ büyük yaşlar için sıfır değildir, ama @eq:pfo-lotka denklemindeki integral $r > -\mu$ için yakınsar ve denklem $\frac{\beta_0}{r + \mu} = 1$ olur. Demek ki $r_0 = \beta_0 - \mu$, yani doğumlar eksi ölümlerdir.

Şimdi doğumlar yalnızca $15$ ile $45$ yaşları arasında, orada yılda $\beta = 0.1$ ile olsun ve yılda $\mu = 0.01$ olsun. O zaman şu elde edilir:
$$ R_0 = 0.1 \, \frac{e^{-0.15} - e^{-0.45}}{0.01} = 2.2308 . $$
Bir doğumu ikiden çok doğum izler, ama ancak yaklaşık $30$ yıl sonra. $\sigma = r + 0.01$ ile @eq:pfo-lotka denklemi $0.1 (e^{-15\sigma} - e^{-45\sigma}) = \sigma$'dır. Pozitif kökü $\sigma = 0.03845$'tir, dolayısıyla $r_0 = 0.0284$'tür. Nüfus bir yılda $e^{r_0} = 1.0289$ katına çıkar ve $\frac{\log 2}{r_0} = 24.4$ yılda iki katına çıkar.
:::

@eq:pfo-age-solution içindeki iki formül $a = t$ köşegeni üzerinde birbirine uymalıdır. Bir $C^1$ çözüm için $g(0) = B(0)$, dolayısıyla $g(0) = \int \beta g$ olur. Ayrıca $g'(0) + \mu(0)g(0) = \int \beta(a) \big( g'(a) + \mu(a)g(a) \big) \, da$ olmalıdır; bu, $(0, 0)$'daki @eq:pfo-age denkleminden ve @eq:pfo-births denkleminin $t = 0$'daki türevinden gelir. Başlangıç nüfusu birinci koşulu sağlamıyorsa, $u$ köşegenin iki yanı arasında sıçrar ve sıçrama ilk yenidoğanın yaşam çizgisi boyunca yukarı ilerler. Sonraki kısım, bütün uzaydaki $u_t + b \cdot \nabla u = 0$ denklemi için, böyle bir fonksiyonun hangi anlamda yine de bir çözüm olduğunu söyler.

::: check chk:pfo-population
1. $\mu = 0$ olsun ve $t = 0$'dan sonra hiç kimse doğmasın. $u(a, t)$ nedir?
2. $\mu$ sabit ve bütün yaşlarda $\beta = \beta_0$ olsun ve $P(t) = \int_0^\infty u \, da$ toplamı sonlu olsun. $a \to \infty$ iken $u \to 0$ olan ve integrallerinin türevi alınabilen bir çözüm için @eq:pfo-age denkleminin $a$ üzerinden integralini alın ve $P(t)$'yi bulun.
3. $\beta$ doğum hızı bütün yaşlarda iki katına çıkarılıyor. $r_0$ iki katına çıkar mı?
:::

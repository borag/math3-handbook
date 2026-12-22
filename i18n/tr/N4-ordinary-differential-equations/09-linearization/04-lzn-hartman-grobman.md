---
title: Hartman-Grobman teoremi
source: content/N4-ordinary-differential-equations/09-linearization/04-lzn-hartman-grobman.md
source_hash: "a99fe6e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:lzn-attracting, bütün özdeğerlerinin gerçek kısmı negatif olan denge noktalarını ele alır. Hartman-Grobman teoremi ise sanal eksende özdeğeri bulunmayan her denge noktasını kapsar. Böyle bir denge noktasının yakınında doğrusal olmayan akış, doğrusal akışın sürekli bir deformasyonudur. Deformasyon yörüngeleri yörüngelere götürür ve zamanın yönünü korur, ama pürüzsüz olması gerekmez.

## Hiperbolik denge noktaları

::: definition def:lzn-hyperbolic (Hiperbolik denge noktası)
@eq:lzn-system sisteminin bir $\mathbf{p}$ denge noktası için $D\mathbf{f}(\mathbf{p})$'nin hiçbir özdeğerinin gerçek kısmı $0$ değilse $\mathbf{p}$'ye **hiperbolik denge noktası** (hyperbolic equilibrium) denir.
:::

::: lean def:lzn-hyperbolic
:::

Yani düzlemde eyerler, düğümler ve odaklar hiperboliktir; merkezler ve sıfır özdeğeri bulunan denge noktaları hiperbolik değildir. $A = D\mathbf{f}(\mathbf{p})$ hiperbolik olsun. *Kararlı alt uzay* $E^s$, gerçek kısmı negatif olan özdeğerlerin genelleştirilmiş özuzaylarının (@def:jor-generalized-eigenspace) toplamıdır. *Kararsız alt uzay* $E^u$ ise gerçek kısmı pozitif olanların toplamıdır. Bir karmaşık özdeğer çifti için genelleştirilmiş özvektörlerin gerçek ve sanal kısımları alınır, böylece ikisi de gerçek alt uzaylardır. @thm:jor-decomposition gereğince bunlar $A$ altında değişmezdir ve
$$ \mathbb{R}^n = E^s \oplus E^u . $$
$E^s$ üzerinde $A$'nın bütün özdeğerlerinin gerçek kısmı negatiftir, bu yüzden $\mathbf{y} \in E^s$ için $t \to \infty$ iken $e^{tA}\mathbf{y} \to \mathbf{0}$ olur. $E^u$ üzerinde hepsinin gerçek kısmı pozitiftir ve $t \to -\infty$ iken $e^{tA}\mathbf{y} \to \mathbf{0}$ olur. $\mathbf{y}' = A\mathbf{y}$ denkleminin diğer bütün çözümleri zamanın iki yönünde de sınırsızdır. Düzlemdeki bir eyerde $E^s$ ve $E^u$, iki özvektör doğrusudur.

## Topolojik eşleniklik

“Benzer görünmek” kavramının doğru biçimi, iki akışı iki denge noktasının yakınında, sürekli bir koordinat değişimi farkıyla karşılaştırır.

::: definition def:lzn-conjugate (Topolojik eşleniklik)
$\varphi_t$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin akışı, $\psi_t$ ise $\mathbf{y}' = \mathbf{g}(\mathbf{y})$ denkleminin akışı olsun; denge noktaları $\mathbf{p}$ ve $\mathbf{q}$ olsun. $\mathbf{p}$ ve $\mathbf{q}$ yakınında bir **topolojik eşleniklik** (topological conjugacy), $\mathbf{p}$'nin açık bir $U$ komşuluğu ile $\mathbf{q}$'nun açık bir $V$ komşuluğu arasında, $\mathbf{h}(\mathbf{p}) = \mathbf{q}$ olan bir $\mathbf{h} \colon U \to V$ homeomorfizmasıdır ve şu koşulu sağlar:
$$ \mathbf{h}(\varphi_t(\mathbf{x})) = \psi_t(\mathbf{h}(\mathbf{x})) $$ {#eq:lzn-conjugacy}
Bu koşul, $0$ ile $t$ arasındaki her $s$ için $\varphi_s(\mathbf{x}) \in U$ olacak biçimdeki bütün $\mathbf{x} \in U$ ve $t$ için geçerlidir. Bu durumda iki denge noktası **topolojik eşlenik**tir.
:::

::: lean def:lzn-conjugate
:::

Koşul, $\mathbf{h}$'nin $U$ içindeki her yörünge parçasını $V$ içindeki bir yörünge parçasına, aynı zamanlarla götürdüğünü söyler. Yani $\mathbf{h}$ denge noktalarını denge noktalarına, periyodik yörüngeleri periyodik yörüngelere, $U$ içinde $\mathbf{p}$'ye yakınsayan bir çözümü de $\mathbf{q}$'ya yakınsayan bir çözüme götürür. Bir boyutta eşleniklik açıkça yazılabilir.

::: proposition prop:lzn-one-dimension (Doğru üzerindeki denge noktaları)
$f$, açık bir aralıkta $C^1$ sınıfından olsun ve $f(p) = 0$, $a = f'(p) \ne 0$ olsun. O zaman $x' = f(x)$ denkleminin denge noktası olarak $p$, $y' = a y$ denkleminin denge noktası olarak $0$'a topolojik eşleniktir.
:::

::: proof
$a < 0$ olsun; $a > 0$ durumu iki denklemde de zamanı ters çevirerek elde edilir. $\delta > 0$ sayısını $(p, p + \delta]$ üzerinde $f < 0$, $[p - \delta, p)$ üzerinde $f > 0$ ve $[p - \delta, p + \delta]$ üzerinde $|f(s)| \le 2|a| \, |s - p|$ olacak biçimde seçin. $f(s) = a(s - p) + o(s - p)$ olduğundan bu mümkündür. $x \in (p, p + \delta]$ için şu tanımı yapın:
$$ T(x) = \int_{p + \delta}^{x} \frac{ds}{f(s)} . $$
İntegrant negatiftir ve $x < p + \delta$ olduğundan $T(x) \ge 0$ olur. $T$ süreklidir ve kesin azalandır, $T(p + \delta) = 0$ ve $x \to p$ iken $T(x) \ge \frac{1}{2|a|} \ln \frac{\delta}{x - p} \to \infty$ olur. @thm:foe-phase-line gereğince $(p, p + \delta]$ içinde başlayan bir çözüm bu aralıkta kalır ve azalır. Çözüm boyunca $\frac{d}{dt} T(x(t)) = x'(t)/f(x(t)) = 1$ olur, dolayısıyla çözüm $(p, p + \delta]$ içinde kaldığı sürece şu eşitlik geçerlidir:
$$ T(\varphi_t(x)) = T(x) + t $$
Yani $T$, $p + \delta$'dan $x$'e varmak için gereken zamandır. $(p, p + \delta]$ üzerinde $h(x) = \delta e^{a T(x)}$ olsun. Bu fonksiyon aralığı $(0, \delta]$ üzerine sürekli ve artan biçimde taşır ve şu eşitliği sağlar:
$$ h(\varphi_t(x)) = \delta e^{a T(x) + a t} = e^{a t} h(x) . $$
$[p - \delta, p)$ üzerinde aynı biçimde $T_-(x) = \int_{p - \delta}^x ds / f(s)$ ile $h(x) = -\delta e^{a T_-(x)}$ tanımlayın ve $h(p) = 0$ alın. O zaman $h$, $[p - \delta, p + \delta]$ aralığından $[-\delta, \delta]$ üzerine artan, birebir ve örten bir fonksiyondur; $T(x) \to \infty$ olduğundan $p$'de süreklidir, yani bir homeomorfizmadır. $U = (p - \delta, p + \delta)$ açık aralığına kısıtlandığında $\psi_t(y) = e^{at} y$ ile @eq:lzn-conjugacy koşulunu sağlar.
:::

## Teorem

::: theorem thm:lzn-hartman-grobman (Hartman-Grobman teoremi)
$\mathbf{f}$, $W \subseteq \mathbb{R}^n$ açık kümesinde $C^1$ sınıfından olsun ve $\mathbf{p}$, $A = D\mathbf{f}(\mathbf{p})$ olmak üzere $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin hiperbolik bir denge noktası olsun. O zaman $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin denge noktası olarak $\mathbf{p}$, $\mathbf{y}' = A\mathbf{y}$ doğrusallaştırmasının denge noktası olarak $\mathbf{0}$'a topolojik eşleniktir.
:::

İspatı vermiyoruz; ispat [@teschl2012, Kısım 9.3] içindedir ve [@hartman1960] ile [@grobman1959] izlenir. Planı şöyledir. $\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$ yazın ve küçük bir yuvarın dışında $\mathbf{r}$'yi, küçük bir sabitle global Lipschitz olan bir fonksiyonla değiştirin. Yeni sistem eskisiyle $\mathbf{p}$ yakınında çakışır ve global bir akışı vardır. Onun $1$ zamanlı dönüşümü, sınırlı ve küçük Lipschitz sabitli bir $\mathbf{F}$ ile $e^{A} + \mathbf{F}$'dir ve $e^A$'nın modülü $1$ olan bir özdeğeri yoktur. Sınırlı sürekli bir $\mathbf{u}$ ile $\mathbf{h} = I + \mathbf{u}$ biçiminde ve $\mathbf{h} \circ (e^A + \mathbf{F}) = e^A \circ \mathbf{h}$ koşulunu sağlayan bir $\mathbf{h}$ aranır. $\mathbf{u}$'yu $E^s$ ve $E^u$ içindeki parçalarına ayırmak bunu bir sabit nokta denklemine dönüştürür. Bu denklemi büzülme ilkesi @thm:cmap-banach, @prop:lzn-planar-saddle ispatındaki gibi sınırlı sürekli fonksiyonlar uzayında çözer. Bir ortalama alma adımı daha, $\mathbf{h}$'nin yalnızca $1$ zamanlı dönüşümlerini değil bütün akışları eşlenik yapmasını sağlar. @exr:lzn-hartman-paper makaleyi adım adım izler.

## Eşleniklik neyi korur

Bir eşleniklik, $\mathbf{p}$'ye yakınsayan bir çözümü $\mathbf{0}$'a yakınsayan bir çözüme, bir komşuluktan çıkan bir çözümü de çıkan bir çözüme götürür. Bu yüzden hiperbolik bir denge noktasının yakınında doğrusallaştırma şunlara karar verir:

1. Yakındaki bütün çözümlerin $\mathbf{p}$'ye yakınsayıp yakınsamadığına (bütün gerçek kısımlar negatif), hepsinin uzaklaşıp uzaklaşmadığına (hepsi pozitif) ya da bazılarının yakınsayıp bazılarının uzaklaştığına (iki işaret de var),
2. Çözümleri $t \to \infty$ ya da $t \to -\infty$ iken $\mathbf{p}$'ye yakınsayan noktalar kümelerinin boyutlarına. Bunlar $E^s$ ve $E^u$'nun bir homeomorfizma altındaki görüntüleridir, dolayısıyla $\dim E^s$ ve $\dim E^u$ boyutlarında topolojik manifoldlardır.

Eşleniklik, bir homeomorfizmanın bükebileceği her şeyi unutur. Kararlı bir düğüm ile kararlı bir odak topolojik eşleniktir: her çemberi yarıçapa bağlı bir açıyla döndüren $\mathbf{y} \mapsto R(\theta(|\mathbf{y}|))\mathbf{y}$ dönüşümü spirallerin sarmalını açabilir ve @exr:lzn-sinks-conjugate bunu uygular. Yaklaşma hızları da kaybolur. Bir boyutta $x' = -x$ ve $x' = -2x$ denklemleri $h(x) = x |x|$ ile eşleniktir, çünkü $h(e^{-t} x) = e^{-2t} h(x)$ olur. $h$'nin tersi $0$'da türevlenebilir değildir ve hiçbir eşleniklik, tersi de türevlenebilir olacak biçimde türevlenebilir olamaz, çünkü $0$'daki türevi $-1$ hızını $-2$ hızına taşımak zorunda kalırdı. İki pürüzsüz sistem arasında, türevlenebilir hiçbir eşleniklik yokken türevlenebilir olmayan bir eşleniklik bulunabilir, bu yüzden teorem genel olarak pürüzsüz bir eşlenikliğe iyileştirilemez.

## Bir örnek

Şu sistemi ele alın:
$$ x' = -x , \qquad y' = y + x^2 $$ {#eq:lzn-quadratic-saddle}
Bu sistemin tek denge noktası $\mathbf{0}$'dır ve $A = \operatorname{diag}(-1, 1)$ olduğundan bu bir eyerdir. Sistem çözülebilir: $x = x_0 e^{-t}$ olur ve $y' = y + x_0^2 e^{-2t}$ doğrusal denklemi şunu verir:
$$ y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
Çözüm $t \to \infty$ iken ancak ve ancak $y_0 = -x_0^2/3$ ise, yani $y = -x^2/3$ parabolü üzerinde $\mathbf{0}$'a yakınsar. $t \to -\infty$ iken ancak ve ancak $x_0 = 0$ ise, yani $y$-ekseni üzerinde $\mathbf{0}$'a yakınsar. Şu dönüşüm düzlemin bir homeomorfizmasıdır:
$$ \mathbf{h}(x, y) = \Big( x , \; y + \frac{x^2}{3} \Big) $$
Hatta bu dönüşüm pürüzsüzdür ve tersi de pürüzsüzdür. $u = x$, $v = y + x^2/3$ ile şunlar elde edilir:
$$ u' = -x = -u , \qquad v' = y + x^2 - \frac{2x^2}{3} = v . $$
Yani $\mathbf{h}$, @eq:lzn-quadratic-saddle sisteminin akışını bütün düzlemde doğrusallaştırmanın akışına taşır. Parabolü $u$-eksenine düzleştirir. @fig:lzn-conjugacy doğrusal portreyi ve onun $\mathbf{h}^{-1}$ altındaki görüntüsünü gösteriyor.

::: figure fig:lzn-conjugacy {fig=n4-lzn-conjugacy width=0.8}
Solda: bir ızgara ve bazı yörüngelerle birlikte doğrusal eyer $u' = -u$, $v' = v$. Sağda: aynı ızgaranın ve yörüngelerin $\mathbf{h}^{-1}(u, v) = (u, v - u^2/3)$ altındaki görüntüleri; bunlar @eq:lzn-quadratic-saddle sisteminin yörüngeleridir. $u$-ekseni, çözümleri eyere yakınsayan noktalar kümesi olan $y = -x^2/3$ parabolüne (vurgu renginde) dönüşür.
:::

::: check chk:lzn-hartman-grobman
1. $c = 0$ iken sönümlü sarkacın @eq:lzn-pendulum denge noktalarından hangileri hiperboliktir?
2. $x' = -x$ denkleminin orijini, $x' = -x^3$ denkleminin orijinine eşlenik midir? $x' = -x$ denkleminin orijini, $x' = x$ denkleminin orijinine eşlenik midir?
3. $A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ için $E^s$ ve $E^u$'yu bulun.
:::

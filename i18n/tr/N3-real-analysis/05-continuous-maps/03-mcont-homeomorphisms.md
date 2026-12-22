---
title: Homeomorfizmalar
source: content/N3-real-analysis/05-continuous-maps/03-mcont-homeomorphisms.md
source_hash: "104043b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir izometri bütün uzaklıkları korur, dolayısıyla metriğin tanımladığı her şeyi korur. Daha zayıf bir aynılık biçimi yalnızca açık kümeleri korur. Bu durumda iki uzayın yakınsak dizileri ve sürekli dönüşümleri aynıdır, ama uzaklıklar değişebilir.

::: definition def:mcont-homeomorphism (Homeomorfizma)
$X$'ten $Y$'ye bir **homeomorfizma** (homeomorphism), hem kendisi hem de $f^{-1} \colon Y \to X$ ters dönüşümü sürekli olan birebir örten bir $f \colon X \to Y$ dönüşümüdür. Birinden ötekine bir homeomorfizma varsa iki metrik uzaya homeomorf denir.
:::

::: lean def:mcont-homeomorphism
:::

@thm:mcont-open-preimage gereğince, birebir örten bir $f$ dönüşümü ancak ve ancak şu koşul sağlanıyorsa bir homeomorfizmadır: her $U \subseteq X$ için $U$ kümesi ancak ve ancak $f(U)$ kümesi $Y$'de açık ise $X$'te açıktır. Gerçekten, $f(U)$ kümesi $U$'nun $f^{-1}$ altındaki ters görüntüsüdür. Yani bir homeomorfizma $X$'in açık kümelerini $Y$'nin açık kümeleriyle eşleştirir. @prop:mcont-composition gereğince, bir homeomorfizmanın tersi ve iki homeomorfizmanın bileşkesi de homeomorfizmadır.

$X$'ten $Y$ üzerine her izometri bir homeomorfizmadır. @cor:mcont-equivalent-metrics gereğince, bir küme üzerindeki $d$ ve $d'$ metrikleri ancak ve ancak $(X, d)$ uzayından $(X, d')$ uzayına birim dönüşüm bir homeomorfizma ise denktir.

::: example ex:mcont-line-homeomorphism (Bir aralık ve doğru)
Herhangi iki açık aralık $(a, b)$ ve $(c, d)$, $x \mapsto c + (d - c)(x - a)/(b - a)$ afin dönüşümüyle homeomorftur. Sınırlı $(-1, 1)$ aralığı ile $\mathbb{R}$ doğrusu da homeomorftur.
$$ h(x) = \frac{x}{1 - |x|} , \qquad x \in (-1, 1) , $$
dönüşümü süreklidir ve artandır. $1$'e yaklaşırken $+\infty$'a, $-1$'e yaklaşırken $-\infty$'a ıraksar, bu yüzden @fig:mcont-line-homeomorphism içindeki resimde görüldüğü gibi $(-1, 1)$ aralığını $\mathbb{R}$ üzerine götürür. Tersi $y \mapsto y/(1 + |y|)$ dönüşümüdür ve o da süreklidir. Demek ki $h$ bir homeomorfizmadır.
:::

::: figure fig:mcont-line-homeomorphism {fig=n3-mcont-line-homeomorphism width=0.55}
$(-1, 1)$ üzerinde $h(x) = x/(1 - |x|)$ fonksiyonunun grafiği. Fonksiyon süreklidir ve artandır, her gerçek değeri bir kez alır. Tersi $y \mapsto y/(1 + |y|)$ süreklidir, bu yüzden $h$, $(-1, 1)$ aralığından $\mathbb{R}$ üzerine bir homeomorfizmadır.
:::

Örnek, bir homeomorfizmanın çok şeyi değiştirebildiğini gösterir. $(-1, 1)$ aralığı sınırlıdır, $\mathbb{R}$ değildir. $\mathbb{R}$ doğrusu tamdır, $(-1, 1)$ değildir: $1 - 1/n$ dizisi, $(-1, 1)$ içinde limiti olmayan bir Cauchy dizisidir ve $h$ altındaki görüntüsü $n - 1$ dizisidir, bu da bir Cauchy dizisi değildir.

Bir aralık üzerindeki gerçek fonksiyon için N1, bir aralık üzerine sürekli birebir örten fonksiyonun sürekli bir tersi olduğunu ispatlamıştı (@thm:continuous-inverse). Metrik uzaylarda bu doğru değildir.

::: example ex:mcont-circle-bijection (Homeomorfizma olmayan sürekli birebir örten dönüşüm)
$S$, $\mathbb{R}^2$ içindeki birim çember olsun ve $t \in [0, 2\pi)$ için $f(t) = (\cos t, \sin t)$ olsun. $f$ dönüşümü süreklidir ve $[0, 2\pi)$ aralığından $S$ üzerine birebir örten bir dönüşümdür. Tersi $(1, 0) = f(0)$ noktasında sürekli değildir. $t_n = 2\pi - 1/n$ noktaları, @fig:mcont-circle-bijection içindeki resimde görüldüğü gibi, $f(t_n) \to f(0)$ koşulunu sağlar, oysa $t_n \to 2\pi$ olur, $t_n$ dizisi $0$'a yakınsamaz.
:::

::: figure fig:mcont-circle-bijection {fig=n3-mcont-circle-bijection width=0.95}
$f(t) = (\cos t, \sin t)$ dönüşümü, $[0, 2\pi)$ aralığını $S$ çemberine bir kez sarar. $2\pi$'ye yakın $t_n$ noktalarının görüntüleri $f(0)$'a yakındır, oysa kendileri $0$'dan uzakta kalır. Bu yüzden $S$'den $[0, 2\pi)$'ye ters dönüşüm $f(0)$ noktasında sürekli değildir.
:::

## Topolojik özellikler

Açık kümelerin belirlediği bir özellik, bir uzaydan ona homeomorf her uzaya geçer. Bu tür özelliklerin bir adı vardır.

::: definition def:mcont-topological-property (Topolojik özellik)
Bir özelliğe sahip bir uzaya homeomorf her metrik uzay da o özelliğe sahipse, metrik uzayların bu özelliğine **topolojik özellik** (topological property) denir.
:::

::: lean def:mcont-topological-property
:::

Sınırlı olmak ve tam olmak, @ex:mcont-line-homeomorphism gereğince topolojik özellik değildir. Tümüyle sınırlı olmak da değildir, çünkü $(-1, 1)$ tümüyle sınırlıdır ve $\mathbb{R}$ değildir. Sonraki önerme topolojik olan özellikleri listeler.

::: proposition prop:mcont-topological (Homeomorfizmaların koruduğu özellikler)
$f \colon X \to Y$ bir homeomorfizma olsun. O zaman:

1. bir $x_n$ dizisi ancak ve ancak $Y$'de $f(x_n)$ dizisi $f(x)$'e yakınsıyorsa $X$'te $x$'e yakınsar;
2. bir $A$ kümesi ancak ve ancak $f(A)$ kümesi $Y$'de açık, kapalı ya da yoğun ise $X$'te sırasıyla açık, kapalı ya da yoğundur ve $f$, $A$'nın kapanışını $f(A)$'nın kapanışı üzerine götürür;
3. bir $x$ noktası ancak ve ancak $f(x)$ noktası $Y$'de yalıtılmış ise $X$'te yalıtılmıştır;
4. $X$ ancak ve ancak $Y$ ayrılabilir ise ayrılabilirdir;
5. $X$ ancak ve ancak $Y$ kompakt ise kompakttır.
:::

::: proof
1. Bir yön $f$ için @prop:mcont-sequential önermesidir, öbür yön $f^{-1}$ için @prop:mcont-sequential önermesidir.
2. Açık kümeler için bu, @def:mcont-homeomorphism tanımından sonraki açıklamadır ve kapalı kümeler açık kümelerin tümleyenleridir. $A$'nın kapanışı, $A$ içindeki dizilerin limitlerinin kümesidir (@thm:mtop-closure-limits), bu yüzden 1. madde $f(\overline{A}) = \overline{f(A)}$ eşitliğini verir. Bir kümenin yoğun olması, kapanışının bütün uzay olmasıdır ve $f$ örtendir.
3. Bir $x$ noktası, $\{ x \}$ açık olduğunda yalıtılmıştır.
4. $X$'in sayılabilir yoğun bir kümesi, 2. madde gereğince $Y$'nin sayılabilir yoğun bir kümesine gider, $f^{-1}$ de öbür yönde aynısını yapar.
5. Bir uzay, ancak ve ancak dizisel kompakt ise kompakttır (@thm:cpt-sequential-equivalence). $X$ dizisel kompakt olsun ve $(y_n)$, $Y$'nin bir dizisi olsun. $(f^{-1}(y_n))$ dizisinin bir alt dizisi yakınsar ve 1. madde gereğince $(y_n)$ dizisinin aynı alt dizisi de yakınsar. Öbür yön, $f^{-1}$ ile aynı biçimde çıkar.
:::

::: lean prop:mcont-topological
:::

Böylece $[0, 1]$ ve $(0, 1)$ homeomorf değildir, çünkü biri kompakttır, öbürü değildir. $S$ çemberi ile $[0, 2\pi)$ aralığı da aynı nedenle homeomorf değildir, dolayısıyla hiçbir dönüşüm @ex:mcont-circle-bijection örneğini düzeltemez. Başka çiftler başka özellikler ister. $[0, 1)$ ve $(0, 1)$ aralıklarının ikisi de ayrılabilirdir, kompakt değildir ve yalıtılmış noktası yoktur. Homeomorf değildirler: $[0, 1)$ aralığından $0$ noktası çıkarılırsa bir aralık kalır, oysa $(0, 1)$ aralığından herhangi bir nokta çıkarılırsa iki parça kalır. Bölüm 6 “parça” sözcüğünü kesinleştirir ve @exr:mcont-circle-interval alıştırması bu fikri ara değer teoremiyle kullanır.

::: check chk:mcont-homeomorphisms
1. $(0, 1)$ aralığından $(1, \infty)$ üzerine bir homeomorfizma ve $\mathbb{R}$'den $(0, \infty)$ üzerine bir homeomorfizma bulun.
2. $x \mapsto x^3$ dönüşümünün $\mathbb{R}$'nin bir homeomorfizması olduğunu gösterin. Buradan $d(x, y) = |x^3 - y^3|$ ifadesinin, $|x - y|$ metriğine denk bir metrik olduğunu çıkarın.
3. Sonlu olmanın ve sayılabilir olmanın topolojik özellik olduğunu gösterin. Her yuvarın sonlu bir küme olması özelliği topolojik bir özellik midir?
:::

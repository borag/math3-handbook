---
title: Diferansiyel denklemler ve yön alanları
source: content/N1-calculus/17-differential-equations/01-ode-intro.md
source_hash: "5cf6b95c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilinmeyen bir $y$ fonksiyonunu türeviyle ilişkilendiren en basit denklem, verilen bir $g$ fonksiyonu için $y' = g(x)$ denklemidir. Çözümleri $g$'nin ters türevleridir. Başka denklemlerin sağ tarafında $y$ de bulunur: $y' = y$, $y' = y - x$ ya da $y' = y^2$. $y'' = -y$ denklemi ikinci türevi içerir. Bu bölüm, türevin $x$ ve $y$'nin verilen bir fonksiyonu olduğu birinci türdeki denklemleri inceler.

::: definition def:ode-first-order (Birinci mertebeden diferansiyel denklem)
$D \subseteq \mathbb{R}^2$ olsun ve $f : D \to \mathbb{R}$ olsun. $y' = f(x, y)$ denklemi birinci mertebeden bir **diferansiyel denklem**dir (differential equation). Bu denklemin birden fazla noktası olan bir $I$ aralığındaki çözümü, her $x \in I$ için $(x, y(x)) \in D$ ve $y'(x) = f(x, y(x))$ olan türevlenebilir bir $y : I \to \mathbb{R}$ fonksiyonudur.
:::

::: lean def:ode-first-order
:::

Bir denklemin mertebesi, içindeki en yüksek türevin mertebesidir, bu yüzden $y'' = -y$ denkleminin mertebesi 2'dir. $y' = f(x, y)$ denkleminde $y$ harfinin iki görevi vardır: solda bilinmeyen fonksiyondur, sağda ise $f$'nin ikinci değişkenidir. Bir $y$ çözümü, denklemi $x$'e göre bir özdeşliğe dönüştürür.

Bir integralin birçok ters türevi olması gibi, bir denklemin de birçok çözümü vardır. Çözümün bir değeri, bunlardan birini seçer.

::: definition def:solution-ivp (Başlangıç değer problemi)
$f : D \to \mathbb{R}$ olsun ve $(x_0, y_0) \in D$ olsun. Şu probleme bir **başlangıç değer problemi** (initial value problem) denir:
$$ y' = f(x, y), \qquad y(x_0) = y_0 $$ {#eq:ode-ivp}
Bu problem, $y' = f(x, y)$ denkleminin $x_0$'ı içeren bir $I$ aralığında tanımlı ve $y(x_0) = y_0$ olan bir $y$ çözümünü arar. $y(x_0) = y_0$ koşulu başlangıç koşuludur.
:::

::: lean def:solution-ivp
:::

::: example ex:ode-antiderivative (Sağ tarafında y olmayan bir denklem)
$g$, bir $I$ aralığında sürekli olsun ve $x_0 \in I$ olsun. $y' = g(x)$, $y(x_0) = y_0$ probleminin $I$ üzerindeki çözümü, @thm:ftc-first gereğince $y(x) = y_0 + \int_{x_0}^x g(t)\,dt$ fonksiyonudur. $I$ üzerinde başka çözümü yoktur: $z$ ikinci bir çözümse $(y - z)' = 0$ olur, bu yüzden @prop:zero-derivative-constant gereğince $y - z$ sabittir ve sabit $y(x_0) - z(x_0) = 0$'dır. Demek ki bir diferansiyel denklem, integralin daha geniş bir biçimidir ve onun teorisi integralin teorisini içermelidir.
:::

## Yön alanları

$y' = f(x, y)$ denklemi, $D$'nin her $(x, y)$ noktasında, bu noktadan geçen bir çözümün sahip olması gereken $f(x, y)$ eğimini verir. Birçok noktada bu eğimde kısa bir doğru parçası çizin. Ortaya çıkan resim denklemin **yön alanı**dır (direction field). Çözüm, her noktasında oradaki alan doğru parçasına teğet olan bir eğridir. @fig:ode-direction-field içinde denklem $y' = y - x$'tir. $y = x + c$ doğrusu üzerinde eğim her yerde $c$'dir, bu yüzden bu tür her doğru boyunca doğru parçaları paraleldir. Bunlar gibi eşit eğimli eğrilere izoklin denir ve bir alanı elle hızlı çizmeyi sağlarlar.

@fig:ode-direction-field içindeki alan, @sec:ode-linear kısmında bulacağımız $x + 1 + Ce^x$ çözümlerinden daha fazlasını gösterir. $y = x + 1$ doğrusu üzerinde eğim 1'dir, yani doğrunun kendi eğimidir, bu yüzden bu doğru bir çözümdür. Doğrunun üstünde eğimler 1'den büyüktür, bu yüzden doğrunun üstünden başlayan bir çözüm ondan yukarı doğru uzaklaşır, altından başlayan ise aşağı doğru uzaklaşır. Başlangıç değerindeki küçük bir değişiklik büyür: $x = 3$ için $C = \pm 0.1$ olan çözümler bu doğrudan $0.1 e^3 = 2.0$ kadar uzaklaşmıştır.

::: example ex:ode-tan (Sınırlı bir aralıkta çözüm)
$(-\pi/2, \pi/2)$ üzerinde $y = \tan x$ olsun. @eq:elem-tan-derivative gereğince $y' = 1 + \tan^2 x = 1 + y^2$ ve $y(0) = 0$'dır. Yani $\tan$, $y' = 1 + y^2$, $y(0) = 0$ problemini çözer. Sağ taraf $1 + y^2$, bütün $\mathbb{R}^2$ üzerinde tanımlı ve pürüzsüzdür, ama bu çözüm yalnızca uzunluğu $\pi$ olan bir aralıkta vardır: uçlarda $\pm \infty$'a ıraksar. $1 + y^2$ eğimi $y$ ile o kadar hızlı büyür ki çözüm sonlu sürede sonsuza ulaşır. Bu yüzden bir varlık teoremi, çözümü ancak denkleme göre değişen bir aralıkta verebilir.
:::

::: check chk:ode-intro
1. Her gerçek $C$ için $y = Ce^{x^2}$ fonksiyonunun $y' = 2xy$ denklemini çözdüğünü gösterin ve $y(0) = 3$ olan çözümü bulun.
2. $y' = x^2 + y^2$ denkleminin yön alanı $(1, 2)$ noktasında hangi eğime sahiptir? Eğim hangi noktalarda 0'dır?
3. $y' = \cos x$, $y(0) = 2$ problemini çözün.
:::

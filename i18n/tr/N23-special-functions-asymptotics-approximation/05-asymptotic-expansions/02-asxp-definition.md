---
title: Ölçekler ve açılımlar
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/02-asxp-definition.md
source_hash: "24f3453c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Mertebe sembolleri ve ölçekler

Fonksiyonları bir noktanın yakınında karşılaştırırız. $D$ gerçek ya da karmaşık sayılardan oluşan bir küme olsun ve $z_0$, $D$'nin bir yığılma noktası olsun. $D$ sınırlı değilse $z_0 = \infty$ da olabilir ve “$\infty$ yakınında” sözü, bir $r$ için $|z| > r$ demektir. $f$ ve $g$, $D$ üzerinde karmaşık fonksiyonlar olsun. $D$ içinde $z \to z_0$ iken şöyle yazarız:

- $z_0$ yakınındaki bütün $z \in D$, $z \ne z_0$ için $|f(z)| \le C |g(z)|$ olan bir $C$ sabiti varsa $f = O(g)$;
- her $\varepsilon > 0$ için, $z_0$ yakınındaki bütün $z \in D$, $z \ne z_0$ için $|f(z)| \le \varepsilon |g(z)|$ oluyorsa $f = o(g)$. Ne kadar yakın olmak gerektiği $\varepsilon$'a bağlı olabilir.

$g$'nin $z_0$ yakınında sıfırı yoksa birinci ifade $\frac fg$'nin orada sınırlı olduğunu, ikincisi ise $\frac fg \to 0$ olduğunu söyler.

::: definition def:asxp-scale (Asimptotik ölçek) {lean="none: Mathlib has the order symbols but no scales"}
$D$ içinde $z \to z_0$ iken bir **asimptotik ölçek** (asymptotic scale), $D$ üzerindeki fonksiyonlardan oluşan ve şu iki özelliği olan bir $\varphi_0, \varphi_1, \varphi_2, \dots$ dizisidir:

1. her $n$ için, $z_0$ yakınındaki bütün $z \in D$, $z \ne z_0$ için $\varphi_n(z) \ne 0$'dır;
2. her $n \ge 0$ için, $D$ içinde $z \to z_0$ iken $\varphi_{n+1} = o(\varphi_n)$'dir.
:::

$1, x, x^2, \dots$ kuvvetleri $x \to 0$ iken, $1, \frac1x, \frac1{x^2}, \dots$ kuvvetleri ise $x \to \infty$ iken bir ölçektir. Daha genel olarak, $\lambda_0 < \lambda_1 < \cdots$ gerçek sayılar ise $x^{-\lambda_n}$ kuvvetleri $x \to \infty$ iken bir ölçektir. $\varphi_n$ bir ölçekse ve $g$'nin $z_0$ yakınında sıfırı yoksa $g \varphi_n$ de bir ölçektir. @fig:asxp-scale sonsuzdaki üç ölçeği karşılaştırıyor.

::: figure fig:asxp-scale {fig=n23-asxp-scale width=1}
$x \to \infty$ iken üç asimptotik ölçek. Her eğri, $e \le x \le e^5$ için $\ln \varphi_n$'nin $\ln x$'e göre grafiğidir. Solda: $n = 0, \dots, 4$ için $\varphi_n = (\ln x)^{-n}$. Ortada: $n = 0, \dots, 4$ için $\varphi_n = x^{-n}$. Sağda: $n = 0, 1, 2$ için $\varphi_n = e^{-n \sqrt x}$. Her ölçekte iki komşu arasındaki uzaklık sonsuza ıraksar, ama soldaki ölçekte bu uzaklık $x = 148$'de hâlâ yalnızca $1.6$'dır.
:::

## Açılımlar

::: definition def:asxp-expansion (Asimptotik açılım) {lean="none: Mathlib has the order symbols but no asymptotic expansions"}
$(\varphi_n)$, $D$ içinde $z \to z_0$ iken bir asimptotik ölçek olsun, $f$, $D$ üzerinde bir fonksiyon olsun ve $a_0, a_1, \dots$ karmaşık sayılar olsun. Aşağıdaki koşul sağlanırsa $\sum a_n \varphi_n$ serisine, $D$ içinde $z \to z_0$ iken $f$'nin bir **asimptotik açılım**ı (asymptotic expansion) denir ve şöyle yazılır:
$$ f \sim \sum_{n=0}^{\infty} a_n \varphi_n \qquad (z \to z_0 \text{, küme: } D) , $$
Koşul, her $N \ge 0$ tam sayısı için şudur:
$$ f - \sum_{n=0}^{N-1} a_n \varphi_n = O(\varphi_N) \qquad (z \to z_0 \text{, küme: } D) . $$ {#eq:asxp-expansion}
:::

@eq:asxp-expansion içindeki sabit $N$'ye bağlı olabilir, $z_0$'ın komşuluğunun büyüklüğü de öyle. Tanım yakınsaklık hakkında hiçbir şey istemez. $N = 0$ için toplam boştur ve koşul $f = O(\varphi_0)$'dır.

Birçok kitap koşulu $o$ ile yazar. İki biçim uyuşur. Seri, ancak ve ancak şu koşul sağlanırsa $f$'nin bir açılımıdır:
$$ f - \sum_{n=0}^{N-1} a_n \varphi_n = o(\varphi_{N-1}) \qquad \text{şu değerlerin her biri için: } N \ge 1 . $$ {#eq:asxp-little-o}
Bir yön açıktır, çünkü bir ölçekte $O(\varphi_N)$ olan, $o(\varphi_{N-1})$'dir. Öteki yön için @eq:asxp-little-o koşulunu $N$ yerine $N + 1$ ile alın. Koşul $f - \sum_{n<N} a_n \varphi_n = a_N \varphi_N + o(\varphi_N)$ olduğunu söyler ve sağ taraf $O(\varphi_N)$'dir. Demek ki $N$ terimden sonraki hata yalnızca sonraki terimin büyüklüğünde değildir. $o(\varphi_N)$ farkıyla sonraki terime eşittir.

$D$ bir sektör olduğunda *düzgün* sözcüğü dikkat ister. Açılım “$\alpha < \arg z < \beta$ için düzgün olarak” geçerliyse, her $N$ için bir sabit ve bir komşuluk sektörün bütün yönleri için birden yeterlidir. Bu, $D$'nin sektöre eşit olduğu durumda @def:asxp-expansion tanımıdır. Açılım “daha küçük her kapalı sektörde düzgün olarak” geçerliyse, $\alpha < \alpha' \le \beta' < \beta$ olan her $\alpha' \le \arg z \le \beta'$ kapalı sektörünün kendi sabitleri vardır. Bunlar $\alpha' \to \alpha$ ya da $\beta' \to \beta$ iken büyüyebilir.

::: example ex:asxp-integral (S integrali)
@eq:asxp-euler-remainder gereğince, $[0, \infty)$ içinde $x \to 0$ iken $S(x) \sim \sum_{n \ge 0} (-1)^n n! \, x^n$'dir. Burada $N$ terimden sonraki hatanın sabiti $N!$'dir ve sınır bütün $x \ge 0$ için geçerlidir. $y = \frac1x$ ile ifade, $y \to \infty$ iken $S(1/y) \sim \sum_{n \ge 0} (-1)^n n! \, y^{-n}$ olur. 0 ile $\infty$ arasında istediğimiz zaman bu yolla geçiş yapabiliriz.
:::

Bir Taylor serisi de bir açılımdır. $f$'nin 0'ı içeren bir açık aralıkta her mertebeden türevi varsa, Taylor formülü $x \to 0$ iken $f(x) \sim \sum \frac{f^{(n)}(0)}{n!} x^n$ olduğunu verir. Bu, Taylor serisi her $x \ne 0$ için ıraksasa bile doğrudur, seri başka bir fonksiyona yakınsasa da doğrudur.

$g$'nin $z_0$ yakınında sıfırı yoksa, $f \sim \sum a_n \, (g \varphi_n)$ yerine $f \sim g \sum a_n \varphi_n$ yazarız. Bu, $\frac fg \sim \sum a_n \varphi_n$ ile aynıdır. Örneğin $E(x) = \int_x^\infty \frac{e^{-u}}{u} \, du$ fonksiyonu, $u = x + t$ değişken değiştirmesi gereğince, $x > 0$ için $E(x) = \frac{e^{-x}}{x} S \big( \frac1x \big)$ eşitliğini sağlar. Demek ki
$$ \int_x^\infty \frac{e^{-u}}{u} \, du \sim \frac{e^{-x}}{x} \Big( 1 - \frac1x + \frac{2!}{x^2} - \frac{3!}{x^3} + \cdots \Big) , \qquad x \to \infty . $$ {#eq:asxp-e-one}

## Tek olan ve tek olmayan

::: proposition prop:asxp-unique (Katsayıların tekliği) {lean="none: Mathlib has no asymptotic expansions"}
$(\varphi_n)$, $D$ içinde $z \to z_0$ iken bir asimptotik ölçek olsun. $f \sim \sum a_n \varphi_n$ ise her $N \ge 0$ için
$$ a_N = \lim_{z \to z_0} \frac{f(z) - \sum_{n=0}^{N-1} a_n \varphi_n(z)}{\varphi_N(z)} \qquad (z \to z_0 \text{, küme: } D) . $$ {#eq:asxp-coefficients}
Demek ki bir fonksiyonun verilen bir ölçekte en çok bir asimptotik açılımı vardır.
:::

::: proof
$N$ yerine $N + 1$ ile @eq:asxp-little-o gereğince pay $a_N \varphi_N + o(\varphi_N)$'dir. $z_0$ yakınında sıfırı olmayan $\varphi_N$'ye böler ve @eq:asxp-coefficients eşitliğini elde ederiz. $a_0$ sayısı, yalnızca $f$ ve $\varphi_0$ içeren bir limittir. $a_0, \dots, a_{N-1}$ biliniyorsa @eq:asxp-coefficients $a_N$'yi verir. Demek ki $f$ ve ölçek bütün katsayıları belirler.
:::

Ölçek ifadenin bir parçasıdır. $x \to \infty$ iken
$$ \frac{1}{1 + x} \sim \sum_{n=1}^{\infty} (-1)^{n-1} x^{-n} \qquad \text{ve} \qquad \frac{1}{1 + x} \sim \sum_{n=1}^{\infty} (x - 1) \, x^{-2n} , $$
Çünkü $\frac{1}{1 + x} = \frac{x - 1}{x^2 - 1}$'dir. Ölçekler $x^{-n}$ ve $(x - 1) x^{-2n}$'dir ve $x > 1$ için iki seri de üstelik yakınsar.

Fonksiyon ise tek *değildir*. $x \to \infty$ için, her $N$ ile $x^N e^{-x} \to 0$ olur. Demek ki her $N$ için $e^{-x} = O(x^{-N})$'dir ve $x^{-n}$ ölçeğinde bütün katsayıları 0'dır. $f \sim \sum a_n x^{-n}$ ise $f + e^{-x} \sim \sum a_n x^{-n}$ de geçerlidir. Açılım, her $\varphi_N$'den daha küçük olan bir terimi görmez. $e^{-x}$'in, $x^{-n}$ ölçeğinde *bütün mertebelerin ötesinde* olduğunu söyleriz.

::: pitfall pit:asxp-equal (Bu işaret bir eşitlik değildir)
$f \sim \sum a_n \varphi_n$ formülü, $f$'nin serinin toplamı olduğunu söylemez. Seri ıraksak olabilir. $f$ olmayan bir fonksiyona da yakınsayabilir; örneğin $f = e^{-x}$ için toplam 0'dır. Bir de $\sim$ işaretinin iki kullanımını karıştırmayın. $f \sim \sum 0 \cdot \varphi_n$ ifadesine izin vardır, ama hiçbir $\frac f0$ oranı 1'e yakınsamaz.
:::

::: check chk:asxp-definition
1. $x \to \infty$ iken $\varphi_n(x) = x^{-n} (2 + \sin x)$ bir ölçek midir? $x^{-n} (1 + \sin x)$ bir ölçek midir?
2. $x \to \infty$ iken $\frac{1}{x - 2} + e^{-\sqrt x}$'in $\frac1x$'in kuvvetlerine göre açılımını bulun.
3. $(0, \infty)$ içinde $x \to 0$ iken $f(x) \sim \sum a_n x^n$ olsun ve $f$ gerçek olsun. Neden bütün $a_n$'ler gerçektir?
:::

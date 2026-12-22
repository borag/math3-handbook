---
title: Bağlantılılığı kullanmak
source: content/N3-real-analysis/06-connectedness/06-mcon-uses.md
source_hash: "db357cbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağlantılılık topolojik bir özelliktir, bu yüzden iki uzayın homeomorf olmadığını göstermek için kullanılabilir. Bütün uzaya uygulandığında çok az uzayı birbirinden ayırt eder: $\mathbb{R}$, $\mathbb{R}^2$ ve çember hep bağlantılıdır. Bir noktası çıkarılmış uzaya uygulandığında çok daha fazlasını ayırt eder.

## Kesim noktaları

::: definition def:mcon-cut-point (Kesim noktası)
$X$ bağlantılı bir metrik uzay olsun. $X \setminus \{ p \}$ bağlantılı değilse $p \in X$ noktasına $X$'in **kesim noktası** (cut point) denir.
:::

::: lean def:mcon-cut-point
:::

::: proposition prop:mcon-cut-points (Homeomorfizmalar kesim noktalarını korur)
$h \colon X \to Y$ bir homeomorfizma olsun ve $p \in X$ alalım. O zaman $X \setminus \{ p \}$ ile $Y \setminus \{ h(p) \}$ homeomorftur ve aynı sayıda bileşenleri vardır. Özel olarak, $X$ bağlantılıysa $p$, ancak ve ancak $h(p)$, $Y$'nin bir kesim noktası ise $X$'in bir kesim noktasıdır.
:::

::: proof
$h$'nin $X \setminus \{ p \}$ üzerindeki kısıtlaması, $Y \setminus \{ h(p) \}$ üzerine sürekli ve birebir örten bir dönüşümdür. Tersi, $h^{-1}$'in kısıtlamasıdır ve o da süreklidir. Yani iki uzay homeomorftur. Bir $g$ homeomorfizması her $C$ bileşenini bir bileşenin üzerine gönderir: @thm:mcon-image gereğince $g(C)$ bağlantılıdır, bu yüzden bir $D$ bileşeninin içinde kalır. $g^{-1}(D)$ ise $C$'yi içeren bağlantılı bir kümedir, bu yüzden $C$'ye eşittir. Böylece $g$, iki uzayın bileşenleri arasında birebir örten bir dönüşüm verir.
:::

::: lean prop:mcon-cut-points
:::

$X \setminus \{ p \}$ uzayının bileşen sayısı, $p$ noktasının bir homeomorfizmanın koruduğu bir özelliğidir. Yani homeomorf iki uzayda, her $k$ için, çıkarıldığında $k$ bileşen bırakan noktaların sayısı aynıdır.

::: example ex:mcon-line-plane (Doğru ve düzlem)
$\mathbb{R}$ doğrusu ile $\mathbb{R}^2$ düzlemi homeomorf değildir. $\mathbb{R}$'nin her noktası bir kesim noktasıdır, çünkü $\mathbb{R} \setminus \{ p \}$ bir aralık değildir. Düzlemin ise kesim noktası yoktur. $x, y$, $\mathbb{R}^2 \setminus \{ p \}$ kümesinin noktaları olsun. $x$'ten $y$'ye giden doğru parçası $p$'yi içermiyorsa onları birleştirir. Aksi hâlde $x$ ve $y$'den geçen doğrunun dışında bir $z$ noktası alın. $x$'ten $z$'ye ve $z$'den $y$'ye giden doğru parçaları $p$'yi içermez ve birlikte $x$'i $y$'ye birleştirir. Yani $\mathbb{R}^2 \setminus \{ p \}$ yol bağlantılıdır ve @thm:mcon-path-connected gereğince bağlantılıdır. Aynı akıl yürütme her $n \ge 2$ için $\mathbb{R}^n$'de de işler.
:::

Bu akıl yürütme $\mathbb{R}^2$ ile $\mathbb{R}^3$'ü ayırt etmez, çünkü ikisinin de kesim noktası yoktur. Bunların homeomorf olmadığı Brouwer'in bir teoremidir ve ispatı cebirsel topolojinin araçlarını gerektirir.

::: example ex:mcon-intervals-circle (Aralıklar ve çember)
1. $[0, 1]$, $[0, 1)$ ve $(0, 1)$ aralıkları ikişer ikişer homeomorf değildir. $(0, 1)$'in her noktası bir kesim noktasıdır. $[0, 1)$ aralığında kesim noktası olmayan tek bir nokta vardır, $0$ noktası. $[0, 1]$ aralığında ise iki tane vardır, $0$ ve $1$ noktaları.
2. $S$ çemberinin kesim noktası yoktur. $p = (\cos s, \sin s)$ ise $S \setminus \{ p \}$, $(s, s + 2\pi)$ aralığının $t \mapsto (\cos t, \sin t)$ dönüşümü altındaki görüntüsüdür, bu yüzden bağlantılıdır. Birden fazla noktası olan her aralığın kesim noktaları vardır, bu yüzden $S$ hiçbir aralığa homeomorf değildir. Bu, @exr:mcont-circle-interval alıştırmasının sonucudur.
:::

## Alfabenin harfleri

Büyük harfleri, @fig:mcon-letters içindeki gibi, düzlemde doğru parçalarının ve yayların birleşimi olarak çizin. Bunlardan hangileri homeomorftur? Bu soruların çoğunu kesim noktaları yanıtlar.

::: example ex:mcon-letters (T, O ve X harfleri)
1. T harfinde, üç kolun birleştiği nokta çıkarılırsa üç bileşen kalır. Başka herhangi bir nokta çıkarılırsa en çok iki bileşen kalır.
2. O harfinde, yani çemberde, herhangi bir nokta çıkarılırsa tek bir bileşen kalır.
3. X harfinde, kesişim noktası çıkarılırsa dört bileşen kalır.

Yani T'nin üçüncü dereceden bir noktası, X'in dördüncü dereceden bir noktası vardır ve O'nun kesim noktası yoktur. @prop:mcon-cut-points gereğince bu üç harften hiçbir ikisi homeomorf değildir.
:::

::: figure fig:mcon-letters {fig=n3-mcon-letters width=0.7}
T, O ve X harfleri; çıkarılan nokta boş olarak gösterilmiştir. Renkler kalan bileşenleri işaretler: T için üç, O için bir, X için dört.
:::

@exr:mcon-letters alıştırmasında bütün alfabe aynı yolla sınıflandırılır. Bazı çiftler için kesim noktalarından fazlası gerekir. I ve S harfleri homeomorftur: her biri $[0, 1]$ aralığının sürekli bir birebir dönüşüm altındaki görüntüsüdür ve bu dönüşüm @thm:mcont-compact-bijection gereğince görüntüsü üzerine bir homeomorfizmadır. Yani ikisi de $[0, 1]$'e homeomorftur.

## Sabit noktalar ve sabit dönüşümler

Bağlantılılık, @cor:mcon-ivt aracılığıyla varlık sonuçları da verir.

::: example ex:mcon-fixed-point (Bir aralıkta sabit nokta)
$f \colon [0, 1] \to [0, 1]$ sürekli olsun. $g(x) = f(x) - x$ fonksiyonu süreklidir ve $g(0) = f(0) \ge 0$, $g(1) = f(1) - 1 \le 0$ olur. @cor:mcon-ivt gereğince $g(x) = 0$ olan bir $x$ vardır, yani $f(x) = x$. Bu, N1'deki @prop:fixed-point-interval önermesidir.
:::

Her sürekli $X \to X$ dönüşümünün bir sabit noktası varsa $X$ uzayının [sabit nokta özelliği]{.idx} vardır. Bu topolojik bir özelliktir. $h \colon X \to Y$ bir homeomorfizma ve $f \colon Y \to Y$ sürekli ise, $h^{-1} \circ f \circ h$ dönüşümünün bir $x$ sabit noktası vardır ve $h(x)$, $f$'nin bir sabit noktasıdır. Çemberin bu özelliği yoktur, çünkü $\pi$ açısıyla yapılan bir dönme her noktayı yerinden oynatır. Bu, çemberin ve $[0, 1]$ aralığının homeomorf olmadığının ikinci bir ispatıdır.

Son kullanım, bağlantılılığı tümüyle bağlantısızlıkla birleştirir.

::: proposition prop:mcon-constant (Tümüyle bağlantısız uzaylara sürekli dönüşümler)
$X$ bağlantılı, $Y$ tümüyle bağlantısız olsun. Her sürekli $f \colon X \to Y$ dönüşümü sabittir.
:::

::: proof
@thm:mcon-image gereğince $f(X)$ bağlantılıdır. $Y$'nin bağlantılı bir alt kümesi tek bir bileşenin içinde kalır ve bu bileşen bir noktadır. Yani $f(X)$ en çok bir noktadan oluşur.
:::

::: lean prop:mcon-constant
:::

Böylece yalnızca rasyonel değerler alan sürekli bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu sabittir, çünkü değerleri $\mathbb{Q}$'nun bağlantılı bir alt kümesini oluşturur. Aynısı bir aralıktan Cantor kümesine ya da $\mathbb{Q}_p$'ye giden sürekli dönüşümler için de geçerlidir.

::: check chk:mcon-uses
1. L harfinin hangi noktaları kesim noktasıdır? E harfinin, çıkarıldığında geriye üç bileşen bırakan kaç noktası vardır?
2. $L = ([0, 1) \times \{ 0 \}) \cup (\{ 0 \} \times [0, 1))$ olsun, yani kolları açık bir L. $L$, $(0, 1)$ aralığına homeomorf mudur? $[0, 1)$ aralığına homeomorf mudur?
3. $(0, 1)$ aralığının sabit nokta özelliği var mıdır? $\mathbb{R}$'nin var mıdır?
:::

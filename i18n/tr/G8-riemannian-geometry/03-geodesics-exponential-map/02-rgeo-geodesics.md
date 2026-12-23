---
title: "Jeodezikler ve akışları"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/02-rgeo-geodesics.md
source_hash: "17f00e1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$, Levi-Civita koneksiyonu $\nabla$ ve eğriler boyunca türevi $D_t$ olan bir Riemann manifoldu olsun.

::: definition def:rgeo-geodesic (Jeodezik)
Bir $I$ aralığı üzerinde pürüzsüz bir $\gamma \colon I \to M$ eğrisine, $I$ üzerinde $D_t \gamma' = 0$ ise **Riemann jeodeziği** (Riemannian geodesic) denir.
:::

Kısaca “jeodezik” deriz. @eq:lcc-along-chart gereğince, koordinatları $x^k(t)$ olan bir eğri ancak ve ancak şu denklemler sağlanıyorsa bir jeodeziktir:
$$ \ddot{x}^k + \Gamma^k_{ij}(x) \, \dot{x}^i \dot{x}^j = 0 \qquad (k = 1, \dots, n) . $$ {#eq:rgeo-geodesic}
$\mathbb{R}^3$'teki bir yüzey için bu, @def:geo-geodesic tanımıdır. Tanımdan üç olgu çıkar.

- *Sabit hız.* Koneksiyon metriktir, dolayısıyla $\frac{d}{dt} \langle \gamma', \gamma' \rangle = 2 \langle D_t \gamma', \gamma' \rangle = 0$'dır. Hızı $0$ olan bir jeodezik sabit bir eğridir.
- *Zaman değişimi.* $\gamma$ bir jeodezik ise $t \mapsto \gamma(at + b)$ de bir jeodeziktir, çünkü ikinci türevi $a^2 D_t \gamma' = 0$'dır. $\gamma$ sabit değilse başka hiçbir zaman değişimine izin yoktur: $c = \gamma \circ \tau$ için $D_t c' = \tau'' \gamma'(\tau)$ elde ederiz.
- *İzometriler.* Bir yerel izometri $D_t$ ile değişmelidir (@sec:lcc-levi-civita). Dolayısıyla jeodezikleri jeodeziklere götürür ve görüntüsü bir jeodezik olan bir eğri jeodeziktir.

::: example ex:rgeo-half-plane (Yarı düzlemde bir doğru)
$(dx^2 + dy^2)/y^2$ metriğiyle yarı düzlemde $\gamma(t) = (0, e^t)$ eğrisini alın. @eq:lcc-half-plane-gamma gereğince @eq:rgeo-geodesic denklemlerinin birincisi $\dot{x} = 0$ olduğu için sağlanır, ikincisi ise şudur:
$$ \ddot{y} - \frac{\dot{y}^2}{y} = e^t - \frac{e^{2t}}{e^t} = 0 . $$
Demek ki $\gamma$ bir jeodeziktir. Hızı $\dot{y}/y = 1$'dir. Dolayısıyla $1$ ile $2$ yükseklikleri arasındaki parçanın uzunluğu $\log 2$'dir ve doğru iki yönde de sonsuz uzundur.
:::

## Varlık ve akış

@eq:rgeo-geodesic denkleminin mertebesi ikidir. Onu, nokta ile hız vektörü için birlikte, birinci mertebeden bir denklem olarak yazarız. Bu ikili $TM$'nin bir noktasıdır, dolayısıyla jeodezikler $TM$ üzerindeki tek bir vektör alanının integral eğrileri olur.

::: theorem thm:rgeo-geodesic-flow (Jeodezik akış)
$M$ bir Riemann manifoldu olsun.

1. Her $v \in T_pM$ için, olabildiğince geniş bir $I_v$ açık aralığı üzerinde $\gamma_v(0) = p$ ve $\gamma_v'(0) = v$ koşullarını sağlayan yalnız bir $\gamma_v \colon I_v \to M$ jeodeziği vardır. $0$ çevresindeki bir aralık üzerinde aynı başlangıcı olan her jeodezik $\gamma_v$'nin bir kısıtlamasıdır.
2. $\{(t, v) : v \in TM, \, t \in I_v\}$ kümesi $\mathbb{R} \times TM$ içinde açıktır ve $(t, v) \mapsto \gamma_v'(t) \in TM$ bu küme üzerinde pürüzsüzdür. Bu, $TM$ üzerindeki pürüzsüz bir vektör alanının akışıdır.
3. $s, t \in \mathbb{R}$ için, iki taraftan biri tanımlı olduğunda $\gamma_{sv}(t) = \gamma_v(st)$'dir.
4. $M$ kompakt ise her $v$ için $I_v = \mathbb{R}$'dir.
:::

::: proof
$M$'nin bir $U$ haritası, $x$ noktasındaki $y^k \partial_k$ vektörü için $TU$ üzerinde $(x, y)$ koordinatlarını verir. $TU$ üzerinde şunu tanımlayın:
$$ Z = y^k \frac{\partial}{\partial x^k} - \Gamma^k_{ij}(x) \, y^i y^j \frac{\partial}{\partial y^k} . $$ {#eq:rgeo-geodesic-field}
Bir $(x(t), y(t))$ eğrisi ancak ve ancak $\dot{x} = y$ ve $\dot{y}^k = -\Gamma^k_{ij} y^i y^j$ ise $Z$'nin bir integral eğrisidir. Demek ki $Z$'nin integral eğrileri tam olarak $U$ içindeki $\gamma$ jeodezikleri için $\gamma'$ eğrileridir. Bu betimleme hiçbir harita kullanmaz. İki harita $Z$ ve $\tilde{Z}$ alanlarını versin ve $\gamma$, $\gamma'(0) = v$ olan bir jeodezik olsun. İki alan da $v$ noktasında, $TM$ içindeki $\gamma'$ eğrisinin hız vektörüdür. Dolayısıyla alanlar uyuşur ve $Z$, $TM$'nin tamamı üzerinde pürüzsüz bir alandır.

@thm:vff-fundamental-flows gereğince $Z$ alanının $\mathbb{R} \times TM$'nin bir açık kümesi üzerinde bir akışı vardır ve bu akış orada pürüzsüzdür. $v$'den başlayan integral eğrisi, en geniş açık aralık olan $I_v$ üzerinde tanımlıdır. $M$'ye izdüşümü $\gamma_v$'dir. Bu, 1 ve 2'yi ispatlar.

3 için: $t \mapsto \gamma_v(st)$ eğrisi, $0$ anındaki hız vektörü $sv$ olan bir jeodeziktir, dolayısıyla $\gamma_{sv}$'nin bir kısıtlamasıdır. $s \ne 0$ için öbür yönü elde etmek üzere bunu $sv$'ye ve $1/s$'ye uygulayın. $s = 0$ için iki taraf da her $t$ için $p$'dir.

4 için $r = |v|$ olsun. $r = 0$ ise jeodezik sabittir. $r > 0$ ise $M$ kompakt olduğundan $\{w \in TM : |w| = r\}$ kümesi kompakttır. Hız sabit olduğundan $\gamma_v'$ eğrisi bu kümede kalır. Kompakt bir kümede kalan bir integral eğrisi bütün zamanlar için tanımlıdır (@prop:vff-escape).
:::

2\. maddedeki akışa $M$'nin **jeodezik akış**ı (geodesic flow), $Z$'ye de jeodezik alanı denir. Jeodeziklerin hızı sabit olduğundan akış, $UM = \{v \in TM : |v| = 1\}$ birim teğet demetini kendisine götürür. $M$ kompakt değilse bir jeodezik sona erebilir. $\mathbb{R}^2$'nin metriğiyle açık birim diskte, $0$'dan $|v| = 1$ ile çıkan jeodezik $tv$'dir ve $I_v = (-1, 1)$'dir. Bölüm 6, her jeodeziğin bütün zamanlar için tanımlı olduğu manifoldları betimler.

## Model uzaylar

::: proposition prop:rgeo-model-geodesics (Model uzayların jeodezikleri)
$p \in M$ ve $|v| = 1$ olmak üzere $v \in T_pM$ olsun. $\gamma_v$ jeodeziği, verilen uzayda, şudur:
$$ p + tv \ \text{ uzay: } \mathbb{R}^n, \qquad \cos t \, p + \sin t \, v \ \text{ uzay: } S^n, \qquad \cosh t \, p + \sinh t \, v \ \text{ uzay: } \mathbb{H}^n , $$ {#eq:rgeo-models}
her $t \in \mathbb{R}$ için. Burada $S^n \subset \mathbb{R}^{n+1}$ birim küre, $\mathbb{H}^n \subset \mathbb{R}^{n,1}$ ise @def:rmet-hyperbolic-space tanımındaki hiperboloittir. Demek ki $S^n$'nin ve $\mathbb{H}^n$'nin jeodezikleri, $0$'dan geçen düzlemlerle alınan kesitlerde ilerler.
:::

::: proof
$\mathbb{R}^n$'de bütün $\Gamma^k_{ij}$'ler $0$'dır ve $\ddot{x} = 0$ denkleminin çözümleri $p + tv$'dir. Öbür iki uzay için bir yansıma kullanırız. $\langle \cdot, \cdot \rangle_*$, $\mathbb{R}^{n+1}$'in iç çarpımı ya da $\mathbb{R}^{n,1}$'in Lorentz formu olsun. $P$, $p$ ile $v$'nin gerdiği düzlem olsun. $\langle p, p \rangle_* = \pm 1$, $\langle v, v \rangle_* = 1$ ve $\langle p, v \rangle_* = 0$ olduğundan form $P$ üzerinde yozlaşmamıştır. Dolayısıyla $P$ üzerinde $A = 1$ ve $P$'nin ortogonal tümleyeni üzerinde $A = -1$ olan bir $A$ doğrusal dönüşümü vardır. Bu dönüşüm formu korur ve $p$'yi sabit bırakır. Dolayısıyla $S^n$'yi, ya da $\mathbb{H}^n$ kanadını, kendisine götürür ve orada bir izometridir.

$A \circ \gamma_v$ eğrisi, başlangıcı $Av = v$ olan bir jeodeziktir. Teklik gereğince $A \gamma_v(t) = \gamma_v(t)$'dir, dolayısıyla $\gamma_v$, $P$ içinde kalır. $\gamma_v = a p + b v$ yazın. $S^n$ üzerinde $a(0) = 1$, $b(0) = 0$ ve $b'(0) = 1$ ile birlikte $a^2 + b^2 = 1$ ve $a'^2 + b'^2 = 1$'dir. Dolayısıyla $a = \cos t$ ve $b = \sin t$'dir. $\mathbb{H}^n$ üzerinde $a^2 - b^2 = 1$, $a > 0$ ve $b'^2 - a'^2 = 1$'dir. $b = \sinh \tau(t)$ ve $a = \cosh \tau(t)$ koyun. O zaman $\tau'^2 = 1$, dolayısıyla $\tau = t$'dir. Bu, formülleri $t \in I_v$ için ispatlar. @eq:rgeo-models içindeki eğriler, başka bir noktalarından başladığınızda da aynı biçimdedir, dolayısıyla her $t$ için jeodeziktir.
:::

Yarı düzlemde bu eğriler, düşey doğrular ve merkezi $y = 0$ ekseni üzerinde olan yarım çemberlerdir (@thm:ccs-hyperbolic-geodesics).

::: example ex:rgeo-torus-line (Düz simit üzerinde doğrular)
$\mathbb{R}^2 \to T = \mathbb{R}^2/\mathbb{Z}^2$ izdüşümü bir yerel izometridir. Dolayısıyla kare simidin jeodezikleri düz doğruların görüntüleridir. Eğimi $m$ olan $t \mapsto (t, mt)$ doğrusunu ele alalım. Bu doğru ancak ve ancak bir $t > 0$ için $t \in \mathbb{Z}$ ve $mt \in \mathbb{Z}$ ise, yani $m$ rasyonel ise başlangıcına geri döner. En sade hâliyle yazılmış, $b > 0$ olan $m = a/b$ için bu türden ilk an $t = b$'dir ve uzunluk $\sqrt{a^2 + b^2}$'dir. Düşey bir doğru da kapanır.

$m$ irrasyonel ise doğru $T$ içinde yoğundur. $x = 0$ çemberini, $k \in \mathbb{Z}$ için, $1$ modülünde $km$ yüksekliklerinde keser ve bunların hepsi farklıdır. Bunlardan $N + 1$ tanesi arasında, uzaklıkları en çok $1/N$ olan ikisi vardır. Dolayısıyla bir $j \ne 0$ için $jm$ sayısının bir tam sayıya uzaklığı $\delta$'dır ve $0 < \delta \le 1/N$'dir. O zaman $jm$'nin katları, çemberin her noktasına $1/N$'den uzak olmayacak biçimde yaklaşır. Demek ki yükseklikler yoğundur ve çemberi doğru boyunca hareket ettirdiğinizde $T$'nin tamamını elde edersiniz. @fig:rgeo-torus-line iki durumu da gösteriyor.
:::

::: figure fig:rgeo-torus-line {fig=g8-rgeo-torus-line width=0.9}
Karşılıklı kenarları yapıştırılmış $[0, 1]^2$ karesinde çizilmiş, kare simit üzerindeki jeodezikler. (a) Eğim $\frac23$. Jeodezik kareyi üç kez geçtikten sonra kapanır; uzunluğu $\sqrt{13} = 3.606$'dır. (b) Eğim $\frac{\sqrt5 - 1}{2} = 0.618\dots$, karenin ilk $25$ geçilişi. Hiçbir zaman kapanmaz ve daha uzun parçalar kareyi gittikçe daha yoğun doldurur.
:::

::: pitfall pit:rgeo-parameter (Bir jeodezik, zamanı olan bir eğridir)
“Yarım çember yarı düzlemin bir jeodeziğidir” sözü, “yarım çember, sabit hızla, bir jeodeziktir” sözünün kısaltmasıdır. Başka türden bir parametreyle eğri aynı kümeden geçer, ama @eq:rgeo-geodesic denklemini sağlamaz. @exr:rgeo-reparametrize, hangi denklemin her parametreye izin verdiğini söyler.
:::

::: check chk:rgeo-geodesics
1. $e^{2x} dx^2$ metriğiyle $\mathbb{R}$'nin bütün jeodeziklerini verin. Bunlar hangi zamanlar için tanımlıdır?
2. $\gamma$, $\gamma(0) = \gamma(1)$ olan bir jeodezik olsun. Kapalı olmak zorunda mıdır, yani her $t$ için $\gamma(t + 1) = \gamma(t)$ midir?
3. $\gamma_v$, $(-1, 6)$ üzerinde tanımlı ise $\gamma_{3v}$ hangi zaman aralığı üzerinde tanımlıdır?
:::

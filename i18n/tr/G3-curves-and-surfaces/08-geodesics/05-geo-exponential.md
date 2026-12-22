---
title: Üstel dönüşüm
source: content/G3-curves-and-surfaces/08-geodesics/05-geo-exponential.md
source_hash: "c126121a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{p}$ noktasından jeodezikler her yöne doğru çıkar. Bunların her birini $1$ süresince izlersek, $\mathbf{p}$ noktasındaki teğet düzlemden yüzeye giden bir dönüşüm elde ederiz. $\mathbf{0}$ yakınında bu dönüşüm bir difeomorfizmadır ve $\mathbf{p}$ merkezli koordinatlar verir. Bu koordinatlarda radyal jeodezikler koordinat çizgileridir. Bu koordinatlarda birinci temel form olabilecek en yalın biçimdedir.

## Tanım

::: definition def:geo-exponential-map (Üstel dönüşüm)
$\mathbf{p} \in S$ olsun. $\boldsymbol{\gamma}_{\mathbf{w}}(0) = \mathbf{p}$ ve $\boldsymbol{\gamma}_{\mathbf{w}}'(0) = \mathbf{w}$ koşullarını sağlayan $\boldsymbol{\gamma}_{\mathbf{w}}$ jeodeziğinin $[0, 1]$ üzerinde tanımlı olduğu her $\mathbf{w} \in T_{\mathbf{p}}S$ için $\mathbf{p}$ noktasındaki **üstel dönüşüm** (exponential map) şöyle tanımlanır:
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1) . $$ {#eq:geo-exp}
:::

::: lean def:geo-exponential-map
:::

@thm:geo-existence teoreminin 4. maddesine göre $\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{t\mathbf{w}}(1) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$ olur. Yani $\mathbf{0}$ ile $\mathbf{w}$ arasındaki doğru parçasının görüntüsü, $\mathbf{p}$ noktasından $\mathbf{w}$ başlangıç hızıyla çıkan jeodeziğin $1$ zamanına kadar olan parçasıdır. Jeodeziğin hızı sabit ve $\lVert \mathbf{w} \rVert$ olduğu için bu parçanın uzunluğu $\lVert \mathbf{w} \rVert$'dir. Dönüşüm, teğet düzlemi radyal doğruları germeden yüzeyin üzerine yatırır.

Dönüşüm, $\mathbf{0}$ çevresindeki bir yuvar üzerinde tanımlıdır. $V$, $\delta$ ve $\varepsilon$, $\mathbf{p}$ noktası için @thm:geo-existence teoreminin 3. maddesindeki gibi olsun. $\lVert \mathbf{w} \rVert < \delta\varepsilon/2$ ise $\mathbf{w} = (\varepsilon/2)\,\mathbf{w}_1$ yazılır, burada $\lVert \mathbf{w}_1 \rVert < \delta$'dır. Bu durumda $\boldsymbol{\gamma}_{\mathbf{w}}(t) = \boldsymbol{\gamma}_{\mathbf{w}_1}(\varepsilon t/2)$ ifadesi $\lvert t \rvert < 2$ için tanımlıdır. Böylece $\exp_{\mathbf{p}}$, $T_{\mathbf{p}}S$ içindeki $B_{\delta\varepsilon/2}(\mathbf{0})$ yuvarı üzerinde tanımlıdır ve madde 3'e göre orada pürüzsüzdür. Düzlemde $\exp_{\mathbf{p}}(\mathbf{w}) = \mathbf{p} + \mathbf{w}$ eşitliği bütün $T_{\mathbf{p}}S$ üzerinde geçerlidir. Birim kürede @prop:geo-sphere, $\mathbf{w} \ne \mathbf{0}$ için şunu verir:
$$ \exp_{\mathbf{p}}(\mathbf{w}) = \cos\lVert \mathbf{w} \rVert\,\mathbf{p} + \sin\lVert \mathbf{w} \rVert\,\frac{\mathbf{w}}{\lVert \mathbf{w} \rVert} . $$ {#eq:geo-exp-sphere}
Bu dönüşüm bütün $T_{\mathbf{p}}S^2$ üzerinde tanımlıdır. Yarıçapı $\pi$ olan açık yuvarı, $-\mathbf{p}$ noktası çıkarılmış küreye birebir örten biçimde gönderir ve $\lVert \mathbf{w} \rVert = \pi$ çemberinin tamamını $-\mathbf{p}$ noktasına gönderir.

::: theorem thm:geo-exp-diffeo (Üstel dönüşüm bir yerel difeomorfizmadır)
$\exp_{\mathbf{p}}$ dönüşümünün $\mathbf{0}$ noktasındaki diferansiyeli $T_{\mathbf{p}}S$ uzayının birim dönüşümüdür. Öyle bir $\varepsilon > 0$ vardır ki $\exp_{\mathbf{p}}$, $T_{\mathbf{p}}S$ içindeki $B_\varepsilon(\mathbf{0})$ yuvarını $S$ içindeki bir açık kümeye difeomorf olarak gönderir.
:::

::: proof
$\mathbf{w} \in T_{\mathbf{p}}S$ için $t \mapsto t\mathbf{w}$ eğrisinin $t = 0$ anındaki hızı $\mathbf{w}$'dir. Bu eğrinin görüntüsü olan $\exp_{\mathbf{p}}(t\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(t)$ eğrisinin hızı da $\mathbf{w}$'dir. Yani $d(\exp_{\mathbf{p}})_{\mathbf{0}}(\mathbf{w}) = \mathbf{w}$ olur. $T_{\mathbf{p}}S$ düzlemi regüler bir yüzeydir ve birim dönüşüm bir izomorfizmadır. Yüzeyler için ters fonksiyon teoremine (@thm:rsf-inverse-function) göre $\exp_{\mathbf{p}}$, $\mathbf{0}$ noktasını içeren bir $W$ açık kümesini $S$ içindeki bir açık kümeye difeomorf olarak gönderir. $B_\varepsilon(\mathbf{0}) \subseteq W$ olacak biçimde $\varepsilon$ seçin. Soyut yüzey için haritada N2'nin ters fonksiyon teoremini kullanın.
:::

## Normal komşuluklar ve kutupsal koordinatlar

::: definition def:geo-normal-neighbourhood (Normal komşuluk ve jeodezik çember)
$\exp_{\mathbf{p}}$, $B_\varepsilon(\mathbf{0})$ yuvarını bir $V$ açık kümesine difeomorf olarak gönderiyorsa $V$ kümesine $\mathbf{p}$ noktasının $\varepsilon$ yarıçaplı bir **normal komşuluk** (normal neighbourhood) denir. $0 < r < \varepsilon$ için $\lVert \mathbf{w} \rVert = r$ çemberinin görüntüsüne $\mathbf{p}$ çevresindeki $r$ yarıçaplı **jeodezik çember** (geodesic circle) denir. $\lVert \mathbf{v} \rVert = 1$ ve $0 \le t < \varepsilon$ olmak üzere $t \mapsto \exp_{\mathbf{p}}(t\mathbf{v})$ eğrilerine ise **radyal jeodezikler** (radial geodesics) denir.
:::

Kürede her $\varepsilon \le \pi$ bir normal komşuluk verir ve kuzey kutbu çevresindeki jeodezik çemberler enlem çemberleridir. @prop:geo-cylinder içindeki silindirde $\exp_{\mathbf{p}}$, düzlemin bir ötelenmesinden sonra açma dönüşümüdür. Bu dönüşüm $B_\varepsilon(\mathbf{0})$ üzerinde ancak ve ancak yuvardaki hiçbir iki noktanın farkı $(2\pi, 0)$ değilse, yani $\varepsilon \le \pi$ ise birebirdir. Silindirde $\mathbf{p}$ çevresinde yarıçapı $r > \pi$ olan bir jeodezik çember kendi üzerine biner.

Teğet düzlemdeki kutupsal koordinatlar, normal komşulukta koordinatlar verir. $\mathbf{e}_1$, $\mathbf{e}_2$, $T_{\mathbf{p}}S$ uzayının ortonormal bir tabanı olsun.

::: definition def:geo-polar-coordinates (Jeodezik kutupsal koordinatlar)
$V$, $\mathbf{p}$ noktasının $\varepsilon$ yarıçaplı bir normal komşuluğu olsun. $\mathbf{p}$ çevresindeki **jeodezik kutupsal koordinatlar** (geodesic polar coordinates) şu denklemle verilir:
$$ \mathbf{x}(\rho, \theta) = \exp_{\mathbf{p}}(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$ {#eq:geo-polar}
$0 < \rho < \varepsilon$, $\theta_0 < \theta < \theta_0 + 2\pi$ kümelerinin her biri üzerinde $\mathbf{x}$ bir haritadır. Görüntüsü, $V$ kümesinden $\mathbf{p}$ noktasının ve $\theta_0$ yönündeki radyal jeodeziğin çıkarılmasıyla elde edilen kümedir.
:::

Harita olma özelliği şu nedenle geçerlidir: $\mathbf{x}$, düzlemin, bu kümeyi bir yarıçapı çıkarılmış $B_\varepsilon(\mathbf{0})$ yuvarı üzerine difeomorf olarak gönderen kutupsal koordinatlarının, $\exp_{\mathbf{p}}$ difeomorfizmasıyla bileşkesidir. $\rho$-çizgileri birim hızlı radyal jeodeziklerdir, $\theta$-çizgileri ise jeodezik çemberlerdir. Düzlemin kutupsal koordinatları $\mathbf{0}$ noktasında bozulduğu için $\mathbf{p}$ noktasının kendisi görüntüde yer almaz.

Sıradaki teoreme **Gauss lemması** (lemma of Gauss) denir. Bu teorem, radyal jeodeziklerin jeodezik çemberleri dik açıyla kestiğini söyler. @fig:geo-gauss-lemma içindeki resim bunu, çemberlerin uzayda yuvarlak olmadığı bir eyer üzerinde gösterir.

::: theorem thm:geo-gauss-lemma (Gauss lemması)
Jeodezik kutupsal koordinatlarda $E = 1$ ve $F = 0$ olur, dolayısıyla birinci temel form şudur:
$$ ds^2 = d\rho^2 + G(\rho, \theta)\,d\theta^2 . $$ {#eq:geo-polar-metric}
:::

::: proof
Sabit bir $\theta$ için $\rho \mapsto \mathbf{x}(\rho, \theta)$ eğrisi, başlangıç hızı $\cos\theta\,\mathbf{e}_1 + \sin\theta\,\mathbf{e}_2$ birim vektörü olan jeodeziktir. Bu yüzden $E = \langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = 1$ olur ve $\mathbf{x}_{\rho\rho}$, $S$'ye normaldir. O zaman
$$ F_\rho = \langle \mathbf{x}_{\rho\rho}, \mathbf{x}_\theta \rangle + \langle \mathbf{x}_\rho, \mathbf{x}_{\theta\rho} \rangle = 0 + \tfrac12\,\frac{\partial}{\partial\theta}\langle \mathbf{x}_\rho, \mathbf{x}_\rho \rangle = \tfrac12\,E_\theta = 0 . $$
Yani $F$, $\rho$'ya bağlı değildir. Şimdi $\theta$ sabitken $\rho \to 0$ olsun. Zincir kuralına göre $\mathbf{x}_\theta = d(\exp_{\mathbf{p}})_{\mathbf{w}}\big(\rho(-\sin\theta\,\mathbf{e}_1 + \cos\theta\,\mathbf{e}_2)\big)$ olur, burada $\mathbf{w} = \rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$'dir. Diferansiyel $\mathbf{w}$'ye göre süreklidir, dolayısıyla $\mathbf{0}$ yakınında sınırlıdır ve $\mathbf{x}_\theta \to \mathbf{0}$ olur. $\lVert \mathbf{x}_\rho \rVert = 1$ olduğundan $F = \langle \mathbf{x}_\rho, \mathbf{x}_\theta \rangle \to 0$ bulunur. Yalnızca $\theta$'ya bağlı ve limiti $0$ olan bir fonksiyon $0$'dır.
:::

Soyut bir yüzeyde aynı ispat, @eq:geo-covariant-rules ve $\Gamma^k_{ij} = \Gamma^k_{ji}$ simetrisi kullanılarak kovaryant türevlerle yürür.

::: figure fig:geo-gauss-lemma {fig=g3-geo-gauss-lemma width=0.75}
$z = 0.4(x^2 - y^2)$ eyerinde orijin çevresindeki jeodezik kutupsal koordinatlar: uzunluğu $1.5$ olan on altı radyal jeodezik ve yarıçapları $0.5$, $1.0$ ve $1.5$ olan jeodezik çemberler. @thm:geo-gauss-lemma teoreminin söylediği gibi bunlar dik açıyla kesişir, oysa çemberler uzayda inip çıkar. Bilgisayar jeodezikleri @alg:geo-integrate ile buldu ve dik açıları $10^{-6}$ duyarlıkla kontrol etti.
:::

$G$ fonksiyonu, $\mathbf{p}$ yakınındaki yüzey hakkındaki bütün bilgiyi taşır. $r$ yarıçaplı jeodezik çemberin uzunluğu şudur:
$$ C(r) = \int_0^{2\pi} \sqrt{G(r, \theta)}\,d\theta , $$ {#eq:geo-circle-length}
Ayrıca @sec:geo-polar-curvature, $\sqrt{G}$ fonksiyonunun $\rho$'ya göre, katsayısı Gauss eğriliği olan bir diferansiyel denklemi sağladığını gösterir. Kürede, kuzey kutbu çevresinde, $\rho$, bir meridyen boyunca kutba olan $\pi/2 - v$ uzaklığıdır ve $\theta$ boylamdır, dolayısıyla $\sqrt{G} = \sin\rho$ ve $C(r) = 2\pi\sin r$ olur.

::: check chk:geo-exponential
1. Düzlem için $\exp_{\mathbf{p}}$ nedir ve jeodezik kutupsal koordinatlar nelerdir?
2. Birim kürede $\mathbf{p} = (0, 0, 1)$ ve $\mathbf{w} = (\pi/2, 0, 0)$ için, ayrıca $\mathbf{w} = (2\pi, 0, 0)$ için $\exp_{\mathbf{p}}(\mathbf{w})$ değerini bulun.
3. Silindirde $\mathbf{p}$ noktası ile karşı tarafta aynı yükseklikteki $\mathbf{q}$ noktası, çember boyunca $\pi$ uzaklıktadır. $\mathbf{q}$ noktasına, $\mathbf{p}$ noktasından çıkan uzunluğu $\pi$ olan kaç radyal jeodezikle ulaşılır?
:::

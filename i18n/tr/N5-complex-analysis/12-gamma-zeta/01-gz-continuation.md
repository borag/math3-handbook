---
title: Analitik devam
source: content/N5-complex-analysis/12-gamma-zeta/01-gz-continuation.md
source_hash: "f1901842"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir holomorf fonksiyon çoğu zaman, düzlemin yalnızca bir kısmında anlamı olan bir formülle verilir. Kuvvet serisi ya da integral buna örnektir. Bu kısımda böyle bir fonksiyonun adım adım nasıl genişletildiği ve her adımın en fazla bir sonuç vermesinin nedeni anlatılır.

## Fonksiyon elemanları

::: definition def:gz-function-element (Fonksiyon elemanı)
$D$ bir açık disk ve $f$, $D$ üzerinde holomorf olmak üzere $(f, D)$ ikilisine **fonksiyon elemanı** (function element) denir. $D \cap E \ne \emptyset$ ise ve $D \cap E$ üzerinde $f = g$ ise $(g, E)$ fonksiyon elemanına, $(f, D)$ elemanının bir **doğrudan analitik devam**ı (direct analytic continuation) denir.
:::

::: lean def:gz-function-element
:::

İki diskin kesişimi dışbükeydir, bu yüzden bağlantılıdır. [[identity-theorem]] (@thm:cif-identity) gereğince, $E$ diski ile $f$'nin $D \cap E$ içindeki küçük bir disk üzerindeki değerleri $g$'yi belirler. Dolayısıyla verilen bir $E$ için en fazla bir doğrudan devam vardır. Bu bağıntı simetriktir ama geçişken değildir: $(g, E)$, $(f, D)$ elemanını ve $(h, F)$, $(g, E)$ elemanını devam ettirebilir, buna karşın $D \cap F$ üzerinde $f \ne h$ olabilir. @ex:gz-log-chain örneğinde, logaritmanın doğrudan devamlarından oluşan bir zincir ilk diskine yeni değerlerle geri döner.

::: example ex:gz-geometric (Geometrik seri)
$f(z) = \sum_{n \ge 0} z^n$ serisinin yakınsaklık diski $D(0, 1)$ ve toplamı $\frac{1}{1 - z}$'dir. $b = -\frac12$ noktasında $\frac{1}{1 - z}$ ifadesinin açılımı şudur:
$$ \frac{1}{1 - z} = \frac{1}{\frac32 - (z + \frac12)} = \sum_{n \ge 0} \Big( \frac23 \Big)^{n+1} \Big( z + \frac12 \Big)^n , $$
ve bu serinin yarıçapı $\frac32$'dir. Böylece, $g$ bu yeni seri olmak üzere $(g, D(-\frac12, \frac32))$, $(f, D(0, 1))$ elemanının bir doğrudan devamıdır ve yeni disk $-2$'ye kadar uzanır. @thm:cps-recentering gereğince, $f$'nin $b$ merkezli serisi her zaman $D(b, 1 - |b|)$ üzerinde yakınsar. Bu serinin yarıçapı, $b$'den en yakın tekil noktaya olan uzaklıktır. Burada bu uzaklık $1$'dir, bu yüzden yarıçap $1 - |b|$'den büyük olabilir.
:::

Bu tür adımlardan oluşan bir zincir, $f$'yi daha büyük bir kümeye genişletir. Her adım, son elemanın serisini yeni bir merkezde kullanır ve yakınsaklık diski, fonksiyonun holomorf olamayacağı en yakın noktaya kadar gider.

## Bir yol boyunca devam

::: definition def:gz-continuation-path (Bir yol boyunca devam)
$\gamma \colon [0, 1] \to \mathbb{C}$ bir [[path]] olsun. $0 = s_0 < s_1 < \dots < s_n = 1$ noktalarıyla verilen $(f_0, D_0), \dots, (f_n, D_n)$ sonlu fonksiyon elemanı dizisi için şunlar sağlanıyorsa, bu diziye $\gamma$ için **bir yol boyunca analitik devam** (analytic continuation along a path) denir:

1. $j < n$ için $\gamma([s_j, s_{j+1}]) \subseteq D_j$ ve $\gamma(1) \in D_n$;
2. $j < n$ için $(f_{j+1}, D_{j+1})$, $(f_j, D_j)$ elemanının bir doğrudan devamıdır.

$(f_n, D_n)$ elemanının, $(f_0, D_0)$ elemanından $\gamma$ boyunca devamla elde edildiğini söyleriz.
:::

::: lean def:gz-continuation-path
:::

$\gamma(s_{j+1})$ noktası hem $D_j$ içinde hem $D_{j+1}$ içinde bulunur, bu yüzden iki disk kesişir. @fig:gz-chain içindeki resim bir zinciri gösteriyor. Burada her eleman bir kuvvet serisidir ve her disk, merkezindeki serinin yakınsaklık diskinin içinde yer alır.

::: figure fig:gz-chain {fig=n5-gz-chain width=0.55}
$z_0 = 0$ noktasından $z_5 = 4$ noktasına giden $\gamma(s) = 4s + 1.2 i \sin(\pi s)$ yolu boyunca $D_0, \dots, D_5$ disklerinden oluşan bir zincir. Merkezler $z_j = \gamma(j/5)$ noktalarıdır. Çarpılar fonksiyonun tekil noktalarıdır. Her diskin yarıçapı, en yakın çarpıya ulaşan yarıçapın $0.9$ katıdır, yolun $z_j$'den $z_{j+1}$'e giden her parçası $D_j$ içinde yer alır ve her $z_{j+1}$ merkezi $D_j$ içindedir.
:::

## Teklik

Aynı yol boyunca iki zincir farklı diskler ve farklı $s_j$ noktaları kullanabilir. Sıradaki teorem, son sonucun bu seçimlere bağlı olmadığını söyler.

::: theorem thm:gz-uniqueness (Yol boyunca devamın tekliği) {lean="none: needs a common subdivision of two continuations along a path; the proof is long"}
$s_j$ noktalarıyla $(f_0, D_0), \dots, (f_n, D_n)$ ve $t_k$ noktalarıyla $(g_0, E_0), \dots, (g_m, E_m)$, aynı $\gamma$ yolu boyunca iki devam olsun. $\gamma(0)$ yakınında $f_0 = g_0$ ise $D_n \cap E_m$ üzerinde $f_n = g_m$ olur.
:::

::: proof
$j < n$ için $I_j = [s_j, s_{j+1}]$ ve $I_n = \{1\}$ olsun, $J_k$'yi de $t_k$ noktalarından aynı biçimde tanımlayalım. Şu iddiayı $j + k$ üzerinden tümevarımla ispatlarız: $I_j \cap J_k \ne \emptyset$ ise $D_j \cap E_k$ üzerinde $f_j = g_k$ olur. Bu küme dışbükeydir ve yolun bir noktasını içerir, dolayısıyla bir bölgedir. Özdeşlik teoremi gereğince, içindeki küçük bir disk üzerinde $f_j = g_k$ olduğunu göstermek yeterlidir.

$j + k = 0$ için bu, varsayımın kendisidir. $I_j \cap J_k \ne \emptyset$ olmak üzere $j + k > 0$ olsun ve $s_j \ge t_k$ varsayalım. Diğer durum, rollerin yer değiştirmesiyle aynı biçimde ele alınır. O zaman $j \ge 1$ ve $s_j \in J_k$ olur, bu yüzden $s_j$'de biten $I_{j-1}$ aralığı $J_k$ ile kesişir. Tümevarım hipotezi gereğince $D_{j-1} \cap E_k$ üzerinde $f_{j-1} = g_k$ olur. $p = \gamma(s_j)$ noktası $D_{j-1}$, $D_j$ ve $E_k$ içindedir. Bu üç kümenin hepsinde yer alan, $p$ çevresindeki küçük bir disk üzerinde $f_j = f_{j-1} = g_k$ olur. Böylece $D_j \cap E_k$ üzerinde $f_j = g_k$ olur.

Sonda $I_n = J_m = \{1\}$ olur ve iddia $D_n \cap E_m$ üzerinde $f_n = g_m$ sonucunu verir.
:::

Yani son eleman, $\gamma(1)$ yakınında başlangıç elemanı ve yol tarafından belirlenir. Mathlib'de burada kullanılan özdeşlik teoremi `AnalyticOnNhd.eqOn_of_preconnected_of_eventuallyEq` teoremidir.

::: example ex:gz-log-chain (Çember boyunca logaritma)
$j = 0, \dots, 8$ için $D_j = D(e^{2\pi i j/8}, 1)$ olsun ve $f_0$, $D_0$ üzerinde esas logaritma olsun (@def:cps-principal-log). Hiçbir $D_j$, $0$'ı içermez, bu yüzden her $D_j$ üzerinde $\log z$'nin bir dalı vardır. $f_{j+1}$'i, $D_j \cap D_{j+1}$ üzerinde $f_j$'ye eşit olan dal olarak seçin. $\gamma(s) = e^{2\pi i s}$ ve $s_j = j/8$ ile bu, $\gamma$ boyunca bir devamdır, çünkü $\frac{\pi}{4}$ açılı her yay, ilk noktasından en fazla $2 \sin \frac{\pi}{8} < 1$ uzaklıkta kalır. Her adım merkezdeki değere $\frac{\pi i}{4}$ ekler, bu yüzden $f_8(1) = 2\pi i$ olur. $D_0$ ve $D_8$ diskleri eşittir ama $f_8 = f_0 + 2\pi i$'dir. Demek ki kapalı bir yol boyunca devam, yeni değerlerle geri dönebilir.
:::

::: check chk:gz-continuation
1. $\frac{1}{1 - z}$ fonksiyonunun $b = \frac{i}{2}$ çevresindeki serisinin yarıçapını bulun.
2. $(\operatorname{Log}(z), D(-1 + i, 1))$, $(\operatorname{Log}(z), D(-1 - i, 1))$ elemanının bir doğrudan devamı mıdır? Açıklayın.
3. $D(0, 1)$ üzerinde $f(z) = \sum_{n \ge 1} \frac{z^n}{n}$ olsun. $f$, $z$'nin hangi fonksiyonudur ve $f$'nin her devamı hangi noktada durur?
:::

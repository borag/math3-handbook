---
title: Açının üçe bölünmesi
source: content/A5-galois-theory/03-ruler-compass/04-rcc-trisect.md
source_hash: "d3ede9e9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $\theta$ açısı üç noktayla verilir: 0 köşesi, bir kenar üzerindeki 1 noktası ve öbür kenar üzerindeki $e^{i\theta}$ noktası. $e^{i\theta}$ çizilebilir bir sayı olduğunda açı çizilebilirdir. $e^{i\theta} = \cos\theta + i\sin\theta$ ve $\sin\theta = \pm\sqrt{1 - \cos^2\theta}$ olduğundan, bu ancak ve ancak $\cos\theta$ çizilebilir ise gerçekleşir (@prop:rcc-coordinates).

## Üç kat açı formülü

$(\cos\theta + i\sin\theta)^3 = \cos 3\theta + i\sin 3\theta$ ifadesini açın ve gerçek kısımları alın. $c = \cos\theta$ ve $\sin^2\theta = 1 - c^2$ ile şunu buluruz:
$$ \cos 3\theta = c^3 - 3c\sin^2\theta = 4c^3 - 3c . $$ {#eq:rcc-triple}
Yani $3\theta$ açısını üçe bölmek, $4c^3 - 3c = \cos 3\theta$ kübik denklemini $c = \cos\theta$ için çözmek demektir. $3\theta = 90^\circ$ için kübik denklem $4c^3 - 3c = 0$ olur ve kökü $c = \cos 30^\circ = \sqrt 3/2$'dir. $3\theta = 60^\circ$ için denklem $4c^3 - 3c = \frac12$ olur.

::: proposition prop:rcc-cos20 (20 derecenin kosinüsü)
$x = 2\cos 20^\circ$ sayısı $x^3 - 3x - 1$ polinomunun bir köküdür ve bu polinom $\mathbb{Q}$ üzerinde indirgenemezdir. Bu yüzden $\cos 20^\circ$ sayısının $\mathbb{Q}$ üzerindeki derecesi 3'tür.
:::

::: proof
@eq:rcc-triple içinde $\theta = 20^\circ$ alın: $4c^3 - 3c = \cos 60^\circ = \frac12$. 2 ile çarpın ve $x = 2c$ yazın. O zaman $x^3 - 3x - 1 = 0$ olur. Bu monik polinomun bir rasyonel kökü, 1'i bölen bir tam sayı olurdu. Ama $1 - 3 - 1 = -3$ ve $-1 + 3 - 1 = 1$ olduğundan böyle bir kök yoktur ve kübik polinom @thm:irrt-degree-three gereğince indirgenemezdir. $\mathbb{Q}(\cos 20^\circ) = \mathbb{Q}(x)$ olduğundan ikisinin de derecesi 3'tür.
:::

::: lean prop:rcc-cos20
:::

$x^3 - 3x - 1$ polinomunun üç kökü $2\cos 20^\circ$, $2\cos 140^\circ$ ve $2\cos 260^\circ$'dir, çünkü bu açıların her birinin üç katı, $360^\circ$'nin bir katı kadar farkla $60^\circ$'dir. @fig:rcc-trisect içindeki resim açıyı ve kübik polinomu gösterir.

::: figure fig:rcc-trisect {fig=a5-rcc-trisect width=0.95}
Solda: 0 noktasında $60^\circ$'lik açı ve birim çember üzerindeki $e^{i\pi/3}$ noktası; üçte biri olan $20^\circ$ ve $e^{i\pi/9}$ noktası. Sağda: $x^3 - 3x - 1$ grafiği ve üç gerçek kökü $2\cos 20^\circ \approx 1.879$, $2\cos 140^\circ \approx -1.532$ ve $2\cos 260^\circ \approx -0.347$. Hiçbiri rasyonel değildir, bu yüzden hepsinin derecesi 3'tür.
:::

::: theorem thm:rcc-trisection (60 derecelik açı üçe bölünemez) {lean="none: the proof rests on the link between the steps of ruler and compass and quadratic extensions, which is long and left to a later pass"}
$60^\circ$'lik açı çizilebilirdir ama $20^\circ$'lik açı çizilebilir değildir. Bu yüzden cetvel ve pergelle yapılan ve her açıyı üçe bölen bir çizim yoktur.
:::

::: proof
$e^{i\pi/3} = \frac12 + \frac{\sqrt 3}{2}i$ noktası çizilebilirdir. Bu nokta, 0'dan 1'e giden doğru parçası üzerindeki eşkenar üçgenin üçüncü köşesidir. $20^\circ$'lik açı çizilebilir olsaydı $\cos 20^\circ$ çizilebilir olurdu ve @thm:rcc-wantzel gereğince derecesi 2'nin bir kuvveti olurdu. @prop:rcc-cos20 gereğince derecesi 3'tür. Her açıyı üçe bölen bir çizim, çizilebilir 0, 1 ve $e^{i\pi/3}$ noktalarıyla verilen $60^\circ$'lik açıyı da üçe bölerdi ve böylece 0 ile 1'den $e^{i\pi/9}$ noktasını çizerdi.
:::

Bu, S16'daki @thm:cns-impossible (b) maddesini ispatlar.

## Üçe bölünebilen açılar

Teorem, tüm açılar için tek bir çizim hakkındadır. Tek tek ele alındığında birçok açı üçe bölünebilir.

- $90^\circ$'lik açı: üçte biri olan $30^\circ$ çizilebilirdir, çünkü $\cos 30^\circ = \sqrt 3/2$.
- $180^\circ$'lik açı: üçte biri $60^\circ$'dir.
- $\theta$ çizilebilir olmak üzere her $3\theta$ açısı, örneğin $3 \cdot 15^\circ = 45^\circ$ (@ex:rcc-tower-15).

Bir $\varphi$ açısı verildiğinde soru şudur: $\cos(\varphi/3)$, $\mathbb{Q}$ üzerindeki değil de $\mathbb{Q}(\cos\varphi)$ üzerindeki bir ikinci dereceden genişlemeler kulesinin tepesinde yer alıyor mu? $\varphi = 60^\circ$ için iki cisim aynıdır. @exr:rcc-trisect-criterion alıştırması, $\varphi$ açısının ancak ve ancak $4x^3 - 3x - \cos\varphi$ polinomu $\mathbb{Q}(\cos\varphi)$ üzerinde indirgenebilir ise üçe bölünebildiğini gösterir. $\cos\varphi$ aşkın bir sayı ise kübik polinom $\mathbb{Q}(\cos\varphi)$ üzerinde indirgenemezdir, bu yüzden çoğu açı üçe bölünemez.

## İşaretli cetvel

Bir araç daha ekleyince her açı üçe bölünebilir. S16, Arşimet'e atfedilen Lemmalar Kitabı'ndaki çizimi verdi (@rem:cns-neusis). @fig:rcc-neusis içindeki resim onu yeniden çizer.

::: figure fig:rcc-neusis {fig=a5-rcc-neusis width=0.7}
Arşimet'in işaretli cetvelle açıyı üçe bölmesi. $3x$ açısı, yarıçapı $r$ olan bir çemberin $O$ merkezindedir ve $B$ çember üzerindedir. $B$'den geçen bir cetvelde birbirinden $r$ uzaklıkta iki işaret, $C$ ve $D$, vardır. $D$, $O$'dan geçen doğru üzerine ve $C$ çember üzerine gelene kadar cetveli kaydırın. O zaman $D$'deki açı $x$'tir.
:::

::: remark rem:rcc-neusis-cubic (İşaretli cetvel neden kuralların dışındadır)
“$D$ doğru üzerine gelene kadar kaydırın” adımı, önceden çizilmiş doğruların ve çemberlerin kesişimi değildir. Koordinatlarla bu adım bir kübik denklemi, yani $\cos x$ için @eq:rcc-triple denklemini çözer. Bu yüzden işaretli cetvel @prop:rcc-new-point-degree içindeki derece sayımından kaçar ve küpün hacmini de iki katına çıkarabilir. Bu bölümün teoremleri işaretsiz cetvel hakkındadır.
:::

::: check chk:rcc-trisect
1. @eq:rcc-triple denklemini kullanarak $2\cos 40^\circ$ sayısının $x^3 - 3x + 1$ polinomunun bir kökü olduğunu gösterin.
2. $45^\circ$'lik açı üçe bölünebilir mi? $30^\circ$'lik açı?
3. $3\theta$ açısı için $\cos 3\theta = -\frac{9}{16}$ olsun. $c = \frac34$ değerinin $4c^3 - 3c = -\frac{9}{16}$ denklemini sağladığını kontrol edin. $\theta$ çizilebilir mi?
:::

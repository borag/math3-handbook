---
title: "Alıştırmalar"
source: content/C7-combinatorial-optimization/10-lp-rounding/exercises.md
source_hash: "cd4b9a9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lpro-complete {level=1}
$n \ge 2$ olan $K_n$ tam çizgesi ve hepsi 1 olan ağırlıklar için @eq:lpro-cover-program programının değerini bulun. Bir en küçük köşe örtüsü ne kadar büyüktür? Bu, bir örtüyü programla karşılaştıran bir ispat hakkında ne söyler?
:::

::: exercise exr:lpro-five-sets {level=1}
Elemanlar $1, \dots, 6$'dır. $\{1,2,3\}$, $\{4,5,6\}$, $\{1,2,4,5\}$ ve $\{3,6\}$ kümelerinin her birinin maliyeti 3, $\{6\}$'nınki 1'dir. Açgözlü algoritmayı çalıştırın ve fiyatları bulun. Bir en ucuz örtü bulun ve onun en ucuz olduğunu bir dual çözümle ispatlayın.
:::

::: exercise exr:lpro-three-literals {level=1}
Bütün tümcelerde tam olarak üç literal var.

1. Hilesiz paranın oranı nedir?
2. Sekizden az tümcenin her zaman birlikte doğru olabileceğini gösterin. Yalnızca yedisinin doğru olabildiği sekiz tümce bulun.
:::

::: exercise exr:lpro-steiner-cheaper {level=1}
Bir yıldızın bir merkezi ve $n \ge 2$ yaprağı vardır ve her ayrıtın maliyeti 1'dir. Yapraklar bağlanmalıdır. Bir en ucuz Steiner ağacını, yaprakların metrik kapanıştaki bir en ucuz kapsayan ağacıyla karşılaştırın; metrik kapanışta iki yaprağın uzaklığı 2'dir.
:::

::: exercise exr:lpro-set-round {level=2}
$x$, @eq:lpro-set-program programının bir optimal çözümü ve her eleman en çok $f$ kümede olsun. $x_i \ge \frac1f$ olan kümelerin, maliyeti en çok $f L$ olan bir örtü olduğunu gösterin. Hangi adım için optimal bir çözüm gerekir? Her $f \ge 1$ için bu yuvarlamanın maliyetinin tam olarak $f L$ olduğu bir örnek bulun.
:::

::: exercise exr:lpro-set-coins {level=2}
$x$, @eq:lpro-set-program programının $x \le 1$ olan bir optimal çözümü ve $n \ge 2$ elemanların sayısı olsun. Bir turda her $S_i$ kümesini, bağımsız olarak, $x_i$ olasılıkla alın.

1. Bir elemanın bir turda en çok $\frac1e$ olasılıkla örtülmediğini gösterin.
2. $t = \lceil \ln n \rceil$ bağımsız tur yapın ve seçilen bütün kümeleri alın. Sonra hâlâ örtülmemiş her eleman için onu içeren bir en ucuz küme ekleyin. Sonucun, beklenen maliyeti en çok $(\lceil \ln n \rceil + 1) L$ olan bir örtü olduğunu gösterin.
:::

::: exercise exr:lpro-minimal-cover {level=2}
$C$, @thm:lpro-vertex-cover teoreminin örtüsü olsun. Köşelerinin üzerinden sonuncudan birinciye doğru geçin ve kalanlar hâlâ bir örtüyse köşeyi çıkarın.

1. $C'$ sonucunun hiçbir köşesi çıkarılamayan bir örtü olduğunu ve $w(C') \le 2 \sum_e y_e$ olduğunu gösterin.
2. Bu adımdan sonra da 2'nin altındaki hiçbir çarpanın bütün çizgeler için doğru olmadığını $K_n$ ile gösterin.
:::

::: exercise exr:lpro-double-tree {level=2}
$R$, $c \ge 0$ maliyetli bağlantılı bir çizgede $k \ge 2$ köşeden oluşan bir küme olsun. $R$'nin metrik kapanıştaki bir en ucuz kapsayan ağacını alın ve ayrıtlarının yerine en kısa yolları koyun. Bunun, maliyeti bir en ucuz Steiner ağacınınkinin en çok $2 - \frac2k$ katı olan bağlantılı bir ayrıt kümesi verdiğini gösterin. Steiner ağacının çevresinde, her ayrıtı iki kez kullanan bir yürüyüşle başlayın.
:::

::: exercise exr:lpro-tight-forest {level=2}
$k \ge 3$ ve $m \ge 3$ tam sayılar olsun. $1, \dots, k$ terminalleri, her ayrıtının maliyeti $2m$ olan bir döngü oluşturur. Bir merkez her terminale $m + 1$ maliyetle bağlıdır. Bütün terminaller bağlanmalıdır. @alg:lpro-steiner-forest algoritmasının sonucunu, onun dual değerini ve optimumu bulun. $2 - \frac2k$ oranı hakkında ne sonuç çıkarırsınız?
:::

::: exercise exr:lpro-nonmetric {level=2}
Küme örtüsünün her örneğinin, optimumu aynı olan ve metrik olmayan bir tesis yerleştirme problemi olarak yazılabileceğini gösterin. Elemanlar müşterilerdir. Kısım 10.9'daki küme örtüsü sınırıyla şu sonuca varın: P $\neq$ NP ve $\varepsilon > 0$ ise bütün tesis yerleştirme problemleri için polinom zamanlı hiçbir algoritmanın oranı $n$ müşteri için $(1 - \varepsilon) \ln n$ değildir.
:::

::: exercise exr:lpro-dicut {level=2}
İlmeksiz bir yönlü çizgenin yaylarının $w_a \ge 0$ ağırlıkları vardır. $U$'dan $V \setminus U$'ya giden yayların toplam ağırlığı en büyük olan bir $U$ köşe kümesi arıyoruz. Her köşe için $x_v$ ve her yay için $z_a$ ile bir doğrusal program yazın. Sonra $v$'yi, bağımsız olarak, $\frac14 + \frac{x_v}{2}$ olasılıkla $U$'ya koyun. Beklenen ağırlığın programın değerinin en az $\frac12$'si olduğunu gösterin.
:::

::: exercise exr:lpro-deletion {level=2}
Bir yıldızın merkezi $s$'dir. Bir ayrıt $t$'ye gider ve maliyeti 3'tür; öbür $q$ ayrıtın maliyeti 1'dir. Tek ikili $(s, t)$'dir. @alg:lpro-steiner-forest neyi satın alır, neyi tutar ve dual değer nedir? Son adım olmadan maliyetin dual değere hangi oranları mümkündür? @lem:lpro-degrees lemmasının ispatındaki hangi cümle, $F'$'nün yerinde $F$ varken yanlıştır?
:::

::: exercise exr:lpro-bad-family {level=3}
$k \ge 2$ ve $0 < \varepsilon \le 1 - \frac1k$ olsun. $i = 1, \dots, k$ için $\{i\}$ kümesinin maliyeti $\frac1i$, $\{1, \dots, k\}$ kümesinin maliyeti $1 + \varepsilon$'dur. Açgözlü örtüyü, optimumu ve $L$ değerini, hepsini ispatıyla birlikte bulun. @thm:lpro-greedy-set-cover içindeki $H_k$'nin yerine daha küçük bir sayının konamayacağı sonucuna varın.
:::

::: exercise exr:lpro-routing {level=3}
Bir yönlü çizgenin $m \ge 2$ yayı vardır. $r$ çağrının her biri için boş olmayan bir yol listesi veriliyor. Her çağrı için bir yol seçiyoruz ve bir yay üzerindeki seçilmiş yolların en büyük sayısının küçük olmasını istiyoruz.

1. $X$, değerleri 0 ve 1 olan bağımsız rastgele değişkenlerin bir toplamı, $\mathbb{E}[X] \le \mu$ ve $0 < \delta \le 1$ olsun. $X \ge (1 + \delta) \mu$'nün olasılığının en çok $e^{-\delta^2 \mu / 3}$ olduğunu gösterin.
2. Doğrusal programı yazın ve $W$ onun değeri olsun. Her çağrı için rastgele bir yol seçin. $W \ge 6 \ln m$ için şunu gösterin: en az $1 - \frac1m$ olasılıkla hiçbir yayda $W + \sqrt{6 W \ln m}$'den çok yol yoktur.
:::

::: exercise exr:lpro-k-center {level=3 source=gonzalez1985}
Uzaklıkları üçgen eşitsizliğini sağlayan $n$ nokta ve bir $k \le n$ sayısı veriliyor. Bir noktanın en yakın merkeze olan en büyük uzaklığı en küçük olacak biçimde $k$ merkez seçin.

1. İlk merkez olarak herhangi bir noktayla başlayın. Her seferinde, seçilmiş bütün merkezlerden en uzak olan noktayı sonraki merkez olarak alın. Bunun oranının 2 olduğunu gösterin.
2. P $\neq$ NP ise polinom zamanlı hiçbir algoritmanın oranının 2'nin altında olmadığını gösterin. Nokta olarak bir çizgenin köşelerini ve ayrıtlarını, uzaklık olarak yalnızca 1 ve 2'yi kullanın.
:::

::: exercise exr:lpro-facility-coins {level=4 source=chudakshmoys2003}
Bu alıştırma, metrik tesis yerleştirme için $1 + \frac2e$ oranını ispatlar. $(x, z)$ ve $(\alpha, \beta)$, @eq:lpro-facility-program ve @eq:lpro-facility-dual programlarının optimal çözümleri olsun. $C_j = \sum_i d_{ij} x_{ij}$ olsun ve her $j$ için $\sum_i x_{ij} = 1$ olduğunu varsayın.

1. Bir yerin, $z_i$'nin parçalarıyla aynı noktada birkaç yere, bütün ikililer için $x_{ij} \in \{0, z_i\}$ olacak biçimde bölünebileceğini gösterin. Değer değişmez. $x_{ij} > 0$'ın $d_{ij} \le \alpha_j$'yi gerektirdiğini gösterin. $N(j)$, $x_{ij} > 0$ olan $i$'lerin kümesi olsun.
2. *Önderler* seçin: $\alpha_j + C_j$'si en küçük olan $j$ müşterisini alın, $N(j') \cap N(j) \neq \emptyset$ olan bütün $j'$ müşterilerini silin ve yineleyin. Her $j$ önderi için $N(j)$'de tam olarak bir yer açın; $i$ yeri $x_{ij}$ olasılıkla açılsın. Bu kümelerin dışındaki her yeri $z_i$ olasılıkla açın. Bütün bu seçimler bağımsızdır. Beklenen açma maliyeti nedir?
3. $k$ bir müşteri olsun. En çok $\frac1e$ olasılıkla $N(k)$'nin hiçbir yerinin açık olmadığını ve bu durumda $k$'nin açık bir yere beklenen uzaklığının en çok $2 \alpha_k + C_k$ olduğunu gösterin.
4. $k$'nin en yakın açık yere beklenen uzaklığının en çok $C_k + \frac2e \alpha_k$ olduğunu gösterin ve bütün müşteriler üzerinden toplayın.
:::

::: exercise exr:lpro-mean-ratios {level=2 compute=true}
Kısım 10.9'daki gibi $n$ eleman üzerinde $2n$ kümeden oluşan rastgele aileler alın. $n = 5, 10, 20$ için açgözlü maliyetin ve yuvarlanmış maliyetin, ikisi de $L$'ye bölünmüş olarak, ortalamalarını hesaplayın. Sonra iki örtüden de gerekmeyen kümeleri çıkarın ve yeniden karşılaştırın.
:::

::: exercise exr:lpro-lean-cover {level=2 lean=true}
@thm:lpro-vertex-cover teoreminin ana adımını sonlu bir basit çizge için Lean'de ifade edin ve ispatlayın. $C$'nin her köşesinin bedeli $y \ge 0$ ile bütünüyle ödeniyorsa ve hiçbir köşe ağırlığından fazlasını almıyorsa her $D$ köşe örtüsü için $w(C) \le 2 w(D)$'dir.
:::

## Konuşalım

- *Öğretin.* Bir arkadaşınıza 3, 4, 2 ve 5 ağırlıklı çevre yolunu çizin ve yollar ödesin. Arkadaşınıza neden hiçbir planın maliyetinin 5'ten az olamayacağını sorun.
- Bir yöneticiye 2 oranı kötü gelir. Tek bir çalışmadan hangi sayıları gösterirdiniz ve bunlar neyi ispatlar?
- Bir kararı paraya bırakmak ne zaman adildir? İnsanlara bir planın yazı turadan geldiğini söyler miydiniz?
- Proje: Bir haftada gittiğiniz yerlerin bir haritasını çizin, bağlanması gereken üç ikili seçin ve hendekleri elle büyütün. Ormanınızı bulabildiğiniz en iyi ormanla karşılaştırın.

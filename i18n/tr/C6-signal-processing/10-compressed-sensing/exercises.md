---
title: "Alıştırmalar"
source: content/C6-signal-processing/10-compressed-sensing/exercises.md
source_hash: "f0a17176"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cpsr-line {level=1}
$x_1 + 2x_2 = 2$ denkleminin 1-normu en küçük olan çözümünü bulun. $(1 \ \ 2)$ matrisi için taban takibi, sıfırdan farklı tek bir elemanı olan hangi vektörleri geri kazanır?
:::

::: exercise exr:cpsr-delta-one {level=1}
Bir matrisin sütunlarının normları $1$ ve $1.1$'dir. $\delta_1$ nedir? $\delta_1$'i olabildiğince küçük yapmak için matris hangi sayıya bölünmelidir?
:::

::: exercise exr:cpsr-supports {level=1}
$256$ uzunluğundaki bir vektörün $8$ elemanlı kaç desteği olabilir? Saniyede bir milyonla, bir bilgisayarın hepsini test etmesi ne kadar sürer?
:::

::: exercise exr:cpsr-net-count {level=1}
@lem:cpsr-net lemmasının $\big( 1 + \frac2\rho \big)^s$ sınırını $\rho = \frac14$ ve $s = 2$ için hesaplayın. Birim çember üzerinde eşit aralıklı noktalardan oluşan bir ağ bu $\rho$ için kaç nokta gerektirir?
:::

::: exercise exr:cpsr-coherence {level=2}
@prop:cpsr-coherence önermesini ispatlayın. Birim sütunlar için $\delta_2 = \mu$ olduğunu gösterin.
:::

::: exercise exr:cpsr-disjoint {level=2}
@lem:cpsr-disjoint lemmasını ispatlayın. $\mathbb{K} = \mathbb{R}$ ve $u, v$ birim vektörleri için $4 \langle u, v \rangle = \lVert u + v \rVert^2 - \lVert u - v \rVert^2$ eşitliğini kullanın. Sonra karmaşık durumu çarpımın gerçek kısmına indirgeyin.
:::

::: exercise exr:cpsr-net {level=2}
@lem:cpsr-net lemmasını hacimleri karşılaştırarak ispatlayın. İspat, noktaların sayısının olabildiğince büyük olduğunu nerede kullanır?
:::

::: exercise exr:cpsr-injective {level=2}
$2k \le N$ olsun. $\delta_{2k} < 1$ olan bir matrisin farklı $k$-seyrek vektörleri farklı verilere gönderdiğini gösterin. Ayrıca bu özelliğin, ancak ve ancak herhangi $2k$ sütun bağımsızsa geçerli olduğunu ve o zaman $m \ge 2k$ olduğunu gösterin.
:::

::: exercise exr:cpsr-prony-hand {level=2}
$3, 5, 9, 17$ verileri üzerinde $k = 2$ için Prony yöntemini çalıştırın. Dizinin sonraki sayısı nedir?
:::

::: exercise exr:cpsr-large-constant {level=2}
$1$ mertebeli sıfır uzayı özelliği olan ve $\delta_2 \ge 0.9$ olan bir matris bulun. Bu neden @thm:cpsr-exact-recovery ile çelişmez?
:::

::: exercise exr:cpsr-quotient {level=2}
$A$ gerçek bir $m \times N$ matris olsun. $A$'nın görüntüsündeki $w$ için $\lVert w \rVert_A$, $Az = w$ ile en küçük $\lVert z \rVert_1$ olsun. Bunun görüntü üzerinde bir norm olduğunu gösterin.
:::

::: exercise exr:cpsr-concentration {level=3}
@lem:cpsr-concentration lemmasını ispatlayın.

1. Standart normal bir $g$ için $\lambda < \frac12$ olduğunda $\mathbb{E} e^{\lambda g^2} = (1 - 2\lambda)^{-1/2}$ olduğunu gösterin.
2. $\mathbb{P}(\lVert Ax \rVert^2 \ge 1 + t)$'yi $\lambda = \frac{t}{2(1+t)}$ ile sınırlayın.
3. $\mathbb{P}(\lVert Ax \rVert^2 \le 1 - t)$'yi aynı yolla sınırlayın.
:::

::: exercise exr:cpsr-prony {level=3}
@prop:cpsr-prony önermesini ispatlayın. $D$, $x$'in sıfırdan farklı elemanlarının köşegen matrisi olmak üzere $H_n = V D V^{\mathsf T}$ yazın.
:::

::: exercise exr:cpsr-signs {level=3}
@prop:cpsr-signs önermesinin birinci iddiasını ispatlayın. $\lVert x \rVert = 1$ ve bağımsız rastgele işaretlerle $Z = \sum_j x_j \varepsilon_j$ olsun ve $g$ standart normal bir değişken olsun.

1. $g$'yi $\sum_j x_j g_j$ olarak yazıp iki kuvveti de açarak $q = 0, 1, 2, \dots$ için $\mathbb{E} Z^{2q} \le \mathbb{E} g^{2q}$ olduğunu gösterin. Üst kuyruğu çıkarın.
2. $s \ge 0$ için geçerli olan $e^{-s} \le 1 - s + \frac{s^2}{2}$ eşitsizliğini kullanarak, $\lambda \ge 0$ için $\mathbb{E} e^{-\lambda Z^2} \le e^{-\lambda + 3\lambda^2/2}$ olduğunu gösterin. $\lambda = \frac t3$ ile alt kuyruğu çıkarın.
:::

::: exercise exr:cpsr-stable-exact {level=3}
$\delta_{2k} < \sqrt2 - 1$ olsun. @thm:cpsr-stable-recovery teoreminden, her $k$-seyrek $x$'in, $y = Ax$ için taban takibinin biricik çözümü olduğunu ve $A$'nın $k$ mertebeli sıfır uzayı özelliği olduğunu çıkarın. Sonra bu özelliği olan bir matrisin, bütün $x$'ler ve $y = Ax$ için taban takibinin her $z$ çözümü için $\lVert z - x \rVert_1 \le \frac{2(1 + \gamma)}{1 - \gamma} \sigma_k(x)_1$ eşitsizliğini sağladığını doğrudan ispatlayın. Burada $\gamma < 1$, sıfır uzayındaki sıfırdan farklı $h$'ler ve $|S| \le k$ üzerinden en büyük $\frac{\lVert h_S \rVert_1}{\lVert h_{S^c} \rVert_1}$ oranıdır.
:::

::: exercise exr:cpsr-double {level=3}
$k$ çift sayı ve $2k \le N$ olsun. $\delta_{2k} \le 4 \delta_k$ olduğunu gösterin. $2k$-seyrek bir vektörü $\frac k2$ elemanlık dört bloğa kesin.
:::

::: exercise exr:cpsr-fourier {level=4 source=rudelsonvershynin2008}
@prop:cpsr-fourier önermesindeki gibi, Fourier matrisinin rastgele satırları.

1. $\mathbb{E} A^* A = I$ olduğunu ve bütün sütunların normunun $1$ olduğunu gösterin.
2. $m \ge 4 k^2 \delta^{-2} \log \frac{2N^2}{\eta}$ satırın en az $1 - \eta$ olasılıkla $\delta_k \le \delta$ verdiğini göstermek için, $\langle a_i, a_j \rangle$'nin gerçek ve sanal kısımları için Hoeffding eşitsizliğini (@thm:hoeffding) ve @prop:cpsr-coherence önermesini kullanın.
3. Rudelson ve Vershynin'in $k^2$'nin yerine nasıl $k$ çarpı bir logaritmanın bir kuvvetini koyduğu üzerine iki sayfalık bir rapor yazın.
:::

::: exercise exr:cpsr-polytopes {level=4 source=donohotanner2009}
$C = \{x \in \mathbb{R}^N : \lVert x \rVert_1 \le 1\}$ ve $A$ gerçek bir $m \times N$ matris olsun.

1. $x$, $\lVert x \rVert_1 = 1$ olan $k$-seyrek bir vektör olsun. Ancak ve ancak $Ax$, $AC$ dışbükey kümesinin $A$'nın görüntüsüne göre bir sınır noktasıysa, $x$'in $y = Ax$ için taban takibinin bir çözümü olduğunu gösterin.
2. $C$'nin $k$ köşeli kaç yüzü vardır? Herhangi $m$ sütunun bağımsız olduğunu ve $0$'dan geçmeyen bir hiperdüzlemin $\pm a_1, \dots, \pm a_N$ noktalarından en çok $m$ tanesini içerdiğini varsayın. Bir destek ile bir işaret deseninden oluşan çiftlerden geri kazanılanların oranının neden iki yüz sayısının oranı olduğunu açıklayın.
3. Donoho ve Tanner'ın büyük $N$ için sınır çizgisini nasıl bulduğu üzerine bir rapor yazın.
:::

::: exercise exr:cpsr-sharp {level=4 source=caizhang2014}
$\delta_{2k}$ ne kadar büyük olabilir?

1. $h = \frac{1}{\sqrt6} (2, 1, 1)$, $P = I - hh^{\mathsf T}$ ve $c > 0$ ile $A = cP$ olsun. Taban takibinin $e_1$'i biricik çözüm olarak geri kazanmadığını gösterin.
2. İki elemanlı bütün $S$'ler üzerinden $P_S^{\mathsf T} P_S$'nin en küçük ve en büyük özdeğerini bulun. $c$'yi $\delta_2$ olabildiğince küçük olacak biçimde seçin ve o zaman $\delta_2 = \frac57$ olduğunu gösterin.
3. Cai ve Zhang'ın $\frac{1}{\sqrt2}$'nin en iyi sabit olduğunu gösterdikleri matrisler üzerine bir rapor yazın.
:::

::: exercise exr:cpsr-compute {level=2 compute=true}
@fig:cpsr-experiment deneyini $N = 256$ ve $200$ çiftle $k = 4$, $8$ ve $16$ için yineleyin. Her $k$ için, vektörlerin en az yarısının geri geldiği, çift sayı olan en küçük $m$'yi bulun. Onu $k \log \frac{eN}{k}$ ile karşılaştırın.
:::

::: exercise exr:cpsr-lean {level=2 lean=true}
$t_1, \dots, t_4$ birbirinden farklı gerçek sayılar olsun. Elemanları $0 \le j \le 3$ olmak üzere $t_i^{\,j}$ olan $4 \times 4$ matrisin determinantının sıfırdan farklı olduğunu Lean'de ispatlayın. Bu, sütunları $(1, t_i, t_i^2, t_i^3)$ olan bir matris ve $2$-seyrek vektörler hakkında ne söyler?
:::

::: lean exr:cpsr-lean
:::

## Konuşalım

- Bir fotoğrafın neden az sayıda sayıyla saklanabildiğini ve onun az sayıda sayıyla ölçülebilmesinin de neden şaşırtıcı olduğunu bir arkadaşınıza açıklayın.
- Grubunuzla tartışın: bir doktor, kısa bir taramadan gelen resmin doğru olup olmadığını soruyor. Cevabınızın hangi parçaları teoremdir, hangileri deneyimdir?
- @thm:cpsr-exact-recovery teoreminin ispatını, blokların bir çizimiyle, birine öğretin. Her bloğu neden kendinden öncekiyle karşılaştırırız?
- Proje: uzunluğu $100$ olan ve sıfırdan farklı $5$ elemanı bulunan bir vektörü $m$ rastgele toplamın içine saklayın ve toplamları, doğrusal programlar için bir programı olan bir arkadaşınıza verin. Arkadaşınız başarısız olmadan önce $m$ ne kadar küçük olabilir?

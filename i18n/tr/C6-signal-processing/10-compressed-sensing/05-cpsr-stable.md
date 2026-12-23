---
title: "Gürültü ve kesin olmayan seyreklik"
source: content/C6-signal-processing/10-compressed-sensing/05-cpsr-stable.md
source_hash: "5433de3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek verilerde hatalar vardır ve gerçek sinyaller yalnızca neredeyse seyrektir. Bir resmin dalgacık katsayıları çoğunlukla küçüktür, ama bunların pek azı tam olarak $0$'dır. Varsayımlardaki küçük bir değişiklik cevabı yalnızca biraz mı değiştirir?

$e$, büyüklüğü $\lVert e \rVert \le \varepsilon$ olan bir hata olmak üzere $y = Ax + e$ olsun; $\varepsilon$'u biliyoruz, ama $e$'yi bilmiyoruz. O zaman $Az = y$ denklemi fazla katıdır ve verileri $\varepsilon$'a kadar bir hatayla açıklayan her $z$'ye izin veririz:
$$ \text{minimize edin: } \lVert z \rVert_1 \quad \text{kısıtlar:} \quad \lVert Az - y \rVert \le \varepsilon . $$ {#eq:cpsr-noisy}
$\varepsilon = 0$ için bu taban takibidir. @sec:sprs-opening kısmındaki $\sigma_k(x)_1$ sayısı $x$'in $k$-seyrek bir vektörden ne kadar uzak olduğunu ölçer: en büyük $k$ tanesi dışında bütün elemanların büyüklüklerinin toplamıdır.

::: theorem thm:cpsr-stable-recovery (Kararlı geri kazanma) {lean="none: the stable recovery bound needs the robust null space property with the constants C_0 and C_1 and a block decomposition of the error, which has no short proof from Mathlib"}
$2k \le N$ ve $\delta = \delta_{2k} < \sqrt2 - 1$ olsun. $x \in \mathbb{K}^N$ herhangi bir vektör, $\lVert Ax - y \rVert \le \varepsilon$ ve $z$, @eq:cpsr-noisy probleminin bir çözümü olsun. O zaman şu geçerlidir:
$$ \lVert z - x \rVert \le C_0 \frac{\sigma_k(x)_1}{\sqrt k} + C_1 \varepsilon , $$ {#eq:cpsr-stable}
burada, $\rho = \frac{\sqrt2 \, \delta}{1 - \delta} < 1$ ile, sabitler şunlardır:
$$ C_0 = \frac{2(1 + \rho)}{1 - \rho} , \qquad C_1 = \frac{4 \sqrt{1 + \delta}}{(1 - \delta)(1 - \rho)} . $$ {#eq:cpsr-constants}
:::

::: proof
Candès'i [@candes2008] izliyoruz. $h = z - x$ olsun. $S_0$, $x$'in en büyük $k$ elemanını içersin ve $h$'nin geri kalanını bloklara kesin: $S_1$, $h$'nin $S_0$ dışındaki en büyük $k$ elemanını, $S_2$ sonraki $k$ elemanı içersin ve böyle sürsün. $T = S_0 \cup S_1$ olsun ve $a = \frac{1}{\sqrt k} \lVert h_{S_0^c} \rVert_1$, $b = \frac{1}{\sqrt k} \sigma_k(x)_1$ yazın.

*Adım 1: bloklar.* @eq:cpsr-blocks içindeki gibi, şimdi $S_1$'den başlayarak, $\sum_{j \ge 2} \lVert h_{S_j} \rVert \le a$ elde ederiz.

*Adım 2: 1-normu.* $x$ ve $z$'nin ikisi de kısıtı sağlar, dolayısıyla $\lVert x \rVert_1 \ge \lVert x + h \rVert_1$'dir. Sağ tarafı böleriz:
$$ \lVert x \rVert_1 \ge \lVert x_{S_0} \rVert_1 - \lVert h_{S_0} \rVert_1 + \lVert h_{S_0^c} \rVert_1 - \lVert x_{S_0^c} \rVert_1 . $$
$\lVert x_{S_0^c} \rVert_1 = \sigma_k(x)_1$ olduğundan bu, $\lVert h_{S_0^c} \rVert_1 \le \lVert h_{S_0} \rVert_1 + 2 \sigma_k(x)_1$ der. $\lVert h_{S_0} \rVert_1 \le \sqrt k \, \lVert h_{S_0} \rVert$ ile şunu elde ederiz:
$$ a \le \lVert h_{S_0} \rVert + 2b \le \lVert h_T \rVert + 2b . $$ {#eq:cpsr-cone}

*Adım 3: veriler.* $\lVert Ah \rVert \le \lVert Az - y \rVert + \lVert y - Ax \rVert \le 2\varepsilon$'dur. $h_T$, $2k$-seyrek olduğundan şu geçerlidir:
$$ (1 - \delta) \lVert h_T \rVert^2 \le \lVert A h_T \rVert^2 = \langle A h_T, Ah \rangle - \sum_{j \ge 2} \langle A h_T, A h_{S_j} \rangle . $$
Birinci terim en çok $\sqrt{1 + \delta} \, \lVert h_T \rVert \cdot 2\varepsilon$'dur. Öteki terimlerde $h_T = h_{S_0} + h_{S_1}$'dir ve @lem:cpsr-disjoint her çarpımı $\delta (\lVert h_{S_0} \rVert + \lVert h_{S_1} \rVert) \lVert h_{S_j} \rVert \le \sqrt2 \, \delta \lVert h_T \rVert \lVert h_{S_j} \rVert$ ile sınırlar. $h_T = 0$ ise sıradaki sınır aşikârdır. Değilse $(1 - \delta) \lVert h_T \rVert$'ye böler ve adım 1'i kullanırız:
$$ \lVert h_T \rVert \le \alpha \varepsilon + \rho a , \qquad \alpha = \frac{2 \sqrt{1 + \delta}}{1 - \delta} . $$

*Adım 4: son.* @eq:cpsr-cone bağıntısını son sınırda yerine koyar ve $\lVert h_T \rVert$ için çözeriz. $\rho < 1$ olduğundan bu olanaklıdır ve $\lVert h_T \rVert \le \frac{\alpha\varepsilon + 2\rho b}{1 - \rho}$ verir. Son olarak şu geçerlidir:
$$ \lVert h \rVert \le \lVert h_T \rVert + \sum_{j \ge 2} \lVert h_{S_j} \rVert \le \lVert h_T \rVert + a \le 2 \lVert h_T \rVert + 2b \le \frac{2\alpha}{1 - \rho} \varepsilon + \frac{2(1 + \rho)}{1 - \rho} b . $$
:::

$x$, $k$-seyrekse ve $\varepsilon = 0$ ise @eq:cpsr-stable bağıntısının sağ tarafı $0$'dır. Demek ki teorem tam geri kazanmayı, üstelik daha zayıf olan $\delta_{2k} < 0.4142$ koşuluyla, içerir (@exr:cpsr-stable-exact).

::: example ex:cpsr-constants ($\delta = 0.2$ için sabitler)
$\delta_{2k} = 0.2$ olsun. O zaman $\rho = \frac{0.2 \sqrt2}{0.8} = 0.35355$'tir ve şunlar geçerlidir:
$$ C_0 = \frac{2 \cdot 1.35355}{0.64645} = 4.1877 , \qquad C_1 = \frac{4 \sqrt{1.2}}{0.8 \cdot 0.64645} = 8.4728 . $$
Verilerdeki $0.001$ büyüklüğünde bir hata, $k$-seyrek bir vektörün yeniden kurulmuş hâlini en çok $0.0085$ kaydırır. Desteği bilseydik bu sütunlarla en küçük karelerin hatası en çok $\frac{\varepsilon}{\sqrt{1 - \delta}} = 1.118 \, \varepsilon$ olurdu. Demek ki bilinmeyen desteğin bedeli sabit bir çarpandır. @fig:cpsr-constants sabitlerin $\delta_{2k}$ ile nasıl büyüdüğünü gösterir.
:::

::: figure fig:cpsr-constants {fig=c6-cpsr-constants width=0.7}
@thm:cpsr-stable-recovery teoreminin $C_0$ (düz) ve $C_1$ (kesikli) sabitleri. $\delta_{2k}$, $\sqrt2 - 1$'e yaklaştığında ikisi de $\infty$'a ıraksar; $\delta_{2k} = 0$'da $2$ ve $4$'tür.
:::

Birinci terim ne anlama gelir? $x$'in elemanlarının azalan sıradaki büyüklükleri $1, \frac14, \frac19, \dots$ olsun. O zaman $\sigma_k(x)_1 \le \sum_{j > k} \frac{1}{j^2} \le \frac1k$'dir ve teorem, $\varepsilon = 0$ için hatayı $C_0 k^{-3/2}$ ile sınırlar. Bilinmesi için $x$'in bilinmesi gereken, $k$ terimli en iyi yaklaşımın hatası da $k^{-3/2}$ mertebesindedir. Demek ki taban takibi neredeyse sinyali gören biri kadar iyidir.

::: example ex:cpsr-noise (Gürültülü süregelen vektör)
Süregelen $x$ vektörünü ve @ex:cpsr-vector örneğinin matrisini alıyor, $64$ verinin her birine standart sapması $0.05$ olan normal bir hata ekliyoruz. Hata vektörünün normu $\varepsilon = 0.368$'dir. @eq:cpsr-noisy probleminin $z$ çözümünün sıfırdan farklı $33$ elemanı vardır ve hatası $\lVert z - x \rVert = 0.771$, yani $2.1 \, \varepsilon$'dur. @sec:cpsr-isometry kısmındaki gibi rastgele bir arama bu matris için $\delta_{16} \ge \delta_8 \ge 1.1$ bulur. Demek ki teoremin varsayımı sağlanmaz ve teorem burada hiçbir sayı vermez.

$z$'nin $8$ doğru yerdeki elemanlarının büyüklükleri en az $1.00$'dır ve yanlış bir yerdeki en büyük elemanın büyüklüğü $0.12$'dir. Demek ki $z$'nin resmi desteği gösterir. Şimdi yalnızca bu $8$ sütunla bir en küçük kareler problemi çözersek hata $0.171$'e düşer. Birinci çözüm büyük elemanlarında fazla küçüktür, çünkü 1-normu onlar için bedel öder. İkinci adım bunu onarır.
:::

## En iyi koşul

$\sqrt2 - 1$ sayısı bu ispata aittir, probleme değil. Cai ve Zhang, $\delta_{2k} < \frac{1}{\sqrt2} \approx 0.707$'nin kararlı bir geri kazanma için yettiğini ve orada, bütün $k$'ler için, daha büyük hiçbir sabitin duramayacağını ispatladı [@caizhang2014]. @exr:cpsr-sharp ikinci iddia üzerinedir.

## Lasso

Çoğu zaman @eq:cpsr-noisy yerine, $\frac12 \lVert Az - y \rVert^2 + \lambda \lVert z \rVert_1$ ile lasso (@def:prox-lasso) çözülür. İki problem yakından ilişkilidir. $z$, bir $\lambda > 0$ için lassoyu çözüyorsa $\varepsilon = \lVert Az - y \rVert$ ile @eq:cpsr-noisy problemini de çözer. Çünkü $\lVert Aw - y \rVert \le \varepsilon$ ise, $z$'nin toplamı en küçük olduğundan, $\lambda \lVert w \rVert_1 \ge \lambda \lVert z \rVert_1$'dir. Demek ki bu $\varepsilon$ en az $e$ hatasının büyüklüğü kadar olduğunda teorem $z$'ye uygulanır.

::: check chk:cpsr-stable
1. İspatın hangi adımı $z$'nin @eq:cpsr-noisy probleminin bir çözümü olduğunu kullanır ve hangi adımlar her $z$ için geçerlidir?
2. $\varepsilon$'u gerekenin on katı alırsak sınıra ne olur? $\varepsilon$ fazla küçükse ne ters gidebilir?
3. $x$'in $100$ elemanının büyüklüğü $1$, ötekiler $0$ olsun ve $k = 25$ olsun. $C_0 = 4.1877$ için @eq:cpsr-stable bağıntısının birinci terimi ne kadar büyüktür?
:::

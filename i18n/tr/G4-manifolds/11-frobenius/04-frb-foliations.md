---
title: Yapraklanmalar
source: content/G4-manifolds/11-frobenius/04-frb-foliations.md
source_hash: "0fc29029"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Frobenius teoremi her noktanın yakınında integral manifoldları verir. $0$ merkezli küreler, bunları birleştirdiğimizde ne olduğunu gösterir. Her küre, $p^\perp$ düzlemlerinin bir integral manifoldudur, genişletilemez ve küreler $\mathbb{R}^3 \setminus \{0\}$ kümesini birbiriyle kesişmeden doldurur. @fig:frb-spheres içindeki resim bunları gösteriyor. Bu kısımda bir manifoldun bu tür ayrışımlarını inceleriz.

::: figure fig:frb-spheres {fig=g4-frb-spheres width=1.0}
$\mathbb{R}^3 \setminus \{0\}$ kümesinin kürelerle yapraklanması. (a) $0$ merkezli, kesilip açılmış üç küre ve orta kürenin noktalarındaki $p^\perp$ düzlemleri. (b) $u$ boylamı, $v$ enlemi ve $r$ yarıçapıyla düz bir harita: üç kürenin bir parçasını üç paralel düzleme çevirir.
:::

## Yapraklar

::: definition def:frb-foliation (Yapraklanma) {lean="none: this library has no foliations yet"}
Birleşimi $M$ olan, ayrık, bağlantılı, boş olmayan, $k$ boyutlu daldırılmış altmanifoldlardan oluşan ve şu özelliği taşıyan bir aileye $M$'nin $k$ boyutlu bir **yapraklanma**sı (foliation) denir; bu altmanifoldlar **yapraklanmanın yaprakları**dır (leaves of the foliation). $M$'nin her noktasının bir $(U, (x^i))$ haritası vardır ve bu haritada her yaprağın $U$ ile kesişimi, $x^{k+1} = c^{k+1}, \dots, x^n = c^n$ dilimlerinin bir birleşimidir.
:::

Bir yapraklanmanın yapraklarının teğet düzlemleri bir distribüsyon oluşturur. Tanımdaki haritalar bu distribüsyon için düzdür, bu yüzden @thm:frb-frobenius gereğince distribüsyon involütiftir. Karşıtı için en büyük integral manifoldlar gerekir.

::: definition def:frb-leaf (Bir distribüsyonun yaprağı) {lean="none: this library has no leaves of distributions yet"}
$\mathcal{D}$, $M$ üzerinde bir distribüsyon olsun. $\mathcal{D}$'nin bir yaprağı, $\mathcal{D}$'nin bağlantılı bir integral manifoldudur ve kendisiyle kesişen, $\mathcal{D}$'nin her bağlantılı integral manifoldunu içerir.
:::

::: theorem thm:frb-global-frobenius (Global Frobenius teoremi) {lean="none: the proof needs the Frobenius theorem, which Mathlib does not have"}
$\mathcal{D}$, $M$ üzerinde rankı $k$ olan involütif bir distribüsyon olsun. $M$'nin her noktasından $\mathcal{D}$'nin tek bir yaprağı geçer. Bu yapraklar, $M$'nin $k$ boyutlu bir yapraklanmasının yapraklarıdır ve bu yapraklanmanın teğet düzlemleri $\mathcal{D}$'dir. Her yaprak her düz haritayı en çok sayılabilir sayıda dilimde keser.
:::

Bunu ispatsız veriyoruz; bkz. [@lee2013, Teorem 19.21]. $p$ noktasından geçen yaprak, $\mathcal{D}$'ye teğet parçalı pürüzsüz bir eğrinin $p$'ye bağladığı noktalar kümesidir. İş, bu kümeye düz haritaların dilimlerinden bir topoloji ve bir pürüzsüz yapı vermektir. Bir yaprak, @sec:sie-immersed kısmındaki gibi daldırılmış bir altmanifolddur ve gömülü olması gerekmez. Sayılabilirlik, $M$'nin ikinci sayılabilir topolojisinden gelir.

::: proposition prop:frb-spheres-foliation (Küreler) {lean="none: the statement uses foliations, which this library has not defined yet"}
$\mathbb{R}^3 \setminus \{0\}$ üzerinde $\mathcal{D}_p = p^\perp$ düzlemlerinin yaprakları, $r > 0$ için $S_r = \{ \lvert x \rvert = r \}$ küreleridir. Bunlar $2$ boyutlu bir yapraklanma oluşturur.
:::

::: proof
$F(x) = \lvert x \rvert$ fonksiyonu için $dF_p(v) = p \cdot v / \lvert p \rvert$ olur, yani $F$ bir batırmadır ve $\ker dF_p = \mathcal{D}_p$ eşitliği geçerlidir. @thm:sie-regular-level-set gereğince her $S_r$, $T_pS_r = \mathcal{D}_p$ olan gömülü bir altmanifolddur, yani bir integral manifoldudur ve bağlantılıdır. $L$, $p \in S_r$ noktasından geçen bir yaprak olsun. $dF$, $\mathcal{D}$ üzerinde sıfır olduğundan $F$'nin $L$ boyunca türevi $0$'dır ve $L$ bağlantılı olduğundan $F$, $L$ üzerinde sabittir; yani $L \subseteq S_r$. $S_r$, $L$ ile kesişen bağlantılı bir integral manifoldu olduğundan $S_r \subseteq L$ de geçerlidir. Rank teoremi gereğince $F$, her noktanın yakınında bir haritanın son koordinatıdır ve bu harita düzdür.
:::

::: proposition prop:frb-kronecker-leaves (Kronecker yapraklanması) {lean="none: the statement uses the leaves of a distribution, which this library has not defined yet"}
$\alpha \in \mathbb{R}$ olsun ve $\mathcal{D}$, $T^2$ üzerinde $X = \partial/\partial u + \alpha \, \partial/\partial v$ ile gerilen, yani $dv - \alpha \, du$ formunun çekirdeği olan distribüsyon olsun. Yaprakları @eq:vff-kronecker eğrilerinin görüntüleridir.

1. $\alpha$ rasyonel ise her yaprak gömülü bir çemberdir.
2. $\alpha$ irrasyonel ise her yaprak $T^2$ içinde yoğundur. Yaprak, $\mathbb{R}$'nin birebir bir daldırmasının görüntüsüdür ve gömülü bir altmanifold değildir.
:::

::: proof
$X$'in maksimal bir integral eğrisi $\gamma$'nın görüntüsü $L$, bağlantılı bir integral manifoldudur. $S$, $L$ ile kesişen bağlantılı bir integral manifoldu olsun. $X$ alanı $S$'ye teğettir, yani $S$ üzerinde sıfırı olmayan bir alandır ve $S$ içindeki integral eğrileri $T^2$ üzerinde $X$'in integral eğrileridir. Bu yüzden $S$'nin $L$ üzerindeki noktalarının kümesi $S$ içinde açıktır ve tümleyeni de açıktır. $S$ bağlantılı olduğundan $S \subseteq L$ olur. Demek ki $L$ bir yapraktır. En sade biçimde $\alpha = a/b$ ise $\gamma$'nın periyodu $2\pi b$'dir ve $\mathbb{R}/2\pi b\mathbb{Z}$ çemberinin birebir bir daldırmasını verir. Tanım kümesi kompakt olduğundan bu bir gömmedir. Geri kalanını @prop:vff-kronecker ve $t \mapsto 2\pi t$ ölçek değişiminden sonra @prop:sie-dense-line birlikte verir.
:::

İrrasyonel eğimde, $p$'den geçen yaprak $p$'nin yakınına sonsuz kez geri döner. $p$'deki düz bir harita onu sonsuz sayıda dilimde, yani sayılabilir bir kümede keser. @thm:frb-global-frobenius buna izin verir.

## Reeb yapraklanması

Dolu silindir $\{ x^2 + y^2 \le 1 \} \times \mathbb{R}$ üzerinde, $r^2 = x^2 + y^2$ olmak üzere şu $1$-formu alın:
$$ \theta = (1 - r^2)^2 \, dz - 2 (x \, dx + y \, dy) . $$ {#eq:frb-reeb-form}
Bu formun sıfırı yoktur: $r = 1$ için ikinci terim $-2r \, dr \ne 0$ olur. $d\theta = -4(1 - r^2)(x \, dx + y \, dy) \wedge dz$ olduğundan $\theta \wedge d\theta$ içindeki her terim $dz$'yi ya da $x \, dx + y \, dy$'yi tekrar eder. Bu yüzden $\theta \wedge d\theta = 0$ olur ve $\ker\theta$ involütiftir. Silindirin içinde $\theta$, $dz - d\big( 1/(1 - r^2) \big)$ ifadesinin bir katıdır. Böylece içerideki yapraklar şu grafiklerdir:
$$ z = \frac{1}{1 - r^2} + c , \qquad r < 1 , $$ {#eq:frb-reeb-leaves}
Bunlar duvara yaklaşırken sınırsız yükselen kaselerdir. Duvarda $\ker\theta$ silindirin teğet düzlemidir ve bu bir yapraktır.

Form $z \mapsto z + 1$ dönüşümü altında değişmez, bu yüzden $z$ modulo $1$ alınarak dolu simit $D^2 \times S^1$ üzerine geçer. Dolu simit üzerindeki bu yapraklanmaya **Reeb yapraklanması** (Reeb foliation) denir. Sınır simidi bir yapraktır. Diğer her yaprak açık diskin bir kopyasıdır, yani bir düzlemdir ve sınır yaprağına yaklaşırken simidin etrafına sonsuz kez dolanır. @fig:frb-reeb içindeki resim yaprakları gösteriyor.

::: figure fig:frb-reeb {fig=g4-frb-reeb width=1.0}
Reeb yapraklanması. (a) Dolu silindirin $y = 0$ kesiti: birkaç $c$ için $z = 1/(1 - x^2) + c$ eğrileri ve bir yaprak olan duvarın iki doğrusu. (b) @eq:frb-reeb-leaves yapraklarından ikisi, dolu silindir içinde yarıdan kesilmiş yüzeyler olarak; duvar bir ızgarayla çizilmiştir. Yükseklikler küçültülmüş ölçekle çizilmiştir. Dolu simitte kaseler dolanır ve sınır simidine yaklaşır.
:::

$S^3$ küresi, $\mathbb{C}^2$ içinde $\lvert z_1 \rvert \le \lvert z_2 \rvert$ ve $\lvert z_1 \rvert \ge \lvert z_2 \rvert$ olan iki dolu simidin, $\lvert z_1 \rvert = \lvert z_2 \rvert$ simidi boyunca yapıştırılmış birleşimidir. $1/(1 - r^2)$ fonksiyonu uygun seçilirse, her birindeki Reeb yapraklanması yapıştırılarak $S^3$'ün yüzeylerle pürüzsüz bir yapraklanmasını verir. Reeb bunu tezinde buldu [@reeb1952]. Yaprakları bir simit ve düzlemlerdir.

::: check chk:frb-foliations
1. $\mathbb{R}^3 \setminus \{0\}$ üzerinde $\ker dz$ distribüsyonunun yaprakları nelerdir?
2. $\alpha = 1/2$ için @prop:frb-kronecker-leaves yapraklarından biri kapanmadan önce $u$ yönünde kaç kez dolanır?
3. @eq:frb-reeb-form içindeki $\theta$ formunun, $r = 1$ duvarında $-y \, \partial/\partial x + x \, \partial/\partial y$ ve $\partial/\partial z$ alanlarını sıfırladığını kontrol edin.
:::

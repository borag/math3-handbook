---
title: Akış programı
source: content/C7-combinatorial-optimization/04-flows-cuts/02-fcut-program.md
source_hash: "122fd796"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aşağıda dört köşeli küçük bir ağ ve bir yükseklik listesi var.

| yay | $s \to a$ | $s \to b$ | $a \to b$ | $a \to t$ | $b \to t$ |
| --- | --- | --- | --- | --- | --- |
| kapasite | 4 | 2 | 2 | 1 | 3 |
| yükseklik artışı | $0.4$ | $0.7$ | $0.3$ | $0.6$ | $0.3$ |

Yükseklikler $s$'de 0, $a$'da $0.4$, $b$'de $0.7$ ve $t$'de 1'dir. $s$'den $t$'ye değeri $k$ olan bir akış gitsin. Her birim 0 yüksekliğinden 1 yüksekliğine tırmanır. Akışın tamamı birlikte $k$ kadar tırmanır. Ama $s \to a$ yayı en çok 4 birimi $0.4$ kadar kaldırabilir ve öbür yaylar için de benzeri geçerlidir. Demek ki
$$ k \le 4 \cdot 0.4 + 2 \cdot 0.7 + 2 \cdot 0.3 + 1 \cdot 0.6 + 3 \cdot 0.3 = 5.1 . $$
Yükseklikler her akış için bir sınır verir. Bu kısım en iyi sınırı hangi yüksekliklerin verdiğini sorar ve cevap şudur: yalnızca 0 ve 1 olan yükseklikler. Bunlar kesimlerdir.

## Yayları adlandırılmış ağlar

Bu bölümde $D = (V, A)$, $n$ köşeli ve $m$ yaylı sonlu bir yönlü çizgedir. Her $a$ yayının bir $u(a) \ge 0$ kapasitesi vardır. @sec:fcut-costs kısmından itibaren bir $c(a)$ maliyeti de vardır. D12 kapasiteler için $c$ yazar (@def:flw-network). *C7'de $c$ harfi her zaman maliyet, $u$ ise kapasite demektir.* Paralel yaylara, ilmeklere ve iki köşe arasında iki yöndeki yaylara izin verilir. Köşe ikililerini değil, yayları adlandırırız, çünkü iki paralel yayın maliyetleri farklı olabilir.

$s$'den $t$'ye bir [[network-flow|akış]], yaylar üzerinde $0 \le f(a) \le u(a)$ olan ve her $v \ne s, t$ köşesinde korunumu sağlayan bir $f$ fonksiyonudur. Yaylar üzerindeki herhangi bir $f$ fonksiyonu için $f(B)$, $f$'nin yaylardan oluşan bir $B$ kümesi üzerindeki toplamı olsun. $v$'nin *fazlalığı*, gelenden gidenin çıkarılmasıyla bulunur:
$$ \operatorname{ex}_f(v) = f(\delta^-(v)) - f(\delta^+(v)) . $$ {#eq:fcut-excess}
Korunum $\operatorname{ex}_f(v) = 0$ der ve bir akışın değeri $-\operatorname{ex}_f(s) = \operatorname{ex}_f(t)$'dir. $s \in U$ ve $t \notin U$ olan bir $U$ $s$-$t$ kesiminin kapasitesi $u(\delta^+(U))$'dur. İlmekleri siler ve paralel yayları toplarsanız, aynı değerleri ve aynı kesimleri olan bir D12 ağı elde edersiniz. Demek ki D12'nin teoremleri burada geçerlidir.

$D_f$ [[residual-network|artık ağı]] da adlar kullanır. $f(a) < u(a)$ olan her $a = (v, w)$ yayı için, $v$'den $w$'ye giden ve boşluğu $u(a) - f(a)$ olan $a$ *ileri yayı* vardır. $f(a) > 0$ olan her $a$ yayı için, $w$'den $v$'ye giden ve boşluğu $f(a)$ olan $\bar a$ *ters yayı* vardır. Bir ileri yay boyunca $x$ birim göndermek $f(a)$'yı $x$ kadar artırmak, $\bar a$ boyunca göndermek ise $f(a)$'yı $x$ kadar azaltmak demektir. D12, $v$'den $w$'ye giden bütün yayların boşluklarını toplar (@def:flw-residual). Biz bunları ayrı tutarız.

## Dual

En büyük akışı, her yay için bir $f(a)$ bilinmeyeni olan bir doğrusal program olarak yazın:
$$ \max\ f(\delta^+(s)) - f(\delta^-(s)) \quad \text{kısıtlar:} \quad \operatorname{ex}_f(v) = 0 \ (v \ne s, t), \quad 0 \le f \le u . $$ {#eq:fcut-primal}
Bütün kapasitelerin sonlu olduğunu varsayın. @prop:pldy-duality önermesinin kuralları, her kapasite için bir $y(a) \ge 0$ bilinmeyeni ve her iç köşe için serbest bir $p(v)$ bilinmeyeni verir. İç köşeler için $\pi(v) = 1 - p(v)$, ayrıca $\pi(s) = 0$ ve $\pi(t) = 1$ alın. O zaman $a = (v, w)$ yayının kısıtı $\pi(w) - \pi(v) \le y(a)$ olur ve dual şudur:
$$ \min\ \sum_{a \in A} u(a)\, y(a) \quad \text{kısıtlar:} \quad y \ge 0, \quad \pi(s) = 0, \ \pi(t) = 1, \quad \pi(w) - \pi(v) \le y(a) . $$ {#eq:fcut-dual}
Demek ki $\pi$, $y$ uzunlukları için bir olurlu potansiyeldir ve $t$'yi $s$'nin 1 üstüne kaldırır. @thm:spst-duality gereğince bunu $\pi$ olmadan da söyleyebiliriz. *$s$'den $t$'ye giden her yolun uzunluğu en az 1 olacak biçimde $y \ge 0$ uzunlukları seçin ve $\sum u(a) y(a)$'yı küçük yapın*. Olurlu bir $(\pi, y)$ ikilisine *kesirli kesim* deriz. Bir $U$ $s$-$t$ kesimi özel bir durumdur: $U$ üzerinde $\pi = 0$, dışında $\pi = 1$, $U$'dan çıkan yaylar için $y(a) = 1$ alın.

Örnekte $y$ yükseklik artışıdır ve değer $5.1$'dir. Şimdi ağı bir $\theta$ yüksekliğinde kesin. $\theta$'nın altında, $\pi(v) < \theta$ olan köşelerin $U_\theta$ kümesi vardır.

| yükseklik | $U_\theta$ kümesi | ondan çıkan yaylar | kapasite |
| --- | --- | --- | --- |
| $0 < \theta \le 0.4$ | $\{s\}$ | $sa$, $sb$ | 6 |
| $0.4 < \theta \le 0.7$ | $\{s, a\}$ | $sb$, $ab$, $at$ | 5 |
| $0.7 < \theta \le 1$ | $\{s, a, b\}$ | $at$, $bt$ | 4 |

$\theta$, 0 ile 1 arasında düzgün dağılmış rastgele bir yükseklikse beklenen kapasite $0.4 \cdot 6 + 0.3 \cdot 5 + 0.3 \cdot 4 = 5.1$'dir. Bu, kesirli kesimin değeridir. Üç kesimden en az biri en çok ortalama kadar pahalı olmalıdır. Burada ikisi öyledir: 5 ve 4 ile. @fig:fcut-threshold yükseklikleri gösterir.

::: figure fig:fcut-threshold {fig=c7-fcut-threshold width=0.75}
Örnekteki kesirli kesim. Bir köşenin düşey konumu $\pi(v)$ yüksekliğidir ve bir yayın yanındaki sayı kapasitesidir. $0.55$ yüksekliğindeki kesikli çizgi $s$ ve $a$'yı $b$ ve $t$'den ayırır. Üç kalın yay onu yukarı doğru geçer ve kapasitelerinin toplamı 5'tir.
:::

::: theorem thm:fcut-lp-duality (Kesirli bir kesimden bir kesim) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$D$, $u \ge 0$ sonlu kapasiteleri olan bir yönlü çizge olsun ve $s \ne t$ olsun. $(\pi, y)$ bir kesirli kesim olsun ve $\theta$, $(0, 1]$ üzerinde düzgün dağılsın. O zaman $U_\theta = \{ v : \pi(v) < \theta \}$ her zaman bir $s$-$t$ kesimidir ve
$$ \mathbb{E}\, u(\delta^+(U_\theta)) \le \sum_{a \in A} u(a)\, y(a) . $$
Demek ki bir $\theta$ için $U_\theta$ kesimi $(\pi, y)$'den daha pahalı değildir. @eq:fcut-dual dualinin, bir kesim olan bir optimal çözümü vardır ve bunun değeri bir akışın en büyük değeridir.
:::

::: proof
$0 < \theta \le 1$ olduğundan $U_\theta$ kümesi $s$'yi içerir ve $t$'yi içermez. $a = (v, w)$ yayı ancak ve ancak $\pi(v) < \theta \le \pi(w)$ ise $U_\theta$'dan çıkar. Bu özelliği taşıyan $\theta$ sayıları, uzunluğu en çok $\max(0, \pi(w) - \pi(v)) \le y(a)$ olan bir aralık oluşturur. Demek ki $a$, $U_\theta$'dan en çok $y(a)$ olasılıkla çıkar. $u(a)$ ile çarpın ve bütün yaylar üzerinden toplayın. Bu, istenen eşitsizliktir. Rastgele bir sayı bazı sonuçlarda en çok beklenen değeri kadardır, dolayısıyla $u(\delta^+(U_\theta)) \le \sum u(a) y(a)$ olan bir $U_\theta$ kesimi vardır.

Kesimler sonlu sayıdadır. $U$ bir en ucuz kesim olsun. İspatladığımız gereğince hiçbir kesirli kesim $U$'dan ucuz değildir, dolayısıyla $U$ dual için optimaldir. $f = 0$ bir akış olduğundan @eq:fcut-primal programının olurlu çözümü vardır ve değeri en çok $u(\delta^+(s))$'dir. @prop:pldy-duality gereğince iki programın da değerleri aynı olan optimal çözümleri vardır. Demek ki bir akışın en büyük değeri $u(\delta^+(U))$'dur.
:::

Bu, @thm:flw-max-flow-min-cut teoremini dualiteyle ve artırıcı yollar olmadan yeniden ispatlar. Ayrıca *her* kesirli kesimin kayıpsız yuvarlanabildiğini gösterir. Bu nadirdir. Bölüm 3'te kapsayan ağacın kesim gevşetmesi 2'ye varan bir çarpan kaybettirir (@prop:spst-cut-gap).

$s$'den $t$'ye yol yoksa ne olur? O zaman en büyük değer 0'dır. $s$'nin ulaştığı köşelerin kümesi, hiçbir yayın çıkmadığı, kapasitesi 0 olan bir kesimdir. Peki bazı kapasiteler sonsuzsa? $s$'den $t$'ye giden her yolda kapasitesi sonlu bir yay varsa bir kesimin sonlu bir $K$ kapasitesi vardır. O zaman en büyük akış ve en küçük kesim değişmeden $\infty$'un yerine $K + 1$ koyabiliriz. Aksi hâlde yalnızca sonsuz kapasiteleri olan bir yol vardır ve değerin üst sınırı yoktur.

## Akışlar yollardan ve döngülerden oluşur

Bir akış, yaylar üzerindeki sayıların bir listesidir. Bir sürücü ise bir rota listesi ister. D12'de sonraki teorem, $s$'ye giren ya da $t$'den çıkan yayı olmayan ağlar için bir alıştırmadır (@exr:flw-decomposition).

::: theorem thm:fcut-decomposition (Akış ayrışımı) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$f \ge 0$, $D$'nin yayları üzerinde, bütün $v \ne s, t$ için $\operatorname{ex}_f(v) = 0$ olan ve değeri $k \ge 0$ olan bir fonksiyon olsun. $m'$, $f(a) > 0$ olan yayların sayısı olsun. O zaman, her birinin pozitif bir miktarı olan, $s$'den $t$'ye giden yollardan ve döngülerden oluşan en çok $m'$ parça vardır; öyle ki $f(a)$, $a$'yı içeren parçaların miktarlarının toplamıdır. Yolların miktarlarının toplamı $k$'dir. $f$ tam değerliyse miktarlar tam sayı olabilir. Fazlalık bütün köşelerde 0 ise döngüler yeter.
:::

::: proof
Bu ispatta $f(a) > 0$ olan bir yaya akış yayı denir. *Önce döngüleri çıkarın*. Akış yayları bir $C$ döngüsü içerdiği sürece $x$, $C$ üzerindeki en küçük $f(a)$ olsun; $C$'yi $x$ miktarıyla not edin ve $C$ üzerinde $f$'den $x$ çıkarın. Bütün fazlalıklar aynı kalır, dolayısıyla değer $k$ olarak kalır. $C$'nin en az bir akış yayı boşalır.

*Şimdi akış yayları döngü içermiyor.* Hiç akış yayı kalmadıysa $k = 0$'dır ve işimiz bitmiştir. Aksi hâlde herhangi bir akış yayıyla başlayın ve ileri gidin. Bir $v \ne s, t$ köşesine bir şey gelir, dolayısıyla ondan bir şey çıkar ve devam edebiliriz. Döngü olmadığından hiçbir köşe iki kez gelmez. Demek ki yürüyüş $s$'de ya da $t$'de biter. Aynı biçimde ilk yaydan geri gider ve $s$'de ya da $t$'de bitiririz. İki uç farklıdır, yine döngü olmadığı için. Demek ki her akış yayı, $s$'den $t$'ye ya da $t$'den $s$'ye giden ve akış yaylarından oluşan bir yolun üzerindedir. İki tür birlikte bulunamaz, çünkü $s$'den $t$'ye bir yol ile $t$'den $s$'ye bir yol bir döngü içerir.

Böyle bir $P$ yolu alın, $x$ onun üzerindeki en küçük $f(a)$ olsun, yolu not edin ve çıkarın. Yine bir akış yayı boşalır ve yenisi ortaya çıkmaz. Bunu $f = 0$ olana kadar yineleyin. Bütün yolların yönü aynıdır. $t$'den $s$'ye gitselerdi $k$ değeri, miktarların toplamının eksilisi, yani negatif olurdu. Demek ki bütün yollar $s$'den $t$'ye gider ve miktarlarının toplamı $k$'dir.

Her adım $m'$ akış yayından en az birini boşaltır, dolayısıyla en çok $m'$ parça vardır. Miktarlar $f$'den çıkarmalarla elde edilir, dolayısıyla $f$ tam değerliyse tam sayıdırlar. Bütün fazlalıklar 0 ise $k = 0$'dır ve döngülerden sonra hiçbir şey kalmaz.
:::

Yollardan ve döngülerden oluşan bu listeye $f$'nin bir **akış ayrışımı** (flow decomposition) denir. Parçaları hızlı bulmak için akış yayları boyunca yürüyün; önce $s$'den, daha sonra, $s$'den bir şey çıkmadığında, herhangi başka bir köşeden başlayın. Bir köşe iki kez gelirse bu döngüyü çıkarın. Yürüyüş $t$'deyse ve $t$'den hiçbir akış yayı çıkmıyorsa bu yolu çıkarın. Her köşe, kendisinden çıkan yaylardan hâlâ akışı olan ilkini hatırlar. O zaman bir döngü ya da bir yol bulmak, boş yaylar üzerindeki adımlar dışında $O(n)$ adım sürer. Boş bir yaya akış hiçbir zaman geri gelmez, dolayısıyla bunlar toplamda $O(m)$'dir. Hepsi birlikte $O(nm)$ eder.

::: example ex:fcut-decomposition (Dokuz yay için dört parça)
Değeri 4 olan bir akışın miktarları $sa$ 3, $sb$ 1, $ac$ 2, $ad$ 1, $bc$ 2, $cd$ 1, $db$ 1, $ct$ 3 ve $dt$ 1'dir. $c \to d$, $d \to b$ ve $b \to c$ yayları bir döngü oluşturur. Onu 1 miktarıyla çıkarın. Geri kalan, miktarı 2 olan $s, a, c, t$ yolu, miktarı 1 olan $s, a, d, t$ yolu ve miktarı 1 olan $s, b, c, t$ yoludur. Yolların miktarlarının toplamı 4'tür. @fig:fcut-decomposition parçaları gösterir. Ayrışım tek değildir. Aynı akış, her birinin miktarı 1 olan $s, a, d, b, c, t$ ve $s, a, c, d, t$ ve $s, a, c, t$ ve $s, b, c, t$ yollarının toplamıdır; bunda hiç döngü yoktur.
:::

::: figure fig:fcut-decomposition {fig=c7-fcut-decomposition width=0.95}
Solda: değeri 4 olan bir akış. Bir yayın üzerindeki sayı akışıdır. Sağda: aynı akış, miktarı 1 olan ve noktalı çizilen bir döngü ile üç yolun toplamı olarak. Kalın düz çizgili $s, a, c, t$ yolunun miktarı 2'dir. İnce düz çizgili $s, a, d, t$ yolunun ve kesikli $s, b, c, t$ yolunun miktarı 1'er birimdir.
:::

@sec:fcut-costs kısmında teoremi iki akışın *farkı* için kullanırız.

::: check chk:fcut-program
1. Örnekte $b$'nin yüksekliğini $0.4$ yapın, öbürlerini olduğu gibi bırakın. Kesirli kesimin değeri nedir ve hangi kesimleri içerir?
2. @thm:fcut-lp-duality teoreminin ispatı, $\theta = 0$'a izin verilmediğini nerede kullanır?
3. Bir akışın değeri 0'dır ve kendisi sıfır değildir. Ayrışımı nasıl görünür?
:::

---
title: "İntegral çözümleri"
source: content/N9-partial-differential-equations/10-conservation-laws/02-pcs-integral.md
source_hash: "bb7c9bf7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:pfo-generalized kısmındaki gibi, denklemi kompakt destekli bir $\psi \in C^1(\mathbb{R} \times [0, \infty))$ fonksiyonuyla çarparız; $\psi$'nin $t = 0$'daki değerleri $0$ olmayabilir. $u$, $\mathbb{R} \times [0, \infty)$ üzerinde $C^1$ sınıfından bir çözümse, kısmi integrasyon bütün türevleri $\psi$'ye taşır. Geriye kalan denklem sınırlı fonksiyonlar için anlamlıdır.

::: definition def:pcs-integral-solution (İntegral çözümü)
$f \in C^1(\mathbb{R})$ olsun ve $g$, $\mathbb{R}$ üzerinde sınırlı ve ölçülebilir olsun. $\mathbb{R} \times (0, \infty)$ üzerinde sınırlı ve ölçülebilir bir $u$ fonksiyonuna, şu eşitlik sağlanıyorsa, @eq:pcs-law denkleminin bir **integral çözümü** (integral solution) denir:
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt + \int_{-\infty}^\infty g(x)\psi(x, 0) \, dx = 0 $$ {#eq:pcs-integral}
Eşitlik, $\mathbb{R} \times [0, \infty)$ üzerindeki kompakt destekli her $C^1$ $\psi$ fonksiyonu için sağlanmalıdır.
:::

::: lean def:pcs-integral-solution
:::

Birçok kitap *zayıf çözüm* der. Tanım, $u$'nun ölçüsü $0$ olan bir küme üzerindeki değişikliklerini dikkate almaz. Bir açık küme üzerinde $C^1$ sınıfından olan bir integral çözümü, orada denklemi çözer: bu küme üzerindeki $\psi$ test fonksiyonları için @eq:pcs-integral, $\iint (u_t + f(u)_x)\psi = 0$ verir, dolayısıyla sürekli $u_t + f(u)_x$ fonksiyonu $0$'dır.

Uygulamada, $t > 0$ için denklemi ve verileri ayrı ayrı kontrol ederiz. Bir $w(t)$ fonksiyonu için, ölçüsü $0$ olan öyle bir $N \subset (0, \infty)$ kümesi varsa ki $t \notin N$ olmak üzere $t \to 0$ iken $w(t) \to c$ olsun, *hemen her $t$ için* $t \to 0$ iken $w(t) \to c$ yazarız.

::: lemma lem:pcs-start (Veriler) {lean="none: needs a cutoff in time with integrals of the data over bounded intervals, a computation not done here"}
$u$ sınırlı ve ölçülebilir olsun, $\mathbb{R} \times (0, \infty)$ üzerindeki bütün $\psi$ test fonksiyonları için $\iint (u\psi_t + f(u)\psi_x) \, dx \, dt = 0$ olsun ve şu sağlansın:
$$ \int_{-R}^R |u(x, t) - g(x)| \, dx \to 0 \quad \text{şu durumda: } t \to 0 \text{, şunlar için: hemen her } t , \text{ her } R > 0 . $$ {#eq:pcs-data}
O zaman $u$, @eq:pcs-law denkleminin bir integral çözümüdür.
:::

::: proof
$\psi$ tanımdaki gibi olsun ve $\chi_\delta \in C^1(\mathbb{R})$, $t \le \delta$ için $0$, $t \ge 2\delta$ için $1$ olan azalmayan bir fonksiyon olsun. O zaman $\psi\chi_\delta$ bir test fonksiyonudur, dolayısıyla şu elde edilir:
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \chi_\delta \, dx \, dt + \int_\delta^{2\delta} \chi_\delta'(t) \Big( \int u\psi \, dx \Big) dt = 0 . $$
$\delta \to 0$ iken birinci terim, baskın yakınsaklık gereğince, $\chi_\delta$'sız integrale yakınsar. @eq:pcs-data gereğince ikinci terimin içteki integrali, hemen her $t$ için, $t \to 0$ iken $\int g(x)\psi(x, 0) \, dx$'e yakınsar. $\chi_\delta' \ge 0$ ve $\int \chi_\delta' = 1$ olduğundan ikinci terim, bu değerlerin $[\delta, 2\delta]$ üzerindeki bir ortalamasıdır ve limiti aynıdır.
:::

## Bir sıçramanın hızı

Şimdi $u$, $\sigma$ bir $I$ açık aralığı üzerinde $C^1$ sınıfından olmak üzere, bir $x = \sigma(t)$ eğrisi boyunca sıçrasın. $D \subset \mathbb{R} \times I$, eğrinin bir parçasını içeren bir açık küme, $D_-$ ve $D_+$ de $D$'nin $x < \sigma(t)$ ve $x > \sigma(t)$ olan parçaları olsun. Şunlar sağlanıyorsa $u$'nun $D$'de eğri boyunca bir sıçraması vardır deriz:

- $u$ sınırlıdır ve $D_-$'de ve $D_+$'da $u_t + f(u)_x = 0$ ile $C^1$ sınıfındandır;
- $x \to \sigma(t)$ için $u(x, t)$'nin soldan ve sağdan $u_-(t)$ ve $u_+(t)$ limitleri eğrinin $D$'deki her noktasında vardır ve $t$'ye göre süreklidir.

Sıçrama $0$ olabilir: $u_- = u_+$ olmasına izin veririz. Bir $q$ niceliği için, sağdaki değer eksi soldaki değer için $[q] = q_+ - q_-$ yazarız. Örneğin $[f(u)] = f(u_+) - f(u_-)$'dir. @fig:pcs-jump içindeki resim durumu gösteriyor.

::: figure fig:pcs-jump {fig=n9-pcs-jump width=0.6}
$(x, t)$ düzleminde, solda $u_-$ ve sağda $u_+$ limitleriyle bir $x = \sigma(t)$ eğrisi. $(1, -\sigma'(t))$ vektörü eğriye normaldir. Disk, bir test fonksiyonunun desteğidir.
:::

::: theorem thm:pcs-rankine-hugoniot (Bir sıçramanın hızı) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
$f \in C^1(\mathbb{R})$ olsun ve $u$'nun $D$'de $x = \sigma(t)$ eğrisi boyunca bir sıçraması olsun. O zaman
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( \sigma'(t) \, [u] - [f(u)] \big) \, \psi(\sigma(t), t) \, dt $$ {#eq:pcs-jump-integral}
eşitliği $D$ üzerindeki her $\psi$ test fonksiyonu için geçerlidir. Demek ki sol taraf bütün bu $\psi$'ler için ancak ve ancak
$$ \sigma'(t) \, [u] = [f(u)] $$ {#eq:pcs-rankine-hugoniot}
eşitliği eğrinin $D$'deki her noktasında sağlanıyorsa $0$'dır.
:::

::: proof
Önce $x < \sigma(t) - \varepsilon$ üzerinde integral alırız, sonra $\varepsilon \to 0$ alırız ve aynısını sağda yaparız.

$\psi$, $D$ üzerinde bir test fonksiyonu olsun ve $D$'nin dışında $u\psi = 0$ koyun. $D_-$ üzerinde denklem $u\psi_t + f(u)\psi_x = (u\psi)_t + (f(u)\psi)_x$ verir.

$\varepsilon > 0$ ve $t \in I$ için $m(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} u\psi \, dx$ olsun. $u\psi$ fonksiyonu $x < \sigma(t)$ üzerinde $C^1$ sınıfındandır ve büyük $|x|$ için $0$'dır. Demek ki $m$ türevlenebilirdir ve $I$'nın uçlarının yakınında $0$'dır. Türevi şudur:
$$ m'(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} (u\psi)_t \, dx + \sigma'(t) \, (u\psi)(\sigma(t) - \varepsilon, t) . $$
$(f(u)\psi)_x$'in aynı yarı doğru üzerindeki integrali $(f(u)\psi)(\sigma(t) - \varepsilon, t)$'dir. İki terimi toplar ve $t$ üzerinden integral alırız. $\int_I m' \, dt = 0$ olduğundan şu elde edilir:
$$ \int_I \int_{-\infty}^{\sigma(t) - \varepsilon} \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( f(u) - \sigma'(t)u \big) \, \psi \, \Big|_{x = \sigma(t) - \varepsilon} \, dt . $$
Şimdi $\varepsilon \to 0$ olsun. İntegrallenen bütün fonksiyonlar sınırlıdır ve $\varepsilon$'a bağlı olmayan kompakt bir kümenin dışında $0$'dır. Demek ki baskın yakınsaklık, sol tarafta $x < \sigma(t)$ üzerindeki integrali, sağ tarafta ise $f(u_-) - \sigma'u_-$ çarpı $\psi(\sigma(t), t)$'yi verir.

$x > \sigma(t)$ yarı doğrusu üzerinde sınır terimlerinin işaretleri terstir, dolayısıyla bu parça $-(f(u_+) - \sigma'u_+)$ verir. Toplam @eq:pcs-jump-integral eşitliğidir. @eq:pcs-jump-integral içindeki parantez $0$ ise sol taraf da $0$'dır. Parantez eğrinin bir noktasında $0$ değilse, sürekli olduğu için bu noktanın yakınında işareti değişmez. Noktanın çevresinde küçük bir desteği olan ve orada $\psi > 0$ olan bir $\psi \ge 0$ test fonksiyonu için integral $0$ değildir.
:::

@eq:pcs-rankine-hugoniot denklemine **Rankine-Hugoniot koşulu** (Rankine-Hugoniot condition) denir. $[u] \ne 0$ için, bir sıçramanın $s = \sigma'$ hızının şu olduğunu söyler:
$$ s = \frac{f(u_+) - f(u_-)}{u_+ - u_-} , $$ {#eq:pcs-speed}
bu, $f$'nin grafiğinin $u_-$ ile $u_+$ arasındaki kirişinin eğimidir. Ortalama değer teoremi gereğince bu, $u_-$ ile $u_+$ arasındaki bir $w$ değerinin $f'(w)$ hızıdır.

::: example ex:pcs-speeds (İki akı)
1. Burgers denklemi için $s = \frac{u_+^2 - u_-^2}{2(u_+ - u_-)} = \frac12 (u_- + u_+)$, yani iki değerin ortalamasıdır. $x < 0$ için $1$, $x > 0$ için $0$ verilerinin, $x < \frac t2$ için $u = 1$ ve $x > \frac t2$ için $u = 0$ olan integral çözümü vardır. $\int |u(x, t) - g| \, dx = \frac t2$ olduğundan veriler @eq:pcs-data anlamında alınır.
2. Trafik akısı için $s = 1 - u_- - u_+$'dır. $u_- = \alpha$ ve $u_+ = 1$ ile bu $-\alpha$'dır, yani @sec:pcs-opening kısmındaki kuyruğun sonunun hızıdır.
:::

$[u] = 0$ ise koşul her eğri için sağlanır. Demek ki bir eğrinin iki yanında denklemi çözen sürekli bir fonksiyon, türevleri sıçrasa bile, integral denklemini sağlar.

İleride birkaç eğri bir $p$ noktasında buluşacak. Bir tek noktanın zararı yoktur. $u$ sınırlı olsun ve integral denklemi, desteği $p$'yi içermeyen bütün test fonksiyonları için sağlansın. $\omega_r$, $0 \le \omega_r \le 1$ ve $|\nabla \omega_r| \le \frac2r$ olmak üzere, $p$ çevresindeki $r$ yarıçaplı disk üzerinde $0$, $2r$ yarıçaplı diskin dışında $1$ olan bir $C^1$ fonksiyonu olsun. $\psi\omega_r$'yi kullanırız. $\nabla \omega_r$'li terimler, alanı $4\pi r^2$ olan bir küme üzerinde en çok $\frac1r$'nin bir sabit katıdır, dolayısıyla $r$ ile birlikte $0$'a yakınsar. $\psi$ için integral denklemi bundan çıkar. Aynı akıl yürütme @sec:pcs-entropy kısmının eşitsizlikleri için de işler.

::: pitfall pit:pcs-multiply (Aynı pürüzsüz denklem, başka bir yasa)
Burgers denklemini $u$ ile çarpın. Pürüzsüz $u$ için, elde edilen $(\frac12 u^2)_t + (\frac13 u^3)_x = 0$, $u \ne 0$ olduğu yerde denktir. Sıçramalar için bu, hızı başka olan başka bir yasadır (@exr:pcs-other-law). Hangi yasanın doğru olduğuna, korunan nicelik karar verir.
:::

::: check chk:pcs-integral
1. $\frac12 u^2$ ve $u^3$ akıları için $u_- = 2$'den $u_+ = -1$'e bir sıçramanın hızını bulun.
2. $f(u) = bu$ olsun. Hangi hızlar mümkündür? @ex:pfo-jump ile karşılaştırın.
3. $x < \frac t2$ için $u = 0$ ve $x > \frac t2$ için $u = 1$, Burgers denkleminin bir integral çözümü müdür?
:::

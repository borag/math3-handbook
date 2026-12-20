---
title: Kafesler ve periyotlar
source: content/N5-complex-analysis/13-elliptic/01-ell-lattices.md
source_hash: "66c14edd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerinde bir $f$ fonksiyonunun her $z$ için $f(z + \omega) = f(z)$ oluyorsa $\omega$ periyoduna sahip olduğu söylenir. Üstel fonksiyonun periyodu $2\pi i$'dir ve bütün periyotları $2\pi i n$ katlarıdır. Bu kısım, periyotlar iki yönde uzandığında bir fonksiyonun sahip olabileceği periyot kümelerini ve böyle bir fonksiyonun üzerinde yaşadığı yüzeyi anlatır.

## Kafesler

::: definition def:ell-lattice (Kafes)
$\omega_1, \omega_2 \in \mathbb{C}$ sayıları $\mathbb{R}$ üzerinde doğrusal bağımsız olsun, yani $\omega_1 \ne 0$ ve $\omega_2 / \omega_1 \notin \mathbb{R}$ olsun. $\omega_1$ ve $\omega_2$ ile gerilen **kafes** (lattice) şu kümedir:
$$ \Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2 = \{ m \omega_1 + n \omega_2 : m, n \in \mathbb{Z} \} . $$ {#eq:ell-lattice}
$(\omega_1, \omega_2)$ ikilisi $\Lambda$'nın bir tabanıdır.
:::

Bir kafes, $\mathbb{C}$ toplamsal grubunun bir alt grubudur. $\omega_2 / \omega_1$ üzerindeki koşul, noktaları gerçek doğru üzerinde duran ve $0$'a istenildiği kadar yaklaşan $\mathbb{Z} + \mathbb{Z} \sqrt2$ gibi kümeleri dışarıda bırakır. Bir kafesin noktaları birbirinden uzak durur ve bir sonraki lemma bunu kesin hâle getirir. Şu gösterimleri kullanıyoruz:
$$ A = |\operatorname{Im}(\bar\omega_1 \omega_2)| , \qquad h = \frac{A}{\max(|\omega_1|, |\omega_2|)} . $$ {#eq:ell-height}
$A$ sayısı, kenarları $\omega_1$ ve $\omega_2$ olan paralelkenarın alanıdır ve bağımsızlık nedeniyle $A > 0$'dır.

::: lemma lem:ell-lattice-bound (Kafes noktaları birbirinden uzak durur)
Her $m, n$ tam sayısı için şu eşitsizlik geçerlidir:
$$ |m \omega_1 + n \omega_2| \ge h \max(|m|, |n|) . $$ {#eq:ell-lattice-bound}
Özel olarak, sınırlı bir küme $\Lambda$'nın yalnızca sonlu sayıda noktasını içerir ve $\omega \in \Lambda \setminus \{ 0 \}$ için $|\omega| \ge h$'dir.
:::

::: proof
$m \omega_1 + n \omega_2$ noktasının $\mathbb{R} \omega_1$ doğrusuna uzaklığı, tabanı $|\omega_1|$ ve alanı $|n| A$ olan bir paralelkenarın yüksekliğidir, yani $|n| A / |\omega_1|$'dir. Aynı biçimde $\mathbb{R} \omega_2$ doğrusuna uzaklık $|m| A / |\omega_2|$'dir. Bir noktanın modülü, $0$'dan geçen herhangi bir doğruya uzaklığından küçük değildir. Bu yüzden $|m \omega_1 + n \omega_2| \ge \max(|n| A / |\omega_1|, |m| A / |\omega_2|) \ge h \max(|m|, |n|)$. Yarıçapı $R$ olan bir disk $m \omega_1 + n \omega_2$ noktasını yalnızca $\max(|m|, |n|) \le R / h$ ise içerebilir ve bu yalnızca sonlu sayıda ikiliye izin verir.
:::

Farklı tabanlar aynı kafesi gerebilir. $(\omega_1 + \omega_2, \omega_2)$ ikilisi $(\omega_1, \omega_2)$ ile aynı kafesi gerer, ama $(2\omega_1, \omega_2)$ daha küçük bir kafes gerer. @sec:ell-modular kısmında bir kafesin bütün tabanları betimleniyor.

İki yönde periyodu olan bir fonksiyonun periyot kümesi her zaman bir kafestir. $f$, $\mathbb{C}$ üzerinde sabit olmayan bir meromorf fonksiyon olsun. Periyotları $\mathbb{C}$'nin bir alt grubunu oluşturur ve bu alt grup ayrıktır. $\omega_k \ne 0$ periyotları $0$'a yaklaşsaydı, $f$'nin holomorf olduğu bir $z_0$ noktasında $f(z_0 + \omega_k) = f(z_0)$ olurdu ve özdeşlik teoremi (@thm:cif-identity) gereğince $f$ sabit olurdu. $\mathbb{C}$'nin ayrık bir alt grubu $\{ 0 \}$, bir $\mathbb{Z} \omega$ grubu ya da bir kafestir. İspat @exr:ell-period-group alıştırmasında isteniyor.

## Eliptik fonksiyonlar

::: definition def:ell-elliptic-function (Eliptik fonksiyon)
$\Lambda$ bir kafes olsun. $\Lambda$ için bir **eliptik fonksiyon** (elliptic function), her $z \in \mathbb{C}$ ve her $\omega \in \Lambda$ için $f(z + \omega) = f(z)$ olan, $\mathbb{C}$ üzerinde bir meromorf $f$ fonksiyonudur.
:::

Bir tabanın iki periyodu olan $\omega_1$ ve $\omega_2$'yi denetlemek yeterlidir, çünkü her kafes noktası bunların ve negatiflerinin bir toplamıdır. $\Lambda$ için eliptik fonksiyonların toplamları, çarpımları ve oranları, payda sıfır fonksiyonu olmadıkça $\Lambda$ için eliptiktir. Böylece $\Lambda$ için eliptik fonksiyonlar, sabitleri içeren bir cisim oluşturur. Eliptik bir fonksiyonun türevi eliptiktir: $f(z + \omega) = f(z)$ eşitliğinin türevini alın. Aynı anlamda [çift periyotlu fonksiyon]{.idx} adı da kullanılır.

Ölçek değişikliği eliptik fonksiyonları bir kafesten ötekine taşır. $f$, $\Lambda$ için eliptikse ve $c \ne 0$ ise $g(z) = f(z / c)$, $c \Lambda$ kafesi için eliptiktir, çünkü $g(z + c \omega) = f(z/c + \omega) = g(z)$.

Şimdiye kadar sabit olmayan hiçbir eliptik fonksiyon bilmiyoruz. @sec:ell-liouville kısmında böyle bir fonksiyonun kutupları olması gerektiği gösteriliyor, @sec:ell-weierstrass-p kısmında ise her kafes noktasında çift katlı bir kutbu olan bir fonksiyon kuruluyor.

## Temel paralelkenarlar

::: definition def:ell-fundamental-parallelogram (Temel paralelkenar)
$(\omega_1, \omega_2)$, $\Lambda$'nın bir tabanı ve $a \in \mathbb{C}$ olsun. köşesi $a$ olan **temel paralelkenar** (fundamental parallelogram) şudur:
$$ P_a = \{ a + s \omega_1 + t \omega_2 : 0 \le s < 1 , \ 0 \le t < 1 \} . $$ {#eq:ell-parallelogram}
:::

@fig:ell-opening içindeki resim, eğik tabanlı bir kafes için $P_0$'ı gösteriyor. $\omega_1$ ve $\omega_2$, $\mathbb{R}$ üzerinde $\mathbb{C}$ için bir taban oluşturduğundan düzlemin her $z$ noktası, gerçek $s, t$ ile $z = a + s \omega_1 + t \omega_2$ biçiminde yazılabilir. $m = \lfloor s \rfloor$ ve $n = \lfloor t \rfloor$ ile $z - m \omega_1 - n \omega_2$ noktası $P_a$ içinde kalır. Bu nokta, $P_a$'nın $z$'den bir kafes noktası kadar farklı olan tek noktasıdır, çünkü $P_a$'nın iki noktası, $|s|, |t| < 1$ olmak üzere $s \omega_1 + t \omega_2$ kadar farklıdır. Böylece $\omega \in \Lambda$ olmak üzere $P_a + \omega$ ötelenmiş kopyaları düzlemi çakışmadan örter.

Bu yüzden bir eliptik fonksiyon, bir temel paralelkenar üzerindeki değerleriyle belirlenir. $\bar P_a$ kapanışı üzerindeki değerleri, $P_a$ üzerindeki değerleridir, çünkü $\bar P_a$'nın sınırında olup $P_a$ içinde olmayan bir nokta, $P_a$'nın bir noktasından bir periyot kadar farklıdır.

## Tor

$z, w \in \mathbb{C}$ noktaları, $z - w \in \Lambda$ ise $\Lambda$ modülüne göre denktir ve $z \equiv w$ diye yazılır. $\Lambda$ bir grup olduğundan bu bir denklik bağıntısıdır.

::: definition def:ell-torus (Karmaşık tor)
$\Lambda$ kafesinin **karmaşık tor**u (complex torus), $[z] = z + \Lambda$ denklik sınıflarının $\mathbb{C} / \Lambda$ kümesidir. Ona $d([z], [w]) = \min_{\omega \in \Lambda} |z - w - \omega|$ metriğini veririz.
:::

@lem:ell-lattice-bound gereğince $z - w$'ye yalnızca sonlu sayıda $\omega$ yaklaştığından minimum vardır. Her sınıf $P_a$ ile tek bir noktada kesişir, bu yüzden tor, karşılıklı kenarları özdeşleştirilmiş kapalı $\bar P_a$ paralelkenarıdır. Alt kenar, $\omega_2$ ötelemesiyle üst kenara, sol kenar da $\omega_1$ ötelemesiyle sağ kenara yapıştırılır. @fig:ell-torus içindeki resim yapıştırmayı ve ortaya çıkan yüzeyi gösterir.

::: figure fig:ell-torus {fig=n5-ell-torus width=1}
Solda: eşit oklu kenarları özdeşleştirilmiş bir temel paralelkenar. Sağda: yapıştırmanın verdiği yüzey. Alt kenar dış çember olur, sol kenar tüpün çevresindeki küçük bir çember olur ve dört köşe tek bir nokta olur.
:::

$z \mapsto [z]$ izdüşümü süreklidir ve kompakt $\bar P_a$ kümesini tor üzerine gönderir, bu yüzden tor kompakttır. $\Lambda$ için bir $f$ eliptik fonksiyonu, tor üzerinde $\mathbb{C} \cup \{ \infty \}$ değerli bir $[z] \mapsto f(z)$ fonksiyonu tanımlar. Her noktanın yakınında izdüşüm, küçük bir diskten tordaki bir komşuluğa bire bir örten bir dönüşümdür. Bu disklerle tor bir Riemann yüzeyi olur ve $\Lambda$ için eliptik fonksiyonlar onun üzerindeki meromorf fonksiyonlardır. Bu dile ihtiyacımız yok. Sonucuna ihtiyacımız var: eliptik bir fonksiyon, kompakt bir küme üzerindeki fonksiyon gibi davranır.

Torun aritmetiği $\mathbb{C}$'den gelir. $[z] + [w] = [z + w]$ toplamı, sınıflardan seçilen noktalara bağlı değildir, bu yüzden $\mathbb{C} / \Lambda$ bir değişmeli gruptur. @sec:ell-curves kısmında bu grup yasası bir kübik eğri üzerinde yeniden bulunuyor.

::: check chk:ell-lattices
(a) $\mathbb{Z} (1 + i) + \mathbb{Z} (1 - i)$, $\mathbb{Z} + \mathbb{Z} i$ kafesine eşit midir? (b) $\omega_1 = 2$, $\omega_2 = 1 + 3i$ tabanı için @eq:ell-height içindeki $A$ alanını ve $h$ sayısını bulun. (c) $1, i$ tabanı için $P_0$'ın hangi noktası $\frac52 - \frac{7}{3} i$ ile denktir?
:::

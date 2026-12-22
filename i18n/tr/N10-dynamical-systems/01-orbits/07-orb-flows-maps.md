---
title: Akışlardan dönüşümlere
source: content/N10-dynamical-systems/01-orbits/07-orb-flows-maps.md
source_hash: "6e0b4fe9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Poincaré, diferansiyel denklemlerin periyodik yörüngeleriyle ilgili soruları dönüşümlerle ilgili sorulara çevirdi. N4, düzlemdeki bir çevrim için dönüş dönüşümünü kurdu (@def:pbt-poincare-map). Bu kısım onu her boyutta kurar, her homeomorfizmanın bu yolla ortaya çıktığını gösterir ve kitabın geri kalanının neden çoğunlukla dönüşümlerle çalıştığını açıklar.

## $\mathbb{R}^n$ içinde Poincaré dönüşümü

$\mathbf{x}' = \mathbf{f}(\mathbf{x})$, açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde $\mathbf{f}$ fonksiyonu $C^1$ sınıfından olan otonom bir sistem ve $\varphi_t$ onun akışı olsun. $\Gamma$, $\mathbf{p}$ noktasından geçen, periyodu $T > 0$ olan bir periyodik yörünge olsun. $\mathbf{p}$ noktasından geçen bir *kesit*, normali $\mathbf{n}$ olan şu hiperdüzlemin bir parçasıdır:
$$ \Sigma = \{ \mathbf{x} : \mathbf{n} \cdot (\mathbf{x} - \mathbf{p}) = 0 \} $$
Burada $\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0$ olmalıdır; böylece yörünge $\Sigma$'yı $\mathbf{p}$ noktasında keser ve onun boyunca kaymaz. Düzlemde $\Sigma$, N4'teki transversaldir.

::: theorem thm:orb-poincare-map (Poincaré dönüşümü)
Bu koşullarda, $\Sigma$ içinde $\mathbf{p}$ noktasının açık bir $U$ komşuluğu ile $\tau(\mathbf{p}) = T$ olan ve her $\mathbf{x} \in U$ için $\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$ koşulunu sağlayan $C^1$ sınıfından bir $\tau \colon U \to \mathbb{R}$ fonksiyonu vardır. $U$'dan $\Sigma$'ya giden şu dönüşüm $C^1$ sınıfındandır:
$$ P(\mathbf{x}) = \varphi_{\tau(\mathbf{x})}(\mathbf{x}) $$ {#eq:orb-poincare-map}
Ayrıca $P(\mathbf{p}) = \mathbf{p}$ olur. $U$ yeterince küçükse $\tau(\mathbf{x})$, $\mathbf{x}$ noktasının çözümünün $\mathbf{p}$ yakınında $\Sigma$ ile kesiştiği ilk $t > 0$ anıdır.
:::

::: proof
N4'teki @thm:dep-differentiable gereğince akış, $(T, \mathbf{p})$ noktasını içeren açık bir kümede $C^1$ sınıfındandır. Şunu tanımlayalım:
$$ G(t, \mathbf{x}) = \mathbf{n} \cdot (\varphi_t(\mathbf{x}) - \mathbf{p}) . $$
O zaman $G$, $C^1$ sınıfındandır, $G(T, \mathbf{p}) = \mathbf{n} \cdot (\mathbf{p} - \mathbf{p}) = 0$ olur ve şu eşitsizlik geçerlidir:
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\varphi_T(\mathbf{p})) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) \ne 0 . $$
Kapalı fonksiyon teoremi (@thm:bder-implicit-function; değişken $\mathbf{x} \in \mathbb{R}^n$, bilinmeyen $t \in \mathbb{R}$) gereğince, $\mathbb{R}^n$ içinde $\mathbf{p}$ noktasının bir komşuluğunda tanımlı, $\tau(\mathbf{p}) = T$ ve $G(\tau(\mathbf{x}), \mathbf{x}) = 0$ koşullarını sağlayan $C^1$ sınıfından bir $\tau$ fonksiyonu vardır. Yani $\varphi_{\tau(\mathbf{x})}(\mathbf{x}) \in \Sigma$ olur. $\Sigma$ ile sınırlamak $U$'yu verir ve $P$, $C^1$ dönüşümlerinin bir bileşkesidir.

Son iddia için: $T$ en küçük periyot olduğundan, $\varepsilon \le t \le T - \varepsilon$ için $\varphi_t(\mathbf{p})$ noktası $\mathbf{p}$ noktasından pozitif bir uzaklıkta kalır. Akışın sürekliliği nedeniyle $\mathbf{x}$, $\mathbf{p}$ noktasına yakınken bu $t$ değerleri için $\varphi_t(\mathbf{x})$ noktası $\mathbf{p}$ noktasının bir komşuluğundan uzak kalır. $0 < t < \varepsilon$ için ve $T$ yakınındaki $t$ için $t \mapsto G(t, \mathbf{x})$ fonksiyonu kesin monotondur, çünkü $\partial_t G$ değeri $\mathbf{n} \cdot \mathbf{f}(\mathbf{p})$ değerine yakındır. Bu yüzden çözüm, $[0, \tau(\mathbf{x})]$ zaman aralığında $\Sigma$ ile $\mathbf{p}$ yakınında yalnızca $t = 0$ anında ve $t = \tau(\mathbf{x})$ anında kesişir.
:::

@eq:orb-poincare-map ile verilen $P$ dönüşümü, N4'teki Poincaré dönüşümünün $\mathbb{R}^n$ için olan sürümüdür. Boyutu $n - 1$ olan bir hiperdüzlem parçasının hiperdüzleme dönüşümüdür. $\mathbf{p}$ sabit noktası periyodik yörüngedir ve $P$ dönüşümünün $k$ periyotlu bir periyodik noktası, kapanmadan önce $\Sigma$'yı $\mathbf{p}$ yakınında $k$ kez kesen bir periyodik yörüngedir. $P$ dönüşümünün bir yörüngesi, bir çözümün art arda kesişimlerini kaydeder ve çözümün arada ne yaptığını unutur.

::: example ex:orb-poincare-cylinder
$(r, \theta, z)$ silindirik koordinatlarında şu sistemi ele alın:
$$ r' = a r (1 - r) , \qquad \theta' = 1 , \qquad z' = -b z , $$
burada $a = 0.12$ ve $b = 0.1$ olsun. $r = 1$, $z = 0$ çemberi, periyodu $2\pi$ olan bir periyodik yörüngedir. $\theta = 0$ kesitini, yani pozitif $x$ ekseninden geçen yarı düzlemi alın. Her çözüm ona $2\pi$ zaman sonra geri döner ve $r$ için lojistik denklemi çözmek şu Poincaré dönüşümünü verir:
$$ P(r, z) = \Big( \frac{r E}{1 - r + r E} , \, z e^{-2\pi b} \Big) , \qquad E = e^{2\pi a} . $$
$(1, 0)$ sabit noktasındaki türevi, köşegen elemanları $e^{-2\pi a} = 0.47$ ve $e^{-2\pi b} = 0.53$ olan köşegen matristir. Yani sabit nokta çeker ve çevrim de çeker (@fig:orb-poincare-section).
:::

::: figure fig:orb-poincare-section {fig=n10-orb-poincare-section width=1.0}
@ex:orb-poincare-cylinder örneğindeki akış $\mathbb{R}^3$ içinde, $r = 1$, $z = 0$ periyodik yörüngesi (vurgulu) ve $\theta = 0$ kesiti (gri) ile birlikte. $(r, z) = (0.35, 0.7)$ noktasından başlayan çözüm $z$ ekseni etrafında üç kez dolanır. Çözümün kesitle kesişimleri, $(1, 0)$ sabit noktasına yakınsayan bir Poincaré dönüşümü yörüngesinin ilk noktalarıdır.
:::

Bölüm 2, $DP(\mathbf{p})$ matrisinin özdeğerlerinin, $\Gamma$ çevriminin aşikâr çarpan $1$ dışındaki Floquet çarpanları olduğunu gösterir (@def:lvar-floquet-multiplier). Bu, @thm:pbt-cycle-stability teoreminin genellemesidir. Bu öteki çarpanların hiçbiri birim çember üzerinde değilse çevrime hiperbolik denir. @ex:orb-poincare-cylinder örneğinde çarpanlar $1$, $e^{-2\pi a}$ ve $e^{-2\pi b}$ değerleridir.

## Her homeomorfizma bir dönüş dönüşümüdür

Tersine, her homeomorfizma bir akışın Poincaré dönüşümüdür. $f \colon X \to X$ bir homeomorfizma olsun. $X \times [0, 1]$ üzerinde her $(x, 1)$ noktasını $(f(x), 0)$ noktasına yapıştırın ve ortaya çıkan uzaya $Y$ deyin. $\psi_t(x, s) = (x, s + t)$ akışı noktaları birim hızla yukarı taşır ve $(x, 1)$ noktasında tepeye ulaşan bir nokta, $(f(x), 0)$ noktasından devam eder. $\psi$ akışına $f$'nin *süspansiyonu* denir. Onun $X \times \{ 0 \}$ kesitine dönüş dönüşümü $f$'dir ve dönüş süresi her yerde $1$'dir. $R_\alpha$ dönmesi için $Y$ uzayı simittir ve süspansiyon, N4'ün @sec:pbt-next kısmında karşılaşılan, simit üzerindeki, eğimi $\alpha$ olan doğrusal akıştır. @thm:orb-irrational-rotation gereğince $\alpha$ irrasyonelse yörüngeleri yoğundur, rasyonelse kapalıdır.

Yani $n$ boyutlu bir akış $n - 1$ boyutlu bir dönüşüm verir ve $n - 1$ boyutlu bir dönüşüm $n$ boyutlu bir akış verir. Özellikle düzlemin dönüşümleri, uzaydaki akışlara karşılık gelir. Bu, kitabın bir örüntüsünü açıklar. Doğrunun bir homeomorfizması artandır ya da azalandır ve yörüngeleri monotondur ya da sırayla iki yana geçer; tıpkı düzlemdeki akışların Poincaré ve Bendixson teoremi gereğince uysal olması gibi. Düzlemin dönüşümleri, $\mathbb{R}^3$ içindeki akışlar gibi kaotik olabilir. Lojistik dönüşüm gibi birebir olmayan aralık dönüşümleri ise hiçbir akıştan gelmez ve bir boyutta bile kaotiktir.

## Kitabın planı

Bölüm 2'den itibaren kitap çoğunlukla dönüşümlerle çalışır. Bir dönüşümü hesaplamak daha kolaydır: dönüşümün bir yörüngesi bir dizidir, bir akışın yörüngesi ise sayısal bir çözücü ister. Dönüşümler için olan teoremler, Bölüm 2'nin Hartman ve Grobman teoremi için yaptığı gibi, birim zaman dönüşümü ve Poincaré dönüşümü yoluyla akışlar için olan teoremleri verir.

Kesim I bir dönüşümü sabit noktası yakınında inceler. Bölüm 2, hiperbolik bir sabit nokta yakınında bir dönüşümün doğrusal kısmına benzediğini gösterir. Bölüm 3, yörüngeleri sabit noktaya yakınsayan noktaların pürüzsüz bir eğri ya da yüzey oluşturduğunu, yani kararlı manifoldu oluşturduğunu gösterir. Kesim II, dönüşümde yapılan küçük bir değişiklikten sonra neyin korunduğunu ve değişiklik bir çatallanmayı geçtiğinde ne olduğunu sorar. Kesim III bir boyuta, çember homeomorfizmalarına ve lojistik aileye geri döner. Kesim IV kitabın dönüm noktasına ulaşır. Smale'in at nalı dönüşümü bir kareyi uzun bir şerit hâline gelecek biçimde uzatır ve şeridi karenin üzerine geri katlar. Bölüm 9, karede sonsuza dek kalan noktaların bir Cantor kümesi oluşturduğunu ve bu küme üzerinde at nalı dönüşümünün iki sembollü dizilerin kaydırma dönüşümüne eşlenik olduğunu ispatlar. Yani at nalı dönüşümünün her periyottan periyodik noktaları ve yoğun bir yörüngesi vardır. Kesim V yörüngeler boyunca ortalamalara, alan koruyan dönüşümlere ve $z^2 + c$ polinomlarına yönelir.

::: check chk:orb-flows-maps
1. $r' = r(1 - r^2)$, $\theta' = 2$ düzlemsel sistemi için $r = 1$ çevriminin periyodunu ve $\theta = 0$ yarı doğrusuna dönüş süresini bulun.
2. @ex:orb-poincare-cylinder örneğinde $P(0.5, 0.5)$ değerini üç basamak doğrulukla hesaplayın.
3. Bir noktanın birim dönüşümünün süspansiyonu nedir? $\{ -1, 1 \}$ kümesinin $x \mapsto -x$ dönüşümünün süspansiyonu nedir?
:::

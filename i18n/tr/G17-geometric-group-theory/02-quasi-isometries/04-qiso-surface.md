---
title: Yüzey grupları
source: content/G17-geometric-group-theory/02-quasi-isometries/04-qiso-surface.md
source_hash: "b6e065aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cinsi $g$ olan kapalı yönlendirilebilir yüzey $M_g$, kenarları ikişer ikişer yapıştırılmış bir $4g$-gendir (@prop:svk-surfaces). $g = 1$ için bir karenin kopyaları, her köşede dört tane olmak üzere düzlemi doldurur. $g \geq 2$ için $4g$ köşenin hepsi bir nokta olur, bu yüzden bir köşede $4g$ kopya buluşmalıdır. Öklid düzleminde açıları $\frac{\pi}{4}$ olan bir düzgün sekizgen yoktur. Hiperbolik düzlemde vardır.

## Hiperbolik düzlemde uzaklıklar

$\mathbb{H}^2$, $\frac{dx^2 + dy^2}{y^2}$ metriğiyle ve $d(z, w)$ uzaklığıyla üst yarı düzlem olsun; burada $d(z, w)$, $z$'den $w$'ye giden parçalı pürüzsüz eğrilerin uzunluklarının en büyük alt sınırıdır. $\mathbb{D}$ açık birim disk olsun.

::: proposition prop:qiso-hyperbolic (Uzaklık, disk ve kosinüs teoremi)
1. $\mathbb{H}^2$'nin herhangi iki noktası, bir düşey doğrunun ya da merkezi gerçek eksen üzerinde olan bir yarım çemberin bir parçasıyla birleştirilir. Bu parça, aralarındaki en kısa eğridir. $\mathbb{H}^2$ bir has jeodezik uzaydır ve şu eşitlik geçerlidir:
$$ \cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} . $$ {#eq:qiso-half-plane}
2. $\mathbb{H}^2$'den $\mathbb{D}$'ye giden $z \mapsto \frac{z - i}{z + i}$ dönüşümü açıları korur ve uzaklığı şuna taşır:
$$ \cosh d(z, w) = 1 + \frac{2|z - w|^2}{(1 - |z|^2)(1 - |w|^2)} . $$ {#eq:qiso-disc}
Özel olarak, ancak ve ancak $|w| = \tanh \frac{r}{2}$ ise $d(0, w) = r$ olur.
3. Kenarları $a, b, c$ ve $c$'nin karşısındaki açısı $\gamma$ olan bir üçgende şu eşitlik geçerlidir:
$$ \cosh c = \cosh a \cosh b - \sinh a \sinh b \cos\gamma . $$ {#eq:qiso-cosine}
:::

::: proof
1. $ia$'dan $ib$'ye giden bir $x(t) + iy(t)$ eğrisinin uzunluğu $\int \frac{\sqrt{x'^2 + y'^2}}{y} dt \geq \int \frac{|y'|}{y} dt \geq |\log \frac{b}{a}|$ koşulunu sağlar; eşitlik yalnızca eğri düşey doğru üzerinde ilerliyor ve geri dönmüyorsa geçerlidir. Şimdi $z, w$ herhangi iki nokta olsun. Gerçek kısımları eşitse onları sanal eksene öteleyin. Değilse, $z$ ve $w$'den geçen ve merkezi gerçek eksen üzerinde olan yarım çemberi alın ve uçlarından birini $0$'a öteleyin. $z \mapsto \frac{z}{|z|^2}$ izometrisi (@thm:ccs-hyperbolic-curvature) onu bir düşey doğruya götürür, bu doğruyu da sanal eksene öteleriz.

@eq:qiso-half-plane eşitliğinin sağ tarafı ötelemeler altında değişmez. $z \mapsto \frac{z}{|z|^2}$ altında da değişmez, çünkü bu dönüşüm $|z - w|$'yi $|z||w|$'ye ve $\operatorname{Im} z$'yi $|z|^2$'ye böler. $ia$ ve $ib$ için bu taraf $\frac{a^2 + b^2}{2ab} = \cosh \log \frac{b}{a}$ olur. Bu, formülü ispatlar. Formül gereğince $d$ alışılmış topolojiyi verir. $z$ etrafındaki bir yuvar üzerinde $|\log \frac{\operatorname{Im} w}{\operatorname{Im} z}|$ ve ardından $|z - w|$ sınırlıdır. Bu yüzden kapalı bir yuvar, gerçek eksene pozitif uzaklıkta olan kapalı ve sınırlı bir kümedir ve kompakttır.

2. $z' = \frac{z - i}{z + i}$ olsun. O zaman $1 - |z'|^2 = \frac{4 \operatorname{Im} z}{|z + i|^2}$ ve $z' - w' = \frac{2i(z - w)}{(z + i)(w + i)}$ olur. Bunu @eq:qiso-disc eşitliğinin sağ tarafına koyun ve @eq:qiso-half-plane ile karşılaştırın. Dönüşümün $0$ olmayan bir karmaşık türevi vardır, bu yüzden açıları korur. $z = 0$ için $\cosh d = \frac{1 + |w|^2}{1 - |w|^2}$ buluruz; bu, $|w| = \tanh \frac{r}{2}$ için $\cosh r$'dir.

3. $\mathbb{H}^2$'nin $\lambda > 0$ olan $z \mapsto \lambda z + t$ izometrileri her noktayı $i$'ye taşır. Bu yüzden $\mathbb{D}$'yi kullanabilir ve açısı $\gamma$ olan köşeyi $0$'a koyabiliriz. $0$ etrafındaki dönmeler izometridir ve $\mathbb{H}^2$'nin sanal ekseni bir çapa gider, bu yüzden $0$'dan çıkan en kısa eğriler yarıçaplardır. Öteki iki köşe $p$ ve $s e^{i\gamma}$'dır; burada $p = \tanh \frac{a}{2}$ ve $s = \tanh \frac{b}{2}$'dir. O zaman @eq:qiso-disc şunu verir:
$$ \cosh c = 1 + \frac{2(p^2 + s^2 - 2ps\cos\gamma)}{(1 - p^2)(1 - s^2)} = \frac{(1 + p^2)(1 + s^2) - 4ps\cos\gamma}{(1 - p^2)(1 - s^2)} . $$
Şimdi $\cosh a = \frac{1 + p^2}{1 - p^2}$ ve $\sinh a = \frac{2p}{1 - p^2}$ eşitliklerini ve $b$ ile $s$ için aynılarını kullanın.
:::

::: example ex:qiso-modular (Eşkompakt olmayan bir etki)
$SL(2, \mathbb{Z})$ içinde satırları $(a, b)$ ve $(c, d)$ olan bir matris, $\mathbb{H}^2$ üzerinde $\gamma z = \frac{az + b}{cz + d}$ ile etki eder. @eq:qiso-half-plane gereğince $2\cosh d(i, \gamma i) = a^2 + b^2 + c^2 + d^2$ olur. Bu yüzden @def:qiso-geometric-action içindeki özellik 2 sağlanır. Ama $\operatorname{Im} \gamma i = \frac{1}{c^2 + d^2} \leq 1$'dir, bu yüzden her $r$ için $ie^r$ noktasının $i$'nin yörüngesine uzaklığı en az $r$'dir. Özellik 3 sağlanmaz ve @thm:qiso-svarc-milnor hiçbir şey söylemez. Gerçekte $SL(2, \mathbb{Z})$'nin sonlu indeksli bir serbest alt grubu vardır (Bölüm 6) ve bu grup $\mathbb{H}^2$'ye kuazi izometrik değildir (@exr:qiso-tree-plane).
:::

## Sekizgen ve hareketleri

Dik kenarları $a, b$, hipotenüsü $c$ ve $a, b$'nin karşısındaki açıları $\alpha, \beta$ olan bir dik üçgen $\cosh c = \cosh a \cosh b$ eşitliğini sağlar. Öteki iki köşedeki kosinüs teoremi $\cos\alpha = \frac{\cosh a \sinh b}{\sinh c}$ ve $\cos\beta = \frac{\cosh b \sinh a}{\sinh c}$ verir. $1 - \cos^2\beta$'dan $\sin\beta = \frac{\sinh b}{\sinh c}$ buluruz. Buradan şu elde edilir:
$$ \cosh a = \frac{\cos\alpha}{\sin\beta} , \qquad \cosh c = \cot\alpha \cot\beta . $$ {#eq:qiso-right-triangle}

İki dik kenarının uzunluğu $r$ olan bir dik üçgen alın. İki dar açısı eşittir ve @eq:qiso-right-triangle gereğince, $\cosh r = \cot \frac{\pi}{4g}$ ise bu açılar $\frac{\pi}{4g}$'dir. $g \geq 2$ için böyle bir $r > 0$ vardır. Bu üçgenin $8g$ kopyasını, her biri bir sonrakinin ayna görüntüsü olacak şekilde $0$ noktasının etrafına koyun. Bunlar, açıları $2 \cdot \frac{\pi}{4g} = \frac{\pi}{2g}$ olan düzgün bir $4g$-gen $P$ oluşturur (@fig:qiso-octagon).

Kenarları pozitif yönde $0, 1, \dots, 4g - 1$ ile numaralayın ve $v_k$, $k - 1$ ile $k$ kenarları arasındaki köşe olsun. $j(k)$ kenarı, $k$ kenarının eşidir: $k$'nin modulo $4$ kalanı $0$ ya da $1$ ise $j(k) = k + 2$, değilse $j(k) = k - 2$'dir. $t_k$, $\mathbb{H}^2$'nin yönlendirmeyi koruyan ve $j(k)$ kenarını, uçları ters sırada olmak üzere $k$ kenarına götüren hareketi olsun. Bu hareket $P$'yi $k$ kenarının ötesindeki çokgene götürür. O zaman $t_{j(k)} = t_k^{-1}$ olur.

::: figure fig:qiso-octagon {fig=g17-qiso-octagon width=1.0}
$g = 2$ için $P$ sekizgeni diskte. (a) $16$ üçgenden biri; iç yarıçap $r = 1.5286$, çevrel yarıçap $R = 2.4485$ ve açılar $\frac{\pi}{8}$. (b) Kenar eşleştirmesi. $t_k$ hareketi, bir okun kuyruğundaki kenarı okun başındaki $k$ kenarına götürür. Aynı renkli kenarlar birbirinin eşidir.
:::

::: theorem thm:qiso-octagon (Yüzey grupları hiperbolik düzlem üzerinde etki eder)
$g \geq 2$ olsun ve $\Gamma$, $\mathbb{H}^2$'nin $t_0, \dots, t_{4g-1}$ tarafından üretilen izometri grubu olsun.

1. $\gamma \in \Gamma$ olmak üzere $\gamma P$ çokgenleri $\mathbb{H}^2$'yi örter ve farklı olanların ortak iç noktası yoktur.
2. $\Gamma$'nın tanımlayıcı bağıntıları $t_{j(k)} = t_k^{-1}$ ve şudur:
$$ [t_0, t_1^{-1}] \, [t_4, t_5^{-1}] \cdots [t_{4g-4}, t_{4g-3}^{-1}] = 1 . $$ {#eq:qiso-surface-relation}
Bu yüzden $\Gamma \cong \pi_1(M_g)$ olur.
3. $\Gamma$, $\mathbb{H}^2$ üzerinde serbest ve geometrik olarak etki eder, bu yüzden $\pi_1(M_g)$, $\mathbb{H}^2$'ye kuazi izometriktir.
:::

::: proof
*Bağıntı.* $v_0$ köşesinin etrafında yürürüz. $k$ kenarı $v_k$'den $v_{k+1}$'e gider ve $t_k$, $v_{j(k)+1}$'i $v_k$'ye götürür. Bu yüzden $\gamma P$ çokgeninde $\gamma v_k$'de durur ve çokgenin $\gamma(\text{kenar } k)$ kenarını geçersek $\gamma t_k P$'ye gelir ve onun $\gamma t_k v_{j(k)+1}$ köşesinde dururuz. Orada sıradaki kenar, numarası $j(k) + 1$ olan kenardır. $k = 0$'dan başlayınca $0, 3, 2, 1, 4, 7, 6, 5, 8, \dots$ numaralarını ve $4g$ adım sonra yeniden $0$'ı buluruz, bu yüzden bütün köşeler ortaya çıkar. $4g$ açının toplamı $2\pi$'dir. Bu yüzden $t_0 t_3 t_2 t_1 t_4 t_7 t_6 t_5 \cdots$, $v_0$'ı ve $0$ kenarının oradaki yönünü sabit bırakır ve $1$'e eşittir. $t_3 = t_1^{-1}$, $t_2 = t_0^{-1}$ ve benzerleriyle bu, @eq:qiso-surface-relation bağıntısıdır.

*Çokgenlerden oluşan bir uzay.* $\hat\Gamma$, bu üreteçlere ve bağıntılara sahip soyut grup ve $\rho \colon \hat\Gamma \to \Gamma$ izdüşüm olsun. $\{h\} \times P$, $h \in \hat\Gamma$, kopyalarını kenarları boyunca yapıştırın: her $k$ ve $j(k)$ kenarındaki her $x$ için $(h, t_k x)$ noktası $(h t_k, x)$ noktasına yapıştırılır. $X$ bölüm uzayı olsun; $\hat\Gamma$ onun üzerinde soldan etki eder. $\delta[h, x] = \rho(h)x$ ile verilen $\delta \colon X \to \mathbb{H}^2$ dönüşümü iyi tanımlı ve süreklidir. $\delta$'nın bir homeomorfizma olduğunu gösteririz. Bir $[h, x]$ noktasının, $x$ $P$'nin bir iç noktasıysa bir, $x$ bir kenarın içindeyse iki, $x$ bir köşeyse $4g$ temsilcisi vardır. Son sayı geçerlidir, çünkü köşenin etrafındaki yürüyüş $\hat\Gamma$ içinde kapanır. Hiçbir iki temsilcinin ikinci bileşeni aynı değildir. Küçük $s$ için $U_s[h, x]$, $[h, x]$'in bir $(h', x')$ temsilcisi için $d(x', x'') < s$ olan bütün $[h', x'']$ noktalarının kümesi olsun. Bu küme bir diskten, iki yarım diskten ya da toplam açısı $2\pi$ olan $4g$ daire diliminden oluşur; bunlar, görüntülerinin $\mathbb{H}^2$'de durduğu gibi yarıçaplar boyunca yapıştırılmıştır. Bu yüzden $U_s$ açıktır ve $\delta$ onu, $\delta[h, x]$ etrafındaki $s$ yarıçaplı açık diskin üzerine homeomorf olarak götürür.

$\hat\Gamma$'nın etkisi sayesinde, $s$'nin ne kadar küçük olması gerektiği yalnızca $x \in P$'ye bağlıdır. Her $x$ için işe yarayan bir $s_x$ yarıçapı alın. Merkezleri $x_i$ ve yarıçapları $\frac12 s_{x_i}$ olan sonlu sayıda disk, kompakt $P$ kümesini örter. $\epsilon$ bu yarıçapların en küçüğü olsun. O zaman her $\xi \in X$'in, $\delta$'nın $\delta(\xi)$ etrafındaki $\epsilon$ yarıçaplı diskin üzerine homeomorf olarak götürdüğü bir $V_\xi$ açık komşuluğu vardır.

$X$ bir Hausdorff uzayıdır. $\xi \neq \eta$ olsun. $\delta(\xi) \neq \delta(\eta)$ ise ayrık disklerin ters görüntülerini alın. $\delta(\xi) = \delta(\eta)$ ise ve $U_s(\xi) \cap U_s(\eta)$ açık kümesi boş değilse, bu küme, $z$ $P$'nin bir iç noktası olmak üzere bir $[h, z]$ noktası içerir. Bu yüzden $\rho(h)x = \rho(h)y$ olmak üzere $\xi = [h, x]$ ve $\eta = [h, y]$ olur. Buradan $x = y$ ve $\xi = \eta$ çıkar, bu bir çelişkidir.

$\delta$ bir örtü dönüşümüdür. Görüntü, her $\delta(\xi)$ ile birlikte onun etrafındaki $\epsilon$ yarıçaplı diski de içerir, bu yüzden $\delta$ örtendir. $p \in \mathbb{H}^2$ olsun ve $E$, $p$ etrafındaki $\frac{\epsilon}{2}$ yarıçaplı disk olsun. $\delta(\xi) = p$ için $V'_\xi$, $V_\xi$'nin $E$ üzerinde kalan kısmı olsun. $\delta(\eta) \in E$ ise $\delta(\eta)$'dan $p$'ye giden doğru parçasının $V_\eta$ içinde, $\eta$'da başlayan ve $p$ üzerindeki bir $\xi$ noktasında biten bir yükseltmesi vardır. Bir Hausdorff uzayında bir yerel homeomorfizma, bir doğru parçasının başlangıcı verilmiş en çok bir yükseltmesine sahiptir: iki yükseltmenin çakıştığı küme kapalı ve açıktır. Bu yüzden $\eta \in V'_\xi$ olur; bu, yalnızca bu $\xi$ için geçerlidir, başka hiçbiri için değil. $E$'nin ters görüntüsü, $V'_\xi$ kümelerinin ayrık birleşimidir.

$t_k$'ler $\hat\Gamma$'yı ürettiği için $X$ yol bağlantılıdır ve $\mathbb{H}^2$ basit bağlantılıdır. Bu yüzden homotopilerin yükseltilmesi (@thm:covr-homotopy-lifting) gereğince $\delta$ birebirdir.

*Sonuç.* $\rho(h)$ bir $\delta[h', x]$ noktasını sabit bıraksın. O zaman $[hh', x] = [h', x]$ olur, bu yüzden $hh' = h'$ ve $h = 1$'dir. Demek ki $\rho$ bir izomorfizmadır ve $\Gamma$ serbest olarak etki eder. Madde 1 ve 2, $\pi_1(M_g)$'nin @prop:svk-surfaces içindeki sunumuyla, $a_i = t_{4i-4}$ ve $b_i = t_{4i-3}^{-1}$ alınarak çıkar. Madde 3 için: kompakt $P$ kümesi her yörüngeyle kesişir. $B$ bir yuvar olsun. Kompakt $\delta^{-1}(B)$ kümesi, $U_s$ açık kümelerinden sonlu sayıda olanıyla örtülür ve bunların her biri en çok $4g$ çokgenle kesişir. Bu yüzden $B$ yalnızca sonlu sayıda çokgenle kesişir; bunlar $\gamma \in F$ olmak üzere $\gamma P$ olsun. $p$ ve $\gamma p$, $B$ içindeyse ve $p \in \gamma' P$ ise $\gamma'$ ve $\gamma\gamma'$, $F$ içindedir, bu yüzden böyle $\gamma$'ların sayısı sonludur. Şimdi @thm:qiso-svarc-milnor teoremini kullanın.
:::

$\mathbb{H}^2 / \Gamma$ bölümü, kenarları yapıştırılmış $P$'dir, bu yüzden eğriliği $-1$ olan bir metrikle $M_g$ yüzeyidir. @fig:qiso-tiling döşemeyi ve grubu gösteriyor.

::: figure fig:qiso-tiling {fig=g17-qiso-tiling width=1.0}
(a) $P$ sekizgeni ve sekiz üretece göre uzunluğu en çok $3$ olan $\gamma$'lar için bütün $\gamma P$'ler. (b) Uzunluğu en çok $2$ olanlar için sekizgenlerin merkezleri; ortak bir kenarı olan iki sekizgen arasında bir ayrıt vardır. Bu, $\pi_1(M_2)$'nin Cayley çizgesinin bir parçasıdır.
:::

::: example ex:qiso-octagon-numbers (Cins 2 için sayılar)
Burada $\cosh r = \cot \frac{\pi}{8} = 1 + \sqrt2$, yani $r = 1.5286$ ve $\cosh R = \cot^2 \frac{\pi}{8} = 3 + 2\sqrt2$, yani $R = 2.4485$'tir. $P$'nin kenarı $2r = 3.0571$'dir ve bu, iki komşunun merkezleri arasındaki uzaklıktır da. Alan, $16$ üçgen çarpı $\pi - \frac{\pi}{2} - \frac{\pi}{8} - \frac{\pi}{8} = \frac{\pi}{4}$ (@prop:ccs-hyperbolic-area), toplam $4\pi = 12.5664$'tür. Cins $g$ için alan $4\pi(g - 1)$'dir.
:::

## Bir programla yörünge

Bir program, $\mathbb{D}$'nin bir izometrisini $|A|^2 - |B|^2 = 1$ olmak üzere $z \mapsto \frac{Az + B}{\bar{B}z + \bar{A}}$ biçiminde saklayabilir ve matrisleri çarpabilir.

::: algorithm alg:qiso-octagon (Kenar eşleştirmeleri ve yörünge)
1. girdi: $g$ cinsi ve bir $n$ kelime uzunluğu
2. $\cosh r = \cot \frac{\pi}{4g}$ olsun. Her $k$ için $t_k$, önce $\pi - \frac{2\pi j(k)}{4g}$ kadar dönme, sonra gerçek eksen boyunca $2r$ kadar kaydırma, sonra $\frac{2\pi k}{4g}$ kadar dönme olsun
3. birim elemandan oluşan listeyle başlayın
4. $n$ kez: listenin her yeni elemanını her $t_k$ ile sağdan çarpın ve $0$'ı yeni bir noktaya taşıyan çarpımları ekleyin
5. listeyi kelime uzunluklarıyla birlikte döndürün
:::

Adım 4, noktaları küçük bir tolerans farkıyla karşılaştırır. Uzunluğu $0, 1, 2, 3, 4$ olan elemanların sayıları $1, 8, 56, 392, 2736$'dır.

::: algorithm alg:qiso-constants (Verilen bir hata için en iyi çarpan)
1. girdi: uzaklıklardan oluşan sonlu sayıda $(a, b)$ ikilisi, $a = d(x, x')$ ve $b = d(f(x), f(x'))$, ve bir $C \geq 0$ sayısı
2. $L = 1$ olsun
3. $a > 0$ olan her ikili için $L$'nin yerine $L$, $\frac{b - C}{a}$ ve $\frac{a}{b + C}$ sayılarının en büyüğünü koyun; böyle bir ikili için $b + C = 0$ ise hiçbir $L$ işe yaramaz: $\infty$ döndürün
4. $L$ döndürün
:::

$1$ ile $4$ arasındaki uzunluklar için $d(0, \gamma 0)$ uzaklıkları $3.0571$ ile $12.2286$ arasındadır. $d(0, \gamma 0) \leq 2r|\gamma|$ sınırı, her uzunluğun bazı elemanları için bir eşitliktir. @exr:qiso-orbit-constants en iyi sabitleri hesaplar.

::: check chk:qiso-surface
1. @eq:qiso-cosine eşitliğinde $\gamma = \frac{\pi}{2}$ olsun. Büyük $a = b$ için $c$'yi $a + b$ ile karşılaştırın.
2. $g = 3$ için bir köşenin etrafındaki kenarları hangi sırayla geçeriz?
3. Açıları $\frac{\pi}{2g}$ olan düzgün $4g$-genin kenarı neden her $g$ için iç yarıçapının iki katına eşittir?
:::

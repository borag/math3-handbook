---
title: "Poincaré çokgen teoremi"
source: content/G6-riemann-surfaces/10-fuchsian-groups/04-fuch-polygon.md
source_hash: "267e2689"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 10.3 bir gruptan bir çokgene gitti. Şimdi bir çokgen ve bir kenar eşleştirmesiyle başlıyor ve çokgenin bir karo olup olmadığını soruyoruz. Kontrol edilmesi gereken tek şey, birbirine yapıştırılan köşelerdeki açıların toplamıdır.

## Köşe devirleri

$P$, $s \mapsto g_s$ kenar eşleştirmesi olan kompakt bir jeodezik çokgen olsun. $P$'nin çevresinde saat yönünün tersine dolanırız. $s$, $v$ köşesinde başlayan kenar olsun. $P$ ile $g_s P$, $s'$'nün farklı taraflarında olduğundan $g_s$ dönüşümü yönü ters çevirir ve $\sigma(v) = g_s(v)$, $s'$'nün bittiği köşedir. Demek ki $\sigma$ köşelerin bir permütasyonudur ve devirlerine $P$'nin *köşe devirleri* denir. Bunlar, tek bir noktaya yapıştırılan köşelerin kümeleridir.

$v_0$ bir köşe, $v_k = \sigma^k(v_0)$, $s_k$, $v_k$'de başlayan kenar ve $n$ devrin uzunluğu olsun, dolayısıyla $v_n = v_0$'dır. Şunu koyun:
$$ h_0 = 1 , \qquad h_k = g_{s_0}^{-1} g_{s_1}^{-1} \cdots g_{s_{k-1}}^{-1} . $$ {#eq:fuch-cycle}
O zaman $h_k v_k = v_0$'dır. $h_k P$ ve $h_{k+1} P$ çokgenlerinin $h_k s_k$ kenarı ortaktır ve bunlar bu kenarın farklı taraflarındadır. Demek ki $P, h_1 P, h_2 P, \dots$, $v_0$'ın çevresinde saat yönünde, her biri bir öncekinin yanında sıralanır (@fig:fuch-triangle). $s_0$ kenarından $h_n s_n = h_n s_0$ kenarına kadar, $P$'nin $v_1, \dots, v_n$'deki açılarının toplamı kadar, yani devrin *açı toplamı* kadar döneriz. Demek ki $h_n$, $v_0$ çevresinde açı toplamı kadar saat yönünde dönmedir.

## Teorem

::: theorem thm:fuch-poincare-polygon (Poincaré çokgen teoremi, kompakt durum) {lean="none: the proof needs a covering argument for the tiling by the images of the polygon, which Mathlib does not have"}
$P$, $s \mapsto g_s$ kenar eşleştirmesi olan kompakt bir jeodezik çokgen olsun. Her köşe devri için açı toplamı, bir $m \geq 1$ tam sayısıyla $\frac{2 \pi}{m}$ olsun. $\Gamma$, $g_s$'lerin ürettiği grup olsun.

1. $\Gamma$ bir Fuchs grubudur, $P$ onun bir temel bölgesidir ve $H/\Gamma$, her $s$ için $s$'yi $g_s$ ile $s'$'ye yapıştırarak $P$'den elde edilen uzaydır.
2. Bir $v$ köşesinin $\Gamma_v$ sabitleyeninin $m$ elemanı vardır; burada $\frac{2 \pi}{m}$, $v$'nin devrinin açı toplamıdır. $P$'nin köşe olmayan her noktasının sabitleyeni aşikârdır.
3. $g_s$'ler arasındaki bütün bağıntılar $g_{s'} = g_s^{-1}$'den ve her devir için yalnız bir tane olan $h_n^m = 1$ bağıntılarından çıkar.
:::

::: proof
$G$, her kenar için yalnız bir üreteci ve madde 3'ün bağıntıları olan grup olsun. $h_n$, $\frac{2 \pi}{m}$ kadar bir dönme olduğundan bu bağıntılar $\Gamma$'da sağlanır. Demek ki $G$'den $\Gamma$ üzerine bir homomorfizma vardır ve $G$ onun aracılığıyla $H$ üzerinde etki eder. $P$'nin, her $g \in G$ için yalnız bir tane olan $\{ g \} \times P$ kopyalarını yapıştırırız. $Z$, $G$ ayrık topolojiyle alınmak üzere, $G \times P$'nin şunun ürettiği denklik bağıntısına göre bölüm uzayı olsun:
$$ (g, x) \sim (g g_s^{-1}, g_s x) \qquad (x \in s) . $$ {#eq:fuch-gluing}
$\varphi(g, x) = gx$ dönüşümü $Z$ üzerinde iyi tanımlıdır. $\varphi \colon Z \to H$'nin bir homeomorfizma olduğunu gösterelim.

*Diskler.* İddiamız şudur: $Z$'nin her $z = [(g, x)]$ noktasının, $\varepsilon$ küçükse, $\varphi$'nin homeomorfizmayla $gx$'in çevresindeki $\varepsilon$ yarıçaplı $B(gx, \varepsilon)$ diski üzerine gönderdiği bir $N_\varepsilon(z)$ komşuluğu vardır. $G$'nin etkisi sayesinde $g = 1$ alabiliriz. $x$, $P$'nin bir iç noktasıysa sınıfının yalnız bir elemanı vardır. $x$ bir kenarın içindeyse sınıf $(1, x)$ ile $(g_s^{-1}, g_s x)$'ten oluşur ve iki yarım diski yapıştırırız. $x = v_0$ bir köşe olsun. Sınıf, $k \geq 0$ için $(h_k, v_k)$ elemanlarından oluşur; burada $h_k$ artık $G$'deki @eq:fuch-cycle çarpımıdır. $v_{nm} = v_0$ ve $h_{nm} = h_n^m = 1$'dir. $0 < k < nm$ için $(h_k, v_k) \neq (1, v_0)$'dır. Bu, $v_k \neq v_0$ ise açıktır; aksi hâlde $k = nj$'dir ve $h_n^j$, $\frac{2 \pi j}{m}$ kadar bir dönme olarak etki eder. Demek ki sınıfın $nm$ elemanı vardır. $nm$ tane $h_k (P \cap B(v_k, \varepsilon))$ dilimi $v_0$'ın çevresinde, her biri bir sonrakine bir yarıçap boyunca yapıştırılmış olarak ve açılarının toplamı $m \cdot \frac{2 \pi}{m} = 2 \pi$ olacak biçimde sıralanır. Demek ki $B(v_0, \varepsilon)$ diskini bir kez oluştururlar.

*Hausdorff.* $Z$'de $z \neq z'$ olsun. $\varphi(z) \neq \varphi(z')$ ise ayrık disklerin ters görüntüleri onları ayırır. $\varphi(z) = \varphi(z') = w$ ise ikisi için de yeterince küçük bir $\varepsilon$ alın. $N_\varepsilon(z)$ ile $N_\varepsilon(z')$'nün ortak bir noktası, ikisine de ait olan bir $\{ g \} \times P$ kopyasındadır. O zaman iki sınıf da $(g, g^{-1} w)$'yi içerir ve $z = z'$'dür.

*Ortak bir yarıçap.* Bütün $z$'ler için $\varepsilon = r$'ye izin veren bir $r > 0$ bulalım. $x \in P$ için $\varepsilon_x$, $[(1, x)]$ için izin verilen bir değer olsun. $y \in P$ ve $d(x, y) < \frac{1}{2} \varepsilon_x$ ise $B(y, \frac{1}{2} \varepsilon_x)$'in $N_{\varepsilon_x}$'teki ters görüntüsü, $\frac{1}{2} \varepsilon_x$'e $[(1, y)]$ için izin verildiğini gösterir. $B(x, \frac{1}{2} \varepsilon_x)$ disklerinden sonlu sayıdası kompakt $P$'yi örter. $r$, bunların yarıçaplarının en küçüğü olsun.

*Örtme.* $w \in H$ ve $U = B(w, \frac{r}{2})$ olsun. $\varphi(z) \in U$ ise $U \subset B(\varphi(z), r)$'dir ve $N_r(z)$, $z \in V_z$ olan ve $\varphi$'nin homeomorfizmayla $U$ üzerine gönderdiği bir $V_z$ açık kümesini içerir. $V_z$, $V_{z'}$ ile kesişirse bunlar eşittir, çünkü iki $U \to Z$ ters dönüşümü açık, kapalı ve boş olmayan bir küme üzerinde uyuşur. Kapalılık için $Z$'nin Hausdorff olmasını kullanırız. Demek ki $\varphi^{-1}(U)$ böyle yaprakların ayrık bir birleşimidir. Bir $w$ için boş ise $U$'nun hiçbir noktası görüntüde değildir. Demek ki görüntü açık ve kapalıdır ve $\varphi$ örtendir. Demek ki $\varphi$ bir örtü dönüşümüdür.

$Z$ uzayı bağlantılıdır, çünkü $P$ bağlantılıdır ve $g$ ile $g g_s^{-1}$'in kopyalarının bir kenarı ortaktır. $H$ basit bağlantılı olduğundan $H$'nin birim dönüşümünün, herhangi bir $z$ noktasından geçen bir $H \to Z$ yükseltmesi vardır (@cor:covr-simply-connected-lift). Görüntüsü açık ve kapalıdır, dolayısıyla $Z$'dir ve $\varphi$ bir homeomorfizmadır.

*İddialar.* $g \in G$ birim dönüşüm olarak etki ediyorsa $P$'nin bir $x$ iç noktası için $\varphi(g, x) = \varphi(1, x)$'tir, dolayısıyla $(g, x) \sim (1, x)$ ve $g = 1$'dir. Demek ki $G = \Gamma$'dır; bu, madde 3'tür. $gP$ kümeleri $H$'yi örter. $x$, $P$'nin bir iç noktası ve $y \in P$ ile $x = gy$ ise $(1, x) \sim (g, y)$'dir, dolayısıyla $g = 1$'dir. Demek ki $P$ bir temel bölgedir. Özel olarak $gx$, bütün $g \neq 1$ için, $x$'in sabit tutulan bir komşuluğunun dışındadır, dolayısıyla $\Gamma$ ayrıktır. $x \in P$'nin sabitleyeni $(g, x) \sim (1, x)$ olan $g$'lerden oluşur. Yukarıdaki sınıflar madde 2'yi verir. $P$'nin $x$, $y$ noktaları ancak ve ancak bir $g$ için $(1, x) \sim (g, y)$ ise, yani yapıştırılmışlarsa aynı yörüngededir. Demek ki $P \to H/\Gamma$, yapıştırılmış uzaydan $H/\Gamma$ üzerine sürekli ve birebir örten bir dönüşüm verir. Yapıştırılmış uzay kompakttır. $H/\Gamma$ uzayı her $\Gamma$ Fuchs grubu için Hausdorff'tur: $x$ ve $y$ farklı yörüngelerin noktaları ve $K$, ikisini de içinde bulunduran kapalı bir disk olsun. @thm:fuch-discrete gereğince yalnızca sonlu sayıda $gK$, $K$ ile kesişir ve bütün $g$'ler için $gx \neq y$'dir. Demek ki $x$'in ve $y$'nin çevresindeki küçük disklerin yörüngeleri ayrıktır. Demek ki bu birebir örten dönüşüm bir homeomorfizmadır.
:::

Bu, **Poincaré çokgen teoremi**nin (Poincaré's polygon theorem) kompakt durumudur [@poincare1882]. Teorem, sonsuzda köşeleri olan bir çokgen için de, böyle köşelerin her devri için @eq:fuch-cycle ile verilen $h_n$ elemanı parabolik ise, geçerlidir. Bunu ispatsız ifade ediyoruz [@beardon1983] ve yalnızca açıklamalarda kullanıyoruz.

::: figure fig:fuch-triangle {fig=g6-fuch-triangle width=1.0}
(a) Uzunluğu $n = 2$ ve açı toplamı $\frac{2 \pi}{3}$ olan bir köşe devri. $P$'nin üç kere iki kopyası $v_0$'ın çevresindeki diski doldurur. (b) Diskin, açıları $\frac{\pi}{2}$, $\frac{\pi}{3}$, $\frac{\pi}{7}$ olan üçgenlerle döşenmesi. Boyalı bir üçgen ile beyaz bir komşusu birlikte $\Delta(2, 3, 7)$ grubunun bir temel bölgesidir. $\frac{\pi}{7}$ açılarının bulunduğu bir noktanın çevresindeki on dört üçgen, $\{ 7, 3 \}$ döşemesinin bir yedigenini oluşturur.
:::

::: example ex:fuch-octagon-group (Sekizgen grubu)
$P$, @ex:fuch-octagon örneğinin sekizgeni olsun. @prop:svk-surfaces gereğince yapıştırma kelimesi bütün köşeleri tek bir nokta yapar, dolayısıyla açı toplamı $8 \cdot \frac{\pi}{4} = 2 \pi$ ve $m = 1$ olan yalnız bir devir vardır. Demek ki $P$'nin görüntüleri diski döşer. $\Gamma$ grubunun eliptik elemanı yoktur ve $\mathbb{D}/\Gamma$, cinsi $2$ olan kompakt bir yüzeydir. Madde 3 gereğince biricik bağıntı $h_8 = 1$'dir; bunun biçimi, $\pi_1(M_2)$'nin @prop:svk-surfaces içindeki bağıntısının biçimidir.
:::

Aynı yolla, $4g$ kenarlı ve açıları $\frac{2 \pi}{4g}$ olan düzgün çokgen, her $g \geq 2$ cinsi için bir yüzey verir.

## Üçgen grupları

::: proposition prop:fuch-triangle-groups (Üçgen grupları) {lean="none: the proof uses the polygon theorem of Poincaré and hyperbolic area, which Mathlib does not have"}
$p, q, r \geq 2$, $\frac{1}{p} + \frac{1}{q} + \frac{1}{r} < 1$ olan tam sayılar olsun. $A$, $B$, $C$'deki açıları $\frac{\pi}{p}$, $\frac{\pi}{q}$, $\frac{\pi}{r}$ olan bir $ABC$ jeodezik üçgeni vardır. $x$ ve $y$, $A$ ve $B$ çevresinde $\frac{2 \pi}{p}$ ve $\frac{2 \pi}{q}$ kadar, ikisi de saat yönünün tersine olan dönmeler olsun. $x$ ve $y$ tarafından üretilen $\Delta(p, q, r)$ grubu bir Fuchs grubudur; bağıntıları $x^p = y^q = (xy)^r = 1$'dir ve öteki bütün bağıntılar bunlardan çıkar. Üçgen ile $AB$'ye göre ayna görüntüsü birlikte, alanı $2 \pi \big( 1 - \frac{1}{p} - \frac{1}{q} - \frac{1}{r} \big)$ olan bir temel bölge oluşturur.
:::

::: proof
$\mathbb{D}$'de $A = 0$ koyun; bir kenar $[0, 1)$ yarıçapı üzerinde, başka bir kenar da $\frac{\pi}{p}$ açılı ışın üzerinde olsun. $B$, $[0, 1)$ üzerinde olsun ve $B$'den, $BA$ ile $\frac{\pi}{q}$ açısı yapan jeodeziği çizin. $B$, $0$'a yakınsa üçgen küçüktür ve alanı $0$'a yakınsar, dolayısıyla $C$'deki açı $\pi - \frac{\pi}{p} - \frac{\pi}{q} > \frac{\pi}{r}$'ye yakınsar. $B$ birim çembere yakınsa $B$'den geçen jeodezik $1$ noktasının yakınında kalır ve ışınla kesişmez. Demek ki $B$, $0$'dan uzaklaşırken $C$ noktası birim çembere ulaşır. O zamana kadar $C$'deki açı sürekli değişir ve $0$'a yakınsar. Demek ki $\frac{\pi}{r}$ değerini alır.

$A$, $B$, $C$'yi saat yönünün tersine adlandırın. $C'$, $C$'nin ayna görüntüsü ve $P$, $A C' B C$ dörtgeni olsun. $A$, $C'$, $B$, $C$'deki açıları $\frac{2 \pi}{p}$, $\frac{\pi}{r}$, $\frac{2 \pi}{q}$, $\frac{\pi}{r}$'dir. Bunlar en çok $\pi$'dir, dolayısıyla $P$ dışbükeydir. $x$ dönüşümü $AC'$ kenarını $AC$'ye, $y$ ise $BC$'yi $BC'$'ye taşır. Bu, devirleri $\{ A \}$, $\{ B \}$ ve $\{ C, C' \}$, açı toplamları $\frac{2 \pi}{p}$, $\frac{2 \pi}{q}$ ve $\frac{2 \pi}{r}$ olan bir kenar eşleştirmesidir. $y$, $C$'yi $C'$'ye ve $x$, $C'$'yi geri $C$'ye taşıdığından devirlerin bağıntıları, tersler farkıyla, $x^p = 1$, $y^q = 1$ ve $(xy)^r = 1$'dir. Şimdi @thm:fuch-poincare-polygon ve @prop:fuch-triangle-area sonuçlarını uygulayın.
:::

$\Delta(p, q, r)$ gruplarına **üçgen grupları** (triangle groups) denir. @fig:fuch-triangle (b), $(2, 3, 7)$'yi gösterir.

::: check chk:fuch-polygon
1. Karşılıklı kenarları yapıştırılmış bir karenin yalnız bir köşe devri vardır. $H$'deki hiçbir kare, bu yapıştırmayla ve $m = 1$ ile teoremin koşulunu neden sağlamaz? Hangi açılar $m = 2$ verir?
2. Açıları $\frac{2 \pi}{n}$ olan düzgün yedigen hangi $n \geq 3$ için vardır?
3. $\Delta(2, 4, 5)$'in temel bölgesinin alanını bulun.
:::

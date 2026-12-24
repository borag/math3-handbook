---
title: Metrik uzay olarak Cayley çizgesi
source: content/G17-geometric-group-theory/01-cayley-graphs/03-wmet-graph.md
source_hash: "28951121"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kelime metriği yalnızca doğal sayıları bilir. Düzlemde en kısa bir yolun her noktasında da durabilirsiniz. Cayley çizgesinde ayrıtlar, elemanlar arasındaki boşlukları doldurur.

## Uzunluğu bir olan ayrıtlar

A3'te $G$ ve $S$'nin Cayley çizgesinde, her $g \in G$ ve her $s \in S$ için $g$'den $gs$'ye giden, $s$ ile etiketlenmiş bir ok vardır (@def:cos-cayley-graph). Şimdi ondan bir uzay yapıyoruz. Her $g \in G$ için bir nokta, her $(g, s)$ ikilisi için de $[0, 1]$ aralığının bir $e_{g,s}$ kopyasını alırız; $e_{g,s}$'nin başlangıcını $g$'ye, sonunu $gs$'ye yapıştırırız. Bu, @def:svk-graph anlamında bir çizgedir ve onu $\mathrm{Cay}(G, S)$ ile gösteririz.

$s$'nin mertebesi $2$ ise $e_{g,s}$, $g$'den $gs$'ye gider ve $e_{gs,s}$ geri döner; bu yüzden $g$ ile $gs$ arasında iki ayrıt vardır. Bir resimde böyle bir çifti tek çizgi olarak çizeriz, çünkü uzaklıklar aradaki farkı görmez. @sec:wmet-loops kısmında ayrıtlara diskler yapıştırırız ve orada ikisini de tutarız.

$e_{g,s}$ boyunca bir yürüyüş sağdan $s$ ile, geriye doğru bir yürüyüş ise $s^{-1}$ ile çarpar. Böylece bir $w = x_1 \cdots x_k$ kelimesi ve bir $g$ köşesi, $g$'den başlayıp $gx_1$, $gx_1x_2$ ve benzeri köşelerden geçerek $gw$'ye giden bir ayrıt yolu verir. Bu yolun $w$'yi *okuduğunu* söyleriz. $S$, $G$'yi ürettiği için çizge bağlantılıdır (@prop:cos-cayley-connected).

Her ayrıta $1$ uzunluğunu verin. $\mathrm{Cay}(G, S)$'nin iki noktasının $d(p, q)$ uzaklığı, $p$'den $q$'ya giden ve sonlu sayıda ayrıttan ve ayrıt parçasından oluşan bir yolun en küçük uzunluğudur. En küçük uzunluk vardır. Yol ya bir ayrıtın içinde kalır ya da $p$'nin ayrıtını uçlarından birinden terk eder, bir ayrıt yolunu izler ve $q$'nun ayrıtına bir uçtan girer. Bu uzaklık bir metriktir: yollar ters çevrilebilir ve birleştirilebilir.

::: definition def:wmet-geodesic-space (Jeodezik uzay)
$(X, d)$ bir metrik uzay olsun. $X$ içinde $p$'den $q$'ya bir *jeodezik*, $c(0) = p$, $c(L) = q$ ve bütün $s, t \in [0, L]$ için $d(c(s), c(t)) = |s - t|$ koşullarını sağlayan bir $c \colon [0, L] \to X$ dönüşümüdür. Herhangi iki noktası bir jeodezikle birleştirilen $X$ uzayına **jeodezik metrik uzay** (geodesic metric space) denir.
:::

Demek ki $L = d(p, q)$'dur ve bir jeodezik en kısa bir yoldur. Riemann geometrisinde bir jeodeziğin yalnızca yakın noktalar arasında en kısa olması gerekir.

::: proposition prop:wmet-cayley-geodesic (Cayley çizgesi jeodeziktir)
$S$, $G$'nin bir üreteçler kümesi olsun.

1. $\mathrm{Cay}(G, S)$ bir jeodezik metrik uzaydır ve köşeleri üzerinde uzaklık, $d_S$ kelime metriğidir.
2. Her $k \in G$, $g$'yi $kg$'ye ve $e_{g,s}$'yi $e_{kg,s}$'ye gönderen izometri ile etki eder. Yalnızca $k = 1$'in sabit noktası vardır.
:::

::: proof
$g$'den $h$'ye giden en küçük uzunluklu bir yolun bir ayrıtın içinde dönüş noktası yoktur, bu yüzden bu yol bir ayrıt yoludur. $gw = h$ olan bir $w$ kelimesini, yani $g^{-1}h$'yi adlandıran bir kelimeyi okur. Bu yüzden en küçük uzunluğu $|g^{-1}h|_S$'dir. Şimdi $p$'den $q$'ya en küçük uzunluklu bir yolu $1$ hızıyla kat edin. Yolun her parçası, uçları arasında en kısa bir yoldur, çünkü daha kısa bir parça daha kısa bir yol verirdi. Bu yüzden yol bir jeodeziktir.

Madde 2'deki dönüşüm yapıştırmaya uyar, çünkü $e_{kg,s}$'nin sonu $kgs$'dir. Yolların uzunluklarını korur ve bir tersi vardır, bu yüzden bir izometridir. $k \ne 1$ için her $g$ köşesini $kg \ne g$ köşesine, her $e_{g,s}$ ayrıtını da başka bir $e_{kg,s}$ ayrıtına taşır.
:::

İki nokta arasında birçok jeodezik olabilir. $(1,0)$ ve $(0,1)$ üreteçleriyle $\mathbb{Z}^2$'yi ve $p, q \ge 0$ sayılarını alın. $(0,0)$'dan $(p, q)$'ya bir jeodezik, bir türden $p$ harfi ve öbür türden $q$ harfi olan bir kelimedir. Bu yüzden bunlardan $\binom{p+q}{p}$ tane vardır.

## Hangi çizgeler Cayley çizgesidir?

Etiketleri, yönleri ve ilmekleri unutun ve iki köşeyi en çok bir çizgiyle birleştirin. Sonuca $G$ ve $S$'nin *basit Cayley çizgesi* deriz. $1 \notin S$ için iki $g, h$ köşesi, ancak ve ancak $g^{-1}h$ ya da $h^{-1}g$ elemanı $S$ içindeyse bu çizgede komşudur. Sıradaki teorem bu çizgeleri simetrilerinden tanır. Bir $V$ kümesi üzerinde etki eden bir grupta her $u, v \in V$ için $gu = v$ olan tek bir $g$ varsa, grup $V$ üzerinde serbest ve geçişli olarak etki eder.

::: theorem thm:wmet-sabidussi (Sabidussi teoremi)
$G$ bir grup olsun. $\Gamma$ da ilmeği ve katlı ayrıtı olmayan, her köşesinin sonlu sayıda komşusu olan bağlantılı bir çizge olsun. Aşağıdakiler denktir.

1. $\Gamma$, $G$'nin ve $1 \notin S$ olan sonlu bir $S$ üreteçler kümesinin basit Cayley çizgesine izomorftur.
2. $G$, $\Gamma$ üzerinde otomorfizmalarla etki eder ve köşelerin $V$ kümesi üzerindeki etki serbest ve geçişlidir.
:::

::: proof
Madde 1'i varsayalım. $G$ grubu basit Cayley çizgesi üzerinde $k \cdot g = kg$ ile etki eder. Bu, komşuluğu korur, çünkü $(kg)^{-1}(kh) = g^{-1}h$'dir. İki $u, v$ köşesi için $ku = v$ olan biricik $k$, $vu^{-1}$'dir.

Madde 2'yi varsayalım. Bir $v_0$ köşesi seçin ve $S$, $sv_0$'ın $v_0$'ın bir komşusu olduğu $s \in G$ elemanlarının kümesi olsun. Farklı $s$'ler farklı komşular verir, bu yüzden $S$ sonludur; ilmek olmadığı için de $1 \notin S$'dir. $\varphi \colon G \to V$, $\varphi(g) = gv_0$ dönüşümü birebir örtendir. $gv_0$ ve $hv_0$ köşeleri, ancak ve ancak $v_0$ ve $g^{-1}hv_0$ komşu ise, yani $g^{-1}h \in S$ ise komşudur. $s \in S$ ise $s^{-1}$, $v_0, sv_0$ komşularını $s^{-1}v_0, v_0$ köşelerine götürür, bu yüzden $s^{-1} \in S$'dir. Böylece $S$'nin $G$'yi ürettiğini bildiğimiz anda $\varphi$, $G$ ve $S$'nin basit Cayley çizgesinden $\Gamma$'ya bir izomorfizmadır. $g \in G$ olsun. $\Gamma$ bağlantılı olduğu için, her biri bir öncekinin komşusu olan ve $g_0 = 1$ ile $g_k = g$ koşullarını sağlayan $v_0 = g_0v_0, g_1v_0, \dots, g_kv_0 = gv_0$ köşeleri vardır. O zaman $s_i = g_{i-1}^{-1}g_i \in S$ ve $g = s_1 s_2 \cdots s_k$ olur.
:::

Teorem Sabidussi'ye aittir [@sabidussi1958]. Madde 2'deki etkinin ayrıtlar üzerinde serbest olması gerekmez. $s \in S$'nin mertebesi $2$ ise $gsg^{-1}$, $g$ ve $gs$ köşelerinin yerlerini değiştirir, bu yüzden aralarındaki çizginin orta noktasını sabit bırakır.

::: example ex:wmet-hexagon (Bir çizge ve iki grup)
Bir altıgen, $\mathbb{Z}/6$'nın $S = \{1\}$ ile basit Cayley çizgesidir: grup dönmelerle etki eder. Aynı zamanda $S_3$'ün $S = \{ (1\ 2), (2\ 3) \}$ ile basit Cayley çizgesidir. $(1\ 2)(2\ 3)$ çarpımının mertebesi $3$'tür, bu yüzden iki üreteci sırayla kullanan yürüyüş altı elemanın hepsini ziyaret eder ve sonra kapanır. Burada üreteçler, eksenleri iki komşu kenarın orta noktalarından geçen yansımalar olarak etki eder. Demek ki çizge grubu belirlemez.
:::

::: check chk:wmet-graph
1. Hangi durumda $\mathrm{Cay}(G, S)$'de $1$ ile $s$ arasında iki ayrıt vardır?
2. $\mathrm{Cay}(\mathbb{Z}, \{1\})$'de $e_{0,1}$ ayrıtının orta noktasından $4$ köşesine uzaklık kaçtır?
3. $(0, 0)$'dan $(2, 2)$'ye, $\mathbb{Z}^2$ içinde $(1, 0)$ ve $(0, 1)$ üreteçleriyle kaç jeodezik gider?
4. $\mathbb{Z}/6$ grubu, bir üçgen prizmanın altı köşesi üzerinde serbest ve geçişli olarak etki eder. Hangi $S$ kümesi prizmayı verir?
:::

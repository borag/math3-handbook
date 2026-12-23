---
title: "Lipschitz bölgeleri"
source: content/N11-elliptic-equations/01-sobolev-spaces/06-esb-domains.md
source_hash: "764d99f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Grafik olan sınırlar

Sınırda olan her şey için $U$ üzerinde bir koşula ihtiyacımız vardır. Pürüzsüz bir sınır gerektiğinden fazlasıdır: bir küpe ve bir koniye izin verilmelidir. Koşul, her sınır noktasının yakınında $U$'nun bir grafiğin tek bir tarafında olmasıdır.

::: definition def:esb-lipschitz-domain (Lipschitz bölgesi)
Sınırlı bir $U \subset \mathbb{R}^n$ açık kümesi, $n \ge 2$, her $x_0 \in \partial U$ aşağıdaki özelliği taşıyorsa bir **Lipschitz bölgesi**dir (Lipschitz domain). Öyle bir $B = B_r(x_0)$ yuvarı, eksenlerin bir döndürmesi ve bir $\psi \colon \mathbb{R}^{n-1} \to \mathbb{R}$ Lipschitz fonksiyonu vardır ki yeni $y = (y', y_n)$ koordinatlarında şu geçerlidir:
$$ U \cap B = \{ y \in B : y_n > \psi(y') \} . $$ {#eq:esb-graph}
$(B, \psi)$'ye bir *harita* deriz. $n = 1$ için bir Lipschitz bölgesi, birbirlerine uzaklıkları pozitif olan sınırlı açık aralıkların sonlu bir birleşimidir. O zaman bir uç noktadaki harita, sabit bir $\psi$ ve $y = \pm x$ ile bir $y > \psi$ yarı doğrusudur. Aşağıdaki ispatlar, $\mathbb{R}^{n-1}$ üzerindeki integralin yerine uç noktalar üzerinden bir toplamla geçerlidir.
:::

Bir haritada $\partial U \cap B$, $\psi$'nin grafiğinin $B$'deki parçasıdır. $U$'nun bağlantılı olmasını istemeyiz. $\partial U$ kompakt olduğundan sonlu sayıda harita onu örter.

::: example ex:esb-domains (Hangi kümeler Lipschitz bölgesidir)
Sınırı $C^1$ sınıfından olan her sınırlı açık küme bir Lipschitz bölgesidir. Sınırlı, dışbükey ve açık her $U$ kümesi de öyledir: $B_\rho(z) \subset U$ ise eksenleri $x_0 \in \partial U$'da, $e_n$, $x_0$'dan $z$'ye yönelecek biçimde döndürün. Yarığı olmayan ve açıları $(0, 2\pi)$'de olan bir çokgen bir Lipschitz bölgesidir: bir köşede eksenleri, $y_2$ açıortay boyunca $U$'nun içine doğru gidecek biçimde döndürün. L biçimli bir odaya ve bir dairesel halkaya izin vardır.

Üç küme Lipschitz bölgesi değildir. @pit:esb-boundary-smooth kutusunun yarıklı diski sınırının iki tarafında da bulunur. $0 < x < 1$, $0 < y < x^5$ kümesinin $0$'da bir sivri noktası vardır ve döndürülmüş hiçbir eksen, $0$'ın yakınındaki bütün sınır noktalarından onun içine yönelmez. Bir köşede birbirine değen iki açık kare, orada bir grafiğin tek bir tarafında değildir (@fig:esb-lipschitz).
:::

::: figure fig:esb-lipschitz {fig=n11-esb-lipschitz width=0.95}
(a) Köşesi olan bir sınır, döndürülmüş bir eksen üzerinde bir grafik olarak, bir $B$ yuvarıyla. (b) Bir sivri nokta, görünür olması için $0 < y < x^2$ olarak çizilmiş: ucun yakınında, alt kenardan pozitif eğimli herhangi bir yönde giden bir doğru kısa bir yoldan sonra kümeden çıkar. (c) Bir yarık: küme sınırının iki tarafında da bulunur.
:::

Bir yerelleştirme her önermeyi tek bir haritaya indirger. $B_1, \dots, B_N$, $\partial U$'yu örten haritaların yuvarları olsun. @thm:esb-meyers-serrin teoreminin ispatındaki gibi, değerleri $[0, 1]$'de olan ve şunu sağlayan $\zeta_0 \in C_c^\infty(U)$ ve $i \ge 1$ için $\zeta_i \in C_c^\infty(B_i)$ vardır:
$$ \zeta_0 + \zeta_1 + \dots + \zeta_N = 1 \qquad \text{şunun yakınında: } \bar U . $$ {#eq:esb-partition}
$\Omega_i = \{ y_n > \psi_i(y') \}$, grafiğin üstündeki kümenin tamamı olsun. $u \in W^{k,p}(U)$ için $\zeta_i u$ fonksiyonu, $\partial B_i$'nin $U$'daki parçasının yakınında $0$'dır. $0$ ile genişletildiğinde $W^{k,p}(\Omega_i)$'dedir ve normu en çok $C \lVert u \rVert_{W^{k,p}(U)}$'dur. Demek ki $\Omega = \Omega_i$ üzerinde çalışabilir ve $e_n$ yönünde serbestçe hareket edebiliriz.

## Diverjans teoremi

N9, @eq:plp-divergence diverjans teoremini pürüzsüz sınırlar için ispatsız kullandı. Şimdi daha fazlasını ispatlıyoruz. Tek bir harita için, $(y', \psi(y'))$ noktasında şöyle tanımlayalım:
$$ \nu = \frac{(\nabla \psi, -1)}{\sqrt{1 + |\nabla \psi|^2}} , \qquad dS = \sqrt{1 + |\nabla \psi(y')|^2} \, dy' $$ {#eq:esb-surface}
Rademacher teoremi gereğince ikisi de hemen her $y'$ için vardır. $\nu$ vektörü grafiğe ortogonaldir, uzunluğu $1$'dir ve $U$'nun dışına yönelir.

::: lemma lem:esb-one-chart (Tek bir harita)
$\psi$ Lipschitz olmak üzere $\Omega = \{ y_n > \psi(y') \}$ olsun ve $F \in C^1(\mathbb{R}^n; \mathbb{R}^n)$'nin desteği kompakt olsun. O zaman şu geçerlidir:
$$ \int_\Omega \operatorname{div} F \, dy = \int_{\mathbb{R}^{n-1}} F(y', \psi(y')) \cdot (\nabla \psi(y'), -1) \, dy' . $$
:::

::: proof
Sabit tutulan $y'$ için, $s > 0$ ile $y_n = \psi(y') + s$ koyarız. Son bileşen için şu geçerlidir:
$$ \int_{\mathbb{R}^{n-1}} \int_0^\infty (\partial_n F_n)(y', \psi(y') + s) \, ds \, dy' = -\int_{\mathbb{R}^{n-1}} F_n(y', \psi(y')) \, dy' . $$
$i < n$ olsun ve $s > 0$'ı sabit tutalım. $G(y') = F_i(y', \psi(y') + s)$ fonksiyonu kompakt destekli bir Lipschitz fonksiyonudur, dolayısıyla doğrular boyunca integral alarak $\int \partial_i G \, dy' = 0$ buluruz. $\psi$'nin türevlenebilir olduğu yerde, $(y', \psi(y') + s)$'de $\partial_i G = \partial_i F_i + \partial_n F_i \, \partial_i \psi$'dir. $s$ üzerinden de integral alın:
$$ \int_\Omega \partial_i F_i \, dy = -\int_{\mathbb{R}^{n-1}} \partial_i \psi(y') \int_0^\infty (\partial_n F_i)(y', \psi(y') + s) \, ds \, dy' = \int_{\mathbb{R}^{n-1}} F_i(y', \psi(y')) \, \partial_i \psi(y') \, dy' . $$
Bütün bileşenler üzerinden toplam iddiadır.
:::

::: theorem thm:esb-divergence (Lipschitz bölgelerinde diverjans teoremi)
$U$ bir Lipschitz bölgesi olsun. $\partial U$ üzerinde sonlu bir $S$ Borel ölçüsü ve birim vektörlerden oluşan ölçülebilir bir $\nu$ alanı vardır; öyle ki $\bar U$ üzerinde $C^1$ sınıfından bütün $F$'ler için şu geçerlidir:
$$ \int_U \operatorname{div} F \, dx = \int_{\partial U} F \cdot \nu \, dS . $$ {#eq:esb-divergence}
Her haritada bunları @eq:esb-surface verir. $S$ ölçüsü biriciktir, $\nu$ ise $S$ ölçüsü $0$ olan bir küme farkıyla biriciktir.
:::

::: proof
*Teklik.* $(S, \nu)$ ve $(S', \nu')$ ikisi de @eq:esb-divergence eşitliğini sağlasın. O zaman bileşenleri polinom olan bütün $F$'ler için, Stone-Weierstrass teoremi (@thm:sw-stone-weierstrass) gereğince de $\partial U$ üzerinde sürekli bütün $F$'ler için $\int F \cdot \nu \, dS = \int F \cdot \nu' \, dS'$ olur. $\mu = S + S'$ ile $dS = s \, d\mu$ ve $dS' = s' \, d\mu$ yazın. O zaman $\mu$'ye göre hemen her yerde $s \nu = s' \nu'$ olur. Uzunlukları alın: $s = s'$. Demek ki $S = S'$'dür ve hemen her yerde $\nu = \nu'$'dür.

*Bütün haritalardan tek bir ölçü.* İki harita $W = B \cap B'$ açık kümesinde örtüşsün. $W$'de kompakt destekli, $C^1$ sınıfından $F$ için @lem:esb-one-chart, $\int_U \operatorname{div} F \, dx$'i iki yoldan $\partial U \cap W$ üzerinde bir integral olarak verir. İlk adımdaki gibi, iki $(S, \nu)$ çifti $\partial U \cap W$ üzerinde aynıdır. Demek ki @eq:esb-surface formülleri $\partial U$ üzerinde tek bir ölçü ve tek bir alan tanımlar.

*Formül.* $F$, $\bar U$ üzerinde $C^1$ sınıfından olsun. $\bar U$ için bir kesme fonksiyonuyla çarpıldıktan sonra $\mathbb{R}^n$ üzerinde tanımlıdır. @eq:esb-partition ile, $\bar U$'nun yakınında $F = \sum_{i \ge 0} \zeta_i F$'dir. $\zeta_0 F$ alanının $U$'da kompakt desteği vardır, dolayısıyla diverjansının integrali $0$'dır. $i \ge 1$ olan $\zeta_i F$ için $B_i$ haritasında @lem:esb-one-chart lemmasını kullanın. Toplam, @eq:esb-divergence eşitliğidir.
:::

Demek ki yüzey ölçüsü haritalara bağlı değildir ve pürüzsüz sınırlar için N9'un ölçüsüdür. $L^p(\partial U)$ uzayı $S$'ye aittir. $n = 1$ için ölçü, aralıkların uç noktalarını sayar ve $\nu = \pm 1$'dir.

## Sınıra kadar pürüzsüz

::: theorem thm:esb-density-boundary (Sınıra kadar yoğunluk)
$U$ bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. $C_c^\infty(\mathbb{R}^n)$'deki fonksiyonların $U$'ya kısıtlamaları $W^{k,p}(U)$'da yoğundur. $u \in W^{k,p}(U)$ ayrıca $\bar U$ üzerinde sürekliyse, $W^{k,p}(U)$'da ve $\bar U$ üzerinde düzgün olarak $u$'ya yakınsayan böyle fonksiyonlar vardır.
:::

::: proof
Plan: her haritada fonksiyonu $U$'nun biraz dışına kaydırın; böylece bir yumuşatıcı için yer açılır.

$\zeta_0 u$ fonksiyonu test fonksiyonlarının bir limitidir (@prop:esb-local-approximation). $\Omega = \Omega_i$ üzerinde $w = \zeta_i u$ olsun ve $L$, $\psi$'nin Lipschitz sabiti olsun. $t > 0$ için $w_t(y) = w(y + t e_n)$ fonksiyonu, $\Omega$'yı içeren $\Omega_t = \Omega - t e_n$ üzerinde tanımlıdır. Ötelemeler $L^p$'de süreklidir (@prop:lsp-translation), dolayısıyla $t \to 0$ iken $W^{k,p}(\Omega)$'da $w_t \to w$'dir.

$y \in \Omega$ ve $\varepsilon \le \frac{t}{1 + L}$ ile $|z - y| < \varepsilon$ olsun. O zaman şu geçerlidir:
$$ z_n + t > y_n - \varepsilon + t > \psi(y') + L \varepsilon \ge \psi(z') . $$
Demek ki bütün $y \in \Omega$ için $B_\varepsilon(y) \subset \Omega_t$'dir. $\Omega_t$'nin dışında $w_t = 0$ koyun. O zaman $w_t * \rho_\varepsilon$, $\mathbb{R}^n$ üzerinde kompakt destekli ve pürüzsüzdür. @lem:esb-mollify lemmasındaki gibi, $\Omega$'nın noktalarındaki türevleri $(\partial^\alpha w_t) * \rho_\varepsilon$'dur, dolayısıyla $\varepsilon \to 0$ iken $W^{k,p}(\Omega)$'da $w_t$'ye yakınsar.

Önce $t$'yi, sonra $\varepsilon$'u seçin. Küçük $t$ ve $\varepsilon$ için $w_t * \rho_\varepsilon$ fonksiyonunun desteği, $\Omega_i$ ile $U$'nun aynı olduğu $B_i$'dedir. $i$ üzerinden toplam, $\sum_{i \ge 0} \zeta_i u = u$'ya yaklaşır.

$u$, $\bar U$ üzerinde sürekliyse $w$, $\bar \Omega$ üzerinde düzgün süreklidir. Demek ki $\bar\Omega$ üzerinde düzgün olarak $w_t \to w$ ve $w_t * \rho_\varepsilon \to w_t$'dir; $\zeta_0 u$ da bir düzgün limittir.
:::

## Genişletme

::: theorem thm:esb-extension (Genişletme)
$U$ bir Lipschitz bölgesi ve $1 \le p < \infty$ olsun. $U$ üzerinde hemen her yerde $Eu = u$ olan sınırlı bir doğrusal $E \colon W^{1,p}(U) \to W^{1,p}(\mathbb{R}^n)$ dönüşümü, yani bir **genişletme operatörü** (extension operator) vardır. Bütün $Eu$ fonksiyonları ortak bir sınırlı kümenin dışında $0$'dır.
:::

::: proof
Plan: her haritada grafiğe göre yansıtın.

$\Omega = \{ y_n > \psi(y') \}$ ve $\sigma(y) = (y', 2\psi(y') - y_n)$ olsun. Bu dönüşüm kendisinin tersidir, $\mathbb{R}^n$ üzerinde bi-Lipschitz'dir ve grafiğin altındaki kümeyi $\Omega$'ya götürür. $\Omega$ üzerindeki bir $w$ fonksiyonu için $\Omega$ üzerinde $Rw = w$, grafiğin altında $Rw = w \circ \sigma$ olsun.

Önce $w$, $C_c^\infty(\mathbb{R}^n)$'deki bir fonksiyonun kısıtlaması olsun. O zaman $Rw$ grafiğin bir yanından öteki yanına geçerken süreklidir ve kompakt destekli bir Lipschitz fonksiyonudur. @prop:esb-lipschitz gereğince klasik gradyanı zayıf gradyanıdır. Grafiğin altında @prop:esb-change gereğince şu geçerlidir:
$$ \lVert Rw \rVert_{W^{1,p}(\mathbb{R}^n)} \le C \lVert w \rVert_{W^{1,p}(\Omega)} . $$ {#eq:esb-reflect}
Şimdi $w \in W^{1,p}(\Omega)$, sınırlı bir kümenin dışında $0$ olsun. @thm:esb-density-boundary teoreminin ispatı gereğince $w$ böyle kısıtlamaların bir limitidir, dolayısıyla @eq:esb-reflect $w$ için de geçerlidir.

$\chi_i \in C_c^\infty(B_i)$, $\zeta_i$'nin desteğinin yakınında $1$ olsun ve $R_i$, $\psi_i$'nin grafiğine göre yansıtma olsun. Şöyle koyarız:
$$ Eu = \zeta_0 u + \sum_{i=1}^N \chi_i \, R_i(\zeta_i u) . $$
$U$ üzerinde $i \ge 1$ olan terim $\zeta_i u$'dur, çünkü $U$ ve $\Omega_i$, $B_i$'de aynıdır. Demek ki $U$ üzerinde $Eu = u$'dur. $E$ dönüşümü doğrusaldır, @lem:esb-leibniz ve @eq:esb-reflect onun sınırlı olduğunu gösterir ve destekler $\bar U$ ile $B_i$ yuvarlarının birleşimindedir.
:::

@fig:esb-reflection yansıtmayı gösteriyor. Operatör $p$'ye bağlı değildir.

::: figure fig:esb-reflection {fig=n11-esb-reflection width=0.9}
(a) $\sigma$ dönüşümü, $\psi$'nin grafiğinin altındaki her noktayı, aynı düşey doğru üzerinde, grafiğin üstündeki aynı yükseklik farkında olan bir noktaya taşır. (b) $w$'nin ve genişletmesinin bir düşey doğru boyunca değerleri. Genişletme grafikte süreklidir ve orada bir köşesi vardır.
:::

::: example ex:esb-cusp (Bir sivri noktanın genişletme operatörü yoktur)
Düzlemde $U = \{ 0 < x < 1, \ 0 < y < x^5 \}$ ve $u(x, y) = x^{-3/2}$ olsun. O zaman şunlar geçerlidir:
$$ \int_U u^2 = \int_0^1 x^{-3} x^5 \, dx = \frac13 , \qquad \int_U |\nabla u|^2 = \frac94 \int_0^1 x^{-5} x^5 \, dx = \frac94 , \qquad \int_U u^4 = \int_0^1 x^{-6} x^5 \, dx = \infty . $$
Demek ki $u \in H^1(U)$ ve $u \notin L^4(U)$'dur. Ama $H^1(\mathbb{R}^2)$'deki her fonksiyon $L^4(\mathbb{R}^2)$'dedir. Bir $v$ test fonksiyonu için $v(x, y)^2 \le \int |\partial_2 (v^2)| \, dy = 2 \int |v \, \partial_2 v| \, dy$'dir ve $\partial_1$ ve $dx$ ile de aynısı geçerlidir. İki sınırın çarpımının $\mathbb{R}^2$ üzerinde integrali şunu verir:
$$ \int_{\mathbb{R}^2} v^4 \, dx \, dy \le 4 \int |v \, \partial_2 v| \, dx \, dy \int |v \, \partial_1 v| \, dx \, dy \le 4 \lVert v \rVert_{L^2}^2 \lVert \nabla v \rVert_{L^2}^2 , $$ {#eq:esb-ladyzhenskaya}
ve limitlerle bu, bütün $v \in H^1(\mathbb{R}^2)$ için geçerlidir. Demek ki $H^1(\mathbb{R}^2)$'deki hiçbir fonksiyon $U$ üzerinde $u$ ile aynı değildir.
:::

::: check chk:esb-domains
1. $(0, 1)^2$ birim karesini $0$ köşesinin yakınında bir grafiğin üstündeki bir küme olarak yazın. $\psi$ nedir?
2. Düzlemde $\psi(y') = m |y'|$ için dışa doğru normali ve $dS$'yi bulun.
3. Yarı uzay üzerinde $w(y) = y_n$ olsun. $Rw$ nedir? $C^1$ sınıfından mıdır?
:::

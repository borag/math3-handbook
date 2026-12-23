---
title: "Dalgacık"
source: content/C6-signal-processing/07-wavelets/03-wvlt-basis.md
source_hash: "b7b55728"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(V_j)$, ölçekleme fonksiyonu $\varphi$ ve filtresi $h$ olan bir çok çözünürlüklü analiz olsun. İki ölçek arasındaki ayrıntılar şu uzayı oluşturur:
$$ W_j = \{ f \in V_{j + 1} : f \perp V_j \} , \qquad V_{j + 1} = V_j \oplus W_j . $$ {#eq:wvlt-details}
Haar için $\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$ fonksiyonu ve ötelemeleri $W_0$'ı gerer. Genel olarak böyle bir fonksiyon arıyoruz. $V_1$'dedir, dolayısıyla onun da bir filtresi vardır. Doğru seçim, $h$'yi ters çevirmek, işaretleri birer atlayarak değiştirmek ve sonucu ötelemektir:
$$ g[n] = (-1)^n \, \overline{h[1 - n]} , \qquad \psi(x) = \sqrt2 \sum_{n \in \mathbb{Z}} g[n] \, \varphi(2x - n) . $$ {#eq:wvlt-psi}
Haar için bu, $g[0] = \frac{1}{\sqrt2}$ ve $g[1] = -\frac{1}{\sqrt2}$ verir, dolayısıyla $\psi$ Haar dalgacığıdır. $m_1 = \frac{1}{\sqrt2} \hat g$ olsun. Toplamda $l = 1 - n$ ile şu geçerlidir:
$$ m_1(\omega) = \frac{1}{\sqrt2} \sum_l (-1)^{1 - l} \, \overline{h[l]} \, e^{-i(1 - l)\omega} = -e^{-i\omega} \, \overline{m_0(\omega + \pi)} . $$ {#eq:wvlt-m1}
$h$'nin bir frekansı geçirdiği yerde $g$ onu durdurur. Demek ki $g$ bir yüksek geçiren filtredir.

::: lemma lem:wvlt-unitary (Bir üniter matris) {lean="none: the unitary matrix of the two filters needs their responses m_0 and m_1 as functions in L^2 of the circle with the conjugate mirror condition almost everywhere, which the Lean files do not develop"}
$h$ bir eşlenik ayna filtresi olsun. Hemen her $\omega$ için şu matris üniterdir:
$$ M(\omega) = \begin{pmatrix} m_0(\omega) & m_0(\omega + \pi) \\ m_1(\omega) & m_1(\omega + \pi) \end{pmatrix} $$ {#eq:wvlt-matrix}
Bir $(a, d) \in \ell^2(\mathbb{Z}) \times \ell^2(\mathbb{Z})$ çiftini
$$ c[n] = \sum_k h[n - 2k] \, a[k] + \sum_k g[n - 2k] \, d[k] $$ {#eq:wvlt-synthesis}
dizisine gönderen dönüşüm, $\ell^2(\mathbb{Z})$ üzerine bir üniter dönüşümdür.
:::

::: proof
@eq:wvlt-cmf ve @eq:wvlt-m1 gereğince $M$'nin satırlarının normu $1$'dir. @eq:wvlt-m1 ve $2\pi$ periyodu gereğince çarpımları şudur:
$$ m_0(\omega) \, \overline{m_1(\omega)} + m_0(\omega + \pi) \, \overline{m_1(\omega + \pi)} = -e^{i\omega} m_0(\omega) \, m_0(\omega + \pi) + e^{i\omega} m_0(\omega + \pi) \, m_0(\omega) = 0 . $$
Demek ki $M(\omega)$ üniterdir. Sonlu $a$, $d$ dizileri için @eq:wvlt-synthesis dizisinin dönüşümü şudur:
$$ \tfrac{1}{\sqrt2} \, \hat c(\omega) = m_0(\omega) \, \hat a(2\omega) + m_1(\omega) \, \hat d(2\omega) . $$ {#eq:wvlt-synthesis-hat}
$\hat a(2\omega)$ ve $\hat d(2\omega)$'nın periyodu $\pi$ olduğundan $\omega$ ve $\omega + \pi$'deki değerler birlikte şudur:
$$ \tfrac{1}{\sqrt2} \, \big( \hat c(\omega), \ \hat c(\omega + \pi) \big) = \big( \hat a(2\omega), \ \hat d(2\omega) \big) \, M(\omega) . $$ {#eq:wvlt-pair}
Üniter bir matris bir satırın normunu korur, dolayısıyla $\frac12 |\hat c(\omega)|^2 + \frac12 |\hat c(\omega + \pi)|^2 = |\hat a(2\omega)|^2 + |\hat d(2\omega)|^2$'dir. $[0, \pi]$ üzerinde integral alır ve Parseval özdeşliğini kullanırız: $\lVert c \rVert^2 = \lVert a \rVert^2 + \lVert d \rVert^2$. Demek ki dönüşüm bütün çiftler üzerinde bir izometriye genişler ve @eq:wvlt-pair hâlâ geçerlidir. Örtendir: verilen bir $c$ için @eq:wvlt-pair denklemini $M(\omega)^{-1} = M(\omega)^*$ ile çözün. $\omega + \pi$'deki çözüm $\omega$'dakiyle aynıdır, çünkü @eq:wvlt-pair eşitliğinin solundaki iki eleman ve $M$'nin iki sütunu yer değiştirir. Demek ki çözüm $2\omega$'nın fonksiyonlarından oluşur ve bunlar $L^2$'dedir.
:::

::: theorem thm:wvlt-mallat-meyer (Mallat ve Meyer) {lean="none: Mallat and Meyer's theorem needs a multiresolution analysis on L^2 of the line, which Mathlib does not have"}
$(V_j)$, ölçekleme fonksiyonu $\varphi$ ve filtresi $h$ olan bir çok çözünürlüklü analiz, $\psi$ de @eq:wvlt-psi içindeki fonksiyon olsun. Her $j$ için, $k \in \mathbb{Z}$ olmak üzere $\psi_{j, k}$ fonksiyonları $W_j$'nin bir ortonormal tabanıdır. $j, k \in \mathbb{Z}$ olmak üzere bütün $\psi_{j, k}$ fonksiyonları birlikte $L^2(\mathbb{R})$'nin bir ortonormal tabanıdır.
:::

::: proof
$k$ kadar ötelenen @eq:wvlt-refinement ve @eq:wvlt-psi gereğince şu geçerlidir:
$$ \varphi_{0, k} = \sum_n h[n - 2k] \, \varphi_{1, n} , \qquad \psi_{0, k} = \sum_n g[n - 2k] \, \varphi_{1, n} . $$ {#eq:wvlt-two-scale}
Demek ki $\sum_k a[k] \varphi_{0, k} + \sum_k d[k] \psi_{0, k}$ fonksiyonunun, $V_1$'in $\varphi_{1, n}$ ortonormal tabanındaki katsayıları @eq:wvlt-synthesis içindeki $c[n]$'lerdir. @prop:wvlt-refinement önermesinin 2. maddesi gereğince $h$ bir eşlenik ayna filtresidir, dolayısıyla @lem:wvlt-unitary gereğince $(a, d) \mapsto c$ dönüşümü üniter ve örtendir. Üniter dönüşümler ortonormal tabanları ortonormal tabanlara gönderir. Demek ki $\varphi_{0, k}$'ler ve $\psi_{0, k}$'ler birlikte $V_1$'in bir ortonormal tabanıdır. $\varphi_{0, k}$'ler $V_0$'ın bir ortonormal tabanıdır, dolayısıyla $\psi_{0, k}$'ler $W_0$'ın bir ortonormal tabanıdır. $f \mapsto 2^{j/2} f(2^j x)$ üniter dönüşümü $V_0$, $V_1$ ve $W_0$'ı $V_j$, $V_{j + 1}$ ve $W_j$'ye gönderir ve bu, her $j$ için birinci iddiayı verir.

$i < j$ için $W_i$ uzayı $V_{i + 1} \subseteq V_j$ içindedir ve $W_j$, $V_j$'ye ortogonaldir. Demek ki bütün $\psi_{j, k}$'ler ortonormaldir. Tam olduklarını ispatlamak için $f \in L^2(\mathbb{R})$ ve $J > 0$ olsun. @eq:wvlt-details eşitliğinden şu çıkar:
$$ P_J f - P_{-J} f = \sum_{j = -J}^{J - 1} \sum_k \langle \psi_{j, k}, f \rangle \, \psi_{j, k} . $$ {#eq:wvlt-telescope}
$J \to \infty$ iken $P_J f \to f$ olur, çünkü uzaylar büyür ve birleşimleri yoğundur. Sağ taraf $L^2$'de yakınsar, çünkü bir ortonormal sistemin katsayılarının kareleri toplanabilirdir. Demek ki $P_{-J} f$'nin de bir limiti vardır. Limit her $V_j$ uzayındadır, dolayısıyla $0$'dır. Demek ki $f = \sum_{j, k} \langle \psi_{j, k}, f \rangle \, \psi_{j, k}$'dir.
:::

$\psi_{j, k}$'leri $L^2(\mathbb{R})$'nin bir ortonormal tabanı olan bir $\psi$ fonksiyonuna **dalgacık** (wavelet) denir. @thm:wvlt-mallat-meyer gereğince her çok çözünürlüklü analiz bir dalgacık verir. İnce ölçekler üzerinden toplam, ortalamalar ve farklar için olduğu gibi, ayrıntıların bir toplamıdır: $P_{j + 1} f = P_j f + \sum_k \langle \psi_{j, k}, f \rangle \, \psi_{j, k}$.

::: example ex:wvlt-two-extremes (Haar'ın ve Shannon'ın dalgacıkları)
$\varphi = \operatorname{sinc}$ için $\hat\varphi = \mathbf{1}_{[-1/2, 1/2]}$'dir ve @eq:wvlt-refinement-hat, $|\omega| < \frac\pi2$ için $m_0(\omega) = 1$ ve $\frac\pi2 < |\omega| \le \pi$ için $0$ verir. Demek ki @eq:wvlt-m1 gereğince şu geçerlidir:
$$ \hat\psi(\xi) = m_1(\pi\xi) \, \hat\varphi\big( \tfrac\xi2 \big) = -e^{-i\pi\xi} \, \mathbf{1}_{\{1/2 < |\xi| \le 1\}}(\xi) , \qquad \psi(x) = \operatorname{sinc}(y) - 2 \operatorname{sinc}(2y) , \quad y = x - \tfrac12 . $$
Shannon'ın $\psi_{j, k}$ fonksiyonu tam olarak $2^{j - 1} < |\xi| \le 2^j$ oktavını kaplar, ama yalnızca $\frac{1}{|x|}$ gibi azalır. Demek ki yayılımı sonsuzdur. Haar için durum tersidir: $\psi$, $[0, 1)$ üzerinde yaşar, ama $|\hat\psi(\xi)|$'nin büyüklüğü $\frac{1}{|\xi|}$ mertebesindedir ve $\Delta(\hat\psi) = \infty$'dur.
:::

Bunlar @sec:tfrq-balian-low kısmındaki iki uç durumun aynısıdır. Orada Balian-Low teoremi, taşınmış ve modüle edilmiş pencerelerden oluşan hiçbir ortonormal tabanın bunların arasında bulunmadığını söyledi. Dalgacıklar için böyle bir engel yoktur. Meyer, $\hat\varphi$ için kutunun yerine pürüzsüz bir fonksiyon alarak Schwartz uzayında ortonormal bir $\psi$ dalgacığı buldu [@daubechies1992, Bölüm 4]. @sec:wvlt-daubechies kısmında kompakt destekli sürekli dalgacıklarla karşılaşacağız.

Fark, kutuların biçimindedir (@fig:wvlt-tilings). $\psi_{j, k}$'nin kutusunun genişliği $2^{-j}$, $0$ frekansının her yanındaki yüksekliği $2^{j - 1}$'dir. İnce ölçekler yüksek frekansları kısa bir süre, kaba ölçekler alçak frekansları uzun bir süre görür. Bu, kısa tıkları ve uzun yavaş parçaları olan sinyallere uygundur. Frekansı yüksek olan uzun bir ton ise ona pek uymaz.

::: figure fig:wvlt-tilings {fig=c6-wvlt-tilings width=0.95}
Bir taban vektörü, zaman (yatay) ve frekans (düşey) düzleminin hangi parçasını betimler? Solda: tek tek örnekler, yalnızca zamanda keskin. Ortada: eşit kutularıyla bir Gabor sistemi. Sağda: frekans iki katına çıktığında kutularının genişliği yarıya inen dalgacıklar. Bütün kutuların alanı aynıdır. Her koyu kutu bir taban vektörü için bir örnektir.
:::

::: check chk:wvlt-basis
1. $h[0], h[1], h[2], h[3]$ filtresi için hangi $g[n]$'ler sıfırdan farklıdır ve $\varphi$, $[0, 3]$ üzerinde yaşıyorsa $\psi$ hangi aralık üzerinde yaşar?
2. $\hat\varphi$ sürekli ve $\hat\varphi(0) = 1$ olsun ve $h$ sonlu olsun. Neden $\int \psi = 0$'dır?
3. Shannon'ın $\psi_{3, k}$'si hangi oktavda yaşar?
:::

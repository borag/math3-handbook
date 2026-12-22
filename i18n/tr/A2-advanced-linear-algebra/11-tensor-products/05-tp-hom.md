---
title: Tensör olarak dönüşümler
source: content/A2-advanced-linear-algebra/11-tensor-products/05-tp-hom.md
source_hash: "9b52c847"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$w$ sütununun ve $a^{\mathsf T}$ satırının dış çarpımı $w a^{\mathsf T}$, $v \mapsto (a^{\mathsf T} v) w$ ile verilen doğrusal dönüşümdür ve satır bir doğrusal fonksiyoneldir. Bu kısımda her doğrusal dönüşümün böyle çarpımların toplamı olduğunu gösteriyoruz, sonra iz ve bileşkeyi tensörler üzerinde birer işlem olarak okuyoruz.

## Tensörlerden doğrusal dönüşümler

$V$ ve $W$, $F$ üzerinde vektör uzayları olsun ve $V^{*}$, $V$'nin dual uzayı olsun (@def:dual-space). $\alpha \in V^{*}$ ve $w \in W$ için $v \mapsto \alpha(v) w$ dönüşümü $V$'den $W$'ye doğrusaldır. $\alpha \ne 0$ ve $w \ne 0$ ise görüntüsü $w$'den geçen doğrudur. Bu dönüşüm $(\alpha, w)$ ikilisine çift doğrusal olarak bağlıdır. Evrensel özellik gereğince şu koşulu sağlayan tek bir doğrusal dönüşüm vardır:
$$ \Phi : V^{*} \otimes W \to \operatorname{Hom}(V, W), \qquad \Phi(\alpha \otimes w)(v) = \alpha(v)\, w. $$ {#eq:tp-hom-map}

::: theorem thm:tp-hom (Doğrusal dönüşümler tensörlerdir)
$V$ ve $W$ sonlu boyutlu ise @eq:tp-hom-map ile verilen $\Phi$ dönüşümü bir izomorfizmadır: $V^{*} \otimes W \cong \operatorname{Hom}(V, W)$.
:::

::: proof
$e_1, \dots, e_n$, $V$'nin bir tabanı olsun ve dual tabanı $\varepsilon_1, \dots, \varepsilon_n$ olsun (@thm:dual-basis). $f_1, \dots, f_m$ de $W$'nin bir tabanı olsun. @thm:tp-basis gereğince $\varepsilon_j \otimes f_i$ tensörleri $V^{*} \otimes W$'nin bir tabanını oluşturur. $\Phi(\varepsilon_j \otimes f_i)$ dönüşümü $e_j$'yi $f_i$'ye, diğer $e_k$'leri 0'a gönderir. Bu yüzden matrisi, $(i, j)$ yerinde tek bir 1 bulunan ve öteki elemanları 0 olan $E_{ij}$ matrisidir. Bu $mn$ matris, $m \times n$ boyutlu matrislerin bir tabanını oluşturur. Dolayısıyla $\Phi(\varepsilon_j \otimes f_i)$ dönüşümleri $\operatorname{Hom}(V, W)$'nin bir tabanını oluşturur. Bir tabanı bir tabana gönderen doğrusal dönüşüm bir izomorfizmadır.
:::

::: lean thm:tp-hom
:::

İspat geri dönüşün yolunu da verir. İki tabanda matrisi $[a_{ij}]$ olan bir $T$ dönüşümü şudur:
$$ T = \Phi\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes f_i\Bigr). $$ {#eq:tp-hom-coordinates}

Teorem sonsuz boyutta geçerli değildir. $\Phi$ yine birebirdir ama sonlu bir $\sum_k \alpha_k \otimes w_k$ toplamı, görüntüsü $w_k$'lerin germesinde kalan, yani rankı sonlu olan bir dönüşüm verir. $F[x]$'in birim dönüşümünün rankı sonsuzdur, bu yüzden $\Phi$'nin görüntüsünde değildir.

$V^{*} \otimes W$ içindeki bir tensörün rankı artık dönüşümler için bir anlam taşır. $\sum_{k=1}^{r} \alpha_k \otimes w_k$ tensörü, görüntüsü $w_1, \dots, w_r$'nin germesinde kalan bir dönüşüm verir. @prop:tp-rank-matrix ve @eq:tp-hom-coordinates gereğince $\Phi^{-1}(T)$'nin tensör rankı, $T$'nin matrisinin rankı, bu da $T$'nin [[rank-of-map|rankıdır]]. Yani rankı $r$ olan bir dönüşüm, rankı 1 olan $r$ dönüşümün toplamıdır:
$$ T v = \alpha_1(v) w_1 + \dots + \alpha_r(v) w_r, $$
ve daha az terim yetmez. Gerçek matrisler için A1'deki $A = \sum_k \sigma_k u_k v_k^{\mathsf T}$ tekil değer ayrışımı (@thm:svd), ortonormal $u_k$ ve $v_k$ vektörleriyle böyle bir toplamdır.

## Daralma

$V^{*} \otimes V$ içindeki bir tensörün bir fonksiyonel için, bir de vektör için yuvası vardır ve fonksiyonel vektörü yiyebilir. $(\alpha, v) \mapsto \alpha(v)$ çift doğrusal dönüşümü, $V^{*} \otimes V$ üzerinde bir doğrusal dönüşüm verir.

::: definition def:tp-contraction (Daralma)
$V^{*} \otimes V$ üzerindeki **tensör daralması** (tensor contraction), $c(\alpha \otimes v) = \alpha(v)$ olan $c : V^{*} \otimes V \to F$ doğrusal dönüşümüdür. Daha genel olarak, $V^{*}$ ve $V$'yi içeren birkaç çarpanlı bir tensör çarpımında bu iki çarpanın daralması, $c$'yi onlara uygular ve diğer çarpanları değiştirmez.
:::

::: lean def:tp-contraction
:::

@thm:tp-hom ile tensör olarak okunan, $V$'nin bir $T$ operatörü üzerinde daralma, tanıdık bir sayı verir.

::: proposition prop:tp-trace-contraction (İz bir daralmadır)
$V$ sonlu boyutlu olsun ve $T \in \operatorname{End}(V)$ olsun. O zaman $\operatorname{tr} T = c(\Phi^{-1}(T))$.
:::

::: proof
$V$'nin bir $e_1, \dots, e_n$ tabanını seçin ve $T$'nin matrisi $[a_{ij}]$ olsun. $f_i = e_i$ alınarak @eq:tp-hom-coordinates eşitliğinden $\Phi^{-1}(T) = \sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i$ olur ve
$$ c\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i\Bigr) = \sum_{i, j} a_{ij}\, \varepsilon_j(e_i) = \sum_i a_{ii} = \operatorname{tr} T. $$
:::

::: lean prop:tp-trace-contraction
:::

$c$ daralması ve $\Phi$ dönüşümü tabansız tanımlıdır. Bu yüzden bu sonuç, taban seçmeden bir operatörün izini verir. A1'de bu bağımsızlık için $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ kuralı gerekmişti (@prop:similar-trace).

Dönüşümlerin bileşkesi de bir daralmadır. $\alpha \otimes w \in V^{*} \otimes W$ ve $\gamma \otimes u \in W^{*} \otimes U$ alın. O zaman
$$ \Phi(\gamma \otimes u) \circ \Phi(\alpha \otimes w) \colon v \mapsto \gamma(\alpha(v) w)\, u = \gamma(w)\, \alpha(v)\, u, $$
yani bileşke $\Phi(\gamma(w)\, \alpha \otimes u)$ olur. İkinci dönüşümün $\gamma$ fonksiyoneli, birinci dönüşümün $w$ vektörünü yemiştir. Doğrusallık gereğince bileşke, $V^{*} \otimes W \otimes W^{*} \otimes U$ içindeki orta çarpanların, yani $W$ ile $W^{*}$'nin daralmasıdır.

Koordinatlarda daralma, tekrarlanan bir indis üzerinden toplamdır: $\operatorname{tr} A = \sum_i a_{ii}$ ve $(AB)_{ik} = \sum_j a_{ij} b_{jk}$. @fig:tp-contraction içindeki resim aynı işlemleri, kuantum fiziği ve makine öğrenmesinin çizdiği gibi resimlerle gösterir. Tensör, her yuva için bir ip olan bir kutudur ve daralma iki ipi birleştirir.

::: figure fig:tp-contraction {fig=a2-tp-contraction width=1}
Kutular ve iplerle tensörler. (a) $V^{*} \otimes W$ içinde bir tensör olarak $T : V \to W$ dönüşümü: girişte $V$ ipi, çıkışta $W$ ipi. (b) $ST$ bileşkesi: $T$'nin $W$ ipi $S$'ye girer, bu da $T$'nin $W$ yuvasını $S$'nin $W^{*}$ yuvasıyla daraltır. (c) $T \in \operatorname{End}(V)$ dönüşümünün izi: çıkış ipi giriş ipine bağlanır, serbest ip kalmaz ve sonuç bir sayıdır.
:::

\(c) resmi, $S : W \to V$ ve $T : V \to W$ için $\operatorname{tr}(ST) = \operatorname{tr}(TS)$ eşitliğinin bir ispatını verir: ikisi de iki kutudan geçen kapalı halkadır ve yalnızca başlangıç noktaları farklıdır. @exr:tp-trace-cyclic alıştırması aynı ispatı sembollerle istiyor.

::: check chk:tp-hom
1. Standart tabanla $V = W = F^2$ için $\Phi(\varepsilon_1 \otimes e_2 + \varepsilon_2 \otimes e_2)$ hangi matristir?
2. $c\bigl((\varepsilon_1 + 2\varepsilon_2) \otimes (3e_1 - e_2)\bigr)$ değerini bulun.
3. $V = F^n$ için $V^{*} \otimes V$ içindeki $\Phi^{-1}(I_n)$ tensörünün rankı nedir?
:::

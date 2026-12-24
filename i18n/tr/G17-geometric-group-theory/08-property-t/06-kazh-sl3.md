---
title: SL(3, Z) grubu
source: content/G17-geometric-group-theory/08-property-t/06-kazh-sl3.md
source_hash: "c38913ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SL(3, \mathbb{Z})$, $\mathbb{Z}^2$'nin kopyalarını içerir ve $SL(2, \mathbb{Z})$'nin bir kopyası bunların her biri üzerinde etki eder. Bu iki grubun hiçbirinde (T) özelliği yoktur. Ama birlikte, hemen hemen değişmez her vektörü, $\mathbb{Z}^2$'nin sabit bıraktığı bir vektöre yakın olmaya zorlarlar. Böyle üç kopya da $SL(3, \mathbb{Z})$'nin tamamını denetler.

## Göreli (T) özelliği

::: definition def:kazh-relative (Göreli (T) özelliği)
$N$, $G$'nin bir normal alt grubu olsun. Sonlu bir $S \subseteq G$ ve bir $\varepsilon > 0$ şu özelliği taşıyorsa $(G, N)$ çifti **göreli (T) özelliği**ne (relative property (T)) sahiptir: $G$'nin $(S, \varepsilon)$-değişmez bir vektörü olan her üniter temsilinin, $N$'nin sabit bıraktığı bir $\neq 0$ vektörü vardır. Bu durumda $(S, \varepsilon)$'a *$(G, N)$'nin Kazhdan çifti* denir.
:::

$N = G$ için bu, (T) özelliğidir. @lem:kazh-near burada da geçerlidir; bu kez $P$, $N$'nin sabit bıraktığı vektörlerin $\mathcal{H}^N$ uzayına izdüşümdür ve ikinci eşitsizlikte $g \in N$ alınır. İspat aynıdır, çünkü $\pi(g)\mathcal{H}^N = \mathcal{H}^{gNg^{-1}} = \mathcal{H}^N$.

$SL(2, \mathbb{Z})$ grubu $\mathbb{Z}^2$'nin sütun vektörleri üzerinde etki eder. $\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ içinde çarpım $(m, g)(m', g') = (m + gm', gg')$ biçimindedir ve $gmg^{-1} = gm$ eşitliği $m \in \mathbb{Z}^2$ için geçerlidir. $e_1 = \binom10$, $e_2 = \binom01$ ve şunlar verilsin:
$$ u = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} , \qquad l = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix} . $$

::: theorem thm:kazh-relative (Düzlem kafesi ve SL(2, Z))
$S = \{ e_1, e_2, u, l \}$ olsun. O zaman $(S, \frac15)$, $(\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z}), \mathbb{Z}^2)$'nin bir Kazhdan çiftidir. Dolayısıyla bu çift göreli (T) özelliğine sahiptir.
:::

Bu çiftin bu özelliği Burger'in bir sonucudur. Biz, $\frac1{10}$ sayısını veren Shalom'u izliyoruz [@shalom1999, Teorem 2.1].

## Simit üzerinde bir ölçü

$\mathbb{Z}^2$'nin karakterleri, $e(x) = e^{2\pi ix}$ olmak üzere $m \mapsto e(m \cdot \theta)$ dönüşümleridir; burada $\theta$, $\mathbb{T}^2 = \mathbb{R}^2/\mathbb{Z}^2$ simidindedir.

::: lemma lem:kazh-measure (Bir vektörün ölçüsü)
$\pi$, $\mathbb{Z}^2$'nin $\mathcal{H}$ üzerinde bir üniter temsili, $P$ de onun sabit vektörlerine izdüşüm olsun. Her $v \in \mathcal{H}$ için, $\mathbb{T}^2$ üzerinde şunu sağlayan yalnız bir sonlu Borel ölçüsü $\mu_v$ vardır:
$$ \langle \pi(m)v, v \rangle = \int_{\mathbb{T}^2} e(m \cdot \theta) \, d\mu_v(\theta) \qquad \text{şu bütün değerler için: } m \in \mathbb{Z}^2 . $$ {#eq:kazh-measure}

1. $\mu_v(\mathbb{T}^2) = \|v\|^2$ ve $\mu_v(\{ 0 \}) = \|Pv\|^2$.
2. $\|v\| = \|w\| = 1$ ise $|\mu_v(E) - \mu_w(E)| \leq \|v - w\|$ eşitsizliği her $E$ Borel kümesi için geçerlidir.
:::

::: proof
*Ölçü.* $\mathcal{A}$, $\pi(m)$ operatörlerinin doğrusal bileşimlerinin norma göre kapanışı olsun. Bu, birimli ve değişmeli bir C*-cebiridir. $\mathcal{A}$'nın bir $\chi$ karakterini $\chi(\pi(e_1))$ ve $\chi(\pi(e_2))$ sayıları belirler. Bu sayıların mutlak değeri $1$'dir, çünkü $\chi$ eşlenikleri korur (@thm:gelf-naimark). Böylece $\Delta(\mathcal{A})$ kompakt uzayından (@thm:gelf-compact-space) $\mathbb{T}^2$'ye birebir sürekli bir dönüşüm elde ederiz ve bu dönüşüm kapalı bir $X \subseteq \mathbb{T}^2$ kümesine bir homeomorfizmadır (@thm:tcpt-homeomorphism). @thm:gelf-naimark gereğince $\mathbb{T}^2$ üzerindeki her sürekli $f$, $X$'e kısıtlandığında, bir $\pi(f) \in \mathcal{A}$ operatörüne karşılık gelir. $f \mapsto \pi(f)$ dönüşümü toplamları, çarpımları ve eşlenik almayı korur, $\|\pi(f)\| \leq \sup|f|$ olur ve $\theta \mapsto e(m \cdot \theta)$ fonksiyonu $\pi(m)$'ye gider.

$f \geq 0$ ise gerçek değerli bir $h$ ile $f = h^2$ olur ve $\langle \pi(f)v, v \rangle = \|\pi(h)v\|^2 \geq 0$ elde ederiz. Dolayısıyla @thm:rmk-riesz gereğince şunu sağlayan bir $\mu_v$ ölçüsü vardır:
$$ \langle \pi(f)v, v \rangle = \int f \, d\mu_v \qquad \text{şu bütün sürekli fonksiyonlar için: } f \colon \mathbb{T}^2 \to \mathbb{C} . $$ {#eq:kazh-functional}
@eq:kazh-measure eşitliğini sağlayan yalnız bu ölçüdür, çünkü $e(m \cdot \theta)$ fonksiyonlarının bileşimleri $C(\mathbb{T}^2)$ içinde yoğundur (@thm:sw-complex). Ayrıca sürekli fonksiyonların integralleri $\mathbb{T}^2$ üzerindeki sonlu bir Borel ölçüsünü belirler (@thm:rmk-regular).

*Madde 1.* İlk formül $m = 0$ durumudur. $f_n(\theta)$, $e(m \cdot \theta)$'nın $\{ 0, \dots, n-1 \}^2$ kutusunun $n^2$ tane $m$ noktası üzerindeki ortalaması olsun. Geometrik toplam formülü gereğince $f_n(\theta) \to 0$ yakınsaması $\theta \neq 0$ için geçerlidir ve $f_n(0) = 1$'dir. Ayrıca $|f_n| \leq 1$'dir. $v_n = \pi(f_n)v$ olsun; bu, $\pi(m)v$ vektörlerinin kutu üzerindeki ortalamasıdır. @eq:kazh-functional ve @thm:mct-dominated gereğince şunlar geçerlidir:
$$ \|v_n - v_k\|^2 = \int |f_n - f_k|^2 \, d\mu_v \to 0 , \qquad \|v_n\|^2 = \int |f_n|^2 \, d\mu_v \to \mu_v(\{ 0 \}) . $$
Dolayısıyla $v_n$'nin bir $z$ limiti vardır. Kutuyu $e_j$ kadar kaydırmak noktalarından $n$ tanesini değiştirir, bu yüzden $\|\pi(e_j)v_n - v_n\| \leq \frac2n\|v\|$ olur ve $z$ sabittir. $P$ izdüşümü bütün $\pi(m)$'ler ile değişmelidir, bu yüzden $Pv_n = Pv$ ve $z = Pz = Pv$ olur.

*Madde 2.* $f$, $0 \leq f \leq 1$ koşulunu sağlayan sürekli bir fonksiyon ve $B = \pi(f - \frac12)$ olsun. O zaman $B$ öz-eşleniktir ve $\|B\| \leq \frac12$'dir. $\|v\| = \|w\|$ olduğundan $\frac12$ sabiti sadeleşir ve şunu elde ederiz:
$$ \int f \, d\mu_v - \int f \, d\mu_w = \langle Bv, v \rangle - \langle Bw, w \rangle = \operatorname{Re}\langle B(v - w), v + w \rangle . $$
Mutlak değer en çok $\frac12\|v - w\| \cdot \|v + w\| \leq \|v - w\|$ kadardır. $E$'nin gösterge fonksiyonu, böyle $f$ fonksiyonlarının $L^1(\mu_v + \mu_w)$ içinde bir limitidir (@thm:rmk-cc-dense, ayrıca $0$ ve $1$'de kesilerek).
:::

$\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$'nin bir $\pi$ temsilinde $g \in SL(2, \mathbb{Z})$ için şu geçerlidir:
$$ \langle \pi(m)\pi(g)v, \pi(g)v \rangle = \langle \pi(g^{-1}m)v, v \rangle = \int e\big( m \cdot (g^{-1})^{\mathsf T}\theta \big) \, d\mu_v(\theta) , $$
ve $(g^{-1})^{\mathsf T}\theta \in E$ demek $\theta \in g^{\mathsf T}E$ demektir. Dolayısıyla grup, ölçüyü devrik matrislerle hareket ettirir:
$$ \mu_{\pi(g)v}(E) = \mu_v(g^{\mathsf T}E) . $$ {#eq:kazh-transpose}
$u^{\mathsf T} = l$ ve $l^{\mathsf T} = u$ olduğuna dikkat edin. $v$ hemen hemen değişmezse $\mu_v$ de $u$ ve $l$ altında hemen hemen değişmezdir. Ama $0$ yakınında bu iki matris düzlemin noktalarını birbirinden uzaklaştırır.

::: proof
(@thm:kazh-relative için) Bir temsilin, $S$'nin her elemanının $\varepsilon = \frac15$'ten az hareket ettirdiği bir $v$ birim vektörü olduğunu ve $\mathbb{Z}^2$'nin hiçbir $\neq 0$ vektörü sabit bırakmadığını varsayalım. $\mu = \mu_v$ olsun. O zaman $\mu(\mathbb{T}^2) = 1$ ve $\mu(\{ 0 \}) = 0$ olur.

*Ölçünün büyük kısmı $0$ yakınındadır.* $\mathbb{T}^2$'nin noktalarını $x, y \in (-\frac12, \frac12]$ olmak üzere $\theta = (x, y)$ ile temsil ederiz. @eq:kazh-functional gereğince şu geçerlidir:
$$ \int |e(x) - 1|^2 \, d\mu = \|\pi(e_1)v - v\|^2 < \varepsilon^2 . $$
Burada $|e(x) - 1|^2 = 4\sin^2\pi x \geq 2$ eşitsizliği $|x| \geq \frac14$ ise geçerlidir. Dolayısıyla $\mu(|x| \geq \frac14) \leq \frac12\varepsilon^2$ olur ve aynısı $y$ için de geçerlidir. $Q$, $|x|, |y| < \frac14$ karesi olsun. Tümleyeninin ölçüsü en çok $\varepsilon^2$'dir.

*Dört dilim.* $0$ çıkarılmış düzlemi iki çift dilime ayırırız (@fig:kazh-torus):
$$ \begin{aligned} W_+ &= \{ x > 0,\ y \geq 0 \} \cup \{ x < 0,\ y \leq 0 \} , \\ W_- &= \{ x \leq 0,\ y > 0 \} \cup \{ x \geq 0,\ y < 0 \} . \end{aligned} $$
$E_\pm = W_\pm \cap Q$ olsun. $Q$ üzerinde $u$ ve $l$ matrislerinin ve terslerinin değerlerinin koordinatları mutlak değerce $\frac12$'den küçüktür. Dolayısıyla burada düzlemde hesap yapabiliriz. $x > 0$, $y \geq 0$ olan $(x, y) \in E_+$ için $u(x, y) = (x + y, y)$ görüntüsünün birinci koordinatı ikincisinden büyüktür, $l(x, y) = (x, x + y)$ görüntüsünün ikinci koordinatı ise en az birincisi kadar büyüktür. İkisi de $W_+$ içindedir ve $E_+$'nın öbür yarısı $-1$ altındaki görüntüdür. Dolayısıyla $uE_+$ ve $lE_+$, $W_+$'nın ayrık alt kümeleridir. $r_\pm$, $W_\pm$'nin $Q$ dışında kalan parçasının ölçüsü olsun. O zaman şu geçerlidir:
$$ \mu(uE_+) + \mu(lE_+) \leq \mu(E_+) + r_+ . $$
@eq:kazh-transpose gereğince $\mu(uE_+) = \mu_{\pi(l)v}(E_+)$ olur ve bu, @lem:kazh-measure gereğince en az $\mu(E_+) - \varepsilon$ kadardır. Aynısı $lE_+$ için de geçerlidir. Birlikte şunu verirler:
$$ 2\mu(E_+) - 2\varepsilon \leq \mu(E_+) + r_+ , \qquad \text{dolayısıyla} \qquad \mu(E_+) \leq 2\varepsilon + r_+ . $$
$E_-$ üzerinde $u^{-1}(x, y) = (x - y, y)$ ve $l^{-1}(x, y) = (x, y - x)$ dönüşümlerini kullanırız. $x \leq 0$, $y > 0$ için birinci görüntüde $|x - y| \geq |y|$, ikincisinde $|y - x| > |x|$ olur. Dolayısıyla görüntüler $W_-$'nin ayrık alt kümeleridir ve $\mu(E_-) \leq 2\varepsilon + r_-$ olur.

*Çelişki.* $0$ çıkarılmış simit; $E_+$, $E_-$ ve $Q$'nun tümleyeninin birleşimidir ve $r_+ + r_- \leq \varepsilon^2$'dir. Dolayısıyla şu geçerlidir:
$$ 1 = \mu(\mathbb{T}^2 \setminus \{ 0 \}) \leq (2\varepsilon + r_+) + (2\varepsilon + r_-) + \varepsilon^2 \leq 4\varepsilon + 2\varepsilon^2 . $$
Ama $\varepsilon = \frac15$ için sağ taraf $0.88$'dir.
:::

::: figure fig:kazh-torus {fig=g17-kazh-torus width=1.0}
Solda: $Q$ karesindeki iki çift dilim. Ortada: $E_+$'nın $u$ ve $l$ altındaki görüntüleri ayrıktır ve $W_+$ içinde kalır. Sağda: $E_-$'nin $u^{-1}$ ve $l^{-1}$ altındaki görüntüleri ayrıktır ve $W_-$ içinde kalır. Kesikli çizgili karenin kenarı $1$'dir.
:::

@exr:kazh-explicit alıştırması $\frac15$ sayısını $\sin 15^\circ = 0.2588$ değerine iyileştirir.

## Üç kopya

$i \neq j$ olmak üzere $e_{ij}$ *elemanter matrisi*nin köşegendeki ve $(i, j)$ yerindeki elemanları $1$, öbür yerlerdeki elemanları $0$'dır. $e_{ij}^k$ kuvvetinin bu yerdeki elemanı $k$'dir.

Her $j$ sütunu için, $i \neq j$ olan iki $e_{ij}$ matrisi bir $N_j \cong \mathbb{Z}^2$ grubu üretir. $SL(3, \mathbb{Z})$'nin yalnızca öbür iki koordinatı değiştiren matrisleri bir $H_j \cong SL(2, \mathbb{Z})$ grubu oluşturur. $j = 3$ için çarpımlar şöyledir:
$$ \begin{pmatrix} g & m \\ 0 & 1 \end{pmatrix} \begin{pmatrix} g' & m' \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} gg' & m + gm' \\ 0 & 1 \end{pmatrix} . $$
Dolayısıyla $N_3H_3 \cong \mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$ olur ve $e_{13}, e_{23}, e_{12}, e_{21}$ sırasıyla $e_1, e_2, u, l$ elemanlarına karşılık gelir. Koordinatların başka bir sıralamasıyla $1$ ve $2$ sütunları için de aynısını elde ederiz (@fig:kazh-matrices). Her elemanter matris bir $N_j$ grubunun içindedir ve üç kopyanın üreteçleri altı elemanter matristir.

::: figure fig:kazh-matrices {fig=g17-kazh-matrices width=0.95}
$\mathbb{Z}^2 \rtimes SL(2, \mathbb{Z})$'nin $SL(3, \mathbb{Z})$ içindeki üç kopyası. $j$ sütunundaki koyu boyalı yerler $N_j$'ye, açık boyalı yerler $H_j$'ye aittir.
:::

::: definition def:kazh-bounded-generation (Sınırlı üretilme)
Bir $G$ grubunun, birbirinden farklı olmaları gerekmeyen ve $G = C_1C_2 \cdots C_k$ eşitliğini sağlayan $C_1, \dots, C_k$ devirli alt grupları varsa $G$ **sınırlı üretilme** (bounded generation) özelliğine sahiptir.
:::

Örneğin $\mathbb{Z}^n$ bu özelliğe sahiptir. $F_2$ serbest grubu ve $SL(2, \mathbb{Z})$ bu özelliğe sahip değildir [@bekka2008, Kısım 4.1]. Daha büyük matrisler için Carter ve Keller'in bir teoremi vardır; onu ispatsız ifade ediyoruz.

::: theorem thm:kazh-carter-keller (Carter ve Keller, ispatsız)
$SL(3, \mathbb{Z})$ içindeki her matris, elemanter matrislerin en çok $48$ tane $e_{ij}^k$ kuvvetinin çarpımıdır.
:::

Bu sayıyı veren bir ispat [@bekka2008, Teorem 4.1.3] kaynağındadır. Öklid algoritması bunu vermez, çünkü adımlarının sayısının bir sınırı yoktur.

::: theorem thm:kazh-sl3 (SL(3, Z) grubunun (T) özelliği vardır)
$S$, altı elemanter matrisin kümesi olsun. O zaman $(S, \frac{1}{480})$, $SL(3, \mathbb{Z})$'nin bir Kazhdan çiftidir.
:::

::: proof
$\pi$, her $e_{ij}$'nin $\frac{1}{480}$'den az hareket ettirdiği bir $v$ birim vektörü olan bir üniter temsil olsun. $\delta < \frac{1}{96}$ sayısını, bunların hepsi $v$'yi en çok $\delta \cdot \frac15$ kadar hareket ettirecek şekilde seçelim. $\pi$'yi $N_jH_j$'ye kısıtlarız. @thm:kazh-relative ve $(N_jH_j, N_j)$ çifti için @lem:kazh-near gereğince, $N_j$'nin her elemanı $v$'yi en çok $2\delta$ kadar hareket ettirir. Dolayısıyla bütün $i \neq j$ ve *bütün* $k \in \mathbb{Z}$ için şu geçerlidir:
$$ \| \pi(e_{ij}^k)v - v \| \leq 2\delta < \frac{1}{48} . $$
$\|\pi(gh)v - v\| \leq \|\pi(g)v - v\| + \|\pi(h)v - v\|$ olduğundan her $g \in SL(3, \mathbb{Z})$, $v$'yi en çok $96\delta < 1$ kadar hareket ettirir (@thm:kazh-carter-keller). Dolayısıyla @cor:kazh-bounded gereğince $\pi$'nin sabit bir $\neq 0$ vektörü vardır.
:::

Bu, Shalom'un yöntemidir. $\frac{1}{480} = 0.0021$ sayısı gerçek değerden uzaktır: bir bilgisayar ispatı aynı altı matris için $0.3001$ verir [@kalubanowak2018].

::: check chk:kazh-sl3
1. $\mathbb{Z}^2$'nin sabit bıraktığı bir $v$ vektörüne hangi $\mu_v$ ölçüsü karşılık gelir? Peki $\pi(m)v = e(m \cdot \theta_0)v$ eşitliğini sağlayan bir özvektöre hangisi?
2. $l$'yi dışarıda bırakırsak @thm:kazh-relative için verilen ispat nerede başarısız olur?
3. $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrisini $u$ ve $l$'nin bir çarpımı olarak yazın. Bu matris $E_+$'yı hangi çift dilimin içine gönderir?
:::

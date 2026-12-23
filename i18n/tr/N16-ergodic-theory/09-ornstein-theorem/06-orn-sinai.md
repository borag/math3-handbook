---
title: "Sinai teoremi"
source: content/N16-ergodic-theory/09-ornstein-theorem/06-orn-sinai.md
source_hash: "e6e84ac2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çarpanın entropisi en çok sistemin entropisidir. Sinai teoremi, Bernoulli kaydırmaları için bunun bir karşıtıdır.

::: theorem thm:orn-sinai (Sinai)
$(X, \mathcal{B}, \mu, T)$, standart bir uzay üzerinde olsun ya da olmasın, tersinir ergodik bir sistem olsun. $p$, sonlu bir $B$ kümesi üzerinde bir dağılım olsun.

1. $X$'in sonlu bir $\xi$ bölüntüsü için $h_\mu(T, \xi) \ge H(p)$ ise $p$'nin kaydırması $X$'in bir çarpanıdır.
2. $h_\mu(T) > H(p)$ ise böyle bir bölüntü vardır.
:::

1\. madde için ispatımız, bu cildin ispatsız ifade ettiği @lem:orn-approximation üzerine kuruludur. 2. madde, $h_\mu(T)$'nin sonlu bölüntüler üzerinden bir supremum olarak tanımıdır (@def:kse-entropy). $h_\mu(T) = H(p)$ ise supremuma ulaşılması gerekir. Krieger teoremi gereğince, atomsuz standart bir uzay üzerindeki sonlu entropili ergodik tersinir bir sistemin sonlu, iki yönlü bir üreteci vardır [@krieger1970]. O zaman bölüntüyü @thm:kse-kolmogorov-sinai verir. Bu ciltte Krieger teoreminin yalnızca bir parçası, @exr:kse-krieger alıştırmasında vardır.

## Bir kaynaktan aldığımız lemma

Aşağıdaki ifadeyi ispatlamıyoruz.

::: lemma lem:orn-approximation (Sonlu kodlarla yaklaşım; ifade edildi)
$A$ ve $B$ sonlu olsun. $q$, $B$ üzerinde $H(q) > 0$ olan bir dağılım, $\nu$ ise $A^{\mathbb{Z}}$ üzerindeki kaydırmanın $h_\nu(\sigma) = H(q)$ olan ergodik bir ölçüsü olsun. $\lambda \in J_e(\nu, q^{\mathbb{Z}})$ olsun, $U$, $\lambda$'nın $J(\nu, q^{\mathbb{Z}})$ içinde bir komşuluğu olsun ve $\varepsilon > 0$ olsun. O zaman öyle bir $\lambda' \in U \cap J_e(\nu, q^{\mathbb{Z}})$, bir $n$ sayısı ve bir $f : A^{2n+1} \to B$ fonksiyonu vardır ki
$$ \lambda' \{ (x, y) : y_0 \ne f(x_{-n}, \dots, x_n) \} < \varepsilon . $$ {#eq:orn-approximation}
:::

Lemma, her ergodik birleştirmenin yakınında, hemen hemen bir grafik üzerinde olan bir ergodik birleştirmenin bulunduğunu söyler. Burton, Keane ve Serafin bunu, Teorem 2'lerinin ispatının içinde ispatlar [@burtonkeaneserafin2000, Kısım 3 ve 4]. $y_0$'a göre bölüntünün, $x$'in sonlu sayıda koordinatına göre bir bölüntüden çok az farklı olduğunu söylerler ve böyle bir bölüntü $f$ fonksiyonunu verir. Teorem 1'leri, $h_\nu(\sigma)$'nın sembol sayısının logaritmasından küçük olmasını ister. Hilesiz parada olduğu gibi $q$ düzgün ise $B$'ye $q$'nun kullanmadığı bir sembol ekleriz. Entropiler üzerindeki varsayım gereklidir. $H(q)$, $h_\nu(\sigma)$'dan büyükse hiçbir birleştirme $x$ üzerinde bir grafiğin üstünde değildir. Kaynak, bu ciltte tam olarak bulunmayan üç araç kullanır: sonlu üreteçler, Bernoulli ölçülerinin sonlu belirlenmişliği ve ortak bir çarpan üzerinde bağımsız olan birleştirmeler.

## Yaklaşımdan bir koda

::: proof
@thm:orn-sinai teoreminin 1. maddesini @lem:orn-approximation lemmasından ispatlıyoruz.

*1. adım: bir kaydırma.* $A$, $\xi$'nin hücrelerinin kümesi olsun. $x \mapsto (\text{şunun hücresi: } T^i x)_{i \in \mathbb{Z}}$ dönüşümü, $X$'ten, ergodik bir $\nu$ ölçüsüyle $A^{\mathbb{Z}}$'ye bir çarpan dönüşümüdür. Entropisi $h = h_\mu(T, \xi) \ge H(p)$'dir. Bir çarpanın çarpanı da çarpandır, dolayısıyla $p$'nin kaydırmasını $(A^{\mathbb{Z}}, \nu, \sigma)$'nın bir çarpanı olarak bulmak yeter. $H(p) = 0$ ise $p$ bir tek sembolün üzerindedir ve yapılacak bir şey yoktur. Öyleyse $H(p) > 0$ olsun.

*2. adım: eşit entropiler.* Sonlu bir $R$ kümesi üzerinde $H(r) = h - H(p)$ olan bir $r$ dağılımı vardır. Gerçekten de $m$ elemanlı bir küme üzerinde, $0 \le s \le 1$ olmak üzere $(1 - s)\delta + s \cdot \text{düzgün}$ dağılımlarının entropileri $0$'dan $\log m$'ye sürekli olarak gider. $h = H(p)$ ise $R$ kümesinin bir tek elemanı vardır. $q = p \times r$ olsun. Entropisi $h$'dir. Her sembolün ikinci parçasını unutursak $q$'nun kaydırmasından $p$'nin kaydırmasına bir çarpan dönüşümü elde ederiz. Demek ki $q$'nun kaydırmasını $\nu$'nün bir çarpanı olarak bulmak yeter. Bundan sonra $B$, $q$'nun alfabesidir.

*3. adım: doğru uzay.* $J = J(\nu, q^{\mathbb{Z}})$ ve $J_e = J_e(\nu, q^{\mathbb{Z}})$ olsun. @prop:orn-ergodic-joinings önermesinin 3. maddesi gereğince $J_e$, $\nu \times q^{\mathbb{Z}}$'yi içerir. 2. madde gereğince $J$'nin $J_e = \bigcap_j U_j$ olan $U_1, U_2, \dots$ açık kümeleri vardır. $K$, $J_e$'nin $J$ içindeki kapanışı olsun. $K$, boş olmayan kompakt bir metrik uzaydır, dolayısıyla tamdır.

*4. adım: açık ve yoğun kümeler.* $m \ge 1$ için $V_m$, $\lambda \{ y_0 \ne f(x_{-n}, \dots, x_n) \} < \frac1m$ olacak biçimde $n$ ve $f$ bulunan $\lambda \in J$'lerin kümesi olsun. Sabit tutulan $n$ ve $f$ için küme parantezleri içindeki küme hem açık hem kapalıdır, dolayısıyla ölçüsü $\lambda$'ya göre süreklidir. Demek ki $V_m$, açık kümelerin bir birleşimidir. @lem:orn-approximation gereğince $V_m \cap J_e$, $J_e$ içinde yoğundur, dolayısıyla $V_m \cap K$ da $K$ içinde yoğundur. $U_j \cap K$ kümeleri de $J_e$'yi içerdikleri için $K$ içinde yoğundur.

*5. adım: ortak bir nokta.* @cor:baire-category gereğince bütün $U_j$'lerde ve bütün $V_m$'lerde bulunan bir $\lambda \in K$ vardır. Demek ki $\lambda$ bir ergodik birleştirmedir ve her $k$ için $\lambda \{ y_0 \ne f_k(x_{-n_k}, \dots, x_{n_k}) \} < 2^{-k}$ olan $n_k$ ve $f_k$ vardır.

*6. adım: bir grafik.* Bu sayıların toplamı sonludur. Borel ve Cantelli lemmasına göre, $\lambda$'ya göre hemen hemen her $(x, y)$ için, $f_k(x_{-n_k}, \dots, x_{n_k})$ sembolü bütün büyük $k$'ler için $y_0$'a eşittir. $f(x)$, varsa bu sembollerin limiti, yoksa önceden seçilen belirli bir sembol olsun. Bu, $A^{\mathbb{Z}}$ üzerinde, hemen hemen kesin olarak $y_0 = f(x)$ olan ölçülebilir bir fonksiyondur. $\lambda$ değişmez olduğundan her $i$ için hemen hemen kesin olarak $y_i = f(\sigma^i x)$'tir, dolayısıyla bu bütün $i$'ler için birlikte de geçerlidir. $\varphi(x)_i = f(\sigma^i x)$ olsun. O zaman $\varphi \sigma = \sigma \varphi$'dir ve hemen hemen kesin olarak $y = \varphi(x)$'tir. Demek ki $\varphi_*\nu = q^{\mathbb{Z}}$'dir ve $\varphi$ bir çarpan dönüşümüdür.
:::

$\varphi$ kodu, Meshalkin'in kodu gibi, kayan blok kodlarının bir limitidir. Ama ispat onun için bir kural vermez.

::: example ex:orn-cat (Kedi dönüşümünün içinde bir para)
Simit üzerindeki $T(x, y) = (2x + y, x + y)$ dönüşümü tersinir ve ergodiktir ve @ex:kse-cat gereğince entropisi $\log \frac{3 + \sqrt5}{2}$'dir. Bu $1.388$ bittir. Demek ki $(\frac12, \frac12)$'nin kaydırması bir çarpandır: simidin, ölçüsü $\frac12$ olan öyle bir $E$ kümesi vardır ki $T^{-n}E$, $n \in \mathbb{Z}$, olayları bağımsızdır.
:::

::: check chk:orn-sinai
1. @thm:orn-sinai gereğince hangi $(r, 1 - r)$ dağılımlarının kaydırması $(\frac12, \frac12)$'nin kaydırmasının bir çarpanıdır?
2. 4. adım, alfabelerin sonlu olmasını nerede kullanır?
3. Çemberin bir dönmesinin entropisi $0$'dır. Hangi Bernoulli kaydırmaları onun çarpanlarıdır?
:::

---
title: Klikler
source: content/D14-computational-complexity/12-hardness-of-approximation/04-inap-clique.md
source_hash: "314f8744"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:inap-apx-hard gereğince, $\mathrm{P} \neq \mathrm{NP}$ ise en büyük bağımsız küme küçük bir sabit çarpan farkıyla bile bulunamaz. Aynısı en büyük [[clique|klik]] için de geçerlidir; bu, tümleyen çizgenin bir bağımsız kümesidir (@prop:npc-independent-clique). Klikler için aralık çok daha geniş yapılabilir. Bir tümce için değil, aynı anda birçok tümce için sorarız ve bir [[expander-graph|genişletici]] üzerindeki bir yürüyüşle rastgele bitlerden tasarruf ederiz.

## Bir kümeden hiç çıkmayan yürüyüşler

$S$, bütün köşelerin $\mu$ oranını içeren bir küme olsun. $t + 1$ bağımsız köşenin hepsinin $S$ içinde olma olasılığı $\mu^{t+1}$'dir. Sonraki lemma, rastgele bir yürüyüşün neredeyse o kadar iyi olduğunu söyler. $d$-düzenli bir çizge üzerindeki bir yürüyüş her adım için yalnızca $\log_2 d$ rastgele bite mal olur, yeni bir köşe ise $\log_2 n$ bite. $\lambda(G)$ sayısı @sec:bppr-walks kısmındaki sayıdır.

::: lemma lem:inap-expander-walk (Bir kümede bir yürüyüş) {lean="none: the spectral bound for a walk is not in Mathlib"}
$G$, ilmeklere ve paralel ayrıtlara izin verilen $n$ köşeli $d$-düzenli bir çizge ve $\lambda(G) \leq \lambda \leq d$ olsun. $S$, $\mu n$ köşeli bir küme olsun. Düzgün dağılımlı rastgele bir $X_0$ köşesinden başlayın ve rastgele yürüyüşün $t \geq 0$ adımını atarak $X_1, \dots, X_t$'ye gidin. O zaman
$$
\Pr[X_0, X_1, \dots, X_t \in S] \leq \mu \Bigl( \mu + \frac{\lambda}{d} (1 - \mu) \Bigr)^t .
$$
:::

Fikir: $S$ içinde kalması gereken bir yürüyüş, $G$'nin, $S$ dışındaki bütün satır ve sütunları $0$ yapılmış matrisinin bir kuvvetidir. Bu küçülmüş matrisin özdeğerleri lemmadaki çarpanla sınırlıdır.

::: proof
$A$, $G$'nin komşuluk matrisi olmak üzere $W = \frac1d A$ olsun ve $P$, $S$'nin köşelerinde $1$, başka yerlerde $0$ olan köşegen matris olsun. $\mathbf{1}$, bütün elemanları $1$ olan vektör olsun. $u, v \in S$ ise, $u$'dan $v$'ye $t$ adımda giden ve $S$ içinde kalan bir yürüyüşün olasılığı $\bigl( (PWP)^t \bigr)_{uv}$'dir. Demek ki $z = P\mathbf{1}$ ve $M = PWP$ ile lemmadaki olasılık şudur:
$$
\frac1n \langle M^t z, z \rangle \leq \frac1n c^t \|z\|^2 = c^t \mu ,
$$
burada $c$, simetrik $M$ matrisinin özdeğerlerinin en büyük mutlak değeridir. @thm:rayleigh gereğince $\|f\| = 1$ olan bir $f$ için $c = |\langle Mf, f \rangle|$ olur. $f$'nin yerine $Pf$ koyarsak $\langle Mf, f \rangle = \langle W P f, P f \rangle$ sayısı değişmez ve $\|Pf\| \leq 1$'dir. Demek ki uzunluğu $1$ olan ve $S$ dışında $0$ olan $f$ vektörleri için $|\langle Wf, f \rangle|$'yi sınırlamak yeterlidir.

$h$, $\mathbf{1}$'e ortogonal olmak üzere $f = \frac{b}{\sqrt n} \mathbf{1} + h$ yazın. O zaman $b = \frac{1}{\sqrt n} \sum_{v \in S} f_v$ ve $\|h\|^2 = 1 - b^2$ olur. @thm:orth-cauchy-schwarz gereğince
$$
b^2 \leq \frac1n |S| \sum_{v \in S} f_v^2 = \mu .
$$
$W\mathbf{1} = \mathbf{1}$ ve $|\langle Wh, h \rangle| \leq \frac{\lambda}{d} \|h\|^2$ olur. Dolayısıyla
$$
|\langle Wf, f \rangle| \leq b^2 + \frac{\lambda}{d}(1 - b^2) = \frac{\lambda}{d} + \Bigl(1 - \frac{\lambda}{d}\Bigr) b^2 \leq \frac{\lambda}{d} + \Bigl(1 - \frac{\lambda}{d}\Bigr) \mu .
$$
Sağ taraf $\mu + \frac{\lambda}{d}(1 - \mu)$'dür.
:::

::: example ex:inap-walk (Dokuz köşe üzerinde üç adım)
@def:bppr-gabber-galil içindeki $G_3$ çizgesini alın. $3$ modülüne göre dokuz $(x, y)$ ikilisi üzerinde $8$-düzenlidir ve $\lambda(G_3) = 4.606$'dır (@sec:bppr-gabber-galil). $S$, $x \neq 0$ ve $y \neq 0$ olan dört ikilinin kümesi olsun. Üç adımlı $9 \cdot 8^3 = 4608$ yürüyüş vardır ve bir sayım, bunlardan $524$'ünün $S$ içinde kaldığını verir. Bu, $0.1137$ oranıdır. Lemma $0.1984$ sınırını verir. Dört bağımsız köşe için olasılık $(4/9)^4 = 0.0390$'dır (@fig:inap-walk).
:::

::: figure fig:inap-walk {fig=d14-inap-walk width=0.95}
Solda: $G_3$'ün dokuz köşesi ve $S$ içinde kalan üç adımlı bir yürüyüş. Sağda: $t$ adımlı yürüyüşlerin $S$ içinde kalanlarının oranı, @lem:inap-expander-walk sınırı ve bağımsız köşeler için olasılık.
:::

## Yürüyüşlerden bir çizge

Önce yürüyüşsüz bir çizgeye bakın. Köşeleri, bir tümce ve *bu tümcenin* değişkenlerinin onu sağlayan bir atamasından oluşan ikililerdir. Tümceleri farklıysa ve atamaları bütün ortak değişkenlerde uyuşuyorsa iki köşeyi birleştirin. Bir kliğin her tümce için en çok bir köşesi vardır ve atamaları birbirine uyarak bir atama oluşturur. Demek ki en büyük kliğin köşe sayısı, bir atamanın sağlayabildiği en çok tümce sayısıdır.

::: example ex:inap-clique (Üç tümce)
$x \vee y$, $\bar y \vee z$ ve $\bar x \vee z$ tümcelerinin her birini sağlayan üç atama vardır, dolayısıyla çizgenin dokuz köşesi vardır. $13$ ayrıtı ve üç üçgeni vardır. Üçgenler, formülü sağlayan $xyz = 011$, $101$ ve $111$ atamalarıdır. Bunlardan biri @fig:inap-clique içinde çizilmiştir.
:::

::: figure fig:inap-clique {fig=d14-inap-clique width=0.8}
@ex:inap-clique içindeki çizge. Üçlü her grup bir tümceye aittir. Kalın üçgen $x = 1$, $y = 0$, $z = 1$ atamasıdır.
:::

Bu çizgenin yalnızca $1$'e karşı $1 - \varepsilon_0$ aralığı vardır. Şimdi bir tümcenin yerine $t + 1$ tümceden geçen bir yürüyüş koyun.

::: theorem thm:inap-clique (Köşe sayısının bir kuvveti) {lean="none: rests on the PCP theorem, which is not in Mathlib"}
Öyle bir $\delta > 0$ sabiti vardır ki her $A \in \mathrm{NP}$ için, $x$'i $N \geq 1$ köşeli bir $G$ çizgesine ve bir $a$ sayısına gönderen, polinom zamanda hesaplanan ve şu özellikleri olan bir fonksiyon vardır. $x \in A$ ise $G$'nin $a$ köşeli bir kliği vardır. $x \notin A$ ise $G$'nin her kliğinin $a/N^\delta$'dan az köşesi vardır.

Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir yaklaşım algoritması $N$ köşeli çizgelerde $N^{-\delta}$ oranıyla klik bulmaz.
:::

::: proof
*Plan.* Köşeler, köşeleri $m$ tümce olan bir genişletici üzerinde $t \approx \log_2 m$ adımlı yürüyüşler ve bunlarla birlikte, yürüyüşteki bütün tümceleri sağlayan bir atamadır. Çok köşeli bir klik, birçok yürüyüşün sağlanan tümceler kümesinde kaldığı bir atama verir. Lemma bu yürüyüşlerin sayısını sınırlar.

*Çizge.* $\varphi_x$, @cor:pcpg-max-three-sat içindeki $m$ tümceli formül olsun ve $H_m$, tümceler üzerinde @cor:bppr-expander-every-size içindeki $32$-düzenli genişletici olsun. Her tümcedeki $32$ ayrıt ucunu numaralayın. $t = \lceil \log_2 m \rceil$ olsun. Bir yürüyüş, ilk tümcesiyle ve $1$'den $32$'ye kadar $t$ sayıyla verilir, dolayısıyla $a = m \cdot 32^t$ yürüyüş vardır. $G$'nin köşeleri $(w, \tau)$ ikilileridir. Burada $w$ bir yürüyüş, $\tau$ ise $w$ üzerindeki tümcelerin değişkenlerinin, bütün bu tümceleri sağlayan bir atamasıdır. $w \neq w'$ ise ve $\tau$, $\tau'$ bütün ortak değişkenlerde uyuşuyorsa $(w, \tau)$ ve $(w', \tau')$ köşeleri birleştirilir.

*Büyüklük.* Her tümcenin üç değişkeninin onu sağlayan yedi ataması vardır ve $\tau$, $w$'nin $t + 1$ tümcesindeki parçalarıyla belirlenir. $m \leq 2^t$ olduğundan
$$
N \leq m \cdot 32^t \cdot 7^{t+1} \leq 7 \cdot 448^t \leq 448^{t+1} .
$$
$448^t$ sayısı en çok $448\, m^{8.81}$'dir, dolayısıyla çizge polinom zamanda hesaplanır.

*Klikler ve atamalar.* $y$, bütün değişkenlerin bir ataması olsun ve $S_y$, onun sağladığı tümcelerin kümesi olsun. $S_y$ içinde kalan yürüyüşler, her biri $y$'nin kısıtlanışıyla birlikte, bir kliktir. Tersine, bir kliğin her yürüyüş için en çok bir köşesi vardır ve kısmi atamaları tek bir $y$ atamasının parçalarıdır. Bütün yürüyüşleri $S_y$ içinde kalır. Demek ki en büyük kliğin köşe sayısı, $S_y$ içinde kalan yürüyüşlerin sayısının bütün $y$'ler üzerinden en büyüğüdür.

*İki durum.* $x \in A$ ise bir $y$ bütün tümceleri sağlar ve $a$ köşeli bir klik vardır. $x \notin A$ olsun. $G$'nin köşesi yoksa onun yerine bir köşe ve $a = 2$ çıktısını verin. Aksi hâlde her $y$ için $\mu = |S_y|/m \leq 1 - \varepsilon_0$ olur. $\lambda = 24 + 5\sqrt2$ ve $d = 32$ ile lemmadaki çarpan şudur:
$$
\mu + \frac{\lambda}{d}(1 - \mu) = 1 - \frac{8 - 5\sqrt2}{32}(1 - \mu) \leq 1 - \frac{8 - 5\sqrt2}{32}\, \varepsilon_0 = \beta < 1 .
$$
Ayrıca $\mu \leq 1 - \varepsilon_0 < \beta$'dır. Demek ki $S_y$ içinde $a \beta^{t+1}$'den az yürüyüş kalır. $\delta > 0$, $\delta \leq \ln(1/\beta)/\ln 448$ olan bir rasyonel sayı olsun. O zaman $\beta^{t+1} \leq (448^{t+1})^{-\delta} \leq N^{-\delta}$ olur.

Teoremin son cümlesi, $c = a$, $s = a/N^\delta$ ve $\rho = N^{-\delta}$ ile @lem:inap-gap lemmasıdır. $\delta = p/q$ için $K < a/N^\delta$ karşılaştırması, tam sayıların $K^q N^p < a^q$ karşılaştırmasıdır.
:::

Adım sayısı, iki isteğin buluştuğu noktadır. Sabit sayıda adımla aralık sabit kalır. Yaklaşık $\log m$'den fazla adımla çizge fazla büyük olur. Bir yürüyüş yerine bağımsız tümcelerle, $\log_2 m$ tümce $m^{\log_2 m}$ seçim verirdi ve bu bir polinom değildir.

$\delta$ sabiti çok küçüktür. Onun yerine $1$'in altındaki her sayı konabilir: her $\varepsilon > 0$ için en büyük kliğe $N^{1 - \varepsilon}$ çarpanı içinde yaklaşmak $\mathrm{NP}$-zordur. Bunu Håstad rastgele bir indirgemeyle buldu [@hastad1999], Zuckerman ise rastgele bitleri kaldırdı [@zuckerman2007]. Bunu ispatsız ifade ediyoruz. Tek bir köşe bir kliktir ve oranı $1/N$'dir. Demek ki $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir yaklaşım algoritması bütün çizgelerde bu cevaptan $N^\varepsilon$ çarpanı kadar daha iyi değildir. Ayrıca bir sabit orandan hepsine, bir çizgenin kendisiyle çarpımları aracılığıyla giden kısa bir yol vardır (@exr:inap-clique-product).

::: check chk:inap-clique
1. @lem:inap-expander-walk, $t = 0$ için ve $\lambda = d$ için ne söyler? $\lambda = d$ ile sınıra ulaşılan bir çizge ve bir $S$ kümesi verin.
2. @thm:inap-clique içindeki çizgede aynı yürüyüşü olan iki köşe neden hiçbir zaman birleştirilmez? Böyle ayrıtlarla ne ters giderdi?
3. Yürüyüşsüz çizgenin, @ex:inap-eight-clauses içindeki sekiz tümce için kaç köşesi vardır ve en büyük kliği ne kadar büyüktür?
:::

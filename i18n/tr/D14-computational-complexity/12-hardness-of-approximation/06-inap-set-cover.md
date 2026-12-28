---
title: Küme örtüsü
source: content/D14-computational-complexity/12-hardness-of-approximation/06-inap-set-cover.md
source_hash: "fc1a8930"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küme örtüsü probleminin bir örneği, birleşimi $\Omega$ olan sonlu bir küme ailesidir. Bir çözüm, birleşimi aynı olan bir alt ailedir ve değeri, kümelerinin sayısıdır. Açgözlü kural her seferinde, henüz örtülmemiş noktaların en çoğunu içeren bir küme alır. $n = |\Omega|$ ve $H_n = 1 + \frac12 + \dots + \frac1n \leq 1 + \ln n$ için, en küçük küme sayısının en çok $H_n$ katı küme gerektirir (@sec:grd-failures). $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir sabit oranın olanaklı olmadığını gösteriyoruz.

## Tahminleri cezalandıran bir küme sistemi

::: lemma lem:inap-set-system (Yalnızca karşıt çiftler yardım eder) {lean="none: only used for a reduction that is not in this library"}
$k \geq 1$, $B = \{0, 1\}^k$ ve $1 \leq i \leq k$ için $C_i = \{x \in B : x_i = 1\}$ olsun. $\mathcal{F}$, $2k$ tane $C_i$ ve $B \setminus C_i$ kümesinden bazılarının bir ailesi olsun. O zaman $\mathcal{F}$'nin birleşimi ancak ve ancak $\mathcal{F}$ bir $i$ için $C_i$ ve $B \setminus C_i$'yi içeriyor ise $B$'dir.
:::

::: proof
Karşıt bir çift $B$'yi örter. Böyle bir çift yoksa $x$'i, $C_i \in \mathcal{F}$ ise $x_i = 0$, değilse $x_i = 1$ ile tanımlayın. O zaman $x$, $\mathcal{F}$'nin hiçbir kümesinde değildir.
:::

Demek ki birbirine uyan iki küme her şeyi örter, karşıt çifti olmayan $k$ küme bile başarısız olur. @fig:inap-set-system içinde $k = 3$ ve sekiz nokta vardır. $C_1$, $B \setminus C_2$ ve $C_3$ kümeleri $010$ noktasını dışarıda bırakır.

::: figure fig:inap-set-system {fig=d14-inap-set-system width=0.95}
$\{0, 1\}^3$'ün sekiz noktası. Solda: karşıt $C_1$ ve $B \setminus C_1$ çifti bütün noktaları örter. Sağda: üç $C_1$, $B \setminus C_2$ ve $C_3$ kümesi, işaretlenmiş $010$ noktasını kaçırır.
:::

## Etiketlerden kümelere

::: theorem thm:inap-set-cover (Etiket örtüsü küme örtüsüne dönüşür) {lean="none: only used for a gap that is not in this library"}
Ayrıt kümesi $E$ olan her $\Gamma$ etiket örtüsü örneğini, $|\Gamma|$ ve $2^{|\Sigma_V|}$'ye göre polinom zamanda, şu özellikleri olan bir küme örtüsü örneğine dönüştüren bir algoritma vardır.

1. $\mathrm{val}(\Gamma) = 1$ ise $2|E|$ kümeli bir örtü vardır.
2. $r > 0$ gerçek bir sayı olsun. $\mathrm{val}(\Gamma) < 2/r^2$ ise her örtünün $\frac{r}{2} |E|$'den fazla kümesi vardır.
:::

::: proof
*Plan.* Her ayrıt için, $\Sigma_V$ içindeki her etikete bir koordinat düşen küme sisteminin bir kopyasını alırız. $u$'daki bir etiket ve $v$'deki bir etiket, ancak ve ancak ayrıtı sağlıyorlar ise onda karşıt bir çift verir. Az kümeli bir örtü, köşelerin çoğunda kısa bir etiket listesidir. Bu listelerden rastgele bir seçim birçok ayrıtı sağlar.

*Örnek.* Ayrıtı olmayan köşeleri çıkarın ve $d_u$ ile $d_v$ dereceler olsun. Her $u$ sol köşesinin $d_u$ kopyasını ve her $v$ sağ köşesinin $d_v$ kopyasını alırız. Noktalar, şu koşulları sağlayan bütün $(e, i, j, x)$'lerdir:
$$
e = (u, v) \in E, \quad 1 \leq i \leq d_u, \quad 1 \leq j \leq d_v, \quad x \in \{0, 1\}^{\Sigma_V} .
$$
$(e, i, j)$'si aynı olan noktalar bir *bloktur*. İki tür küme vardır; $a \in \Sigma_U$ ve $b \in \Sigma_V$ için
$$
S_{u, i, a} = \{(e, i, j, x) : e \text{'nin başı } u,\ x_{\pi_e(a)} = 0\}, \qquad T_{v, j, b} = \{(e, i, j, x) : e \text{'nin sonu } v,\ x_b = 1\}
$$
kümeleri. Aile bu adlarla indislenir: adları farklı olan iki küme, noktaları aynı olsa da, iki ayrı üyedir. Bu, hiçbir en küçük örtüyü değiştirmez. En çok $|E|^3 \cdot 2^{|\Sigma_V|}$ nokta vardır.

$e = (u, v)$ olan $(e, i, j)$ bloğunda $S_{u, i, a}$ kümesi, @lem:inap-set-system içindeki $C_{\pi_e(a)}$ kümesinin tümleyenidir ve $T_{v, j, b}$, $C_b$ kümesidir. Öbür kümeler bu blokla kesişmez ya da başka kopyalara aittir. Demek ki bir alt aile bloğu ancak ve ancak $\pi_e(a) = b$ olan bir $S_{u, i, a}$ ve bir $T_{v, j, b}$ içeriyor ise örter. Bütün kümeler birlikte bütün noktaları örter.

*Madde 1.* $\ell$, bütün ayrıtları sağlayan bir etiketleme olsun. Bütün $u$'ların bütün kopyaları için $S_{u, i, \ell(u)}$'yu ve bütün $v$'lerin bütün kopyaları için $T_{v, j, \ell(v)}$'yi alın. Her blok örtülür. Kümelerin sayısı $\sum_u d_u + \sum_v d_v = 2|E|$'dir.

*Madde 2.* $\mathcal{C}$, en çok $\frac r2 |E|$ kümeli bir örtü olsun. $\mathrm{val}(\Gamma) \geq 2/r^2$ olduğunu gösteriyoruz. $A_{u, i}$, $S_{u, i, a} \in \mathcal{C}$ olan $a$ etiketlerinin kümesi ve $B_{v, j}$, $T_{v, j, b} \in \mathcal{C}$ olan $b$ etiketlerinin kümesi olsun. Her $u$ için rastgele bir $i(u)$ kopyası ve her $v$ için rastgele bir $j(v)$ kopyası, bağımsız ve düzgün dağılımla seçin. Sonra etiketleri düzgün dağılımla ve bağımsız olarak seçin:
$$
\ell(u) \in A_{u, i(u)}, \qquad \ell(v) \in B_{v, j(v)} .
$$
Bu kümeler boş değildir, çünkü her köşenin bir ayrıtı vardır ve bütün bloklar örtülür.

Şimdi $e = (u, v)$, bütün bunlardan bağımsız rastgele bir ayrıt ve $X = |A_{u, i(u)}| + |B_{v, j(v)}|$ olsun. $u$ köşesi $d_u/|E|$ olasılıkla $e$'nin ucudur ve onun her kopyası $1/d_u$ olasılıkla seçilir. Demek ki her $A_{u, i}$'nin olasılığı $1/|E|$'dir ve aynısı her $B_{v, j}$ için de geçerlidir. Buna göre $X$'in ortalaması şudur:
$$
\frac{1}{|E|} \Bigl( \sum_{u, i} |A_{u, i}| + \sum_{v, j} |B_{v, j}| \Bigr) = \frac{|\mathcal{C}|}{|E|} \leq \frac r2 .
$$
@thm:markov-inequality gereğince en az $\frac12$ olasılıkla $X \leq r$ olur. Bu durumda $pq \leq (p + q)^2/4$ olduğundan iki kümenin en çok $\frac{r^2}{4}$ etiket çifti vardır. $(e, i(u), j(v))$ bloğu örtüldüğünden en az bir çift $e$'yi sağlar. Demek ki rastgele etiketler $e$'yi en az $4/r^2$ olasılıkla sağlar. Hepsi birlikte, rastgele etiketleme rastgele ayrıtı en az $\frac12 \cdot \frac{4}{r^2} = \frac{2}{r^2}$ olasılıkla sağlar. Demek ki bir etiketleme ayrıtların en az bu oranını sağlar.
:::

::: example ex:inap-set-cover (İki ayrıtlı oyun)
@ex:inap-label-cover içindeki birinci oyun için dereceler $1$, $1$ ve $2$'dir ve $|\Sigma_V| = 2$'dir. Her ayrıtın dört noktalı iki bloğu vardır, dolayısıyla $16$ nokta vardır. $1 + 1 + 2 \cdot 2 = 6$ küme vardır. Oyunun değeri $\frac12$'dir. Bütün alt aileler üzerinde bir arama, en küçük örtünün $6$ kümenin hepsini gerektirdiğini gösterir ve bu $2|E| = 4$'ten fazladır. İki ayrıt da aynı etiketi isterse $4$ küme yeterlidir.
:::

::: corollary cor:inap-set-cover (Küme örtüsünün sabit oranı yoktur) {lean="none: rests on a theorem of Raz that is stated without proof"}
Raz teoremi (@thm:inap-raz) gereğince şu geçerlidir. $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir $\rho \geq 1$ sabiti için küme örtüsünün $\rho$ oranlı bir yaklaşım algoritması yoktur.
:::

::: proof
$r = 4\rho$ ve $\eta = 1/r^2$ olsun. @cor:inap-label-cover gereğince, $\mathrm{val}(\Gamma) = 1$ durumunu $\mathrm{val}(\Gamma) \leq \eta < 2/r^2$ durumundan ayırt etmenin $\mathrm{NP}$-zor olduğu alfabeler vardır. Alfabeler sabittir, dolayısıyla teoremdeki algoritma polinom zaman ister. $c = 2|E|$ kümeli bir örtüye karşı $s = \frac r2 |E| = \rho c$'den fazla kümeyle aralığı korur. @lem:inap-gap lemmasını kullanın.
:::

## Açgözlü kuralın çarpanı

Küme sisteminin $2^{|\Sigma_V|}$ noktası vardır, dolayısıyla indirgeme yalnızca $|\Sigma_V|$ en çok bir sabit çarpı $\log |\Gamma|$ ise polinomdur. Sonuçta alfabelerin büyüklüğü sabittir ve bu, bütün sabit çarpanları verir. Daha küçük küme sistemleriyle ve daha iyi bir etiket örtüsü problemiyle çarpan $n$ ile büyür. Her $\varepsilon > 0$ için, $n$ nokta üzerindeki küme örtüsüne $(1 - \varepsilon) \ln n$ çarpanı içinde yaklaşmak $\mathrm{NP}$-zordur. Feige bunu $\mathrm{P} \neq \mathrm{NP}$'den daha güçlü bir varsayım altında ispatladı [@feige1998], Dinur ve Steurer ise bu biçimiyle ispatladı [@dinursteurer2014]. Bunu ispatsız ifade ediyoruz.

Açgözlü kuralın oranı $H_n \leq 1 + \ln n$'dir ve $(1 + \ln n)/\ln n \to 1$ olur. Demek ki üst ve alt sınırın baş terimi aynıdır. $\mathrm{P} \neq \mathrm{NP}$ ise hiçbir yaklaşım algoritmasının, sabit bir $\varepsilon > 0$ için $(1 - \varepsilon) \ln n$ oranı yoktur. Açgözlü kuralın kendisi bazı girdilerde en iyi değerin yaklaşık $0.72 \ln n$ katını gerektirir (@exr:inap-greedy-cover).

::: check chk:inap-set-cover
1. $k = 3$ için, $B$'yi örtmeden sistemin kaç kümesini alabiliriz? Böyle en büyük bir aile kaç noktayı kaçırır?
2. İspatın 2. maddesi köşelerin kopyalarını nerede kullanır?
3. $\Gamma$, @ex:inap-label-cover içindeki ikinci oyunsa küme örtüsü örneğinin kaç noktası vardır?
:::

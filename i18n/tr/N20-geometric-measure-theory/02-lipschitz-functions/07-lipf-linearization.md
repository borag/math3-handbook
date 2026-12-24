---
title: Bir dönüşümü neredeyse doğrusal parçalara bölmek
source: content/N20-geometric-measure-theory/02-lipschitz-functions/07-lipf-linearization.md
source_hash: "97f4e1ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Df$'nin var olduğu bir noktanın yakınında bir $f$ dönüşümü $Df(x)$ doğrusal dönüşümüne benzer. $f$'nin görüntüsünü ölçmek için daha fazlasına ihtiyacımız vardır: tanım kümesinin öyle büyük parçaları gerekir ki bir parçada aynı doğrusal dönüşüm bütün nokta çiftleri için iş görsün. Hatanın çarpanı, seçtiğiniz herhangi bir $t > 1$ sayısıdır. Bu lemma, Bölüm 3'teki alan formülünün ispatını taşır.

## İzometri farkıyla doğrusal dönüşümler

$1 \le m \le N$ olsun ve $M$, $N$ satırlı ve $m$ sütunlu, $\mathbb{R}^m$'den $\mathbb{R}^N$'ye bir dönüşüm olarak birebir olan bir matris olsun. $M^{\mathsf T} M$ matrisi simetriktir ve $\langle v, M^{\mathsf T} M v \rangle = |Mv|^2 > 0$ eşitsizliği $v \ne 0$ için sağlanır. @thm:spec-square-root gereğince bu matrisin pozitif bir karekökü $S$ vardır; $S$, $m$ mertebeli ve $S^2 = M^{\mathsf T} M$ olan simetrik bir matristir. Böylece şu elde edilir:
$$ |Sv|^2 = \langle v, S^2 v \rangle = \langle v, M^{\mathsf T} M v \rangle = |Mv|^2 \qquad \text{her vektör için: } v \in \mathbb{R}^m , $$ {#eq:lipf-square-root}
ve $S$ pozitif tanımlıdır. Uzunluklar açısından $M$ dönüşümü, $\mathbb{R}^m$'den kendisine giden $S$ dönüşümü kadar iyidir. Rasyonel elemanlı simetrik pozitif tanımlı matrisler, bu tür dönüşümlerin sayılabilir yoğun bir kümesidir ve onları model olarak kullanırız.

## Lemma

::: lemma lem:lipf-linearization (Neredeyse doğrusal parçalar)
$1 \le m \le N$ olsun, $f \colon \mathbb{R}^m \to \mathbb{R}^N$ Lipschitz olsun ve $t > 1$ olsun. $f$'nin birebir bir türevle türevlenebilir olduğu noktaların $E$ kümesi bir Borel kümesidir. Bu küme, aşağıdaki özelliği taşıyan sayılabilir çoklukta ayrık $E_1, E_2, \dots$ Borel kümesinin birleşimidir. Her $i$ için $m$ mertebeli öyle bir simetrik pozitif tanımlı $T_i$ matrisi vardır ki şunlar sağlanır:
$$ \tfrac1t \, |T_i x - T_i y| \le |f(x) - f(y)| \le t \, |T_i x - T_i y| \qquad \text{bütün noktalar için: } x, y \in E_i , $$ {#eq:lipf-linearization}
$$ \tfrac1t \, |T_i v| \le |Df(x) v| \le t \, |T_i v| \qquad \text{bütün noktalar ve vektörler için: } x \in E_i \text{ ve } v \in \mathbb{R}^m . $$ {#eq:lipf-linearization-derivative}
Özel olarak $f$, her $E_i$ üzerinde birebirdir.
:::

::: proof
@lem:lipf-borel gereğince $f$'nin türevlenebilir olduğu noktaların $D$ kümesi ve $Df$ dönüşümü Borel'dir. Birebir matrisler bir açık küme oluşturur. Bu yüzden $E$ bir Borel kümesidir.

$\delta > 0$ sayısını $\frac1t + \delta < 1 < t - \delta$ olacak şekilde seçelim. $\mathcal{T}$, $m$ mertebeli rasyonel elemanlı simetrik pozitif tanımlı matrislerin sayılabilir kümesi olsun. $T \in \mathcal{T}$ ve $k \in \mathbb{N}$ için $E(T, k)$, şu koşulları sağlayan $x \in E$ noktalarının kümesi olsun:
$$ \big( \tfrac1t + \delta \big) |Tv| \le |Df(x) v| \le (t - \delta) |Tv| \qquad \text{her vektör için: } v \in \mathbb{R}^m , $$ {#eq:lipf-model-derivative}
$$ |f(y) - f(x) - Df(x)(y - x)| \le \delta \, |T(y - x)| \qquad \text{bütün } y \text{ noktaları için, koşul: } |y - x| < \tfrac1k . $$ {#eq:lipf-model-remainder}
Süreklilik gereğince her iki koşulu da rasyonel koordinatlı $v$ vektörleri ve $y$ noktaları için istemek yeterlidir. Sabit tutulan $v$ ve $y$ için her koşul bir Borel kümesi tanımlar. Bu yüzden $E(T, k)$ bir Borel kümesidir.

*Bu kümeler $E$'yi örter.* $x \in E$ ve $M = Df(x)$ olsun, $S$ de @eq:lipf-square-root eşitliğindeki karekök olsun. $T \in \mathcal{T}$ için $\big| |Mv| - |Tv| \big| = \big| |Sv| - |Tv| \big| \le |S - T| \, |T^{-1}| \, |Tv|$ olur. $T$, $S$'ye yakınsarsa $T^{-1}$ de $S^{-1}$'e yakınsar ve $|S - T| \, |T^{-1}|$ çarpanı $0$'a yakınsar. Bu yüzden @eq:lipf-model-derivative en az bir $T \in \mathcal{T}$ için sağlanır. Bu $T$'yi sabit tutalım. $|y - x| \le |T^{-1}| \, |T(y - x)|$ olduğundan, türevin tanımı büyük $k$ için @eq:lipf-model-remainder koşulunu verir.

*Parçalar.* $\mathbb{R}^m$'yi, çapı $\frac1k$'den küçük olan sayılabilir çoklukta ayrık yarı açık $W$ küpüne bölelim. $x, y \in E(T, k) \cap W$ olsun. O zaman @eq:lipf-model-remainder uygulanabilir ve $v = y - x$ için @eq:lipf-model-derivative ile birlikte şunları elde ederiz:
$$ |f(y) - f(x)| \le |Df(x)(y - x)| + \delta |T(y - x)| \le t \, |T(y - x)| , $$
$$ |f(y) - f(x)| \ge |Df(x)(y - x)| - \delta |T(y - x)| \ge \tfrac1t \, |T(y - x)| . $$
Demek ki $E(T, k) \cap W$ kümeleri her iki özelliği de taşır. Bunlar sayılabilir çokluktadır ve $E$'yi örter. Onları $E_1', E_2', \dots$ diye numaralayalım ve $E_i = E_i' \setminus (E_1' \cup \dots \cup E_{i-1}')$ olsun. $T_i$ birebir olduğundan, @eq:lipf-linearization $f$'nin $E_i$ üzerinde birebir olduğunu gösterir.
:::

Demek ki $f(E_i)$ görüntüsü, düz $T_i(E_i) \subset \mathbb{R}^m$ kümesinin, her uzaklıkta en çok $t$ çarpanı kadar hatalı bir kopyasıdır. Parçalar, herhangi bir biçimde olabilen Borel kümeleridir. Geriye $Df$'nin birebir olmadığı küme kalır. Bölüm 3'te bu kümenin görüntüsünün $m$ boyutunda ölçüsünün $0$ olduğunu gösteririz.

::: example ex:lipf-bowl (On altı parçada bir kâse)
Birim kare üzerinde, değerleri $\mathbb{R}^3$'te olan $f(x) = \big( x_1, x_2, \frac12 |x|^2 \big)$ dönüşümünü alalım. $h(x) = \frac12 |x|^2$ fonksiyonu için, $p = \frac12(x + y)$ orta noktasıyla $h(x) - h(y) = p \cdot (x - y)$ eşitliği kesin olarak sağlanır. Böylece şunlar elde edilir:
$$ |f(x) - f(y)|^2 = |x - y|^2 + \big( p \cdot (x - y) \big)^2 , \qquad |Df(p) v|^2 = |v|^2 + (p \cdot v)^2 . $$
Kareyi $16$ eşit hücreye bölelim ve merkezi $c$ olan bir hücre için $T_c$, $Df(c)^{\mathsf T} Df(c) = I + c c^{\mathsf T}$ matrisinin karekökü olsun. Bir hücrenin iki noktasının orta noktası da o hücrededir. Bu yüzden lemmanın her iki koşulu da aynı eşitsizliği ister:
$$ \tfrac1t |T_c v| \le \big( |v|^2 + (p \cdot v)^2 \big)^{1/2} \le t \, |T_c v| \qquad \text{hücredeki bütün } p \text{ noktaları ve bütün vektörler için: } v . $$
@sec:lipf-computing kısmındaki program, $16$ hücre için en küçük $t$ olarak $1.092$ (yuvarlanmış) verir, dolayısıyla $t = 1.1$ yeterlidir. $4$ hücreyle $1.190$ verir. @fig:lipf-linearization hücreleri gösterir.
:::

::: figure fig:lipf-linearization {fig=n20-lipf-linearization width=0.95}
(a) $16$ hücreye bölünmüş birim kare. (b) Hücrelerin üzerinde $x_3 = \frac12 (x_1^2 + x_2^2)$ yüzeyi. Her hücrede dönüşüm, bütün uzaklıklarda $t = 1.1$ çarpanı farkıyla bir doğrusal dönüşümle uyuşur. Düz parçalar (boyalı), hücrelerin merkezlerdeki doğrusal dönüşümler altındaki görüntüleridir.
:::

Yalnızca Lipschitz olan bir dönüşümün türevi yoğun bir kümede sıçrayabilir. Lemma yine de parçalar bulur, ama bunlar artık hücre değildir.

::: check chk:lipf-linearization
1. $f \colon \mathbb{R} \to \mathbb{R}^2$ Lipschitz olsun. $T_i$ matrisleri nelerdir ve @eq:lipf-linearization-derivative, $|f'|$ hakkında ne söyler?
2. $\delta$ neden hem $\frac1t + \delta < 1$ hem de $1 < t - \delta$ koşulunu kesin eşitsizlik işaretleriyle sağlamalıdır?
3. Lemma $m > N$ için doğru mudur? Bu durumda $E$ nedir?
:::

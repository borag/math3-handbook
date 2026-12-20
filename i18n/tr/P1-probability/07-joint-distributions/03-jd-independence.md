---
title: Bağımsız rastgele değişkenler
source: content/P1-probability/07-joint-distributions/03-jd-independence.md
source_hash: "27bb1f68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kırmızı bir zarla mavi bir zar atın. Kırmızı zardaki sayı, mavi zardaki sayı hakkında hiçbir şey söylemez: 36 ikilinin her birinin olasılığı $\frac{1}{36} = \frac16 \cdot \frac16$'dır. Ortak olasılık kütle fonksiyonu tablosunda her hücre, kendi iki marjinalinin çarpımıdır. @sec:jd-joint-densities kısmındaki madenî paralarla karşılaştırın: orada $(0, 3)$ hücresi boştur ama iki marjinal de pozitiftir. İlk iki atıştaki tura sayısı, toplam hakkında bir şey söyler. Bu kısım “hiçbir şey söylemez” ifadesini bir tanıma dönüştürüyor.

## Tanım

::: definition def:independent-random-variables (Bağımsız rastgele değişkenler)
Aynı olasılık uzayında tanımlı $X_1, \ldots, X_n$ rastgele değişkenleri her $B_1, \ldots, B_n \subseteq \mathbb{R}$ Borel kümesi için şu eşitliği sağlıyorsa bunlara **bağımsız rastgele değişkenler** (independent random variables) denir:
$$ \mathbb{P}(X_1 \in B_1, \ldots, X_n \in B_n) = \mathbb{P}(X_1 \in B_1) \cdots \mathbb{P}(X_n \in B_n) $$
Sonsuz bir rastgele değişken ailesi, her sonlu alt ailesi bağımsızsa bağımsızdır.
:::

Bir $I$ kümesinin dışındaki indisler için $B_i = \mathbb{R}$ alın: çarpım formülü o zaman indisleri $I$ içinde olan değişkenler için geçerli olur. Yani $\{X_1 \in B_1\}, \ldots, \{X_n \in B_n\}$ olayları, Borel kümelerinin her seçimi için @def:mutually-independent anlamında karşılıklı bağımsızdır.

Bölüm 3, yalnızca $B_i = (-\infty, x_i]$ yarı doğrularıyla, daha zayıf görünen bir koşul kullandı. Sonraki teorem bunun denk olduğunu gösteriyor. İspatın bir yarısı N6'daki bir teklik teoremine ihtiyaç duyar.

::: theorem thm:jd-independence-criterion (Dağılım fonksiyonlarından bağımsızlık)
$X_1, \ldots, X_n$ rastgele değişkenleri, ancak ve ancak ortak dağılım fonksiyonları marjinal dağılım fonksiyonlarının çarpımı olduğunda bağımsızdır:
$$ \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n) = F_{X_1}(x_1) \cdots F_{X_n}(x_n) \qquad \text{şu değerlerin her biri için: } x_1, \ldots, x_n \in \mathbb{R} . $$
:::

::: proof
Değişkenler bağımsızsa $B_i = (-\infty, x_i]$ alın. Karşıt yön için ispatı $n = 2$ durumunda veriyoruz; genel durum daha fazla indisle aynıdır. $F_{X,Y}(x, y) = F_X(x) F_Y(y)$ olsun. @thm:jd-joint-cdf-properties içindeki dikdörtgen formülü şunu verir:
$$ \mathbb{P}(a < X \le b, c < Y \le d) = \big(F_X(b) - F_X(a)\big)\big(F_Y(d) - F_Y(c)\big) = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) . $$
Böylece $\mu_{X,Y}$ ortak dağılımı ile iki marjinalin çarpımı bütün dikdörtgenler üzerinde aynıdır. İkisi de $\mathcal{B}(\mathbb{R}^2)$ üzerinde birer olasılıktır. @thm:jd-joint-cdf-determines arkasındaki N6 teklik teoremi, bunların düzlemin bütün Borel kümelerinde, özellikle $B_1 \times B_2$ üzerinde aynı olduğunu gösterir.
:::

::: lean thm:jd-independence-criterion
:::

@ex:jd-min-max-cdf içindeki $U$ ve $V$ koordinatları bağımsız ve düzgündür, çünkü $F_{U,V}(s, t) = st$. Doğru üzerindeki herhangi dağılımlar için bu dağılımlara sahip bağımsız değişkenler vardır, hatta sonsuz bir dizi bile vardır: @thm:cp-coin-tossing fikri verir, N6 ispatı verir.

## Çarpanlara ayrılan olasılık kütle fonksiyonları ve yoğunluklar

Kesikli değişkenler ve ortak yoğunluğu olan değişkenler için bağımsızlık, olasılık kütle fonksiyonunun ya da yoğunluğun bir özelliğidir. Bu, pratik testi verir.

::: theorem thm:independence-product-density (Bağımsızlık ve marjinallerin çarpımı)
1. Kesikli $X$ ve $Y$ rastgele değişkenleri, ancak ve ancak her $x$ ve $y$ için $p_{X,Y}(x, y) = p_X(x) \, p_Y(y)$ olduğunda bağımsızdır.
2. $X$ ve $Y$'nin yoğunlukları $f_X$ ve $f_Y$ olsun. $X$ ve $Y$ bağımsızsa $f(x, y) = f_X(x) f_Y(y)$, $(X, Y)$ için bir ortak yoğunluktur. Tersine, $(X, Y)$'nin $g, h \ge 0$ olmak üzere $f(x, y) = g(x) h(y)$ biçiminde bir ortak yoğunluğu varsa $X$ ve $Y$ bağımsızdır ve bir $c > 0$ sabiti için $f_X = c g$, $f_Y = h / c$ olur.
:::

::: proof
1. $X$ ve $Y$ bağımsızsa $B_1 = \{x\}$ ve $B_2 = \{y\}$ alın. Tersine, olasılık kütle fonksiyonunun çarpanlara ayrıldığını varsayın ve $X$ değerlerini $S_1$'de, $Y$ değerlerini $S_2$'de alsın. $B_1$, $B_2$ Borel kümeleri için $\{X \in B_1, Y \in B_2\}$ olayı, $x \in B_1 \cap S_1$ ve $y \in B_2 \cap S_2$ olan $\{X = x, Y = y\}$ olaylarının ayrık birleşimidir. Negatif olmayan terimlerin çift toplamı iki sırayla da hesaplanabilir, dolayısıyla şu bulunur:
$$ \mathbb{P}(X \in B_1, Y \in B_2) = \sum_{x \in B_1 \cap S_1} \sum_{y \in B_2 \cap S_2} p_X(x) \, p_Y(y) = \mathbb{P}(X \in B_1) \, \mathbb{P}(Y \in B_2) . $$

2. Bağımsızlığı varsayın. Bir dikdörtgen için bir çarpımın ardışık integrali iki integralin çarpımına ayrılır:
$$ \int_a^b \!\! \int_c^d f_X(x) f_Y(y) \, dy \, dx = \int_a^b f_X \cdot \int_c^d f_Y = \mathbb{P}(a < X \le b) \, \mathbb{P}(c < Y \le d) = \mathbb{P}(a < X \le b, c < Y \le d) . $$
Böylece $f_X(x) f_Y(y)$, @def:joint-density tanımını sağlar. Tersine, $f = g(x) h(y)$ bir ortak yoğunluk olsun ve $c = \int h$ alın. Toplam hacim $\int g \cdot \int h = 1$ olduğundan $\int g = 1/c$'dir. @prop:jd-marginal-density gereğince $f_X(x) = g(x) \int h = c\,g(x)$ ve $f_Y(y) = h(y) / c$ bulunur. O zaman şu eşitlik geçerlidir:
$$ F_{X,Y}(x, y) = \int_{-\infty}^x g \cdot \int_{-\infty}^y h = \int_{-\infty}^x f_X \cdot \int_{-\infty}^y f_Y = F_X(x) F_Y(y) , $$
Bu durumda @thm:jd-independence-criterion bağımsızlığı verir.
:::

::: example ex:jd-independence-tests (Üç yoğunluk)
1. $[0, 1]^2$ üzerinde $f(x, y) = 4xy$: bu $(2x)(2y)$'dir, dolayısıyla $X$ ve $Y$ bağımsızdır ve her birinin $[0, 1]$ üzerindeki yoğunluğu $2t$'dir.
2. $[0, 1]^2$ üzerinde $f(x, y) = x + y$ (@ex:jd-x-plus-y): marjinallerin çarpımı $(x + \frac12)(y + \frac12)$'dir. Bu, $(0, 0)$ noktasında ve onun bir komşuluğunda $x + y$'den farklıdır. Yani $X$ ve $Y$ bağımlıdır.
3. $0 \le x \le y \le 1$ üçgeni üzerinde $f(x, y) = 2$ (@ex:jd-min-max-density): marjinaller $2(1 - x)$ ve $2y$'dir. Çarpımları, $f = 0$ olan $(0.9, 0.1)$ noktasında pozitiftir. Yani küçük ve büyük değer bağımlıdır.
:::

Üçüncü durum bir tuzaktır. “2” formülü sabitlerin çarpımına benzer ama yoğunluk $2 \cdot \mathbf{1}\{x \le y\}$'dir ve üçgenin gösterge fonksiyonu çarpanlara ayrılmaz. @fig:jd-independent-dependent içindeki resim farkı gösteriyor.

::: figure fig:jd-independent-dependent {fig=p1-independent-dependent width=1}
(a) Birim karenin 300 bağımsız düzgün $(U, V)$ noktası: kareyi düzgün biçimde doldururlar ve bir dikey şerit her öbür şeride benzer. (b) Aynı noktalar koordinatları sıralanmış hâlde, $(\min, \max)$: bütün noktalar köşegenin üstündedir. $X = \min(U, V)$ değerinin 0.8'e yakın olduğunu bilmek, $Y = \max(U, V)$ değerinin 0.8'in üstünde olmasını zorunlu kılar.
:::

## Bağımsız değişkenlerin fonksiyonları

$X$ ve $Y$ bağımsızsa $X^2$ ve $e^Y$ de bağımsızdır: $X^2$ hakkındaki bir olay, $X$ hakkında bir olaydır.

::: proposition prop:jd-functions-independent (Bağımsız değişkenlerin fonksiyonları)
$X_1, \ldots, X_n$ bağımsız olsun ve $g_1, \ldots, g_n : \mathbb{R} \to \mathbb{R}$, $B$ Borel kümesi olduğunda her $g_i^{-1}(B)$ de Borel kümesi olacak biçimde fonksiyonlar olsun; sürekli ya da monoton $g_i$ için böyledir. O zaman $g_1(X_1), \ldots, g_n(X_n)$ bağımsızdır. Değişkenler kesikliyse ayrıca, $1 \le k < n$ için $(X_1, \ldots, X_k)$'nin herhangi bir fonksiyonu, $(X_{k+1}, \ldots, X_n)$'nin herhangi bir fonksiyonundan bağımsızdır.
:::

::: proof
$B_i$ Borel kümeleri için $\{g_i(X_i) \in B_i\} = \{X_i \in g_i^{-1}(B_i)\}$ olur ve $g_i^{-1}(B_i)$ kümeleri Borel'dir. Yani $g_i(X_i)$ için çarpım formülü, $X_i$ için başka kümelerle yazılmış çarpım formülüdür. İkinci iddia için $V = (X_1, \ldots, X_k)$ ve $W = (X_{k+1}, \ldots, X_n)$ olsun. Tek noktalı kümelerle çarpım formülü, bütün $v$ ve $w$ değerleri için $\mathbb{P}(V = v, W = w) = \mathbb{P}(V = v) \, \mathbb{P}(W = w)$ verir. Böylece $V$ ve $W$ bağımsız kesikli rastgele vektörlerdir. @thm:independence-product-density teoreminin 1. maddesinin ispatı, $x$ ve $y$ yerine $v$ ve $w$ noktalarıyla, herhangi $G$ ve $H$ fonksiyonları için $\mathbb{P}(G(V) \in B, H(W) \in C) = \mathbb{P}(G(V) \in B) \, \mathbb{P}(H(W) \in C)$ verir.
:::

Gruplama iddiası “kesikli” sözcüğü olmadan da, N6'daki teklik teoremiyle geçerlidir. Biz onu yalnızca kesikli değişkenler ve ortak yoğunluğu olan değişkenler için kullanıyoruz; orada çarpanlara ayrılmış yoğunluktan çıkar.

::: example ex:jd-geometric-gaps (Çözümlü bir örnek: başarılar arasındaki bekleme süreleri)
Bölüm 5'te, başarı olasılığı $p$ olan bağımsız denemelerde $r$'inci başarının geldiği $N_r$ denemesi $N_r = G_1 + \cdots + G_r$ olarak yazıldı (@prop:dl-negative-binomial-sum). Burada $G_i$, $i - 1$ numaralı başarıdan sonra $i$ numaralı başarıya kadar geçen deneme sayısıdır. $G_1, \ldots, G_r$'nin bağımsız olduğunu gösteriyoruz. $g_1, \ldots, g_r \ge 1$ tam sayıları için $\{G_1 = g_1, \ldots, G_r = g_r\}$ olayı ilk $g_1 + \cdots + g_r$ denemenin sonuçlarını belirler: $g_i$ denemelik her blokta $g_i - 1$ başarısızlık ve sonra bir başarı vardır. Böylece şu bulunur:
$$ \mathbb{P}(G_1 = g_1, \ldots, G_r = g_r) = \prod_{i=1}^r (1 - p)^{g_i - 1} p . $$
$j \ne i$ olan bütün $g_j$ üzerinden toplayın: her $(1 - p)^{g_j - 1} p$ çarpanı toplamda 1 eder, dolayısıyla $\mathbb{P}(G_i = g_i) = (1 - p)^{g_i - 1} p$ olur; bu geometrik dağılımdır. Ortak olasılık kütle fonksiyonu bu marjinallerin çarpımıdır, dolayısıyla bekleme süreleri, $r$ değişken için @thm:independence-product-density teoreminin 1. maddesi gereğince bağımsızdır.
:::

::: pitfall pit:jd-region-not-product (Çarpıma benzeyen bir yoğunluk)
Bir ortak yoğunluğun çarpanlara ayrılması için, bölgesinin gösterge fonksiyonu da dahil, bütün düzlemde bir çarpım olması gerekir. $f > 0$ olan bölge bir dikdörtgen (ya da iki kümenin çarpımı) değilse, bölge üzerindeki formül ne olursa olsun değişkenler bağımlıdır. Bölgenin dışında, iki marjinalin de pozitif olduğu bir nokta vardır.
:::

::: check chk:jd-independence
1. @fig:jd-joint-pmf-table içindeki madenî para tablosunda, $X$ ve $Y$'nin bağımlı olduğunu gösteren bir hücre bulun.
2. $x, y > 0$ için $f(x, y) = 6 e^{-2x - 3y}$ olduğunda $X$ ve $Y$ bağımsız mıdır? Marjinal yoğunlukları bulun.
3. $X$, $Y$ bağımsız ve $[0, 1]$ üzerinde düzgün olsun. $X + Y$ ve $X - Y$ bağımsız mıdır? $X + Y$'nin 2'ye yakın olduğu noktalara bakın.
:::

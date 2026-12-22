---
title: Dizi uzayları
source: content/N10-dynamical-systems/08-symbolic-dynamics/01-symb-sequences.md
source_hash: "53739c6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılış örneğindeki noktaların adları, sembollerden oluşan sonsuz dizilerdir. Bu kısım, böyle bütün dizilerin kümesini bir metrik uzaya dönüştürür. İki dizi, uzun bir ilk blokta uyuştuklarında yakındır ve uzayın Cantor kümesinin bir kopyası olduğu ortaya çıkar.

## Sembol dizileri

$N \ge 2$ tam sayısını ve $\{ 0, 1, \ldots, N - 1 \}$ alfabesini sabitleyin. $n$ uzunluğundaki bir kelime, sembollerden oluşan sonlu bir $w = w_0 w_1 \ldots w_{n-1}$ dizgisidir. Bir dizi ise sonsuz bir $s = s_0 s_1 s_2 \ldots$ dizgisidir ve indisler $0$'dan başlar. $\delta(a, b)$, $a = b$ olduğunda $0$, değilse $1$ olsun.

::: definition def:symb-sequence-space (Dizi uzayı)
$\Sigma_N$ dizi uzayı, $s_i \in \{ 0, 1, \ldots, N - 1 \}$ olan bütün $s = s_0 s_1 s_2 \ldots$ dizilerinin kümesidir; uzaklık şudur:
$$ d(s, t) = \sum_{i = 0}^{\infty} \frac{\delta(s_i, t_i)}{2^i} . $$ {#eq:symb-metric}
:::

Seri yakınsar ve $0 \le d(s, t) \le 2$ olur. Bir küme olarak $\Sigma_2$, @def:tych-cantor-cube içindeki $\{ 0, 1 \}^{\mathbb{N}}$ Cantor küpüdür. @eq:symb-metric uzaklığı, N3 içindeki @eq:cpt-product-metric çarpım metriğinin iki katıdır; bu çarpım metriği her çarpanın $\delta$ ayrık metriği üzerine kurulur ve indisler bir kaydırılmıştır. Yani bu bir metriktir ve $\Sigma_N$ içindeki bir nokta dizisi ancak ve ancak her koordinat yakınsıyorsa yakınsar, yani her koordinat bir yerden itibaren sabitse. Örneğin önünde $k$ tane sıfır bulunan $t^{(k)} = 0^k 1 1 1 \ldots$ noktaları $000\ldots$ noktasına yakınsar, çünkü $d(t^{(k)}, 000\ldots) = 2^{1 - k}$.

Metrikte en büyük ağırlığı ilk fark taşır. $s$ ve $t$ ilk olarak $n$-inci yerde farklıysa şu olur:
$$ \frac{1}{2^n} \le d(s, t) \le \sum_{i \ge n} \frac{1}{2^i} = \frac{1}{2^{n-1}} . $$
Yani iki dizinin ilk farklı olduğu yer, uzaklıklarını $2$ çarpanı kadar bir belirsizlikle belirler.

## Silindirler

Verilen bir kelimeyle başlayan dizilerin kümeleri, doğrudaki aralıkların rolünü oynar.

::: definition def:symb-cylinder (Silindir)
$w = w_0 \ldots w_{n-1}$, uzunluğu $n \ge 1$ olan bir kelime olsun. $w$'nin **silindir kümesi** (cylinder set) şudur:
$$ [w] = \{ s \in \Sigma_N : s_i = w_i \text{ şu değerler için: } 0 \le i < n \} . $$
:::

$n$ uzunluğundaki silindirler $\Sigma_N$'yi $N^n$ ayrık parçaya böler ve bunların her biri, $n + 1$ uzunluğunda $N$ silindire bölünür. $s \in \Sigma_N$ için, $s$'yi içeren $n$ uzunluğundaki silindiri $[s_0 \ldots s_{n-1}]$ ile gösterin.

::: proposition prop:symb-cylinders (Silindirler ve yuvarlar)
$s, t \in \Sigma_N$ ve $n \ge 1$ olsun.

1. Her $i < n$ için $s_i = t_i$ ise $d(s, t) \le 2^{-(n-1)}$ olur. $d(s, t) < 2^{-(n-1)}$ ise her $i < n$ için $s_i = t_i$ olur.
2. $s$ merkezli ve $2^{-(n-1)}$ yarıçaplı açık yuvar, $[s_0 \ldots s_{n-1}]$ silindirinin içinde kalır. Silindir de aynı yarıçaplı kapalı yuvarın içinde kalır.
3. Her silindir hem açık hem kapalıdır ve silindirler $\Sigma_N$ topolojisinin bir tabanını oluşturur.
:::

::: proof
Madde 1 yukarıdaki tahmindir: ilk fark $m < n$ yerindeyse $d(s, t) \ge 2^{-m} \ge 2^{-(n-1)}$ olur. Madde 2, madde 1'i yeniden söyler. Madde 3 için, $n$ uzunluğunda bir $w$ ile bir $t \in [w]$ noktası alın. Madde 2 gereğince $t$ merkezli $2^{-(n-1)}$ yarıçaplı yuvar $[w]$ içindedir, yani $[w]$ açıktır. Tümleyeni, $n$ uzunluğundaki öbür silindirlerin birleşimidir ve bunlar açıktır, bu yüzden $[w]$ kapalıdır. Madde 2 gereğince $s$ merkezli her açık yuvar, $n$ büyükken bir $[s_0 \ldots s_{n-1}]$ silindirini içerir, dolayısıyla silindirler bir taban oluşturur.
:::

@fig:symb-cylinders içindeki resim, $\Sigma_2$ silindirlerini @thm:tych-cantor-cube içindeki dönüşüm aracılığıyla Cantor kümesinin parçaları olarak çizer.

::: figure fig:symb-cylinders {fig=n10-symb-cylinders panels=1 width=0.8}
$\Sigma_2$ içinde $n = 1, 2, 3, 4$ uzunluğundaki silindirler, $h(s) = \sum_k 2 s_k 3^{-(k+1)}$ altındaki görüntüleri olarak çizilmiştir. $[w]$ silindiri, üçlü basamakları $2w$ olan, $3^{-n}$ uzunluğundaki aralıkta bulunan Cantor kümesi parçasına gider. $s = 01101001\ldots$ dizisini içeren silindirler vurgulu çizilmiştir. Bunlar iç içedir ve her satırda bir tane vardır. $n$ uzunluğundaki aynı silindirde bulunan iki dizinin @eq:symb-metric uzaklığı en çok $2^{-(n-1)}$ olur.
:::

## Dizi uzayı bir Cantor kümesidir

Bir metrik uzayın bir noktası, merkezi o nokta olan bir yuvar başka hiçbir nokta içermiyorsa yalıtılmıştır. Bir uzayın bağlantılı alt kümeleri yalnızca boş küme ve tek noktalar ise uzay tümüyle bağlantısızdır.

::: proposition prop:symb-cantor (Dizi uzayı)
$\Sigma_N$ uzayı kompakttır, yalıtılmış noktası yoktur ve tümüyle bağlantısızdır. Şu dönüşümü ele alın:
$$ h(s) = \sum_{k = 0}^{\infty} \frac{2 s_k}{3^{k+1}} $$
Bu dönüşüm, $\Sigma_2$'den $C$ Cantor kümesi üzerine bir homeomorfizmadır ve her $[w]$ silindirini $C \cap I_w$ üzerine gönderir. Burada $I_w$, @prop:cpt-cantor-digits içindeki, basamakları $2 w_0, \ldots, 2 w_{n-1}$ olan aralıktır.
:::

::: proof
$\{ 0, \ldots, N - 1 \}$ çarpanlarının her biri sonlu, dolayısıyla kompakttır. $\Sigma_N$'nin metriği çarpım metriğinin iki katı olduğundan, @thm:cpt-countable-product gereğince $\Sigma_N$ kompakttır. $s \in \Sigma_N$ ve $n \ge 0$ olsun ve $t$, $s$'den yalnızca $n$-inci yerde farklı olsun. O zaman $d(s, t) = 2^{-n}$ olur. Bu yüzden $s$ merkezli her yuvar başka noktalar içerir ve $s$ yalıtılmış değildir.

$s \ne t$ olsun ve $n$, ikisinin farklı olduğu bir yer olsun. @prop:symb-cylinders gereğince $U = [s_0 \ldots s_n]$ silindiri hem açık hem kapalıdır, $s$'yi içerir, $t$'yi içermez. $s$ ve $t$'yi içeren bir $Y$ kümesi, $Y \cap U$ ve $Y \setminus U$ ayrık kümelerinin birleşimidir. İkisi de $Y$ içinde açıktır ve ikisi de boş değildir. Yani $Y$ bağlantılı değildir ve $\Sigma_N$ tümüyle bağlantısızdır.

$h$ ile ilgili ifade, @prop:cpt-cantor-digits ile birlikte @thm:tych-cantor-cube teoremidir: $[w]$ içindeki diziler, ilk $n$ üçlü basamağı $2 w_0, \ldots, 2 w_{n-1}$ olan $C$ sayılarına gider.
:::

Aynı argüman, $2N - 1$ tabanında $0, 2, \ldots, 2N - 2$ basamaklarıyla da işler. Böylece $\Sigma_N$, her aşamada $2N - 1$ eşit aralıktan $N$ tanesi tutularak Cantor kümesi gibi kurulmuş, $[0, 1]$ aralığının bir alt kümesine homeomorftur. Brouwer'in bir teoremi, tümüyle bağlantısız olan ve yalıtılmış noktası bulunmayan her kompakt metrik uzayın Cantor kümesine homeomorf olduğunu söyler. Yani her $\Sigma_N$, $C$'nin bir kopyasıdır. $N = 4$ için doğrudan bir homeomorfizma, her sembolü iki ikili basamakla yazar (@exr:symb-distance).

::: check chk:symb-sequences
1. $\Sigma_2$ içinde, ikisi de $4$ numaralı yerden itibaren $0$ olan $s = 0101\,0000\ldots$ ve $t = 0110\,0000\ldots$ için $d(s, t)$ değerini bulun.
2. $s = 1011\ldots$ merkezli $\frac14$ yarıçaplı yuvarı, $3$ uzunluğundaki hangi silindir içerir?
3. $s_0 = s_1$ olan dizilerin kümesinin $\Sigma_2$ içinde hem açık hem kapalı olduğunu gösterin.
:::

---
title: Whitney genişleme teoremi
source: content/N20-geometric-measure-theory/02-lipschitz-functions/05-lipf-whitney.md
source_hash: "965c5bd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi genişlemenin sürekli bir türevi olsun istiyoruz. $f$'yi kapalı bir $F \subset \mathbb{R}^n$ kümesi üzerinde biliyorsunuz ve $F$'nin her noktasında türevin ne olması gerektiğini biliyorsunuz. Veriler $C^1$ sınıfından bir fonksiyondan geliyorsa hangi koşulu sağlar? Bu koşul yeterli midir?

$\mathbb{R}^n \setminus F$ açık kümesini, $F$'nin yakınında küçülen küplere böleriz. Her küpte $F$'nin uzakta olmayan bir noktasının verilerini kullanırız, sonra yapıştırırız.

## Sınırın yakınında küçülen küpler

Kapalı bir dyadik küp, $j \in \mathbb{Z}$ ve $m \in \mathbb{Z}^n$ olmak üzere $2^{-j}(m + [0, 1]^n)$ kümesidir. Kenarı $2^{-j}$, çapı $\sqrt n \, 2^{-j}$'dir. Böyle iki küpün ortak bir iç noktası varsa biri öbürünü içerir. Bir $Q$ küpü için $Q^*$, merkezi aynı ve kenarı $\frac54$ katı olan küp olsun.

::: lemma lem:lipf-whitney-cubes (Doğru büyüklükte küplerle bir örtü)
$U \subset \mathbb{R}^n$ açık, $\varnothing \ne U \ne \mathbb{R}^n$ ve $F = \mathbb{R}^n \setminus U$ olsun. $d(Q, F)$, $Q$'nun bir noktasının $F$'ye en küçük uzaklığı olsun. $\mathcal{W}$, aşağıdaki koşulu sağlayan kapalı dyadik $Q$ küpleri arasındaki maksimal küplerin ailesi olsun:
$$ \operatorname{diam} Q \le d(Q, F) . $$ {#eq:lipf-whitney-size}

1. $\mathcal{W}$ ailesindeki küplerin içleri ayrıktır, birleşimleri $U$'dur ve $d(Q, F) < 4 \operatorname{diam} Q$ olur.
2. $\mathcal{W}$ ailesinden iki küpün ortak bir noktası varsa, kenarlarının oranı $\frac14$ ile $4$ arasındadır.
3. $Q \in \mathcal{W}$ ve $x \in Q^*$ için $\frac78 \operatorname{diam} Q \le d(x, F) \le \frac{41}{8} \operatorname{diam} Q$ olur. Özel olarak $Q^* \subset U$ olur. $p_Q$, $F$'nin $Q$'ya en yakın bir noktası ise $|x - p_Q| \le 6 \, d(x, F)$ olur.
4. $U$'nun her noktası, $Q \in \mathcal{W}$ olmak üzere $Q^*$ küplerinin en çok $3 \cdot 2^n$ tanesindedir.
:::

::: proof
*Madde 1.* $x \in U$ olsun. $x$'i içeren ve $\operatorname{diam} Q \le \frac12 d(x, F)$ olan bir dyadik $Q$ küpü $d(Q, F) \ge d(x, F) - \operatorname{diam} Q \ge \operatorname{diam} Q$ eşitsizliğini sağlar. Demek ki $x$, @eq:lipf-whitney-size koşulunu sağlayan bir küptedir. $Q$'yu içeren dyadik küpler bir zincir oluşturur ve bunlardan @eq:lipf-whitney-size koşulunu sağlayanların çapı en çok $d(x, F)$'dir. O hâlde bunlardan biri maksimaldir. Maksimal küplerin birleşimi $U$'dur, çünkü @eq:lipf-whitney-size koşulunu sağlayan her küp $U$'nun içindedir. İki maksimal küp birbirini içermez, bu yüzden içleri ayrıktır.

$Q \in \mathcal{W}$ olsun ve $P$, $Q$'yu içeren, kenarı iki katı olan dyadik küp olsun. $P$ küpü @eq:lipf-whitney-size koşulunu sağlamaz, bu yüzden $d(P, F) < \operatorname{diam} P$ olur. Buradan $d(Q, F) \le \operatorname{diam} P + d(P, F) < 2 \operatorname{diam} P = 4 \operatorname{diam} Q$ elde edilir.

*Madde 2.* $x \in Q$ için şu eşitsizlikler geçerlidir:
$$ \operatorname{diam} Q \le d(Q, F) \le d(x, F) \le \operatorname{diam} Q + d(Q, F) < 5 \operatorname{diam} Q . $$ {#eq:lipf-whitney-distance}
$x$ aynı zamanda $Q'$ küpündeyse $\operatorname{diam} Q' \le d(x, F) < 5 \operatorname{diam} Q$ olur. Kenarların oranı $2$'nin bir kuvvetidir ve $5$'ten küçüktür, bu yüzden en çok $4$'tür. $Q$ ile $Q'$ yer değiştirdiğinde de aynısı geçerlidir.

*Madde 3.* Bir $x \in Q^*$ noktasının en az bir $y \in Q$ noktasına uzaklığı en çok $\frac18 \operatorname{diam} Q$'dur, çünkü $Q^*$ her koordinatta, her iki uçta, $Q$'dan kenarın $\frac18$'i kadar geniştir. Şimdi $y$ için @eq:lipf-whitney-distance, $1 - \frac18 = \frac78$ ve $5 + \frac18 = \frac{41}{8}$ ile $d(x, F)$ için sınırları verir. Son olarak şunu elde ederiz:
$$ |x - p_Q| \le \tfrac18 \operatorname{diam} Q + \operatorname{diam} Q + d(Q, F) \le \tfrac{41}{8} \operatorname{diam} Q \le \tfrac{41}{7} \, d(x, F) . $$

*Madde 4.* $x \in Q^*$ olsun. Madde 3 gereğince $Q$'nun çapı $\frac{8}{41} d(x, F)$ ile $\frac87 d(x, F)$ arasındadır. Bu sayıların oranı $\frac{41}{7} < 8$'dir, bu yüzden en çok üç dyadik büyüklük olabilir. Bir $s$ büyüklüğü için, $x$'in her koordinatının $s$'ye bölümü, bir $m$ tam sayısı için $[m - \frac18, \, m + \frac98]$ aralığındadır. Bu, her koordinat için $m$'ye en çok iki seçenek bırakır, dolayısıyla en çok $2^n$ küp vardır.
:::

$\mathcal{W}$ ailesindeki küplere $U$'nun **Whitney küpleri** (Whitney cubes) denir. İki olgu önemlidir: bir küpün büyüklüğü $F$'ye uzaklığıyla karşılaştırılabilirdir ve bir noktada yalnızca sınırlı sayıda büyütülmüş küp buluşur.

::: example ex:lipf-point-cubes (Düzlemde bir noktanın tümleyeni)
$F = \{0\} \subset \mathbb{R}^2$ olsun. Birinci bölgedeki kenarı $1$ olan kareler, $m, l \ge 0$ tam sayılar olmak üzere $[m, m + 1] \times [l, l + 1]$ kareleridir. $0$'a uzaklık $\sqrt{m^2 + l^2}$'dir, bu yüzden @eq:lipf-whitney-size koşulu $m^2 + l^2 \ge 2$ demektir. Bir kare, onu içeren kenarı $2$ olan kare bu koşulu sağlamıyorsa maksimaldir. Kenarı $2$ olan karelerden koşulu sağlamayanlar $0$'a en yakın üç karedir; indisleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$'dir. Bunlar kenarı $1$ olan $12$ kareden oluşur ve bu karelerden üçü de koşulu sağlamaz. Böylece bu bölgede $9$, düzlemde $36$ kare kalır.

Her şeyi $2$ ile çarparsak resim değişmez. Demek ki $j \in \mathbb{Z}$ olmak üzere her $2^{-j}$ kenarı için $36$ kare vardır. @fig:lipf-whitney-cubes bu kareleri ve bir diskin çevresindeki kareleri gösteriyor.
:::

::: figure fig:lipf-whitney-cubes {fig=n20-lipf-whitney-cubes width=0.95}
Düzlemde Whitney küpleri. (a) Bir noktanın tümleyeni için: kenarları $1$, $\frac12$, $\frac14$ ve böyle devam eden kareler; kenarı $\frac12$ olan $36$ kare boyalıdır. (b) Kapalı bir diskin (gri) tümleyeni için, $\frac{1}{32}$ kenarına kadar. Kareler diske yaklaştıkça küçülür.
:::

Küplerden, $U$'da pürüzsüz olan ve toplamları $1$ eden fonksiyonlar elde ederiz. $\psi \ge 0$, $\mathbb{R}^n$ üzerinde pürüzsüz bir fonksiyon olsun; $[-\frac12, \frac12]^n$ üzerinde $\psi = 1$ ve $[-\frac58, \frac58]^n$ dışında $\psi = 0$ olsun. Merkezi $c$ ve kenarı $s$ olan $Q \in \mathcal{W}$ için $\psi_Q(x) = \psi \big( \frac{x - c}{s} \big)$ olsun ve şunu tanımlayalım:
$$ \varphi_Q = \frac{\psi_Q}{\sum_{Q' \in \mathcal{W}} \psi_{Q'}} . $$ {#eq:lipf-whitney-partition}

::: lemma lem:lipf-partition (Birimin bir ayrışımı)
$\varphi_Q$ fonksiyonları $U$ üzerinde pürüzsüzdür ve $Q^*$ dışında sıfırdır; ayrıca $0 \le \varphi_Q \le 1$ ve $U$ üzerinde $\sum_Q \varphi_Q = 1$ olur. Her $\alpha$ çoklu indisi için, yalnızca $n$ ve $\alpha$'ya bağlı öyle bir $C$ sabiti vardır ki şu geçerlidir:
$$ |\partial^\alpha \varphi_Q(x)| \le C \, d(x, F)^{-|\alpha|} \qquad \text{bütün şu değerler için: } x \in U \text{ ve } Q \in \mathcal{W} . $$ {#eq:lipf-partition-bound}
:::

::: proof
$x_0 \in U$ ve $\delta = d(x_0, F)$ olsun. $Q^*$, $B(x_0, \frac\delta2)$ yuvarıyla kesişiyorsa, son lemmanın 3. maddesi gereğince $Q$'nun kenarı $\delta$ ve $n$'ye bağlı iki pozitif sayı arasındadır. Bu büyüklükteki dyadik küplerin yalnızca sonlu tanesi $x_0$'ın yakınına gelir. Demek ki @eq:lipf-whitney-partition içindeki toplam $x_0$'ın yakınında sonlu bir toplamdır ve pürüzsüzdür. Toplam en az $1$'dir, çünkü $x_0$ bir $Q$ küpündedir; en çok da $n$'ye bağlı bir sabittir.

$Q^*$ üzerinde $|\partial^\alpha \psi_Q| \le C s^{-|\alpha|}$ ve madde 3 gereğince $\frac1s \le \frac{C}{d(x, F)}$ olur. Madde 4 gereğince toplam, başka bir sabitle aynı sınırları sağlar. Bir bölümün türevleri için kural @eq:lipf-partition-bound eşitsizliğini verir.
:::

## Teorem

$a \in F$ için $L(a)$, $\mathbb{R}^n$'de bir vektör, yani $a$'daki gradyan için aday olsun. $x \in \mathbb{R}^n$ için $P_a(x) = f(a) + L(a) \cdot (x - a)$ olsun.

::: theorem thm:lipf-whitney (C^1 için Whitney teoremi)
$F \subseteq \mathbb{R}^n$ kapalı ve boş olmayan bir küme, $f \colon F \to \mathbb{R}$ ve $L \colon F \to \mathbb{R}^n$ sürekli olsun. Kompakt bir $K \subseteq F$ kümesi ve $t > 0$ için şunu tanımlayalım:
$$ \rho_K(t) = \sup \Big\{ \frac{|f(b) - f(a) - L(a) \cdot (b - a)|}{|b - a|} : a, b \in K , \; 0 < |b - a| \le t \Big\} , $$ {#eq:lipf-whitney-condition}
böyle bir ikili yoksa $\rho_K(t) = 0$ olsun. $F$ üzerinde $g = f$ ve $\nabla g = L$ olan bir $g \in C^1(\mathbb{R}^n)$ fonksiyonu, ancak ve ancak her kompakt $K \subseteq F$ için $t \to 0$ iken $\rho_K(t) \to 0$ ise vardır.
:::

Bu, bir türev için **Whitney genişleme teoremi**dir (Whitney extension theorem). $\mathbb{R}^N$ içine dönüşümler için teoremi her koordinata uygulayın.

::: proof
*Koşul gereklidir.* $g$ teoremdeki gibi olsun, $K \subseteq F$ kompakt olsun ve $H$, $K$'yi içeren kapalı bir yuvar olsun. $a, b \in K$ için $g(b) - g(a) - \nabla g(a) \cdot (b - a) = \int_0^1 \big( \nabla g(a + t(b - a)) - \nabla g(a) \big) \cdot (b - a) \, dt$ olur. $\nabla g$, $H$ üzerinde düzgün sürekli olduğundan, integral en çok $|b - a|$ ile, $|b - a|$ ile birlikte $0$'a giden bir niceliğin çarpımıdır.

*İnşa.* $F = \mathbb{R}^n$ ise koşul, $f$'nin sürekli $L$ gradyanıyla türevlenebilir olduğunu söyler ve $g = f$ olur. Aksi hâlde $U = \mathbb{R}^n \setminus F$ olsun; $Q \in \mathcal{W}$ küpleri, $p_Q \in F$ noktaları ve $\varphi_Q$ fonksiyonları yukarıdaki gibi olsun. $F$ üzerinde $g = f$ olsun ve şunu tanımlayalım:
$$ g(x) = \sum_{Q \in \mathcal{W}} \varphi_Q(x) \, P_{p_Q}(x) , \qquad x \in U . $$ {#eq:lipf-whitney-extension}
O zaman $g$, $U$ üzerinde pürüzsüzdür. $g$'yi bir $a \in F$ noktasının yakınında incelemeliyiz. $K = F \cap \overline{B}(a, 7)$ olsun. $\omega(t)$, $\rho_K(t)$ ile $|L(b) - L(c)|$'nin $|b - c| \le t$ olan $b, c \in K$ üzerinden supremumunun büyük olanı olsun. $\omega$ fonksiyonu azalmayandır ve $t \to 0$ iken $\omega(t) \to 0$ olur, çünkü $L$, $K$ üzerinde düzgün süreklidir.

*Adım 1: birbirine yakın iki polinom.* $b, c \in K$ ve $x \in \mathbb{R}^n$ için $P_b(x) - P_c(x) = \big( f(b) - f(c) - L(c) \cdot (b - c) \big) + \big( L(b) - L(c) \big) \cdot (x - b)$ olur ve buradan şu elde edilir:
$$ |P_b(x) - P_c(x)| \le \omega(|b - c|) \, \big( |b - c| + |x - b| \big) . $$ {#eq:lipf-whitney-polynomials}

*Adım 2: $g$, $a$'da $L(a)$ gradyanıyla türevlenebilirdir.* $|x - a| \le 1$ olan bir $x \in U$ alalım ve $\varphi_Q(x) \ne 0$ olsun. O zaman $x \in Q^*$ ve $|x - p_Q| \le 6 \, d(x, F) \le 6|x - a|$ olur. Demek ki $|p_Q - a| \le 7|x - a| \le 7$ ve $p_Q \in K$ olur. @eq:lipf-whitney-polynomials eşitsizliği, $b = p_Q$ ve $c = a$ ile şunu verir:
$$ |P_{p_Q}(x) - P_a(x)| \le 13 \, \omega(7|x - a|) \, |x - a| . $$
$\sum_Q \varphi_Q(x) = 1$ olduğundan bu eşitsizliklerin ortalaması şudur:
$$ |g(x) - P_a(x)| \le 13 \, \omega(7|x - a|) \, |x - a| . $$ {#eq:lipf-whitney-value}
$|x - a| \le 1$ olan $x \in F$ için de bu, $\rho_K$'nin tanımı gereğince geçerlidir. Demek ki $g$, $a$'da türevlenebilirdir ve $\nabla g(a) = L(a)$ olur.

*Adım 3: $\nabla g$, $a$'da süreklidir.* $a$'nın yakınındaki $x \in F$ için $|\nabla g(x) - L(a)| = |L(x) - L(a)| \le \omega(|x - a|)$ olur. $|x - a| \le 1$ olan bir $x \in U$ alalım ve $b \in F$, $x$'e en yakın bir nokta olsun. O zaman $|x - b| = d(x, F) \le |x - a|$ ve $|b - a| \le 2|x - a|$ olur, bu yüzden $b \in K$ olur. $\sum_Q \nabla \varphi_Q(x) = 0$ olduğundan ikinci toplamda $P_b(x)$'i çıkarabiliriz:
$$ \nabla g(x) = \sum_Q \varphi_Q(x) \, L(p_Q) + \sum_Q \big( P_{p_Q}(x) - P_b(x) \big) \nabla \varphi_Q(x) . $$ {#eq:lipf-whitney-gradient}
Birinci toplamda $|L(p_Q) - L(a)| \le \omega(7|x - a|)$ olur. İkinci toplamda $|p_Q - b| \le 7 \, d(x, F)$ olur, bu yüzden @eq:lipf-whitney-polynomials eşitsizliği $|P_{p_Q}(x) - P_b(x)| \le 13 \, \omega(7|x - a|) \, d(x, F)$ verir. @eq:lipf-partition-bound gereğince $|\nabla \varphi_Q(x)| \le \frac{C}{d(x, F)}$ olur. Uzaklığın iki kuvveti sadeleşir ve en çok $3 \cdot 2^n$ terim $0$'dan farklıdır. Böylece şu elde edilir:
$$ |\nabla g(x) - L(a)| \le C' \, \omega(7|x - a|) $$
Burada $C'$ yalnızca $n$'ye bağlı bir sabittir. $x \to a$ iken sağ taraf $0$'a gider.

Demek ki $\nabla g$ her yerde vardır ve $F$ üzerinde ve $U$ açık kümesi üzerinde süreklidir.
:::

Adım 3'te önemli olan, küplerin büyüklüğüdür: $\varphi_Q$'nun türevi $\frac{1}{d(x, F)}$ büyüklüğündedir ve polinomların farkı $d(x, F)$'den küçüktür.

## Koşul ne söyler

::: example ex:lipf-cantor (Türevi sıfır olan kesin artan bir fonksiyon)
$F \subset [0, 1]$, [[cantor-set|Cantor kümesi]], yani basamakları $a_j \in \{0, 2\}$ olan $\sum_j a_j 3^{-j}$ sayılarının kümesi olsun. Şunu tanımlayalım:
$$ f \Big( \sum_{j=1}^{\infty} a_j 3^{-j} \Big) = \sum_{j=1}^{\infty} a_j 9^{-j} , \qquad L = 0 . $$
$F$'de $x \ne y$ olsun ve $k$, basamaklarının farklı olduğu ilk indis olsun. O zaman $|x - y| \ge 2 \cdot 3^{-k} - \sum_{j > k} 2 \cdot 3^{-j} = 3^{-k}$ olur ve şu geçerlidir:
$$ |f(x) - f(y)| \le \sum_{j \ge k} 2 \cdot 9^{-j} = \tfrac94 \cdot 9^{-k} \le \tfrac94 |x - y|^2 . $$ {#eq:lipf-cantor}
Demek ki $\rho_F(t) \le \frac94 t$ olur ve Whitney koşulu $0$ türeviyle sağlanır. $F$ üzerinde $g = f$ ve $g' = 0$ olan bir $g \in C^1(\mathbb{R})$ fonksiyonu vardır.

Ama $f$, $F$'nin iki noktalı hiçbir parçası üzerinde sabit değildir. $x < y$ ise $y$'nin $k$ indisindeki basamağı $2$, $x$'inki $0$'dır ve $f(y) - f(x) \ge 2 \cdot 9^{-k} - \sum_{j > k} 2 \cdot 9^{-j} = \tfrac74 \cdot 9^{-k} > 0$ olur. Demek ki $F$ üzerinde $g' = 0$ olduğu hâlde $g(0) = 0$ ve $g(1) = \frac14$ olur.
:::

Kalan, birbirine yakın bütün nokta ikilileri için küçük olmalıdır. Her sabit $a \in F$ noktasında $b \to a$ iken $\frac{f(b) - f(a) - L(a) \cdot (b - a)}{|b - a|} \to 0$ olması yetmez. @exr:lipf-sequence, farkı bir nokta dizisi üzerinde gösterir.

::: check chk:lipf-whitney
1. $(0, \infty) \subset \mathbb{R}$ yarı doğrusunun Whitney küpleri hangi küplerdir?
2. @thm:lipf-whitney için verilen ispat, $\varphi_Q$ fonksiyonlarının desteklerinin $Q^*$ küplerinin içinde olduğunu nerede kullanır?
3. $F$ sonlu bir küme olsun. Hangi $f$ ve $L$ verileri koşulu sağlar?
:::

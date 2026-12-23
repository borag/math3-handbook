---
title: Doğrusal değişken değiştirmeler
source: content/N2-multivariable-calculus/11-change-of-variables/01-cov-linear.md
source_hash: "afa27af4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, bir kare $A$ matrisinin hacimleri $|\det A|$ ile çarptığını gösterdi (@thm:det-volume). Orada ispat kutular için kesindi. Başka kümeler için küçük küplerden oluşan ızgaralarla bir argüman verdi ve son adımı sonraki bir cilde bıraktı. Bölüm 10'daki integralle bu adımı her Jordan ölçülebilir küme için kesin hâle getirebiliriz. Sonra hacimlerden integrallere geçeriz: doğrusal bir değişken değiştirme bir integrali $|\det A|$ ile çarpar.

## İnce kümelerin görüntüleri

İlk soru, $A(D)$ kümesinin bir hacmi olup olmadığıdır. Bunun için sınırının içeriği sıfır olmalıdır. Sonraki lemma, uzaklıkları çok fazla germeyen dönüşümlerin içeriği sıfır olan kümeleri ince tuttuğunu gösterir.

::: lemma lem:cov-lipschitz-content-zero (İçeriği sıfır olan kümelerin görüntüleri) {lean="none: the proof needs a cover of a set of content zero by small cubes, and it is long"}
1. $Z \subseteq \mathbb{R}^n$ içeriği sıfır olan bir küme olsun ve $\mathbf{g} \colon Z \to \mathbb{R}^n$ dönüşümü, $Z$ içindeki bütün $\mathbf{x}, \mathbf{y}$ için $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ koşulunu sağlasın. O zaman $\mathbf{g}(Z)$ kümesinin içeriği sıfırdır.
2. $U \subseteq \mathbb{R}^n$ açık bir küme olsun, $\mathbf{g} \colon U \to \mathbb{R}^n$ dönüşümü $C^1$ sınıfından olsun ve $Z$, kapanışı $U$'nun kompakt bir alt kümesi olan, içeriği sıfır bir küme olsun. O zaman $\mathbf{g}(Z)$ kümesinin içeriği sıfırdır.
:::

Madde 1'deki koşul, N1'deki gibi (@def:lipschitz) $L$ sabitli bir [[lipschitz-condition|Lipschitz koşulu]]dur; burada aynı boyutlu uzaylar arasındaki bir dönüşüm için kullanılıyor.

::: proof
1. $\varepsilon > 0$ olsun ve $Z$ kümesini toplam hacmi $\varepsilon$'dan küçük olan $B_1, \dots, B_k$ kutularıyla örtün. Önce kutuları küplerle değiştiririz. $s > 0$ küçük olsun ve $\mathbb{R}^n$ uzayını kenarı $s$ olan kapalı küplerden bir ızgaraya bölün. Kenarları $h_1, \dots, h_n$ olan bir kutu, ızgaranın en çok $(h_1/s + 2) \cdots (h_n/s + 2)$ küpüyle kesişir. Bu küplerin toplam hacmi en çok $(h_1 + 2s) \cdots (h_n + 2s)$'dir. $s \to 0$ iken bu sayı $h_1 \cdots h_n$'e yaklaşır. Böylece yeterince küçük $s$ için, $B_j$ kutularıyla kesişen ızgara küpleri $Z$'yi örter ve toplam hacimleri $2\varepsilon$'dan küçüktür. Bu küpler $C_1, \dots, C_m$ olsun, yani $m s^n < 2\varepsilon$.

Bir $C_i$ küpünün iki noktasının uzaklığı en çok köşegenin uzunluğu olan $\sqrt{n} \, s$'dir. $Z \cap C_i$ kümesi boş değilse bu kümeden bir $\mathbf{z}_i$ noktası seçin. $\mathbf{g}(Z \cap C_i)$ kümesinin her noktasının $\mathbf{g}(\mathbf{z}_i)$'ye uzaklığı en çok $L \sqrt{n} \, s$'dir. Bu yüzden her nokta, merkezi $\mathbf{g}(\mathbf{z}_i)$ ve kenarı $2L\sqrt{n} \, s$ olan küpte yer alır. Bu $m$ küp $\mathbf{g}(Z)$'yi örter ve toplam hacimleri için şu geçerlidir:
$$ m \, (2 L \sqrt{n})^n s^n < (2 L \sqrt{n})^n \cdot 2\varepsilon . $$
$(2L\sqrt{n})^n$ sabiti $\varepsilon$'a bağlı değildir, bu yüzden $\mathbf{g}(Z)$ kümesinin içeriği sıfırdır.

2. $K$, $Z$'nin kapanışı olsun. $U$ açık olduğundan, $K$'nin her noktası $U$ içinde kalan bir kapalı küpün merkezidir. Bu küplerin iç kısımları kompakt $K$ kümesini örter, bu yüzden bunların sonlu sayıda olanı da $K$'yi örter. Bunlar $Q_1, \dots, Q_k$ küplerinin iç kısımları olsun. $\mathbf{g}$'nin kısmi türevleri kompakt $Q_j$ küpünde süreklidir, bu yüzden $D\mathbf{g}$'nin operatör normu (@def:operator-norm) orada bir $M_j$ sayısıyla sınırlıdır. Küp dışbükeydir, bu yüzden ortalama değer eşitsizliği (@thm:mean-value-inequality), $Q_j$ içindeki $\mathbf{x}, \mathbf{y}$ için $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le M_j \lVert \mathbf{x} - \mathbf{y} \rVert$ verir. Madde 1 gereğince her $\mathbf{g}(Z \cap Q_j)$ kümesinin içeriği sıfırdır ve $\mathbf{g}(Z)$ bunların birleşimidir.
:::

Doğrusal bir dönüşüm, madde 1'in koşulunu operatör normu olan $L = \lVert A \rVert$ ile sağlar, çünkü $\lVert A\mathbf{x} - A\mathbf{y} \rVert \le \lVert A \rVert \lVert \mathbf{x} - \mathbf{y} \rVert$. Tersinir bir matris, $\mathbb{R}^n$'den kendisine, tersi de sürekli olan sürekli bir birebir örten dönüşümdür. Bu yüzden iç noktaları iç noktalara, sınır noktalarını sınır noktalarına götürür: $\partial \big( A(D) \big) = A(\partial D)$. Dolayısıyla Jordan ölçülebilir bir kümenin tersinir bir matris altındaki görüntüsü Jordan ölçülebilirdir.

## Hacimler

::: theorem thm:linear-change-volume (Doğrusal değişken değiştirme)
$A$ tersinir bir $n \times n$ matris olsun ve $D \subseteq \mathbb{R}^n$ Jordan ölçülebilir olsun. O zaman $A(D)$ Jordan ölçülebilirdir ve şu eşitlik geçerlidir:
$$ v\big( A(D) \big) = |\det A| \, v(D) . $$ {#eq:cov-linear-volume}
$f$, $A(D)$ üzerinde sınırlı ve sürekli ise şu eşitlik geçerlidir:
$$ \int_{A(D)} f = |\det A| \int_D f \circ A . $$ {#eq:cov-linear-integral}
:::

::: lean thm:linear-change-volume
:::

@fig:cov-det-volume düzlemdeki resmi gösteriyor. Birim karelerden oluşan ızgara, eş paralelkenarlardan oluşan bir ızgaraya gider ve her birinin alanı $|\det A|$'dır. Çok sayıda küçük kareden oluşan bir küme, o kadar çok küçük paralelkenardan oluşan bir kümeye gider.

::: figure fig:cov-det-volume {fig=n2-det-volume width=0.85}
$\det A = 2.5$ olan $A = \begin{bmatrix} 2 & 1 \\ 0.5 & 1.5 \end{bmatrix}$ matrisi. (a) Boyalı birim kare ve kenarı $\frac14$ olan karelerden oluşan bir ızgara. (b) Görüntüleri. Birim kare, $A\mathbf{e}_1 = (2, 0.5)$ ve $A\mathbf{e}_2 = (1, 1.5)$ sütunları üzerindeki, alanı 2.5 olan paralelkenara gider. Her küçük kare, alanı $2.5/16$ olan küçük bir paralelkenara gider.
:::

::: proof
$A(D)$ kümesinin Jordan ölçülebilir olduğunu gördük. Hacim formülünün ispatı üç adımdan oluşur.

*Adım 1: bir elemanter matris ve bir kutu.* $E$ bir elemanter matris ve $Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ bir kutu olsun. $E$ iki koordinatın yerini değiştiriyorsa, $E(Q)$ kenarları aynı ama başka sırada olan bir kutudur. $E$, $i$. koordinatı $c \ne 0$ ile çarpıyorsa, $E(Q)$, $i$. kenarının uzunluğu $|c|$ katına çıkmış bir kutudur. İki durumda da $v(E(Q)) = |\det E| \, v(Q)$ olur. $E$, $i$. koordinata $c x_j$ ekleyen kayma olsun ($j \ne i$); böylece $\det E = 1$ olur. Bir $\mathbf{y}$ noktası, $i$ dışındaki koordinatları kendi aralıklarında kalıyorsa ve şu koşul sağlanıyorsa $E(Q)$ içindedir:
$$ a_i + c \, y_j \le y_i \le b_i + c \, y_j . $$
$\mathbf{y} = (\mathbf{y}', y_i)$ yazın. Burada $\mathbf{y}'$ diğer koordinatları sıralar. $Q'$, diğer kenarların kutusu olsun. $\mathbf{y}'$ sabit olsun. $\mathbf{y}$ noktasını $E(Q)$ içinde tutan $y_i$ değerleri, $\mathbf{y}'$, $Q'$ içindeyse uzunluğu $b_i - a_i$ olan bir aralık oluşturur. $\mathbf{y}'$, $Q'$ içinde değilse hiç değer yoktur. Fubini teoremi (@thm:fubini-box), $E(Q)$ üzerinde 1, başka yerde 0 olan fonksiyona uygulanırsa (bu fonksiyon büyük bir kutu üzerinde integrallenebilirdir, çünkü $E(Q)$ Jordan ölçülebilirdir) şunu verir:
$$ v\big( E(Q) \big) = \int_{Q'} (b_i - a_i) \, d\mathbf{y}' = v(Q) . $$
@fig:cov-shear bunu $n = 2$ için gösteriyor: kayma her yatay dilimi kendi boyunca kaydırır ve uzunluğunu değiştirmez.

*Adım 2: bir elemanter matris ve Jordan ölçülebilir bir küme.* $Q$, $D$'yi içeren bir kutu ve $P$, $Q$'nun bir bölüntüsü olsun. $S_1$, $P$'nin $D$ içinde kalan alt kutularının birleşimi, $S_2$ ise $D$ ile kesişen alt kutuların birleşimi olsun. O zaman $S_1 \subseteq D \subseteq S_2$ olur, yani $E(S_1) \subseteq E(D) \subseteq E(S_2)$. İki alt kutu içeriği sıfır olan bir kümede kesişir; @lem:cov-lipschitz-content-zero gereğince görüntüleri de öyle. Bu yüzden @prop:volume-additive ve Adım 1 şunu verir:
$$ |\det E| \sum_{R \subseteq D} v(R) \le v\big( E(D) \big) \le |\det E| \sum_{R \cap D \ne \emptyset} v(R) . $$
$\mathbf{1}_D$, $D$ üzerinde 1, $Q \setminus D$ üzerinde 0 olan fonksiyon olsun. Soldaki toplam $L(\mathbf{1}_D, P)$ alt toplamıdır, çünkü ancak ve ancak $R$, $D$ içinde ise $m_R(\mathbf{1}_D) = 1$ olur. Sağdaki toplam $U(\mathbf{1}_D, P)$ üst toplamıdır, çünkü ancak ve ancak $R$, $D$ ile kesişiyorsa $M_R(\mathbf{1}_D) = 1$ olur. $\mathbf{1}_D$ fonksiyonu integrallenebilirdir ve integrali $v(D)$'dir (@prop:mult-continuous-region). Bu yüzden @prop:mult-riemann-criterion gereğince iki toplamın da $v(D)$'ye istediğimiz kadar yakın olduğu bölüntüler vardır. Dolayısıyla $v(E(D)) = |\det E| \, v(D)$ olur.

*Adım 3: herhangi bir tersinir matris.* A1'deki gibi $A$'yı elemanter matrislerin bir çarpımı olarak yazın: $A = E_1 E_2 \cdots E_k$. O zaman $A(D) = E_1(E_2(\cdots E_k(D)))$ olur, her adım Jordan ölçülebilir bir kümeyi Jordan ölçülebilir bir kümeye götürür ve her adım hacmi $|\det E_j|$ ile çarpar. Bu sayıların çarpımı $|\det A|$'dır, çünkü bir çarpımın determinantı determinantların çarpımıdır.

İntegral için $g = f \circ A$ olsun. Bu fonksiyon $D$ üzerinde sınırlı ve süreklidir. $Q$ ve $P$ Adım 2'deki gibi olsun. $g_D$, $D$ üzerinde $g$, $Q \setminus D$ üzerinde 0 olsun. $f_{A(D)}$ de $A(D)$ üzerinde $f$, başka yerde 0 olsun. $f_{A(D)}$'nin $A(R)$ üzerindeki değerleri $g_D$'nin $R$ üzerindeki değerleridir, bu yüzden $m_R(g_D)$ ile $M_R(g_D)$ arasında kalırlar. $A(R)$ kümeleri Jordan ölçülebilirdir, $A(Q)$'yu örterler ve herhangi ikisi içeriği sıfır olan bir kümede kesişir. $f_{A(D)}$ fonksiyonu her $A(R)$ üzerinde integrallenebilirdir, çünkü büyük bir kutuda $A(R)$ üzerinde $f_{A(D)}$, başka yerde 0 olan fonksiyon, içeriği sıfır olan $\partial A(D) \cup \partial A(R)$ kümesi dışında süreklidir (@thm:mult-integrable-content-zero). Bu yüzden @prop:volume-additive ve hacim formülü gereğince şu geçerlidir:
$$ |\det A| \, L(g_D, P) \le \sum_R \int_{A(R)} f_{A(D)} = \int_{A(D)} f \le |\det A| \, U(g_D, P) . $$
Burada ayrıca $f_{A(D)}$, $A(D)$ dışında 0 olduğundan, $A(Q)$ üzerindeki integralinin $A(D)$ üzerindeki $f$ integraline eşit olduğunu kullandık. $g_D$ fonksiyonu $Q$ üzerinde integrallenebilirdir (@prop:mult-continuous-region). Bu yüzden uygun bir $P$ için iki sınır da $|\det A| \int_Q g_D = |\det A| \int_D g$ değerine istediğimiz kadar yakındır.
:::

::: figure fig:cov-shear {fig=n2-shear width=0.85}
Kayma alanı korur. (a) Yatay dilimlere kesilmiş bir dikdörtgen. (b) $(x, y) \mapsto (x + 0.8 y, \, y)$ altındaki görüntüsü. Her dilim kendi boyunca $0.8 y$ kayar ve uzunluğunu korur. Bu yüzden Fubini teoremine göre paralelkenarın ve dikdörtgenin alanları aynıdır.
:::

$A$ tersinir değilse, $A(D)$ daha küçük boyutlu bir $W$ alt uzayında yer alır. Tersinir bir $B$ matrisi $W$'yi $x_n = 0$ hiperdüzleminin içine götürür ve bu hiperdüzlemin sınırlı bir parçası tek bir ince kutuda yer alır, bu yüzden içeriği sıfırdır. $B^{-1}$ için uygulanan @lem:cov-lipschitz-content-zero gereğince $A(D)$ kümesinin içeriği sıfırdır ve @eq:cov-linear-volume, iki tarafı da 0 olarak sağlanır.

## Örnekler

::: example ex:cov-ellipse (Bir elipsin alanı)
$a, b > 0$ olsun. $E = \{ (x, y) : x^2/a^2 + y^2/b^2 \le 1 \}$ elipsi, birim diskin $A = \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix}$ matrisi altındaki görüntüsüdür: $(u, v)$ noktası $(au, bv)$ noktasına gider ve ancak ve ancak $(au)^2/a^2 + (bv)^2/b^2 \le 1$ ise $u^2 + v^2 \le 1$ olur. Birim diskin alanı $\pi$'dir, bu yüzden @eq:cov-linear-volume gereğince elipsin alanı $ab\pi$'dir. Köşegen bir $3 \times 3$ matrisle aynı argüman, yarı eksenleri $a$, $b$ ve $c$ olan elipsoidin hacmi olarak $\frac43 \pi abc$ verir. Bunun için birim yuvarın $\frac43 \pi$ hacmini bilmemiz gerekir; bu hacmi @sec:cov-spherical kısmında hesaplıyoruz.
:::

Uygulamada yeni değişkenleri çoğu zaman eskilerin fonksiyonları olarak biliriz: $\mathbf{u} = B\mathbf{x}$. O zaman $A = B^{-1}$ ile $\mathbf{x} = A\mathbf{u}$ olur ve $|\det A| = 1/|\det B|$'dir.

::: example ex:cov-parallelogram (Bir paralelkenar)
$T$, $x + y = 0$, $x + y = 1$, $x - 2y = 0$ ve $x - 2y = 3$ doğrularıyla sınırlanan paralelkenar olsun. $\iint_T (x + y)^2 \, dA$ integralini hesaplıyoruz. $u = x + y$ ve $v = x - 2y$ yeni değişkenleri $T$'yi $R = [0, 1] \times [0, 3]$ dikdörtgenine dönüştürür. Matris biçiminde $\mathbf{u} = B\mathbf{x}$ olur; burada şunlar geçerlidir:
$$ B = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix}, \qquad \det B = -3 , $$
böylece $A = B^{-1}$ ile $T = A(R)$ ve $|\det A| = \frac13$ olur. İntegrand yeni değişkenlerde $u^2$'dir. @eq:cov-linear-integral gereğince şunu buluruz:
$$ \iint_T (x + y)^2 \, dA = \frac13 \iint_R u^2 \, du \, dv = \frac13 \cdot \frac13 \cdot 3 = \frac13 . $$
Eski değişkenlerde $T$, Bölüm 10'daki iki türden hiçbirine basit bir biçimde uymaz ve integral üç parçaya ayrılmayı gerektirir.
:::

::: pitfall pit:cov-inverse-factor
@eq:cov-linear-integral içindeki çarpan, yeni değişkenlerden eskilere giden $\mathbf{x} = A\mathbf{u}$ dönüşümüne aittir. Değişken değiştirme $\mathbf{u} = B\mathbf{x}$ olarak verildiğinde çarpan $|\det B|$ değil, $1/|\det B|$'dir. Bir kontrol: @ex:cov-parallelogram içindeki yeni $R$ bölgesinin alanı 3'tür ve $T$'nin alanı $v(T) = \frac13 \cdot 3 = 1$'dir. Yanlış çarpanla $v(T)$ 9 çıkardı.
:::

::: check chk:cov-linear
1. $\{ (x, y) : 0 \le x - y \le 2, \ 0 \le x + 3y \le 4 \}$ paralelkenarının alanını bulun.
2. $A$ matrisi düzlemi $\alpha$ açısıyla döndürsün ve $D$ merkezi orijinde olan bir disk olsun. $D$ üzerinde sürekli her $f$ için $\iint_D f(A\mathbf{u}) \, d\mathbf{u} = \iint_D f \, dA$ olduğunu gösterin.
:::

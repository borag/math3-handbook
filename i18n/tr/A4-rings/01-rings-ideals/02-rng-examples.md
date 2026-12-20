---
title: Örnekler
source: content/A4-rings/01-rings-ideals/02-rng-examples.md
source_hash: "cfd404f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:rng-rings içindeki sayı halkaları değişmelidir ve sıfırdan farklı sayıların çarpımı sıfırdan farklıdır. Çoğu halka bu kadar düzenli değildir. Bu kısım, cildin geri kalanında kullanılan örnekleri toplar: matrisler, polinomlar, fonksiyonlar, cebirsel tam sayıların halkaları, kuaterniyonlar ve bir kümenin alt kümeleri.

## Matris halkaları

$R$ değişmeli bir halka olsun ve $n \geq 1$ olsun. Elemanları $R$'de olan $n \times n$ matrislerin $M_n(R)$ kümesi, matrislerin olağan toplamı ve [[matrix-product|çarpımı]] altında bir halkadır:
$$ (A + B)_{ij} = A_{ij} + B_{ij}, \qquad (AB)_{ij} = \sum_{k=1}^{n} A_{ik} B_{kj} . $$
Sıfır, sıfır matristir ve birim eleman $I_n$'dir. A1, gerçek matrisler için birleşme ve dağılma özelliklerini ispatladı (@prop:product-rules) ve bu ispatlar yalnızca elemanların halka aksiyomlarını kullanır. Bu yüzden her $R$ değişmeli halkası üzerinde, örneğin $\mathbb{Z}$ ya da $\mathbb{Z}/n$ üzerinde, geçerlidirler.

$n \geq 2$ için, $R$'de $1 \neq 0$ ise, $M_n(R)$ halkası değişmeli değildir. $E_{ij}$, $(i, j)$ yerinde $1$, başka her yerde $0$ olan matris olsun. O zaman
$$ E_{ij} E_{kl} = \begin{cases} E_{il} & \text{eğer } j = k, \\ 0 & \text{eğer } j \neq k . \end{cases} $$ {#eq:rng-matrix-units}
Yani $E_{12} E_{21} = E_{11}$ ama $E_{21} E_{12} = E_{22}$. Bu kural, sıfırdan farklı matrislerin sıfır olan çarpımlarını da verir, örneğin $E_{12} E_{12} = 0$.

## Polinom halkaları

$R$ değişmeli bir halka olsun. Katsayıları $R$'de olan bir polinom, her $a_i$ elemanı $R$'de olmak üzere $a_0 + a_1 x + \dots + a_m x^m$ biçiminde bir ifadedir. İki polinomun katsayıları aynı olduğunda bu polinomlar eşittir. Bu polinomların $R[x]$ kümesi, olağan toplam ve çarpımla değişmeli bir halkadır:
$$ \Big( \sum_i a_i x^i \Big) \Big( \sum_j b_j x^j \Big) = \sum_k c_k x^k, \qquad c_k = \sum_{i + j = k} a_i b_j . $$ {#eq:rng-poly-product}
A2, bir $F$ cismi için $F[x]$ halkasını kullandı. Burada katsayılar herhangi bir değişmeli halkada olabilir ve yeni şeyler olur. $(\mathbb{Z}/4)[x]$ içinde
$$ (2x + 1)^2 = 4x^2 + 4x + 1 = 1 , $$
yani derecesi 1 olan bir polinomun karesinin derecesi 0'dır ve $2x + 1$ elemanının bir tersi vardır. Bölüm 5 polinom halkalarını ayrıntılı inceler. Bu bölümde yalnızca tanıma ve @eq:rng-poly-product kuralına ihtiyacımız var.

## Fonksiyon halkaları

$X$ bir küme ve $R$ bir halka olsun. $f : X \to R$ fonksiyonları, noktasal işlemlerle bir $R^X$ halkası oluşturur:
$$ (f + g)(x) = f(x) + g(x), \qquad (fg)(x) = f(x)g(x) . $$
Sıfır, sabit $0$ fonksiyonudur ve birim eleman, sabit $1$ fonksiyonudur. Her aksiyom her $x$ noktasında geçerli olduğu için geçerlidir. Bütün gerçek fonksiyonların $\mathbb{R}^{\mathbb{R}}$ halkası bir örnektir. $[0, 1]$ üzerindeki sürekli fonksiyonlar bir $C[0, 1]$ halkası oluşturur, çünkü sürekli fonksiyonların toplamı ve çarpımı süreklidir.

$C[0, 1]$ halkasında, sıfırdan farklı fonksiyonların sıfır olan çarpımları vardır. $f(x) = \max(0, \tfrac12 - x)$ ve $g(x) = \max(0, x - \tfrac12)$ olsun. O zaman $f$ ve $g$ süreklidir ve sıfırdan farklıdır, ayrıca her noktada ikisinden biri $0$'dır. Yani $fg = 0$.

## Gauss tam sayıları ve sayıların başka halkaları

Gauss tam sayıları, $a$ ve $b$ değerleri $\mathbb{Z}$'de olan $a + bi$ karmaşık sayılarıdır. Bunlar $\mathbb{Z}[i]$ halkasını oluşturur. İki Gauss tam sayısının toplamı bir Gauss tam sayısıdır, çarpımı da öyledir:
$$ (a + bi)(c + di) = (ac - bd) + (ad + bc)i . $$
Halka aksiyomları $\mathbb{C}$ içinde geçerli olduğu için burada da geçerlidir. Düzlemde $\mathbb{Z}[i]$, @fig:rng-gaussian-lattice içindeki gibi koordinatları tam sayı olan noktaların kafesidir. $i$ ile çarpma, $a + bi$ sayısını $-b + ai$ sayısına gönderir. Bu, $0$ etrafında çeyrek dönüştür ve kafesi kendi üzerine eşler.

::: figure fig:rng-gaussian-lattice {fig=a4-rng-gaussian-lattice width=0.6}
Düzlemin tam sayı noktalarından oluşan kafes olarak Gauss tam sayıları. Daire içine alınmış dört nokta $1, i, -1, -i$'dir. $z = 2 + i$ noktası çeyrek dönüşle $iz = -1 + 2i$ noktasına gider ve $z, iz, -z, -iz$ noktaları $0$ etrafında bir karenin köşeleridir.
:::

Aynı biçimde, $\mathbb{Z}[\sqrt{2}] = \{a + b\sqrt{2} : a, b \in \mathbb{Z}\}$ kümesi $\mathbb{R}$ içinde bir halkadır, çünkü
$$ (a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} . $$
Bölüm 3 bu $\mathbb{Z}[\sqrt{d}]$ halkalarını ve onların tersinir elemanlarını inceler. Bir olgu şimdiden görülebilir: $(1 + \sqrt{2})(-1 + \sqrt{2}) = 1$, yani $1 + \sqrt{2}$ elemanının $\mathbb{Z}[\sqrt{2}]$ içinde bir tersi vardır.

## Kuaterniyonlar

A3, sekiz kuaterniyonu $\pm 1, \pm i, \pm j, \pm k$ bir grup olarak kullandı (@def:cos-quaternion). Hamilton'ın halkası bunların bütün gerçek birleşimlerini içerir. Kuaterniyonlar şu ifadelerdir:
$$ q = a + bi + cj + dk, \qquad a, b, c, d \in \mathbb{R} , $$
terim terim toplanır ve dağılma özellikleriyle ve şu kurallarla çarpılırlar:
$$ i^2 = j^2 = k^2 = ijk = -1, \qquad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik , $$ {#eq:rng-hamilton-rules}
burada gerçek sayılar $i$, $j$ ve $k$ ile değişmelidir. Bu kümeyi $\mathbb{H}$ ile yazarız.

Birleşme özelliği kurallardan açık değildir. A3 bunu $Q_8$ için $2 \times 2$ karmaşık matrislerle çözdü ve aynı matrisler burada da çözer. $a + bi + cj + dk$ elemanını şuna gönderin:
$$ \begin{bmatrix} a + bi & c + di \\ -c + di & a - bi \end{bmatrix} = \begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}, \qquad z = a + bi, \quad w = c + di . $$
$i$, $j$ ve $k$ elemanlarının görüntüleri, A3'teki $\mathbf{i}$, $\mathbf{j}$ ve $\mathbf{k}$ matrisleridir ve bunlar @eq:rng-hamilton-rules kurallarını sağlar. Bu biçimdeki iki matrisin toplamı ve çarpımı yine bu biçimdedir. Böylece $\mathbb{H}$, toplam ve çarpım altında kapalı olan bir karmaşık matrisler kümesinin bir kopyasıdır ve birleşme ile dağılma özellikleri orada geçerlidir. Demek ki $\mathbb{H}$ bir halkadır ve değişmeli değildir.

$q = a + bi + cj + dk$ için eşlenik $\bar q = a - bi - cj - dk$ elemanıdır. @eq:rng-hamilton-rules ile kısa bir hesap şunu verir:
$$ q \bar q = \bar q q = a^2 + b^2 + c^2 + d^2 . $$ {#eq:rng-quaternion-norm}
Bu, $q$'nun matrisinin determinantıdır, yani $|z|^2 + |w|^2$. Bu bir gerçek sayıdır ve yalnızca $q = 0$ için $0$'dır. Yani her $q \neq 0$ elemanının tersi $q^{-1} = \bar q / (a^2 + b^2 + c^2 + d^2)$ olur. Ayrıntılar @exr:rng-quaternions-division alıştırmasında istenir.

## Bir kümenin alt kümelerinin halkası

$S$ bir küme olsun ve $\mathcal{P}(S)$ onun [[power-set|kuvvet kümesi]] olsun. $A$ ve $B$ alt kümeleri için şunu tanımlayın:
$$ A + B = (A \setminus B) \cup (B \setminus A), \qquad AB = A \cap B . $$
Toplam, simetrik farktır: $A$ ve $B$ kümelerinden yalnızca birinde bulunan elemanlar. Bu işlemlerle $\mathcal{P}(S)$ değişmeli bir halkadır. Sıfırı $\emptyset$'dir, birim elemanı $S$'dir ve $A + A = \emptyset$ olduğu için $-A = A$'dır. Her eleman $A^2 = A$ eşitliğini sağlar. @fig:rng-subset-ring içindeki resim, üç elemanlı bir küme için bu halkayı gösterir.

::: figure fig:rng-subset-ring {fig=a4-rng-subset-ring width=0.95}
$S = \{1, 2, 3\}$ kümesinin alt kümelerinin halkası. Solda: sekiz alt küme, en altta $\emptyset$'den en üstte $S$'ye kadar; her alt kümeden bir eleman fazla olan her alt kümeye bir çizgi var. Ortada: $A$ ve $B$ alt kümeleri; toplamları $A + B$, ikisinden yalnızca birinde bulunan boyalı parçadır. Sağda: çarpımları $AB = A \cap B$, boyalı.
:::

Aksiyomları [[indicator-function|gösterge fonksiyonları]] üzerinden kontrol etmek daha kolaydır. $A$ kümesini, $A$'nın göstergesi olan $\chi_A : S \to \mathbb{Z}/2$ fonksiyonuna gönderin; $s \in A$ olduğunda $\chi_A(s) = 1$'dir. O zaman $\chi_{A + B} = \chi_A + \chi_B$ ve $\chi_{AB} = \chi_A \chi_B$ olur ve bunlar her noktada $2$ modülünde hesaplanır. Yani $\mathcal{P}(S)$, $(\mathbb{Z}/2)^S$ fonksiyon halkasının bir kopyasıdır ve aksiyomlar orada geçerlidir.

## Halkaların çarpımları

$R$ ve $S$ halkaları için $R \times S$ çarpımı, işlemleri her bileşende ayrı ayrı yapılan $(r, s)$ ikililerinin kümesidir:
$$ (r, s) + (r', s') = (r + r', s + s'), \qquad (r, s)(r', s') = (rr', ss') . $$
Sıfırı $(0, 0)$'dır ve birim elemanı $(1, 1)$'dir. $\mathbb{Z} \times \mathbb{Z}$ içinde sıfırdan farklı $(1, 0)$ ve $(0, 1)$ elemanlarının çarpımı $(0, 0)$'dır. Bölüm 7, Çin kalan teoremi ile $\mathbb{Z}/6$ ve $\mathbb{Z}/2 \times \mathbb{Z}/3$ halkalarının aynı halkanın iki biçimi olduğunu gösterir.

::: check chk:rng-examples
1. $\mathbb{Z}[i]$ içinde $(1 + 2i)(3 - i)$ çarpımını ve $\mathbb{Z}[\sqrt{2}]$ içinde $(1 + \sqrt{2})^2$ ifadesini hesaplayın.
2. $\mathbb{H}$ içinde $(1 + i)(1 + j)$ ve $(1 + j)(1 + i)$ çarpımlarını hesaplayın.
3. $\mathcal{P}(\{1, 2, 3\})$ içinde $\{1, 2\} + \{2, 3\}$ ve $\{1, 2\}\{2, 3\}$ değerlerini bulun. Hangi $X$ kümesi $\{1, 2\} + X = \{3\}$ eşitliğini sağlar?
4. $M_2(\mathbb{Z})$ içinde $AB = 0$ ve $BA \neq 0$ olan, sıfır olmayan iki $A$ ve $B$ matrisi bulun.
:::

---
title: Az alanda bir ağaç
source: content/D14-computational-complexity/03-space-complexity/08-spcx-tree.md
source_hash: "0f8c599e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzun bir ifade bir ağaçtır. Değerini bulmak için parçaların değerlerini bulur ve bunları birleştiririz. Bunun için ne kadar bellek gerekir?

::: definition def:spcx-tree-evaluation (Ağaç değerlendirme problemi) {lean="none: Mathlib has no such trees"}
$b, d \geq 1$ ve $h \geq 0$ olsun. Köklü bir ağaç alırız; bu ağaçta kökten başlayan her yolun en çok $h$ ayrıtı vardır ve her $u$ köşesinin sabit bir sırayla $d_u \leq d$ çocuğu $u_1, \dots, u_{d_u}$ vardır. Bir $u$ yaprağının bir $v_u \in \{0, 1\}^b$ *değeri* vardır. Diğer her $u$ köşesinin bir $f_u$ fonksiyonu vardır. Bu fonksiyon $d_u$ tane $b$ uzunluğunda kelimeye bağlıdır ve köşenin değeri şudur:
$$ v_u = f_u(v_{u_1}, \dots, v_{u_{d_u}}) \in \{0, 1\}^b . $$
Kökün değerini soran probleme [[tree-evaluation-problem|**ağaç değerlendirme problemi**]] (tree evaluation problem) denir.
:::

Bir köşenin *adı*, kökten ona giden yoldaki çocukların numaralarının listesidir. Ağaç iki yolla verilebilir. Girdinin bir parçası olabilir: her yaprak için bir kelime ve her $f_u$ fonksiyonu için bir tablo verilir. O zaman makine bu verileri girdi şeridinden okur ve saklamaz. Ya da verileri bir makine hesaplar: $u$'nun adından $d_u$'yu ve $u$ bir yapraksa $u$'nun değerini bulur, addan ve $a_1, \dots, a_{d_u}$ kelimelerinden de $f_u(a_1, \dots, a_{d_u})$ değerini bulur. Birinci durum ikincinin özel bir durumudur.

Alışılmış yöntem ilk çocuğa iner, onun değerini bulur ve saklar, sonra ikinci çocuğa gider ve böyle devam eder. $h$ düzeyin her birinde $d - 1$'e kadar değer bekleyebilir. Bu yüzden $h (d - 1) b$ bite kadar, bir de şu andaki köşenin adı için biraz daha fazla yer gerekir. J. Cook ve I. Mertz, bütün düzeylerin değerlerinin aynı belleği paylaştığı bir yöntem buldu [@cookmertz2024]. O zaman bir düzey yalnızca $O(\log(db))$ bit tutar.

## Kullanımda olan yazmaçlar

$p$ bir asal sayı olsun ve bir yazmaç $\mathbb{F}_p$'nin, yani $p$ modülüne göre sayıların cisminin, bir elemanını tutsun. Bütün yazmaçlarımızın kullanımda olduğunu varsayalım: başka birinin verilerini tutuyorlar. Çalışmamız sırasında onları değiştirebiliriz, ama sonunda her birinde eski içeriği bulunmalıdır. Böyle bir yazmaca, kimyadaki katalizörden esinlenerek, [[catalytic-register|**katalitik yazmaç**]] (catalytic register) deriz; katalizör bir tepkimeye katılır ve sonunda değişmemiş olarak oradadır [@buhrman2014]. Bu ne işe yarar?

Bir köşenin iki çocuğundaki değerlerin $a$ ve $b$, yani iki bit, olduğunu varsayalım. $f(a, b)$'yi bir $Z$ yazmacına eklemek istiyoruz. Diğer iki yazmaç $X$ ve $Y$, bilinmeyen $\tau_1$ ve $\tau_2$ sayılarını tutuyor. $a$'yı $X$'e, $b$'yi $Y$'ye ekleriz. Şimdi bunlar $\tau_1 + a$ ve $\tau_2 + b$ tutar ve $\tau_1$ ile $\tau_2$ olmadan kimse buradan $a$ ve $b$'yi okuyamaz. Sonraki lemma bir yol gösterir. Bunu $p - 1$ kez, her seferinde $\tau_1$ ve $\tau_2$'nin başka bir katıyla yaparız ve bilinmeyen kısımlar birbirini götürür.

::: lemma lem:spcx-dirty-sum (Bilinmeyen kısım yok olur) {lean="none: Mathlib has the sums of the powers in FiniteField.sum_pow_lt_card_sub_one, but not this form for polynomials"}
$p$ bir asal sayı olsun ve $P$, $\mathbb{F}_p$ üzerinde $m$ değişkenli, toplam derecesi $p - 1$'den küçük bir polinom olsun. O zaman bütün $\tau, v \in \mathbb{F}_p^m$ için
$$ \sum_{\lambda = 1}^{p - 1} P(\lambda \tau + v) = -P(v) . $$
:::

::: proof
$\tau$ ve $v$'yi sabit tutalım. $P(\lambda \tau + v)$ değeri $\lambda$'nın derecesi en çok $p - 2$ olan bir polinomudur. Onu $\sum_{i=0}^{p-2} c_i \lambda^i$ biçiminde yazarız. $\lambda = 0$ için $c_0 = P(v)$ olduğunu görürüz. Böylece toplam, $S_i = \sum_{\lambda=1}^{p-1} \lambda^i$ olmak üzere $\sum_i c_i S_i$'dir.

$S_0 = p - 1 = -1$ olur. $1 \leq i \leq p - 2$ olsun. $X^i - 1$ polinomunun $\mathbb{F}_p$ cisminde en çok $i$ kökü vardır ve $0$'dan farklı $p - 1 > i$ eleman vardır. Bu yüzden en az bir $g \neq 0$ için $g^i \neq 1$ olur. $\lambda$, $0$'dan farklı bütün elemanları dolaşırken $g \lambda$ da dolaşır. Bu yüzden $S_i = g^i S_i$ olur ve bu $S_i = 0$ verir. Yalnızca $c_0 S_0 = -P(v)$ terimi kalır.
:::

Bitler için, dört bit ikilisinde $f$ ile aynı değeri alan ve her değişkende derecesi en çok $1$ olan bir polinom her zaman vardır:
$$ f(0,0)(1 - x)(1 - y) + f(0,1)(1 - x)y + f(1,0)x(1 - y) + f(1,1)xy . $$
Toplam derecesi en çok $2$'dir, bu yüzden $p = 5$ asalı yeterince büyüktür.

::: example ex:spcx-registers (Üç yazmaç)
$p = 5$ olsun. Çocukların bitleri $1$ ve $0$'dır ve $f(x, y) = x + y - 2xy$'dir; iki bit farklıysa bu $1$ eder. Yazmaçlar $X = 3$, $Y = 1$ ve $Z = 2$ tutuyor. Her $\lambda = 1, 2, 3, 4$ için $X$ ve $Y$'yi $\lambda$ ile çarpar, bitleri ekler, $f(X, Y)$'yi $Z$'den çıkarır ve geri döneriz. $f(X, Y)$ değerleri $2, 1, 3, 3$'tür ve toplamları $9 = -1$'dir. Böylece $Z$ sırayla $2, 0, 4, 1, 3$ değerlerinden geçer ve sonunda $2 + 1 = 3$ tutar. $X$ ve $Y$ yazmaçları yine $3$ ve $1$ tutar (@fig:spcx-registers).
:::

::: figure fig:spcx-registers {fig=d14-spcx-registers width=0.95}
@ex:spcx-registers içindeki üç yazmaç, $5$ modülüne göre. Her sütun bir andır ve zaman soldan sağa ilerler. Her turda $X$ ve $Y$ değişir ve eski değerlerine döner. Turdan tura yalnızca $Z$ değişir. Boyalı hücreler son adımda yazılmıştır.
:::

Daha büyük bir ağaçta çocukların değerleri elimizde değildir. Ama aynı yöntemle, bir düzey aşağıda, onları $X$ ve $Y$'ye *ekleyebiliriz*. O zaman hedef $X$'tir; diğer iki yazmaç $Y$ ve $Z$ ise kullanımdadır ve değişmemiş olarak geri gelir. Go dilinde:

```go file=examples/D14/space/space.go region=add
// Add adds s times the value of t to the register z, modulo P. The other two
// registers x and y are in use. At the end they have their old values.
func (m *Registers) Add(t *Tree, s, x, y, z int) {
    m.Calls++
    if t.Left == nil {
        m.R[z] = m.mod(m.R[z] + s*t.Bit)
        return
    }
    for l := 1; l < m.P; l++ {
        m.R[x], m.R[y] = m.mod(l*m.R[x]), m.mod(l*m.R[y])
        m.Add(t.Left, 1, y, z, x)
        m.Add(t.Right, 1, x, z, y)
        m.R[z] = m.mod(m.R[z] - s*t.poly(m.R[x], m.R[y]))
        m.Add(t.Right, -1, x, z, y)
        m.Add(t.Left, -1, y, z, x)
        m.R[x], m.R[y] = m.mod(m.inverse(l)*m.R[x]), m.mod(m.inverse(l)*m.R[y])
    }
}
```

Yüksekliği ne olursa olsun, bütün ağaç üç yazmaç kullanır. Her açık düzey yalnızca $\lambda$ sayısına ve döngüdeki yere ihtiyaç duyar. Ama bir iç köşedeki her çağrı, çocukları için $4 \cdot 4 = 16$ çağrı yapar. Bu yüzden yüksekliği $2$ olan dolu bir ağaç $1 + 16 + 16^2 = 273$ çağrı, yüksekliği $3$ olan ise $4369$ çağrı gerektirir.

## Küçük bir asal

Daha büyük $b$ ve $d$ için derece büyür, bu yüzden daha büyük asallara ihtiyacımız vardır.

::: lemma lem:spcx-primes (Birçok küçük asal) {lean="none: Mathlib has the bound for the binomial coefficient in Nat.four_pow_le_two_mul_self_mul_centralBinom, but not this count"}
Her $m \geq 1$ tam sayısı için $2m$'ye kadar en az $\frac{m}{\log(2m)}$ asal sayı vardır.
:::

::: proof
$\binom{2m}{m} = \prod_{i=1}^{m} \frac{m+i}{i}$ binom katsayısına bakın. Her çarpan en az $2$'dir, bu yüzden $\binom{2m}{m} \geq 2^m$ olur.

$q$ bir asal olsun ve $q^e$, $q$'nun $\binom{2m}{m} = \frac{(2m)!}{m! \, m!}$ sayısını bölen en büyük kuvveti olsun. $1, \dots, N$ arasında $q^i$'nin $\lfloor N / q^i \rfloor$ katı vardır. Bu yüzden $q$, $N!$ sayısını tam olarak $\sum_{i \geq 1} \lfloor N/q^i \rfloor$ kez böler ve
$$ e = \sum_{i \geq 1} \Bigl( \Bigl\lfloor \frac{2m}{q^i} \Bigr\rfloor - 2 \Bigl\lfloor \frac{m}{q^i} \Bigr\rfloor \Bigr) . $$
Her terim $0$ ya da $1$'dir ve $q^i > 2m$ ise $0$'dır. Bu yüzden $e$ en çok, $q^i \leq 2m$ koşulunu sağlayan $i \geq 1$ sayılarının sayısı kadardır ve bu $q^e \leq 2m$ verir. $q > 2m$ için $e = 0$ olur.

$\pi$, $2m$'ye kadar olan asalların sayısı olsun. O zaman $2^m \leq \binom{2m}{m} \leq (2m)^{\pi}$ olur. Logaritma almak $m \leq \pi \log(2m)$ verir.
:::

$m = 1000$ için lemma, $1000 / \log 2000 \approx 91.2$ olduğundan, $2000$'e kadar en az $92$ asal olduğunu garanti eder. Gerçekte $303$ tane vardır. Lemma, Bölüm 5 ve 10'da bir kerede birçok asal verir: her $k \geq 1$ ve bütün büyük $n$ için $n^k$ ile $n^{k+2}$ arasında en az $n$ asal vardır. $m = \lfloor \frac12 n^{k+2} \rfloor$ alınınca lemma $n^k + n$'den fazla asal sayar.

## Teorem

Yöntem bütün ağaçlar için işe yarar.

::: theorem thm:spcx-cook-mertz (Cook ve Mertz) {lean="none: Mathlib has no space classes"}
Bir $F$ makinesi, bir ağacın verilerini bir $x$ girdisinden $\sigma$ alanında hesaplasın. Makine, @def:spcx-tree-evaluation içindeki gibi $b$, $h$ ve $d \geq 2$ sayılarını verir. Bir $u$ köşesinin adından $d_u$ sayısını ve $u$ bir yapraksa $u$'nun değerini verir. Addan ve $a_1, \dots, a_{d_u} \in \{0, 1\}^b$ kelimelerinden $f_u(a_1, \dots, a_{d_u})$ kelimesini verir. O zaman deterministik bir makine kökün değerini şu alanda hesaplar:
$$ O(db + h \log(db) + \sigma) . $$
Ağaç, her $f_u$ için bir tabloyla, $N$ uzunluğunda bir girdi olarak verilirse alan $O(db + h \log(db) + \log N)$ olur.
:::

İspat, bütün değerleri $\mathbb{F}_p$ üzerinde vektörler, fonksiyonları da polinomlar olarak yazar. Sonra bir yordam, bir köşenin değerini iki yazmaç bloğundan birine ekler ve öbürünü geri verir.

::: proof
*Adım 1, vektörler.* $a = \lceil \log(db) \rceil$ ve $M = \lceil db / a \rceil$ olsun. $db \geq 2$ olduğundan $a \geq 1$, $M \leq db$ ve $2^a \leq 2db$ olur. $db$ bitlik bir kelimeyi $a$ bitlik $M$ parçaya keseriz; sonuncusu sıfırlarla doldurulur. Her parçayı $H = \{0, 1, \dots, 2^a - 1\}$ içinde bir sayı olarak okuruz. Böylece bir kelime $H^M$ içinde bir vektör olur ve onu $\mathbb{F}_p^M$ içinde bir vektör olarak görürüz. $y \in \{0, 1\}^b$ ve $1 \leq j \leq d$ için $e_j(y) \in H^M$, $b$ bitlik $j$'inci parçasında $y$, diğer bütün yerlerinde sıfırlar bulunan kelimenin vektörü olsun. O zaman $a_1 a_2 \dots a_d$ kelimesinin vektörü $e_1(a_1) + \dots + e_d(a_d)$ toplamıdır, çünkü hiçbir iki terimin aynı yerde $1$'i yoktur.

*Adım 2, polinomlar.* $u$ çocukları olan bir köşe olsun, $1 \leq j \leq d$ ve $1 \leq r \leq M$ olsun. $z \in H^M$ için $a_1, \dots, a_{d_u}$ kelimelerini $z$'nin kelimesinin ilk $d_u$ parçasından alın. $F_{u,j,r}(z)$, $e_j(f_u(a_1, \dots, a_{d_u}))$ vektörünün $r$ numaralı elemanı olsun. $u$'nun $d$'den az çocuğu varsa $z$'nin diğer parçalarının bir etkisi yoktur. Şu polinom
$$ P_{u,j,r}(Z_1, \dots, Z_M) = \sum_{z \in H^M} F_{u,j,r}(z) \prod_{i=1}^{M} \; \prod_{c \in H, \, c \neq z_i} \frac{Z_i - c}{z_i - c} $$
$H^M$ üzerinde $F_{u,j,r}$ ile aynı değerleri alır, çünkü $Z \in H^M$ için çarpım, $z = Z$ ise $1$, değilse $0$'dır. Her değişkende derecesi en çok $2^a - 1$'dir. Bu yüzden toplam derecesi en çok $M (2^a - 1) < 2 (db)^2$ olur.

$p - 1 \geq 2(db)^2$ olan bir $p$ asalına ihtiyacımız var. $K = 2(db)^2 + 1 \geq 9$ olsun. @lem:spcx-primes gereğince, $m = K^2$ alınınca, $2K^2$'ye kadar en az $\frac{K^2}{1 + 2 \log K}$ asal vardır. Bu $K$'den fazladır, çünkü $K \geq 9$ için $1 + 2 \log K < K$ olur. Bu yüzden $K < p \leq 2K^2$ olan bir $p$ asalı vardır. En küçüğünü alırız ve onu $O(\log(db))$ bitlik sayılarla deneme bölmesi yaparak buluruz. Ayrıca $p > 2^a$'dır, bu yüzden $H$ içindeki farklı sayılar $\mathbb{F}_p$ içinde de farklıdır ve kesirler anlamlıdır.

*Adım 3, yordam.* Makinenin her birinde $M$ yazmaç olan iki bloğu $V$ ve $W$ vardır. $s = 1$ ya da $s = -1$ olmak üzere $\operatorname{Add}(u, j, s, V, W)$ yordamının etkisi şudur: $W$'ye $s \, e_j(v_u)$ ekler ve sonunda $V$'de eski içeriği bulunur. $u$ bir yapraksa yordam $W$'ye $s \, e_j(v_u)$ ekler ve $V$'yi kullanmaz. $u$'nun çocukları $u_1, \dots, u_{d_u}$ ise her $\lambda = 1, \dots, p - 1$ için şunları yapar:

- (a) $V$'nin yerine $\lambda V$ koyar;
- (b) $i = 1, \dots, d_u$ için $\operatorname{Add}(u_i, i, 1, W, V)$ çağrısını yapar;
- (c) $r = 1, \dots, M$ için $s \, P_{u,j,r}(V)$ değerini $W_r$ yazmacından çıkarır;
- (d) $i = 1, \dots, d_u$ için $\operatorname{Add}(u_i, i, -1, W, V)$ çağrısını yapar;
- (e) $V$'nin yerine $\lambda^{-1} V$ koyar.

Çağrılarda bloklar rollerini değiştirir: çocuklar $V$'ye ekler ve kullanımda olan blok $W$'dir.

Etkiyi, ağacın $u$'nun altındaki kısmının yüksekliği üzerinden tümevarımla gösterelim. $\tau$, $V$'nin başlangıçtaki içeriği olsun ve $v = \sum_i e_i(v_{u_i})$ çocukların değerlerinin vektörü olsun. (a) ve (b)'den sonra $V$, $\lambda \tau + v$ tutar ve $W$'nin içeriği (b)'den önceki ile aynıdır. (c)'de $V$ bloğu değişmez. (d)'den sonra $\lambda \tau$ tutar ve (e)'den sonra yine $\tau$ tutar. Böylece bütün turlar boyunca $W_r$ yazmacına eklenen şudur:
$$ -s \sum_{\lambda=1}^{p-1} P_{u,j,r}(\lambda \tau + v) = s \, P_{u,j,r}(v) , $$
bu, @lem:spcx-dirty-sum gereğincedir, çünkü derece $p - 1$'den küçüktür. $v \in H^M$ olduğundan bu, istediğimiz gibi, $s$ çarpı $e_j(v_u)$ vektörünün $r$ numaralı elemanıdır.

Makine her iki blokta sıfırlarla başlar ve $\operatorname{Add}(\text{kök}, 1, 1, V, W)$ çağrısını yapar. O zaman $W$, $e_1(v_{\text{kök}})$ tutar ve bunun bitleri cevaptır.

*Adım 4, sayım.* İki blokta, her biri $O(\log p) = O(\log(db))$ bitlik $2M$ yazmaç vardır. $M \leq \frac{db}{a} + 1$ ve $a \geq \log(db)$ olduğundan bu $O(db)$ bittir. Bir yığın, her açık çağrı için $\lambda$ sayısını, çocuğun $i$ numarasını ve (b) ya da (d) için bir işaret tutar. Bu $O(\log p + \log d) = O(\log(db))$ bittir ve en çok $h + 1$ açık çağrı vardır. Diğer bütün veriler yığından elde edilir. $i$ numaraları şu andaki köşenin adını oluşturur, $j$ numarası ve $s$ işareti bir düzey yukarıda durur ve düzey hangi bloğun hedef olduğunu söyler.

(c)'de makine bütün $z \in H^M$ vektörlerini dolaşır; $z$ için $Ma = O(db)$ bit kullanır. Her $z$ için $F$'yi, $u$'nun adıyla ve $z$'nin parçalarıyla, $\sigma$ alanında çağırır. Çarpımlar, toplamlar, $p$ modülüne göre tersler ve sayaçlar $O(\log(db))$ bit gerektirir. Bunların hepsi birlikte $O(db + h \log(db) + \sigma)$ eder. Makine durur, çünkü her döngü sonludur ve derinlik en çok $h$'dir.

Ağaç $N$ uzunluğunda bir girdi olarak verilirse makine, girdiyi gösteren bir işaretçiyle, $u$'nun adını kökten başlayarak izler. Bir bite ya da bir tablonun bir elemanına bakar. Bu, daha önce sayılmış olan ad ve $a_1, \dots, a_{d_u}$ kelimeleri dışında, işaretçiler için $\sigma = O(\log N)$ hücre gerektirir.
:::

Her iç köşesinde $d$ çocuk olan bir ağaçta bir tablonun $2^{db}$ elemanı vardır, bu yüzden $db \leq \log N$ olur. Bütün yaprakların derinliği $h$ ise ayrıca $h \leq \log N$ olur. Bu yüzden büyüklüğü $N$ olan böyle bir ağaç, alışılmış yöntemin $O(\log^2 N)$ alanı yerine $O(\log N \cdot \log \log N)$ alan gerektirir. S. Cook ve başkaları bu problemi, $\mathrm{P}$'de olup $\mathrm{L}$'de olmayan bir küme için aday olarak önermişti [@cook2012]. 24 Aralık 2026'da problemin $\mathrm{L}$'de olup olmadığı bilinmiyordu.

::: check chk:spcx-tree
1. $p = 5$ ve $P(x) = x^3$ alın. @lem:spcx-dirty-sum ifadesini $\tau = 1$ ve $v = 1$ için kontrol edin. $P(x) = x^4$ için, $\tau = 1$ ve $v = 0$ alındığında, neden geçerli değildir?
2. Bir ağaçta $d = 2$ ve $b = 8$. $a$'yı, $M$'yi ve derece için $2(db)^2$ sınırını bulun.
3. Yordam (d)'de neden $s = -1$ ile bir çağrıya ihtiyaç duyar? $V$'nin bir kopyasını saklayabilir miydi?
:::

---
title: "İşaretleme ve Campbell teoremi"
source: content/P4-stochastic-processes/05-poisson-processes/05-ppp-campbell.md
source_hash: "b891011e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir depremin bir anı ve bir büyüklüğü, bir sigortacıya gelen bir hasarın da bir anı ve bir miktarı vardır. Her $X_i$ noktasına, ikinci bir $M$ Polonya uzayında rastgele bir $Y_i$ işareti ekleyin. İşaretin dağılımı, $S$'den $M$'ye bir $K$ olasılık çekirdeği yoluyla (@def:cexp-kernel), noktanın yerine bağlı olabilir.

::: theorem thm:ppp-marking (İşaretleme teoremi) {lean="none: the marking theorem needs the Laplace functional of a Poisson process, which is not in Lean yet"}
$N$, $S$ üzerinde, noktaları $X_i$ ve yoğunluğu $\Lambda$ olan bir Poisson nokta süreci olsun. $\kappa, X_1, X_2, \ldots$ verildiğinde $Y_1, Y_2, \ldots$ işaretlerinin koşullu bağımsız ve $Y_i$'nin dağılımının $K(X_i, \cdot)$ olduğunu varsayın. O zaman $(X_i, Y_i)$ ikilileri $S \times M$ üzerinde bir Poisson nokta süreci oluşturur ve bunun $\hat\Lambda$ yoğunluğu şöyle verilir:
$$ \hat\Lambda(A \times B) = \int_A K(x, B) \, \Lambda(dx) . $$ {#eq:ppp-marked-intensity}
Her $x$ için $K(x, \cdot) = \nu$ ise $\hat\Lambda = \Lambda \otimes \nu$'dür.
:::

::: proof
Bir $C \subseteq S \times M$ Borel kümesi için $\hat\Lambda(C) = \int K(x, \{y : (x, y) \in C\}) \, \Lambda(dx)$ olsun. Bu bir ölçüdür, @eq:ppp-marked-intensity eşitliğini sağlar ve σ-sonludur, çünkü $\hat\Lambda(S_n \times M) = \Lambda(S_n)$'dir. $S \times M$ üzerinde ölçülebilir $g \ge 0$ için integral $\int g \, d\hat\Lambda = \int \int g(x, y) \, K(x, dy) \, \Lambda(dx)$'tir: önce göstergeler için, sonra basit fonksiyonlar için ve monoton yakınsaklık gereğince bütün $g \ge 0$ için.

$\hat N$ ikililerin nokta süreci olsun ve $e^{-F(x)} = \int e^{-g(x, y)} \, K(x, dy) \in [0, 1]$ koyun; integral $0$ olduğunda $F(x) = \infty$'dur. Noktalar verildiğinde işaretler bağımsızdır, dolayısıyla
$$ \mathbb{E}\Big[\exp\Big(-\int g \, d\hat N\Big) \Bigm| \kappa, X_1, X_2, \ldots\Big] = \prod_{i=1}^{\kappa} e^{-F(X_i)} = \exp\Big(-\int F \, dN\Big) . $$
$\kappa = \infty$ için sonlu çarpımları ve baskın yakınsaklığı kullanın. @eq:ppp-laplace gereğince
$$ \begin{aligned} L_{\hat N}(g) &= \exp\Big(-\int (1 - e^{-F(x)}) \, \Lambda(dx)\Big) \\ &= \exp\Big(-\int \int (1 - e^{-g(x, y)}) \, K(x, dy) \, \Lambda(dx)\Big) \\ &= \exp\Big(-\int (1 - e^{-g}) \, d\hat\Lambda\Big) . \end{aligned} $$
@prop:ppp-laplace gereğince $\hat N$, yoğunluğu $\hat\Lambda$ olan bir Poisson nokta sürecidir.
:::

Böyle işaretleri olan bir sürece **işaretli Poisson süreci** (marked Poisson process) denir. Seyreltme, $M = \{0, 1\}$ durumudur. Verilen bir çekirdek için işaretler @thm:kext-ionescu-tulcea gereğince vardır. Onun ilk terimi, bir $D$ Polonya uzayının bir elemanı olan $(\kappa, X_1, X_2, \ldots)$ dizisinin tamamıdır. Sonraki terimler $M$'deki $Y_1, Y_2, \ldots$'dir ve durum uzayı $D$ ile $M$'nin ayrık birleşimidir.

::: example ex:ppp-quake-marks (İşaret olarak büyüklükler)
Açılıştaki depremleri, işaretleri büyüklükler olan, zamandaki noktalar olarak alın. İşaretlerin zamanlardan bağımsız ve ortak bir $\nu$ dağılımlı olduğunu varsayın. $457$ depremden $30$'unun büyüklüğü $8$ ya da daha fazladır, dolayısıyla $\nu([8, \infty)) = 30/457$ kestirimini yapın. @thm:ppp-marking gereğince çok büyük depremlerin zamandaki yoğunluğu yılda $\frac{457}{30} \cdot \frac{30}{457} = 1$'dir ve bunlar daha küçük olanlardan bağımsızdır. Bir yılda, $e^{-1} = 0.368$ olasılıkla, çok büyük bir deprem yoktur. Demek ki $30$ yılda böyle $11.0$ yıl bekleriz ve katalogda $9$ tane vardır. @fig:ppp-marks işaretleri yükseklik olarak gösterir.
:::

::: figure fig:ppp-marks {fig=p4-ppp-marks width=1.0 panels=2}
Zamandaki noktalar ve yükseklik olarak işaretleri. (a) $[0, 20]$ üzerinde hızı $2$ olan, ortalaması $1$ olan bağımsız üstel işaretli bir Poisson sürecinin, numpy tohumu $4$ ile bir simülasyonu. (b) Büyüklükleriyle $457$ deprem. Büyüklüğü $8$ ya da daha fazla olan $30$ deprem daha büyük noktalardır.
:::

## Noktalar üzerinden toplamlar

Bütün hasarların toplamı gibi, noktalar üzerinden bir toplamın dağılımını **Campbell teoremi** (Campbell's theorem) verir.

::: theorem thm:ppp-campbell (Campbell teoremi) {lean="none: this library has only the mean for a nonnegative function, not the integrable case and parts 2 to 4"}
$N$, $S$ üzerinde, yoğunluğu $\Lambda$ ve noktaları $X_i$ olan bir nokta süreci ve $f \colon S \to \mathbb{R}$ ölçülebilir olsun.

1. $f \ge 0$ ya da $\int \lvert f \rvert \, d\Lambda < \infty$ ise $\mathbb{E}\big[\sum_i f(X_i)\big] = \int f \, d\Lambda$'dır. İkinci durumda toplam hemen hemen kesin olarak mutlak yakınsar.

$N$ ayrıca, $\Lambda$'sı σ-sonlu olan bir Poisson nokta süreci olsun.

2. $f$ ve $g$, $\Lambda$ için integrallenebilir ve karesi integrallenebilir ise
$$ \operatorname{Var}\Big(\sum_i f(X_i)\Big) = \int f^2 \, d\Lambda , \qquad \operatorname{Cov}\Big(\sum_i f(X_i), \sum_i g(X_i)\Big) = \int f g \, d\Lambda . $$
3. $\int \min(\lvert f \rvert, 1) \, d\Lambda < \infty$ ise toplam hemen hemen kesin olarak mutlak yakınsar ve her gerçek $\theta$ için
$$ \mathbb{E}\Big[\exp\Big(i \theta \sum_i f(X_i)\Big)\Big] = \exp\Big(\int (e^{i \theta f} - 1) \, d\Lambda\Big) . $$ {#eq:ppp-campbell-chf}
İntegral sonsuzsa hemen hemen kesin olarak $\sum_i \lvert f(X_i) \rvert = \infty$'dur.
4. $f \ge 0$ ise $\mathbb{E}\big[\exp(-\sum_i f(X_i))\big] = \exp\big(-\int (1 - e^{-f}) \, d\Lambda\big)$'dır.
:::

::: proof
4\. madde @prop:ppp-laplace önermesidir.

*1. madde.* $f = \mathbf{1}_A$ için bu, $\Lambda$'nın tanımıdır. Doğrusallık gereğince basit $f \ge 0$'a, beklenen değerin içinde ve dışında monoton yakınsaklık gereğince bütün $f \ge 0$'a genişler. $\int \lvert f \rvert \, d\Lambda < \infty$ ise $\sum_i \lvert f(X_i) \rvert$'nin ortalaması sonludur, dolayısıyla kendisi hemen hemen kesin olarak sonludur. $f^+$ ve $f^-$ için formülleri çıkarın.

*2. madde.* Önce $f = \sum_j a_j \mathbf{1}_{A_j} \ge 0$, $A_j$'leri ayrık ve kütleleri sonlu olan basit bir fonksiyon olsun. $N(A_j)$ sayıları bağımsızdır ve varyansları $\Lambda(A_j)$'dir, dolayısıyla $\sum_j a_j N(A_j)$'nin varyansı $\sum_j a_j^2 \Lambda(A_j) = \int f^2 \, d\Lambda$'dır. 1. maddeyle $\mathbb{E}\big[\big(\int f \, dN\big)^2\big] = \int f^2 \, d\Lambda + \big(\int f \, d\Lambda\big)^2$'dir. Genel bir $f \ge 0$ için $f_n \uparrow f$ olan basit fonksiyonlar alın. $f$ integrallenebilir olduğundan $f_n$'nin her pozitif değeri, kütlesi sonlu olan bir küme üzerinde alınır. İki taraf da monoton yakınsaklık gereğince yakınsar ve bu, $f$ için formülü ispatlar. Gerçek bir $f$ için $\{f > 0\}$ ve $\{f < 0\}$ kümeleri ayrıktır. Demek ki $\int f^+ \, dN$ ve $\int f^- \, dN$, @prop:ppp-restriction gereğince bağımsızdır ve farklarının varyansı $\int (f^+)^2 \, d\Lambda + \int (f^-)^2 \, d\Lambda = \int f^2 \, d\Lambda$'dır. Kovaryans $\operatorname{Cov}(U, V) = \frac14 (\operatorname{Var}(U + V) - \operatorname{Var}(U - V))$ eşitliğinden çıkar.

*3. madde, yakınsaklık.* $W = \sum_i \lvert f(X_i) \rvert \in [0, \infty]$ olsun. $\theta \downarrow 0$ iken $e^{-\theta W} \to \mathbf{1}\{W < \infty\}$'dur, dolayısıyla @eq:ppp-laplace ve baskın yakınsaklık gereğince $\mathbb{P}(W < \infty) = \lim_{\theta \downarrow 0} \exp(-\int (1 - e^{-\theta \lvert f \rvert}) \, d\Lambda)$'dır. $0 < \theta \le 1$ ve $a \ge 0$ için $1 - e^{-\theta a} \le \min(a, 1)$'dir. $\int \min(\lvert f \rvert, 1) \, d\Lambda < \infty$ ise baskın yakınsaklık $e^0 = 1$ limitini verir. Öte yandan $1 - e^{-\theta a} \ge (1 - e^{-\theta}) \min(a, 1)$'dir: $a \ge 1$ için bu açıktır, $a \le 1$ için ise sol taraf $a$'ya göre konkavdır ve $a = 0$ ile $a = 1$'de eşitlik vardır. Demek ki $\int \min(\lvert f \rvert, 1) \, d\Lambda = \infty$ ise sağ taraf her $\theta$ için $0$'dır.

*3. madde, karakteristik fonksiyon.* $f = \sum_j a_j \mathbf{1}_{A_j}$, $A_j$'leri ayrık ve kütleleri sonlu olan basit bir fonksiyon olsun. @prop:chf-table ve bağımsızlık gereğince @eq:ppp-campbell-chf eşitliğinin sol tarafı $\prod_j \exp(\Lambda(A_j)(e^{i \theta a_j} - 1))$'dir ve bu, sağ taraftır. Genel bir $f$ için $\lvert f_n \rvert \le \lvert f \rvert$ olan basit $f_n \to f$ alın. $f_n$'nin sıfırdan farklı bir değer aldığı kümelerin kütlesi sonludur, çünkü $\int \min(\lvert f_n \rvert, 1) \, d\Lambda < \infty$'dur. $W < \infty$ olayı üzerinde, toplamlar için baskın yakınsaklık gereğince $\sum_i f_n(X_i) \to \sum_i f(X_i)$'dir. Demek ki sol taraflar yakınsar. Sağda $\lvert e^{i \theta f_n} - 1 \rvert \le \min(2, \lvert \theta f_n \rvert) \le (2 + \lvert \theta \rvert) \min(\lvert f \rvert, 1)$'dir ve baskın yakınsaklık yeniden uygulanır.
:::

::: example ex:ppp-shot-noise (Atış gürültüsü)
Elektronlar bir elektrota, $\mathbb{R}$ üzerinde hızı $\lambda$ olan homojen bir Poisson sürecinin $X_i$ noktalarında gelir. $x$ anında gelen bir elektron $t$ anında akıma $h(t - x)$ ekler; $s < 0$ için $h(s) = 0$'dır. Toplam akım $I(t) = \sum_i h(t - X_i)$'dir. $h$ integrallenebilir ve karesi integrallenebilir ise, $f(x) = h(t - x)$ ile @thm:ppp-campbell, $u \ge 0$ için şunu verir:
$$ \mathbb{E}[I(t)] = \lambda \int_0^\infty h(s) \, ds , \quad \operatorname{Var}(I(t)) = \lambda \int_0^\infty h(s)^2 \, ds , \quad \operatorname{Cov}(I(t), I(t + u)) = \lambda \int_0^\infty h(s) h(s + u) \, ds $$
Bunlar $h(s) = e^{-s}$, $s \ge 0$, ve $\lambda = 5$ için $5$, $2.5$ ve $2.5 e^{-u}$'dur. Go fonksiyonu `ShotNoise`, $(I(0), I(1))$'i, $-20$ anından itibaren gelen elektronlarla, $3$ tohumuyla $10^4$ çalıştırmada simüle eder. Ortalama $5.034$, varyans $2.480$ ve kovaryans $0.913$'tür; karşılıkları $5$, $2.5$ ve $0.920$'dir. @fig:ppp-shot-noise bir yolu gösterir.
:::

::: figure fig:ppp-shot-noise {fig=p4-ppp-shot-noise width=1.0}
$h(s) = e^{-s}$ ve $5$ hızı için, numpy tohumu $6$ ile simüle edilen atış gürültüsü. Çentikler varışlardır. Akım her varışta $1$ kadar sıçrar ve varışlar arasında söner. Kesikli çizgi $5$ ortalamasıdır, bant ise her iki yanda bir standart sapmadır, yani $\sqrt{2.5}$'tir.
:::

::: check chk:ppp-campbell
1. @ex:ppp-shot-noise örneğinde $i$. elektron, $Y_i$'ler $\nu$ dağılımlı bağımsız işaretler olmak üzere, $Y_i h(t - X_i)$ eklesin. Akımın ortalamasını ve varyansını bulun.
2. $N$, $[1, \infty)$ üzerinde hızı $1$ olan homojen bir süreç olsun. Hangi $a > 0$ için $\sum_i X_i^{-a}$ hemen hemen kesin olarak sonludur? Hangi $a$ için ortalaması sonludur?
3. @thm:ppp-campbell teoreminin 2. maddesi, @ex:ppp-binomial-process örneğindeki $n$ bağımsız noktanın süreci için geçerli midir?
:::

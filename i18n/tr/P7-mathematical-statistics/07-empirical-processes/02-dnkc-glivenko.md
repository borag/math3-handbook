---
title: Düzgün büyük sayılar yasaları
source: content/P7-mathematical-statistics/07-empirical-processes/02-dnkc-glivenko.md
source_hash: "42a6c985"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Güçlü yasa gereğince, $P \lvert f \rvert < \infty$ olan her $f$ için hemen hemen kesin olarak $P_n f \to P f$ olur. Bu, bir sınıf üzerinde ne zaman düzgün olarak sağlanır?

## Sınıflar

$\mathcal{F}$, $S$ örneklem uzayı üzerindeki ölçülebilir fonksiyonların boş olmayan bir sınıfı olsun. Bütün $f \in \mathcal{F}$ için $\lvert f \rvert \le F$ olan ölçülebilir bir $F : S \to [0, \infty)$ fonksiyonuna $\mathcal{F}$ için bir **sınıfın zarfı** (envelope of a class) denir. $\mathcal{F}$ üzerindeki bir $z$ fonksiyonu için $\lVert z \rVert_{\mathcal{F}} = \sup_{f \in \mathcal{F}} \lvert z(f) \rvert$ yazarız; demek ki $\lVert P_n - P \rVert_{\mathcal{F}} = \sup_f \lvert P_n f - P f \rvert$'dir.

Sayılamaz çoklukta değişkenin supremumu ölçülebilir olmayabilir. P8, Kısım 9.1'deki gibi *supremumlar için kuralı* kullanırız. Birincisi, öyle bir sayılabilir $\mathcal{F}_0 \subseteq \mathcal{F}$ vardır ki her $f \in \mathcal{F}$, $\mathcal{F}_0$'dan bir dizinin her noktadaki limitidir. İkincisi, $P F < \infty$ olan bir $F$ zarfı vardır. Böyle bir dizi boyunca $P_n f$, işaretli toplamlar ve, baskın yakınsaklık gereğince, $P f$ de yakınsar. Demek ki $\lvert P_n f - P f \rvert$'nin ve işaretli toplamların $\mathcal{F}$ üzerindeki supremumları, $\mathcal{F}_0$ üzerindeki supremumlardır. İspatlarımızdaki yeni sınıflar da kurala uyar:

- $f \mathbf{1}\{F \le M\}$ fonksiyonları, $f - g$ farkları ve, $P F^2 < \infty$ ise, zarfı $4F^2$ olan $(f - g)^2$ kareleri: $f$ ve $g$'yi $\mathcal{F}_0$'dan alın.
- $P F^2 < \infty$ ise $P (f - g)^2 < \delta^2$ olan farklar: $f_k, g_k \in \mathcal{F}_0$ ile $f_k \to f$ ve $g_k \to g$ olsun. Baskın yakınsaklık gereğince kesin eşitsizlik, bütün büyük $k$'ler için, $f_k - g_k$ için de sağlanır.
- $\theta \mapsto m_\theta(x)$ her $x$ için sürekliyse, $\mathbb{R}^k$'nin bir yuvarındaki ya da bir kabuğundaki bütün $\theta$'lar için $m_\theta - m_{\theta_0}$ fonksiyonları: rasyonel $\theta$'ları alın.

::: definition def:dnkc-gc (Glivenko-Cantelli sınıfı) {lean="none: no uniform laws"}
$\mathcal{F}$, $P$ altında supremumlar için kurala uysun. Hemen hemen kesin olarak $\lVert P_n - P \rVert_{\mathcal{F}} \to 0$ ise $\mathcal{F}$'ye $P$ için bir **Glivenko-Cantelli sınıfı** (Glivenko-Cantelli class) denir.
:::

## Sonlu sayıda parantez

$L_1(P)$'deki $l \le u$ için $[l, u]$ *parantezi*, $l \le f \le u$ olan bütün $f$ fonksiyonlarının kümesidir. $N_{[\,]}(\mathcal{F}, L_1(P), \varepsilon)$ **parantezleme sayısı** (bracketing number), birleşimi $\mathcal{F}$'yi içeren ve $P (u - l) < \varepsilon$ olan parantezlerin en küçük sayısıdır. Uçların $\mathcal{F}$'de olması gerekmez. $(P (u - l)^2)^{1/2} < \varepsilon$ koşulu ve $L_2(P)$'deki uçlarla $N_{[\,]}(\mathcal{F}, L_2(P), \varepsilon)$ elde edilir.

::: theorem thm:dnkc-gc-bracketing (Sonlu sayıda parantez) {lean="none: no uniform laws"}
$\mathcal{F}$ supremumlar için kurala uysun. Her $\varepsilon > 0$ için $N_{[\,]}(\mathcal{F}, L_1(P), \varepsilon) < \infty$ ise $\mathcal{F}$, $P$ için bir Glivenko-Cantelli sınıfıdır.
:::

::: proof
$[l_1, u_1], \ldots, [l_J, u_J]$, $\varepsilon > 0$ için parantezler olsun. $f \in [l_j, u_j]$ için şu sağlanır:
$$ P_n f - P f \le P_n u_j - P l_j \le (P_n - P) u_j + \varepsilon , \qquad P_n f - P f \ge (P_n - P) l_j - \varepsilon . $$
Demek ki $\lVert P_n - P \rVert_{\mathcal{F}}$, en çok $\varepsilon$ ile $2J$ tane $\lvert (P_n - P) u_j \rvert$ ve $\lvert (P_n - P) l_j \rvert$ sayısının en büyüğünün toplamıdır. Güçlü yasa (@prop:slaw-iid-truncation) gereğince bu sayılar hemen hemen kesin olarak $0$'a gider, dolayısıyla $\limsup_n \lVert P_n - P \rVert_{\mathcal{F}} \le \varepsilon$ olur. Bütün $m \ge 1$ için $\varepsilon = \frac1m$ alın.
:::

::: example ex:dnkc-half-line-brackets (Yarı doğrular için parantezler)
$F$, $\mathbb{R}$ üzerindeki herhangi bir $P$ dağılımının dağılım fonksiyonu olsun ve $\mathcal{F}$, $\mathbf{1}_{(-\infty, t]}$ fonksiyonlarından oluşsun. Bir $m > 1/\varepsilon$ doğal sayısı için $q_0 = -\infty$, $q_m = \infty$ ve bunların arasında $q_i = F^{-1}(i/m) = \inf \{ y : F(y) \ge \frac im \}$ olsun (@fig:dnkc-brackets). $q_{i-1} \le t < q_i$ için şu sağlanır:
$$ \mathbf{1}_{(-\infty, q_{i-1}]} \le \mathbf{1}_{(-\infty, t]} \le \mathbf{1}_{(-\infty, q_i)} , \qquad P(X < q_i) - P(X \le q_{i-1}) \le \tfrac im - \tfrac{i-1}m = \tfrac1m . $$
Demek ki $m$ parantez yeterlidir ve her dağılım için [[glivenko-cantelli-theorem|Glivenko ve Cantelli'nin teoremi]] (@thm:desc-glivenko-cantelli) çıkar.
:::

::: figure fig:dnkc-brackets {fig=p7-dnkc-brackets width=1.0 panels=2}
İki sınıf için parantezler. (a) $N(0, 1)$ altında yarı doğrular, $m = 4$ ile: ince eğri yoğunluktur, işaretler kantillerdir. Kütlesi $\frac14$ olan kalın aralık, bir $t$ (kesikli çizgi) için parantezin iki ucunun arasındadır. (b) $x \mapsto \cos(x - \theta)$ eğrileri: boyalı bölge, $\lvert \theta - 0.5 \rvert \le 0.3$ üzerindeki en küçük ve en büyük değerin arasındadır; düz çizgili eğrilerde $\theta = 0.2$, $0.5$ ve $0.8$'dir.
:::

::: example ex:dnkc-criteria (Parametreli ölçütler)
$\Theta \subset \mathbb{R}^k$ kompakt olsun, $\theta \mapsto m_\theta(x)$ her $x$ için sürekli olsun ve $\sup_\theta \lvert m_\theta \rvert$'nin ortalaması sonlu olsun. $\theta \in \Theta$ ve $r > 0$ için $l$ ve $u$, $m_{\theta'}$'nün $\lvert \theta' - \theta \rvert < r$ üzerindeki infimumu ve supremumu olsun. $r \to 0$ için her noktada $u - l \to 0$ olur, dolayısıyla baskın yakınsaklık gereğince bir $r = r(\theta)$ için $P(u - l) < \varepsilon$'dur. Bu yuvarların sonlu sayıda olanı $\Theta$'yı örter, dolayısıyla $m_\theta$'lar bir Glivenko-Cantelli sınıfı oluşturur. Demek ki ayrılmış bir maksimumla M-kestirici, Kısım 5.3'teki gibi, tutarlıdır.
:::

## Dağılıma bağlı olmayan örtme sayıları

İkinci koşul $P$ dağılımını kullanmaz. $\lVert f \rVert_{Q,2} = (Q f^2)^{1/2}$ olsun ve $N(\mathcal{F}, L_2(Q), \varepsilon)$, $\mathcal{F}$'nin $\lVert f - g \rVert_{Q,2}$ uzaklığı için [[covering-number|örtme sayısı]] olsun (@def:rmn-covering).

::: theorem thm:dnkc-gc-vc (Düzgün örtme sayıları) {lean="none: no symmetrization"}
$\mathcal{F}$, zarfı $F$, $P F < \infty$, olmak üzere supremumlar için kurala uysun. Her $\varepsilon > 0$ için
$$ N_\varepsilon = \sup_Q N \big( \mathcal{F}, L_2(Q), \varepsilon \lVert F \rVert_{Q,2} \big) < \infty , $$ {#eq:dnkc-uniform-covering}
olsun; burada $Q$, desteği sonlu ve $\lVert F \rVert_{Q,2} > 0$ olan bütün dağılımları dolaşır. O zaman $\mathcal{F}$, $P$ için bir Glivenko-Cantelli sınıfıdır.
:::

$\lVert F \rVert_{Q,2} = 0$ ise bütün $f$'ler $Q$'nun desteği üzerinde $0$'dır ve tek bir yuvar hepsini örter.

::: proof
*Kesme.* $M > 0$ için $\mathcal{F}_M$, $f \in \mathcal{F}$ olan $f_M = f \mathbf{1}\{F \le M\}$ fonksiyonlarından oluşsun. O zaman şu sağlanır:
$$ \lVert P_n - P \rVert_{\mathcal{F}} \le \lVert P_n - P \rVert_{\mathcal{F}_M} + P_n F \mathbf{1}\{F > M\} + P F \mathbf{1}\{F > M\} . $$
Güçlü yasa gereğince son iki terimin toplamı hemen hemen kesin olarak $2 P F \mathbf{1}\{F > M\}$'ye gider ve bu, büyük $M$ için küçüktür. Demek ki $M \ge 1$ doğal sayıları için $\mathcal{F}_M$'yi ele almak yeterlidir.

*Ortalama $0$'a gider.* $\varepsilon_1, \varepsilon_2, \ldots$, veriye bağlı olmayan bağımsız rastgele işaretler olsun. Simetrileştirme (@thm:vcu-symmetrization) şunu verir:
$$ E \lVert P_n - P \rVert_{\mathcal{F}_M} \le 2 \, E \sup_{f \in \mathcal{F}} \Big\lvert \frac1n \sum_{i=1}^n \varepsilon_i f_M(X_i) \Big\rvert . $$
Örneklemi sabit tutun. $F(X_i) \le M$ olan bütün $F(X_i)$'ler $0$ ise ya da böyle bir $F(X_i)$ yoksa supremum $0$'dır. Öteki durumda $I$, $F(X_i) \le M$ olan $i \le n$'lerin kümesi olsun ve $Q$, her $i \in I$ için $X_i$'ye $1/\lvert I \rvert$ kütlesini veren dağılım olsun (eşit noktaların kütleleri toplanır). O zaman $0 < \lVert F \rVert_{Q,2} \le M$'dir ve şu sağlanır:
$$ \frac1n \sum_{i=1}^n h_M(X_i)^2 \le Q h^2 \qquad \text{şunların her biri için: } h . $$
@eq:dnkc-uniform-covering gereğince $J \le N_\varepsilon$ olmak üzere öyle $f_1, \ldots, f_J \in \mathcal{F}$ vardır ki her $f \in \mathcal{F}$'nin bir $f_j$'ye $L_2(Q)$'daki uzaklığı $\varepsilon M$'den küçüktür. O zaman Cauchy-Schwarz eşitsizliği gereğince $f_M$'nin ve $f_{j,M}$'nin işaretli ortalamaları en çok $\varepsilon M$ kadar farklıdır. Sabit bir $f_j$ için işaretli ortalamanın karesinin ortalaması $\frac1{n^2} \sum_i f_{j,M}(X_i)^2 \le M^2/n$'dir. Demek ki $J$ mutlak değerin en büyüğünün ortalaması en çok $(J M^2/n)^{1/2}$'dir ve şu elde edilir:
$$ E \lVert P_n - P \rVert_{\mathcal{F}_M} \le 2 M \big( \varepsilon + \sqrt{N_\varepsilon / n} \big) . $$
Önce $n \to \infty$, sonra $\varepsilon \to 0$ alın.

*Hemen hemen kesin yakınsama.* $(f_M + M)/(2M)$ fonksiyonlarının değerleri $[0, 1]$'dedir ve onlar için supremum $Z_n = \lVert P_n - P \rVert_{\mathcal{F}_M} / (2M)$'dir. @prop:vcu-tail gereğince her $t > 0$ için $P(Z_n \ge E Z_n + t) \le e^{-n t^2/2}$ olur. $n$ üzerinden toplam sonludur. Borel ile Cantelli'nin birinci lemması gereğince, hemen hemen kesin olarak, bütün büyük $n$'ler için $Z_n < E Z_n + t$'dir. $E Z_n \to 0$ olduğundan $\limsup_n Z_n \le t$ elde ederiz. Bütün $m \ge 1$ için $t = \frac1m$ alın.
:::

## Alt grafikler

$S$ üzerindeki bir $f$ fonksiyonunun *alt grafiği* $C_f = \{ (x, t) \in S \times \mathbb{R} : t < f(x) \}$ kümesidir (@fig:dnkc-subgraph). Alt grafiklerinin [[vc-dimension|VC boyutu]] sonlu olan bir sınıfın boyutu sonludur deriz.

::: proposition prop:dnkc-vc-subgraph (Alt grafiklerden örtme sayıları) {lean="none: no infinite VC classes"}
$\mathcal{F}$'nin zarfı $F$ olsun ve elemanlarının alt grafiklerinin VC boyutu, $1 \le d < \infty$ olmak üzere, $d$ olsun. O zaman $0 < \lVert F \rVert_{Q,2} < \infty$ olan her $Q$ dağılımı ve $0 < \varepsilon < 1$ için şu sağlanır:
$$ N \big( \mathcal{F}, L_2(Q), \varepsilon \lVert F \rVert_{Q,2} \big) \le \Big( \frac4\varepsilon \Big)^{7d} . $$ {#eq:dnkc-subgraph-bound}
:::

::: proof
$Q$ ile Lebesgue ölçüsünün çarpımını $\lvert t \rvert \le F(x)$'te keseriz. $\Pi$, $S \times \mathbb{R}$ üzerinde şu ölçü olsun:
$$ \Pi(dx, dt) = \frac{F(x) \, \mathbf{1}\{ \lvert t \rvert \le F(x) \}}{2 \lVert F \rVert_{Q,2}^2} \, Q(dx) \, dt . $$
Toplam kütlesi $Q(F \cdot 2F) / (2 \lVert F \rVert_{Q,2}^2) = 1$'dir. $f, g \in \mathcal{F}$ için $f(x)$ ve $g(x)$ değerlerinin ikisi de $[-F(x), F(x)]$'tedir ve $C_f \mathbin{\triangle} C_g$'nin $x$'teki kesitinin uzunluğu $\lvert f(x) - g(x) \rvert$'tir. Demek ki şu sağlanır:
$$ \Pi( C_f \mathbin{\triangle} C_g ) = \frac{Q F \lvert f - g \rvert}{2 \lVert F \rVert_{Q,2}^2} . $$
$\lvert f - g \rvert \le 2F$ olduğundan $\lvert f - g \rvert^2 \le 2 F \lvert f - g \rvert$'dir. Dolayısıyla $\lVert f - g \rVert_{Q,2}^2 \le 4 \lVert F \rVert_{Q,2}^2 \, \Pi(C_f \mathbin{\triangle} C_g)$ olur ve @thm:vcu-covering teoremindeki karekök uzaklığı $d_\Pi$ ile şunu elde ederiz:
$$ \lVert f - g \rVert_{Q,2} \le 2 \lVert F \rVert_{Q,2} \, d_\Pi(C_f, C_g) . $$ {#eq:dnkc-subgraph-distance}
Demek ki alt grafiklerin, yarıçapı $\frac\varepsilon2$ olan bir ağı yeterlidir ve @thm:vcu-covering gereğince en çok $(2/\frac\varepsilon2)^{7d}$ elemanlı böyle bir ağ vardır.
:::

::: figure fig:dnkc-subgraph {fig=p7-dnkc-subgraph width=0.8}
Bir fonksiyonun alt grafiği (boyalı), grafiğinin (düz çizgili eğri) altındadır. Dört noktayı ayırır: içi dolu iki nokta onun içindedir, içi boş iki nokta değildir.
:::

::: example ex:dnkc-vc-classes (Boyutu sonlu olan sınıflar)
1. *Kümeler.* $A \in \mathcal{A}$ olmak üzere $f = \mathbf{1}_A$ olsun. $t < 0$ olan bir $(x, t)$ noktası her alt grafiktedir, $t \ge 1$ olan bir nokta hiçbirinde değildir ve $0 \le t < 1$ için nokta ancak ve ancak $x \in A$ ise $C_f$'dedir. Demek ki alt grafiklerin VC boyutu $\mathcal{A}$'nınkidir.
2. *Doğrusal uzaylar.* $\mathcal{F}$, boyutu $k$ olan bir doğrusal uzayın bir parçası olsun. $C_f$ kümesi, $f(x) - t$ fonksiyonunun pozitif olduğu yerdir. Bu fonksiyonlar boyutu $k + 1$ olan bir doğrusal uzaydadır, dolayısıyla VC boyutu en çok $k + 1$'dir (@prop:vcu-linear).
3. *Monoton bir fonksiyonun ötelemeleri.* Monoton bir $h$ ve $\theta \in \mathbb{R}$ ile $f_\theta(x) = h(x - \theta)$ olsun. İki alt grafikten biri ötekini içerir, dolayısıyla boyut en çok $1$'dir.
:::

@thm:dnkc-gc-vc gereğince, boyutu sonlu olan ve supremumlar için kurala uyan her sınıf bir Glivenko-Cantelli sınıfıdır.

::: example ex:dnkc-intervals (Düzgün dağılım altında bütün aralıklar)
$P$, $[0, 1]$ üzerinde düzgün olsun, $\mathcal{F}$, $[a, b] \subseteq [0, 1]$ aralıklarının göstergelerinden oluşsun ve $F = 1$ olsun. İki elemanın uzaklığının karesi, farklı oldukları kümenin uzunluğudur. Bir $k > 1/\varepsilon^2$ doğal sayısı alın, $[0, 1]$'i eşit uzunluklu $k$ hücreye bölün ve $a$ ile $b$'yi hücrelerinin orta noktalarına taşıyın. Bu, aralığı, uzunluğu en çok $2 \cdot \frac1{2k} < \varepsilon^2$ olan bir küme üzerinde değiştirir. İkisi de aynı hücredeyse bir nokta elde ederiz. Demek ki $\binom k2 + 1$ eleman yeterlidir: $\varepsilon = 0.5$, $0.2$ ve $0.1$ için $11$, $326$ ve $5051$. Aralıkların VC boyutu $2$'dir ve @eq:dnkc-subgraph-bound yalnızca $(4/\varepsilon)^{14}$ sınırını verir. Ama bu, bütün $Q$ dağılımları için aynı anda geçerlidir ve sonraki kısımlar yalnızca $1/\varepsilon$'un bir kuvvetine ihtiyaç duyar.
:::

::: check chk:dnkc-glivenko
1. @thm:dnkc-gc-bracketing teoreminin ispatında, yalnızca sonlu sayıda parantez olmasına nerede ihtiyaç duyarız?
2. Kesilmiş $\mathcal{F}_M$ sınıfını hangi $Q$ dağılımıyla örteriz ve bu neden $P_n$ değildir?
3. Bütün $x \mapsto \cos(x - \theta)$, $\theta \in [0, 2\pi]$, fonksiyonlarının sınıfı, $\mathbb{R}$ üzerindeki her $P$ için bir Glivenko-Cantelli sınıfı mıdır?
:::

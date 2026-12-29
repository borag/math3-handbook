---
title: Çözümler
source: content/T8-diophantine-approximation/11-metric-approximation/solutions.md
source_hash: "57e0cdec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dmet-opening
1. $W(\psi) = (0, 1)$. $0 < \xi < 1$ olsun. Bütün büyük $q$ asalları için $q\xi$ sayısı tam sayı değildir. O zaman $q\xi - 1$ ile $q\xi + 1$ arasındaki açık aralık ardışık iki tam sayı içerir ve bunlardan biri $q$ ile bölünmez. $\xi = 0$ için koşul $\lvert a\rvert < 1$ olur, yani $a = 0$'dır ve $q = 1$ biricik çözümdür.
2. Hayır. $q \geq 3$ için $\frac12$'nin indirgenmiş bir $\frac aq$ kesrine uzaklığı en az $\frac1{2q}$'dur. Oysa $\frac1{q^2\log q} < \frac1{2q}$'dur, çünkü $q\log q \geq 3\log3 > 2$.
3. Hayır. $k \geq 1$ olmak üzere $q = 2^k$ için $\frac{\varphi(q)}q = \frac12$ olur. Demek ki sonsuz sayıda terim $\frac1{200}$'dür ve toplam ıraksar.
:::

::: answer chk:dmet-zero-one
1. $D_j$'nin $x$'teki yoğunluğu, $x$ çevresindeki, uzunlukları $0$'a yaklaşan aralıklar için bir limittir. İspat bunu sonsuz sayıda $k$ için $[x - \ell_k, x + \ell_k]$ aralığına uygular.
2. Burada $q = 6$ ve $q' = 3$'tür, dolayısıyla sınıf $1$'dir. $x \mapsto 2x + \frac12$ dönüşümü $\frac56$'yı $\frac{13}6$'ya gönderir, bu da çember üzerinde $\frac16$'dır.
3. $\frac aq$'yu, paydası farklı olan indirgenmiş $\frac a{q/p}$ kesrine gönderir. $\psi(q/p)$ değerinin $\psi(q)$ ile hiçbir ilgisi yoktur.
:::

::: answer chk:dmet-duffin-schaeffer
1. $q = r$ için $k = 0$ farkı, $a = b$ olan $\varphi(q)$ ikili için ortaya çıkar. Bunların kesişimlerinin ölçüsü tam olarak $\frac{2\psi(q)\varphi(q)}q$'dur ve bu, $\psi(q)^2$'nin bir katıyla sınırlı değildir.
2. $S_Q = \frac Q2$ ve $D_Q = \frac{Q^2}2$'dir, dolayısıyla lemma $\operatorname{leb}(E) \geq \frac12$ verir. Bu, kesin değerdir.
3. Ancak ve ancak $c \leq \frac12$ için. $2$'nin $q \geq 2$ kuvvetleri için $\frac{\varphi(q)}q = \frac12$ olur. $\psi$'nin toplamı ıraksarsa $q = 1$ terimi daha büyük bir $c$'ye yardım etmez.
:::

::: answer chk:dmet-koukoulopoulos-maynard
1. Yakınsak yarı, yani @prop:dmet-convergence. Iraksak yarı için bölümde yalnızca @thm:dmet-duffin-schaeffer durumu vardır.
2. Hayır. Bu $q$'lar için $\frac{\varphi(q)}q = \prod_{i\leq j}(1 - \frac1{p_i})$ oranı $0$'a yaklaşır. Dolayısıyla bu türden ilk $J$ tane $q$'nun oranlarının ortalaması $0$'a yaklaşır ve @eq:dmet-average hiçbir $c > 0$ için sağlanmaz.
3. Bu sonsuz sayıdaki $q$'da $\psi_1 = \frac12$, başka yerlerde $\psi_1 = 0$ olsun. O zaman $\sum\psi_1(q) = \infty$ olur ve @eq:dmet-average $c = \frac1{10}$ ile sağlanır. Dolayısıyla @thm:dmet-duffin-schaeffer gereğince $\operatorname{leb}(W(\psi_1)) = 1$'dir ve $W(\psi_1) \subseteq W(\psi)$.
:::

::: answer chk:dmet-jarnik
1. $\frac23$ ve $\frac1{100}$.
2. $\tau = 2$ için her $n_k$'de $\rho_k = \frac1{4n_k^2} > g_k$ olur, dolayısıyla 1 numaralı seçim olanaksızdır: bir düzeyin aralıkları arasında boşluk bulunması gerekmez.
3. $\rho_{k-1}$ sayısı $n_k$'den önce sabitlenir ve $\log\frac1{\rho_k} = \tau\log(2n_k)$, $n_k$ ile birlikte sonsuza ıraksar.
:::

::: answer chk:dmet-schmidt-game
1. Evet. $\mathrm{Bad}$ kümesini içerir ve $\mathrm{Bad}$'e ulaşan bir strateji daha büyük her kümeye de ulaşır.
2. Hayır. Bob'un aralığının merkezi $\frac12$, yarıçapı $\rho$ olsun. Alice'in cevabının merkezinin $\frac12$'ye uzaklığı en çok $(1 - \alpha)\rho < \alpha\rho$'dur. $\beta \leq \frac{2\alpha-1}\alpha$ ise Bob yeniden $\frac12$ merkezini seçebilir, çünkü $(1 - \alpha)\rho + \alpha\beta\rho \leq \alpha\rho$. Böylece $\xi = \frac12$'ye ulaşır.
3. Her $\beta$ için $\gamma > 0$ verir. $\alpha > \frac12$ için, $\beta$ küçükse $\gamma$ sayısı pozitif değildir.
:::

::: answer chk:dmet-groshev
1. $\tau \leq \frac mn$ için, çünkü $\sum_rr^{m-1-\tau n}$ ancak ve ancak bu $\tau$'lar için ıraksar.
2. Satırın birinci koordinatı $x$ ile kümeler $\lVert x\rVert < \frac18$ ve $\lVert2x\rVert < \frac18$'dir. Her ikisinin ölçüsü $\frac14$'tür. İkinci küme, $0$'a ya da $\frac12$'ye uzaklığı $\frac1{16}$'dan küçük olan $x$'lerden oluşur. Kesişimin ölçüsü $\frac18$'dir, bu da $\frac1{16}$ çarpımının iki katıdır.
3. Iraksak yarıda. $m = 1$ için bütün $q$'lar paraleldir ve $P = \{1\}$'dir.
:::

::: answer chk:dmet-littlewood
1. $\alpha$ irrasyonel ise sonsuz sayıda $q$ için $q\lVert q\alpha\rVert < 1$, dolayısıyla $q\lVert q\alpha\rVert^2 < \frac1q$ olur. $\alpha$ rasyonel ise çarpım sonsuz sayıda $q$ için $0$'dır.
2. Hayır. Sonsuz sayıda $q$ için $\lVert q\sqrt2\rVert < \frac1q$ olur ve $q$ büyükse bu, $(\frac cq)^i$'den küçüktür, çünkü $i < 1$. Ayrıca $\lVert q \cdot 0\rVert = 0$'dır.
3. Hemen hemen her $\xi$ için $\lVert q\xi\rVert < q^{-1-\varepsilon}$ koşulunu sağlayan yalnızca sonlu sayıda $q$ vardır. $\frac pq$'nun indirgenmiş biçiminin hatası da kendi paydasının $-2 - \varepsilon$ kuvvetinden küçüktür. Dolayısıyla bu, $\psi(q) = q^{-1-\varepsilon}$ için @prop:dmet-convergence önermesidir.
:::

::: answer chk:dmet-link-dynamics
1. $a_{k+1} \geq \log q_k$, çünkü hata $\frac1{a_{k+1}q_k^2}$'den küçüktür.
2. Bir $\frac aq$ çözümünün hatası $\frac1{100q^2}$'den küçüktür, dolayısıyla Legendre teoremi gereğince bu çözüm bir $\frac{p_k}{q_k}$ yakınsayanıdır. Aynı $k$ yerinde hem asal bir $q_k$ hem de $a_{k+1} > 98$ olan bir kısmi bölüm gerekir. $a_1, \dots, a_k$ basamakları $q_k$'yi belirler ama bunlar üzerindeki hiçbir basit koşul $q_k$'nin asal olduğunu söylemez.
:::

## Alıştırmalar

::: solution exr:dmet-twelve
Kesirler $\frac1{12}, \frac5{12}, \frac7{12}, \frac{11}{12}$'dir. @eq:dmet-measure gereğince $\operatorname{leb}(A_{12}) = 2\psi(12)\frac4{12}$ olur. Bu, $\psi(12) = \frac14$ için $\frac16$ ve $\psi(12) = \frac12$ için $\frac13$'tür.
:::

::: solution exr:dmet-square
$\frac{\varphi(q)}q \leq 1$ olduğundan @prop:dmet-convergence içindeki toplam en çok $\sum\frac1{q^2} < \infty$'dur. Birleşimin ölçüsü en çok $\sum_{q\geq10}\frac2{q^2} < 2\sum_{q\geq10}\frac1{q(q-1)} = \frac29$'dur. $r \geq 1$ olmak üzere $\xi = \frac br$ olsun. İndirgenmiş bir $\frac aq \neq \xi$ kesri için uzaklık en az $\frac1{qr}$'dir. Bu, $q^2 > r$ için $\frac{\psi(q)}q = \frac1{q^3}$'ten büyüktür. Dolayısıyla $\xi$ yalnızca sonlu sayıda $q$ için $A_q$'dadır.
:::

::: solution exr:dmet-coprime
$\mathbb{Z}/q \times \mathbb{Z}/r$'den $\mathbb{Z}/qr$'ye giden $(a, b) \mapsto ar - bq$ dönüşümü bir homomorfizmadır. $qr$ modülünde $ar - bq \equiv 0$ ise $q \mid a$ ve $r \mid b$ olur, dolayısıyla dönüşüm birebirdir ve eleman sayısı gereğince birebir örtendir. $q$'nun bir asal böleni $ar - bq$'yu ancak ve ancak $a$'yı bölerse böler, $r$'nin bir asal böleni de ancak ve ancak $b$'yi bölerse böler. Dolayısıyla $k$, $qr$ ile ancak ve ancak $a$ ile $q$ aralarında asal ve $b$ ile $r$ aralarında asal ise aralarında asaldır.

$\psi = \frac12$ için $A_4$ kümesi $\frac18$'den $\frac38$'e ve $\frac58$'den $\frac78$'e giden aralıklardan oluşur. $A_5$ kümesi, üç nokta farkıyla, $\frac1{10}$'dan $\frac9{10}$'a giden aralığı doldurur. Dolayısıyla kesişimin ölçüsü $\operatorname{leb}(A_4) = \frac12$'dir. Çarpım ise $\frac12 \cdot \frac45 = \frac25$'tir.
:::

::: solution exr:dmet-vwa
$\tau > 2$ olmak üzere $\xi \in W(\tau)$ ise, en az bir $n \geq 1$ tam sayısı için $\xi \in W(2 + \frac1n)$ olur. $\tau = 2 + \frac1n$ için @prop:dmet-convergence içindeki toplam en çok $\sum q^{1-\tau} = \sum q^{-1-1/n} < \infty$'dur. Dolayısıyla her $W(2 + \frac1n)$ kümesinin ölçüsü $0$'dır ve sayılabilir sayıdaki bu kümelerin birleşiminin ölçüsü de $0$'dır.
:::

::: solution exr:dmet-primes
Bir $p$ asalı için $\frac12 \leq \frac{\varphi(p)}p = 1 - \frac1p \leq 1$ olur, dolayısıyla toplamların her biri en çok ötekinin iki katıdır. $\sum_p\psi(p) = \infty$ ise @eq:dmet-average bütün $Q$'lar için $c = \frac12$ ile sağlanır. Dolayısıyla @thm:dmet-duffin-schaeffer gereğince $\operatorname{leb}(W(\psi)) = 1$'dir. Toplam yakınsarsa @prop:dmet-convergence gereğince ölçü $0$'dır. $\sum\frac1p$ toplamı ıraksar (T1, @prop:cheb-reciprocals), dolayısıyla birinci ölçü $1$'dir. $\sum p^{-1.1} \leq \sum_{n\geq1}n^{-1.1}$ toplamı yakınsar, dolayısıyla ikincisi $0$'dır.
:::

::: solution exr:dmet-block
Burada $q = 2, 3, 5, 6, 10, 15, 30$ için $\psi(q) = \frac q{300}$'dür. Birinci toplam $\frac{2 + 3 + 5 + 6 + 10 + 15 + 30}{300} = \frac{71}{300}$'dür. İkincisi $\frac1{300}\sum\varphi(q) = \frac{30 - 1}{300} = \frac{29}{300}$'dür. $\lVert q\xi\rVert < \frac q{300}$ koşulu, $\xi$'nin paydası $q$ olan, indirgenmiş olsun ya da olmasın, bir kesre uzaklığının $\frac1{300}$'den küçük olduğu anlamına gelir. Bütün $q$'lar için birlikte bunlar $\frac b{30}$ kesirleridir. Çember üzerinde bunlardan $30$ tane vardır ve $\frac2{300}$ uzunluğundaki aralıkları ayrıktır. Dolayısıyla ölçü $\frac{60}{300} = \frac15$'tir.
:::

::: solution exr:dmet-digit
$I$, $[0, 1)$'in ilk $k$ basamağı verilmiş bütün sayılarının kümesi olsun; bu, uzunluğu $10^{-k}$ olan bir aralıktır. İlk basamakların $E$ için önemi yoktur, dolayısıyla $E \cap I$, $E$'nin $10^{-k}$ ile ölçeklenmiş bir kopyasıdır. Buradan $\operatorname{leb}(E \cap I) = 10^{-k}\operatorname{leb}(E)$ çıkar. $\operatorname{leb}(E) > 0$ olduğunu varsayalım ve $x$, $E$'nin bir yoğunluk noktası olsun. $x \in I$ olan $I$ aralıkları için $[x - 10^{-k}, x + 10^{-k}]$'nin $E$ dışında kalan parçasının ölçüsü, $\varepsilon_k \to 0$ olmak üzere $\varepsilon_k10^{-k}$'dir. Dolayısıyla $\operatorname{leb}(E) \geq 1 - \varepsilon_k$ ve $\operatorname{leb}(E) = 1$ olur.

$k$ yerinden sonra hiç $7$ rakamı bulunmayan $\xi$'lerin kümesinin ölçüsü $\lim_j(\frac9{10})^j = 0$'dır. $E$'nin tümleyeni, $k \geq 0$ için bu kümelerin birleşimidir. Dolayısıyla $\operatorname{leb}(E) = 1$'dir.
:::

::: solution exr:dmet-constant
$D_Q \leq KS_Q^2 + S_Q$ olur; buradaki ikinci terim $q = r$ durumundan gelir. Dolayısıyla $\frac{S_Q^2}{D_Q} \geq \frac{S_Q}{KS_Q + 1} \to \frac1K$ olur ve @lem:dmet-quasi-independence iddiayı verir. Eşitlik için bütün $A_q$'lar $[0, \frac1K)$ aralığı olsun. O zaman $\operatorname{leb}(A_q \cap A_r) = \frac1K = K \cdot \frac1{K^2}$ ve $E = [0, \frac1K)$ olur.
:::

::: solution exr:dmet-parts
$n \leq q$ için $\frac{\varphi(n)}n \geq \frac{\varphi(n)}q$ olduğundan $F(q) \geq \frac{\Phi(q)}q$ olur. $\frac{\Phi(q)}{q^2}$ oranı pozitiftir ve $\frac3{\pi^2}$'ye yakınsar (T1, @prop:arf-phi-sum), dolayısıyla bütün $q \geq 1$ için en az belli bir $c > 0$ kadardır. O zaman $F(q) \geq cq$ olur. $\psi(q) - \psi(q + 1) \geq 0$ olduğundan şunu elde ederiz:
$$ \begin{aligned} \sum_{q\leq Q}\psi(q)\frac{\varphi(q)}q &= \psi(Q)F(Q) + \sum_{q<Q}\bigl(\psi(q) - \psi(q+1)\bigr)F(q) \\ &\geq c\Bigl(\psi(Q)Q + \sum_{q<Q}\bigl(\psi(q) - \psi(q+1)\bigr)q\Bigr) = c\sum_{q\leq Q}\psi(q) . \end{aligned} $$
Dolayısıyla @eq:dmet-average bütün $Q$'lar için sağlanır. $\sum\psi(q) = \infty$ ise teorem $1$ ölçüsünü verir.
:::

::: solution exr:dmet-upper
Çember üzerinde $A_q$, uzunluğu $\frac{2\psi(q)}q$ olan en çok $q$ aralıktan oluşur. $0$ noktası bunlardan birini ikiye bölebilir. Dolayısıyla $W(\psi)$, her $Q$ için, her $q \geq Q$ için uzunluğu en çok bu kadar olan en çok $2q$ aralıkla örtülür. Çapların $s$ kuvvetlerinin toplamı en çok $2^{1+s}\sum_{q\geq Q}q(\frac{\psi(q)}q)^s$'dir ve $Q \to \infty$ için $0$'a yaklaşır. Yakınsak bir toplamın terimleri $0$'a yaklaşır, dolayısıyla uzunluklar da $0$'a yaklaşır. Buradan $\mathcal{H}^s(W(\psi)) = 0$ ve $\dim_HW(\psi) \leq s$ çıkar.

$\psi(q) = q^{1-\tau}$ için toplam $\sum q^{1-\tau s}$'dir ve $s > \frac2\tau$ için yakınsar.
:::

::: solution exr:dmet-exponent-three
$X \subseteq W(3)$ olduğundan boyut en çok $\frac23$'tür. $E$ ve $\mu$, $\tau = 3$'e ait olsun, yani $h(d) = d^{2/3}\log\frac1d$ olsun. $n \geq 1$ ve $d_q = 2q^{-3-1/n}$ olsun. $W(3 + \frac1n)$ kümesi, her $q \geq Q$ için uzunluğu $d_q$ olan en çok $2q$ kapalı aralıkla örtülür. @prop:dmet-mass gereğince büyük $Q$ için şu sağlanır:
$$ \mu\bigl(W(3 + \tfrac1n)\bigr) \leq \sum_{q\geq Q}2q \cdot 32\,h(d_q) \leq 128\sum_{q\geq Q}q^{-1-\frac2{3n}}\log\bigl(q^{3+1/n}\bigr) $$
Seri yakınsar, dolayısıyla toplam $Q \to \infty$ için $0$'a yaklaşır. Buradan bütün $n$'ler için $\mu(W(3 + \frac1n)) = 0$ ve $\mu(X) \geq \mu(E \setminus \bigcup_nW(3 + \frac1n)) = 1$ çıkar. Her $s < \frac23$ için metindeki $\mu(U) \leq 32\,h(d) \leq 32bd^s$ sınırı geçerlidir ve kütle dağılımı ilkesi $\dim_HX \geq s$ verir.
:::

::: solution exr:dmet-liouville
$\xi \in [0, 1)$ bir Liouville sayısı ve $\tau \geq 2$ olsun. Her $n \geq \tau$ için $q \geq 2$ ve $0 < \lvert\xi - \frac pq\rvert < q^{-n} \leq q^{-\tau}$ olan bir $\frac pq$ kesri vardır. Bunun indirgenmiş biçiminin paydası bir $q' \leq q$'dur, dolayısıyla hata $q'^{-\tau}$'dan da küçüktür. Hatalar pozitiftir ve $2^{-n}$'den küçüktür, dolayısıyla sonsuz sayıda farklı kesir ortaya çıkar. Demek ki $\xi \in W(\tau)$'dur. Buradan, $[0, 1)$ içindeki Liouville sayılarının kümesinin boyutu her $\tau \geq 2$ için en çok $\frac2\tau$'dur, yani $0$'dır. Bütün Liouville sayılarının kümesi, bu kümenin tam sayılarla ötelenmişlerinin birleşimidir. Sayılabilir kararlılık gereğince (N6, @prop:haus-countable-stability) boyutu $0$'dır.
:::

::: solution exr:dmet-bad-null
Dirichlet teoremi gereğince her irrasyonel $\xi$, sonsuz sayıda kesir için $\lvert\xi - \frac aq\rvert < \frac1{q^2}$ eşitsizliğini sağlar ve bu kesirleri sadeleştirebiliriz. $0 \leq a \leq q$ olan indirgenmiş $\frac aq$ kesirlerinin çevresindeki $\frac1{q^2}$ yarıçaplı aralıkları, $q$'nun büyüklüğüne göre $I_1, I_2, \dots$ olarak sıralayalım. Uzunlukları $0$'a yaklaşır. Hemen hemen her $\xi \in [0, 1)$ sonsuz sayıda $I_k$'dedir. $n \geq 1$ olsun ve $U_k$'nin merkezi $I_k$'ninkiyle aynı, uzunluğu onunkinin $\frac1n$'i olsun. @lem:dmet-cassels gereğince hemen hemen her $\xi$ sonsuz sayıda $U_k$'dedir. Dolayısıyla hemen hemen her $\xi$ için bu, bütün $n$'ler için aynı anda geçerlidir. Böyle bir $\xi$, $\mathrm{Bad}$ içinde değildir: her $c > 0$ için $n > \frac1c$ alın. $\mathrm{Bad}$ kümesi, $\mathrm{Bad} \cap [0, 1)$'in tam sayılarla ötelenmişlerinin birleşimidir.
:::

::: solution exr:dmet-dense
$S$ kazandıran bir küme ve $I$ açık bir aralık olsun. Bob $B_0 \subseteq I$ ile başlar ve Alice bir kazanma stratejisiyle oynar. Sonuç $S \cap I$'dadır.

$\alpha \leq \frac12$ ve $z$ bir nokta olsun. Alice her turda, @thm:dmet-bad-winning ispatındaki gibi $z$'den uzaklaşır. $t$ turdan sonra aralığın her noktasının $z$'ye uzaklığı pozitiftir. Dolayısıyla $\mathbb{R} \setminus \{z\}$, $\alpha$-kazandırandır. Sayılabilir bir küme için bu kümelerin, onun $z$ noktaları üzerinden kesişimini alın ve @prop:dmet-winning-intersection önermesini kullanın.
:::

::: solution exr:dmet-sum-of-two
$\eta \in \mathrm{Bad}$ ise aynı $c$ ile $-\eta \in \mathrm{Bad}$ olur. Dolayısıyla $x_i - \xi \in \mathrm{Bad}$, $\xi - x_i \in \mathrm{Bad}$ demektir, yani $\xi \in \mathrm{Bad} + x_i$. @thm:dmet-bad-winning ve @prop:dmet-winning-intersection gereğince şu küme $\frac12$-kazandırandır:
$$ \mathrm{Bad} \cap \bigcap_{i\geq1}(\mathrm{Bad} + x_i) $$
Dolayısıyla boş değildir ve içindeki herhangi bir $\xi$ bu özelliği taşır. Bütün $x_i$'ler $x$ sayısı ise $x = \xi + (x - \xi)$, kötü yaklaşılabilir iki sayının toplamıdır.
:::

::: solution exr:dmet-littlewood-half
*Birinci iddia.* $\beta \notin \mathrm{Bad}$ olsun. $\beta$ rasyonel ise çarpım, paydanın bütün katları için $0$'dır. Değilse bütün $q\lVert q\beta\rVert$ sayıları pozitiftir ama en büyük alt sınırları $0$'dır. Dolayısıyla sonsuza ıraksayan ve $q\lVert q\beta\rVert \to 0$ olan bir $q$ dizisi vardır. $\lVert q\sqrt2\rVert \leq \frac12$ olduğundan çarpımlar bu dizi boyunca $0$'a yaklaşır. Bu akıl yürütme $\sqrt2$'nin yerine konan her $\alpha$ için geçerlidir.

*Hemen hemen her ikili.* Dolayısıyla $\beta \notin \mathrm{Bad}$ olan bütün ikililer @eq:dmet-littlewood koşulunu sağlar. $\mathbb{R} \times \mathrm{Bad}$ kümesinin ölçüsü, @exr:dmet-bad-null ve Tonelli teoremi gereğince $0$'dır.

*$\log q$ çarpanı.* $q \geq 16$ için $\psi(q) = \frac1{q\log q\log\log q}$ olsun ve $\psi$, $q \leq 16$ için sabit olsun. Bu fonksiyon artmaz. Toplamı ıraksar, çünkü integral, yani $\log\log\log x$, sınırsızdır. @cor:dmet-khinchin gereğince hemen hemen her $\beta$ için $\lVert q\beta\rVert < \psi(q)$ olan sonsuz sayıda $q$ vardır. Bu $q$'lar için $q(\log q)\lVert q\sqrt2\rVert\lVert q\beta\rVert < \frac1{2\log\log q}$ olur ve bu $0$'a yaklaşır.
:::

::: solution exr:dmet-exact-order
Üst sınır $\dim_HW(3) = \frac23$'tür. Alt sınır için $\tau = 3$'e ait $E$, $\mu$ ve $h(d) = d^{2/3}\log\frac1d$'yi alın. $V$, sonsuz sayıda indirgenmiş kesir için $\lvert\xi - \frac aq\rvert < q^{-3}(\log q)^{-4}$ olan $\xi \in [0, 1)$'lerin kümesi olsun. Bu küme her büyük $Q$ için, her $q \geq Q$ için uzunluğu $d_q = 2q^{-3}(\log q)^{-4}$ olan en çok $2q$ kapalı aralıkla örtülür. $\log\frac1{d_q} \leq 3\log q + 4\log\log q \leq 7\log q$ olduğundan @prop:dmet-mass şunu verir:
$$ \mu(V) \leq \sum_{q\geq Q}2q \cdot 32 \cdot 2^{2/3}q^{-2}(\log q)^{-8/3} \cdot 7\log q = 448 \cdot 2^{2/3}\sum_{q\geq Q}\frac1{q(\log q)^{5/3}} . $$
Seri $\frac53 > 1$ olduğu için yakınsar, dolayısıyla $\mu(V) = 0$'dır. $X$ kümesi $E \setminus V$'yi içerir ve $\mu(E \setminus V) = 1$'dir. Her $s < \frac23$ için, çapı küçük bir $d$ olan kapalı $U$ kümelerinde $\mu(U) \leq 32bd^s$ olur. Dolayısıyla kütle dağılımı ilkesi gereğince $\dim_HX \geq s$ ve $\dim_HX = \frac23$ olur.

$h$'deki logaritma, $\log q$'nun bir kuvvetine mal olur. $4$'ün yerine $3$'ten büyük her üs aynı biçimde işe yarar. Bugeaud başka Cantor kümeleriyle çok daha kesin sonuçlar ispatladı [@bugeaud2003].
:::

::: solution exr:dmet-lean
Alıştırmadaki küme, uzunluğu $\frac{2\psi(q)}q$ olan $q + 1$ aralığın `A q` birleşimlerinin üst limitidir. $q \geq 1$ için ölçüsü en çok $4\psi(q)$'dur.

```lean
import Mathlib.MeasureTheory.OuterMeasure.BorelCantelli
import Mathlib.MeasureTheory.Measure.Lebesgue.Basic

open MeasureTheory Filter

example (ψ : ℕ → ℝ) (h0 : ∀ q, 0 ≤ ψ q) (h : Summable ψ) :
    volume {x : ℝ | ∃ᶠ q : ℕ in atTop, ∃ a ≤ q, |x - a / q| < ψ q / q} = 0 := by
  let A : ℕ → Set ℝ := fun q =>
    ⋃ a ∈ Finset.range (q + 1), Metric.ball ((a : ℝ) / q) (ψ q / q)
  have hA : ∀ q, volume (A q) ≤ ENNReal.ofReal (4 * ψ q) := by
    intro q
    calc volume (A q)
        ≤ ∑ a ∈ Finset.range (q + 1),
            volume (Metric.ball ((a : ℝ) / q) (ψ q / q)) :=
          measure_biUnion_finset_le _ _
      _ = ENNReal.ofReal (((q + 1 : ℕ) : ℝ) * (2 * (ψ q / q))) := by
          rw [ENNReal.ofReal_mul (Nat.cast_nonneg _), ENNReal.ofReal_natCast]
          simp [Real.volume_ball]
      _ ≤ ENNReal.ofReal (4 * ψ q) := by
          apply ENNReal.ofReal_le_ofReal
          rcases Nat.eq_zero_or_pos q with rfl | hq
          · simpa using h0 0
          · have h1 : (1 : ℝ) ≤ q := by exact_mod_cast hq
            have h2 : ψ q / q * q = ψ q := div_mul_cancel₀ _ (by positivity)
            have h3 : 0 ≤ ψ q / q := div_nonneg (h0 q) (by positivity)
            push_cast
            nlinarith [mul_le_mul_of_nonneg_left h1 h3]
  have hs : ∑' q, volume (A q) ≠ ⊤ := by
    refine ne_top_of_le_ne_top ?_ (tsum_le_tsum hA)
    rw [← ENNReal.ofReal_tsum_of_nonneg
      (fun q => mul_nonneg (by norm_num) (h0 q)) (h.mul_left 4)]
    exact ENNReal.ofReal_ne_top
  have hE : {x : ℝ | ∃ᶠ q : ℕ in atTop, ∃ a ≤ q, |x - a / q| < ψ q / q}
      = limsup A atTop := by
    ext x
    simp [mem_limsup_iff_frequently_mem, A, Real.dist_eq]
  rw [hE]
  exact measure_limsup_atTop_eq_zero hs
```
:::

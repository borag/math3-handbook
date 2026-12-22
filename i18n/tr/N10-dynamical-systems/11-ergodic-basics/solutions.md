---
title: Çözümler
source: content/N10-dynamical-systems/11-ergodic-basics/solutions.md
source_hash: "170aa530"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:erg-averages
1. Yörünge $0, \frac14, \frac12, \frac34$ noktalarından geçer ve değerler $1, 0, -1, 0$'dır. Yani $n \equiv 1$ ya da $2 \pmod 4$ olduğunda $A_n \varphi(0) = 1/n$, diğer durumlarda $0$'dır.
2. Yörünge $S(x) \approx 3x^2$ hızıyla $0$'a yakınsar, bu yüzden $\sum_k x_k$ yaklaşık $2.128$'e yakınsar ve $A_n = (\sum_{k<n} x_k)/n$ olur.
3. $|\omega^n - 1| \le 2$ ve $|\omega - 1| = |e^{\pi i k \alpha}| \, |e^{\pi i k \alpha} - e^{-\pi i k \alpha}| = 2|\sin \pi k\alpha|$.
:::

::: answer chk:erg-invariant-integrals
1. $(1 - t)\varphi(0) + t\varphi(1)$, $t \in [0, 1]$ fonksiyonelleri. $0 < c < 1$ olmak üzere $\psi \ge 0$ fonksiyonu $[c^2, c]$ dışında sıfırsa, $\psi \circ f^k$ fonksiyonlarının destekleri yalnızca uç noktalarda çakışır. Bu yüzden $J(\psi) = J(A_n \psi) \le \|\psi\|/n$ olur ve $J$, $0$ ile $1$'in yakınında sıfır olan her fonksiyonu sıfırlar.
2. Köşegen yöntemi sayılabilir sonsuzlukta fonksiyonla başa çıkar. Sayılamaz sonsuzlukta alt dizi bu biçimde iç içe konamaz.
3. İki durumda da hayır: $T(\frac12) = L(\frac12) = 1$, yani $\frac12$ sabit değildir.
:::

::: answer chk:erg-unique
1. Tek noktalı bir uzayda yalnızca $J(\varphi) = \varphi(p)$ vardır, yani evet. İki noktalı bir uzayda her $t$ için $(1 - t)\varphi(p) + t\varphi(q)$ vardır, yani hayır.
2. Yalnızca tam sayı $\alpha$ için, o zaman $R_\alpha$ birim dönüşümdür. Aksi halde bir $\varphi$ için $\varphi(0) \ne \varphi(\alpha)$ olur.
3. @thm:erg-unique-uniform gereğince $\max_x A_n \varphi(x) \to J(\varphi) = 0$ ve $A_n \varphi \ge 0$.
:::

::: answer chk:erg-weyl
1. Sıralanmış $0, \frac13, \frac23$ noktaları iç maksimumlar olarak $\frac13, \frac13, \frac13$ verir, yani $D_3^* = \frac13$.
2. Hayır. $e^{2\pi i k/n} \to 1$ olduğundan 3. koşuldaki ortalamalar $1$'e yakınsar.
3. $x_{(i)} = x_{(i+1)}$ ise sayım bu noktada $2/N$ sıçrar ve @eq:erg-sorted ifadesinin $i$ ve $i + 1$ için iki terimi de sıçramayı kapsar.
:::

::: answer chk:erg-applications
1. $2^{10} = 1024$ sayısının ilk basamağı $1$'dir ve $10 \log_{10} 2 = 3.0103$ olduğundan $0.0103$ kesir kısmı $[0, \log_{10} 2)$ içindedir.
2. $3^n$ için evet, çünkü $\log_{10} 3$ irrasyoneldir ($3^q \ne 10^p$). $10^n$ için hayır: ilk basamağı her zaman $1$'dir.
3. Liflerden yay olanlar ayrıktır, bu yüzden her $k \ge 1$ için bunlardan $1/k$'den uzun olanların sayısı $k + 1$'den azdır. Her yay bir $1/k$'den uzundur.
:::

::: answer chk:erg-recurrence
1. Minimal kümeler $\{0\}$ ve $\{1\}$'dir. Diğer her yörünge $0$'a yakınsadığı için tekrarlayan noktalar $0$ ve $1$'dir.
2. Hayır. $M$ minimalse ve $p \in M$ yalıtılmış ise $f(p)$'nin yörüngesi $M$ içinde yoğundur, yani $p$'ye uğrar ve $p$ periyodiktir. O zaman $p$'nin yörüngesi kapalı bir değişmez alt kümedir, yani $M$'dir ve sonludur. Verilen küme sonsuzdur.
3. @fig:erg-minimal içindeki iten $\{0, \frac13, \frac23\}$ çevrimi, çemberin bir homeomorfizmasının minimal kümesidir ve üç noktası vardır.
:::

## Alıştırmalar

::: solution exr:erg-periodic-average
1. Yörüngenin ilk $mp$ noktası çevrimden $m$ kez geçer, bu yüzden toplam $m p J_x(\varphi)$ olur.
2. $0, \frac13, \frac23$ yörüngesi boyunca değerler $1, -\frac12, -\frac12$'dir. Yani $n \equiv 1 \pmod 3$ için $A_n = 1/n$, $n \equiv 2$ için $\frac1{2n}$, $n \equiv 0$ için $0$'dır.
:::

::: solution exr:erg-identity-integrals
1. $\varphi \circ \mathrm{id} = \varphi$ olduğundan değişmezlik kendiliğinden sağlanır. Sonlu bir kümede $J(1) = 1$ olan pozitif bir $J$, $t_i = J(\mathbf{1}_{\{i\}}) \ge 0$ ve $\sum_i t_i = 1$ ile $J(\varphi) = \sum_i t_i \varphi(i)$ biçimindedir.
2. Aynı nedenle. Birim dönüşüm ancak ve ancak $X$ tek noktalıysa tek türlü ergodiktir, çünkü $p \ne q$ iki nokta $\varphi(p)$ ve $\varphi(q)$ integrallerini verir.
:::

::: solution exr:erg-n-sevenths
1. Hayır. $[\frac1{14}, \frac2{14})$ aralığında hiç nokta yoktur, bu yüzden sayım oranı $\frac1{14}$ değil, $0$'dır.
2. $0, \frac17, \ldots, \frac67$ noktalarının her biri $10$ kez görünür. $x_{(1)} = 0$ noktasında @eq:erg-sorted ifadesinin ilk terimi $\frac1{70} - 0$, $x_{(10)} = 0$ noktasında $\frac{10}{70} = \frac17$'dir. Diğer terimler en çok $\frac17$'dir, bu yüzden kodun verdiği gibi $D_{70}^* = \frac17$ olur. Her $N$ için dizinin farklı noktaları arasındaki yaylar $\frac17$ ya da daha uzundur, yani $D_N^* \ge g_{\max}/2 \ge \frac1{14}$.
:::

::: solution exr:erg-benford-seven
1. @prop:erg-benford ispatına göre, $n \log_{10} 2 \bmod 1 \in [\log_{10} 7, \log_{10} 8)$ olduğunda basamak $7$'dir. Bu aralığın uzunluğu $\log_{10} \frac87 = 0.05799$'dur. $5797$ sayımı $0.05797 \cdot 10^5$'tir. En küçük $n$ değeri $46$'dır: $2^{46} = 70\,368\,744\,177\,664$ ve $46 \log_{10} 2 = 13.8474$.
2. Kesir kısmı $[\log_{10} 7.7, \log_{10} 7.8)$ içindeyken $2^n$ sayısı $77$ ile başlar, bu yüzden limit $\log_{10} \frac{78}{77} = 0.00560$'dır.
:::

::: solution exr:erg-tent-average
1. $T(\frac15) = \frac25$, $T(\frac25) = \frac45$ ve $T(\frac45) = \frac25$. $n = 2$'den itibaren yörünge $2$-çevrimi dolaşır, bu yüzden ortalamalar $\frac12 (\frac25 + \frac45) = \frac35$'e yakınsar.
2. @prop:orb-tent-logistic gereğince $L^k(h(y)) = h(T^k y)$, yani iki toplam terim terim eşittir.
3. $0.3$'e en yakın çift duyarlıklı sayı, bir tam sayı $m$ için $m/2^{54}$'tür. $2y$ ve $2 - 2y$ kayan noktada kesindir ve paydayı yarıya indirir, bu yüzden $53$ adımdan sonra nokta $\frac12$'in, sonra $1$'in, sonra $0$'ın katı olur. Yörünge $0$ sabit noktasında kalır ve ortalamaları $0$'a yakınsar. Bu, @pit:erg-float-orbit durumunun en kötü biçimidir.
:::

::: solution exr:erg-unique-not-minimal
1. $\varphi \in C[0, 1]$ olsun. Düzgün süreklilikten, her $x$ için $|\varphi(x/2^k) - \varphi(0)| \le \sup_{|t| \le 2^{-k}} |\varphi(t) - \varphi(0)|$ olur ve bu ifade $0$'a yakınsar. Yani $A_n \varphi \to \varphi(0)$ yakınsaması düzgündür ve @thm:erg-unique-uniform içindeki ters yön tek türlü ergodikliği verir. $\{0\}$ kümesi kapalı ve değişmezdir, bu yüzden $[0, 1]$ minimal değildir.
2. $f(x) = x + c \sin^2 \pi x \bmod 1$ alın, burada $0 < c < 1/\pi$, böylece $F' > 0$ olur. Tek sabit noktası $0$'dır ve her yörünge $0$'a yakınsar. Her yörünge kapalı bir $K \subset (0, 1)$ yayına en çok $C(K)$ kez uğrar, bu yüzden her değişmez integral $K$ üzerinde desteklenen fonksiyonları sıfırlar ve $J(\varphi) = \varphi(0)$ olur.
:::

::: solution exr:erg-logistic-invariance
1. $\frac2\pi \arcsin \sqrt c$ ifadesinin türevi $\frac2\pi \cdot \frac1{\sqrt{1 - c}} \cdot \frac1{2\sqrt c} = \rho(c)$'dir ve iki taraf da $c = 0$'da sıfırdır.
2. $4x(1 - x) \le c$ eşitsizliği ancak ve ancak $x \le u$ ya da $x \ge 1 - u$ ise sağlanır, burada $u$ ve $1-u$, $4x^2 - 4x + c$ polinomunun kökleridir. Simetriden ters görüntünün kütlesi $\frac4\pi \arcsin \sqrt u$'dur. $\theta = \arcsin \sqrt u \le \frac\pi4$ olsun. O zaman $\sin 2\theta = 2\sqrt{u(1 - u)} = \sqrt{L(u)} = \sqrt c$, yani $2\theta = \arcsin \sqrt c$ ve kütleler eşittir. Farklar her $[a, b]$ aralığını verir.
:::

::: solution exr:erg-doubling-many
1. Her periyodik yörünge @prop:erg-periodic-integral gereğince bir tane verir ve $D$'nin her periyotta periyodik yörüngesi vardır (@prop:orb-doubling-periodic).
2. $D^k(x)$, en az $j$ sıfır kalmış bir sıfır bloğundayken $D^k(x) < 2^{-j}$ olur ve $\cos 2\pi D^k(x)$ değeri $1$'e yakındır. $j$ çifti kalmış bir $01$ bloğunun içinde $D^k(x)$, $\frac13$ ya da $\frac23$'den en çok $2^{-2j}$ uzaktadır ve orada kosinüs $-\frac12$'dir. $m_k = k!$ ile $k$-inci blok en az $k!$ basamaklıdır ve önceki bloklar toplamda en çok $2 \sum_{j<k} j! \le 4 (k-1)!$ basamaklıdır. Yani $n$ anında biten blok, ilk $n$ basamağın en az $k/(k + 4)$'lük bölümünü oluşturur. Bu yüzden sıfır bloklarının sonundaki ortalamalar $1$'e, diğer blokların sonundakiler $-\frac12$'e yakınsar. $k$'lerin oranı sıfıra giden bir kısmı dışında $-\frac12 \le \cos 2\pi D^k(x) \le 1$ olduğundan bunlar alt ve üst limitlerdir.
:::

::: solution exr:erg-kac-two-state
1. İlk dönüş $1 - a$ olasılıkla tek bir adım sürer. $k \ge 2$ için zincir ikinci duruma gitmeli, orada $k - 2$ adım kalmalı ve geri dönmelidir. Olasılık $a (1 - b)^{k-2} b$'dir.
2. Ortalama $(1 - a) + a \sum_{k \ge 2} k (1 - b)^{k-2} b = (1 - a) + a(1 + 1/b) = 1 + a/b$'dir. $q_1 = b/(a + b)$ olduğundan bu, $(a + b)/b = 1/q_1$'dir.
:::

::: solution exr:erg-sqrt-n
1. $\sqrt n - m \in [a, b)$ ifadesi $(m + a)^2 \le n < (m + b)^2$ demektir. Bu aralığın uzunluğu $2m(b - a) + b^2 - a^2$'dir ve en çok $1$ hata ile bu kadar tam sayı içerir.
2. $M^2 \le N < (M + 1)^2$ için tam bloklar $m < M$ toplam olarak $(b - a) M^2 + O(M)$ katkı yapar, son blok ise en çok $2M + 1$. $N = M^2 + O(M)$'ye bölmek, $a, b$'ye göre düzgün olarak $b - a + O(1/M)$ verir.
3. $\log n \bmod 1 \in [0, \frac12)$ olan değerler $[e^m, e^{m + 1/2})$ aralığındaki $n$'lerdir. $N = \lfloor e^{m + 1/2} \rfloor$ için oranları $(e^{1/2} - 1)/(e^{1/2} - e^{-1/2}) = 0.62$'ye yakınsar, $\frac12$'e değil.
:::

::: solution exr:erg-compute
1. Altın oran için $N D_N^* = 1.098, 2.078, 1.347, 2.908, 2.613$, $\sqrt2$ için $1.289, 1.893, 1.908, 2.511, 2.821$'dir. İkisi de yaklaşık $\log N$ gibi büyür ve altın oran için $N D_N^* / \log N$ değeri $\frac12$'in altında kalır. İki sayının da kısmi bölümleri sınırlıdır.
2. İki tablo birbiriyle uyuşur ve @sec:erg-applications kısmındaki sayımları verir. $4 \le n \le 10^5$ için en yakın yaklaşım $1.66 \times 10^{-6}$'dır.
3. Sade toplam $10^6$'yı $1.61 \times 10^{-4}$ kadar ıskalar, telafili toplam ise son bite kadar $10^6$ verir.
:::

::: solution exr:erg-lean
```lean
import Mathlib.Dynamics.BirkhoffSum.Basic

open Function

/-- At a fixed point the Birkhoff sum over `n` steps is `n • g x`. -/
theorem birkhoffSum_fixed {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x := by
  induction n with
  | zero => simp
  | succ n ih => rw [birkhoffSum_succ_apply, ih, (h.iterate n).eq, succ_nsmul]

/-- The same statement from Mathlib. -/
example {α M : Type*} [AddCommMonoid M] {f : α → α} {x : α}
    (h : IsFixedPt f x) (g : α → M) (n : ℕ) :
    birkhoffSum f g n x = n • g x :=
  h.birkhoffSum_eq g n
```

Adımda $x$ noktasının her yinelemenin sabit noktası olduğu, yani `IsFixedPt.iterate` kullanılır. Bu yüzden yeni terim `g (f^[n] x)`, `g x`'e eşittir. Bu, @exr:erg-periodic-average alıştırmasının $p = 1$ için 1. maddesidir. Dosya Mathlib ile kontrol edildi.
:::

::: solution exr:erg-krylov-limits
1. Weierstrass teoremi gereğince polinomlar $C[0, 1]$ içinde yoğundur ve bir polinomun ortalamaları, her $x^m$'inkiler yakınsadığında yakınsar. $x^0, x^1, x^2, \ldots$ için alt diziyi köşegen yöntemiyle seçin. İspatın geri kalanı değişmez.
2. $A_{n_i} \varphi(x) \to c$ ise @thm:erg-krylov-bogolyubov teoremini $x_i = x$ ve $n_i$ için uygulayın. Daha ileri bir alt dizi bir değişmez integral $J$ verir ve $J(\varphi) = c$ olur.
3. Sınırlı $A_n \varphi(x)$ dizisinin her yığılma noktası ortak değer $J(\varphi)$'dir, bu yüzden dizi yakınsar.
:::

::: solution exr:erg-strictly-ergodic
1. Bu, @thm:erg-unique-uniform ifadesinin maksimum açıkça yazılmış biçimidir. @thm:erg-krylov-bogolyubov teoremini kullanarak çelişki yoluyla ispatlayın.
2. $x \in X$ ve $U$ boş olmayan bir açık küme olsun. $U$ dışında sıfır olan ve özdeş olarak $0$ olmayan bir $\psi \ge 0$ seçin. O zaman $A_n \psi(x) \to J(\psi) > 0$, yani bir $k$ için $f^k(x) \in U$ olur. Her açık küme yörüngeyle kesişir.
3. $\psi(x_0) = 2c > 0$ olan bir $\psi \ge 0$ ve $U = \{\psi > c\}$ alın. Her yörünge $U$ ile kesişir, bu yüzden $f^{-j}(U)$ açık kümeleri $X$'i örter ve kompaktlıktan $j \le N$ yeter. O zaman $\sum_{j \le N} \psi \circ f^j \ge c$ olur ve değişmezlik $(N + 1) J(\psi) \ge c$ verir. $x \mapsto x/2$ için $x > 0$ noktalarının yörüngeleri $(x, 1]$ aralığına uğramaz ve $\psi$ fonksiyonu $0$'da sıfırsa $J(\psi) = \psi(0) = 0$ olur.
:::

::: solution exr:erg-weyl-torus
1. @thm:erg-weyl ispatı, $e_k(x) e_l(y)$ çarpımlarıyla aynen geçerlidir. Bunların bileşimleri, her değişkende periyodu $1$ olan sürekli fonksiyonlar içinde yoğundur (@thm:sw-stone-weierstrass) ve $[a, b) \times [c, d)$ kutuları sürekli fonksiyonlar arasına sıkıştırılır.
2. $k\alpha + l\beta \notin \mathbb{Z}$ olduğunda $e^{2\pi i n (k\alpha + l\beta)}$ ifadesinin $n \le N$ üzerinden ortalaması geometrik toplamdan dolayı $0$'a yakınsar, aksi halde $1$'dir.
3. $k(\sqrt2 - 1) + l(\sqrt3 - 1) = m$ ise $k\sqrt2 + l\sqrt3$ bir tam sayıdır. Karesini almak $2k^2 + 3l^2 + 2kl\sqrt6$ verir, yani $kl = 0$ olur ve $\sqrt2$ ile $\sqrt3$ irrasyonel olduğundan $k = l = 0$ çıkar. Böylece yörünge eşit dağılımlıdır, her kutu, istediğimiz kadar büyük indisli yörünge noktaları alır ve $(0, 0) \in \omega((0, 0))$ olur.
:::

::: solution exr:erg-recurrence-proofs
1. Her $Y_m$ boş olmayan, kapalı ve değişmezdir, bu yüzden kompaktlıktan $M = \bigcap_m Y_m$ de öyledir. Boş olmayan, kapalı ve değişmez bir $K \subsetneq M$ olsaydı, $x \in M \setminus K$ ve $x \in U_m$, $U_m \cap K = \emptyset$ olan bir $U_m$ seçilirdi. O zaman $K \subseteq Y_{m-1}$ kümesi $U_m$ ile kesişmez, bu yüzden yapıdan $Y_m$ de $U_m$ ile kesişmez. Bu, $x \in M \subseteq Y_m$ ile çelişir.
2. $M \setminus \bigcup_{n \ge 0} f^{-n}(U)$ kümesi kapalı ve değişmezdir ve $U \cap M \ne \emptyset$ ile kesişmez. Minimallikten boştur. Yani $f^{-n}(U)$ açık kümeleri kompakt $M$ kümesini örter ve sonlu sayıda tanesi yeter.
3. Madde 2'yi $f^k(x) \in M$ noktasına uygulayın: $0 \le j \le N$ olan bir $f^{k + j}(x)$, $U$ içindedir.
:::

::: solution exr:erg-weyl-paper
1. Weyl, bir aralığın gösterge fonksiyonunu alttan ve üstten sürekli fonksiyonlarla, bunları da trigonometrik polinomlarla yaklaşık olarak ifade eder. @thm:erg-weyl ispatının (3)'ten (1)'i çıkaran kısmında da böyle yapılır. Adımlar aynıdır, yalnızca Riemann integrali dilindedir.
2. $u_n = e^{2\pi i k n^2 \alpha}$ ve $1 \le H \le N$ olsun. $\sum_{n \le N} u_n$ toplamını $u_{n + h}$, $0 \le h < H$, kaymaları üzerinden bir ortalama olarak yazıp Cauchy-Schwarz eşitsizliğini uygulamak şunu verir:
$$ \Bigl| \frac1N \sum_{n \le N} u_n \Bigr|^2 \le \frac{C}{H} + \frac{C}{H} \sum_{h = 1}^{H} \Bigl| \frac1N \sum_{n \le N} u_{n + h} \overline{u_n} \Bigr| + \frac{CH}{N} . $$
Burada $u_{n + h} \overline{u_n} = e^{2\pi i k (2hn\alpha + h^2\alpha)}$ olup $n$ üzerinden ortalaması en çok $1/(N |\sin 2\pi h k \alpha|)$'dır. $H$ sabitken $N \to \infty$, sonra $H \to \infty$ alın.
:::

::: solution exr:erg-birkhoff-paper
1. Birkhoff'un tekrarlayan hareketleri, @exr:erg-recurrence-proofs alıştırmasının 3. maddesindeki düzgün tekrarlayan noktalardır. Bunların her biri bir minimal kümededir: yörünge kapanışında. @def:erg-recurrent daha azını ister: yalnızca yörüngenin başlangıcının yakınına dönmesini, aralıklar için bir sınır olmadan.
2. Birkhoff, mümkün olduğu sürece daha küçük kapalı değişmez kümelere geçer ve bir tabanın sayılabilirliği süreci bitirir. Madde 1 aynı fikri tabanla indislenmiş tek bir dizi olarak düzenler. Zorn lemması onun yerine bir maksimal eleman koyar.
:::

---
title: Çözümler
source: content/G17-geometric-group-theory/01-cayley-graphs/solutions.md
source_hash: "eed30b35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wmet-opening
1. $4$ adımda $10 = 3 + 3 + 2 + 2$ ve $\lceil \frac{10}{3} \rceil = 4$.
2. $4 \cdot 3^3 = 108$.
3. $5$ adım, örneğin $5 + 5 + 1 + 1 + 1$ ya da $5 + 5 + 5 - 1 - 1$.
:::

::: answer chk:wmet-length
1. $7$. $0$ ve $-1$ harfleri hiçbir şeyi değiştirmez.
2. Birbirinden farklı her iki elemanın uzaklığı $1$'dir.
3. $(1\ 3) = (1\ 2)(2\ 3)(1\ 2)$ elemanının uzunluğu $3$'tür. Bu eleman tektir, bu yüzden uzunluğu tektir ve bir üreteç değildir.
:::

::: answer chk:wmet-graph
1. $s \ne 1$ elemanının mertebesi $2$ ise ya da $s^{-1}$, $S$'nin başka bir elemanı ise.
2. $3.5$.
3. $\binom{4}{2} = 6$.
4. $S = \{ 2, 3 \}$. $2$ üreteci $\{0, 2, 4\}$ ve $\{1, 3, 5\}$ üçgenlerini, $3$ ise bunların arasındaki üç ayrıtı verir.
:::

::: answer chk:wmet-loops
1. İki, iki yanındaki kareler.
2. $5$ köşe, $5$ ayrıt ve $5$ disk.
3. $gr_i$'de biter ve $r$'nin geri kalanı $g$'ye geri götürür.
4. Burada $\beta(u) = a^2$, $\beta(v) = a^3$ ve $\alpha(a) = u^{-1}v$. Dolayısıyla $\mathbb{Z} = \langle u, v \mid u^{-1}(u^{-1}v)^2, \ v^{-1}(u^{-1}v)^3 \rangle$.
:::

::: answer chk:wmet-dehn
1. $2$. @eq:wmet-commutator-powers gereğince iki bağıntı sözcüğü yeter. @prop:wmet-area-square ispatında kelime $Z^2$'ye gider, bu yüzden bir tane yetmez.
2. $k \ge 0$ için $k$. $\langle a \rangle$ serbest grubunda $a^{\pm 3}$'ün $N$ eşleniğinin çarpımı, $|j| \le N$ olmak üzere $a^{3j}$'dir.
3. Evet, $f(n) = 5n + 3$ ile @thm:wmet-word-problem gereğince.
:::

::: answer chk:wmet-index
1. $3 \cdot 1 + 1 = 4$ üreteçli ve $3$ bağıntı sözcüklü bir sunum.
2. Hayır. $\mathbb{Z}^2$'de sonlu indeksli bir alt grup $\mathbb{Z}^2$'ye, $\mathbb{Z}$'de ise $\mathbb{Z}$'ye izomorftur.
3. Üç, $\mathbb{Z}/2$ üzerine örten üç homomorfizmanın çekirdekleri.
:::

::: answer chk:wmet-gallery
1. $z^2$'dir: $y$ okunduğunda iki $x$ harfi $p = 2$ yapmıştır.
2. $l = 0$, $r = 4$ ve $p = 0$, bu yüzden uzunluk $2 + 4 + 4 = 10$'dur.
3. $u \mapsto \frac12(2u + 1) = u + \frac12$.
4. Hayır. $t$'yi $1$'e ve $a$'yı $0$'a göndermek $\mathbb{Z}$'ye bir homomorfizma verir, bu yüzden $|t^k| = |k|$.
:::

::: answer chk:wmet-residual
1. Örneğin $(\mathbb{Z}/4)^2$, çünkü $6$, $4$'e bölünmez.
2. $\{0, 1, 2\}$ kümesinin $\sigma_a(1) = 0$ ve $\sigma_b(2) = 1$ olan permütasyonları, örneğin $(0\ 1)$ ve $(1\ 2)$ transpozisyonları.
3. Hayır. $(v_0, v_1, v_2, \dots) \mapsto (v_1, v_2, \dots)$ dönüşümü örtendir ve birebir değildir.
:::

::: answer chk:wmet-computing
1. $4 \cdot b(2) = 4 \cdot 17 = 68$.
2. Farklı kelimeler aynı elemanı adlandırabilir. Arama bunların her birini sayardı.
3. $l = -2$ ve $r = 5$, bu yüzden uzunluk $3 + 7 + \min(9, 5) = 15$'tir.
:::

## Alıştırmalar

::: solution exr:wmet-two-five
Yuvarın $13$ elemanı vardır: uzunluğu en çok $1$ olan $0$, $\pm 2$, $\pm 5$ ve uzunluğu $2$ olan $\pm 4$, $\pm 3$, $\pm 7$, $\pm 10$. $1$ sayısı yuvarda değildir. Uzunluğu $3$'tür, çünkü $1 = 5 - 2 - 2$.
:::

::: solution exr:wmet-plane-sphere
$(1, 0)$ ve $(0, 1)$ için $(p, q)$'nun uzunluğu $|p| + |q|$'dur. $|p| + |q| = n$ olan noktalar bir karenin dört kenarı üzerindedir ve her köşe bir kenara sayılırsa her kenarda $n$ nokta vardır. Dolayısıyla $4n$ tane nokta vardır.

$(1, 1)$ de varsa bir adım $p$, $q$ ve $p - q$'nun her birini en çok $1$ değiştirir. Bu yüzden $(p, q)$'nun uzunluğu en az $m = \max(|p|, |q|, |p - q|)$'dur. Uzunluk $m$'dir: $p$ ve $q$ aynı işaretliyse köşegen adımı olabildiğince çok kullanın, değilse yalnızca öteki adımları kullanın. $m = n$ ve $p, q \ge 0$ olan noktalar $2n + 1$ tanedir, aynı sayıda noktada $p, q \le 0$'dır ve $2(n - 1)$ noktada $p$ ile $q$ ters işaretlidir. Hepsi birlikte $6n$ tanedir. $2$ yarıçaplı yuvar birinci durumda $13$ noktalı bir kare, ikinci durumda $1 + 6 + 12 = 19$ noktalı bir altıgendir.
:::

::: solution exr:wmet-six
$(1, 0)$ ve $(0, 1)$ için çizge bir üçgen prizmadır: birinci bileşenin iki değeri için iki üçgen ve bunların arasında üç ayrıt. $(1, 1)$ elemanının mertebesi $6$'dır, bu yüzden grubu üretir ve çizge bir altıgendir.
:::

::: solution exr:wmet-loop-eight
$x^2y^2x^{-2}y^{-2}$ kelimesini alın. $n = 2$ ile @prop:wmet-area-square gereğince alanı $4$'tür.
:::

::: solution exr:wmet-triangle-tree
$u$'nun ayrıtları $g$, $gu$ ve $gu^2$'yi birleştirir, bu yüzden her $g\langle u \rangle$ yan kümesi için bir üçgen oluştururlar ve farklı yan kümeler ayrıktır. Her $g$ köşesinde bir ayrıt daha vardır, $g$'den $gc$'ye giden ayrıt. Bu ayrıt başka bir yan kümeye götürür, çünkü $c \notin \langle u \rangle$.

$T$, üçgenler büzüldükten sonraki çizge olsun. $T$ bağlantılıdır, çünkü Cayley çizgesi bağlantılıdır. $T$'de, belki başlangıç noktası dışında, hiçbir ayrıtın ardından kendisinin gelmediği $k \ge 1$ ayrıtlı kapalı bir yol olduğunu varsayalım. Bu yolu Cayley çizgesine yükseltin. $c$ etiketli iki ayrıt arasında yükseltme bir üçgenin bir kenarı boyunca ilerler, çünkü aksi hâlde aynı ayrıtı yeniden kullanırdı. Dolayısıyla okunan kelime şudur:
$$ c \, u^{e_1} c \, u^{e_2} \cdots c \, u^{e_{k-1}} c , \quad e_i = \pm 1 , $$
ve yükseltme başladığı üçgende biter. Bu yüzden bu kelime $\langle u \rangle$ içindedir. Ama bu kelime, serbest çarpımın ilk harfi $c$ olan bir normal biçimidir (@prop:svk-reduced-words), bu yüzden $\langle u \rangle$ içinde değildir. Bu bir çelişkidir ve $T$ bir ağaçtır.
:::

::: solution exr:wmet-more-isometries
$n \mapsto -n$ dönüşümü $|m - n|$'yi korur ve $0$'ı sabit bırakır. $0$'ı sabit bırakan bir $n \mapsto k + n$ soldan çarpmasında $k = 0$'dır ve bu çarpma özdeşliktir.

$\varphi$ bir izometri ve $c = \varphi(0)$ olsun. O zaman $\varepsilon = \pm 1$ olmak üzere $\varphi(1) = c + \varepsilon$ olur. $\psi(n) = \varepsilon(\varphi(n) - c)$ dönüşümü $0$ ile $1$'i sabit bırakan bir izometridir. Dolayısıyla $|\psi(n)| = |n|$ ve $|\psi(n) - 1| = |n - 1|$. $\psi(n) = -n$ için ikinci denklem $n = 0$ verir. Bu yüzden $\psi(n) = n$ ve $\varphi(n) = c + \varepsilon n$. İzometriler $n \mapsto \pm n + c$ dönüşümleridir.
:::

::: solution exr:wmet-heisenberg-plane
Bir $x^{\pm 1}$ ya da $y^{\pm 1}$ harfi $p$ bileşenini en çok $1$ değiştirir, bu yüzden $|x^k| \ge |k|$ ve $|x^k| = |k|$. Dolayısıyla $\langle x \rangle$ için $\Delta(n) = n$ olur.

$x$ ve $z$ elemanları değişmelidir ve $x^iz^j = (i, 0, j)$. Dolayısıyla $\langle x, z \rangle \cong \mathbb{Z}^2$ ve $z^k$'nin bu alt grupta $x, z$ üreteçleri için uzunluğu $k$'dir. $H(\mathbb{Z})$'de @prop:wmet-heisenberg-centre gereğince $|z^{n^2}| \le 4n$ olur. Bu yüzden $\Delta(4n) \ge n^2$ ve hiçbir $\Delta(n) \le Cn$ sınırı geçerli değildir.
:::

::: solution exr:wmet-rationals
$\varphi$, $\mathbb{Q}$'dan $m$ elemanlı sonlu bir gruba bir homomorfizma olsun. $g \in \mathbb{Q}$ için $g = m \cdot \frac{g}{m}$, bu yüzden $\varphi(g) = \varphi(\frac{g}{m})^m = 1$ olur. Dolayısıyla sonlu gruplara giden bütün homomorfizmalar aşikârdır ve $\mathbb{Q}$ rezidüel sonlu değildir.

$\varphi \colon \mathbb{Q} \to \mathbb{Q}$ bir homomorfizma ve $c = \varphi(1)$ olsun. $n \varphi(\frac{m}{n}) = \varphi(m) = mc$ eşitliğinden $\varphi(q) = cq$ elde ederiz. $\varphi$ örtense $c \ne 0$'dır ve $\varphi$ birebirdir. Dolayısıyla $\mathbb{Q}$ Hopf özelliklidir. @thm:wmet-malcev yalnızca bir yönde geçerlidir: Hopf özellikli bir grubun rezidüel sonlu olduğunu söylemez.
:::

::: solution exr:wmet-finite-dehn
Sunum $\langle S \mid R \rangle$ olsun. Her $g \in G$ için $g$'yi adlandıran bir $v_g$ kelimesi seçin, $v_1$ boş olsun. $w = x_1 \cdots x_n$, $G$'de $w = 1$ olan bir kelime ve $g_i$, $x_1 \cdots x_i$ kelimesinin adlandırdığı eleman olsun. O zaman $g_0 = g_n = 1$ ve şu eşitlik geçerlidir:
$$ w = \prod_{i=1}^{n} v_{g_{i-1}} x_i v_{g_i}^{-1} \quad \text{şurada: } F(S) . $$
Her çarpan $1$'i adlandırır ve $g \in G$ ile bir $x$ harfi için en çok $2|S| \cdot |G|$ tane olan $v_g x v_{gx}^{-1}$ kelimelerinden biridir. $C$ bunların alanlarının en büyüğü olsun. O zaman $\operatorname{Area}(w) \le Cn$, bu yüzden $\delta(n) \le Cn$ olur.
:::

::: solution exr:wmet-extension
$N = \langle X \mid P \rangle$ ve $G/N = \langle Y \mid Q \rangle$ sonlu sunumlar olsun. Her $y \in Y$ için $G$'nin, $y$'nin yan kümesinde olan bir elemanını seçin ve onu da $y$ ile gösterin. $q \in Q$ için $q$ kelimesi $G$'de $N$'nin bir elemanını adlandırır. Bu eleman için $X$'te bir $v_q$ kelimesi seçin. $x \in X$, $y \in Y$ ve $\varepsilon = \pm 1$ için $X$'te $y^{\varepsilon} x y^{-\varepsilon} \in N$ elemanını adlandıran bir $w_{x,y,\varepsilon}$ kelimesi seçin. $\Gamma$, üreteçleri $X \cup Y$ olan ve sonlu sayıdaki bağıntı sözcükleri şunlar olan grup olsun:
$$ P , \quad q v_q^{-1} , \quad y^{\varepsilon} x y^{-\varepsilon} w_{x,y,\varepsilon}^{-1} . $$
Bütün bağıntı sözcükleri $G$'de $1$'i adlandırır, bu yüzden bir $\pi \colon \Gamma \to G$ homomorfizması vardır. Bu homomorfizma örtendir, çünkü $X$, $N$'yi üretir ve $Y$, $G$'yi $N$ modülünde üretir.

$\pi(\gamma) = 1$ olsun ve $M$, $\Gamma$'nın $X$ tarafından üretilen alt grubu olsun. Son bağıntı sözcükleri gereğince $M$ normaldir. $\Gamma/M$ grubu $Y$ tarafından üretilir ve $Q$ bağıntı sözcükleri onda geçerlidir. Bu yüzden @thm:pres-dyck gereğince $y$ harflerini koruyan örten bir $G/N \to \Gamma/M$ homomorfizması vardır. Bunun $\Gamma/M \to G/N$ ile bileşkesi özdeşliktir, bu yüzden $\Gamma/M \to G/N$ bir izomorfizmadır. Dolayısıyla $\gamma \in M$. Aynı şekilde $P$ bağıntı sözcükleri $M$'de geçerlidir, bu yüzden $x$ harflerini koruyan örten bir $N \to M$ homomorfizması vardır ve $\pi \colon M \to N$ bir izomorfizmadır. Dolayısıyla $\gamma = 1$ ve $\pi$ bir izomorfizmadır.

Son iddia için $H \le G$ sonlu indeksli olsun ve sonlu bir sunumu olsun. @lem:wmet-finitely-many gereğince $H$, $G$'nin sonlu indeksli bir $N$ normal alt grubunu içerir. @thm:wmet-finite-index gereğince $N$ sonlu sunumludur. Sonlu $G/N$ grubu da sonlu sunumludur, bu yüzden birinci kısım uygulanır.
:::

::: solution exr:wmet-simple-group
$G = \langle S \mid R \rangle$, $S$ ve $R$ sonlu olmak üzere basit olsun, dolayısıyla $G \ne 1$. $w$ bir kelime olsun. $G$'de $w = 1$ ise $\langle S \mid R \cup \{w\} \rangle$ grubu $G$'dir. $w \ne 1$ ise bu grup aşikârdır, çünkü $w$'nin $G$'deki normal kapanışı $G$'dir. O hâlde iki aramayı dönüşümlü olarak yürütün. Birincisi $R$'nin elemanlarının ve terslerinin eşleniklerinin çarpımlarını listeler ve $w$'nin indirgenmiş biçimi ortaya çıkarsa durur. İkincisi $R \cup \{w\}$'nin elemanlarının ve terslerinin eşleniklerinin çarpımlarını listeler ve her $s \in S$ harfi ortaya çıkmış olduğunda durur. $G$'de $w = 1$ ise yalnızca birincisi durur. $w \ne 1$ ise yalnızca ikincisi durur.
:::

::: solution exr:wmet-automorphisms
$\alpha \ne \mathrm{id}$ bir otomorfizma olsun. $\alpha(g) \ne g$ olan bir $g$ seçin ve $h = g^{-1}\alpha(g) \ne 1$ olsun. $G$ rezidüel sonlu olduğundan, sonlu $m$ indeksli bir alt grup $h$'yi içermez. $K$, $G$'deki $m$ indeksli bütün alt grupların kesişimi olsun. @lem:wmet-finitely-many gereğince bunlardan yalnızca sonlu sayıda vardır, bu yüzden $K$ sonlu indekslidir. $G$'nin her otomorfizması $m$ indeksli alt grupları permüte eder, bu yüzden $K$'yi $K$ üzerine örten olarak götürür. Özel olarak $x \mapsto kxk^{-1}$ otomorfizmaları gereğince $K$ normaldir.

Dolayısıyla $G$'nin her otomorfizması sonlu $G/K$ grubunun bir otomorfizmasını verir ve bu, sonlu bir gruba giden bir $\operatorname{Aut}(G) \to \operatorname{Aut}(G/K)$ homomorfizmasıdır. $\alpha$'nın görüntüsü $gK$'yi $\alpha(g)K$'ye gönderir. Bu $gK$ değildir, çünkü $g^{-1}\alpha(g) = h \notin K$. Dolayısıyla $\alpha$ özdeşliğe gitmez.
:::

::: solution exr:wmet-heisenberg-spheres
`examples/G17/cayley/` içindeki program @alg:wmet-ball algoritmasını $(p, q, r)$ normal biçimiyle kullanır.

| Uzunluk | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $x, y$ | 1 | 4 | 12 | 36 | 82 | 164 | 294 | 476 | 724 | 1052 |
| $x, y, z$ | 1 | 6 | 22 | 54 | 106 | 190 | 318 | 502 | 754 | 1086 |

İkinci liste $1$ uzunluğundan başlayarak daha büyüktür, çünkü $z$ yeni bir kestirme yoldur. Ama oran $2$ uzunluğunda en büyüktür, orada $\frac{22}{12} \approx 1.83$'tür, sonra $\frac{1086}{1052} \approx 1.03$'e iner. $x$ ve $y$ için $|z| = 4$ olduğundan @prop:wmet-change-generators $C = 4$ verir. Birinci listenin $b$ yuvarları ve ikincinin $b'$ yuvarları için bu, $b(n) \le b'(n) \le b(4n)$ demektir. Örneğin $2$ yarıçaplı yuvarların $17$ ve $29$ elemanı vardır ve $b(8) = 1793$'tür.
:::

::: solution exr:wmet-lean-heisenberg
İlk üç teorem, matrislerin kuvvetlerini tümevarımla verir. Her birinin son adımında `simp` iki matrisi çarpar ve dokuz elemanı karşılaştırır. Dördüncü teorem kuvvetleri çarpar.

```lean
import Mathlib

abbrev M3 := Matrix (Fin 3) (Fin 3) ℤ
def X : M3 := !![1, 1, 0; 0, 1, 0; 0, 0, 1]
def Y : M3 := !![1, 0, 0; 0, 1, 1; 0, 0, 1]
def Z : M3 := !![1, 0, 1; 0, 1, 0; 0, 0, 1]

theorem X_pow (n : ℕ) : X ^ n = !![1, (n : ℤ), 0; 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, X]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Y_pow (n : ℕ) : Y ^ n = !![1, 0, 0; 0, 1, (n : ℤ); 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Y]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem Z_pow (n : ℕ) : Z ^ n = !![1, 0, (n : ℤ); 0, 1, 0; 0, 0, 1] := by
  induction n with
  | zero => ext i j; fin_cases i <;> fin_cases j <;> simp
  | succ n ih =>
    rw [pow_succ, ih, Z]
    ext i j; fin_cases i <;> fin_cases j <;>
      simp [Matrix.mul_apply, Fin.sum_univ_three, add_comm]

theorem X_pow_mul_Y_pow (n m : ℕ) :
    X ^ n * Y ^ m = Z ^ (n * m) * Y ^ m * X ^ n := by
  rw [X_pow, Y_pow, Z_pow]
  ext i j; fin_cases i <;> fin_cases j <;>
    simp [Matrix.mul_apply, Fin.sum_univ_three]

theorem commutator_pow {G : Type*} [Group G] (x y z : G) (n m : ℕ)
    (h : x ^ n * y ^ m = z ^ (n * m) * y ^ m * x ^ n) :
    x ^ n * y ^ m * (x ^ n)⁻¹ * (y ^ m)⁻¹ = z ^ (n * m) := by
  rw [h]; group
```

Matrislerin determinantı $1$'dir, bu yüzden $\mathrm{GL}(3, \mathbb{Z})$ grubundadırlar. Orada son teorem uygulanır ve dördüncü teoremle birlikte $X^nY^mX^{-n}Y^{-m} = Z^{nm}$ verir.
:::

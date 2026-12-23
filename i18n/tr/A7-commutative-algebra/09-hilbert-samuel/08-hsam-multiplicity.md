---
title: "Katlılık"
source: content/A7-commutative-algebra/09-hilbert-samuel/08-hsam-multiplicity.md
source_hash: "a410f342"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert-Samuel polinomunun derecesi boyuttur. Baş katsayısı, noktanın ne kadar tekil olduğunu söyler. Bir faktöriyel bu katsayıyı bir tam sayıya dönüştürür.

::: definition def:hsam-multiplicity (Katlılık)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan bir yerel Noether halkası, $\mathfrak{q}$ bir tanım ideali ve $M$ sonlu üreteçli bir $A$-modülü olsun. $e(\mathfrak{q}, M)$ katlılığı, $\chi_{\mathfrak{q}, M}(n)$ içinde $n^d$'nin katsayısının $d!$ katıdır. $e(A) = e(\mathfrak{m}, A)$ sayısına, $A$ için **yerel halkanın katlılığı** (multiplicity of a local ring) denir.
:::

::: lean def:hsam-multiplicity
:::

Demek ki $e(\mathfrak{q}, M) = \lim_{n \to \infty} d!\,\ell(M/\mathfrak{q}^nM)/n^d$ olur; @cor:hsam-module-dimension gereğince $d(M) \le d$ olduğundan limit vardır. Çarpan $d(M)$'yi değil $d = \dim A$'yı kullanır ve bu, sayıyı toplamsal yapar. @cor:hsam-completion gereğince $e(\hat{A}) = e(A)$ olur.

::: proposition prop:hsam-multiplicity-rules (Katlılığın kuralları)
$A$, $\mathfrak{q}$, $M$ ve $d$, @def:hsam-multiplicity tanımındaki gibi olsun.

1. $e(\mathfrak{q}, M)$ bir tam sayıdır ve en az $0$'dır. Ancak ve ancak $d(M) = d$ ise pozitiftir. Özel olarak $e(\mathfrak{q}, A) \ge 1$ olur.
2. $0 \to N \to M \to L \to 0$, sonlu üreteçli modüllerin bir tam dizisi ise $e(\mathfrak{q}, M) = e(\mathfrak{q}, N) + e(\mathfrak{q}, L)$ olur.
3. $\mathfrak{q} \subseteq \mathfrak{q}'$ tanım idealleri ise $e(\mathfrak{q}, M) \ge e(\mathfrak{q}', M)$ olur.
:::

::: proof
1. Derecesi en çok $j \ge 1$ olan ve $bn^j$ terimini içeren bir polinomun $h(n + 1) - h(n)$ farkını almak, derecesi en çok $j - 1$ olan ve $jbn^{j - 1}$ terimini içeren bir polinom verir. $d$ adımdan sonra $\chi_{\mathfrak{q}, M}$, $e(\mathfrak{q}, M)$ sabitine dönüşür. Büyük $n$ için bütün değerler tam sayıdır, dolayısıyla sabit de öyledir. Polinom büyük $n$ için negatif değildir, dolayısıyla $n^d$'nin katsayısı negatif değildir ve ancak ve ancak derece $d$ ise sıfırdan farklıdır.
2. $N = 0$ ise ispatlanacak bir şey yoktur. Değilse @lem:hsam-additive içinde $\rho$ polinomunun derecesi $d(N) \le d$'den küçüktür, dolayısıyla $n^d$'nin katsayısını değiştirmez.
3. Burada $\mathfrak{q}^nM \subseteq \mathfrak{q}'^nM$, dolayısıyla $\ell(M/\mathfrak{q}^nM) \ge \ell(M/\mathfrak{q}'^nM)$ olur. $n^d$'ye bölün ve $n$'yi büyütün.
:::

::: lean prop:hsam-multiplicity-rules
:::

Boyut $0$ iken polinom $\ell(M)$ sabitidir, çünkü büyük $n$ için $\mathfrak{q}^n = 0$ olur. Demek ki bir yerel Artin halkası için $e(A) = \ell(A)$'dır. Bu, A6'nın uzunluk hakkındaki bölümünde karşılaştığı durumdur. $k[x]/(f)$'nin, $f$'nin bir $\alpha$ kökündeki yerel halkası, $m$ kökün katlılığı olmak üzere $k[x]/((x - \alpha)^m)$'dir ve uzunluğu $m$'dir.

## Hiperyüzeyler ve düzlem eğrileri

::: proposition prop:hsam-plane-curve (Bir hiperyüzeyin katlılığı)
$r \ge 1$ ile $R = k[x_1, \dots, x_r]_{(x_1, \dots, x_r)}$ ve $f \in k[x_1, \dots, x_r]$, mertebesi $s \ge 1$ olan, sıfırdan farklı bir polinom olsun. O zaman $e(R) = 1$ olur ve $A = R/(f)$'nin boyutu $r - 1$, katlılığı $e(A) = s$'dir.
:::

::: proof
@prop:hsam-hypersurface-lengths gereğince $R$'nin polinomu, baş terimi $n^r/r!$ olan $\binom{n + r - 1}{r}$'dir. $\dim R = r$ olduğundan $e(R) = 1$ buluruz. $s$ kez kullanılan Pascal kuralı gereğince $A$'nın polinomu şudur:
$$ \binom{n + r - 1}{r} - \binom{n - s + r - 1}{r} = \sum_{j = 1}^{s} \binom{n - j + r - 1}{r - 1} . $$
$s$ terimin her birinin baş terimi $n^{r - 1}/(r - 1)!$'dir. Demek ki $\dim A = d(A) = r - 1$ ve $e(A) = s$ olur.
:::

::: lean prop:hsam-plane-curve
:::

Demek ki bir $f = 0$ düzlem eğrisinin orijindeki katlılığı ancak ve ancak $f$'nin sıfırdan farklı bir doğrusal terimi varsa, yani orijin pürüzsüz bir nokta ise $1$'dir. $y^2 = x^2 + x^3$ düğümünün ve $y^2 = x^3$ sivri noktasının katlılığı $2$'dir, $xz = y^2$ konisinin tepe noktasınınki de öyle. Bu sayı düğümü sivri noktadan ayırt etmez. Teğet konileri ayırt eder.

Bir koni, Hilbert polinomundan aynı biçimde okunabilir. $S$ ve $A$, @eq:hsam-vertex-dimension içindeki gibi, $P_S \ne 0$ ve @thm:hsam-hilbert teoremindeki gibi $\operatorname{HS}_S(t) = g(t)/(1 - t)^c$ olsun. $P_S$'nin baş terimi $g(1)n^{c - 1}/(c - 1)!$'dir. @lem:hsam-difference ispatındaki gibi toplamak, $\chi_{\mathfrak{m}, A}$ için $g(1)n^c/c!$ baş terimini verir. Demek ki $e(A) = g(1)$ olur. $xz = y^2$ konisi için $g = 1 + t$ ve katlılık $2$'dir. Burulmuş kübik için $\sum_n (3n + 1)t^n = (1 + 2t)/(1 - t)^2$ olur, dolayısıyla konisinin tepe noktasının katlılığı $3$'tür.

## Noktadan geçen doğrular

Katlılık, genel bir doğruyla kesişimleri sayar. $A$, mertebesi $s$ olan bir $f = 0$ düzlem eğrisinin orijindeki yerel halkası ve $a \in k$ ile $u = y - ax$ olsun. $A/(u)$ bölüm halkası, $k[x]/(f(x, ax))$'in $x = 0$'daki yerel halkasıdır ve şu olur:
$$ f(x, ax) = x^s f_s(1, a) + (\text{daha yüksek dereceli terimler}) . $$
Demek ki $\ell(A/(u)) \ge s$ olur ve eşitlik ancak ve ancak $f_s(1, a) \ne 0$ ise, yani $y = ax$ doğrusu teğet koninin içinde değilse sağlanır. $f(x, ax) = 0$ ise doğru eğrinin içindedir ve uzunluk sonsuzdur. Düğüm için $f(x, ax) = x^2(a^2 - 1 - x)$'tir. Doğru, eğriyle orijinde $a \ne \pm 1$ ise iki kez, $a = \pm 1$ ise üç kez kesişir. $a$, $1$ ya da $-1$ değilken $y = ax$ doğrusunun düğüm üzerinde, $x = a^2 - 1$'de, bir noktası daha vardır (@fig:hsam-multiplicity). $x = 0$ doğrusu düğümle yalnızca orijinde, iki kez kesişir. En düşük dereceli form $k$ üzerindeki her doğrusal formla bölünüyorsa $k$ üzerindeki hiçbir doğru genel değildir. İki elemanlı cisim üzerinde $xy(x + y) = x^4$ eğrisi bir örnektir. Sonsuz bir cisim üzerinde, orijinden geçen doğruların sonlu sayıdakiler dışında hepsi geneldir.

::: figure fig:hsam-multiplicity {fig=a7-hsam-multiplicity width=0.6}
$y^2 = x^2 + x^3$'ün düğümünden geçen bir $y = ax$ doğrusu. Eğriyle orijinde, her kol için bir kez olmak üzere iki kez, $x = a^2 - 1$'de ise bir kez daha kesişir.
:::

Bu, parametreler aracılığıyla uzunlukları açıklar. $\dim A = 1$ ve $u \in \mathfrak{m}$ sıfır bölen olmayan bir eleman olsun. @prop:hsam-hypersurface önermesinin 3. maddesi gereğince $\dim A/(u) = 0$ olur, dolayısıyla $(u)$ bir tanım idealidir. $u^i$ ile çarpma $A/(u) \cong u^iA/u^{i + 1}A$ verir, dolayısıyla şu olur:
$$ \ell(A/u^nA) = n\,\ell(A/(u)) , \qquad e((u), A) = \ell(A/(u)) \ge e(A) . $$ {#eq:hsam-one-parameter}
Düğüm üzerinde $x$ parametresi $2 = e(A)$, $y - x$ teğeti ise $3$ verir.

*Katlılığın görmediği şey.* $k[x, y]/(x^2, xy)$'nin orijindeki yerel halkasının katmanları $1, 2, 1, 1, \dots$'dir, dolayısıyla $n \ge 2$ için $\ell(A/\mathfrak{m}^n) = n + 1$ olur. Halka bir tamlık bölgesi olmadığı hâlde boyutu $1$'dir ve $e(A) = 1$'dir. Fazladan $x$ elemanı yalnızca sabit terimi değiştirir.

*Bir düzlem ve bir doğru.* $A$, $k[x, y, z]/(xy, xz)$'nin orijindeki yerel halkası olsun; bu, bir noktada kesişen bir düzlem ve bir doğrudur. $(xy, xz)$'nin dışındaki, derecesi $n \ge 1$ olan tek terimliler, $x^n$ ve $y, z$'deki $n + 1$ tek terimlidir. @lem:hsam-vertex gereğince katmanlar $1, 3, 4, 5, \dots$'dir ve $n \ge 1$ için $\ell(A/\mathfrak{m}^n) = \binom{n + 1}{2} + n - 1$ olur. Boyut $2$'dir ve $e(A) = 1$'dir. Doğru yalnızca daha düşük dereceli terimleri değiştirir.

@fig:hsam-map, bölümün sonuçlarının birbirine nasıl bağlı olduğunu gösterir. Parametre sistemleri Bölüm 11'de düzenli halkalar için, onların katlılığı ise A16'da Cohen-Macaulay halkaları için geri gelir.

::: figure fig:hsam-map {fig=a7-hsam-map width=0.85}
Tek bir şemada bölüm. Saymak, dereceli halkalardan Hilbert-Samuel polinomuna götürür. Bunun derecesi boyut, baş katsayısı ise katlılıktır.
:::

::: check chk:hsam-multiplicity
1. $x^3 + y^3 = xy$'nin, $x^3 = y^4$'ün ve $x + y^5 = 0$'ın orijindeki katlılığını bulun.
2. Sivri nokta üzerinde $e((x), A)$ ve $e((y), A)$'yı hesaplayın. Hangi doğru geneldir?
3. Burulmuş kübik üzerindeki koninin tepe noktası için her $n$ için $\ell(A/\mathfrak{m}^n)$'yi bulun ve $e(A)$'yı yeniden okuyun.
:::

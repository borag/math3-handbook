---
title: Çözümler
source: content/F5-computability/06-halting-problem/solutions.md
source_hash: "63c7a03b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:halt-indices
1. Yirmi programın hepsi her girdide durur. $P_2$, $P_5$, $P_{14}$ ve $P_{18}$ sabit $1$ fonksiyonunu, $P_9$ sabit $2$ fonksiyonunu hesaplar; diğer on beşi sabit $0$ fonksiyonunu hesaplar.
2. $P_{11} = \mathrm{dec}(1, 0)$, $R_1$ ne tutarsa tutsun bir adım sonra programdan çıkar, bu yüzden $W_{11} = \mathbb{N}$ olur. $P_2 = \mathrm{inc}(0)$ ve $\operatorname{pad}(2) = 1 + \pi(1, \operatorname{code}(0)) = 1 + \pi(1, 1) = 5$ olur; bu, $\mathrm{inc}(0), \mathrm{halt}$ programıdır.
3. Yeni program her girdide hemen durur ve sabit $0$ fonksiyonunu hesaplar; bu fonksiyon genel olarak $\varphi_e$ değildir.
:::

::: answer chk:halt-universal
1. $G = 2^2 \cdot 3^0 \cdot 5^1 = 20$. $90 = 2 \cdot 3^2 \cdot 5$ sayısı $R_0 = 1$, $R_1 = 2$, $R_2 = 1$ değerlerini kodlar.
2. $24 = 2 \cdot 11 + 2$ ve $11 = \pi(3, 1)$ olduğundan $c$, $\mathrm{dec}(3, 1)$ komutudur. $R_3$, $p_4 = 7$ ile birlikte gider; $7$ sayısı $10$'u bölmez, bu yüzden $R_3 = 0$ olur ve yorumlayıcı $G = 10$ ile $1$'e atlar.
3. $t + 1$: her adım için bir tur ve bir $\mathrm{halt}$ komutunu getiren ya da etiketi programın dışında bulan son bir tur.
:::

::: answer chk:halt-smn
1. Add, $R_0, \dots, R_3$ yazmaçlarını kullanır, bu yüzden $z = 4$ ve $h = 3$ olur: $\mathrm{dec}(1, 4)$, $\mathrm{inc}(2)$, $\mathrm{dec}(4, 1)$, sonra atlamaları $3$ kaydırılmış Add: $\mathrm{dec}(1, 7)$, $\mathrm{inc}(0)$, $\mathrm{dec}(3, 4)$, $\mathrm{dec}(2, 10)$, $\mathrm{inc}(0)$, $\mathrm{dec}(3, 7)$, $\mathrm{halt}$. Toplam $3 + 0 + 7 = 10$ komut eder.
2. $i$ için olan blok $R_i$'yi $R_{i + m}$'ye ekler, bu yüzden $R_{i + m}$ boş olmalıdır. $i = n$'den aşağı doğru gidildiğinde $R_{i + m}$ ya zaten başka yere taşınmıştır ya da girdilerin üstünde yer alır. $m = 1$, $n = 2$ ve girdiler $y_1, y_2$ iken $1, 2$ sırasıyla, ilk blok $y_1$'i $R_2 = y_2$'ye ekler, ikinci blok da $y_1 + y_2$'yi $R_3$'e taşır. $y_1 > 0$ olan her girdi yanlış sonuç verir.
3. @eq:halt-smn gereğince $y \mapsto 3y$.
:::

::: answer chk:halt-halting
1. $P_0$ boş programdır ve hemen durur, bu yüzden $0 \in K$ olur. $22 \notin K$, çünkü $P_{22}$ her girdide döngüye girer. $P_{56}$, $0$ girdisinde döngüye girer, bu yüzden $\pi(56, 0) \notin K_0$ olur.
2. O zaman $D$ her girdide durur ve $d \in K$ olur. Çıktısı $1 - \chi_K(d) = 0$ hiçbir şeyle çelişmez: ispat için $D$'nin ancak ve ancak $e \notin K$ ise durması gerekir.
3. $e \mapsto \pi(e, 0)$ hesaplanabilirdir ve $P_e$ ancak ve ancak $\pi(e, 0) \in K_0$ ise $0$ girdisinde durur. Böylece $\chi(e) = \chi_{K_0}(\pi(e, 0))$ olur.
:::

::: answer chk:halt-consequences
1. $A_1, \sqcup \mapsto 1, \mathrm{L}, A_2$; $A_2, \sqcup \mapsto 1, \mathrm{L}, B$; $B, \sqcup \mapsto \sqcup, \mathrm{R}, h$. Çalışma $0$ ve $-1$ numaralı hücrelere $1$ yazar, $-2$'ye gider, $-1$'e geri adım atar ve $3$ adım sonra $h$ durumuna girer; kafa, $11$ içindeki ilk $1$'in üzerindedir.
2. Bir $i$ için $\psi = \varphi_i$ olur. O zaman $\psi(i) \simeq \varphi_i(i) + 1 = \psi(i) + 1$ eşitliği iki taraf da tanımsızken sağlanır ve bu yalnızca $i \notin K$ olduğunu gösterir.
3. $f$ küçük olabilir ya da artan olmayabilir. $f = 0$ için sınır $\Sigma(x + 1 + 2C) \ge 0$ der. $F$ en az $x^2$ kadardır ve artandır; bu, $F(F(x))$'in kullanılan durum sayısında $f$'yi geçmesini sağlar.
:::

::: answer chk:halt-dovetail
1. $6 = 2 \cdot 3$ girdisindeki çalışma $10$ adım sürer, bu yüzden $6$, $16$. aşamada listelenir. $3$. aşamada $0$ girdisi zaten listelenmiştir ve $x = 1, 2, 3$ için $2, 1, 0$ bütçeleri çok küçüktür: hiçbir şey listelenmez.
2. $P_{56}$, $x \ge 1$ girdisinde $1$ adım sonra durur ve $0$ girdisinde döngüye girer. Böylece $1, 2, 3, \dots$ sayıları $2, 3, 4, \dots$ aşamalarında listelenir.
3. Yalnızca $\mathrm{halt}$ komutlarından oluşan programlar, $P_1, P_3, P_{10}, \dots$, her girdide durur; yani kendi numaralarında da durur.
:::

::: answer chk:halt-practice
1. $6, 3, 10, 5, 16, 8, 4, 2, 1$: $8$ adım.
2. Evet. Ölçü $n$'dir; her turda $1$ azalır ve döngü çalıştığı sürece en az $0$ kalır.
3. Kullanıcının sözüne güvenilerek kabul edilen bir $f(n) = f(n) + 1$ tanımı $0 = 1$ olduğunu ispatlardı. @thm:halt-halting gereğince hiçbir denetleyici, sonlanmayla ilgili doğru her iddiayı onaylayamaz.
:::

## Alıştırmalar

::: solution exr:halt-index-short
$\#\mathrm{dec}(1, 3) = 2\pi(1, 3) + 2 = 2 \cdot 13 + 2 = 28$ ve $\operatorname{code}(1) = 1 + \pi(1, 0) = 2$ olur, bu yüzden numara $1 + \pi(28, 2) = 1 + 465 + 2 = 468$ eder. $x > 0$ için program bir birim alır ve $R_0$'a $1$ ekler; $x = 0$ için $3$'e atlar ve durur. $x > 0$ için $1$, $x = 0$ için $0$ hesaplar.

$99 = \pi(5, 8)$ olduğundan ilk komut $5 = \#\mathrm{inc}(2)$ ve kalanın numarası $8$'dir. Sonra $7 = \pi(2, 1)$ ifadesi $2 = \#\mathrm{dec}(0, 0)$ verir ve $1 = \operatorname{code}(0)$ ifadesi $\mathrm{halt}$ verir. $P_{100} = \mathrm{inc}(2), \mathrm{dec}(0, 0), \mathrm{halt}$ programı ikinci adımında $0$'a atlar ve sabit $0$ fonksiyonunu hesaplar.
:::

::: solution exr:halt-first-partial
$e < 20$ olan her $P_e$, $\mathrm{halt}$, $\mathrm{inc}$, $\mathrm{dec}(0, 0)$ ve $\mathrm{dec}(1, 0)$ komutlarından oluşur. İki $\mathrm{dec}$ komutu ya programdan çıkar ya da sonraki satıra geçer, bu yüzden her çalışma ilerler ve biter. $P_{20}$ ve $P_{21}$ de her girdide durur; $P_{22} = \mathrm{dec}(0, 1)$ ise her girdide döngüye girer. Böylece en küçük sayı $22$'dir ve $W_{22} = \emptyset$ olur.
:::

::: solution exr:halt-universal-loop
$\#\mathrm{dec}(0, 1) = 2\pi(0, 1) + 2 = 6$ ve bütün yazmaçlar $0$ olduğundan $G = 1$ olur. Her tur $\ell = 1$ ve $c = 6$ değerlerini getirir, $p_1 = 2$ sayısının $G = 1$'i bölmediğini bulur ve $1$'e atlar. Satırlar $(1, 6, 1)$, $(1, 6, 1)$, $(1, 6, 1)$ biçiminde sürer. Yorumlayıcının durumu her turdan sonra geri gelir, bu yüzden hiç durmaz.
:::

::: solution exr:halt-zero-input
@thm:halt-universal gereğince $(e, y) \mapsto \Phi(e, e)$ hesaplanabilirdir; bir indisi $q$ olsun. $g(e) = s^1_1(q, e)$ alın. O zaman her $y$ için $\varphi_{g(e)}(y) \simeq \Phi(e, e)$ olur, yani ancak ve ancak $e \in K$ ise $\varphi_{g(e)}(0) \downarrow$ olur. Küme karar verilebilir olsaydı, $\chi_K(e)$ bu kümenin $g(e)$ noktasındaki karakteristik fonksiyonu olurdu ve $K$ karar verilebilir olurdu.
:::

::: solution exr:halt-total-set
$P_{g(a)}$, $P_a$'yı $a$ üzerinde çalıştırır ve girdisini yok sayar, bu yüzden $a \in K$ ise $\varphi_{g(a)}$ tamdır, $a \notin K$ ise hiçbir yerde tanımlı değildir. Böylece ancak ve ancak $g(a)$ kümedeyse $a \in K$ olur ve $g$ ilkel özyinelemelidir. Bu küme için bir karar, $K$ için de karar verirdi.
:::

::: solution exr:halt-k-range
@chk:halt-dovetail gereğince $K$ sonsuzdur. $f(n)$, @alg:halt-dovetail algoritmasının $K$ için listelediği $(n + 1)$. sayı olsun: $n + 1$ sayı listelenene kadar aşamaları çalıştırın. $K$ sonsuz olduğundan bu her $n$ için biter, yani $f$ tamdır ve hesaplanabilirdir; değerleri, @prop:halt-dovetail ispatının $P_x$ ile $x$ üzerinde çalıştırılmasıyla, tam da $K$'nın elemanlarıdır.
:::

::: solution exr:halt-s-blank
1. $n$ durumlu bir makine verildiğinde, onu boş şerit üzerinde $S(n)$ adım çalıştırın. Duruyorsa, $S$'nin tanımı gereğince $S(n)$ adım içinde durur. Yani ancak ve ancak o zamana kadar durmuşsa durur.
2. @exr:halt-zero-input alıştırmasındaki gibi $g$ alın; böylece $P_{g(e)}$ ancak ve ancak $e \in K$ ise $0$ girdisinde durur. @thm:turm-equivalence ve @thm:halt-busy-beaver ispatları, $P_{g(e)}$'yi bir algoritmayla, @def:turm-busy-beaver biçiminde bir makineye çevirir; bu makinenin boş şerit üzerindeki, yani $0$ girdisiyle çalışması ancak ve ancak $e \in K$ ise durur. Boş şerit için bir karar, $K$ için de karar verirdi.
:::

::: solution exr:halt-two-values
$\psi$, $\Phi(e, e)$ değerini hesaplayıp değer $0$ ise $1$, değilse $0$ döndürerek hesaplanır. $g$, indisi $d$ olan tam ve hesaplanabilir bir genişleme olsun. O zaman $\varphi_d(d) = g(d)$ tanımlıdır, yani $\psi(d)$ tanımlıdır. $g(d) = 0$ ise $\psi(d) = 1 \ne g(d)$ olur. $g(d) \ne 0$ ise $\psi(d) = 0 \ne g(d)$ olur. İkisi de $g(d) = \psi(d)$ ile çelişir.
:::

::: solution exr:halt-smn-length
$s^m_n(e, a)$ programında $3n$ taşıma komutu, sonra $j = 1, \dots, m$ için $a_j$ tane $\mathrm{inc}(j)$, sonra kaydırılmış $P_e$ vardır. Farklı $a$ değerleri farklı programlar verir: ya uzunlukları farklıdır ya da $a_j \ne a'_j$ olan ilk $j$'nin bloğunda ilk fark ortaya çıkar; böylece numaraları da farklı olur (@prop:rgm-numbering). Uzunluklar eşitken $a_j < a'_j$ ise $\sum_{i > j} a_i > 0$ olur, yani o noktada ilk programda $j' > j$ olan $\mathrm{inc}(j')$, ikincisinde ise $\mathrm{inc}(j)$ bulunur.

Atlama hedeflerini kaydırmak hiçbir $\#\mathrm{dec}(r, k)$ değerini azaltmaz, çünkü $\pi$ her argümanında artandır; öne konan her komut da numarayı yükseltir, çünkü $1 + \pi(b, c) > c$ olur. Böylece $s^m_n(e, a) > e$ olur. $f$'nin indisi $e$ ise ve $e'$, $(a, y) \mapsto f(y)$ fonksiyonunun bir indisiyse, $s^1_1(e', a)$ sayıları $f$'nin birbirinden farklı indisleridir.
:::

::: solution exr:halt-turing1937
Turing'in makineleri sonsuza dek basamak yazarak gerçek sayıları hesaplar, bu yüzden işe yarayan makineler dairesiz olanlardır; duran bir makine başarısız olmuştur. Dairesizliğe karar veren bir $\mathcal{D}$ makinesi olduğunu varsayar ve $N = 1, 2, \dots$ değerlerini tarayıp $R(N)$. dairesiz makinenin $R(N)$. basamağını yazan $\mathcal{H}$ makinesini kurar. Kendi numarasında $\mathcal{H}$, kendi basamağını yazmadan önce hesaplamak zorunda kalırdı ve onu hiç bulamaz. $D$ gibi, $\mathcal{H}$ de karar vericiye kendisini sorar; durmak ile sonsuza dek çalışmak yer değiştirmiştir.
:::

::: solution exr:halt-rado1962
$\Sigma$'nın hesaplanabilir olduğunu varsayın. O zaman $g(x) = \Sigma(2x) + 1$ de hesaplanabilirdir. @thm:halt-busy-beaver ispatındaki gibi, $C$ durumlu bir makine $g$'yi hesaplar ve $\mathrm{Wr}_x$ ardından bu makine, $\Sigma(2x) + 1$ tane $1$ bırakan, $x + 1 + C$ durumlu bir makinedir. $x = C + 1$ alın. O zaman $x + 1 + C = 2x$ olur ve $\Sigma(2x) \ge \Sigma(2x) + 1$ çıkar; bu yanlıştır.
:::

::: solution exr:halt-compute
1. Her durumda çıktılar $x y$'dir. Tur sayısı, doğrudan çalışmanın $3x + 1 + 7xy$ olan adım sayısından bir fazladır; $x = y = 3$ için $73$ adım ve $74$ turdur.
2. $1, 2, \dots, 19$ girdileri, her biri $1$ adım sonra, $2, 3, \dots, 20$ aşamalarında listelenir. $0$ girdisi hiç listelenmez.
3. Değerler $0, 3, 6, \dots, 30$'dur.
:::

::: solution exr:halt-lean
```lean
example : ¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom :=
  ComputablePred.halting_problem 0
```

`ComputablePred.halting_problem_re n`, aynı yüklemin hesaplanabilir sayılabilir olduğunu söyler. Dönüşümlü yürütmenin gösterdiği de budur: $P$'yi $x$ üzerinde çalıştırmak yerine $c$ kodunu $n$ üzerinde çalıştırın; @prop:halt-dovetail ispatı $n$ girdisinde duran kodları listeler. `Nat.Partrec.Code.eval_part`, bir kodun bir girdideki değerlendirmesinin her ikisinin de kısmi hesaplanabilir bir fonksiyonu olduğunu söyler. Bu, @thm:halt-universal teoremidir.
:::

---
title: Çözümler
source: content/F5-computability/04-partial-recursive/solutions.md
source_hash: "51162100"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:murec-minimization
1. Değerler $x = 0$ için $0$, $x = 1$ için $1$, $x = 5$ için $3$ ve $x = 9$ için $3$'tür: $y^2 \ge x$ koşulunu sağlayan en küçük $y$, $\lceil \sqrt{x} \rceil$'tir.
2. Hiçbir yerde. $x = 0$ için ilk değer $f(0, 0)$ tanımsızdır. $x \ge 1$ için $f(x, 0), \dots, f(x, x - 1)$ değerleri $1$'dir ve arama sonra tanımsız $f(x, x)$ ile karşılaşır.
3. $(x + 1)^2 > x$ olduğu için arama bir $y \le x$ değerinde durur. Bu yüzden Bölüm 3'teki sınırlı minimizasyon $\mu y \le x \, [\, (y + 1)^2 > x \,]$ aynı değeri verir ve ilkel özyinelemelidir.
:::

::: answer chk:murec-partial
1. $\operatorname{proj}^2_1(x, f(x))$ her yerde tanımsızdır, çünkü ikinci argümanı tanımsızdır. $h = \operatorname{Rec}(\operatorname{proj}^1_1, f')$ özyinelemesinde $h(x, 0) = x$ olur ve $h(x, 1) \simeq f'(x, 0, x) \simeq f(x)$ tanımsızdır. Bu yüzden $h$'nin tanım kümesi tam olarak $(x, 0)$ noktalarından oluşur.
2. $f(x) = x^2 + 1$ kesin olarak artandır ve ilkel özyinelemelidir. $g(50) = \mu x \, [\, x^2 + 1 \ge 50 \,]$ araması $7$'de durur ve $f(7) = 50$'dir. Yani $50$ bir değerdir.
3. $b$ çağrıdan sonra bitmemiş bir değerlendirme daha fazla çağrıdan sonra bitebilir ya da hiç bitmeyebilir. Bu ikisini her terim için ayırt eden bir test, bir hesaplamanın durup durmadığına karar verirdi ve Bölüm 6 hiçbir programın bunu yapamayacağını ispatlar.
:::

::: answer chk:murec-compile
1. $k = 1$, $y = 2$ ve $v = 3$ ile: (1) $R_3 \leftarrow P(R_1, R_2)$, burada $P$ programı $\operatorname{proj}^2_2$ fonksiyonunu hesaplar; (2) $\mathrm{dec}(3, 5)$; (3) $\mathrm{inc}(2)$; (4) 1'e gidin; (5) $\mathrm{copy}(2, 0)$; (6) $\mathrm{halt}$. İlk değer $\operatorname{proj}^2_2(x, 0) = 0$ zaten $0$'dır, bu yüzden program $0$ sabitini, yani bir tam fonksiyonu hesaplar.
2. $R_c = R_{k + 1}$ argümanların ötesindedir, bu yüzden çalışma başladığında $0$ tutar. Bir çağrı kendi yeni yazmaçlarında çalışır ve önce onları temizler, bu yüzden program çağrıldığında da aynısı geçerlidir.
3. Çağrı, $R_v$ daha önce ne tutuyorsa tutsun, onu $F$'nin değerine ayarlar.
:::

::: answer chk:murec-from-machines
1. Sağdan kurulursa $\operatorname{code}(0) = 1$, $\operatorname{code}(0, 0) = 3$, $\operatorname{code}(0, 0, 0) = 1 + \pi(0, 3) = 10$, $\operatorname{code}(0, 0, 0, 0) = 1 + \pi(0, 10) = 66$ ve $\operatorname{code}(2, 0, 0, 0, 0) = 1 + \pi(2, 66) = 1 + 2\,346 + 66 = 2\,413$ olur; bu, resimdeki ikinci koddur.
2. $(3; 1, 0, 0, 0)$ konfigürasyonundan $(1; 1, 0, 0, 0)$ konfigürasyonuna: Add programının 3. komutu olan $\mathrm{dec}(3, 1)$; $R_3 = 0$ olduğu için 1'e atlar. Bu, ispatın son durumudur: $a$ çift sayı ve $v = 0$.
3. Aramadaki fonksiyon $\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$ ilkel özyinelemelidir, bu yüzden her $s$ için tanımlıdır.
:::

::: answer chk:murec-equivalence
1. $\zeta(-3) = 5$ ve $\zeta(3) = 6$. $8$ kodu çifttir, yani $4$ tam sayısıdır.
2. $121$ dizgisinin uzunluğu $|z| = 3$'tür. $S(z, 1)$ son harfin kodudur, $\operatorname{code}(1) = 2$. $S(z, 2) = \operatorname{code}(2, 1) = 13$ ve $S(z, 3) = \operatorname{code}(1, 2, 1) = 119$ olur; bu, bütün dizginin harf dizisi olarak kodudur.
3. İki ok. Ackermann-Péter fonksiyonu tam özyinelemelidir (@sec:murec-minimization), bu yüzden @thm:murec-recursive-computable ile bir yazmaç programıyla hesaplanabilir ve @thm:turm-simulates-regm ile Turing hesaplanabilirdir.
:::

::: answer chk:murec-church-turing
1. “Hesaplanabilir ise bir algoritmayla hesaplanabilir” yönü: bir yazmaç programı bir algoritmadır. Diğer yön, tanımı biçimsel olmayan kavramla karşılaştırır ve bu yüzden ispatlanamaz.
2. Sıra $0\,0\,1\,1\,0\,0\,0$ olur: $1$'in solundaki hücre $001$ görür ve $1$ olur, $1$ olan hücre $010$ görür ve $1$ kalır. Sağındaki hücre $100$ görür ve $0$ kalır, diğer her hücre $000$ görür.
3. Programı ya da bir terimi, Bölüm 1'den 4'e kadarki bölümlerin makroları, kodlamaları ve aramalarıyla tariften yazın.
:::

::: answer chk:murec-mathlib
1. `Code.id = pair left right`, `Nat.pair 5 2` değerinin kendisini döndürür; bu, Mathlib'in eşleme fonksiyonunda $5^2 + 5 + 2 = 32$ sayısıdır.
2. `pair` kuralı: $g \circ (f_1, f_2)$ ifadesi `comp g (pair f1 f2)` olarak yazılır, burada $g$ iki argümanını bir ikilinin yarıları olarak okur.
3. `evaln` bütçesi çağrıların girdilerini de sınırlar: `evaln (k + 1) c n`, `n ≤ k` değilse `none` verir. Adımın her çağrısının girdisi $19$'un üzerindedir: ilki `Nat.pair 3 (Nat.pair 0 3)` = $84$ üzerinde, sonuncusu `Nat.pair 3 (Nat.pair 3 6)` = $1\,524$ üzerindedir.
:::

## Alıştırmalar

::: solution exr:murec-total
Hayır. $x \le 3$ için değer $3 - x$'tir. $x > 3$ için her $x + y = 3$ testi tanımlı ve yanlıştır, bu yüzden arama hiç durmaz: bu, @fig:murec-search içindeki ilk durumdur. Tanım kümesi $\{0, 1, 2, 3\}$'tür.
:::

::: solution exr:murec-sqrt-ten
$y^2 \ge 10$ testleri $y = 0, 1, 2, 3$ için ($y^2 = 0, 1, 4, 9$) başarısız olur ve $y = 4$ için geçer. Yani değer $4 = \lceil \sqrt{10} \rceil$'dur, oysa $\lfloor \sqrt{10} \rfloor = 3$'tür. İki fonksiyon ancak ve ancak $x$ bir kare ise aynı değeri verir.
:::

::: solution exr:murec-half
$f^{-1}(y) = \mu x \, [\, 2x = y \,]$, çift sayılar üzerinde tanımlıdır ve değeri $y / 2$'dir. 2. maddedeki arama $g(y) = \mu x \, [\, 2x \ge y \,]$'dir. $y = 13$ için $7$ verir ve $2 \cdot 7 = 14 \ne 13$'tür, yani $13$ görüntü kümesinde değildir. $y = 14$ için $7$ verir ve $2 \cdot 7 = 14$'tür, yani $14$ görüntü kümesindedir.
:::

::: solution exr:murec-isqrt
1. $r = \lfloor \sqrt{x} \rfloor$ olsun. O zaman $(r + 1)^2 > x$ olur ve $y < r$ için $(y + 1)^2 \le r^2 \le x$ olur. Yani $r$, $(y + 1)^2 > x$ koşulunu sağlayan en küçük $y$'dir. $(x + 1)^2 > x$ olduğu için böyle en küçük $y$ en çok $x$'tir.
2. 1\. madde gereğince $r(x) = \mu y \le x \, [\, (y + 1)^2 > x \,]$'tir; bu, ilkel özyinelemeli bir yüklemin $x$ sınırlı @def:prec-bounded-minimization tanımındaki sınırlı minimizasyonudur. Arama bir $y \le x$ değerinde durduğu için sınırlı arama aynı $y$'yi bulur ve $r$, @thm:prec-closure teoreminin 5. maddesi gereğince ilkel özyinelemelidir.
3. $r = \operatorname{Mu}(\operatorname{sq})$ ve $\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$'dir; bu, ancak ve ancak $(y + 1)^2 > x$ ise $0$'dır. $x = 10$ için $\operatorname{sq}$ değerleri $y = 0, 1, 2, 3$ için $10$, $7$, $2$, $0$'dır, yani $r(10) = 3$. Değerlendirici $604$ çağrıya ihtiyaç duyar (@sec:murec-partial).
:::

::: solution exr:murec-finite-domain
1. $x \le 2$ için $\operatorname{sg}(x \mathbin{\dot -} 2) = 0$'dır, yani test $y = 0$'da $0$'dır ve $f(x) = 0$ olur. $x \ge 3$ için her $y$ için $1 + y \ne 0$'dır ve arama hiç durmaz. Aramanın içindeki fonksiyon ilkel özyinelemelidir, bu yüzden $f$ kısmi özyinelemelidir.
2. Tanım kümesi $\{a_1, \dots, a_n\}$ ve değerler $b_1, \dots, b_n$ olsun. $g(x) = \sum_{i \le n} b_i \cdot \overline{\operatorname{sg}}(|x - a_i|)$ fonksiyonu ilkel özyinelemelidir ve $a_i$'de $b_i$'ye eşittir. $D(x)$ yüklemi, “$x$, $a_1, \dots, a_n$ sayılarından biridir”, ilkel özyinelemelidir ve $d(x) = \mu y \, [\, \overline{\operatorname{sg}}(\chi_D(x)) + y = 0 \,]$ fonksiyonu $D$ üzerinde $0$, başka her yerde tanımsızdır. O zaman $f(x) \simeq g(x) + d(x)$ olur. Boş tanım kümesi için $\mu y \, [\, x + 1 = 0 \,]$ alın.
:::

::: solution exr:murec-composition-domain
$h$, çift sayılarda $x / 2$'dir ve $q$, karelerde $\sqrt{x}$'tir. @prop:murec-composition-partial önermesinin 1. maddesi gereğince:

- $h \circ q$, $x$ kökü çift olan bir kare olduğunda, yani $x = 4m^2$ iken tanımlıdır ve değeri $m$'dir;
- $q \circ h$, $x$ çift ve $x / 2$ bir kare olduğunda, yani $x = 2m^2$ iken tanımlıdır ve değeri $m$'dir;
- $\operatorname{zero} \circ h$ çift sayılarda $0$'dır ve tek sayılarda tanımsızdır. Yani bu, tam olan $\operatorname{zero}$ fonksiyonu değildir.
:::

::: solution exr:murec-config-code
Çalışma $(1; 0, 0, 1, 0)$, $(4; 0, 0, 1, 0)$, $(5; 0, 0, 0, 0)$, $(6; 1, 0, 0, 0)$, $(4; 1, 0, 0, 0)$, $(7; 1, 0, 0, 0)$ konfigürasyonlarıdır ve @prop:rgm-add önermesinin dediği gibi $5 = 3 \cdot 0 + 3 \cdot 1 + 2$ adım sürer. İlk kod $\operatorname{code}(1, 0, 0, 1, 0) = 32\,639$'dur ve duran konfigürasyonun kodu $\operatorname{code}(7, 1, 0, 0, 0) = 3\,648$'dir. $U$, son konfigürasyonda $R_0 = 1$ değerini okur. $3\,399$ ve $3\,648$ kodlu son iki konfigürasyon, $1, 0$ girdisiyle yapılan çalışmanın da son ikisidir.
:::

::: solution exr:murec-goldbach
1. $G(n)$ şudur: $n \ge 2 \wedge \neg \exists p \le 2n \, \exists q \le 2n \, [\, p \text{ asal} \wedge q \text{ asal} \wedge p + q = 2n \,]$. Asallar ilkel özyinelemeli bir yüklemdir (@prop:prec-nth-prime) ve sınırlı niceleyiciler sınıfı korur (@thm:prec-closure).
2. $\gamma'$, ilkel özyinelemeli bir yüklem üzerindeki bir $\mu$ aramasıyla tanımlanır, bu yüzden kısmi özyinelemelidir. $\gamma'(x)$ ancak ve ancak $n \ge x$ olan bir karşı örnek varsa tanımlıdır. Yani karşı örnek yoksa tanım kümesi boştur, en büyük karşı örnek $n_{\max}$ ise tanım kümesi $\{0, 1, \dots, n_{\max}\}$'dir ve sonsuz sayıda karşı örnek varsa tanım kümesi $\mathbb{N}$'nin tamamıdır.
3. Aramayı çalıştırmak, varsa bir karşı örnek bulur ama çalışmanın hiçbir sonlu parçası, karşı örnek bulunmadığını göstermez: arama çalışırken, durup durmayacağını hiçbir şey söylemez. $\gamma'$'yi bir terim olarak yazmak soruyu “bu fonksiyonun tanım kümesi boş mu?” sorusuna çevirir ve Bölüm 7, Rice teoremiyle, hiçbir programın bu soruyu her kısmi özyinelemeli fonksiyon için yanıtlayamayacağını gösterir. Yani tanım bir yöntem vermez. (Sanı, cevabı belli tek bir sorudur; bu yüzden “evet” ve “hayır” yazdıran iki programdan biri doğrudur. Sorun, hangisinin olduğunu kimsenin bilmemesidir.)
:::

::: solution exr:murec-integers
1. $\zeta(-2) = 3$, $\zeta(3) = 6$ ve $\zeta(-6) = 11$. $3$ ve $6$ kodları, çarpımı $-6$ olan $-2$ ve $3$ tam sayılarıdır; $-6$'nın kodu $11$'dir.
2. $a(z) = \operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$ mutlak değer ve $n(z) = \operatorname{rem}(z, 2)$ işaret olsun; negatif bir tam sayı için $1$'dir. Kodları $z$ ve $w$ olan tam sayıların çarpımının mutlak değeri $p = a(z) \, a(w)$'dir ve $n(z) \ne n(w)$ ve $p > 0$ ise çarpım negatiftir. Bu durumda kodu $2p \mathbin{\dot -} 1$, aksi hâlde $2p$'dir; bu, ilkel özyinelemeli fonksiyonlardan durumlarla bir tanımdır.
:::

::: solution exr:murec-rule110
1. $n = \operatorname{lh}(z)$ ve $w_i = \operatorname{entry}(z, i)$ olsun; bu, $i = 0$ ve $i = n + 1$ için $0$'dır, böylece uçlar ele alınmış olur. $i$ hücresinin yeni değeri $\operatorname{new}(z, i) = \rho(w_{i - 1}, w_i, w_{i + 1})$'dir; burada $\rho$, 110 kuralının tablosudur ve sekiz durumlu bir tanımdır. $N(z, 0) = 0$ ve $N(z, j + 1) = \operatorname{cons}(\operatorname{new}(z, n \mathbin{\dot -} j), N(z, j))$ olsun; o zaman $N(z, j)$ son $j$ yeni hücreyi kodlar ve adım $N(z, \operatorname{lh}(z))$'dir; bu, @prop:prec-coding ile ilkel özyinelemelidir.
2. $R(z, 0) = z$ ve $R(z, t + 1) = \operatorname{step}(R(z, t))$, bir ilkel özyinelemedir.
3. @thm:murec-step-primitive teoreminin 2. maddesindeki $\operatorname{step}(e, c)$ fonksiyonu. Onu buradaki 2. maddede olduğu gibi yinelemek, $T$ yükleminin denetlediği şeydir.
:::

::: solution exr:murec-compile-registers
1. $\operatorname{Mu}(f)$ programının satırları yalnızca $R_{k + 1}$ ve $R_{k + 2}$ yazmaçlarına (çağrı, $\mathrm{dec}$ ve $\mathrm{inc}$ ile) ve son kopyalamayla $R_0$'a yazar. Bir çağrı yalnızca hedefini değiştirir ve bir kopyalama yalnızca hedefini değiştirir, çünkü kaynağını geri yükler. $\operatorname{Rec}(f, g)$ programı çağrılarla $R_{k + 2}$'ye, $\mathrm{dec}(k, 6)$ ile $R_k$'ye, $\mathrm{inc}$ ile $R_{k + 1}$'e ve $R_0$'a yazar.
2. $R_2$'den sonraki yeni yazmaçlarla, $z = R_3$ ve $t = R_4$ olur ve $9$ olan üçüncü argüman $z$'ye düşer. @alg:rgm-expand içindeki kopyalama bloğu $R_0$'ı boşaltır ve $R_2$'nin bir birimini $R_0$'a ve $t$'ye taşır. Geri atlaması olan $\mathrm{dec}(z, \cdot)$ her zaman atlamalıdır, ama $R_3 = 9$ olduğundan yalnızca $R_3$'ü azaltır ve bir sonraki komuta geçer. Program $8$ adımdan sonra, $7$ yerine $R_0 = 1$ ile durur. $R_3$'ten sonraki yeni yazmaçlarla $z = R_4$ boştur ve program $52$ adımdan sonra $7$ döndürür. `mu` paketinin `TestExpandK` testi ikisini de çalıştırır.
:::

::: solution exr:murec-step-clear
Bir komutun $a$ numarası durumlara göre çözülür: $a = 0$ için $\mathrm{halt}$, $\operatorname{rem}(a, 3) = 1$ için $\mathrm{inc}(\operatorname{quot}(a \mathbin{\dot -} 1, 3))$, $\operatorname{rem}(a, 3) = 2$ için $\mathrm{zero}(\operatorname{quot}(a \mathbin{\dot -} 2, 3))$ ve $\operatorname{rem}(a, 3) = 0$ ve $a \ge 3$ için $(r, j) = \pi^{-1}(\operatorname{quot}(a \mathbin{\dot -} 3, 3))$ ile $\mathrm{dec}$. Her sayı tek bir komutun numarasıdır, bu yüzden programlar hâlâ listelerin kodlarıyla numaralanır. Yazmaç ve hedef, $a$'nın ilkel özyinelemeli fonksiyonlarıdır ve $\operatorname{init}_k$, $\operatorname{Halt}$ ve $\operatorname{step}$'in durumları @thm:murec-step-primitive teoreminin ispatındaki gibidir; bir durum daha vardır: $\mathrm{zero}(r)$ için $\operatorname{set}(\operatorname{set}(c, r + 2, 0), 1, \ell + 1)$. @thm:murec-normal-form teoreminin ispatı yalnızca @thm:murec-step-primitive teoremini kullanır, bu yüzden yeni makine için değişmeden geçer.
:::

::: solution exr:murec-graph
1. $T$'nin tanımına göre, ancak ve ancak $P_e$ programının $x$ üzerindeki çalışması durursa, yani $\varphi_e(x)$ tanımlıysa bir $s$ için $T(e, x, s)$ sağlanır.
2. $\varphi_e(x) = y$ ise çalışmanın $s$ kodu $T(e, x, s)$'i sağlar ve $U(s)$ sonda $R_0$'ın içeriğidir, yani $y$'dir. $T(e, x, s)$ ve $U(s) = y$ ise $s$ duran çalışmayı kodlar ve $\varphi_e(x) = U(s) = y$ olur.
:::

::: solution exr:murec-pair-search
$f = \varphi^{(k)}_e$ olacak şekilde $e$'yi sabitleyin ve şu fonksiyonu alın:
$$ g(x, z) = \overline{\operatorname{sg}}\bigl(\chi\bigl(T_k(e, x, \pi_2(z)) \wedge U(\pi_2(z)) = \pi_1(z)\bigr)\bigr), $$
bu, ilkel özyinelemeli bir fonksiyondur. Çalışma $s$ koduyla duruyorsa, tek bir $z$ için $g(x, z) = 0$ olur; bu $z = \pi(f(x), s)$'dir, çünkü $s$ tektir ve $U(s) = f(x)$'tir. Arama onu bulur ve $\pi_1(z) = f(x)$ olur. Çalışma durmuyorsa hiçbir $z$ testi geçmez ve iki taraf da tanımsızdır.
:::

::: solution exr:murec-kleene1936
1. Kleene, her genel özyinelemeli fonksiyonun $\psi(\varepsilon y \, [\, R(x, y) \,])$ biçiminde yazılabileceğini ispatlar; burada $\psi$ ilkel özyinelemeli, $R$ ilkel özyinelemeli bir bağıntıdır ve $\varepsilon y$ onun en küçük $y$ için sembolüdür [@kleene1936]. Onun bağıntısı, verilen fonksiyon için, denklem sisteminden kurulur. İndisi argüman olarak alan, fonksiyona göre $T_k$ gibi düzgün bir yüklem onun sonraki çalışmasında ortaya çıktı ve son biçimi [@kleene1952] içindedir. Bizim $T_k$ yüklemimiz yazmaç programlarının çalışmaları hakkındadır ve indisi $e$ bir programın numarasıdır.
2. Bir Gödel numarasıyla kodlanmış, denklem sisteminden Herbrand ve Gödel'in yerine koyma ve değiştirme kurallarıyla [@godel1934] $f(\bar{x}) = \bar{y}$ denkleminin bir türetimi. Bir sayının böyle bir türetimi kodladığını denetlemek, burada bir çalışmayı denetlemek gibi ilkel özyinelemelidir ve değer, $U$'nun $R_0$'ı okuduğu gibi son denklemden okunur.
:::

::: solution exr:murec-gandy1980
1. Özetle, makinenin bir durumu, etiketli sonlu sayıda parçadan kurulmuş sonlu bir yapıdır ve parçalar sınırlı bir derinliğe kadar iç içedir. Bir durum, sınırlı büyüklükteki parçalarıyla ve bunların nasıl bir araya geldiğiyle belirlenir. Sınırlı büyüklükteki her bölgenin sonraki durumu yalnızca şimdiki durumdaki sınırlı bir komşuluğuna bağlıdır [@gandy1980]. Sonlu sıralar üzerindeki bir hücresel otomat bu özelliklere sahiptir. Durum, etiketli hücrelerden oluşan sonlu bir sıradır, derinliği birdir ve üç hücrelik pencereleriyle belirlenir. Bir hücrenin yeni değeri yalnızca çevresindeki üç hücreye bağlıdır.
2. Bu, yerel nedensellik ilkesini ve onunla birlikte, bir adımın bağlı olabileceği parçalar üzerindeki sınırı bozar. Gandy'nin ispatı sonraki durumu, her biri sonlu bir tabloyla verilen sonlu sayıda yerel güncellemeden hesaplar ve bu yüzden kodlar üzerinde hesaplanabilir bir dönüşümdür. Sınır olmadan, makinenin bir adımı sınırsız bir durumun tamamına, hiçbir sonlu tablonun anlatamayacağı bir biçimde bağlı olabilir ve ispat hiçbir şey vermez. O zaman teorem, makinenin bir Turing makinesinden fazlasını hesaplayıp hesaplamadığını söylemez.
:::

::: solution exr:murec-compute
1. `TestSizes` testi @sec:murec-to-machines kısmındaki tabloyu yazdırır ve `TestCompile` testi derlenmiş programları küçük argümanlar için `Eval` ile karşılaştırır.
2. $\operatorname{mult}$, $\dot -$ ve $\lfloor \sqrt{\cdot} \rfloor$ için çağrılar $21$, $21$ ve $604$'tür. Adımların çağrılara oranı yaklaşık $116$, $76$ ve $210$'dur, yani sabit değildir. Derlenmiş programın her çağrısı terimin her düzeyinde yazmaçları temizler ve kopyalar ve iç içelik arttıkça her çağrı daha pahalıya gelir.
3. $1\,490$ çağrı: $1\,489$ ile değerlendirici “şimdilik tanımsız” bildirir. `TestSizes` testi bu sayıyı bulur.
:::

::: solution exr:murec-lean
```lean
example : Computable (fun n : ℕ => n * n + 1) :=
  (Primrec.succ.comp (Primrec.nat_mul.comp Primrec.id Primrec.id)).to_comp
```

`Primrec.nat_mul`, `Primrec₂ (· * ·)` ifadesidir ve `Primrec.id` ile iki kez `comp` alınması `Primrec (fun n => n * n)` verir. `Primrec.succ` ile bileşke almak `n * n + 1` verir; Lean bunu `Nat.succ (n * n)` olarak okur ve `Primrec.to_comp` bir ilkel özyinelemeli fonksiyonu hesaplanabilir bir fonksiyona çevirir. `Nat.rfind_spec` ve `Nat.rfind_min`, @def:murec-minimization tanımının iki yarısıdır: değer testi geçer ve hiçbir daha küçük sayı geçmez. `Nat.Partrec.Code.exists_code`, kısmi özyinelemeli fonksiyonların bir kodla verilenler olduğunu söyler; bu, @def:murec-partial-recursive tanımından sonraki, bir fonksiyonun ancak ve ancak bir terim onu gösteriyorsa kısmi özyinelemeli olduğunu söyleyen ifadeyle örtüşür.
:::

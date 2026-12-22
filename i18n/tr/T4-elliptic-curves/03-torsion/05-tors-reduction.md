---
title: p modülünde indirgeme
source: content/T4-elliptic-curves/03-torsion/05-tors-reduction.md
source_hash: "99420cc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Nagell-Lutz testi burulma alt grubunu sonlu bir listeyle üstten sınırlar. Sonlu cisimler üzerinde nokta saymak onu ikinci bir yolla sınırlar ve bu iki sınır sık sık çakışır.

## İndirgenmiş eğriler ve indirgenmiş noktalar

::: definition def:tors-reduction (p modülünde indirgeme)
$E$, $a_i \in \mathbb{Z}$ olan bir $[a_1, a_2, a_3, a_4, a_6]$ Weierstrass denklemiyle verilsin ve $p$ bir asal olsun. Katsayıların $p$ modülündeki kalanlarının oluşturduğu $[\tilde{a}_1, \tilde{a}_2, \tilde{a}_3, \tilde{a}_4, \tilde{a}_6]$ denklemiyle $\mathbb{F}_p$ üzerinde verilen $\tilde{E}$ eğrisine **indirgenmiş eğri** (reduced curve), yani $E$'nin $p$ modülünde indirgemesi denir. $P \in E(\mathbb{Q})$ için $P = [X : Y : Z]$ yazın; burada $X$, $Y$, $Z$ en büyük ortak böleni 1 olan tam sayılardır. $P$'nin indirgemesi $\tilde{P} = [\tilde{X} : \tilde{Y} : \tilde{Z}]$ noktasıdır.
:::

$(X, Y, Z)$ üçlüsü işaret farkıyla tektir ve kalanlarının hepsi birden 0 değildir, bu yüzden $\tilde{P}$, $\mathbb{F}_p$ üzerindeki projektif düzlemin bir noktasıdır. $E$'nin projektif denkleminin katsayıları tam sayıdır ve denklem $(X, Y, Z)$ için sağlanır. Dolayısıyla denklem $p$ modülünde de sağlanır ve $\tilde{P}$, $\tilde{E}$ üzerindedir. İndirgenmiş eğrinin diskriminantı $\tilde{\Delta}$, $\Delta$'nın kalanıdır, çünkü $\Delta$, $a_i$'lerin tam katsayılı bir polinomudur (@def:glaw-discriminant).

$y^2 = x^3 + ax + b$ kısa biçimi için bir afin noktayı, @lem:tors-denominators içindeki gibi, en sade biçimde $P = (m/e^2, n/e^3)$ diye yazın. O zaman
$$ P = [me : n : e^3] , $$
olur ve $n$, $e$ ile aralarında asal olduğundan $me$, $n$ ve $e^3$'ün en büyük ortak böleni 1'dir. $p \nmid e$ ise $\tilde{P}$, $(m/e^2, n/e^3)$ afin noktasının $p$ modülünde okunmuş hâlidir. $p \mid e$ ise $\tilde{P} = [0 : \tilde{n} : 0] = \tilde{O}$ olur. Yani
$$ \tilde{P} = \tilde{O} \iff P \in E(p) . $$ {#eq:tors-kernel}

::: definition def:tors-good-reduction (İyi ve kötü indirgeme)
Tam katsayılı bir Weierstrass denkleminin, $p \nmid \Delta$ ise, yani $\tilde{E}$, $\mathbb{F}_p$ üzerinde bir eliptik eğriyse (@thm:glaw-nonsingular-delta), $p$ asalında iyi indirgemesi vardır. $\mathbb{Q}$ üzerindeki bir $E$ eliptik eğrisi için, $E$'nin tam katsayılı ve $p \nmid \Delta$ olan bir denklemi varsa, $E$'nin $p$ asalında **iyi indirgeme**si (good reduction) vardır. Aksi hâlde $E$'nin $p$ asalında **kötü indirgeme**si (bad reduction) vardır.
:::

$y^2 = x^3 + ax + b$ kısa biçiminin diskriminantı $\Delta = -16(4a^3 + 27b^2)$'dir. Bu yüzden kısa biçimin $p$ asalında iyi indirgemesi, ancak ve ancak $p$ tek sayı ve $p \nmid 4a^3 + 27b^2$ ise vardır. Kısa biçimin 2 asalında hiçbir zaman iyi indirgemesi yoktur, ama tanımladığı eğrinin olabilir.

## Minimal denklemler

Bir eğrinin birçok denklemi vardır ve bir denklemin kötü asalları eğrinin kötü asalları olmak zorunda değildir. $y^2 = x^3 + 64$ denkleminin diskriminantı $\Delta = -1\,769\,472 = -2^{16} \cdot 3^3$'tür. @eq:glaw-change içindeki $[2, 0, 0, 0]$ dönüşümü olan $x = 4x'$, $y = 8y'$ değişken dönüşümü denklemi $y'^2 = x'^3 + 1$ denklemine çevirir ve $\Delta' = -432 = -2^4 \cdot 3^3$ olur. Çarpan, @prop:glaw-delta-scale önermesinin öngördüğü gibi $2^{12}$'dir.

Tüm $i$ için $v_p(a_i) \geq 0$ olan bir $E$ denklemi, $v_p(\Delta)$ bu türden tüm $E$ denklemleri arasında en küçükse, $p$ asalında bir **minimal Weierstrass denklemi**dir (minimal Weierstrass equation). $v_p(\Delta) < 12$ ise denklem $p$ asalında minimaldir. Gerçekten, bir $[u, r, s, t]$ dönüşümü $\Delta' = u^{-12}\Delta$ verir, bu yüzden $v_p(\Delta)$'yı düşürmek $v_p(u) \geq 1$ gerektirir ve o zaman $v_p(\Delta') \leq v_p(\Delta) - 12 < 0$ olur. Böyle bir denklemin katsayılarının hepsi $p$-tam olamaz. $\mathbb{Q}$ üzerindeki her eliptik eğrinin, her $p$ asalında aynı anda minimal olan tam katsayılı bir denklemi vardır [@silverman2009, Kısım VIII.8]. Eğrinin $p$ asalında iyi indirgemesi, ancak ve ancak bu denklem için $p \nmid \Delta$ ise vardır.

@ex:glaw-37a-multiples içindeki 37a eğrisinin ($y^2 + y = x^3 - x$) diskriminantı $\Delta = 37$'dir. Yani tek kötü asalı 37'dir. $X = 4x$ ve $Y = 8y + 4$ ile elde edilen kısa biçimi $Y^2 = X^3 - 16X + 16$'nın diskriminantı $2^{12} \cdot 37$'dir. Bu denklem 2'de kötüdür, eğri ise orada iyidir. `TestReduction` testi, kısa biçimin $p = 3, 5, 7$ için 7, 8, 9 nokta sayılarını kontrol eder.

## Burulma alt grubu gömülür

::: theorem thm:tors-reduction-injective (İndirgeme burulma üzerinde birebirdir)
$a, b \in \mathbb{Z}$ olmak üzere $E : y^2 = x^3 + ax + b$ olsun ve $p$, $p \nmid 2(4a^3 + 27b^2)$ olan bir asal olsun. O zaman $\tilde{E}$, $\mathbb{F}_p$ üzerinde bir eliptik eğridir ve $P \mapsto \tilde{P}$, çekirdeği $E(p)$ olan bir $E(\mathbb{Q}) \to \tilde{E}(\mathbb{F}_p)$ homomorfizmasıdır. Bu dönüşüm $E(\mathbb{Q})_{\mathrm{tors}}$ üzerinde birebirdir. Dolayısıyla $E(\mathbb{Q})_{\mathrm{tors}}$'un mertebesi $\#\tilde{E}(\mathbb{F}_p)$'yi böler.
:::

::: proof
$p$ asalı tek sayıdır ve $\Delta = -16(4a^3 + 27b^2)$'yi bölmez. Bu yüzden $\tilde{E}$, @prop:cubc-weierstrass-smooth gereğince tekil değildir; bu önerme $\mathbb{F}_p$ içinde $2 \neq 0$ olmasını ister.

Ters elemanlar ve sıfır. $O = [0 : 1 : 0]$ noktası $\tilde{O}$'ya indirgenir. $P = [X : Y : Z]$ ise $-P = [X : -Y : Z]$ olur, dolayısıyla $\widetilde{-P} = -\tilde{P}$'dir.

Doğrular. $P_1$, $P_2$, $P_3 \in E(\mathbb{Q})$ noktaları, katlılıkla sayılarak, bir $L$ doğrusu üzerinde olsun. $\tilde{P}_1$, $\tilde{P}_2$, $\tilde{P}_3$ noktalarının da $\mathbb{F}_p$ üzerindeki düzlemde, katlılıkla sayılarak, bir doğru üzerinde olduğunu gösteririz. $L$'yi, en büyük ortak böleni 1 olan $\alpha$, $\beta$, $\gamma$ tam sayılarıyla $\alpha X + \beta Y + \gamma Z = 0$ diye yazın. $L$ üzerindeki tam sayı vektörleri, $\mathbb{Z}^3 \to \mathbb{Z}$, $w \mapsto \alpha w_1 + \beta w_2 + \gamma w_3$ dönüşümünün $\Lambda$ çekirdeğini oluşturur. Bu dönüşüm örtendir, bu yüzden $\Lambda$'nın bir $u$, $v$ tabanı vardır. $c u + d v \equiv 0 \pmod p$ ise $(cu + dv)/p$ vektörü $\Lambda$ içindedir, dolayısıyla $p$, $c$ ve $d$'yi böler. Bu nedenle $\tilde{u}$ ve $\tilde{v}$, $\mathbb{F}_p$ üzerinde bağımsızdır ve bir $\tilde{L}$ doğrusunu gererler.

$F = Y^2Z - X^3 - aXZ^2 - bZ^3$ ve $G(s, t) = F(su + tv)$ olsun; $G$, tam katsayılı bir kübik formdur. $P_i$'nin ilkel vektörü, en büyük ortak böleni 1 olan $s_i$, $t_i$ tam sayılarıyla $s_iu + t_iv$'dir. @def:cubc-multiplicity ve @lem:cubc-no-line gereğince
$$ G(s, t) = c \prod_{i=1}^{3} (t_is - s_it) $$
olur; burada $c \in \mathbb{Q}$ sıfırdan farklıdır. Her çarpan ilkeldir, bu yüzden çarpımları Gauss lemması gereğince ilkeldir (@thm:pring-gauss-lemma, aynı katsayılara sahip $G(s, 1)$'e uygulanır). $G$'nin katsayıları tam sayı olduğundan $c$ bir tam sayıdır. $p$ modülünde indirgeyin: $\tilde{G} = \tilde{c} \prod (\tilde{t}_is - \tilde{s}_it)$ ve $\tilde{G}(s, t) = \tilde{F}(s\tilde{u} + t\tilde{v})$. $\tilde{c} = 0$ ise $\tilde{F}$, $\tilde{L}$ üzerinde sıfır olur ve $\tilde{E}$ bir doğru içerir; bu, @lem:cubc-no-line ile çelişir. Demek ki $\tilde{c} \neq 0$ ve $\tilde{L}$, $\tilde{E}$ ile $[\tilde{s}_i\tilde{u} + \tilde{t}_i\tilde{v}] = \tilde{P}_i$ noktalarında, çarpanların katlılıklarıyla kesişir.

Homomorfizma. @exr:glaw-collinear-sum gereğince doğrudaş noktalar için $P_1 + P_2 = -P_3$ olur ve o zaman $\tilde{P}_1 + \tilde{P}_2 + \tilde{P}_3 = \tilde{O}$ olur. Yani $\widetilde{P_1 + P_2} = -\tilde{P}_3 = \tilde{P}_1 + \tilde{P}_2$. Her $P_1$, $P_2$ çiftinin bu türden bir $P_3$ üçüncü noktası vardır, bu yüzden indirgeme bir homomorfizmadır. Çekirdeği @eq:tors-kernel gereğince $E(p)$'dir.

Burulma. $P$ sonlu mertebeliyse ve $\tilde{P} = \tilde{O}$ ise $P \in E(p)$ olur, dolayısıyla @thm:tors-filtration teoreminin 3. maddesi gereğince $P = O$ olur. Yani çekirdek, $E(\mathbb{Q})_{\mathrm{tors}}$ ile yalnızca $O$'da kesişir. $E(\mathbb{Q})_{\mathrm{tors}}$'un görüntüsü, $\tilde{E}(\mathbb{F}_p)$'nin aynı mertebeden bir alt grubudur ve mertebesi Lagrange teoremi gereğince $\#\tilde{E}(\mathbb{F}_p)$'yi böler.
:::

Teorem kısa biçimler için verilmiştir, bu yüzden her eğri için $p = 2$'yi, $3 \mid a$ olduğunda da $p = 3$'ü kaçırır. Tam katsayılı ve $p$ asalında iyi indirgemesi olan bir $[a_1, \dots, a_6]$ denklemi için indirgeme yine bir homomorfizmadır [@silverman2009, Önerme VII.2.1]. İndirgeme, mertebesi $p$ ile aralarında asal olan burulma noktaları üzerinde birebirdir [@silverman2009, Önerme VII.3.1]. Bunları ispatlamıyoruz.

## İki çözümlü örnek

::: example ex:tors-x3-plus-1-reduction (y^2 = x^3 + 1 eğrisinin burulma alt grubu, nokta sayarak)
Burada $4a^3 + 27b^2 = 27$ olduğundan $p = 5$ ve $p = 7$ kullanılabilir. $\mathbb{F}_5$ üzerinde kareler 0, 1, 4'tür. $x = 0, \dots, 4$ için $x^3 + 1$ değerleri 1, 2, 4, 3, 0'dır; bu yüzden $x = 0$ ve $x = 2$ ikişer nokta, $x = 4$ ise bir nokta verir. $\tilde{O}$ ile birlikte 6 nokta eder. $\mathbb{F}_7$ üzerinde aynı sayım 12 verir. Yani burulma alt grubunun mertebesi $\gcd(6, 12) = 6$'yı böler. @prop:glaw-e1-z6 içindeki altı nokta sonlu mertebelidir, bu yüzden $E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/6\mathbb{Z}$ olur ve 5 modülünde indirgeme, $\tilde{E}(\mathbb{F}_5)$ üzerine birebir örten bir dönüşümdür (@fig:tors-reduction).
:::

::: figure fig:tors-reduction {fig=t4-tors-reduction width=0.9}
$y^2 = x^3 + 1$ eğrisinin $\mathbb{F}_5$ (solda, $\tilde{O}$ ile 6 nokta) ve $\mathbb{F}_7$ (sağda, 12 nokta) üzerindeki noktaları. $E(\mathbb{Q})$'nun beş afin burulma noktası dolu noktalara indirgenir. 5 modülünde bütün grubu doldururlar; 7 modülünde ise indeksi 2 olan bir alt grup oluştururlar.
:::

İndirgeme, Nagell-Lutz'un aday araması olmadan, en çok altı burulma noktası olduğunu ispatladı. Burulma alt grubunu belirlemenin olağan yolu budur: iki ya da üç iyi asal bir üst sınır verir, küçük yükseklikte nokta araması ise bir alt sınır verir.

::: example ex:tors-x3-plus-17 (y^2 = x^3 + 17 eğrisinin burulma alt grubu)
Burada $4a^3 + 27b^2 = 7803 = 3^3 \cdot 17^2$ olduğundan $p = 5$ ve $p = 7$ kullanılabilir. Sayım $\#\tilde{E}(\mathbb{F}_5) = 6$ ve $\#\tilde{E}(\mathbb{F}_7) = 13$ verir. $\gcd(6, 13) = 1$ olduğundan burulma alt grubu aşikârdır. $(-2, 3)$ ya da $(2, 5)$ gibi, $O$ dışındaki her rasyonel nokta sonsuz mertebelidir.
:::

::: algorithm alg:tors-reduce (İndirgemeyle burulma alt grubu için bir sınır)
Girdi: $D = 4a^3 + 27b^2 \neq 0$ olan $a$, $b$ tam sayıları ve bir $N$ sınırı.

1. $g = 0$ olsun.
2. $p \nmid D$ olan ve $p \leq N$ koşulunu sağlayan, tek sayı olan her $p$ asalı için $n_p = \#\tilde{E}(\mathbb{F}_p)$ sayısını bulun: bir $\tilde{O}$ noktası, artı her $x \in \mathbb{F}_p$ için $y^2 = x^3 + ax + b$ koşulunu sağlayan $y$ sayısı.
3. $g$ yerine $\gcd(g, n_p)$ koyun.
4. $E(\mathbb{Q})_{\mathrm{tors}}$'un mertebesinin bir katı olan $g$'yi döndürün.
:::

Adım 2'deki sayım, $p$ modülündeki kareler bir kez tabloya dökülürse her asal için $p$ adım sürer. Aşağıdaki Go fonksiyonu aynı paketteki `Count` fonksiyonunu kullanır.

```go file=examples/T4/torsion/reduce.go region=reduce
// ReductionBound returns the primes p <= maxP of good reduction for
// y^2 = x^3 + ax + b, that is p odd and p not dividing 4a^3 + 27b^2, the
// counts #E(F_p) at these primes, and their gcd. The torsion subgroup of
// E(Q) injects into each E(F_p), so its order divides the gcd.
func ReductionBound(a, b, maxP int64) (primes []int64, counts []int, g int) {
    D := Disc(a, b)
    for p := int64(3); p <= maxP; p += 2 {
        if !big.NewInt(p).ProbablyPrime(0) {
            continue
        }
        if new(big.Int).Rem(D, big.NewInt(p)).Sign() == 0 {
            continue // bad reduction at p
        }
        n := Count(a, b, p)
        primes, counts = append(primes, p), append(counts, n)
        g = gcd(g, n)
    }
    return primes, counts, g
}
```

Sınırın keskin olması gerekmez. $y^2 = x^3 - 4x$ için burulma alt grubu $\{O, (0, 0), (2, 0), (-2, 0)\}$ kümesidir, mertebesi 4'tür ve en büyük ortak bölen 4'tür. $y^2 = x^3 + 4x$ için burulma alt grubu mertebesi 4 olan devirli bir gruptur ve en büyük ortak bölen yine 4'tür. En büyük ortak bölen mertebeyi görür ama yapıyı görmez.

::: check chk:tors-reduction
1. $y^2 = x^3 + 8$ eğrisinin, yazıldığı biçimde, hangi asallarda iyi indirgemesi vardır?
2. $y^2 = x^3 + 64$ denklemi 2'de minimal midir? 3'te?
3. $\#\tilde{E}(\mathbb{F}_5) = 6$ ve $\#\tilde{E}(\mathbb{F}_7) = 3$ ise @thm:tors-reduction-injective, $y^2 = x^3 + 4$ hakkında ne söyler?
:::

---
title: Alt tur eleme gevşetmesi
source: content/C7-combinatorial-optimization/12-travelling-salesman/04-trsp-subtour.md
source_hash: "be78b550"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki kısa tur

Bir tur her köşede tam olarak iki ayrıt kullanır. Bunu sayılarla yazmak kolaydır. Turun ayrıtları için $x_e = 1$, öbürleri için $x_e = 0$ olsun. O zaman her $v$ köşesi için $x(\delta(v)) = 2$'dir; burada $x(F)$, $e \in F$ olan $x_e$'lerin toplamıdır. Şimdi bütün $x_e \ge 0$ gerçek sayılarına izin verin ve en küçük $cx$ maliyetini arayın. Bu doğrusal program haritayla ne yapar?

AH, BE, CF ve DG çiftleri için $x_e = 2$, kalanlar için $x_e = 0$ ile 36 maliyetini döndürür. Sürücü A'dan H'ye gidip döner, B'den E'ye gidip döner ve bu böyle sürer. Bütün denklemler sağlanır, ama bu bir tur değildir. Tam sayılı olan, ama tur olmayan başka çözümler de vardır. @fig:trsp-subtours içindeki iki tur, A, B, E, H ve C, D, G, F, de her denklemi sağlar.

::: figure fig:trsp-subtours {fig=c7-trsp-subtours width=0.9}
İki kısa tur, 18 km'lik A, B, E, H ve 20 km'lik C, D, G, F. Her kasabanın iki ayrıtı vardır. Kesikli eğri $\{A, B, E, H\}$ kümesinin kesimidir. AC, BC, DE yolları ve iki taraf arasındaki öbür bütün çiftler kullanılmaz, dolayısıyla kesimin değeri 0'dır. Bir tur onu en az iki kez geçer.
:::

Bunlarda yanlış olan nedir? Kimse $U = \{A, B, E, H\}$ kümesinden hiçbir zaman çıkmaz. Bir tur ondan çıkmak ve geri gelmek zorundadır, dolayısıyla $\delta(U)$ kesiminin en az iki ayrıtını kullanır. Bu, bir doğrusal eşitsizlik daha demektir ve her kasaba kümesi için böyle bir eşitsizlik vardır.

::: definition def:trsp-subtour-lp (Alt tur eleme gevşetmesi) {lean="none: Mathlib has no linear programs over graphs"}
$V$, $n \ge 3$ köşeli bir küme, $E$, $V$'nin bütün çiftlerinin kümesi olsun ve $c \in \mathbb{R}^E$ olsun. Şu doğrusal programa **alt tur eleme gevşetmesi** (subtour relaxation) denir:
$$ \min cx \quad \text{kısıtlar:} \quad x(\delta(v)) = 2 \ (v \in V), \qquad x(\delta(U)) \ge 2 \ (\emptyset \neq U \subsetneq V), \qquad x \ge 0 . $$ {#eq:trsp-subtour}
Değeri $\operatorname{sub}$'dur ve çözümlerinin kümesi *alt tur politopudur*.
:::

Bir $U$ kümesi ve tümleyeni aynı eşitsizliği verir. $\lvert U \rvert = 1$ için eşitsizlik denklemden çıkar. Demek ki $2^{n-1} - 1 - n$ eşitsizlik kalır. Sekiz kasaba için bunlar 119 tanedir.

Bir turun geliş vektörü bir çözümdür, çünkü bir tur her kesimi en az iki kez geçer. Demek ki program bir gevşetmedir (@def:gopt-relaxation) ve $\operatorname{sub} \le \operatorname{opt}$'tur. Politop sınırlıdır, çünkü eşitsizlikler $x_e \le 1$'i de verir (@exr:trsp-upper-bound). Demek ki minimum vardır.

*Tam sayılı çözümler tam olarak turlardır.* $x$'in elemanları tam sayıysa her eleman 0 ya da 1'dir ve her köşede $x_e = 1$ olan iki ayrıt vardır. Demek ki bu ayrıtlar ayrık döngüler oluşturur. İki ya da daha çok döngü varsa bir döngünün köşeleri, izin verilmeyen $x(\delta(U)) = 0$ koşuluna uyan bir $U$ kümesidir. Demek ki yalnızca bir döngü vardır ve o bir turdur.

## Haritanın değeri

Her köşeye işareti serbest olan bir $p_v$ fiyatı ve $2 \le \lvert U \rvert \le n - 2$ olan her kesime bir $y_U \ge 0$ sayısı verin. Dual program şudur:
$$ \max \ 2 \sum_{v} p_v + 2 \sum_{U} y_U \quad \text{kısıtlar:} \quad p_u + p_v + \sum_{U \,:\, uv \in \delta(U)} y_U \le c(uv) \ \text{ her çift için: } uv . $$ {#eq:trsp-dual}
Burada tümler her çiftten bir küme alırız. Şimdi Kısım 12.1'i yeniden okuyun. Disklerin yarıçapları fiyatlardır, hendeğin genişliği $y_{\{C, F\}} = 1$'dir ve 28 çift için kontrol ettiğimiz koşul @eq:trsp-dual programının kısıtıdır. Değer $2 \cdot 18 + 2 \cdot 1 = 38$'dir.

::: example ex:trsp-map-value (Gevşetme en iyi turu bulur)
ABCFGDEH turu, $cx = 38$ olan bir @eq:trsp-subtour çözümüdür ve diskler ile hendek, değeri 38 olan bir dual çözümdür. @prop:pldy-duality önermesinin zayıf kısmı gereğince ikisi de optimaldir ve $\operatorname{sub} = 38 = \operatorname{opt}$'tur.

Kesimlerin eşitsizlikleri olmadan değer 36'ydı. Hendeksiz diskler, bu daha küçük programın değeri 36 olan bir dual çözümüdür ve dolayısıyla 36 onun gerçek değeridir. 36'dan 38'e geçmek için bir eşitsizlik yeter. En iyi çözüm tek değildir: üç en iyi turun ve bütün karışımlarının değeri 38'dir.
:::

Tamamlayıcı gevşeklik (@prop:pldy-slackness) gereğince her en iyi çözüm yalnızca @eq:trsp-dual içinde eşitlik olan çiftleri kullanır ve bunlar 12 yoldur. Ayrıca $x(\delta(\{C, F\})) = 2$'dir. Demek ki bir dual çözüm bütün en iyi turları bulmaya yardım eder.

Genel olarak fiyatlar negatif olabilir ve o zaman disklerle resim işlemez. Birçok başka kasaba arasındaki gidişlerin üzerinde duran bir kasaba negatif bir fiyat alabilir. Değer de $\operatorname{opt}$'tan küçük olabilir. Kısım 12.7'de örnekler vardır.

## Sağlanmayan eşitsizliği bulun

40 kasaba için $5 \cdot 10^{11}$'den çok kesim eşitsizliği vardır. Hiçbir bilgisayar hepsini yazmaz. Ama yazması da gerekmez. Bütün derece denklemlerini sağlayan bir $x \ge 0$ vektörü alın. $x_e$'yi $e$ ayrıtının kapasitesi olarak düşünün. O zaman kesimlerin eşitsizlikleri tek bir şey söyler: *kapasiteleri $x$ olan çizgenin en küçük kesimi en az 2'dir.* Bölüm 4 bir en küçük kesimi hızla bulur.

::: proposition prop:trsp-separation (Alt tur eleme gevşetmesi için ayırma) {lean="none: rests on a theorem that is stated with its source"}
$n \ge 3$ ve $x \in \mathbb{Q}^E$ olsun.

1. $O(n^3)$ adımlık bir algoritma ya $x$'in alt tur politopunda olduğunu söyler ya da @eq:trsp-subtour programının $x$'in sağlamadığı bir kısıtını döndürür.
2. Rasyonel maliyetler için alt tur eleme gevşetmesinin bir en iyi çözümü ve değeri polinom zamanda bulunabilir.
:::

::: proof
*Madde 1.* $x$'in bütün elemanlarına ve bütün $x(\delta(v))$ toplamlarına bakın. Bu $O(n^2)$ adım gerektirir. Bir $x_e < 0$ ya da bir $x(\delta(v)) \neq 2$ ise bu kısıtı döndürün. Aksi hâlde bütün kapasiteler en az 0'dır ve Stoer-Wagner algoritması, $\emptyset \neq U \subsetneq V$ olan ve $x(\delta(U))$ değeri en küçük olan bir $U$ kümesini $O(n^3)$ adımda bulur (@thm:fcut-stoer-wagner). Bu değer 2'den küçükse $U$'nun eşitsizliği sağlanmaz. En az 2 ise hepsi sağlanır.

*Madde 2.* Bütün kısıtların katsayıları 0 ve 1, sağ yanları 0 ve 2'dir. Demek ki her birinin büyüklüğü $O(n^2)$ bittir ve bütün alt tur politoplarının sınıfı @thm:pldy-gls teoreminin varsayımlarını sağlar. Birinci madde ayırma problemini polinom zamanda çözer. Demek ki teorem polinom zamanda bir en iyi çözüm verir. Politop boş değildir, çünkü turları içerir, ve sınırlıdır.
:::

Kısım 2.8, @thm:pldy-gls teoremini kaynağıyla ifade eder ve ispatlamaz. Demek ki ikinci maddedeki “polinom zamanda” sözleri bu teoreme dayanır. Bu bölümün başka hiçbir ispatı ikinci maddeyi kullanmaz.

Uygulamada Kısım 2.9'un döngüsü kullanılır. Derece denklemleriyle başlayın, programı çözün ve bir en küçük kesim isteyin. Değeri 2'nin altındaysa eşitsizliğini ekleyin ve yeniden çözün. @prop:pldy-loop-correct gereğince döngü doğru değerle durur, çünkü sonlu sayıda eşitsizlik vardır. Yineleme sayısı için kimse polinom bir sınır bilmiyor, ama gerçek haritalarda bu sayı küçüktür.

```go file=examples/C7/tour/relax.go region=separation
q := big.NewInt(1) // a common denominator
for _, v := range x {
    q.Mul(q, new(big.Int).Div(v.Denom(), new(big.Int).GCD(nil, nil, q, v.Denom())))
}
var edges []flows.Edge
for i, v := range x {
    if v.Sign() > 0 {
        c := new(big.Int).Mul(v.Num(), new(big.Int).Div(q, v.Denom()))
        edges = append(edges, flows.Edge{U: p.Pairs[i][0], V: p.Pairs[i][1], Cap: int(c.Int64())})
    }
}
value, side, _ := flows.StoerWagner(p.N, edges)
if int64(value) >= 2*q.Int64() {
    return polyhedra.Row{}, false
}
p.Sets = append(p.Sets, side)
return p.cutRow(side), true
```

Kapasiteler kesirdir. Program onları ortak bir $q$ paydasıyla çarpar; böylece en küçük kesim tam sayılarla ve hatasız hesaplanır. Sonraki satırlar döngüyü başlatır. Döngü maksimize eder, dolayısıyla maliyetlere eksi işareti konur.

```go file=examples/C7/tour/relax.go region=relax
p := &Program{N: len(d), Pairs: pairs}
c := make([]*big.Rat, len(pairs)) // the loop maximizes, so the costs get a minus sign
for i, e := range pairs {
    c[i] = big.NewRat(int64(-d[e[0]][e[1]]), 1)
}
rounds, t, err := polyhedra.CuttingLoop(c, p.Degrees(), p.Violated)
```

Haritada döngü bir kesime ihtiyaç duyar. İlk çözümde AH, BE, CF ve DG üzerinde $x_e = 2$ vardır. Yordam, $x(\delta(U)) = 0$ olan $U = \{D, G\}$ kümesini döndürür. Bu eşitsizlikle bir sonraki çözüm ACFGDEBH turudur ve sağlanmayan hiçbir kesim kalmaz. Programın dual çözümü bizimki değildir. A'dan H'ye fiyatları 3, 2, 3, 1, 2, 2, 3, 2 ve $\{D, G\}$ için genişliği 1'dir; değeri de $2 \cdot 18 + 2 = 38$'dir.

Bu, Dantzig, Fulkerson ve Johnson'ın 1954 tarihli yöntemidir. Amerika Birleşik Devletleri'nin 49 kentinden geçen bir turun en kısa tur olduğunu elle ispatladılar [@dantzigfulkersonjohnson1954]. Bütün eşitsizlikleri yazmadılar. Yalnızca ihtiyaç duyduklarını eklediler.

::: check chk:trsp-subtour
1. Dört köşe için altı çiftin hepsinde $x_e = \frac23$ olsun. $x$ alt tur politopunda mıdır?
2. Birinci sorudaki $x$ vektörünü turların bir karışımı olarak yazın.
3. Harita için bir program yalnızca derece denklemlerini içeriyor. İki kısa turun ayrıtlarında $x_e = 1$ olan $x$ vektörü, maliyeti en küçük olan bir köşe çözümü müdür?
4. Programın 3, 2, 3, 1, 2, 2, 3, 2 fiyatları ve $\{D, G\}$ kümesi olan dual çözümünü AC, DE, CD ve FG çiftleri için kontrol edin.
:::

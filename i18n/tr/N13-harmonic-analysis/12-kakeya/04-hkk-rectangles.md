---
title: "İnce dikdörtgenler üzerindeki ortalamalar"
source: content/N13-harmonic-analysis/12-kakeya/04-hkk-rectangles.md
source_hash: "f05a5db0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bütün yönler aynı anda

Kısım 1.7'nin $M_a f(x)$ maksimal fonksiyonu, $|f|$'nin, düzlemde $x$'i içeren, kenarları herhangi bir yönde olan bütün açık dikdörtgenler üzerindeki ortalamalarının supremumudur. @prop:hmx-all-directions gereğince $p \le 2$ için $L^p$ üzerinde sınırsızdır. Orada neden, $M_a f$'nin uzaktaki büyüklüğüydü. Ağaç, bütün $p < \infty$ için işleyen yerel bir neden verir.

::: theorem thm:hkk-rectangles (Bütün yönlerde dikdörtgenler) {lean="none: new; Mathlib has no maximal function over rectangles"}
$1 \le p < \infty$ için öyle bir $C$ sabiti yoktur ki bütün $f \in L^p(\mathbb{R}^2)$ için $\lVert M_a f \rVert_p \le C \lVert f \rVert_p$ olsun. Yalnızca, sabit tutulan tek bir diskin kompakt alt kümelerinin gösterge fonksiyonlarına izin versek bile böyle bir sabit yoktur.
:::

$f$ bir ağacın gösterge fonksiyonu olsun. $T_j$'nin ve $R_j$ yansımasının çevresindeki ince bir dikdörtgenin büyük bir parçası $T_j$'nin içindedir. Demek ki $M_a f$, $R_j$ üzerinde büyüktür ve $R_j$ kümeleri ayrıktır.

::: proof
$T$'nin köşeleri $(-\frac12, 0)$, $(\frac12, 0)$ ve $(0, 1)$ olsun. $\varepsilon > 0$ için $T_1, \dots, T_N$, $N = 2^k$ olmak üzere, $T$'nin, $E$ birleşiminin alanı $\varepsilon$'dan küçük olan bir ağacı olsun. $T_j$'nin tabanının uzunluğu $w = \frac1N \le \frac12$'dir. $u$, $T_j$'nin tabanının orta noktasından $V_j$ köşesine giden vektör ve $h = (1, 0)$ olsun. O zaman $|u| \le \frac{\sqrt5}{2}$'dir ve
$$ T_j \cup R_j \subset \big\{ V_j + \tau u + s h : |\tau| \le 1 , \ |s| \le \tfrac w2 \big\} . $$ {#eq:hkk-parallelogram}
Bu paralelkenar, bir kenarı $u$'ya paralel olan bir dikdörtgenin içindedir. Dikdörtgenin öteki kenarı en çok $w$, $u$'ya paralel kenarı en çok $\sqrt5 + w < 2.8$'dir. Demek ki paralelkenar, alanı en çok $3w$ olan bir açık dikdörtgenin içindedir. $x \in R_j$ için bu dikdörtgen $x$'i ve $T_j$'yi içerir ve $|T_j| = \frac w2$'dir. Demek ki
$$ M_a 1_E(x) \ge \frac{w/2}{3w} = \frac16 \qquad \Big( x \in \bigcup_j R_j \Big) . $$ {#eq:hkk-one-sixth}
@lem:hkk-reach gereğince $R_j$'ler ayrıktır, dolayısıyla birleşimlerinin alanı $|T| = \frac12$'dir. Buradan $\lVert M_a 1_E \rVert_p^p \ge \frac12 \, 6^{-p}$, oysa $\lVert 1_E \rVert_p^p < \varepsilon$'dur. Bütün kümeler tek bir diskin içindedir ve $\varepsilon$ keyfîdir.
:::

::: example ex:hkk-growth (Norm ne kadar hızlı büyür)
@exr:hkk-best-ratio alıştırmasının oranlarıyla ağacı alın. Alanı en çok $\frac{2}{k+2} |T|$'dir ve $R_j$'lerin birlikte alanı $|T|$'dir. Demek ki @eq:hkk-one-sixth şunu verir:
$$ \frac{\lVert M_a 1_E \rVert_p}{\lVert 1_E \rVert_p} \ge \frac16 \Big( \frac{k+2}{2} \Big)^{1/p} . $$ {#eq:hkk-growth}
$p = 2$ ve $k = 10$ için sağ taraf $\frac{\sqrt6}{6} = 0.408$'dir. Bu hiçbir şey söylemez, çünkü $E$'nin içi üzerinde $M_a 1_E = 1$'dir, dolayısıyla oran her durumda en az $1$'dir. Sağ taraf yalnızca $k > 70$ için, yani $2^{70}$'ten çok ince üçgen için $1$'den büyüktür. Demek ki bilgisayarda yapılan küçük bir deney $M_a$'nın sınırsız olduğunu göstermez. Yönlerin $N = 2^k$ sayısı cinsinden sınırın mertebesi $(\log N)^{1/p}$'dir.
:::

@thm:hmx-strong teoreminin güçlü maksimal fonksiyonu $p > 1$ için sınırlıdır. Fark, yönlerin sayısıdır. $N$ ince üçgenli bir ağaç için yalnızca $N$ yön kullanılır ve sınır $N$ ile büyümek zorundadır. Sonraki kısım, düzlemde bununla ilişkili bir maksimal fonksiyonu sınırlar ve orada $p = 2$ için büyüme yalnızca bir logaritmanın bir kuvvetidir.

## Nikodym'in kümeleri

Türev alma için de benzer bir küme vardır.

::: definition def:hkk-nikodym (Nikodym kümesi) {lean="none: Mathlib has no Nikodym sets"}
Alanı $1$ olan ve şu özelliği taşıyan bir $N \subseteq [0, 1]^2$ kümesine **Nikodym kümesi** (Nikodym set) denir: Her $x \in N$ için $\ell_x \cap N = \{x\}$ olan bir $\ell_x$ doğrusu vardır.
:::

Nikodym 1927'de böyle kümelerin var olduğunu ispatladı [@nikodym1927]. Bunu ispatsız ifade ediyoruz. Tuhaf bir sonucu vardır. Alanı $\frac12$'den büyük olan kompakt bir $F \subset N$ kümesi alın ve $x \in F$ olsun. $\ell_x$'in, $x$ çevresindeki $r$ uzunluğunda bir parçası $F$ ile yalnızca $x$'te kesişir. Bu parça çevresinde, genişliği $0$'a giden dikdörtgenler $F$'nin gittikçe daha azını içerir: her $\eta > 0$ için, ince olanlar $F$ ile yalnızca $x$'e uzaklığı $\eta$'dan küçük olan yerlerde kesişir. Demek ki $1_F(x) = 1$ olduğu hâlde $1_F$'nin bunlar üzerindeki ortalamaları $0$'a yakınsar. Lebesgue teoremi, bütün yönlerdeki ince dikdörtgenler için $F$'nin her noktasında yanlıştır. @cor:hmx-strong-differentiation gereğince iki yön için bu olamaz.

::: check chk:hkk-rectangles
1. $M_a$'nın $L^\infty(\mathbb{R}^2)$ üzerindeki normu nedir?
2. $p < \infty$ için $|\{M_a f > \beta\}| \le C \beta^{-p} \lVert f \rVert_p^p$ gibi bir sınırın da olmadığını gösterin.
3. İspat, $T_j$ üçgenlerinin ince olmasını nerede kullanır?
:::

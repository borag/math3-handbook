---
title: Tam k-parçalı hiperçizgeler
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/03-esst-partite.md
source_hash: "6a781a35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kővári, Sós ve Turán'ın sınırı (@thm:tur-kst), yoğunluğu pozitif olan bir çizgenin, $n$ yeterince büyük olduğunda $K_{t,t}$ içerdiğini söyler. Erdős aynı şeyi 1964'te hiperçizgeler için ispatladı [@erdos1964a]. Birçok kopyayı bir şişirmeye dönüştüren adım budur.

::: definition def:esst-complete-partite (Tam k-parçalı hiperçizge)
$k \ge 2$ olsun. $k$-düzgün bir hiperçizgenin köşeleri, bazıları boş olabilen $k$ sınıfa, her ayrıtın her sınıfta tek bir köşesi olacak şekilde ayrılabiliyorsa bu hiperçizgeye [$k$-parçalı]{.idx} denir. Boş olmayan ayrık $k$ sınıfı $V_1, \dots, V_k$ olan ve ayrıtları, her sınıfta tek bir köşesi olan bütün kümeler olan hiperçizgeye **tam k-parçalı hiperçizge** (complete k-partite hypergraph) denir. Her sınıfın $t \ge 1$ köşesi varsa $K^{(k)}(t)$ yazarız.
:::

$K^{(k)}(t)$ hiperçizgesinin $kt$ köşesi ve $t^k$ ayrıtı vardır. $k = 2$ için bu, $K_{t,t}$ çizgesidir. $K^{(3)}(2)$ hiperçizgesinin sınıfları $\{1, 1'\}$, $\{2, 2'\}$, $\{3, 3'\}$ kümeleridir ve 8 ayrıtı vardır. Bunlar sekizyüzlünün 8 üçgenidir.

::: pitfall pit:esst-partite (Parçalı ve boyanabilir)
$k$-parçalı bir hiperçizgede her ayrıtın her sınıfta bir köşesi vardır. Hiçbir ayrıtın bir sınıfın içinde kalmaması yeterli değildir. 4 köşe üzerindeki bütün üçlüleri alın. $\{1, 2\}$ ve $\{3, 4\}$ sınıflarının içinde hiçbir ayrıt yoktur. Ama hiperçizge 3-parçalı değildir: 3 sınıf olduğunda 4 köşeden ikisi aynı sınıfta bulunur ve bir üçlü bunların her ikisini de içerir.
:::

::: theorem thm:esst-erdos-partite (Erdős)
$k \ge 2$ ve $t \ge 1$ olsun. $k$ ve $t$'ye bağlı öyle bir $n_0$ vardır ki $n \ge n_0$ köşeli ve $n^{k - 1/t^{k-1}}$ sayısından fazla ayrıtı olan her $k$-düzgün hiperçizge $K^{(k)}(t)$ içerir.
:::

İspat $k$ üzerinden tümevarımladır. İspat, bağlarının büyük bir ortak kısmı olan $t$ köşeli bir $T$ kümesi bulur ve bu ortak kısma $k - 1$ durumunu uygular. @fig:esst-partite, $k = 3$ durumundan $k = 2$ durumuna geçiş adımını gösterir. Bir $x$ köşesinin *bağı*, $S \cup \{x\}$ bir ayrıt ve $x \notin S$ olacak şekildeki bütün $S$ kümelerinin $(k-1)$-düzgün hiperçizgesidir.

::: figure fig:esst-partite {fig=d7-esst-partite width=1}
$t = 2$ ile $k = 3$ durumundan $k = 2$ durumuna geçiş adımı. (a) $x$'in bağı ve (b) $y$'nin bağı, aynı altı köşe üzerindeki çizgelerdir. (c) Ortak kısımlarında bir 4-döngü vardır; bu, sınıfları $\{1, 2\}$ ve $\{4, 5\}$ olan $K_{2,2}$ çizgesidir. $\{x, y\}$ sınıfıyla birlikte $K^{(3)}(2)$ hiperçizgesinin 8 ayrıtını verir.
:::

::: proof
$t = 1$ için bir ayrıt yeterlidir ve hiperçizgenin $n^{k-1} \ge 1$ sayısından fazla ayrıtı vardır. O hâlde $t \ge 2$ olsun. $k$ üzerinden tümevarım kullanırız.

*$k = 2$ durumu.* $s = t$ ile @thm:tur-kst gereğince, $K_{t,t}$ içermeyen bir çizgenin en çok $\frac{1}{2} (t-1)^{1/t} n^{2 - 1/t} + \frac{1}{2} (t-1) n$ ayrıtı vardır. $t < 2^t$ olduğundan $(t-1)^{1/t} \le t^{1/t} < 2$ olur. Bu yüzden birinci terim, bir $c < 1$ sabitiyle $c \, n^{2 - 1/t}$ biçimindedir. İkinci terim $o(n^{2 - 1/t})$ olur. Demek ki büyük $n$ için toplam $n^{2 - 1/t}$ sayısından küçüktür.

*Adım.* $k \ge 3$ olsun ve teoremin $k - 1$ için $n_0(k - 1, t)$ sayısıyla geçerli olduğunu varsayalım. $\mathcal{G}$ hiperçizgesinin $n$ köşesi ve $e > n^{k - 1/t^{k-1}}$ ayrıtı olsun. $k - 1$ köşeli bir $S$ kümesi için $d(S)$, $S$'yi içeren ayrıtların sayısı olsun. O zaman $\sum_S d(S) = ke$ olur; dolayısıyla $d(S)$ sayılarının bütün $\binom{n}{k-1}$ küme üzerindeki ortalaması şudur:
$$ a = \frac{ke}{\binom{n}{k-1}} \ge \frac{k! \, e}{n^{k-1}} > k! \; n^{1 - 1/t^{k-1}} . $$
$T$, $t$ köşeli bir küme ve her $x \in T$ için $S \cup \{x\}$ bir ayrıt olacak şekildeki $(T, S)$ ikililerini sayalım. Her $S$, $\binom{d(S)}{t}$ ikilide bulunur. $z \ge t - 1$ için $\varphi(z) = z (z - 1) \cdots (z - t + 1)/t!$ ve $z < t - 1$ için $\varphi(z) = 0$ olsun. Bu fonksiyon $\mathbb{R}$ üzerinde dışbükeydir ve her $d \ge 0$ tam sayısı için $\varphi(d) = \binom{d}{t}$ olur. Jensen eşitsizliği (@thm:jensen) gereğince ikililerin sayısı en az $\binom{n}{k-1} \varphi(a)$ olur. $T$ kümelerinin sayısı $\binom{n}{t} \le n^t/t!$ olur. $a \ge t$ ise $\varphi(a) \ge (a - t + 1)^t/t!$ olur. Demek ki bir $T$ kümesinin bulunduğu ikililerin sayısı en az şu kadardır:
$$ \frac{\binom{n}{k-1} \, \varphi(a)}{\binom{n}{t}} \ge \binom{n}{k-1} \left( \frac{a - t + 1}{n} \right)^t $$ {#eq:esst-link}
Böyle bir $T$'yi sabit tutalım ve $\mathcal{G}_T$, bu $T$'nin ikililerindeki $S$ kümelerinin $(k-1)$-düzgün hiperçizgesi olsun.

*Büyük $n$.* $t \ge 2$ olduğundan $n^{1 - 1/t^{k-1}}$ sayısı sonsuza ıraksar. Bu yüzden $k$ ve $t$'ye bağlı öyle bir $n_1$ vardır ki $n \ge n_1$ için şunlar geçerlidir:
$$ a - t + 1 \ge (k! - 1) \, n^{1 - 1/t^{k-1}} \qquad \text{ve} \qquad \binom{n}{k-1} \ge \frac{n^{k-1}}{2 \, (k-1)!} . $$
Dolayısıyla $a - t + 1 \ge k! - 1 \ge 5$ olur. Buradan $a \ge t$ çıkar ve @eq:esst-link eşitsizliğinin sağ tarafı en az şu kadardır:
$$ \frac{(k! - 1)^t}{2 \, (k - 1)!} \; n^{k - 1 - 1/t^{k-2}} > n^{(k-1) - 1/t^{k-2}} , $$
çünkü $(k! - 1)^t \ge (k! - 1)^2 > 2 \, (k-1)!$ eşitsizliği $k \ge 3$ için geçerlidir. $n \ge n_0(k, t) = \max(n_1, n_0(k-1, t))$ olsun. O zaman tümevarım hipotezi gereğince $\mathcal{G}_T$, $K^{(k-1)}(t)$ içerir. Bunun köşeleri $T$'de değildir, çünkü $\mathcal{G}_T$ hiperçizgesinin bir $S$ ayrıtı $T$'nin hiçbir köşesini içermez ve $K^{(k-1)}(t)$ hiperçizgesinin her köşesi bir ayrıtta bulunur. Demek ki $T$ ile $K^{(k-1)}(t)$ hiperçizgesinin $k - 1$ sınıfı, $t$ büyüklüğünde $k$ ayrık sınıftır. Her sınıfta tek bir köşesi olan her küme, $\mathcal{G}_T$ hiperçizgesinin bir $S$ ayrıtı ve bir $x \in T$ için $S \cup \{x\}$ biçimindedir; dolayısıyla $\mathcal{G}$ hiperçizgesinin bir ayrıtıdır.
:::

::: corollary cor:esst-partite-zero (Parçalı hiperçizgelerin Turán yoğunluğu 0'dır)
$\mathcal{H}$, en az bir ayrıtı olan $k$-parçalı $k$-düzgün bir hiperçizge olsun. O zaman $\pi(\mathcal{H}) = 0$ olur. Her $\varepsilon > 0$ ve $t \ge 1$ için, $n$ köşeli ve en az $\varepsilon n^k$ ayrıtı olan her $k$-düzgün hiperçizge, $n$ sayısı $k$, $t$ ve $\varepsilon$ cinsinden yeterince büyük olduğunda $K^{(k)}(t)$ içerir.
:::

::: proof
$n^{-1/t^{k-1}} \to 0$ olduğundan, büyük $n$ için $\varepsilon n^k > n^{k - 1/t^{k-1}}$ olur. Bu, ikinci iddiayı verir. Şimdi $\mathcal{H}$, $t = v(\mathcal{H})$ ile $K^{(k)}(t)$ içinde bulunur, çünkü $\mathcal{H}$ hiperçizgesinin her sınıfında en çok $t$ köşe vardır. Demek ki her $\varepsilon > 0$ ve bütün büyük $n$ için $\operatorname{ex}(n, \mathcal{H}) < \varepsilon n^k$ elde ederiz. Büyük $n$ için $\binom{n}{k} \ge n^k/(2 \, k!)$ olduğundan oran $2 \, k! \, \varepsilon$ sayısından küçüktür. Demek ki $\pi(\mathcal{H}) = 0$ olur.
:::

::: example ex:esst-partite-numbers (Teorem ne zaman bir şey söyler?)
$k = 3$ ve $t = 2$ olsun. Sınır $n^{3 - 1/4} = n^{2.75}$ olur. $n$ köşeli bir hiperçizgenin $n^3/6$ sayısından az ayrıtı vardır; bu yüzden varsayım yalnızca $n^{-1/4} < 1/6$, yani $n > 6^4 = 1296$ ise sağlanabilir. $t = 3$ için üs $3 - 1/9$ olur ve $n > 6^9 = 10\,077\,696$ gerekir. Teorem, büyük $n$ hakkında bir önermedir. Üs $k$'ye yakındır ve en iyi üs olduğu bilinmemektedir: @exr:esst-random-partite daha küçük bir üsle bir alt sınır verir.
:::

::: check chk:esst-partite
1. $K^{(3)}(4)$ hiperçizgesinin kaç ayrıtı vardır ve 12 köşeli bir hiperçizge olarak yoğunluğu nedir?
2. İspatta $\mathcal{G}_T$ hiperçizgesinin hiçbir ayrıtı neden $T$'nin bir köşesini içermez?
3. $t = 1$ olduğunda teorem hangi hiperçizgeyi bulur?
:::

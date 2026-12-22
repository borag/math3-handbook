---
title: Kompaktlığın diğer biçimleri
source: content/G1-topology/05-compact-spaces/04-tcpt-variants.md
source_hash: "cb17129b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Metrik uzaylar için N3, örtülerle kompaktlık ile dizilerle kompaktlığın denk olduğunu ispatlamıştı (@thm:cpt-sequential-equivalence). Bir topolojik uzayda bu ikisi farklıdır ve aralarında iki biçim daha vardır.

::: definition def:tcpt-limit-point-compact (Yığılma noktası kompakt uzay)
Bir $X$ topolojik uzayının her sonsuz alt kümesinin $X$ içinde bir yığılma noktası varsa $X$ uzayına **yığılma noktası kompakt** (limit point compact) denir.
:::

::: lean def:tcpt-limit-point-compact
:::

::: definition def:tcpt-countably-compact (Sayılabilir kompakt uzay)
Bir $X$ topolojik uzayının her sayılabilir açık örtüsünün sonlu bir alt örtüsü varsa $X$ uzayına **sayılabilir kompakt** (countably compact) denir.
:::

::: lean def:tcpt-countably-compact
:::

@def:cpt-sequentially-compact tanımındaki gibi, bir uzaydaki her dizinin yakınsak bir alt dizisi varsa uzay dizisel kompakttır; burada yakınsama @def:tsp-convergence anlamındadır.

::: theorem thm:tcpt-variants (Kompaktlık biçimleri)
$X$ bir topolojik uzay olsun.

1. $X$ kompakt ya da dizisel kompakt ise $X$ sayılabilir kompakttır.
2. $X$ sayılabilir kompakt ise $X$ yığılma noktası kompakttır.
3. $X$ bir Hausdorff uzayı ve yığılma noktası kompakt ise $X$ sayılabilir kompakttır.
4. $X$ bir metrik uzay ise dört biçim denktir.
:::

::: proof
1. Kompakt bir uzay, tanım gereğince sayılabilir kompakttır. $X$ dizisel kompakt olsun ve $U_1, U_2, \dots$ sonlu alt örtüsü olmayan bir açık örtü olsun. $x_n \notin U_1 \cup \dots \cup U_n$ seçin. Bir $(x_{n_k})$ alt dizisi bir $x$ noktasına yakınsar ve bir $N$ için $x \in U_N$ olur. O zaman büyük $k$ için $x_{n_k} \in U_N$ olur. Ama $n_k \ge N$ için $x_{n_k}$ noktası $U_N$ içinde değildir.
2. $A$, yığılma noktası olmayan sonsuz bir küme olsun. $A$'nın $b_1, b_2, \dots$ farklı noktalarını alın ve $B$ bunların kümesi olsun. O zaman $B$'nin de yığılma noktası yoktur, yani $B$ kapalıdır ve her $b_n$ için $V_n \cap B = \{ b_n \}$ olan açık bir $V_n$ kümesi vardır. $X \setminus B$ ve $V_1, V_2, \dots$ kümeleri sayılabilir bir açık örtü oluşturur ve bunun hiçbir sonlu parçası $B$'yi örtmez.
3. $U_1, U_2, \dots$ sonlu alt örtüsü olmayan bir açık örtü olsun ve daha önceki gibi $x_n \notin U_1 \cup \dots \cup U_n$ seçin. Her nokta bir $U_N$ içindedir ve o zaman her $n \ge N$ için $x_n$'den farklıdır. Yani hiçbir nokta sonsuz sayıda terime eşit değildir ve $x_n$ noktalarının $A$ kümesi sonsuzdur. $x$, $A$'nın bir yığılma noktası olsun ve $x \in U_N$ olacak şekilde $N$ alın. $F = \{ x_1, \dots, x_{N - 1} \} \setminus \{ x \}$ sonlu kümesi kapalıdır, çünkü bir Hausdorff uzayında noktalar kapalıdır. Böylece $U_N \setminus F$, $x$ çevresinde açık bir kümedir ve $x$ dışında $A$'nın hiçbir noktasını içermez. Bu, $A$'nın bir yığılma noktası için mümkün değildir.
4. @thm:cpt-sequential-equivalence teoremi ile madde 1 ve 2 gereğince yığılma noktası kompakt bir metrik uzayın dizisel kompakt olduğunu göstermek yeter. Bir dizi bir değeri sonsuz kez alıyorsa sabit bir alt dizisi vardır. Almıyorsa değerler kümesi sonsuzdur ve bir $x$ yığılma noktası vardır. Her $B(x, 1/k)$ yuvarı sonsuz sayıda terim içerir, bu yüzden $d(x_{n_k}, x) < 1/k$ olacak şekilde $n_1 < n_2 < \cdots$ seçebiliriz.
:::

::: lean thm:tcpt-variants
:::

@fig:tcpt-variants dört biçimi teoremin oklarıyla ve geçersiz olan her okun üzerinde bir örnekle gösteriyor. $Y = \{ a, b \}$ kümesine aşikâr topolojiyi verin ve $X = \mathbb{N} \times Y$ olsun. $X$'in boş olmayan her alt kümesinin bir yığılma noktası vardır: $(n, b)$ noktası, $(n, a)$ içeren her kümenin yığılma noktasıdır ve $(n, a)$ noktası, $(n, b)$ içeren her kümenin yığılma noktasıdır. Ama $\{ n \} \times Y$ kümeleri, sonlu alt örtüsü olmayan sayılabilir bir açık örtü oluşturur. Yani $X$ yığılma noktası kompakttır ama sayılabilir kompakt değildir. Madde 3, böyle bir örneğin bir Hausdorff uzayı olamayacağını gösterir.

::: figure fig:tcpt-variants {fig=g1-tcpt-variants width=0.9}
Kompaktlığın dört biçimi. Kesiksiz ok, @thm:tcpt-variants teoreminin bir gerektirmesidir. Üstü çizili ok geçersizdir; etiketi, okun geçersiz olduğu bir uzayın adıdır. Bir metrik uzayda dört biçim denktir.
:::

Sayılabilir ordinallerin uzayı öbür farkları verir. @ex:tsp-omega-one örneğindeki gibi $[0, \omega_1)$ kümesine sıralama topolojisini verin.

::: proposition prop:tcpt-omega-one (Sayılabilir ordinaller)
$[0, \omega_1)$ uzayı dizisel kompakttır ve kompakt değildir.
:::

::: proof
$\alpha < \omega_1$ için $[0, \alpha)$ açık kümeleri $[0, \omega_1)$ uzayını örter. Bunların sonlu bir parçasının en büyük bir $\alpha$ değeri vardır ve bu parça $\alpha$ noktasını örtmez. Yani uzay kompakt değildir.

$(\alpha_n)$ sayılabilir ordinallerin bir dizisi olsun. Her $m > n$ için $\alpha_m < \alpha_n$ ise $n$ indisine tepe diyelim. Sonsuz sayıda $n_1 < n_2 < \cdots$ tepe olsaydı, $\alpha_{n_1} > \alpha_{n_2} > \cdots$ ordinallerin sonsuz bir azalan dizisi olurdu ve böyle bir dizi yoktur. Bu yüzden son tepeden sonra her $n$ indisinin, $\alpha_m \ge \alpha_n$ olan daha sonraki bir $m$ indisi vardır ve bu, $\gamma_1 \le \gamma_2 \le \cdots$ alt dizisini verir. Bu alt dizinin supremumu olan $\gamma$ sayılabilir bir ordinaldir, çünkü $\omega_1$ düzenlidir (@thm:cof-successor-regular) ve bu yüzden sayılabilir ordinallerin sayılabilir bir kümesi $\omega_1$'in altında sınırlıdır (@lem:cof-bounded). Dizi bir indisten itibaren sabitse yakınsar. Değilse $\gamma$ çevresindeki her açık küme, $\delta < \gamma$ olan bir $(\delta, \gamma]$ aralığı içerir. Bir $\gamma_k$ terimi $\delta$'dan büyüktür ve o zaman sonraki bütün terimler $(\delta, \gamma]$ içinde kalır. Yani $\gamma_k \to \gamma$.
:::

İspatın ilk kısmı $\omega_1$'in bir limit ordinal olmasını, ikinci kısmı $\omega_1$'in kofinalitesinin sayılamaz olmasını kullanır. @fig:tcpt-omega-one ikinci kısmı gösteriyor. @thm:tcpt-variants teoreminin 1. maddesi gereğince uzay sayılabilir kompakttır. Yani sayılabilir kompaktlık kompaktlığı vermez ve madde 4 gereğince $[0, \omega_1)$ uzayı metriklenebilir değildir. Öbür gerektirmenin geçersiz olduğunu görmek için daha büyük bir uzay gerekir. Bölüm 9, kompakt uzayların her çarpımının kompakt olduğunu ispatlar ve @exr:tcpt-not-sequential alıştırması bunu, yakınsak alt dizisi olmayan bir dizi içeren kompakt bir uzay bulmak için kullanır.

::: figure fig:tcpt-omega-one {fig=g1-tcpt-omega-one width=0.95}
$\omega_1$'in altındaki ordinaller bir doğru üzerinde çizilmiş. İşaretler sayılabilir ordinallerin bir dizisini gösterir ve $\gamma$ bunların supremumudur. $\gamma$ hâlâ sayılabilir bir ordinaldir, $\omega_1$'in çok altındadır ve bir alt dizi ona yakınsar.
:::

::: check chk:tcpt-variants
1. Sayılabilir kompakt bir uzayın kapalı bir alt kümesinin sayılabilir kompakt olduğunu gösterin.
2. Ayrık topolojili $\mathbb{N}$ yığılma noktası kompakt mıdır? Sonlu tümleyenler topolojisiyle?
3. $[0, \omega_1]$ kümesine sıralama topolojisini verin. $\omega_1$'in $[0, \omega_1)$ kümesinin bir yığılma noktası olduğunu ve sayılabilir ordinallerin hiçbir dizisinin $\omega_1$'e yakınsamadığını gösterin.
:::

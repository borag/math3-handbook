---
title: Jordan-Hölder teoremi
source: content/A3-groups/09-composition-series/02-jh-theorem.md
source_hash: "29869797"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}/60$ grubunun 12 bileşim serisi vardır. @fig:jh-opening bunlardan ikisini çizer: birinde çarpanlar $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$ sırasıyla, ötekinde $\mathbb{Z}/5, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$ sırasıyla gelir. Öbür on seri aynı dört çarpanı başka sıralarla verir. Bu kısmın teoremi, sonlu bir grubun bütün bileşim serilerinde çarpanların listesinin aynı olduğunu söyler.

## Denk seriler

::: definition def:jh-equivalent-series (Denk seriler)
Bir $G$ grubunun $G = G_0 \supseteq \dots \supseteq G_m = \{e\}$ ve $G = H_0 \supseteq \dots \supseteq H_n = \{e\}$ biçimindeki iki alt normal serisi için $m = n$ ise ve $\{0, 1, \dots, n - 1\}$ kümesinin aşağıdaki koşulu sağlayan bir $\sigma$ birebir örten fonksiyonu varsa bu serilere **denk** (equivalent) denir:
$$ G_i / G_{i+1} \cong H_{\sigma(i)} / H_{\sigma(i)+1} \qquad \text{şu değerler için: } i = 0, 1, \dots, n - 1 . $$
:::

::: lean def:jh-equivalent-series
:::

Sözle söylersek, iki serinin çarpanları sıra ve izomorfizma farkıyla, her çarpan kaç kez geçiyorsa o kadar sayılarak aynıysa bu iki seri denktir. Serilerin denkliği bir denklik bağıntısıdır: $\sigma$ için birim dönüşümü, sonra $\sigma^{-1}$'i, sonra iki birebir örten fonksiyonun bileşkesini alın. @fig:jh-z12-paths içindeki $\mathbb{Z}/12$'nin üç bileşim serisi birbirine denktir.

## Teorem

::: theorem thm:jh-jordan-holder (Jordan-Hölder teoremi)
Bir sonlu grubun herhangi iki bileşim serisi denktir.
:::

::: proof
$|G|$ üzerinde tümevarım kullanırız. $|G| = 1$ ise iki serinin uzunluğu da 0'dır. $|G| > 1$ olsun ve
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_m = \{e\}, \qquad G = H_0 \supseteq H_1 \supseteq \dots \supseteq H_n = \{e\} $$
bileşim serileri olsun. O zaman $m, n \geq 1$ olur.

*$G_1 = H_1$ durumu.* $G_1 \supseteq \dots \supseteq G_m$ ve $H_1 \supseteq \dots \supseteq H_n$ kuyrukları $G_1$'in bileşim serileridir ve $|G_1| < |G|$ olur. Tümevarım hipotezine göre bu seriler denktir, dolayısıyla $m = n$ olur. Her ikisine ortak $G/G_1$ çarpanını eklemek, $G$'nin iki serisinin denkliğini verir.

*$G_1 \neq H_1$ durumu.* $G_1$ ve $H_1$ ikisi de $G$'de normaldir, bu yüzden $G_1 H_1$, $G$'nin $G_1$'i içeren bir normal alt grubudur. $G_1 H_1 = G_1$ ise $H_1 \subseteq G_1 \subsetneq G$ olur ve $H_1$'in maksimallığı (@lem:jh-maximal-simple) $H_1 = G_1$ verir, bu yanlıştır. Demek ki $G_1 \subsetneq G_1 H_1$ olur ve $G_1$'in maksimallığı $G_1 H_1 = G$ verir. $G$'nin bir normal alt grubu olan $K = G_1 \cap H_1$'i alalım. İkinci izomorfizma teoremi (@thm:hom-second-isomorphism) şunu verir:
$$ G/G_1 = G_1 H_1 / G_1 \cong H_1 / K, \qquad G/H_1 = H_1 G_1 / H_1 \cong G_1 / K . $$ {#eq:jh-diamond}
Böylece $G_1/K$ ve $H_1/K$ basit gruplardır. @prop:jh-existence gereğince $K$'nin bir $K = K_0 \supseteq \dots \supseteq K_r = \{e\}$ bileşim serisi vardır. O zaman
$$ G_1 \supseteq K_0 \supseteq K_1 \supseteq \dots \supseteq K_r $$
serisi, $G_1$'in $r + 1$ uzunluğunda bir bileşim serisidir. Tümevarım hipotezine göre bu seri $G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$ serisine denktir, dolayısıyla $m - 1 = r + 1$ olur. Aynı şekilde $n - 1 = r + 1$ olur ve $H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$ serisi $H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$ serisine denktir. Böylece $G$'nin şu dört serisi, her biri bir sonrakine denk olacak biçimde, birbirine denktir:

1. $G \supseteq G_1 \supseteq G_2 \supseteq \dots \supseteq G_m$;
2. $G \supseteq G_1 \supseteq K_0 \supseteq \dots \supseteq K_r$, $G_1$ için tümevarım hipoteziyle;
3. $G \supseteq H_1 \supseteq K_0 \supseteq \dots \supseteq K_r$, çünkü @eq:jh-diamond gereğince 2. serinin ilk iki çarpanı $G/G_1$ ve $G_1/K$, 3. serinin ikinci ve birinci çarpanları olan $H_1/K$ ve $G/H_1$ ile izomorftur;
4. $G \supseteq H_1 \supseteq H_2 \supseteq \dots \supseteq H_n$, $H_1$ için tümevarım hipoteziyle.

Böylece birinci seri sonuncuya denktir.
:::

@fig:jh-proof-diamond ispatın adımını gösterir. $G = \mathbb{Z}/6$, $G_1 = \langle 2 \rangle$ ve $H_1 = \langle 3 \rangle$ için eşkenar dörtgende $K = \{0\}$ olur ve çarpanlar $G/G_1 \cong H_1 \cong \mathbb{Z}/2$ ve $G/H_1 \cong G_1 \cong \mathbb{Z}/3$ olur.

::: figure fig:jh-proof-diamond {fig=a3-jh-proof-diamond width=0.6}
İspatın adımı. $G_1$ ve $H_1$ maksimal normal alt grupları $K$'de kesişir. Eşkenar dörtgenin karşılıklı kenarları, aynı renkte, izomorf çarpanlar taşır: $G/G_1 \cong H_1/K$ ve $G/H_1 \cong G_1/K$. Kesikli çizgiler, üç bileşim serisinin $\{e\}$'ye kadar olan geri kalanıdır.
:::

@thm:jh-jordan-holder gereğince bir $G$ sonlu grubunun bir bileşim serisinin uzunluğu ve çarpanlarının listesi, katlılıklarıyla birlikte, yalnızca $G$'ye bağlıdır. Bunlara $G$'nin bileşim uzunluğu ve bileşim çarpanları deriz. @sec:jh-refinement, teoremi bileşim serisi olan her grup için, sonlu olsun olmasın, yeniden ispatlar.

::: example ex:jh-z60 ($\mathbb{Z}/60$'ın bileşim serileri)
$\mathbb{Z}/60$'ın alt grupları, 60'ın her $d$ böleni için bir tane olmak üzere, mertebesi $d$ olan $\langle 60/d \rangle$ grupları ile verilir. Bir bileşim serisi 60 mertebesinde başlar ve 1'e varana kadar her adımda mertebeyi bir asala böler. Yani 2, 2, 3 ve 5'e bir sırayla böler ve her sıra bir seri verir. $2, 2, 3, 5$ listesinin $4!/2! = 12$ sırası vardır, dolayısıyla 12 bileşim serisi vardır ve hepsinin çarpanları $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/5$'tir.
:::

## Tek türlü çarpanlara ayırma yeniden

Tam sayılar teoremin ilk örneğini verir. F1, her $n \geq 2$ tam sayısının asalların bir çarpımı olarak sıra farkıyla tek türlü yazıldığını ispatlar (@thm:fundamental-theorem-arithmetic). Bu teklik @thm:jh-jordan-holder teoreminden de çıkar.

::: corollary cor:jh-fta (Tek türlü çarpanlara ayırma)
$p_i$ ve $q_j$ asal olmak üzere $n = p_1 p_2 \cdots p_k = q_1 q_2 \cdots q_l$ ise $k = l$ olur ve $q_j$ sayıları bir sırayla $p_i$ sayılarıdır.
:::

::: proof
$\mathbb{Z}/n$ içinde, $n$'nin bir $d$ böleni için $\langle d \rangle$ alt grubunun mertebesi $n/d$'dir. Bu yüzden
$$ \mathbb{Z}/n \supseteq \langle p_1 \rangle \supseteq \langle p_1 p_2 \rangle \supseteq \dots \supseteq \langle p_1 \cdots p_k \rangle = \{0\} $$
zincirinde $\langle p_1 \cdots p_{i-1} \rangle / \langle p_1 \cdots p_i \rangle$ çarpanının mertebesi $p_i$'dir. Asal mertebeli bir grup devirli ve basittir, dolayısıyla zincir, çarpanları $\mathbb{Z}/p_1, \dots, \mathbb{Z}/p_k$ olan bir bileşim serisidir. $q_j$ sayıları, çarpanları $\mathbb{Z}/q_1, \dots, \mathbb{Z}/q_l$ olan ikinci bir bileşim serisi verir. @thm:jh-jordan-holder gereğince $k = l$ olur ve iki liste sıra ile izomorfizma farkıyla aynıdır. $\mathbb{Z}/p \cong \mathbb{Z}/q$ olması $p = q$ olmasını gerektirdiğinden, asal listeleri sıra farkıyla aynıdır.
:::

::: lean cor:jh-fta
:::

::: check chk:jh-theorem
1. $\mathbb{Z}/36$'nın bileşim çarpanlarını listeleyin ve bileşim serilerini sayın.
2. Bir sonlu $G$ grubunun çarpanları $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/2$ olan bir bileşim serisi var. $|G|$'yi bulun. $G$'nin uzunluğu 2 olan bir bileşim serisi olabilir mi?
3. Bir sonlu grubun ancak ve ancak bileşim uzunluğu 1 ise basit olduğunu gösterin.
:::

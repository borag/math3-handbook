---
title: "Karakterler"
source: content/N7-functional-analysis/11-banach-algebras/03-gelf-characters.md
source_hash: "6b742842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$'nin bir $s$ noktasındaki $f \mapsto f(s)$ değerlendirmesi, $C(K)$ üzerinde çarpımlara saygı gösteren doğrusal bir dönüşümdür. Gelfand'ın fikri, böyle dönüşümleri her değişmeli Banach cebiri üzerinde bulmak ve onları bir uzayın noktaları gibi ele almaktır. Bu kısımda $A$, birimli değişmeli bir Banach cebiridir.

::: definition def:gelf-character (Karakter)
Bütün $a, b \in A$ için $\varphi(a b) = \varphi(a) \varphi(b)$ olan ve özdeş olarak $0$ olmayan doğrusal bir $\varphi \colon A \to \mathbb{C}$ dönüşümüne $A$'nın bir **karakter**i (character) denir.
:::

::: lean def:gelf-character
:::

$\ell^1(\mathbb{Z})$ üzerinde $\varphi(x) = \sum_n x_n$ dönüşümü bir karakterdir, çünkü @eq:gelf-convolution evrişiminin toplamı, toplamların çarpımıdır. $W$ dilinde bu, $t = 0$'daki değerlendirmedir. Sonraki sonuç, karakterlerin, hiçbir süreklilik varsayımı olmadan, sınırlı olduğunu gösterir.

::: lemma lem:gelf-character-norm (Karakterlerin normu 1'dir)
$\varphi$, $A$'nın bir karakteri olsun. O zaman $\varphi(1) = 1$ olur, her $a \in A$ için $\varphi(a) \in \sigma(a)$ olur ve $\varphi$ sınırlıdır, $\lVert \varphi \rVert = 1$'dir.
:::

::: proof
$\varphi(a) \ne 0$ olan bir $a$ alın. $\varphi(a) = \varphi(a 1) = \varphi(a) \varphi(1)$ eşitliğinden $\varphi(1) = 1$ elde edilir. $b$ tersinir ise $1 = \varphi(b) \varphi(b^{-1})$, dolayısıyla $\varphi(b) \ne 0$ olur. Şimdi $\varphi(\varphi(a) - a) = \varphi(a) - \varphi(a) = 0$'dır, dolayısıyla $\varphi(a) - a$ tersinir değildir ve $\varphi(a) \in \sigma(a)$ olur. @prop:gelf-spectrum gereğince $|\varphi(a)| \le \lVert a \rVert$'dir. Demek ki $\lVert \varphi \rVert \le 1$ olur ve $\varphi(1) = 1 = \lVert 1 \rVert$ eşitliği verir.
:::

::: lean lem:gelf-character-norm
:::

## İdealler

$A$'nın bir ideali, bütün $a \in A$ ve $j \in J$ için $a j \in J$ olan bir $J$ doğrusal alt uzayıdır. $J \ne A$ ise bu bir has idealdir. Maksimal ideal, daha büyük hiçbir has idealin içinde olmayan bir has idealdir. Bir has ideal hiçbir tersinir $u$ elemanı içermez, çünkü içerseydi her $a$ için $a = (a u^{-1}) u \in J$ olurdu. Demek ki, @prop:gelf-units-open önermesinin 1. maddesi gereğince, bir has ideal $1$ merkezli ve $1$ yarıçaplı açık yuvarla kesişmez. Kapanışı yine bir idealdir ve $1$'i içermediğinden has bir idealdir. Demek ki her maksimal ideal kapalıdır.

Bir $\varphi$ karakteri için $\ker \varphi$ çekirdeği bir idealdir. $\varphi(1) = 1$ olduğundan bu bir has idealdir. $C(K)$ ve $s$'deki değerlendirme için çekirdek, $s$'de sıfır olan fonksiyonların idealidir.

::: proposition prop:gelf-maximal (Karakterler ve maksimal idealler)
1. $\varphi \mapsto \ker \varphi$ dönüşümü, $A$'nın karakterlerinden $A$'nın maksimal idealleri üzerine birebir örten bir dönüşümdür.
2. $A$'nın her has ideali bir maksimal idealin içindedir. Demek ki $a \in A$, ancak ve ancak her $\varphi$ karakteri için $\varphi(a) \ne 0$ ise tersinirdir.
:::

::: proof
Madde 1 için $\varphi$ bir karakter olsun. Her $a$, $a - \varphi(a) 1 \in \ker \varphi$ olmak üzere $a = (a - \varphi(a) 1) + \varphi(a) 1$'dir. Demek ki $A = \ker \varphi + \mathbb{C} 1$ olur. $\ker \varphi$'yi ve $\varphi(b) \ne 0$ olan bir $b$ elemanını içeren bir $J$ ideali $1 = (b - (b - \varphi(b) 1)) / \varphi(b)$ elemanını da içerir. Demek ki $J = A$ olur ve $\ker \varphi$ maksimaldir. $\ker \varphi = \ker \psi$ ise $a - \varphi(a) 1 \in \ker \psi$, dolayısıyla $\psi(a) = \varphi(a)$ olur. Dönüşüm birebirdir.

$J$ bir maksimal ideal olsun. $J$ kapalıdır, dolayısıyla $A / J$ bölüm uzayı, @thm:bsp-quotient-banach gereğince, bölüm normuyla bir Banach uzayıdır. $J$ bir ideal olduğundan $(a + J)(b + J) = a b + J$ çarpımı iyi tanımlıdır. $j, k \in J$ için $(a + j)(b + k) \in a b + J$, dolayısıyla $\lVert a b + J \rVert \le \lVert a + j \rVert \lVert b + k \rVert$ olur. $j$ ve $k$ üzerinden infimum alın: bölüm normu @def:gelf-banach-algebra tanımındaki eşitsizliği sağlar. Ayrıca $\lVert 1 + J \rVert \le \lVert 1 \rVert = 1$'dir ve $1 + J \ne 0$ elemanı $\lVert 1 + J \rVert \le \lVert 1 + J \rVert^2$ eşitsizliğini sağlar. Demek ki $\lVert 1 + J \rVert = 1$ olur ve $A / J$, birimli değişmeli bir Banach cebiridir.

$a \notin J$ olsun. $J + a A$ kümesi $J$'den büyük bir idealdir, dolayısıyla $A$'dır ve bazı $j \in J$ ve $b \in A$ için $1 = j + a b$ olur. O zaman $(a + J)(b + J) = 1 + J$'dir. Demek ki $A / J$'nin sıfırdan farklı her elemanı tersinirdir ve @thm:gelf-mazur, $A / J = \{ z (1 + J) \}$ verir. $\varphi(a)$, $a + J = \varphi(a) (1 + J)$ olan sayı olsun. O zaman $\varphi$ doğrusal ve çarpımsaldır, $\varphi(1) = 1$ ve $\ker \varphi = J$ olur.

Madde 2 için $J_0$ bir has ideal olsun. $J_0$'ı içeren has ideallerin kapsama ile sıralanmış kümesinde her zincirin bir üst sınırı, yani birleşimi vardır. Birleşim $1$'i içermediğinden bir has idealdir. Zorn lemması maksimal bir eleman verir; bu bir maksimal idealdir. $a$ tersinir değilse $a A$, $1$'i içermeyen bir idealdir. Bir $\ker \varphi$ maksimal idealinin içindedir, dolayısıyla $\varphi(a) = 0$ olur. Tersine, $a$ tersinir ise @lem:gelf-character-norm lemmasının ispatı gereğince $\varphi(a) \ne 0$ olur.
:::

::: lean prop:gelf-maximal
:::

## Karakter uzayı

::: definition def:gelf-character-space (Karakter uzayı)
$A$'nın karakterlerinin $\Delta(A)$ kümesine, $A^*$'ın zayıf-yıldız topolojisiyle (@def:wtop-weak-star), $A$'nın **karakter uzayı** (character space) denir. @prop:gelf-maximal gereğince bu küme, maksimal ideallerin kümesiyle birebir eşleşir ve ona $A$'nın **maksimal idealler uzayı** (maximal ideal space) da denir.
:::

::: lean def:gelf-character-space
:::

Karakterlerin bir $(\varphi_\alpha)$ ağı $\Delta(A)$ içinde $\varphi$'ye, ancak ve ancak her $a \in A$ için $\varphi_\alpha(a) \to \varphi(a)$ ise yakınsar. Bu, değişmeli bir Banach cebirinin karakterlerinin kümesine zayıf-yıldız topolojisini verir ve Banach-Alaoglu teoremi onu kompakt bir uzay yapar.

::: theorem thm:gelf-compact-space (Karakter uzayı kompakttır)
$\Delta(A)$ karakter uzayı, boş olmayan kompakt bir Hausdorff uzayıdır.
:::

::: proof
@lem:gelf-character-norm gereğince $\Delta(A)$, $A^*$'ın kapalı birim yuvarının içindedir. Bu yuvar @thm:wtop-alaoglu gereğince zayıf-yıldız kompakttır; bu teoremin karmaşık skalerler için ispatı aralıkların yerine diskleri kullanır. $\psi$, $\Delta(A)$'nın zayıf-yıldız kapanışında olsun. Sabit $a, b$ için $\varphi \mapsto \varphi(a b) - \varphi(a) \varphi(b)$ ve $\varphi \mapsto \varphi(1)$ dönüşümleri $A^*$ üzerinde zayıf-yıldız süreklidir. $\Delta(A)$ üzerinde $0$ ve $1$ değerlerini alırlar, dolayısıyla $\psi$'de de aynı değerleri alırlar. Böylece $\psi$ çarpımsaldır ve $\psi(1) = 1$'dir, dolayısıyla $\psi \in \Delta(A)$ olur. Demek ki $\Delta(A)$ kompakt bir uzayın kapalı bir alt kümesidir ve kompakttır. Zayıf-yıldız topolojisi Hausdorff'tur (Kısım 7.4). $\{0\}$ ideali bir has idealdir, dolayısıyla @prop:gelf-maximal gereğince bir maksimal idealin içindedir ve bir karakter vardır.
:::

::: lean thm:gelf-compact-space
:::

## C(K)'nin karakterleri

$s \in K$ için $C(K)$ üzerinde $\delta_s(f) = f(s)$ olsun. Her $\delta_s$ bir karakterdir. Başkası yoktur.

::: proposition prop:gelf-ck-characters ($C(K)$'nin karakterleri)
$K$ kompakt bir Hausdorff uzayı olsun. $C(K)$'nin karakterleri $s \in K$ için $\delta_s$ değerlendirmeleridir ve $s \mapsto \delta_s$, $K$'den $\Delta(C(K))$ üzerine bir homeomorfizmadır.
:::

::: proof
$\varphi$ bir karakter ve $J = \ker \varphi$ olsun. Her $s \in K$ için $f_s(s) \ne 0$ olan bir $f_s \in J$ bulunduğunu varsayalım. $\{ f_s \ne 0 \}$ açık kümeleri $K$'yi örter, dolayısıyla $s_1, \dots, s_m$'ye ait sonlu tanesi onu örter. $g = \sum_i \overline{f_{s_i}} \, f_{s_i} = \sum_i |f_{s_i}|^2$ fonksiyonu $J$'dedir ve $K$ üzerinde pozitiftir. Demek ki $g$, $C(K)$ içinde tersinirdir; bu ise bir has idealde olanaksızdır. Buradan, öyle bir $s$ vardır ki her $f \in J$ için $f(s) = 0$ olur, dolayısıyla $J \subseteq \ker \delta_s$ olur. İki ideal de maksimaldir, dolayısıyla @prop:gelf-maximal gereğince $J = \ker \delta_s$ ve $\varphi = \delta_s$ olur. $s \mapsto \delta_s$ dönüşümü, @prop:wtop-dirac gereğince görüntüsü üzerine bir homeomorfizmadır ve görüntüsü $\Delta(C(K))$'nin tamamıdır.
:::

::: lean prop:gelf-ck-characters
:::

Demek ki $K$ uzayı $C(K)$ cebirinden okunabilir. @fig:gelf-characters içindeki resim, $K = [0, 1]$'in dualin içindeki kopyasını gösteriyor. Her $\varphi$ fonksiyoneli, $u_1(s) = s$ ve $u_2(s) = s^2$ olmak üzere, $(\varphi(u_1), \varphi(u_2))$ noktası olarak çizilmiştir.

::: figure fig:gelf-characters {fig=n7-gelf-characters width=0.95}
Solda: $K = [0, 1]$ üzerinde $u_1(s) = s$ ve $u_2(s) = s^2$ fonksiyonları, bir $s$ noktasıyla. Sağda: $C[0, 1]$ üzerindeki fonksiyoneller, $u_1$ ve $u_2$'deki değerleriyle çizilmiş. $\delta_s$ karakterleri $(s, s^2)$ yayını, yani $K$'nin bir kopyasını verir. $u \mapsto \int_0^1 u \, ds$ fonksiyonelinin normu $1$'dir ve yayın dışındaki $(\frac12, \frac13)$ noktasını verir. Bu bir karakter değildir.
:::

İntegral çarpımsal değildir, çünkü $\int_0^1 s^2 \, ds = \frac13$ ve $\big( \int_0^1 s \, ds \big)^2 = \frac14$'tür. Resimde $\varphi(u_2) = \varphi(u_1)^2$ çarpımsallık koşulu parabolün kendisidir.

::: check chk:gelf-characters
1. @lem:gelf-character-norm lemmasını hiç kullanmadan, bir karakterin çekirdeğinin kapalı olduğunu gösterin.
2. $C[0, 1]$'in $f(s) = s - \frac12$'yi içeren maksimal idealini bulun.
3. $[0, \frac12]$ üzerinde sıfır olan $f \in C[0, 1]$ fonksiyonlarının ideali maksimal midir?
:::

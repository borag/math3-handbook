---
title: Sayılardan noktalara
source: content/G9-differential-topology/09-h-cobordism-theorem/05-hcob-second.md
source_hash: "4e70abc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D_{\lambda+1}$ matrisinin elemanları kesişim sayılarıdır. Böyle bir sayı $\pm 1$ ise Whitney hilesi noktaların sayısını $1$'e eşit yapabilir ve o zaman iki kulp sadeleşir. Bunun için kulplar arasındaki düzey basit bağlantılı olmalıdır. $1$ indeksli kulplar farklı bir yöntem gerektirir, çünkü ilmekler onların içinden geçer.

## Basit bağlantılı düzeyler

::: lemma lem:hcob-levels (Ortadaki kulplar düzeyi basit bağlantılı bırakır) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
$Y$ sınırı kompakt olan bir $n$-manifold olsun ve $Y$'ye, $\partial Y$'nin basit bağlantılı bir $N$ bileşeni boyunca bir $\lambda$-kulp $h$ yapıştıralım. $2 \leq \lambda \leq n - 3$ olsun. $N'$ yeni sınır bileşeni, $B \subset N'$ de kuşak küresi olsun. O zaman $N' \setminus B$ ve $N'$ basit bağlantılıdır.
:::

::: proof
$S = \varphi(S^{\lambda-1} \times 0)$ yapıştırma küresi olsun. @eq:hcob-new-boundary içindeki $c$ gömmesiyle şu dönüşümü alalım:
$$ \varphi(u, \rho w) \mapsto c(\rho u, w) \qquad (0 < \rho < 1 + 2\beta , \ u \in S^{\lambda-1} , \ w \in S^{n-\lambda-1}) $$ {#eq:hcob-complements}
Bu dönüşüm $\rho \geq 1$ için özdeşliktir. Bu yüzden özdeşlikle genişleyerek $N \setminus S$'den $N' \setminus B$'ye bir difeomorfizma olur. $S$ küresinin $N$ içindeki koboyutu $n - \lambda \geq 3$'tür. Bu yüzden @prop:trnv-complement önermesinin 2 numaralı maddesi gereğince $N \setminus S$ basit bağlantılıdır, dolayısıyla $N' \setminus B$ de öyledir. $B$ küresinin $N'$ içindeki koboyutu $\lambda \geq 2$'dir. Bu yüzden $N' \setminus B$, $N'$ içinde yoğundur ve $N'$ de bağlantılıdır. Aynı önermenin 1 numaralı maddesi gereğince $\pi_1(N' \setminus B) \to \pi_1(N')$ örtendir. Bu yüzden $N'$ basit bağlantılıdır.
:::

@eq:hcob-complements eşitliği ikinci bir bakışa değer. Bir cerrahi, iki kürenin dışında hiçbir şeyi değiştirmez.

## İkinci sadeleşme teoremi

::: theorem thm:hcob-second-cancellation (İkinci sadeleşme teoremi) {lean="none: Mathlib has no handle decompositions"}
$W$, boyutu $n \geq 6$ olan ve $\partial W = V \sqcup V'$ koşulunu sağlayan kompakt bir manifold olsun ve $V$ basit bağlantılı olsun. $W$'nin $V$'ye göre, $0$ ve $1$ indeksli kulpu olmayan sıralı bir kulp ayrışımını alalım. $2 \leq \lambda$ ve $\lambda + 1 \leq n - 3$ olsun; $h_\alpha$ ve $h_\beta$ da indeksleri $\lambda$ ve $\lambda + 1$ olan ve şu eşitliği sağlayan kulplar olsun:
$$ S_\beta \cdot B_\alpha = \pm 1 . $$ {#eq:hcob-number-one}
O zaman bu çift sadeleşir: $W$'nin $V$'ye göre, bir $\lambda$-kulpu ve bir $(\lambda+1)$-kulpu eksik olan, diğer her indeksten ise aynı sayıda kulpu olan sıralı bir ayrışımı vardır.
:::

::: proof
İki küre, boyutu $n - 1 \geq 5$ olan $P = N_\lambda$ düzeyinde bulunur. $M = S_\beta$ ve $N = B_\alpha$ koyalım; boyutlar şöyledir:
$$ r = \dim S_\beta = \lambda \geq 2 , \qquad s = \dim B_\alpha = n - \lambda - 1 \geq 3 . $$ {#eq:hcob-second-dimensions}
Bunların transversal olduğunu varsayabiliriz. $0$ ve $1$ indeksli kulp olmadığı için $N_1 \cong V$ olur. $2$ ile $\lambda$ arası indeksli kulpları birbiri ardına, $h_\alpha$'yı da en son yapıştıralım. @lem:hcob-levels gereğince bütün düzeyler basit bağlantılıdır ve $P \setminus B_\alpha$ basit bağlantılıdır. Özel olarak $P$ yönlendirilebilirdir. Bu yüzden @thm:hcob-whitney-trick teoreminin 2 numaralı koşulu sağlanır.

@cor:hcob-whitney-count gereğince çevreleyen uzay $P$'nin bir $\Phi$ izotopisi $S_\beta$'yı, $B_\alpha$ ile tek bir noktada, transversal olarak kesişen bir küreye taşır. Bütün $(\lambda+1)$-kulpların yapıştırma dönüşümlerini $\Phi_1$ ile bileştiririz. Görüntüleri ayrık kalır ve @prop:hndl-isotopy gereğince aynı manifoldu elde ederiz. Şimdi @cor:hcob-remove-pair çifti kaldırır.
:::

$\lambda$ üzerindeki üst sınır kuşak küresinden gelir. $\lambda = n - 3$ için bu küre bir yüzeydir ve yapıştırma küresinin tümleyeninin basit bağlantılı olması gerekirdi. O zaman kobordizme öbür taraftan bakarız.

## 0 ve 1 indeksli kulplar

@prop:hndl-one-zero-handle gereğince $V \neq \emptyset \neq V'$ olan bağlantılı bir $W$, $0$ ve $n$ indeksli kulplara ihtiyaç duymaz. Bir 1-kulp $h$ daha zordur. Onu sadeleştirmek için $h$ üzerinden yalnız bir kez geçen bir 2-kulp gerekir ve belki de böyle bir kulp yoktur. Bu yüzden bir tane getiririz: $2$ ve $3$ indeksli standart bir çiftin hiçbir maliyeti yoktur. Bu çiftin 2-kulpu küçük bir aşikâr çembere asılıdır. Bu çember $h$ üzerinden geçen bir çembere hareket edebilirse 2-kulp $h$'yi sadeleştirir ve @fig:hcob-trade içindeki gibi geriye 3-kulp kalır. $h$ bir 3-kulpla *takas edilir* deriz.

::: figure fig:hcob-trade {fig=g9-hcob-trade width=1.0}
Takas, $3$ boyutlu bir resimde. (a) $V$ üzerinde bir 1-kulp $h$ ve onun üzerinden bir kez geçen bir $C$ çemberi. (b) Yanına standart bir çift gelir: küçük bir $C_0$ çemberi üzerinde bir 2-kulp $k$ ve bir 3-kulp $k'$. (c) $C_0$ çemberi $C$'ye taşınmıştır. Şimdi $h$ ve $k$ sadeleşir ve geriye $k'$ kalır.
:::

Homotop olan iki çemberin izotop da olmasına ihtiyacımız var. $3$ boyutta bu yanlıştır, çünkü düğümler vardır.

::: lemma lem:hcob-circles (Homotop çemberler izotoptur) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$P$, boyutu $m \geq 4$ olan, sınırı olmayan bir manifold, $f_0, f_1 \colon S^1 \to P$ de homotop gömmeler olsun. O zaman bunlar izotoptur.
:::

::: proof
*Plan.* @prop:trnv-discs önermesinin ispatındaki gibi, homotopiyi küçük hareketlerden oluşan bir aileyle iter ve boyutları sayarız. (nokta, nokta, zaman) üçlülerinin boyutu $3$'tür ve bu $m$'den küçüktür.

$P \subseteq \mathbb{R}^K$ olsun ve @lem:trnv-retraction içindeki gibi bir $\rho$ retraksiyonu alalım. @thm:trnv-whitney-approximation gereğince, $t \leq \varepsilon$ için $f_0$'a, $t \geq 1 - \varepsilon$ için $f_1$'e eşit olan pürüzsüz bir $f(z, t)$ homotopisi vardır. $\chi(t)$ pürüzsüz, $(\frac\varepsilon2, 1 - \frac\varepsilon2)$ üzerinde pozitif ve başka yerlerde $0$ olsun. Küçük $\mathbf{a}, \mathbf{b}, \mathbf{c} \in \mathbb{R}^K$ için şunu koyalım:
$$ F(z, t) = \rho\bigl( f(z, t) + \chi(t) A(z) \bigr) , \qquad A(z) = \mathbf{a} + \mathbf{b} \cos z + \mathbf{c} \sin z , $$ {#eq:hcob-circle-family}
burada $z$ bir açıdır. $\chi(t) > 0$ olan zamanları ele alalım. $z \neq z'$ için $A(z)$ ve $A(z')$ vektörleri herhangi iki değeri alabilir. Bu yüzden $(z, z', t, A) \mapsto (F(z, t), F(z', t))$ dönüşümü $z \neq z'$ olan noktalarda bir batırmadır. @prop:pou-parametric gereğince bu dönüşüm, sabit tutulan hemen her $A$ için $P \times P$'nin köşegenine transversaldir. Köşegenin koboyutu $m > 3$'tür, bu yüzden böyle hiçbir ikili için $F(z, t) = F(z', t)$ olmaz. Aynı şekilde $A(z)$ ve $A'(z)$ herhangi iki değeri alabilir. Bu yüzden hemen her $A$ için $TP$'ye giden $(z, t) \mapsto \partial F/\partial z$ dönüşümü, koboyutu $m > 2$ olan sıfır kesitine transversaldir ve hiçbir zaman $0$ olmaz. Her ikisi için de iyi olan bir $A$ seçelim. O zaman $F(\cdot, t)$ her $t$ için çemberin birebir bir daldırmasıdır. $\chi(t) = 0$ olan zamanlarda ise $f_0$ ya da $f_1$'dir. Bu yüzden $F$ bir izotopidir.
:::

::: proposition prop:hcob-index-0-1 (Alçak ve yüksek kulplar) {lean="none: Mathlib has no handle decompositions"}
$W$, boyutu $n \geq 5$ olan ve $\partial W = V \sqcup V'$ koşulunu sağlayan kompakt, basit bağlantılı bir manifold olsun; burada $V$ ve $V'$ bağlantılıdır ve boş değildir. O zaman $W$'nin $V$'ye göre, bütün indeksleri $2$ ile $n - 2$ arasında olan sıralı bir kulp ayrışımı vardır.
:::

::: proof
*Plan.* Önce $0$ ve $n$ indeksli kulpları kaldırırız. Sonra her 1-kulp bir 3-kulpla takas edilir. Baş aşağı çevrilen kobordizm, aynısını $n - 1$ indeksli kulplar için verir.

*Adım 1. Çember.* @prop:hndl-one-zero-handle gereğince 0-kulpu ve $n$-kulpu olmayan sıralı bir ayrışım vardır. $h$, kuşak küresi $N_1$ içinde $B \cong S^{n-2}$ olan bir 1-kulp olsun. $N_1$ içinde, $B$ ile tek bir noktada, transversal olarak kesişen ve 2-kulpların yapıştırma çemberleriyle kesişmeyen gömülü bir $C$ çemberi arıyoruz.

@eq:hcob-new-boundary içindeki $x \mapsto c(x, w)$, $|x| \leq 1 + \beta$, eğrilerini $\lambda = 1$ için alalım. Bunlar $h$'yi boydan boya geçer, $B$ ile bir kez kesişir ve $V$'de biter. 2-kulpların yapıştırma çemberlerinin izdüşümleri $S^{n-2}$ içinde ölçüsü $0$ olan kümelerdir, çünkü $n - 2 \geq 3$ olur (@thm:pou-sard). Bu yüzden $w$'yi, eğri bunlarla kesişmeyecek şekilde seçebiliriz. Sonra eğrinin iki ucunu, $V$ içinde bütün 1-kulpların ayaklarından kaçınan bir yolla birleştirelim. Ayaklar sonlu sayıda ayrık disktir ve $\dim V \geq 2$ olduğu için $V$ onlar olmadan da bağlantılı kalır. Elimizde $h$ üzerinde pürüzsüz bir gömme olan kapalı bir eğri var. @prop:trnv-discs önermesinin ispatından sonraki açıklamanın söylediği gibi, $V$ içindeki yolun küçük bir homotopisi bütün eğriyi, yapıştırma çemberleriyle kesişmeyen gömülü bir $C$ çemberi yapar. Bunun için $n - 1 \geq 3$ olmasını ve bu çemberlerin $n - 2 > 1$ koboyutunu kullanırız. Son olarak 2-kulpların yapıştırma dönüşümlerini, görüntüleri $C$ ile kesişmeyecek kadar ince yaparız. Bu yüzden $C$, $N_2$ içinde de bulunur.

*Adım 2. Çember $N_2$ içinde büzülebilir.* $W_{(2)}$'ye yukarıdan bakalım. $N_2$'ye göre, indeksleri $n - 2$ ve $n - 1$ olan kulplarla bir ayrışımı vardır ve bu indeksler en az $3$'tür (@prop:hndl-dual). @lem:hndl-core gereğince $W_{(2)}$, homotopi farkıyla, boyutu en az $3$ olan hücreler eklenmiş $N_2$'dir. Bu yüzden $N_2$ bağlantılıdır ve @prop:svk-higher-cells gereğince $\pi_1(N_2) \cong \pi_1(W_{(2)})$ olur. $W$ de homotopi farkıyla, boyutu en az $3$ olan hücreler eklenmiş $W_{(2)}$'dir. Bu yüzden $\pi_1(W_{(2)}) \cong \pi_1(W) = 1$ olur. Dolayısıyla $N_2$ basit bağlantılıdır.

*Adım 3. Takas.* @prop:hndl-standard-pair gereğince $W_{(2)}$'ye bir 2-kulp $k$ ve bir 3-kulp $k'$ yapıştırabiliriz ve $W_{(2)}$, $V$ yakınında özdeşlik olan bir difeomorfizma farkıyla değişmez. $k$'nin yapıştırma çemberi $C_0$, $N_2$ içinde $C$'ye homotoptur. @lem:hcob-circles gereğince $C$'ye izotoptur. Bu yüzden bir izotopiden sonra $k$'nin yapıştırma küresi $C$ olur. $k$'nin yapıştırma dönüşümünü ince yapalım. O zaman görüntüsü 2-kulplara değmez ve $k$, eski 2-kulplarla aynı anda $W_{(1)}$'e yapıştırılır.

Önce $k$'yi yapıştıralım. Yapıştırma küresi $C$, $h$'nin kuşak küresiyle bir noktada, transversal olarak kesişir. @thm:hcob-first-cancellation gereğince her iki kulp da yok olur. Diğer kulplar yeni dönüşümlerle yapıştırılır: 2-kulplar, sonra $k'$, sonra indeksi $3$ ve daha büyük olan eski kulplar. @thm:hndl-rearrangement gereğince bunları sıralayabiliriz. Böylece şunu elde ederiz:
$$ c_1 \to c_1 - 1 , \qquad c_2 \to c_2 , \qquad c_3 \to c_3 + 1 . $$ {#eq:hcob-trade-numbers}
$c_1$ takastan sonra hiç 1-kulp kalmaz.

*Adım 4. Yukarıdan.* Ayrışımı baş aşağı çevirelim. $V'$'ye göre $1$ indeksli kulpları, $n - 1$ indeksli eski kulplardır ve $0$ ve $n$ indeksli kulp yoktur. Adım 1-3 bunları, $V'$'ye göre indeksi $3$, yani $V$'ye göre indeksi $n - 3$ olan kulplarla takas eder. $n - 3 \geq 2$ olduğu için $1$ ya da $0$ indeksli yeni bir kulp gelmez.
:::

$\pi_1(W) = 1$ varsayımı yalnızca Adım 2'de kullanılır. $C$'yi büzülebilir yapar ve bu, bir zincir kompleksinin göremediği şeydir.

::: pitfall pit:hcob-framing-of-trade (Kaygılanacak bir çatılama yok)
2-kulp $k$, $C$'ye bir çatılamayla gelir ve bunun hangisi olduğunu bilmeyiz. $4$ boyutta böyle bir çatılama bir tam sayıdır ve manifold üzerinde belirleyicidir. Sadeleşme için bunun önemi yoktur: @thm:hcob-first-cancellation teoreminde çatılama üzerine bir koşul yoktur. Çatılama, $k'$ kulpunun takastan sonra karmaşık görünebilen yapıştırma küresinde ortaya çıkar.
:::

::: check chk:hcob-second
1. $n = 6$ olsun. @thm:hcob-second-cancellation hangi $\lambda$ değerleri için uygulanır?
2. @lem:hcob-levels lemmasının hangi kısmı $\lambda = n - 2$ için geçerli olmaz? $n = 4$ ile bir örnek verin.
3. $n = 4$ boyutunda @prop:hcob-index-0-1 önermesinin ispatının iki adımı geçerli olmaz. Bunlar hangileridir?
4. Bir takasta kulp sayıları nasıl değişir ve $\sum (-1)^\lambda c_\lambda$ toplamına ne olur?
:::

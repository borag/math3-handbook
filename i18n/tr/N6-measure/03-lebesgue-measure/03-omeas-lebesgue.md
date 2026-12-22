---
title: Doğru üzerinde Lebesgue ölçüsü
source: content/N6-measure/03-lebesgue-measure/03-omeas-lebesgue.md
source_hash: "9507a668"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Carathéodory teoremini aralıkların dış ölçüsüne uygularız ve ölçülebilir kümelerin Bölüm 2'deki Borel kümelerini içerdiğini gösteririz.

::: definition def:omeas-lebesgue-measure (Lebesgue ölçüsü)
Lebesgue dış ölçüsü $m^*$ için Carathéodory ölçülebilir olan bir $E \subseteq \mathbb{R}$ kümesine **Lebesgue ölçülebilir** (Lebesgue measurable) denir. Lebesgue ölçülebilir kümelerin ailesini $\mathcal{L}$ ile yazarız. $m^*$'ın $\mathcal{L}$ üzerindeki $m$ kısıtlamasına **Lebesgue ölçüsü** (Lebesgue measure) denir.
:::

@thm:omeas-caratheodory gereğince $\mathcal{L}$ bir $\sigma$-cebirdir ve $m$ bu σ-cebir üzerinde tam bir ölçüdür. @prop:omeas-null-measurable gereğince dış ölçüsü $0$ olan her küme $\mathcal{L}$ içindedir, dolayısıyla @prop:omeas-countable-null gereğince her sayılabilir küme de $\mathcal{L}$ içindedir. Soru, aralıkların $\mathcal{L}$ içinde olup olmadığıdır.

## Yarı doğrular testi geçer

İspat, bir örtünün her aralığını @fig:omeas-split içindeki sağ panelde olduğu gibi keser.

::: lemma lem:omeas-half-line
Her $a \in \mathbb{R}$ için $(a, \infty)$ yarı doğrusu Lebesgue ölçülebilirdir.
:::

::: proof
$A = (a, \infty)$ olsun ve $E$, $m^*(E) < \infty$ olan bir test kümesi olsun. @eq:omeas-caratheodory-half gereğince $m^*(E \cap A) + m^*(E \setminus A) \le m^*(E)$ olduğunu göstermemiz gerekir. $\varepsilon > 0$ seçin ve $E$'yi, $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$ olacak biçimde açık $I_k$ aralıklarıyla örtün.

Her $I_k$'yı $a$ noktasında kesin: $I_k' = I_k \cap (a, \infty)$ ve $I_k'' = I_k \cap (-\infty, a]$. İkisi de aralıktır, boş olabilirler ve $\ell(I_k) = \ell(I_k') + \ell(I_k'')$ olur. $I_k'$ aralıkları $E \cap A$'yı, $I_k''$ aralıkları $E \setminus A$'yı örter. Bunların açık olması gerekmez, ama @thm:omeas-interval gereğince her $I$ aralığı için $m^*(I) = \ell(I)$ olduğundan alt toplamsallık şunu verir:
$$ m^*(E \cap A) + m^*(E \setminus A) \le \sum_k \ell(I_k') + \sum_k \ell(I_k'') = \sum_k \ell(I_k) \le m^*(E) + \varepsilon. $$
$\varepsilon \to 0$ alın.
:::

::: proposition prop:omeas-borel-measurable
$\mathbb{R}$'nin her Borel alt kümesi Lebesgue ölçülebilirdir ve her $I$ aralığı için $m(I) = \ell(I)$ olur.
:::

::: proof
@lem:omeas-half-line gereğince $\mathcal{L}$, her $(a, \infty)$ yarı doğrusunu içeren bir $\sigma$-cebirdir. Dolayısıyla tümleyenleri olan $(-\infty, a]$ yarı doğrularını, $(a, b] = (a, \infty) \cap (-\infty, b]$ aralıklarını ve $(a, b) = \bigcup_{n} (a, b - \frac1n]$ açık aralıklarını içerir. $U \subseteq \mathbb{R}$ olan her açık küme, açık aralıkların sayılabilir bir birleşimidir: her $x \in U$, uçları rasyonel olan ve $U$ içinde kalan bir aralıkta bulunur ve böyle aralıklar yalnızca sayılabilir çoklukta vardır. Demek ki $\mathcal{L}$ her açık kümeyi, dolayısıyla onların ürettiği $\sigma$-cebiri, yani Borel $\sigma$-cebirini içerir. Bir aralığın ölçüsü, @thm:omeas-interval gereğince $m(I) = m^*(I) = \ell(I)$ olur.
:::

Bu, Bölüm 1'deki problemin cevabının yarısıdır: her kümede olmasa da çok sayıda kümede tanımlı bir uzunluk. Bunun böyle tek ölçü olduğu @sec:omeas-extension kısmında gösterilir.

::: example ex:omeas-first-measures
1. $m(\mathbb{Q} \cap [0, 1]) = 0$ olduğundan $[0, 1]$ içindeki irrasyonel sayıların ölçüsü $m([0, 1]) - 0 = 1$ olur.
2. $U \subseteq \mathbb{R}$ açık kümesi, ayrık açık aralıklar olan bağlantılı bileşenlerinin birleşimidir ve bunlar en çok sayılabilir çoklukta vardır. Dolayısıyla $m(U)$, bu aralıkların uzunlukları toplamıdır. Örneğin $m\big(\bigcup_{n \ge 1} (n, n + 2^{-n})\big) = \sum_n 2^{-n} = 1$.
3. $r_1, r_2, \dots$, $[0, 1]$ içindeki rasyonel sayıları @fig:omeas-rationals içindeki gibi sıralasın ve $U$, her $r_n$ çevresindeki $\varepsilon 2^{-n}$ uzunluklu açık aralıkların birleşimi olsun. O zaman $U$, $[0, 1]$ içinde açık ve yoğundur, ama $m(U) \le \varepsilon$ olur. Tümleyeni $[0, 1] \setminus U$ kapalıdır, hiçbir rasyonel sayı içermez, dolayısıyla hiçbir aralık içermez ve ölçüsü en az $1 - \varepsilon$'dir.
:::

Demek ki yoğun bir açık küme küçük olabilir ve içi boş bir küme büyük olabilir.

## Ötelemeler ve genişletmeler

Dış ölçü için @eq:omeas-translate eşitlikleri ölçülebilir kümelere taşınır.

::: proposition prop:omeas-translate-line
$E \in \mathcal{L}$, $x \in \mathbb{R}$ ve $r \ne 0$ ise $E + x$ ve $rE$ kümeleri $\mathcal{L}$ içindedir ve $m(E + x) = m(E)$, $m(rE) = |r| \, m(E)$ olur.
:::

::: proof
$\phi(y) = ry + x$ olsun. Bu, $\mathbb{R}$'nin birebir örten bir dönüşümüdür ve @eq:omeas-translate gereğince her $S$ kümesi için $m^*(\phi(S)) = |r| \, m^*(S)$ olur. $F$ bir test kümesi olsun. O zaman $S = \phi^{-1}(F)$ için $F = \phi(S)$ olur ve $\phi$, $S \cap E$'yi $F \cap \phi(E)$ üzerine, $S \setminus E$'yi $F \setminus \phi(E)$ üzerine götürür. Dolayısıyla şu eşitlik geçerlidir:
$$ m^*(F \cap \phi(E)) + m^*(F \setminus \phi(E)) = |r| \big( m^*(S \cap E) + m^*(S \setminus E) \big) = |r| \, m^*(S) = m^*(F). $$
Demek ki $\phi(E)$ testi geçer.
:::

## Cantor kümesi

N3'teki Cantor kümesi (@def:cpt-cantor-set), @fig:omeas-cantor içindeki $C_n$ kümelerinin kesişimidir. Her $C_n$, uzunluğu $3^{-n}$ olan $2^n$ kapalı aralığın birleşimidir ve $C_{n+1}$, $C_n$'den her aralığın açık orta üçte birinin çıkarılmasıyla elde edilir.

::: figure fig:omeas-cantor {fig=n6-omeas-cantor width=0.9}
Cantor kümesinin $C_0, \dots, C_4$ adımları. $n$. satırdaki kesikli parçalar, $n$. adımda çıkarılan $2^{n-1}$ açık orta üçte birdir ve toplam uzunlukları $2^{n-1}/3^n$'dir. Sağ tarafta bu uzunlukların toplamı $1$ eder.
:::

::: proposition prop:omeas-cantor
$C$ Cantor kümesi, $\mathbb{R}$ kadar noktası olan kompakt bir kümedir ve $m(C) = 0$ olur. $C$'nin her alt kümesi Lebesgue ölçülebilirdir ve ölçüsü $0$'dır.
:::

::: proof
@thm:cpt-cantor-set gereğince $C$ kompakttır ve $\mathbb{R}$ kadar noktası vardır. Kapalı olduğundan Borel kümesidir, dolayısıyla ölçülebilirdir. Her $n$ için $C \subseteq C_n$ ve $m(C_n) = 2^n 3^{-n} = (2/3)^n$ olduğundan her $n$ için $m(C) \le (2/3)^n$ olur ve $m(C) = 0$ çıkar. $C$'nin alt kümelerinin dış ölçüsü $0$'dır, dolayısıyla @prop:omeas-null-measurable gereğince ölçülebilirdirler.
:::

Demek ki ölçüsü $0$ olan bir küme sayılabilir olmak zorunda değildir. $C$'nin bütün alt kümeleri $\mathcal{L}$ içindedir, bu yüzden $\mathcal{L}$'nin eleman sayısı $\mathbb{R}$'nin bütün alt kümelerinin ailesininkiyle aynıdır, oysa Borel kümeleri yalnızca gerçek sayılar kadar çoktur. Yani $C$'nin alt kümelerinin çoğu Borel değildir. @exr:omeas-non-borel bunlardan birini kurar.

N3'teki şişman Cantor kümesi $S$ (@prop:leb-fat-cantor), $k$. adımda $2^{k-1}$ aralığın her birinden yalnızca $4^{-k}$ uzunluklu bir orta aralık çıkarır. Çıkarılan uzunlukların toplamı $\sum_k 2^{k-1} 4^{-k} = \frac12$ eder, dolayısıyla $m(S) = \frac12$ olur. $S$ kümesi kapalıdır ve hiçbir aralık içermez, ama ölçüsü pozitiftir.

::: remark rem:omeas-l-not-all
Her kümenin Lebesgue ölçülebilir olduğu doğru değildir: Vitali kümeleri Lebesgue ölçülebilir değildir (@rem:omeas-vitali-fails). Dolayısıyla şu kesin kapsamalar vardır:
$$ \mathcal{B}(\mathbb{R}) \subsetneq \mathcal{L} \subsetneq \mathcal{P}(\mathbb{R}). $$
Gerçekten de her Lebesgue ölçülebilir küme, bir Borel kümesinden, ölçüsü $0$ olan bir Borel kümesinin bir alt kümesi kadar farklıdır. Yani $\mathcal{L}$, Borel $\sigma$-cebirinin $m$ altındaki tamlamasıdır. Bunu @sec:omeas-regularity içinde ispatlarız.
:::

::: check chk:omeas-lebesgue
1. $m\big(\bigcup_{n \ge 1} [n, n + \frac{1}{n^2}]\big)$ değerini bulun.
2. $[0, 1]$ içinde, yalnızca $0$ ve $9$ basamaklarını kullanan bir ondalık açılımı bulunan sayıların kümesi sayılabilir mi? Ölçüsü nedir?
3. @lem:omeas-half-line ispatında, açık olmayan aralıklar için neden @thm:omeas-interval gerekir?
:::

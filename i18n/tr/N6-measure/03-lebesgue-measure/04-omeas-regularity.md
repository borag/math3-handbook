---
title: Düzenlilik
source: content/N6-measure/03-lebesgue-measure/04-omeas-regularity.md
source_hash: "2549509b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Lebesgue ölçülebilir küme çok karmaşık olabilir, ama küçük bir hata payıyla düzgün bir kümeye benzer. @fig:omeas-regularity içinde $E$ kümesi, bir $K$ kompakt kümesi ile bir $U$ açık kümesi arasında yer alır ve $U \setminus K$ halkasının ölçüsü küçüktür. Bu kısım, her ölçülebilir kümenin böyle sıkıştırılabileceğini ispatlar.

::: figure fig:omeas-regularity {fig=n6-omeas-regularity width=0.5}
Bir $K$ kompakt kümesi (koyu) ile bir $U$ açık kümesi (kesikli kenar) arasındaki $E$ kümesi (açık renk, düz kenar). Burada $E$, $r = 1 + 0.25\cos 3t + 0.1\sin 5t$ eğrisinin içindeki bölgedir; $K$ ve $U$ ise $r - 0.12$ ve $r + 0.12$ eğrilerinin içindeki bölgelerdir. $U \setminus K$ halkasının alanı $0.24 \cdot 2\pi \approx 1.51$'dir ve iki eğriyi $E$'ye yaklaştırmak onu istediğimiz kadar küçültür.
:::

Resim düzlemdedir ve Lebesgue ölçüsünü @sec:omeas-rn tanımlar. Aşağıdaki ispatlar doğru üzerindedir ve aralıkların yerine kutular alınarak $\mathbb{R}^n$ içinde de geçerlidir.

::: definition def:omeas-regular (Düzenli ölçü)
$\mu$, Borel kümelerini içeren ve $\mathbb{R}^n$ alt kümelerinden oluşan bir $\sigma$-cebir üzerinde bir ölçü olsun ve $E$ bu $\sigma$-cebirde bir küme olsun. Şu eşitlik sağlanırsa $\mu$ ölçüsüne $E$ üzerinde **dıştan düzenli** (outer regular) denir:
$$ \mu(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ açık} \}, $$
ve şu eşitlik sağlanırsa $E$ üzerinde **içten düzenli** (inner regular) denir:
$$ \mu(E) = \sup \{ \mu(K) : K \subseteq E, \ K \text{ kompakt} \}. $$
Ölçü, $\sigma$-cebirinin her kümesi üzerinde böyleyse dıştan düzenli ya da içten düzenlidir.
:::

## Dıştan düzenlilik

Dıştan düzenlilik neredeyse $m^*$'ın tanımıdır, çünkü $E$'yi örten açık aralıkların birleşimi, $E$'yi içeren açık bir $U$ kümesidir.

::: example ex:omeas-regular-rationals
$E = \mathbb{Q} \cap [0, 1]$ olsun. @ex:omeas-first-measures içindeki $U \supseteq E$ açık kümesi için $m(U) \le \varepsilon$ olur, bu yüzden $m$, $E$ üzerinde dıştan düzenlidir. $E$'nin içindeki kompakt kümelerin ölçüsü $0$'dır, bu yüzden $m$, $E$ üzerinde içten düzenlidir de.
:::

::: lemma lem:omeas-outer-regular
Ölçülebilir olsun ya da olmasın, her $E \subseteq \mathbb{R}$ kümesi için şu eşitlik geçerlidir:
$$ m^*(E) = \inf \{ m(U) : U \supseteq E, \ U \text{ açık} \}. $$ {#eq:omeas-outer-regular}
:::

::: proof
$U \supseteq E$ açıksa, monotonluk gereğince $m^*(E) \le m(U)$ olur. Öbür eşitsizlik için $m^*(E) < \infty$ alabiliriz. $\varepsilon > 0$ verilsin. $E$'yi, $\sum_k \ell(I_k) \le m^*(E) + \varepsilon$ olacak biçimde $I_k$ açık aralıklarıyla örtelim. O zaman $U = \bigcup_k I_k$ açıktır, $E$'yi içerir ve $m(U) \le \sum_k m(I_k) \le m^*(E) + \varepsilon$ olur.
:::

## Ana teorem

Ölçülebilir kümeler için daha fazlası doğrudur: açık küme, yalnızca büyüklük bakımından değil, ölçü bakımından da $E$'ye yakındır.

::: theorem thm:omeas-regularity (Lebesgue ölçüsünün düzenliliği)
Bir $E \subseteq \mathbb{R}$ kümesi için şu ifadeler denktir.

1. $E$ Lebesgue ölçülebilirdir.
2. Her $\varepsilon > 0$ için $m^*(U \setminus E) < \varepsilon$ olacak biçimde bir $U \supseteq E$ açık kümesi vardır.
3. $m^*(G \setminus E) = 0$ olacak biçimde bir $G_\delta$ kümesi $G \supseteq E$ vardır.
4. Her $\varepsilon > 0$ için $m^*(E \setminus F) < \varepsilon$ olacak biçimde bir $F \subseteq E$ kapalı kümesi vardır.
5. $m^*(E \setminus H) = 0$ olacak biçimde bir $F_\sigma$ kümesi $H \subseteq E$ vardır.

$E$ ölçülebilirse $m(E) = \sup \{ m(K) : K \subseteq E \text{ kompakt} \}$ olur. Yani Lebesgue ölçüsü dıştan düzenli ve içten düzenlidir.
:::

::: proof
*1'den 2 çıkar.* Önce $m(E) < \infty$ olsun. @lem:omeas-outer-regular gereğince $m(U) < m(E) + \varepsilon$ olacak biçimde açık bir $U \supseteq E$ vardır. İki küme de ölçülebilirdir ve $m(E)$ sonludur, bu yüzden $m(U \setminus E) = m(U) - m(E) < \varepsilon$ olur. $m(E) = \infty$ ise $E$'yi $[j, j + 1)$, $j \in \mathbb{Z}$, aralıklarındaki parçalara bölün ve parçaları $k = 1, 2, \dots$ diye numaralandırıp $E_k$ deyin. $m(U_k \setminus E_k) < \varepsilon 2^{-k}$ olacak biçimde açık $U_k \supseteq E_k$ kümelerini seçin. O zaman $U = \bigcup_k U_k$ açıktır ve $m(U \setminus E) < \sum_k \varepsilon 2^{-k} = \varepsilon$ olur.

*2'den 3 çıkar.* $m^*(U_k \setminus E) < \frac1k$ olacak biçimde açık $U_k \supseteq E$ kümelerini seçin ve bir $G_\delta$ kümesi olan $G = \bigcap_k U_k$ alın. Her $k$ için $G \setminus E \subseteq U_k \setminus E$ olduğundan her $k$ için $m^*(G \setminus E) < \frac1k$ olur ve bu değer $0$'dır.

*3'ten 1 çıkar.* $E = G \setminus (G \setminus E)$. $G$ kümesi Borel kümesidir, dolayısıyla ölçülebilirdir. $G \setminus E$ kümesinin dış ölçüsü $0$'dır, bu yüzden @prop:omeas-null-measurable gereğince ölçülebilirdir. Demek ki $E$ ölçülebilirdir.

*1'den 4 ve 5 çıkar.* $E$ ölçülebilirse tümleyeni de ölçülebilirdir. 2. ifadeyi $\mathbb{R} \setminus E$ için uygulayın: $m(U \setminus (\mathbb{R} \setminus E)) < \varepsilon$ olacak biçimde açık bir $U \supseteq \mathbb{R} \setminus E$ vardır. O zaman $F = \mathbb{R} \setminus U$ kapalıdır, $E$'nin içindedir ve $E \setminus F = U \cap E = U \setminus (\mathbb{R} \setminus E)$ olur. Bu, 4. ifadedir. Aynı biçimde tümleyen için 3. ifade 5. ifadeyi verir.

*5'ten 1 çıkar.* $E = H \cup (E \setminus H)$ olur; bu, bir Borel kümesi ile dış ölçüsü $0$ olan bir kümenin birleşimidir. 4'ten 5 de 2'den 3'ün çıktığı gibi çıkar.

*İçten düzenlilik.* $E$ ölçülebilir ve $t < m(E)$ olsun. $E \cap [-n, n]$ kümeleri $E$'ye doğru artar, bu yüzden ölçünün aşağıdan sürekliliği gereğince bir $n$ için $m(E \cap [-n, n]) > t$ olur. $E' = E \cap [-n, n]$ kümesi sonlu ölçülü ve ölçülebilirdir; 4. ifade gereğince $m(E' \setminus F) < m(E') - t$ olacak biçimde kapalı bir $F \subseteq E'$ vardır, dolayısıyla $m(F) > t$ olur. $F$ kümesi kapalı ve sınırlıdır, bu yüzden kompakttır.
:::

Teoremin 3. ve 5. ifadeleri, Lebesgue ölçülebilir bir kümenin bir Borel kümesinden ölçüsü $0$ olan bir kümeyle ayrıldığını söyler. @rem:omeas-l-not-all içindeki söz buydu.

::: corollary cor:omeas-borel-modulo-null
Bir $E \subseteq \mathbb{R}$ kümesi ancak ve ancak $B$ bir Borel kümesi ve $N$ ölçüsü $0$ olan bir Borel kümesinin içinde yer alan bir küme olmak üzere $E = B \cup N$ biçiminde yazılabiliyorsa Lebesgue ölçülebilirdir.
:::

::: proof
$E$ ölçülebilirse 5. ifadedeki $H$'yi $B$ olarak ve $E \setminus H$'yi $N$ olarak alın. Dış ölçüsü $0$ olan $N$ için 3. ifade gereğince $m(G) = 0$ olacak biçimde bir $G_\delta$ kümesi $G \supseteq N$ vardır. Karşıtı, $\mathcal{L}$'nin Borel kümelerini ve sıfır ölçülü kümelerin alt kümelerini içermesinden gelir.
:::

## Neredeyse sonlu bir aralık birleşimi

Sonlu ölçülü bir açık küme, sayılabilir çoklukta ayrık açık aralığın birleşimidir ve bu aralıkların uzunluklar toplamının kuyruğu küçüktür. Böylece sonlu ölçülü bir küme neredeyse sonlu bir aralık birleşimidir. Bu, J. E. Littlewood'un üç ilkesinden ilkidir.

::: example ex:omeas-fat-cantor-intervals
Şişman Cantor kümesi $S$'nin ölçüsü $\frac12$'dir. $S_k$ adımı, toplam uzunluğu $\frac12 + 2^{-k-1}$ olan $2^k$ kapalı aralığın birleşimidir ve $S \subseteq S_k$ olur. Yani $m(S_k \triangle S) = m(S_k \setminus S) = 2^{-k-1}$ olur ve $S$, $2^k$ aralığın bir birleşimine $2^{-k-1}$ kadar yakındır. Hatayı $0.001$'in altına indirmek için $k = 9$ gerekir, yani $512$ aralık.
:::

Genel ifade @exr:omeas-finite-union ile verilir. Bölüm 8'de aynı fikir, basamak fonksiyonlarının integrallenebilir fonksiyonlar arasında yoğun olduğunu gösterir.

İçten düzenlilik için açık kümeler değil, kompakt kümeler gerekir: şişman Cantor kümesi $S$ için $m(S) = \frac12$'dir, ama $S$ hiçbir aralık içermez, bu yüzden onun içindeki tek açık küme boş kümedir.

::: check chk:omeas-regularity
1. $m(U \setminus [0, 1]) < 0.01$ olacak biçimde bir $U \supseteq [0, 1]$ açık kümesi ve $m((0, 1) \setminus K) < 0.01$ olacak biçimde bir $K \subseteq (0, 1)$ kompakt kümesi verin.
2. $E$, $[0, 1]$ içindeki irrasyonel sayıların kümesi olsun. $m(F) > 0.99$ olacak biçimde kapalı bir $F \subseteq E$ bulun.
3. *1'den 2 çıkar* ispatı, $m(E)$'nin sonlu olduğunu nerede kullanır?
:::

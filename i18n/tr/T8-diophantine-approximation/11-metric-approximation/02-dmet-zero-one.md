---
title: Sıfır ya da bir
source: content/T8-diophantine-approximation/11-metric-approximation/02-dmet-zero-one.md
source_hash: "486affee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W(\psi)$'nin tam ölçülü olduğunu göstermek için ölçüsünün pozitif olduğunu göstermek yeter. Bu, Gallagher'ın 1961 tarihli bir teoremidir [@gallagher1961]. Bu teoremin ilk aracı, $\psi$'deki sabit bir çarpanın önemli olmadığını söyler.

::: lemma lem:dmet-cassels (Daha uzun aralıklar) {lean="none: Mathlib has it only inside a more general lemma on blow-ups"}
$I_1, I_2, \dots$ doğru üzerinde, uzunlukları pozitif olan ve $0$'a yakınsayan sınırlı aralıklar olsun. $\delta > 0$ olsun ve $U_k \subseteq I_k$ kümeleri ölçülebilir olup $\operatorname{leb}(U_k) \geq \delta\operatorname{leb}(I_k)$ koşulunu sağlasın. O zaman sonsuz çoklukta $I_k$ içinde bulunan hemen hemen her sayı, sonsuz çoklukta $U_k$ içinde bulunur.
:::

::: proof
$j \geq 1$ için $D_j$, sonsuz çoklukta $I_k$ içinde bulunan, ama $k \geq j$ olan hiçbir $U_k$ içinde bulunmayan $x$'lerin kümesi olsun. Sonsuz çoklukta $I_k$ içinde ve yalnızca sonlu çoklukta $U_k$ içinde bulunan bir sayı, bir $D_j$ içindedir. Bu yüzden $\operatorname{leb}(D_j) = 0$ olduğunu gösteririz. Aksi hâlde $D_j$, $D_j$'nin bir yoğunluk noktası olan bir $x$ içerir (N6, @thm:ldiff-density). $x \in I_k$ olan sonsuz çoklukta $k \geq j$ vardır. $\ell_k = \operatorname{leb}(I_k)$ olsun. O zaman $I_k$, $[x - \ell_k, x + \ell_k]$ aralığının içindedir ve $k$ büyükse bu aralığın $D_j$ dışındaki parçasının ölçüsü en çok $\frac\delta2\ell_k$'dir. Ama $U_k$ bu parçanın içindedir ve ölçüsü en az $\delta\ell_k$'dir. Bu bir çelişkidir.
:::

İkinci araç, $q$ ile aralarında asal olan tam sayıları sayar. Ona bu bölümde iki kez ihtiyacımız var.

::: lemma lem:dmet-count (Bir aralıkta $q$ ile aralarında asal olan tam sayılar) {lean="none: Mathlib has the count only for intervals of length q"}
$q \geq 1$ olsun ve $I$, uzunluğu $L$ olan bir aralık olsun. $I$ içinde $q$ ile aralarında asal olan tam sayıların sayısı ile $L\frac{\varphi(q)}q$ arasındaki fark en çok $5q^{1/4}$'tür. Ayrıca $\varphi(q) \geq \frac15q^{3/4}$ olur.
:::

::: proof
$\omega$, $q$'nun asal bölenlerinin sayısı olsun. $q$'nun her karesiz $d$ böleni için, $d$'nin $I$ içindeki katlarının sayısının $\pm1$ katını alın; $d$'nin asal çarpanlarının sayısı çift ise işaret $+$ olsun. Bunların toplamı, $I$ içinde $q$ ile aralarında asal olan tam sayıların sayısıdır. Katların sayısı ile $\frac Ld$ arasındaki fark en çok $1$'dir. $\pm\frac Ld$ terimlerinin toplamı $L\frac{\varphi(q)}q$'dur (T1, @prop:arf-phi-mobius). Bu yüzden hata en çok $2^\omega$'dır. Son olarak şu elde edilir:
$$ \frac{4^\omega}{\sqrt q} \leq \prod_{p \mid q}\frac4{\sqrt p} \leq \prod_{p \leq 13}\frac4{\sqrt p} = 23.63\ldots < 25 , $$ {#eq:dmet-omega}
çünkü $p > 16$ için çarpan $1$'den küçüktür. Böylece $2^\omega \leq 5q^{1/4}$ olur. Her $p$ asalı için $1 - \frac1p \geq \frac12$ olduğundan $\varphi(q) \geq q2^{-\omega} \geq \frac15q^{3/4}$ de elde edilir.
:::

Bir $b \geq 2$ tam sayısı ve $c \in [0, 1)$ için $T$, çember üzerindeki $x \mapsto bx + c$ dönüşümü olsun. Uzunluğu $b^{-k}$ olan bir aralıkta $T^k$ dönüşümü, uçlar dışında, birebirdir ve çemberi bir kez örter. Her ölçülebilir parçanın ölçüsünü $b^k$ ile çarpar. @fig:dmet-zero-one, bunun böyle bir aralığı neredeyse dolduran bir kümeye ne yaptığını gösterir.

::: lemma lem:dmet-spread (Bir dönüşümün koruduğu küme) {lean="none: Mathlib has the ergodicity of the maps x -> bx + c, which implies this"}
$E$, çemberin $\operatorname{leb}(E) > 0$ ve $T(E) \subseteq E$ koşullarını sağlayan ölçülebilir bir alt kümesi olsun. O zaman $\operatorname{leb}(E) = 1$ olur.
:::

::: proof
$x$, $E$'nin bir yoğunluk noktası olsun ve $\varepsilon > 0$ olsun. $k$ büyükse, merkezi $x$ ve uzunluğu $b^{-k}$ olan $I$ aralığı $\operatorname{leb}(E \cap I) \geq (1 - \varepsilon)b^{-k}$ eşitsizliğini sağlar. O zaman $\operatorname{leb}(E) \geq \operatorname{leb}(T^k(E \cap I)) \geq 1 - \varepsilon$ olur.
:::

::: figure fig:dmet-zero-one {fig=t8-dmet-zero-one width=0.9}
$x \mapsto 3x$ dönüşümü ve uzunluğu $3^{-2}$ olan, bir $E$ kümesinin (koyu) küçük bir boşluk dışında doldurduğu bir aralık. Dönüşümün iki adımı aralığı bütün çemberin üzerine uzatır. Boşluğun payı aynı kalır.
:::

::: theorem thm:dmet-gallagher (Gallagher) {lean="none: Mathlib has it on the circle for radii that tend to 0, as AddCircle.addWellApproximable_ae_empty_or_univ; the tie is not made yet"}
Her $\psi \geq 0$ için $W(\psi)$'nin ölçüsü $0$ ya da $1$'dir.
:::

Bu sonuca **Gallagher'ın sıfır-bir yasası** (Gallagher's zero-one law) denir. Her $p$ asalı için kesirleri, paydadaki $p$ kuvvetine göre üç sınıfa ayırırız. İki sınıf üzerinde $p$ katı uzatan bir dönüşüm, üçüncüsü üzerinde ise $\frac1p$ kadar bir öteleme etki eder.

::: proof
*$\psi(q)/q$ ifadesi $0$'a yakınsamadığında.* O zaman öyle bir $\varepsilon > 0$ vardır ki sonsuz çoklukta $q$ için $\psi(q)/q \geq \varepsilon$ olur. Böyle bir $q$ ve her $\xi$ için, uzunluğu $\varepsilon q$ ve merkezi $q\xi$ olan aralık, $q$ ile aralarında asal olan en az $\varepsilon\varphi(q) - 5q^{1/4}$ tam sayı içerir. @lem:dmet-count gereğince bu sayı $q$ büyükse pozitiftir ve bu türden bir $a$ tam sayısı @eq:dmet-approximable eşitsizliğini verir. Böylece $W(\psi) = [0, 1)$ olur.

*Üç sınıf.* Şimdi $\psi(q)/q \to 0$ olsun ve $p$ bir asal olsun. $W_0(\psi)$, $W_1(\psi)$ ve $W_2(\psi)$, çemberin sonsuz çoklukta $q$ için $A_q$ içinde bulunan $\xi$ noktalarının kümeleri olsun; burada $q$ sırasıyla $p \nmid q$ koşulunu, $p \mid q$ ve $p^2 \nmid q$ koşullarını, $p^2 \mid q$ koşulunu sağlar. Bunların birleşimi $W(\psi)$'dir.

1. $p \nmid q$ olsun. $\frac aq$ sadeleşmiş ise $\frac{pa}q$ da sadeleşmiştir. $\xi$'nin $\frac aq$'ya uzaklığı $\psi(q)/q$'dan küçükse, $p\xi$'nin $\frac{pa}q$'ya uzaklığı $p\psi(q)/q$'dan küçüktür. Bu yüzden $x \mapsto px$, $W_0(\psi)$'yi $W_0(p\psi)$'nin içine gönderir.
2. $p \nmid q'$ olmak üzere $q = pq'$ olsun. $x \mapsto px + \frac1p$ dönüşümü $\frac aq$'yu $\frac{pa + q'}q$'ya götürür. Bu kesir sadeleşmiştir: $p$, $q'$'nü bölmez ve $q'$'nün bir asal böleni $pa$'yı bölmez. Bu yüzden dönüşüm $W_1(\psi)$'yi $W_1(p\psi)$'nin içine götürür.
3. $p^2 \mid q$ olsun. $x \mapsto x + \frac1p$ dönüşümü $\frac aq$'yu $\frac{a + q/p}q$'ya götürür. $q$'nun her asal böleni $\frac qp$'yi böler, bu yüzden bu kesir sadeleşmiştir. Dönüşüm $W_2(\psi)$'yi kendisinin üzerine götürür.

*0 ve 1 sınıfları.* $i = 0, 1$ için $W_i^*$, $k \geq 0$ için $W_i(p^k\psi)$ kümelerinin birleşimi olsun. İlk iki adım gereğince $i$ sınıfının dönüşümü $W_i^*$'ı kendi içine götürür ve @lem:dmet-spread gereğince bu kümenin ölçüsü $0$ ya da $1$'dir. Her $k$ için $p^k\psi$'ye ait aralıkların uzunlukları $0$'a yakınsar; $\psi$'ye ait olanların merkezleri aynıdır ve uzunlukları bunların $p^{-k}$ kadarıdır. Bu yüzden @lem:dmet-cassels gereğince $W_i(p^k\psi)$ ve $W_i(\psi)$ kümeleri arasındaki fark, ölçüsü $0$ olan bir kümedir. Dolayısıyla $\operatorname{leb}(W_i(\psi)) = \operatorname{leb}(W_i^*)$ değeri $0$ ya da $1$'dir.

*Son.* En az bir $p$ asalı için bu iki ölçüden biri $1$ ise $\operatorname{leb}(W(\psi)) = 1$ olur. Aksi hâlde her $p$ asalı için $W(\psi)$ ile $W_2(\psi)$ arasındaki fark, ölçüsü $0$ olan bir kümedir. O zaman $W(\psi)$'nin, uzunluğu $\frac1p$ olan her aralıktaki ölçüsü, bu aralığın $\frac1p$ kadar ötelenmişindeki ölçüsüyle aynıdır. Çember böyle $p$ ötelenmiş aralıktan oluşur, bu yüzden uzunluğu $\frac1p$ olan her aralık tam olarak $\frac1p\operatorname{leb}(W(\psi))$ kadarlık parçayı içerir. $\operatorname{leb}(W(\psi)) > 0$ olduğunu varsayalım ve $\xi$ bir yoğunluk noktası olsun. Uzunluğu $\frac1p$ ve merkezi $\xi$ olan aralıkta $W(\psi)$'nin payı her $p$ için $\operatorname{leb}(W(\psi))$'dir ve bu pay $p \to \infty$ iken $1$'e yakınsar. Böylece $\operatorname{leb}(W(\psi)) = 1$ olur.
:::

Yasa, iki değerden hangisinin ortaya çıktığını söylemez. Kesirlerin sadeleşmiş olması gerekmediğinde de geçerlidir. Cassels bu durumu 1950'de ispatladı [@cassels1950] ve bunun için tek bir $x \mapsto px$ dönüşümü yeter.

::: check chk:dmet-zero-one
1. @lem:dmet-cassels için verilen ispat, uzunlukların $0$'a yakınsadığını nerede kullanır?
2. $p = 2$ ve $\frac aq = \frac56$ alın. Sınıfının dönüşümü onu nereye gönderir?
3. $x \mapsto px$ dönüşümü $p \mid q$ sınıfı için neden işe yaramaz?
:::

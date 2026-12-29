---
title: En iyi olmanın ölçütleri
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/03-chba-alternation.md
source_hash: "777a07aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kolmogorov ölçütü

$p \in V$ ne zaman $f$'ye en iyi yaklaşımdır? Buna yalnızca hatanın ekstrem olduğu noktalar karar verir. Bir $q \in V$ fonksiyonu bu noktaların hepsinde hatayla aynı işaretliyse, küçük $t > 0$ için $p + tq$ daha iyidir. Böyle bir $q$ yoksa $p$ en iyisidir. Bu, Haar koşulu sağlansın ya da sağlanmasın, her doğrusal uzay için doğrudur.

::: theorem thm:chba-kolmogorov (Kolmogorov ölçütü) {lean="none: Mathlib has no criterion for best uniform approximation; the proof comes with the Lean file of the volume"}
$V \subseteq C(K)$ bir doğrusal uzay, $f \in C(K)$ ve $p \in V$ olsun. $E = \{ x \in K : |f(x) - p(x)| = \lVert f - p \rVert \}$ olsun. $p$ ancak ve ancak şu koşul sağlanıyorsa $f$'ye $V$ içinde bir en iyi yaklaşımdır:
$$ \min_{x \in E} \, (f(x) - p(x)) \, q(x) \le 0 \qquad \text{şunların hepsi için: } q \in V . $$ {#eq:chba-kolmogorov}
Buna **Kolmogorov ölçütü** (Kolmogorov criterion) denir.
:::

::: proof
$e = f - p$ ve $d = \lVert e \rVert$ olsun. $E$ kompakttır ve boş değildir, dolayısıyla minimum vardır. $d = 0$ ise $p$ en iyisidir ve her $q$ için minimum 0'dır. $d > 0$ olsun.

@eq:chba-kolmogorov koşulunun sağlandığını varsayalım ve $u \in V$ olsun. $q = u - p$ için $e(x) q(x) \le 0$ olan bir $x \in E$ vardır. Bu noktada
$$ (f(x) - u(x))^2 = (e(x) - q(x))^2 = e(x)^2 - 2 e(x) q(x) + q(x)^2 \ge d^2 . $$
Demek ki $\lVert f - u \rVert \ge d$'dir ve $p$ en iyisidir.

Şimdi @eq:chba-kolmogorov koşulunu sağlamayan bir $q \in V$ bulunduğunu varsayalım. O zaman $E$ üzerinde $e q > 0$'dır ve @lem:chba-descent gereğince küçük $t > 0$ için $\lVert f - (p + tq) \rVert < d$'dir. Demek ki $p$ en iyisi değildir.
:::

@fig:chba-kolmogorov ölçütü doğrular için iş başında gösteriyor.

::: figure fig:chba-kolmogorov {fig=n23-chba-kolmogorov width=1}
$f = e^x$ ve doğrular için Kolmogorov ölçütü. (a) $p(x) = \cosh 1 + x \sinh 1$ kirişinin hatası yalnızca bir noktada, $0.1614$'te ekstremdir ve değeri $-0.5576$'dır. $q = -1$ fonksiyonu orada hatayla aynı işaretlidir, dolayısıyla $p$ en iyisi değildir. (b) En iyi doğrunun hatası üç noktada $+$, $-$, $+$ işaretleriyle ekstremdir. Hiçbir doğru bu üç işareti almaz. Kesikli doğrunun işareti noktaların ikisinde doğru, 1 noktasında yanlıştır.
:::

Ölçüt bütün $q \in V$ hakkındadır. Sonlu boyutlu bir uzay için bunun sonlu bir biçimi vardır. Dışbükey bileşimler, yani $\lambda_i \ge 0$ ve $\sum \lambda_i = 1$ olan $\sum \lambda_i s_i$ toplamları üzerine bir lemmaya ihtiyacımız var.

::: lemma lem:chba-hull (Bir doğrusal form ya da bir bileşim) {lean="none: Mathlib has Carathéodory's theorem as convexHull_eq_union and the separation theorem as geometric_hahn_banach_point_closed; the lemma comes with the Lean file of the volume"}
$S \subset \mathbb{R}^n$ kompakt olsun ve boş olmasın. O zaman aşağıdakilerden tam olarak biri geçerlidir.

1. Her $s \in S$ için $y \cdot s > 0$ olan bir $y \in \mathbb{R}^n$ vardır.
2. $\sum_{i=1}^k \lambda_i = 1$ ve $\sum_{i=1}^k \lambda_i s_i = 0$ olan $k \le n + 1$ tane farklı $s_1, \dots, s_k \in S$ noktası ve $\lambda_i > 0$ sayıları vardır.
:::

::: proof
İkisi birden geçerli olamaz, çünkü o zaman $\sum \lambda_i \, y \cdot s_i$ hem pozitif hem 0 olurdu.

*En çok $n + 1$ nokta.* $z = \sum_{i=1}^k \lambda_i s_i$, $S$'nin noktalarının, $k$'nin olabildiğince küçük olduğu bir dışbükey bileşimi olsun. O zaman bütün $\lambda_i > 0$'dır ve $s_i$'ler farklıdır. $k \ge n + 2$ olduğunu varsayalım. $i < k$ olan $k - 1 > n$ tane $s_i - s_k$ vektörü doğrusal bağımlıdır. Demek ki $\sum \mu_i s_i = 0$ ve $\sum \mu_i = 0$ olan ve hepsi birden 0 olmayan $\mu_1, \dots, \mu_k$ sayıları vardır. En az bir $\mu_i$ pozitiftir. $t$, $\mu_i > 0$ olan $\lambda_i / \mu_i$ oranlarının en küçüğü olsun. O zaman $z = \sum (\lambda_i - t\mu_i) s_i$, en az bir katsayısı 0 olan bir dışbükey bileşimdir. Bu, $k$'nin seçimiyle çelişir. Demek ki $k \le n + 1$'dir.

*Örtü kompakttır.* $H$, $S$'nin noktalarının bütün dışbükey bileşimlerinin kümesi olsun. Birinci adım gereğince $H$, $\lambda_i \ge 0$, $\sum \lambda_i = 1$ ve $s_i \in S$ olan bütün $(\lambda, s_1, \dots, s_{n+1})$'lerin kompakt kümesinin sürekli bir dönüşüm altındaki görüntüsüdür. Demek ki $H$ kompakttır (@thm:mcont-compact-image).

$0 \in H$ ise 2 geçerlidir. $0 \notin H$ ise $y$, $H$'nin normu en küçük olan bir noktası olsun. $s \in S$ ve $0 < t \le 1$ için $y + t(s - y)$ noktası $H$ içindedir, dolayısıyla $|y|^2 \le |y + t(s - y)|^2 = |y|^2 + 2t \, y \cdot (s - y) + t^2 |s - y|^2$'dir. $t$'ye böler ve $t \to 0$ alırız. Bu $y \cdot s \ge |y|^2 > 0$ verir, yani 1 geçerlidir.
:::

::: proposition prop:chba-certificate (Sonlu bir sertifika) {lean="none: Mathlib has no criterion for best uniform approximation; the proof comes with the Lean file of the volume"}
$V \subseteq C(K)$, boyutu $n \ge 1$ olan bir doğrusal uzay, $f \notin V$ olmak üzere $f \in C(K)$ ve $p \in V$ olsun. $e = f - p$ ve $d = \lVert e \rVert$ olsun. $p$ ancak ve ancak şu koşulları sağlayan $k \le n + 1$ tane farklı $x_1, \dots, x_k$ noktası ve $\lambda_i > 0$ sayıları varsa bir en iyi yaklaşımdır: $|e(x_i)| = d$, $\sum_{i=1}^k \lambda_i = 1$ ve
$$ \sum_{i=1}^k \lambda_i \, \operatorname{sgn} e(x_i) \, v(x_i) = 0 \qquad \text{şunların hepsi için: } v \in V . $$ {#eq:chba-certificate}
$V$ bir Haar uzayı ise $k = n + 1$'dir.
:::

::: proof
Böyle noktaların var olduğunu varsayalım. $u \in V$ için @eq:chba-certificate eşitliğini $v = p - u$ için kullanır ve şunu elde ederiz:
$$ d = \sum_{i=1}^k \lambda_i \operatorname{sgn} e(x_i) \, e(x_i) = \sum_{i=1}^k \lambda_i \operatorname{sgn} e(x_i) \, (f - u)(x_i) \le \lVert f - u \rVert . $$
Demek ki $p$ en iyisidir. Karşıtı için $v_1, \dots, v_n$, $V$'nin bir tabanı olsun ve $S$, $E = \{ |e| = d \}$ olmak üzere, $x \in E$ olan $e(x) \, (v_1(x), \dots, v_n(x))$ vektörlerinin kümesi olsun. Kompakt bir kümenin görüntüsü olduğundan $S$ kompakttır. @lem:chba-hull, $S$ üzerinde $y \cdot s > 0$ olan bir $y$ verseydi, $q = \sum_j y_j v_j$ için $E$ üzerinde $eq > 0$ olurdu; bu, @thm:chba-kolmogorov ile çelişir. Demek ki 0, $S$'nin $k \le n + 1$ noktasının $\lambda_i > 0$ olan bir dışbükey bileşimidir. Bu, @eq:chba-certificate eşitliğinin $d > 0$ ile çarpılmış hâlidir.

$V$ bir Haar uzayı olsun ve $k \le n$ olduğunu varsayalım. @lem:chba-interpolation gereğince her $i$ için $v(x_i) = \operatorname{sgn} e(x_i)$ olan bir $v \in V$ vardır. O zaman @eq:chba-certificate içindeki toplam $\sum \lambda_i = 1$'dir; bu bir çelişkidir.
:::

Noktalar ve sayılar bir sertifikadır. Bunlara sahip olan herkes, $p$'nin en iyisi olduğunu sonlu bir hesapla kontrol edebilir.

## İşaretleri dönüşümlü ağırlıklar

Şimdi $K = [a, b]$ olsun ya da $K$ bir çember olsun. Bir çemberi $[0, 2\pi)$ olarak yazar ve $0 \le x_0 < x_1 < \dots < x_n < 2\pi$ noktalarına sıralı deriz. Çemberde $x_n$'den ileri doğru $x_0$'a giden yayın içinde başka hiçbir $x_i$ yoktur.

::: lemma lem:chba-weights (Ağırlıklar) {lean="none: Mathlib has the weights of Lagrange interpolation as Lagrange.nodalWeight for polynomials, but not for Haar spaces"}
$V$, $K$ üzerinde boyutu $n$ olan bir Haar uzayı ve $x_0, \dots, x_n$ farklı noktalar olsun.
$$ \sum_{i=0}^n c_i \, v(x_i) = 0 \qquad \text{şunların hepsi için: } v \in V $$ {#eq:chba-weights}
koşulunu sağlayan $c_0, \dots, c_n$ gerçek sayıları boyutu 1 olan bir uzay oluşturur ve hepsi birden 0 değilse hiçbiri 0 değildir. $K$ bir aralık ya da bir çember ise ve noktalar sıralıysa, $0 \le i < n$ için $c_i c_{i+1} < 0$'dır.
:::

::: proof
Boyutu $n$ olan $V$ uzayı üzerindeki $n + 1$ tane $v \mapsto v(x_i)$ doğrusal dönüşümü doğrusal bağımlıdır, dolayısıyla sıfırdan farklı bir $c$ çözümü vardır. $c_j = 0$ ise, $i \ne j$ olan $n$ indis için $v(x_i) = c_i$ olan bir $v \in V$ alın. O zaman @eq:chba-weights $\sum c_i^2 = 0$ olur, dolayısıyla $c = 0$'dır. $c$ ve $c'$ sıfırdan farklı iki çözüm ise $c_0' c - c_0 c'$, ilk bileşeni 0 olan bir çözümdür. Demek ki 0'dır ve boyut 1'dir.

Şimdi noktalar sıralı ve $0 \le i < n$ olsun. @lem:chba-interpolation gereğince $v(x_i) = 1$ olan ve $i$ ile $i + 1$'den farklı $n - 1$ tane $j$ indisi için $v(x_j) = 0$ olan bir $v \in V$ vardır. Bunlar $v$'nin bütün sıfırlarıdır. Demek ki $v$'nin $x_i$ ile $x_{i+1}$ arasında hiç sıfırı yoktur, $x_{i+1}$'de de yoktur ve ara değer teoremi (@thm:intermediate-value) gereğince $v(x_{i+1}) > 0$'dır. $c_i v(x_i) + c_{i+1} v(x_{i+1}) = 0$'dan $c_i c_{i+1} < 0$ elde ederiz.
:::

Derecesi en çok $n - 1$ olan polinomlar için ağırlıklar $c_i = \prod_{j \ne i} (x_i - x_j)^{-1}$'dir. Gerçekten $\sum c_i v(x_i)$, $v$'nin $n + 1$ noktadaki interpolasyon polinomunda $x^n$'nin katsayısıdır (@prop:dual-lagrange) ve bu polinom $v$'nin kendisidir. İşaretler, lemmanın söylediği gibi dönüşümlüdür.

Bir çember üzerinde lemma, $n \ge 2$ için, $x_n$, $x_0$ çifti için de aynı ispatla geçerlidir. Demek ki işaretler bütün çember boyunca dönüşümlüdür ve noktaların $n + 1$ sayısı çift sayıdır. Bir çember üzerindeki bir Haar uzayının boyutu tek sayıdır.

::: proposition prop:chba-lower-bound (Alt sınır) {lean="none: Mathlib has no lower bound of de la Vallée Poussin; the proof comes with the Lean file of the volume"}
$V$, $[a, b]$ ya da bir çember üzerinde boyutu $n$ olan bir Haar uzayı, $f \in C(K)$ ve $q \in V$ olsun. $f - q$'nun $x_0 < \dots < x_n$ noktalarında 0 olmadığını ve orada işaretlerinin dönüşümlü olduğunu varsayalım. @eq:chba-weights içindeki $c_i$ ağırlıklarıyla
$$ \min_i |f(x_i) - q(x_i)| \le \frac{\sum_i |c_i| \, |f(x_i) - q(x_i)|}{\sum_i |c_i|} = \frac{\big| \sum_i c_i f(x_i) \big|}{\sum_i |c_i|} \le \operatorname{dist}(f, V) . $$ {#eq:chba-lower-bound}
Son eşitsizlik bütün noktalar için, bir $q$ olmadan da geçerlidir.
:::

::: proof
Birinci ifade en çok ikincisi kadardır, çünkü ikincisi bir ortalamadır. @lem:chba-weights gereğince $c_i (f - q)(x_i)$ sayılarının hepsi aynı işaretlidir, dolayısıyla $\sum |c_i| |(f - q)(x_i)| = |\sum c_i (f - q)(x_i)|$'dir ve @eq:chba-weights gereğince bu $|\sum c_i f(x_i)|$'dir. Aynı biçimde her $u \in V$ için
$$ \Big| \sum_i c_i f(x_i) \Big| = \Big| \sum_i c_i (f - u)(x_i) \Big| \le \lVert f - u \rVert \sum_i |c_i| . $$
:::

::: example ex:chba-rounded (Yuvarlanmış bir polinom)
$q(x) = 0.99 + 1.13 x + 0.554 x^2$ olsun. $-1$, $-0.44$, $0.56$, $1$ noktalarında $e^x - q(x)$ hatası $-0.046121$, $0.043982$, $-0.045862$, $0.044282$'dir. İşaretler dönüşümlüdür, dolayısıyla $E_2(e^x) \ge 0.04398$'dir. Toplamlarına bölünmüş $|c_i|$ ağırlıkları $0.141026$, $0.305556$, $0.358974$, $0.194444$'tür ve ortalama $0.0450167$'dir. $q$'nun $[-1, 1]$ üzerindeki en büyük hatası $-1$'dedir ve $0.0461206$'dır. Demek ki üstel fonksiyonun dört değeri şunu gösterir:
$$ 0.0450167 \le E_2(e^x) \le 0.0461206 . $$
Gerçek değer $0.0450174$'tür. Ortalama ona minimumdan çok daha yakındır.
:::

## Alternasyon teoremi

::: theorem thm:chba-alternation (Alternasyon) {lean="none: Mathlib has no alternation theorem; the proof comes with the Lean file of the volume"}
$V$, $K$ üzerinde boyutu $n$ olan bir Haar uzayı olsun; burada $K$, $[a, b]$ ya da bir çemberdir. $f \notin V$ olmak üzere $f \in C(K)$ ve $p \in V$ olsun. $p$ ancak ve ancak şunu sağlayan $x_0 < x_1 < \dots < x_n$ noktaları ($K$ içinde) ve bir $\sigma \in \{1, -1\}$ işareti varsa $f$'ye en iyi yaklaşımdır:
$$ f(x_i) - p(x_i) = \sigma \, (-1)^i \, \lVert f - p \rVert \qquad (0 \le i \le n) . $$ {#eq:chba-alternation}
:::

::: proof
Noktalar varsa, $q = p$ ile @prop:chba-lower-bound $\lVert f - p \rVert \le \operatorname{dist}(f, V)$ verir. Demek ki $p$ en iyisidir. Şimdi $p$ en iyisi olsun. @prop:chba-certificate gereğince, $e = f - p$ için $|e(x_i)| = \lVert e \rVert$ olan $n + 1$ nokta ve $c_i = \lambda_i \operatorname{sgn} e(x_i)$'nin @eq:chba-weights koşulunu sağladığı $\lambda_i > 0$ sayıları vardır. Noktaları sırayla numaralarız. @lem:chba-weights gereğince $c_i$'lerin işaretleri dönüşümlüdür, dolayısıyla $e(x_i)$'lerin işaretleri de öyledir.
:::

Buna **Haar uzayları için alternasyon teoremi** (alternation theorem for Haar spaces) denir. $V = \mathcal{P}_n$ için $n + 2$ nokta içerir ve N3'teki teoremdir. @eq:chba-alternation içindeki gibi noktalara $p$'nin bir *alternasyonu* denir. Derecesi en çok $m$ olan trigonometrik polinomlar için bir alternasyonun $2m + 2$ noktası vardır. @fig:chba-alternation, $V = \mathcal{P}_5$ için bir alternasyon gösteriyor.

::: figure fig:chba-alternation {fig=n23-chba-alternation width=0.9}
$[-1, 1]$ üzerinde $e^x$ için 5. dereceden en iyi polinomun hatası. Yedi noktada dönüşümlü işaretlerle $\pm 4.5206 \cdot 10^{-5}$ değerlerini alır: $-1$, $-0.8602$, $-0.4824$, $0.0237$, $0.5179$, $0.8720$ ve $1$.
:::

Polinomlar için teoremin doğrudan bir resmi vardır. Hatanın ekstrem değerlerinin yalnızca $m \le n$ kez, $z_1 < \dots < z_m$ noktalarında işaret değiştirdiğini varsayalım. O zaman $q(x) = \pm (z_1 - x) \cdots (z_m - x)$, $\mathcal{P}_n$ içindedir ve bütün ekstrem noktalarda hatayla aynı işaretlidir. Demek ki hata henüz en küçük değildir. Ancak $n + 1$ işaret değişimi olduğunda $q$'nun derecesi fazla büyük olur.

::: example ex:chba-exponential-space (Polinom olmayan bir en iyi yaklaşım)
$V$, $[0, 1]$ üzerinde $1$ ile $e^x$'in gerdiği uzay, yani boyutu 2 olan bir Haar uzayı olsun ve $f(x) = x$ olsun. $\beta > 0$ için $g(x) = x - \alpha - \beta e^x$ hatası içbükeydir. İşaretleri $-$, $+$, $-$ olan üç nokta, $0$, $t$, $1$ arıyoruz. $g(0) = g(1)$'den $\beta = \frac{1}{e - 1}$ elde ederiz ve $g'(t) = 0$, $t = \ln(e - 1) = 0.541325$ verir. $g(t) = -g(0)$ koşulu o zaman $\alpha = \frac12 (t - 1 - \beta) = -0.520326$ ve
$$ \operatorname{dist}(x, V) = \tfrac12 \Big( \ln (e - 1) - 1 + \frac{1}{e - 1} \Big) = 0.0616508 . $$
verir. @thm:chba-alternation gereğince bu bir en iyi yaklaşımdır ve @thm:chba-haar gereğince başkası yoktur.
:::

::: check chk:chba-alternation
1. Derecesi 3 olan bir polinomun hatası, en büyük mutlak değeri olan $0.1$'i beş noktada $+$, $-$, $-$, $+$, $-$ işaretleriyle alıyor. Bu polinom 3. dereceden en iyi polinom mudur?
2. Çember üzerinde $f(\theta) = \cos 3\theta$ olsun. Derecesi en çok 2 olan trigonometrik polinomlarla buna en iyi yaklaşım nedir ve alternasyon nedir?
3. $0 < \lambda < 2$ olan $\lambda x$'in $[0, 1]$ üzerinde 1'e bir en iyi yaklaşım olduğunu hangi noktalar ve $\lambda_i$ sayıları gösterir?
:::

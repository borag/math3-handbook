---
title: "Çekirdekler ve zayıf sınır"
source: content/N13-harmonic-analysis/04-singular-integrals/03-hcz-weak.md
source_hash: "d0829fb0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kötü parçaların zarar vermemesi için bir çekirdek neyi sağlamalıdır? $b$, merkezi $z$ olan bir $Q$ küpü üzerinde, $\int b \, dy = 0$ olan bir fonksiyon olsun. $Q$'dan uzakta çekirdekten bir sabit çıkarabiliriz:
$$ \int_Q K(x, y) \, b(y) \, dy = \int_Q \big( K(x, y) - K(x, z) \big) \, b(y) \, dy . $$ {#eq:hcz-subtract}
Demek ki yalnızca $K$'nin küp üzerindeki değişimi hesaba girer. Doğru üzerinde $K(x, y) = \frac{1}{\pi (x - y)}$ için çekirdeğin $0$'dan uzaktaki büyüklüğü $\frac{1}{|x|}$'tir, ama $[-1, 1]$ üzerindeki değişiminin büyüklüğü $\frac{1}{|x|^2}$'dir. İkinci fonksiyon aralıktan uzakta integrallenebilirdir, birincisi değildir. @fig:hcz-cancellation bunu tek bir $b$ için gösteriyor.

::: figure fig:hcz-cancellation {fig=n13-hcz-cancellation width=0.95}
Solda: $[-1, 0)$ üzerinde değeri $1$, $[0, 1)$ üzerinde $-1$ olan $b$ fonksiyonu ve Hilbert dönüşümü. Sağda, logaritmik ölçeklerle: $|Hb(x)|$ ve birbirini götürme olmayan $|b| = 1_{[-1, 1)}$ bloğu için $|H|b|(x)|$. Büyük $x$ için $\frac{1}{\pi x^2}$ ve $\frac{2}{\pi x}$ gibi davranırlar, dolayısıyla eğimler $-2$ ve $-1$'dir.
:::

Bundan sonra bir çekirdek, $\mathbb{R}^n \times \mathbb{R}^n$'deki $x \ne y$ olan $(x, y)$ çiftlerinin kümesi üzerinde, her $d > 0$ için $|x - y| \ge d$ olan küme üzerinde sınırlı olan bir $K$ Borel fonksiyonudur. O zaman $f \in L^1$ kompakt bir $E$ kümesinin dışında $0$ ise ve $x \notin E$ ise $\int |K(x, y) f(y)| \, dy < \infty$'dur.

::: definition def:hcz-hormander (Hörmander koşulu) {lean="none: Mathlib has no conditions on singular kernels"}
Bir $K$ çekirdeği şunu sağlıyorsa $A$ sabitiyle **Hörmander koşulu**nu (Hörmander's condition) sağlar:
$$ \int_{|x - z| > 2|y - z|} |K(x, y) - K(x, z)| \, dx \le A \qquad \text{şunların hepsi için: } y, z \in \mathbb{R}^n . $$ {#eq:hcz-hormander}
:::

$K(x, y) = k(x - y)$ için bir ötelemeyle $z = 0$ yapın. O zaman koşul, bütün $y$ için $\int_{|x| > 2|y|} |k(x - y) - k(x)| \, dx \le A$ olmasıdır. Örneklerin çoğunda, her noktada daha güçlü sınırları kontrol ederiz.

::: definition def:hcz-kernel (Calderón-Zygmund çekirdeği) {lean="none: Mathlib has no singular kernels; the Carleson project defines them"}
Bir $K$ çekirdeği, $0 < \delta \le 1$ olmak üzere şunları sağlıyorsa $A$ ve $\delta$ sabitleriyle bir **Calderón-Zygmund çekirdeği**dir (Calderón-Zygmund kernel):

1. bütün $x \ne y$ için $|K(x, y)| \le A \, |x - y|^{-n}$;
2. $|x - z| > 2 |y - z|$ ise $|K(x, y) - K(x, z)| \le A \, \frac{|y - z|^\delta}{|x - z|^{n + \delta}}$;
3. $|x - y| > 2 |x - w|$ ise $|K(x, y) - K(w, y)| \le A \, \frac{|x - w|^\delta}{|x - y|^{n + \delta}}$.
:::

@prop:cvar-power-integrable gereğince, $r = |y - z|$ ile, 2. koşul şunu verir:
$$ \int_{|x - z| > 2r} |K(x, y) - K(x, z)| \, dx \le A \, r^\delta \, \frac{n \omega_n}{\delta} (2r)^{-\delta} = \frac{n \omega_n}{2^\delta \delta} \, A . $$ {#eq:hcz-kernel-hormander}
Demek ki bir Calderón-Zygmund çekirdeği Hörmander koşulunu sağlar ve 3. koşul gereğince $K(y, x)$ çekirdeği de sağlar. $|k(x)| \le A |x|^{-n}$ ve $|\nabla k(x)| \le A |x|^{-n-1}$ olan bir $k \in C^1(\mathbb{R}^n \setminus \{0\})$ fonksiyonu, @exr:hcz-gradient gereğince, $\delta = 1$ ile bir $k(x - y)$ Calderón-Zygmund çekirdeği verir.

::: definition def:hcz-operator (Köşegenin dışında bir çekirdeği olan operatörler) {lean="none: Mathlib has no singular kernels; the Carleson project has a related definition"}
$T$, $L^2(\mathbb{R}^n)$ üzerinde sınırlı bir doğrusal operatör ve $K$ bir çekirdek olsun. Her kompakt $E$ kümesi ve $E$ dışında $f = 0$ olan her $f \in L^2(\mathbb{R}^n)$ için aşağıdaki geçerliyse $T$'nin köşegenin dışındaki çekirdeği $K$'dir:
$$ Tf(x) = \int K(x, y) f(y) \, dy \qquad \text{şu noktaların hemen hepsi için: } x \notin E . $$ {#eq:hcz-off-diagonal}
$K$, $A$ ve $\delta$ sabitleriyle bir Calderón-Zygmund çekirdeğiyse ve bütün $f$ için $\lVert Tf \rVert_2 \le A \lVert f \rVert_2$ ise $T$, $A$ ve $\delta$ sabitleriyle bir **Calderón-Zygmund operatörü**dür (Calderón-Zygmund operator).
:::

::: pitfall
Çekirdek $T$'yi belirlemez. $I$ birim operatörünün köşegenin dışındaki çekirdeği $K = 0$'dır ve herhangi bir sınırlı fonksiyonla çarpmanınki de öyledir. $L^2$ üzerindeki sınır ayrı bir varsayımdır ve 1-3. koşullardan çıkmaz: @ex:hcz-no-cancellation örneğine bakın.
:::

## $L^2$'den $L^1$'e

Yoğun bir küme üzerindeki bir zayıf sınır, $T$'yi $L^1$'in tümünde tanımlamaya yeter. Zayıf $L^1$ uzayının bir normu yoktur, bu yüzden bunu doğrudan ispatlarız.

::: lemma lem:hcz-extension (Zayıf bir sınırla genişleme) {lean="none: new; Mathlib has no weak Lp spaces"}
$T$, $L^1(\mathbb{R}^n) \cap L^2(\mathbb{R}^n)$'den ölçülebilir fonksiyonlara giden, bütün $f$ ve $\alpha > 0$ için $|\{|Tf| > \alpha\}| \le \frac{M}{\alpha} \lVert f \rVert_1$ olan bir doğrusal dönüşüm olsun. O zaman $T$'nin $L^1(\mathbb{R}^n)$'ye bu sınırı taşıyan tek bir doğrusal genişlemesi vardır. $L^1$'de $f_i \to f$ ise ölçüde $Tf_i \to Tf$'dir.
:::

::: proof
$f \in L^1$ olsun. $\lVert f_i - f \rVert_1 \le 4^{-i}$ olan $f_i \in L^1 \cap L^2$ seçin ve $h_i = f_{i+1} - f_i$ olsun, dolayısıyla $\lVert h_i \rVert_1 \le 2 \cdot 4^{-i}$'dir. $|Th_i| > 2^{-i}$ olan kümenin ölçüsü en çok $2M \cdot 2^{-i}$'dir ve bu sayıların toplamı sonludur. @prop:mct-borel-cantelli gereğince hemen her $x$ bu kümelerin yalnızca sonlu tanesindedir. Demek ki $Tf = Tf_1 + \sum_i Th_i$ hemen her yerde yakınsar. Ölçüsü en çok $4M \cdot 2^{-i}$ olan bir kümenin dışında $|Tf - Tf_i| \le \sum_{j \ge i} 2^{-j} = 2^{1-i}$'dir, dolayısıyla ölçüde $Tf_i \to Tf$'dir.

$f_i'$ böyle başka bir dizi olsun. O zaman $L^1$'de $f_i - f_i' \to 0$'dır, dolayısıyla zayıf sınır gereğince ölçüde $T(f_i - f_i') \to 0$'dır ve iki dizi aynı $Tf$'yi verir. Demek ki $Tf$ iyi tanımlıdır, $f$'ye göre doğrusaldır ve $f \in L^1 \cap L^2$ için eski $Tf$'dir. $0 < s < 1$ için
$$ |\{|Tf| > \alpha\}| \le |\{|Tf_i| > (1 - s) \alpha\}| + |\{|Tf - Tf_i| > s \alpha\}| . $$
Önce $i \to \infty$, sonra $s \to 0$ için bu, sınırı $M$ sabitiyle verir. Son iddia $T(f_i - f)$ için olan sınırdan çıkar ve yalnızca bir genişlemenin bulunduğunu gösterir.
:::

::: theorem thm:hcz-weak ($L^2$ üzerindeki tek bir sınırdan çıkan sınırlar) {lean="none: new; the Carleson project has a weak bound for truncated operators, but Mathlib does not"}
$T$, $L^2(\mathbb{R}^n)$ üzerinde $\lVert Tf \rVert_2 \le A \lVert f \rVert_2$ olan ve köşegenin dışında, aynı $A$ sabitiyle Hörmander koşulunu sağlayan bir $K$ çekirdeği olan bir doğrusal operatör olsun.

1. $f \in L^1 \cap L^2$ ve $\alpha > 0$ için
$$ |\{|Tf| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 , \qquad C_n = 2^{n+2} + (2 \sqrt n)^n + 4 . $$ {#eq:hcz-weak}
Demek ki @lem:hcz-extension gereğince $T$, aynı sınırla, $L^1(\mathbb{R}^n)$ üzerinde tanımlıdır.
2. $1 < p < 2$ için öyle bir $C(n, p)$ sabiti vardır ki $f \in L^p(\mathbb{R}^n)$ için $\lVert Tf \rVert_p \le C(n, p) \, A \, \lVert f \rVert_p$'dir.
3. $K(y, x)$'in de $A$ sabitiyle Hörmander koşulunu sağladığını varsayalım. O zaman $1 < p < \infty$ olan her $p$ için, daha büyük bir $C_n$ sabitiyle,
$$ \lVert Tf \rVert_p \le C_n \, A \max(p, p') \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) , $$ {#eq:hcz-weak-lp}
Demek ki $T$'nin $L^p(\mathbb{R}^n)$'ye tek bir sürekli genişlemesi vardır.
:::

2\. maddede $Tf$ tanımlıdır, çünkü $L^p \subseteq L^1 + L^2$'dir: $L^1$'e genişleme ve $L^2$ üzerindeki operatör $L^1 \cap L^2$ üzerinde çakışır, dolayısıyla $T(f_1 + f_2) = Tf_1 + Tf_2$ parçaların seçimine bağlı değildir. 1-3. maddelerdeki genişlemeler $1 \le p, q < \infty$ için $L^p \cap L^q$ üzerinde çakışır. İki uzayda da olan $f$ için, $|x| \le i$ ve $|f(x)| \le i$ olan yerde $f_i = f$, başka yerlerde $f_i = 0$ olsun. O zaman $f_i \in L^2$'dir ve iki normda da $f_i \to f$'dir. Demek ki $Tf_i$, ölçüde, $Tf$'nin iki değerine de yakınsar. Hepsi için $Tf$ yazarız.

1\. maddede iyi parça $L^2$ üzerindeki sınırla ele alınır. Kötü parça için küplerin çevresindeki, küçük olan bir kümeden vazgeçeriz ve bu kümenin dışında @eq:hcz-subtract eşitliğini kullanırız.

::: proof
$T$'yi ve $K$'yi $A$'ya bölebiliriz. Bu yüzden $A = 1$ olsun.

*Madde 1.* $f = g + b$, @thm:hcz-decomposition teoreminin $\alpha$ yüksekliğindeki ayrışımı olsun. O zaman $Tf = Tg + Tb$'dir ve
$$ |\{|Tf| > \alpha\}| \le |\{|Tg| > \tfrac\alpha2\}| + |\{|Tb| > \tfrac\alpha2\}| . $$
İyi parça için $L^2$ üzerindeki sınır şunu verir:
$$ |\{|Tg| > \tfrac\alpha2\}| \le \frac{4}{\alpha^2} \lVert Tg \rVert_2^2 \le \frac{4}{\alpha^2} \lVert g \rVert_2^2 \le \frac{2^{n+2}}{\alpha} \lVert f \rVert_1 . $$

*Tek bir kötü parça.* $z_k$, $Q_k$'nin merkezi, $\ell_k$ kenarı olsun. $Q_k^*$, merkezi $z_k$ ve kenarı $2 \sqrt n \, \ell_k$ olan kapalı küp olsun. $y \in Q_k$ ve $x \notin Q_k^*$ için $|y - z_k| \le \frac{\sqrt n}{2} \ell_k$ ve $|x - z_k| > \sqrt n \, \ell_k$'dir, dolayısıyla $|x - z_k| > 2 |y - z_k|$'dir. $f \in L^2$ olduğundan @thm:hcz-decomposition teoreminin 4. maddesi $b_k \in L^2$ olduğunu gösterir. Ayrıca $Q_k$'nin kompakt olan ve $Q_k^*$'ın içinde kalan kapanışının dışında $b_k = 0$'dır. Demek ki @eq:hcz-off-diagonal, $b_k$ için hemen her $x \notin Q_k^*$'da geçerlidir. $K(x, z_k) \int b_k \, dy = 0$'ı çıkarır ve Tonelli teoremini kullanırız:
$$ \int_{\mathbb{R}^n \setminus Q_k^*} |Tb_k| \, dx \le \int_{Q_k} |b_k(y)| \int_{|x - z_k| > 2|y - z_k|} |K(x, y) - K(x, z_k)| \, dx \, dy \le \lVert b_k \rVert_1 . $$ {#eq:hcz-bad-part}

*Bütün kötü parçalar.* @thm:hcz-decomposition teoreminin 4. maddesi gereğince $b = \sum_k b_k$ toplamı $L^2$'de yakınsar. Demek ki $L^2$'de $Tb = \sum_k Tb_k$'dir ve kısmi toplamların bir alt dizisi hemen her yerde $Tb$'ye yakınsar (@prop:lsp-riesz-subsequence). Buna göre hemen her yerde $|Tb| \le \sum_k |Tb_k|$'dir. $G = \bigcup_k Q_k^*$ olsun. O zaman
$$ |G| \le (2 \sqrt n)^n \sum_k |Q_k| \le \frac{(2 \sqrt n)^n}{\alpha} \lVert f \rVert_1 , \qquad \int_{\mathbb{R}^n \setminus G} |Tb| \, dx \le \sum_k \lVert b_k \rVert_1 \le 2 \lVert f \rVert_1 . $$
Demek ki $\{|Tb| > \frac\alpha2\}$'nin $G$ dışındaki parçasının ölçüsü en çok $\frac4\alpha \lVert f \rVert_1$'dir. Üç sınırın toplamı 1. maddedir.

*Madde 2.* $T$, $L^1 + L^2$ üzerinde doğrusaldır. $C_n$ sabitiyle zayıf $(1, 1)$ tipli, $1$ sabitiyle $(2, 2)$ tiplidir. Şimdi @thm:hip-marcinkiewicz, $p_0 = q_0 = 1$ ve $p_1 = q_1 = 2$ ile, $\lVert Tf \rVert_p \le C(n, p) \lVert f \rVert_p$ verir, burada
$$ C(n, p) = 2 C_n \Big( \frac{p}{p - 1} + \frac{p}{2 - p} \Big)^{1/p} = 2 C_n \Big( \frac{p}{(p - 1)(2 - p)} \Big)^{1/p} . $$ {#eq:hcz-constant}
$1 < p \le \frac32$ için son parantez en çok $\frac{3}{p - 1}$'dir, dolayısıyla $C(n, p) \le \frac{6 C_n}{p - 1} \le 6 C_n \, p'$'dür.

*Madde 3.* $T$'nin $T'$ devriği, $L^2$ üzerinde şunu sağlayan operatördür:
$$ \int (Tf) \, h \, dx = \int f \, (T'h) \, dx \qquad (f, h \in L^2) . $$ {#eq:hcz-transpose}
$T^{\mathsf a}$ [[hilbert-adjoint|eşlenik operatörüyle]] $T'h = \overline{T^{\mathsf a} \bar h}$'dir, dolayısıyla $L^2$ üzerindeki normu en çok $1$'dir. $h \in L^2$ kompakt bir $E$ kümesinin dışında $0$ olsun ve $F$, $F \cap E = \emptyset$ olan kompakt bir küme olsun. $F$ dışında $0$ olan her $f \in L^2$ için @eq:hcz-transpose eşitliğinin iki tarafı da $\int_F f(y) \int_E K(x, y) h(x) \, dx \, dy$'dir, çünkü $K$, $E \times F$ üzerinde sınırlıdır ve Fubini teoremi uygulanır. Demek ki hemen her $y \in F$ için $T'h(y) = \int K(x, y) h(x) \, dx$'tir. $E$'nin tümleyeni böyle $F$ kümelerinin sayılabilir bir birleşimidir. Buna göre $T'$'nün köşegenin dışındaki çekirdeği $K(y, x)$'tir ve 1. ve 2. maddeler $T'$ için geçerlidir.

$p \ge 3$ olsun, dolayısıyla $p' \le \frac32$'dir. $f \in L^2 \cap L^p$ ve ölçüsü sonlu bir kümenin dışında $0$ olan bir $h$ basit fonksiyonu için
$$ \Big| \int (Tf) \, h \, dx \Big| = \Big| \int f \, (T'h) \, dx \Big| \le \lVert f \rVert_p \lVert T'h \rVert_{p'} \le \frac{6 C_n}{p' - 1} \lVert f \rVert_p \lVert h \rVert_{p'} . $$
@lem:hip-converse gereğince $\lVert Tf \rVert_p \le 6 C_n (p - 1) \lVert f \rVert_p$'dir. $L^2 \cap L^p$, $L^p$'de yoğun olduğundan $L^p$'ye genişleme vardır ve biriciktir (@thm:cmpl-extension).

$\frac32 < p < 3$ için yeniden interpolasyon yaparız. $T$, $L^{4/3} + L^4$ üzerinde doğrusaldır ($f$'yi bir yükseklikte kesin: $f$, $L^2$'deyse iki parça da $L^2$'dedir): $L^2$'nin içinde olan $L^{4/3} \cap L^4$ üzerinde $T$'nin iki tanımı da $L^2$ üzerindeki operatördür. Yukarıdaki durumlar gereğince $T$, $24 C_n$ sabitiyle $(\frac43, \frac43)$ tipli ve $(4, 4)$ tiplidir. Demek ki @thm:hip-marcinkiewicz, $2 \big( \frac{p}{p - 4/3} + \frac{p}{4 - p} \big)^{1/p} \cdot 24 C_n$ sabitini verir. Bu $p$'ler için bu, en çok $2 \cdot 12 \cdot 24 C_n$'dir.
:::

3\. maddedeki sabitin iki uçta da büyüklüğü doğrudur. $H$ için $1_{[0, 1]}$ bloğu, sabitin $p \to 1$ iken en az $\frac{1}{p - 1}$ gibi büyümek zorunda olduğunu gösterir, çünkü $x > 1$ için $|H 1_{[0, 1]}| \ge \frac{1}{\pi x}$ ve $\big( \int_1^\infty x^{-p} dx \big)^{1/p} = (p - 1)^{-1/p}$'dir. Dualite gereğince $p \to \infty$ iken en az $p$ gibi büyür.

Sonraki bölümler, çekirdekli formülü çoğu kez yalnızca $L^p$'de olan ve kompakt desteği olmayan fonksiyonlar için kullanır.

::: proposition prop:hcz-kernel-formula ($L^p$'deki fonksiyonlar için çekirdek) {lean="none: new; Mathlib has no operators with singular kernels"}
$T$, çekirdeği $K$ olan bir Calderón-Zygmund operatörü olsun. $1 \le p < \infty$ olsun ve $f \in L^p(\mathbb{R}^n)$ bir $U$ açık kümesi üzerinde hemen her yerde $0$ olsun. O zaman hemen her $x \in U$ için $\int K(x, y) f(y) \, dy$ integrali mutlak yakınsar ve $Tf(x)$'e eşittir.
:::

::: proof
$|x| \le i$ ve $|f(x)| \le i$ olan yerde $f_i = f$, başka yerlerde $f_i = 0$ olsun. $f_i$ fonksiyonu $L^2$'dedir ve sıfır ölçülü bir küme farkıyla, kompakt $\{|x| \le i\} \setminus U$ kümesinin dışında $0$'dır. @eq:hcz-off-diagonal gereğince hemen her $x \in U$, bütün $i$ için $Tf_i(x) = \int K(x, y) f_i(y) \, dy$'yi sağlar. $x$ böyle bir nokta olsun ve $d > 0$, $B_d(x) \subseteq U$ olsun. $\{|x - y| \ge d\}$ üzerinde $y \mapsto |x - y|^{-n}$ fonksiyonu sınırlıdır ve $L^{p'}$'dedir. Demek ki Hölder eşitsizliği gereğince $\int |K(x, y)| |f(y)| \, dy < \infty$'dur ve baskın yakınsaklık $Tf_i(x) \to \int K(x, y) f(y) \, dy$ verir. Öte yandan $L^p$'de $f_i \to f$'dir. Demek ki $p > 1$ için $L^p$'de, $p = 1$ için ölçüde $Tf_i \to Tf$'dir ve bir alt dizi hemen her yerde yakınsar.
:::

::: check chk:hcz-weak
1. 1\. maddenin ispatı $\int b_k \, dx = 0$'ı bir kez kullanır. Nerede? Onsuz, $k$ üzerinden toplam ne verirdi?
2. $T$, sınırlı bir $a$ fonksiyonuyla çarpma olsun. $K$'yi bulun ve @thm:hcz-weak teoreminin 1. maddesini elle kontrol edin.
3. İspat neden $f \in L^1$ ile değil de $f \in L^1 \cap L^2$ ile başlar?
:::

---
title: Enerji ve Frostman lemması
source: content/N20-geometric-measure-theory/05-densities-marstrand/06-mdns-frostman.md
source_hash: "ee6b3fbd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu$ ölçüsü $A$ üzerinde yaşıyorsa ve küçük yuvarların kütlesi azsa, $A$'nın her örtüsü çok sayıda küme gerektirir. Bu, kütle dağılımı ilkesidir (@thm:haus-mass-distribution). Frostman lemması, kompakt kümeler için bu yöntemin hiçbir zaman başarısız olmadığını söyler.

## Dyadik küpler üzerinde yükler

$\mathbb{R}^n$'nin, kenarı $\ell = 2^{-k}$, $k \in \mathbb{Z}$ olan *dyadik küpleri*, $i \in \mathbb{Z}$ olmak üzere $[i 2^{-k}, (i + 1) 2^{-k})$ aralıklarının çarpımlarıdır. Bunların herhangi ikisi ya ayrıktır ya da biri ötekini içerir. $Q$'nun kenarı için $\ell(Q)$ yazarız. $\ell(Q)^s$ sayısı $Q$'nun *sığasıdır*, yani $Q$'nun taşıyabileceği en büyük yüktür.

::: lemma lem:mdns-greedy (Tam bir yük)
$0 < s \le n$ olsun, $Q_0$ bir dyadik küp olsun ve $I_1, I_2, \dots$, $Q_0$ içinde sonlu ya da sayılabilir çoklukta, en az bir tane, ayrık dyadik küp olsun. O zaman öyle $t_i \ge 0$ sayıları vardır ki $\mu(B) = \sum_i t_i \, |B \cap I_i|$ ölçüsü şunları sağlar:

1. her $Q \subset Q_0$ dyadik küpü için $\mu(Q) \le \ell(Q)^s$;
2. birleşimi bütün $I_i$'leri içeren, sayılabilir çoklukta ve ayrık öyle $Q_j \subset Q_0$ dyadik küpleri vardır ki $\mu(Q_0) = \sum_j \ell(Q_j)^s$ olur.

Dolayısıyla $\mu(Q_0) \ge \dfrac{2^s}{\omega_s n^{s/2}} \, \mathcal{H}^s_\infty \Big( \bigcup_i I_i \Big)$.
:::

::: proof
Sayıları birbiri ardına seçin. $\mu_i(B) = \sum_{j \le i} t_j |B \cap I_j|$ olsun ve $t_i$, şu koşulu sağlayan en büyük $t \ge 0$ sayısı olsun:
$$ \mu_{i-1}(Q) + t \, |I_i| \le \ell(Q)^s \qquad \text{bütün şu dyadik küpler için: } Q \text{, öyle ki } I_i \subset Q \subset Q_0 . $$
Bunlar sonlu sayıda koşuldur ve $t = 0$ bunları sağlar, çünkü önceki yüke izin vardı. Dolayısıyla $t_i$ vardır ve koşulların birinde eşitlik olur. Bu $Q$ küpü *doludur*, yani $\mu_i(Q) = \ell(Q)^s$.

*Madde 1.* $Q \subset Q_0$ bir dyadik küp olsun. $Q$, $I_i$'lerin bazılarını içeriyorsa ya da hepsinden ayrıksa, kuruluş gereği her $i$ için $\mu_i(Q) \le \ell(Q)^s$ olur ve $\mu(Q)$ bunların limitidir. Aksi hâlde $Q$, bir $I_i$'nin öz parçasıdır. O zaman $s \le n$ olduğu için şu sağlanır:
$$ \mu(Q) = \mu(I_i) \, \frac{\ell(Q)^n}{\ell(I_i)^n} \le \ell(I_i)^s \Big( \frac{\ell(Q)}{\ell(I_i)} \Big)^s = \ell(Q)^s . $$

*Madde 2.* Her $I_i$ dolu bir küpün içindedir ve hepsi $Q_0$ içinde olduğundan maksimal bir dolu küpün içindedir. Maksimal dolu $Q_j$ küpleri ayrıktır ve bütün $I_i$'leri içerirler. Buradan $\mu(Q_0) = \sum_j \mu(Q_j) = \sum_j \ell(Q_j)^s$ çıkar. $Q_j$'nin çapı $\sqrt{n} \, \ell(Q_j)$'dir. Dolayısıyla birleşimin içeriği en çok $\frac{\omega_s}{2^s} n^{s/2} \sum_j \ell(Q_j)^s$ olur.
:::

Madde 1 gereğince hiçbir yük bir örtünün maliyetinden büyük olamaz ve burada ikisi eşittir. @fig:mdns-frostman, düzlemde $s = 1$ için bir örnek gösterir. Başka bir sıra bir karenin yükünü değiştirebilir ama toplamı değiştiremez.

::: figure fig:mdns-frostman {fig=n20-mdns-frostman width=0.95}
(a) Kenarı $\frac18$ olan karelerden oluşan bir küme ve $s = 1$ için her birinin $\frac18$ biriminden yükü. Kalın çizgiler en büyük dolu kareleri gösterir. (b) Düzey düzey, her karenin yükü ve sığası. Toplam yük $\frac78$, en büyük dolu karelerin kenarlarının toplamı olan $\frac12 + \frac14 + \frac18$'dir.
:::

## Frostman lemması

::: theorem thm:mdns-frostman (Frostman lemması)
$A \subset \mathbb{R}^n$ kompakt ve $s > 0$ olsun. Aşağıdakiler denktir.

1. $\mathcal{H}^s(A) > 0$.
2. $\mathcal{H}^s_\infty(A) > 0$.
3. $\mathbb{R}^n$ üzerinde öyle bir $\mu$ Radon ölçüsü vardır ki $\mu(\mathbb{R}^n \setminus A) = 0$, $\mu(A) > 0$ ve şu sağlanır:
$$ \mu(\overline{B}(x, r)) \le r^s \qquad \text{bütün şu değerler için: } x \in \mathbb{R}^n \text{ ve } r > 0 . $$ {#eq:mdns-frostman}

Bunlar sağlanıyorsa ölçü, $\mu(A) \ge \dfrac{\mathcal{H}^s_\infty(A)}{2^{n+s} \, n^{s/2} \, \omega_s}$ olacak şekilde seçilebilir.
:::

Madde 2'den madde 3'e geçişe **Frostman lemması** (Frostman's lemma) denir.

::: proof
*1'den 2'ye.* $\mathcal{H}^s_\infty(A) = 0$ olduğunu varsayalım. Her $\varepsilon > 0$ için $A$'nın $\frac{\omega_s}{2^s} \sum_j (\operatorname{diam} U_j)^s < \varepsilon$ olan bir örtüsü vardır. Her çap $2 (\varepsilon/\omega_s)^{1/s}$'den küçüktür. Dolayısıyla her $\delta > 0$ için $\mathcal{H}^s_\delta(A) = 0$ ve $\mathcal{H}^s(A) = 0$ olur.

*3'ten 1'e.* $U$, bir $x$ noktasını içeren kapalı ve sınırlı bir küme olsun ve $d = \operatorname{diam} U$ olsun. $d > 0$ için $\mu(U) \le \mu(\overline{B}(x, d)) \le d^s$ olur. $d = 0$ için @eq:mdns-frostman eşitsizliğinde $r \to 0$ alın; böylece $\mu(U) = 0$ olur. Şimdi @thm:haus-mass-distribution, N20'nin sabitiyle, $\mathcal{H}^s(A) \ge \omega_s 2^{-s} \mu(A) > 0$ verir.

*2'den 3'e.* $s > n$ ise $\mathcal{H}^s(A) = 0$ olur ve ispatlanacak bir şey yoktur. $s \le n$ olsun. Bir ötelemeden sonra, $L$ sayısı $2$'nin bir kuvveti olmak üzere $A \subset Q_0 = [0, L)^n$ olur. $2^{-k} \le L$ olan $k$ için $I_1, I_2, \dots$, kenarı $2^{-k}$ olan ve $A$ ile kesişen dyadik küpler olsun. Bunlar sonlu sayıdadır ve $A$'yı örterler. $\mu_k$, @lem:mdns-greedy ile verilen ölçü olsun. O zaman şu sağlanır:
$$ \frac{2^s}{\omega_s n^{s/2}} \, \mathcal{H}^s_\infty(A) \le \mu_k(\mathbb{R}^n) \le L^s . $$ {#eq:mdns-frostman-mass}

Bir $\overline{B}(x, r)$ yuvarının kütlesini kestirelim. $\ell$, $2$'nin $2r < \ell \le 4r$ olan kuvveti olsun. Her koordinatta yuvarın genişliği $2r < \ell$'dir, bu yüzden yuvar $\ell$ uzunluğundaki aralıkların en çok $2$ tanesiyle kesişir. Dolayısıyla kenarı $\ell$ olan en çok $2^n$ dyadik küple kesişir. $\ell \le L$ ise bunların her birinin kütlesi en çok $\ell^s \le (4r)^s$'dir. $\ell > L$ ise bütün kütle en çok $L^s \le (4r)^s$'dir. Her iki durumda da $\mu_k(\overline{B}(x, r)) \le 2^n (4r)^s$ olur.

@thm:hcov-weak-compactness gereğince bir alt dizi, bir $\mu'$ Radon ölçüsüne zayıf yıldız anlamında yakınsar. Bütün $\mu_k$'ler sınırlı $Q_0$ kümesinde yaşar. Dolayısıyla toplam kütleleri $\mu'$'nün toplam kütlesine yakınsar; bunu $\overline{Q_0}$ üzerinde $1$ olan bir fonksiyonla görürüz. $\mu_k$ ölçüsü, $A$'ya uzaklığı en çok $\sqrt{n} \, 2^{-k}$ olan noktaların kümesinde yaşar. $A$'ya pozitif bir uzaklıkta olan sınırlı bir açık kümenin ölçüsü büyük $k$ için $0$'dır ve @prop:hcov-weak-limits gereğince $\mu'$ için de öyledir. Dolayısıyla $\mu'(\mathbb{R}^n \setminus A) = 0$ olur. Aynı önerme bütün $r'$ için $\mu'(B(x, r')) \le 2^n (4r')^s$ verir ve üstten $r' \to r$ almak kapalı yuvar için sınırı verir.

$\mu = 2^{-n-2s} \mu'$ ölçüsü @eq:mdns-frostman eşitsizliğini sağlar ve @eq:mdns-frostman-mass içindeki alt sınır, $\mu(A)$ için istenen sınıra dönüşür.
:::

## Enerji

::: definition def:mdns-energy (Enerji)
$\mu$, $\mathbb{R}^n$ üzerinde $\mu(\mathbb{R}^n) < \infty$ olan bir Radon ölçüsü olsun ve $s > 0$ olsun. $\mu$'nün $s$-enerjisi, yani $s$ sayısına göre **ölçünün enerjisi** (energy of a measure), şudur:
$$ I_s(\mu) = \int \int \frac{d\mu(x) \, d\mu(y)}{|x - y|^s} \in [0, \infty] , $$ {#eq:mdns-energy}
burada $x = y$ için $|x - y|^{-s} = \infty$ alınır.
:::

$\mu$ için $\mu(\{x\}) > 0$ olan bir $x$ noktası varsa $I_s(\mu) = \infty$ olur.

::: example ex:mdns-segment-energy (Bir doğru parçasının enerjisi)
$\mu$, $[0, 1]$ üzerinde Lebesgue ölçüsü olsun. $0 < s < 1$ için şu sağlanır:
$$ I_s(\mu) = 2 \int_0^1 \int_0^x (x - y)^{-s} \, dy \, dx = 2 \int_0^1 \frac{x^{1-s}}{1 - s} \, dx = \frac{2}{(1 - s)(2 - s)} . $$
$s \ge 1$ için içteki integral her $x > 0$ için $\infty$'dur, bu yüzden $I_s(\mu) = \infty$ olur.
:::

::: lemma lem:mdns-energy (Enerji, yuvarlar ve örtüler)
$\mu$, $\mathbb{R}^n$ üzerinde $0 < M = \mu(\mathbb{R}^n) < \infty$ olan bir Radon ölçüsü olsun ve $s > 0$ olsun.

1. $b$ ve $t > s$ sabitleriyle, bütün $x$ ve $r > 0$ için $\mu(\overline{B}(x, r)) \le b \, r^t$ ise $I_s(\mu) \le M^2 + \frac{b s}{t - s} M$ olur.
2. $I_s(\mu) < \infty$ ise ve bir $A$ Borel kümesi için $\mu(\mathbb{R}^n \setminus A) = 0$ ise şu sağlanır:
$$ \mathcal{H}^s_\infty(A) \ge \frac{\omega_s}{2^s} \cdot \frac{M^2}{4 \, I_s(\mu)} . $$ {#eq:mdns-energy-content}
:::

::: proof
*Madde 1.* $x$'i sabit tutalım. Katmanlı pasta formülü (@prop:fub-layer-cake) şunu verir:
$$ \int \frac{d\mu(y)}{|x - y|^s} = \int_0^\infty \mu \{ y : |x - y|^{-s} > u \} \, du \le M + \int_1^\infty b \, u^{-t/s} \, du = M + \frac{b s}{t - s} , $$
burada $u \le 1$ için toplam kütleyi, $u > 1$ için de yarıçapı $u^{-1/s}$ olan yuvarı kullandık. $x$ üzerinden integral alın.

*Madde 2.* $E = I_s(\mu)$ ve $p(x) = \int |x - y|^{-s} \, d\mu(y)$ olsun. $G = \{ x \in A : p(x) \le 2E/M \}$ kümesinin kütlesi en az $M/2$'dir. Aksi hâlde kütlesi $M/2$'den fazla olan bir küme üzerinde $p > 2E/M$ olurdu ve enerji $E$'den fazla olurdu. $A \subset \bigcup_j U_j$ olsun. $U_j$'leri kapalı alabiliriz, çünkü kapanışın çapı aynıdır. $U_j \cap G \ne \emptyset$ olan her $j$ için bu kümeden bir $x_j$ seçin ve $d_j = \operatorname{diam} U_j$ olsun. $d_j > 0$ ise şu sağlanır:
$$ \frac{\mu(U_j)}{d_j^s} \le \int_{U_j} \frac{d\mu(y)}{|x_j - y|^s} \le \frac{2E}{M} . $$
$d_j = 0$ ise $\mu(U_j) = 0$ olur, çünkü sonlu bir enerji nokta kütlelerini dışlar. Bu sınırları toplarız: $\frac M2 \le \mu(G) \le \frac{2E}{M} \sum_j d_j^s$. Dolayısıyla her örtü için $\sum_j d_j^s \ge \frac{M^2}{4E}$ olur.
:::

::: corollary cor:mdns-energy-dimension (Enerjilerle boyut)
$A \subset \mathbb{R}^n$ kompakt olsun. O zaman $\dim_H A$, $0 < \mu(A) < \infty$, $\mu(\mathbb{R}^n \setminus A) = 0$ ve $I_s(\mu) < \infty$ olan bir $\mu$ Radon ölçüsünün var olduğu $s > 0$ sayılarının supremumudur. Böyle bir $s$ yoksa supremum $0$'dır.
:::

::: proof
Böyle bir ölçü için $I_s(\mu) < \infty$ ise @lem:mdns-energy gereğince $\mathcal{H}^s(A) \ge \mathcal{H}^s_\infty(A) > 0$ olur, dolayısıyla $\dim_H A \ge s$ olur. Tersine, $0 < s < \dim_H A$ olsun ve $s < t < \dim_H A$ olan bir $t$ seçin. O zaman $\mathcal{H}^t(A) > 0$ olur ve @thm:mdns-frostman, $A$ üzerinde $\mu(\overline{B}(x, r)) \le r^t$ olan, sıfırdan farklı bir ölçü verir. @lem:mdns-energy içindeki ilk madde gereğince bu ölçünün $s$-enerjisi sonludur.
:::

$s = \dim_H A$ değerinin kendisi için sonlu bir $s$-enerjisi yalnızca $\mathcal{H}^s(A) = \infty$ ise mümkündür (@exr:mdns-infinite-measure).

::: check chk:mdns-frostman
1. Cantor kümesinin doğal ölçüsü hangi $s$ değerleri için $\nu(\overline{B}(x, r)) \le b \, r^s$ biçiminde bir sınırı sağlar?
2. @thm:mdns-frostman için verilen ispatta $\mu_k$ ölçüleri $A$ üzerinde yaşamaz. Limit neden $A$ üzerinde yaşar?
3. $[0, L]$ üzerindeki Lebesgue ölçüsü için $I_{1/2}$'yi hesaplayın.
:::

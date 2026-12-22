---
title: Düzlem bir metrik uzay olarak
source: content/N5-complex-analysis/01-holomorphic/03-hol-plane-topology.md
source_hash: "f2c2ac63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Modül, $\mathbb{C}$ üzerinde $d(z, w) = |z - w|$ uzaklığını verir. $z = a + bi$ ve $w = c + di$ için bu uzaklık $\sqrt{(a - c)^2 + (b - d)^2}$ olur, yani $\mathbb{R}^2$'nin Öklid uzaklığıdır. Böylece bu uzaklıkla $\mathbb{C}$, N3'teki $\mathbb{R}^2$ [[metric-space|metrik uzayıdır]] ve N3'ün $\mathbb{R}^2$ üzerindeki her sonucu $\mathbb{C}$ için değişmeden geçerlidir. Bu kısım gösterimi belirler ve bu kitabın fonksiyonlarının yaşadığı kümeleri adlandırır.

## Diskler, açık kümeler ve kompakt kümeler

Merkezi $a$ ve yarıçapı $r > 0$ olan açık disk $D(a, r) = \{ z : |z - a| < r \}$ kümesidir. Bu, N3'teki [[metric-open-ball]] kavramıdır (@def:ms-ball). Kapalı disk $\bar D(a, r) = \{ z : |z - a| \le r \}$ kümesidir ve $C(a, r) = \{ z : |z - a| = r \}$ çemberi onun sınırıdır. Birim disk için $\mathbb{D} = D(0, 1)$ yazarız. Bir $U \subseteq \mathbb{C}$ kümesinin her noktası, $U$ içinde kalan bir diskin merkeziyse $U$ açıktır (@def:mtop-open-set). $\mathbb{C}$ uzayı tamdır (@prop:cmpl-rm-complete) ve kompakt kümeleri, Heine-Borel teoremine göre kapalı ve sınırlı kümeleridir (@thm:cpt-heine-borel).

Karmaşık dizilere ve serilere yeni bir teori gerekmez. $z_n = a_n + i b_n$ dizisi, ancak ve ancak $a_n \to a$ ve $b_n \to b$ ise $z = a + ib$ sayısına yakınsar, çünkü
$$ \max(|a_n - a|, |b_n - b|) \le |z_n - z| \le |a_n - a| + |b_n - b| . $$
Bir $\sum z_n$ serisi, kısmi toplamları yakınsadığında yakınsar. $\mathbb{C}$ tam olduğu için [[absolute-convergence]] yakınsaklığı gerektirir. N1'in ispatları kelimesi kelimesine geçer: mutlak yakınsak seriler yeniden düzenlenebilir ve Cauchy çarpımı olarak çarpılabilir (@thm:cauchy-product). $\sum_{n \ge 0} z^n$ geometrik serisi, N1'in ispatına göre $|z| < 1$ için $1/(1 - z)$ değerine mutlak yakınsar.

## Bölgeler

Karmaşık analizin fonksiyonları açık kümeler üzerinde yaşar ve teoremlerin çoğu tek parça açık kümeler ister.

::: definition def:hol-region (Bölge)
Boş olmayan, açık ve [[connected-set|bağlantılı]] bir $U \subseteq \mathbb{C}$ kümesine **bölge** (region) denir.
:::

::: lean def:hol-region
:::

Düzlem, $\mathbb{D}$ diski, $\operatorname{Re} z > 0$ yarı düzlemi, $1 < |z| < 2$ dairesel halkası ve $\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemi birer bölgedir. $\{ z : |z| \neq 1 \}$ kümesi açıktır ama bölge değildir: $\mathbb{D}$ ve $\{|z| > 1\}$ açık kümeleri onu ayırır. Birçok kitap bölgeye “domain” der. Bir bölgede herhangi bir noktadan başka herhangi bir noktaya doğru parçaları boyunca yürüyebiliriz.

::: proposition prop:hol-region-polygonal (Bölgeler çokgensel yollarla bağlanır)
Bir $U$ bölgesinin herhangi iki noktası, $U$ içinde çokgensel bir yolla birleştirilir. Yolun doğru parçaları eksenlere paralel alınabilir.
:::

::: proof
İlk ifade, $\mathbb{R}^2$ için @thm:mcon-open-path-connected teoremidir. İspatı, sabit bir $p \in U$ noktasına $U$ içinde çokgensel bir yolla bağlanan noktaların $W$ kümesinin $U$ içinde hem açık hem kapalı olduğunu gösterir. Bunun nedeni, $D(q, r) \subseteq U$ olan her diskin, noktalarından biri $W$ içinde olur olmaz tamamen $W$ içinde olmasıdır. Aynı ispat, doğru parçaları eksenlere paralel olan yollarla da işler. Bir diskin $z, z'$ noktaları, disk içinde $z$'den $\operatorname{Re} z' + i \operatorname{Im} z$ noktasına giden doğru parçası ve oradan $z'$ noktasına giden doğru parçası ile birleştirilir.
:::

::: lean prop:hol-region-polygonal
:::

::: example ex:hol-not-region (Bölge olmayan açık kümeler)
$U = \{ z : \operatorname{Re} z \neq 0 \}$ kümesi açıktır. Sağ yarı düzlemde $f = 1$, sol yarı düzlemde $f = -1$ olan fonksiyonun türevi her anlamda $0$'dır, ama fonksiyon sabit değildir. Bu yüzden @sec:hol-holomorphic içindeki sabit fonksiyonlarla ilgili önermeler bir bölge ister.
:::

::: check chk:hol-plane-topology
1. Şu kümelerden hangileri bölgedir: $\{ z : 0 < |z| < 1 \}$, $\{ z : |\operatorname{Re} z| < 1 \}$, $\{ z : \operatorname{Re} z \cdot \operatorname{Im} z > 0 \}$, $\mathbb{C} \setminus \mathbb{Z}$?
2. $\sum_{n \ge 1} i^n / n$ serisi yakınsar mı? Mutlak yakınsar mı?
3. $z_n \to z$ olduğunda $|z_n| \to |z|$ ve $\bar z_n \to \bar z$ olduğunu gösterin.
:::

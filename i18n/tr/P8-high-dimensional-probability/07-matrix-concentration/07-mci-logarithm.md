---
title: Boyutun logaritması
source: content/P8-high-dimensional-probability/07-matrix-concentration/07-mci-logarithm.md
source_hash: "5b639fe2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:mci-khinchin gereğince $S = \sum_i \varepsilon_i A_i$ toplamının normunun beklenen değeri en çok $\sigma \sqrt{2 \log(2n)}$ olur. Bu beklenen değer aynı zamanda en az $\sigma/\sqrt3$ olur (@exr:mci-lower). Demek ki yalnızca logaritma açık kalır ve bu, $A_i$ matrislerine bağlıdır.

::: example ex:mci-gaussian-diagonal (Bir köşegen matris)
$g_i$'ler bağımsız $N(0, 1)$ değişkenleri olmak üzere $D = \sum_{i \le n} g_i e_i e_i^{\mathsf T}$ olsun. O zaman $\sigma = 1$ ve $\lVert D \rVert = \max_i \lvert g_i \rvert$ olur. @prop:sgv-gaussian-maximum gereğince $\mathbb{E} \lVert D \rVert$ değerinin $\sqrt{2 \log n}$ ile bölümünün alt limiti en az $1$'dir ve @thm:mci-khinchin gereğince limit $1$'dir. Burada logaritma, $\sqrt2$ sabitiyle birlikte gereklidir.
:::

::: example ex:mci-gaussian-full (Bir dolu matris)
$G$, köşegenin üzerindeki ve yukarısındaki elemanları bağımsız $N(0, 1)$ değişkenleri olan simetrik bir $n \times n$ matris olsun. O zaman $G = \sum_{i \le j} g_{ij} A_{ij}$ olur; burada $A_{ij}$ matrisinin $(i, j)$ ve $(j, i)$ yerlerindeki elemanı $1$'dir. $A_{ij}^2$ karesi $i \ne j$ için $e_i e_i^{\mathsf T} + e_j e_j^{\mathsf T}$ olur, bu yüzden $\sum A_{ij}^2 = nI$ ve $\sigma = \sqrt n$ olur. Sınır $\sqrt{2n \log(2n)}$ olur. Ama $G$'nin köşegenin üzerindeki ve yukarısındaki parçası ile köşegenin altındaki parçası, elemanları bağımsız ve beklenen değeri $0$ olan matrislerdir; bu elemanların bazıları $0$'dır. Bu yüzden @thm:rmn-upper, @exr:rmn-mean-norm ile birlikte $\mathbb{E} \lVert G \rVert \le C \sqrt n = C \sigma$ verir ve burada logaritma yoktur.
:::

@fig:mci-diagonal her iki matrisi gösteriyor. Köşegen ailede her özdeğer, büyük bir değer için bağımsız bir şanstır. Dolu ailede $A_{ij}$ matrislerinin özvektörlerden oluşan ortak bir tabanı yoktur ve bunlardan biri için iyi olan bir yön, diğerlerinin çoğunun işine yaramaz.

::: figure fig:mci-diagonal {fig=p8-mci-diagonal width=0.85}
Logaritmik bir eksende $n$'ye karşı $\lVert S \rVert / \sigma$ oranının ortalaması; her nokta için $200$ çekiliş yapılmıştır. Yuvarlak noktalar: köşegen matris $D$. Kareler: dolu matris $G$. Kesikli çizgi $\sqrt{2 \log(2n)}$ sınırıdır.
:::

2023 tarihli bir teorem bu etkiyi ölçer. $g_i$'ler bağımsız $N(0, 1)$ değişkenleri olmak üzere $S = \sum_i g_i A_i$ olsun ve $v^2$, $\lVert R \rVert_F = 1$ olan $R$ matrisleri üzerinde $\sum_i (\operatorname{tr} A_i R)^2$ toplamının en büyük değeri olsun. Bandeira, Boedihardjo ve van Handel şunu ispatladı:
$$ \mathbb{E} \lVert S \rVert \le 2\sigma + C v^{1/2} \sigma^{1/2} (\log n)^{3/4} $$ {#eq:mci-free}
[@bandeira2023]. $D$ için $v = \sigma = 1$ olur ve ikinci terim büyüktür. $G$ için $v = \sqrt2$ ve $\sigma = \sqrt n$ olur ve ikinci terim $2 \sqrt n$'den daha küçük mertebedendir. İspat, $S$'yi sonsuz boyutlu bir uzay üzerindeki bir operatörle karşılaştırır ve onu burada vermiyoruz.

Varyans az sayıda yönde toplandığında da boyut yanlış sayıdır. Pozitif yarı tanımlı bir $V \ne 0$ için
$$ r(V) = \frac{\operatorname{tr} V}{\lVert V \rVert} $$ {#eq:mci-effective-rank}
sayısına $V$'nin **etkin rank**ı (effective rank) denir. Bu sayı $1$ ile $V$'nin rankı arasındadır. $1, \frac14, \frac19, \ldots, \frac1{n^2}$ özdeğerleri için her $n$'de $\pi^2/6 < 1.65$ değerinin altındadır.

::: theorem thm:mci-intrinsic (Etkin rank ile Bernstein) {lean="none: rests on Lieb's concavity theorem"}
$X_1, \ldots, X_N$ ve $S$, @thm:mci-bernstein içindeki gibi olsun; burada $\sum_i \mathbb{E} X_i^2 = 0$ olmasına da izin verilir. $V \ne 0$, $\sum_i \mathbb{E} X_i^2 \preceq V$ koşulunu sağlayan bir matris olsun ve şimdi $\sigma^2 = \lVert V \rVert$ alalım. O zaman her $t \ge \sigma + \frac M3$ için şu geçerlidir:
$$ \mathbb{P}\big( \lVert S \rVert \ge t \big) \le 8 \, r(V) \exp\Big( - \frac{t^2}{2(\sigma^2 + Mt/3)} \Big) . $$ {#eq:mci-intrinsic}
:::

$n$ çarpanı $e^{gV}$ matrisinin izinden gelmişti; orada $V$'nin her küçük özdeğeri yaklaşık $1$ ekler. İspat, Markov eşitsizliğini uygulamadan önce bu birleri çıkarır.

::: proof
$M = 0$ ise $S = 0$ olur ve ispatlanacak bir şey yoktur. @eq:mci-bernstein-moment eşitsizliğinin ispatı, @prop:mci-trace-monotone gereğince bu $V$ için de geçerlidir. $\lambda = t/(\sigma^2 + Mt/3)$ olsun ve $g$, @thm:mci-bernstein ispatındaki gibi olsun; böylece $g \sigma^2 = \lambda t/2$ olur. $\psi(x) = e^{\lambda x} - \lambda x - 1$ olsun. Bu fonksiyon en az $0$'dır ve $x \ge 0$ için artandır. $\lambda_{\max}(S) \ge t$ ise $\psi(t) \le \psi(\lambda_{\max}(S)) \le \operatorname{tr} \psi(S)$ olur. $\mathbb{E} S = 0$ olduğu için @eq:mci-bernstein-moment şunu verir:
$$ \mathbb{P}\big( \lambda_{\max}(S) \ge t \big) \le \frac{\mathbb{E} \operatorname{tr} \psi(S)}{\psi(t)} = \frac{\mathbb{E} \operatorname{tr} e^{\lambda S} - n}{\psi(t)} \le \frac{\operatorname{tr}(e^{gV} - I)}{\psi(t)} . $$
$e^{gx} - 1$ fonksiyonu dışbükeydir ve $x = 0$ noktasında $0$'dır. Bu yüzden $[0, \sigma^2]$ üzerinde en çok $\frac{x}{\sigma^2} (e^{g\sigma^2} - 1)$ olur. $V$'nin özdeğerleri üzerinden toplam en çok $r(V) e^{g \sigma^2}$ olur.

$a = \lambda t > 0$ diyelim. Serinin ilk terimleri $e^a - a - 1 \ge \frac{a^2}{2} + \frac{a^3}{6} + \frac{a^4}{24} + \frac{a^5}{120}$ verir. Bundan $\frac13 a^2 (1 + a)$ çıkarılınca $\frac{a^2}{120} (20 - 20a + 5a^2 + a^3) > 0$ elde edilir, çünkü $20 - 20a + 5a^2 = 5(a - 2)^2 \ge 0$ olur. Bu yüzden $\frac{e^a}{\psi(t)} = 1 + \frac{1 + a}{e^a - a - 1} \le 1 + \frac{3}{a^2}$ olur. $t \ge \sigma + \frac M3$ koşulundan $t(t - \frac M3) \ge \sigma^2$, yani $a = t^2/(\sigma^2 + Mt/3) \ge 1$ elde ederiz. Bu yüzden olasılık en çok $4 r(V) e^{-a + g\sigma^2} = 4 r(V) e^{-a/2}$ olur. Öbür yarıyı $-X_i$ matrisleri verir.
:::

Bölüm 11'de etkin rank, az sayıda büyük yönü olan bir dağılımın kovaryans matrisi için kullanılır.

::: check chk:mci-logarithm
1. $r(V)$ sayısını $V = I$ için, rankı $k$ olan bir izdüşüm için ve $V = \operatorname{diag}(1, \frac12, \frac14, \frac18)$ için hesaplayın.
2. Dolu matris $G$'de köşegenin dışındaki bütün elemanların yerine $0$ koyun. $\sigma$ ve $\mathbb{E} \lVert G \rVert$ değerinin mertebesi nasıl değişir?
3. $V = \sum_i \mathbb{E} X_i^2$ için ve $V = \sigma^2 I$ için @eq:mci-intrinsic eşitsizliğini @eq:mci-bernstein ile karşılaştırın.
:::

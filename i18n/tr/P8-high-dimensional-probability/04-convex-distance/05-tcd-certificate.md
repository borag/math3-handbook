---
title: Sertifikası olan fonksiyonlar
source: content/P8-high-dimensional-probability/04-convex-distance/05-tcd-certificate.md
source_hash: "f299c00e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kombinatorikteki birçok fonksiyonun dışbükeyliği yoktur. Ama bir $f(x)$ değerinin çoğu zaman bir sertifikası vardır: bu değer için önemli olan koordinatların, ne kadar önemli olduklarını söyleyen ağırlıklarla birlikte bir listesi. $y$, önemli olan koordinatlarda $x$ ile aynıysa $f(y)$, $f(x)$'ten çok daha küçük olamaz. Dışbükey uzaklık böyle fonksiyonlar için yapılmıştır, çünkü her $x$ için farklı ağırlıklara izin verir.

::: theorem thm:tcd-weights (Ağırlıklı fonksiyonlar) {lean="none: rests on thm:tcd-talagrand"}
$f : S \to \mathbb{R}$ bir Borel fonksiyonu ve $\sigma > 0$ olsun. Her $x \in S$ için, $\alpha_i(x) \ge 0$ ve $\lvert \alpha(x) \rvert \le \sigma$ koşullarını sağlayan öyle bir $\alpha(x) \in \mathbb{R}^n$ vektörü bulunduğunu varsayalım ki
$$ f(x) \le f(y) + \sum_{i=1}^n \alpha_i(x) \, \mathbf{1}_{x_i \ne y_i} \qquad \text{şu değerlerin hepsi için: } y \in S . $$ {#eq:tcd-weights}
$Mf$, $f(X)$'in bir ortancası olsun. O zaman her $t \ge 0$ için
$$ \mathbb{P}\big( f(X) \ge Mf + t \big) \le 2e^{-t^2/(4\sigma^2)} , \qquad \mathbb{P}\big( f(X) \le Mf - t \big) \le 2e^{-t^2/(4\sigma^2)} . $$ {#eq:tcd-weights-tails}
:::

Ağırlıklar $x$'e bağlıdır, $y$'ye bağlı değildir. $\alpha$'nın $x$'in ölçülebilir bir fonksiyonu olmasını şart koşmuyoruz. Sınırlı farklar, $\sigma^2 = \sum c_i^2$ olmak üzere $\alpha_i(x) = c_i$ özel durumudur.

::: proof
$a \in \mathbb{R}$ ve $t > 0$ olsun; $A = \{ f \le a \}$ ve $D = \{ f \ge a + t \}$ diyelim. Her iki kümenin de boş olmadığını varsayalım ve $x \in D$ olsun. Bütün $y \in A$ için @eq:tcd-weights eşitsizliği $\sum_i \alpha_i(x) \mathbf{1}_{x_i \ne y_i} \ge f(x) - f(y) \ge t$ verir. Demek ki $\alpha(x) \ne 0$. @def:tcd-convex-distance tanımında $\alpha(x)/\lvert \alpha(x) \rvert$ fiyatlarını alırsak $d_T(x, A) \ge t/\lvert \alpha(x) \rvert \ge t/\sigma$ buluruz. @cor:tcd-borel gereğince $\mathbb{P}(f \le a) \, \mathbb{P}(f \ge a + t) \le e^{-t^2/(4\sigma^2)}$ olur. Kümelerden biri boşsa bu apaçıktır. $a = Mf$ düzeyi üst kuyruğu, $a = Mf - t$ düzeyi alt kuyruğu verir. $t = 0$ için her iki sınır da $2$'dir.
:::

## Değere bağlı ağırlıklar

Bir şeyi sayan bir fonksiyonda $\alpha(x)$'in uzunluğu çoğu zaman $f(x)$ ile birlikte büyür.

::: proposition prop:tcd-self (Fonksiyonla sınırlanan ağırlıklar) {lean="none: rests on thm:tcd-talagrand"}
$f : S \to [0, \infty)$, @eq:tcd-weights eşitsizliğini $\alpha_i(x) \ge 0$ ve $\lvert \alpha(x) \rvert^2 \le f(x)$ ile sağlayan bir Borel fonksiyonu olsun. O zaman $a \ge 0$ ve $t > 0$ için
$$ \mathbb{P}\big( f(X) \le a \big) \, \mathbb{P}\big( f(X) \ge a + t \big) \le \exp\Big( -\frac{t^2}{4(a + t)} \Big) . $$ {#eq:tcd-self}
Özel olarak $\mathbb{P}(f(X) \ge Mf + t) \le 2 e^{-t^2/(4(Mf + t))}$ olur ve $\mathbb{P}(f(X) \le Mf - t) \le 2e^{-t^2/(4Mf)}$ eşitsizliği $Mf > 0$ ise geçerlidir.
:::

::: proof
$A = \{ f \le a \}$ boş olmasın ve $f(x) \ge a + t$ olsun. Bütün $y \in A$ için @eq:tcd-weights içindeki toplam en az $f(x) - a > 0$ kadardır. $\lvert \alpha(x) \rvert \le \sqrt{f(x)}$ ile bölelim:
$$ d_T(x, A) \ge \frac{f(x) - a}{\sqrt{f(x)}} = \sqrt{f(x)} - \frac a{\sqrt{f(x)}} \ge \sqrt{a + t} - \frac a{\sqrt{a + t}} = \frac t{\sqrt{a + t}} , $$
çünkü fark $f(x)$ ile birlikte artar. Şimdi @cor:tcd-borel, @eq:tcd-self eşitsizliğini verir. $a = Mf$ ve $a = Mf - t$ düzeyleri iki kuyruğu verir. $t > Mf$ için alt kuyruk $0$'dır, çünkü $f \ge 0$.
:::

$x_i = 1$ olan koordinatların $\{0, 1\}^n$ üzerindeki sayısı, $\alpha_i(x) = x_i$ ile bir örnektir.

## Artan alt diziler

$X_i = (U_i, V_i)$, $[0, 1]^2$ karesinin $n$ tane bağımsız düzgün dağılımlı noktası olsun. Artan zincir, bu noktalardan oluşan ve şu koşulları sağlayan bir kümedir: $U_i < U_j$ ise $V_i < V_j$ olur ve hiçbir iki noktanın ortak bir koordinatı yoktur. $L_n$, bir artan zincirin en büyük eleman sayısı olsun. @fig:tcd-increasing bir örneklemi gösteriyor. Noktaları birinci koordinata göre sıralarsak ikinci koordinatları düzgün rastgele bir sırada olur. Demek ki $L_n$'nin dağılımı, $n$ sayının rastgele bir permütasyonunun bir [[longest-increasing-subsequence|en uzun artan alt dizi]]sinin uzunluğunun dağılımıdır.

::: figure fig:tcd-increasing {fig=p8-tcd-increasing width=1.0 panels=2}
Sol: karenin $200$ rastgele noktası ve en büyük eleman sayısına, yani $25$ noktaya sahip bir artan zincir. Sağ: $L_n$'nin $2000$ örneklemdeki değerleri, $n = 10^4$ için. Ortanca $192$'dir (nokta). Eksenin altındaki çubuk, @cor:tcd-increasing ile elde edilen ve olasılığı en az $0.95$ olan aralıktır.
:::

::: corollary cor:tcd-increasing (En uzun zincirin dalgalanmaları) {lean="none: rests on thm:tcd-talagrand"}
$M$, $L_n$'nin bir ortancası olsun. O zaman $1 \le M \le 3 \sqrt n$ olur ve $t > 0$ için
$$ \mathbb{P}(L_n \ge M + t) \le 2e^{-t^2/(4(M + t))} , \qquad \mathbb{P}(L_n \le M - t) \le 2e^{-t^2/(4M)} . $$ {#eq:tcd-increasing}
Özel olarak $\mathbb{P}\big( \lvert L_n - M \rvert \ge s n^{1/4} \big) \le 4e^{-s^2/16}$ eşitsizliği $0 \le s \le n^{1/4}$ için geçerlidir.
:::

::: proof
*Ağırlıklar.* $x \in ([0, 1]^2)^n$ için $L(x)$, bir zincirin en büyük eleman sayısı olsun. Bu bir Borel fonksiyonudur, çünkü sonlu sayıdaki indis kümelerinin her biri bir Borel kümesi üzerinde zincirdir. En büyük bir $I(x)$ zinciri seçelim ve $\alpha_i(x) = 1$ değerini $i \in I(x)$ için, $0$ değerini diğer durumlarda alalım. Herhangi bir $y$ için, $i \in I(x)$ indislerinden $x_i = y_i$ olanlar $y$'nin bir zincirini oluşturur, dolayısıyla $L(y) \ge L(x) - \sum_i \alpha_i(x) \mathbf{1}_{x_i \ne y_i}$ olur. Bu, @eq:tcd-weights eşitsizliğidir ve $\lvert \alpha(x) \rvert^2 = L(x)$ olur. Demek ki @prop:tcd-self, @eq:tcd-increasing eşitsizliklerini verir.

*Ortanca.* $L_n \ge 1$ olduğundan $M \ge 1$ de olur. $n = 1$ için ortanca $1$'dir. $n \ge 2$ ve $k = \lceil 3\sqrt n \rceil$ olsun, dolayısıyla $k \ge 5$. $k$ indisten oluşan sabit bir küme $1/k!$ olasılıkla bir zincirdir. Birleşim sınırı ve $k! \ge (k/e)^k$ gereğince
$$ \mathbb{P}(L_n \ge k) \le \binom nk \frac1{k!} \le \frac{n^k}{(k!)^2} \le \Big( \frac{e^2n}{k^2} \Big)^k \le \Big( \frac{e^2}9 \Big)^5 < 0.38 . $$
Bir ortanca $3 \sqrt n$'nin üstünde olsaydı $L_n \ge k$ olayının olasılığı en az $\frac12$ olurdu.

*Pencere.* $t = sn^{1/4} \le \sqrt n$ için $M + t \le 4 \sqrt n$ olur, dolayısıyla her iki üs de en çok $-\frac{s^2 \sqrt n}{16 \sqrt n}$ kadardır. $s = 0$ için sınır apaçıktır.
:::

Demek ki $L_n$ en çok $\sqrt n$ mertebesindedir ve dalgalanmaları en çok $n^{1/4}$ mertebesindedir.

::: example ex:tcd-lis (On bin nokta)
$2000$ örneklemde, $n = 10^4$ için, $L_n$'nin ortancası $192$, standart sapması $4.0$ çıktı. $M = 192$ ile @eq:tcd-increasing, uzunluğu $125.6$ olan ve $L_n$'yi en az $0.95$ olasılıkla içeren bir aralık verir.
:::

::: check chk:tcd-certificate
1. $f(x) = \max_i x_i$ fonksiyonu $[0, 1]^n$ üzerinde verilsin. $\sigma = 1$ olan ağırlıklar bulun.
2. Bütün $i$'ler için $\alpha_i(x) = 1$ almak da en uzun zincir için neden geçerli bir seçimdir ve ne verir?
:::

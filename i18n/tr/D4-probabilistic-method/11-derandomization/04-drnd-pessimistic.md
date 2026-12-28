---
title: "Kötümser kestiriciler"
source: content/D4-probabilistic-method/11-derandomization/04-drnd-pessimistic.md
source_hash: "24ea34e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yöntem her adımda kötü bir olayın koşullu olasılığını ister ve bunu hesaplamak çoğu zaman zordur. İspatlar da onu nadiren hesaplar: onu, örneğin birleşim sınırıyla ve bir üstel momentle sınırlarlar. P. Raghavan 1988'de böyle bir sınırın kesin değerin yerini alabileceğini gördü [@raghavan1988].

## Tanım

$a_1, \dots, a_n$, sonlu sayıda değer alan bağımsız rastgele seçimler ve $B$ kötü bir olay olsun. @sec:drnd-conditional kısmındaki gibi $A(a_1, \dots, a_j)$, ilk $j$ seçimin verilen değerleri alması olayıdır. Bu olayın olasılığı pozitifse $(a_1, \dots, a_j)$ önekine olanaklı deriz.

::: definition def:drnd-pessimistic (Kötümser kestirici) {lean="none: conditional probabilities of prefixes in the method of conditional expectations, which is not modeled"}
$B$ için bir **kötümser kestirici** (pessimistic estimator), $0 \le j \le n$ için olanaklı önekler üzerinde tanımlı olan ve iki özelliği bulunan bir $U_j(a_1, \dots, a_j)$ fonksiyonları ailesidir.

1. Üst sınır: olanaklı her önek için $\mathbb{P}(B \mid A(a_1, \dots, a_j)) \le U_j(a_1, \dots, a_j)$ olur.
2. Artmama: $j < n$ olan olanaklı her önek için, bir sonraki seçimin bir $a$ değeri, $U_{j+1}(a_1, \dots, a_j, a) \le U_j(a_1, \dots, a_j)$ olan olanaklı bir önek verir.
:::

$\mathbb{P}(B \mid A(a_1, \dots, a_j))$ koşullu olasılığı bir kötümser kestiricidir, çünkü @eq:drnd-average eşitliğindeki gibi, bir sonraki değerlerinin ağırlıklı ortalamasıdır. Bir kestirici, değerleri kolay hesaplanıyorsa işe yarar.

::: proposition prop:drnd-estimator (Bir kestiricinin kullanımı) {lean="none: rests on def:drnd-pessimistic"}
$U$, $B$ için $U_0 < 1$ olan bir kötümser kestirici olsun. $a_1, \dots, a_n$'yi sırayla, her seferinde olanaklı bir önek veren ve $U$'yu artırmayan bir değer olarak seçin. O zaman $(a_1, \dots, a_n)$ sonucu $B$ içinde değildir.
:::

::: proof
Özellik 2 her adımda bir değer verir, dolayısıyla seçimler sonuna kadar gider. $U$'nun değerleri artmaz, dolayısıyla $U_n(a_1, \dots, a_n) \le U_0 < 1$ olur. $A(a_1, \dots, a_n)$ olayı bütün seçimleri sabitler, dolayısıyla yalnızca bu sonuçta gerçekleşir. Böylece $\mathbb{P}(B \mid A(a_1, \dots, a_n))$, sonuç $B$ içindeyse 1, değilse 0'dır. Özellik 1 gereğince 1'den küçüktür, demek ki 0'dır.
:::

Bu bölümün kestiricileri, $B$ üzerinde $Z \ge 1$ olan tek bir $Z \ge 0$ rastgele değişkeninin $\mathbb{E}[Z \mid A(a_1, \dots, a_j)]$ koşullu beklenen değerleridir. Böyle bir beklenen değer, koşullu uzayda @thm:markov-inequality gereğince $\mathbb{P}(B \mid A(a_1, \dots, a_j))$'yi üstten sınırlar ve bir sonraki değerlerinin ağırlıklı ortalamasıdır. @eq:drnd-potential potansiyeli bu türdendir.

## Bir küme sistemini dengeleme

Bölüm 10 bir küme sistemini rastgele boyar ve Hoeffding eşitsizliği ile birleşim sınırı sayesinde küçük bir diskrepans elde eder (@thm:dsc-random). Bu iki adım bir kötümser kestirici verir.

::: theorem thm:drnd-set-balancing (Deterministik küme dengeleme) {lean="none: the statement is about an algorithm and its operation count, which are not modeled"}
$n, m \ge 1$ olmak üzere $S_1, \dots, S_m$, $[n]$'nin alt kümeleri olsun ve $t = \sqrt{2 n \ln(2m)}$ olsun. $\lvert \chi(S_i) \rvert < t$ eşitsizliğini her $i$ için sağlayan bir $\chi \colon [n] \to \{-1, 1\}$ boyaması bulan deterministik bir algoritma vardır. Bu algoritma, gerçek sayılar üzerinde $O(nm)$ işlem kullanır.
:::

::: proof
$\chi(1), \dots, \chi(n)$ bağımsız, düzgün dağılımlı işaretler olsun ve $B$, bir $i$ için $\lvert \chi(S_i) \rvert \ge t$ olması olayı olsun. $\lambda = t/n > 0$ olsun ve $Z$ şöyle tanımlansın:
$$ Z = \sum_{i=1}^{m} e^{-\lambda t} \left( e^{\lambda \chi(S_i)} + e^{-\lambda \chi(S_i)} \right) . $$
Terimler pozitiftir ve $\lvert \chi(S_i) \rvert \ge t$ ise $i$'nin terimi en az 1'dir. Dolayısıyla $B$ üzerinde $Z \ge 1$'dir ve $U_j = \mathbb{E}[Z \mid A(\chi(1), \dots, \chi(j))]$, $B$ için bir kötümser kestiricidir.

İlk $j$ işareti sabitleyin. $a_i$, $S_i$ içindeki sabitlenmiş işaretlerin toplamı ve $r_i$, $S_i$'nin $\{j+1, \dots, n\}$ içindeki noktalarının sayısı olsun. O zaman $e^{\lambda \chi(S_i)}$, $e^{\lambda a_i}$ ile, beklenen değeri $\cosh \lambda$ olan $r_i$ bağımsız $e^{\pm \lambda}$ çarpanının çarpımıdır. @prop:jd-functions-independent ve @thm:expectation-product-independent gereğince
$$ U_j = \sum_{i=1}^{m} 2 e^{-\lambda t} \cosh(\lambda a_i) \, (\cosh \lambda)^{r_i} . $$ {#eq:drnd-balance-estimator}
Başlangıçta $a_i = 0$ ve $r_i \le n$'dir. $\cosh x$ ve $e^{x^2/2}$ serilerinin terimleri $x^{2k}/(2k)!$ ve $x^{2k}/(2^k k!)$'dir ve $k \ge 2$ için $(2k)! > 2^k k!$ olur; dolayısıyla $x \ne 0$ için $\cosh x < e^{x^2/2}$'dir. Demek ki
$$ U_0 \le 2m \, e^{-\lambda t} (\cosh \lambda)^n < 2m \, e^{-\lambda t + \lambda^2 n/2} = 2m \, e^{-t^2/(2n)} = 1 . $$
@prop:drnd-estimator gereğince, $U$'yu hiç artırmayan boyama her $i$ için $\lvert \chi(S_i) \rvert < t$ eşitsizliğini sağlar.

Bir sonraki işaret için yalnızca $j+1$'i içeren kümeler değişir: $\cosh(\lambda a_i) \cosh \lambda$ çarpanı $\cosh(\lambda (a_i \pm 1))$ olur. $\cosh(u + v) - \cosh(u - v) = 2 \sinh u \sinh v$ gereğince
$$ U_{j+1}(+1) - U_{j+1}(-1) = 4 e^{-\lambda t} \sinh \lambda \sum_{i \colon j+1 \in S_i} (\cosh \lambda)^{r_i - 1} \sinh(\lambda a_i) . $$
Demek ki toplam pozitifse $\chi(j+1) = -1$, değilse $+1$'dir. $(\cosh \lambda)^r$ kuvvetleri bir tabloda tutulursa her adım $O(m)$ işlem kullanır.
:::

::: algorithm alg:drnd-balance (Küme dengeleme)
1. $\lambda = t/n$ olsun ve her $i$ için $a_i = 0$ ve $r_i = \lvert S_i \rvert$ olsun
2. $j = 1, \dots, n$ için $s = \sum_{i \colon j \in S_i} (\cosh \lambda)^{r_i - 1} \sinh(\lambda a_i)$ toplamını hesaplayın
3. $s > 0$ ise $\chi(j) = -1$, değilse $\chi(j) = 1$ olsun
4. $j \in S_i$ olan her $i$ için $a_i$'ye $\chi(j)$'yi ekleyin ve $r_i$'den 1 çıkarın
:::

Sözle söylersek, $j$ noktası, kümelerinin kısmi toplamlarını 0'a doğru iten işareti alır ve bunda en ağır basan, $a_i$ kısmi toplamı büyük olan bir kümedir. $t$ sınırı rastgele boyamanın sınırıdır. Spencer'ın daha küçük sınırı (@thm:dsc-spencer) başka araçlar gerektirir (@sec:drnd-limits). @fig:drnd-pessimistic bir çalıştırmayı gösteriyor.

::: figure fig:drnd-pessimistic {fig=d4-drnd-pessimistic width=1}
16 noktanın 8 rastgele alt kümesi üzerinde @alg:drnd-balance; her nokta her kümede 0.8 olasılıkla bulunur (tohum 2026); dolayısıyla $t = \sqrt{32 \ln 16} \approx 9.42$'dir. (a) $j$ işaret sabitlendikten sonra $U_j$ kestiricisi, $U_0 \approx 0.53$'ten $U_{16} \approx 0.086$'ya iner; aynı işaretler verildiğinde kötü olayın kesin olasılığı ise yaklaşık 0.023'ten $j = 8$'de 0'a iner. (b) Sondaki $\chi(S_i)$ toplamları; hepsi $[-2, 2]$ içinde, $(-t, t)$ aralığının çok içindedir.
:::

@fig:drnd-pessimistic içinde kestirici kesin olasılığın çok üstünde kalır; bu, birleşim sınırının ve üstel momentin bedelidir. Algoritma yalnızca $U_0 < 1$ olmasını gerektirir.

## Rastgele yuvarlama

Raghavan aynı kestiriciyi daha genel bir problem için kullandı [@raghavan1988]. Birçok eniyileme problemi, her $x_j \in \{0, 1\}$ değişkeni $[0, 1]$ içinde herhangi bir değer alabilirse doğrusal program olur. Rastgele yuvarlama, kesirli bir $p$ çözümünü, birbirinden bağımsız olarak $p_j$ olasılıkla $q_j = 1$ olmak üzere, bir $q \in \{0, 1\}^n$'ye dönüştürür. Her doğrusal kısıt beklenen değerini korur ve Hoeffding eşitsizliği onun sapmasını sınırlar. Bir kötümser kestirici yuvarlamayı deterministik yapar (@exr:drnd-lattice); küme dengeleme $p_j = 1/2$ durumudur.

::: check chk:drnd-pessimistic
1. $B$'nin koşullu olasılığının kendisi neden bir kötümser kestiricidir ve bu bölüm onu küme dengeleme için neden kullanmaz?
2. @alg:drnd-balance algoritmasında $j$ noktası, $a_1 = 2$, $r_1 = 3$ ve $a_2 = -1$, $r_2 = 1$ olan iki kümededir. Hangi işareti alır?
3. $n = 16$ ve $m = 8$ için $t$ ve $\lambda$'yı hesaplayın.
:::

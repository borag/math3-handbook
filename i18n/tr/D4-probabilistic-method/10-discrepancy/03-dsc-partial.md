---
title: "Kısmi boyama lemması"
source: content/D4-probabilistic-method/10-discrepancy/03-dsc-partial.md
source_hash: "0a8efebb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir boyamanın bazı toplamları büyüktür, çünkü her noktaya aynı anda bir renk verir. Beck'in fikri, bir adımda noktaların yalnızca bir kısmını boyamak, ama her toplamı küçük tutmaktır. Sonra geri kalanları daha sonraki adımlarda boyarız.

::: definition def:dsc-partial-coloring (Kısmi boyama)
Sonlu bir $X$ kümesinin bir $y \colon X \to \{-1, 0, 1\}$ fonksiyonuna **kısmi boyama** (partial coloring) denir. $y(j) \ne 0$ olan $j$ noktaları boyalıdır, $y(j) = 0$ olan noktalar boyalı değildir. $S \subseteq X$ için $y(S) = \sum_{j \in S} y(j)$ olsun.
:::

::: lean def:dsc-partial-coloring
:::

Bir boyama, hiç sıfırı olmayan bir kısmi boyamadır. İki $\chi_1$ ve $\chi_2$ boyaması şu kısmi boyamayı verir:
$$ y = \frac{\chi_1 - \chi_2}{2} , \qquad y(S) = \frac{\chi_1(S) - \chi_2(S)}{2} . $$ {#eq:dsc-half-difference}
$y(j)$ değeri, $\chi_1$ ile $\chi_2$'nin aynı olduğu yerde 0, farklı olduğu yerde $\chi_1(j)$'dir. Dolayısıyla $y$ tam olarak $d_H(\chi_1, \chi_2)$ nokta boyar; burada $d_H$, iki işaret vektörünün [[hamming-distance|Hamming uzaklığıdır]] (@def:ms-hamming-distance). $\chi_1(S)$ ve $\chi_2(S)$ her küme için birbirine yakınsa her $y(S)$ küçüktür. Ayrıca $\chi_1$ ile $\chi_2$ birbirinden uzaksa $y$ birçok nokta boyar.

## Kutular

$\Delta > 0$ olsun. Bir $\chi$ boyaması ve bir $S_i$ kümesi için
$$ B_i(\chi) = \left\lfloor \frac{\chi(S_i)}{2 \Delta} + \frac{1}{2} \right\rfloor , $$ {#eq:dsc-box}
olsun; böylece $B_i(\chi) = k$ olması ancak ve ancak $(2k - 1) \Delta \le \chi(S_i) < (2k + 1) \Delta$ ise doğrudur. $B(\chi) = (B_1(\chi), \dots, B_m(\chi))$ vektörü $\chi$'nin kutusudur. $\chi_1$ ve $\chi_2$ aynı kutudaysa $\chi_1(S_i)$ ve $\chi_2(S_i)$, uzunluğu $2 \Delta$ olan ve sağdan açık aynı aralıktadır. Dolayısıyla $\lvert \chi_1(S_i) - \chi_2(S_i) \rvert < 2 \Delta$'dır ve @eq:dsc-half-difference kısmi boyaması her $i$ için $\lvert y(S_i) \rvert < \Delta$ eşitsizliğini sağlar. @fig:dsc-boxes küçük bir sistemin kutularını gösteriyor.

::: figure fig:dsc-boxes {fig=d4-dsc-boxes width=1}
$S_1 = \{1, \dots, 6\}$ ve $S_2 = \{4, \dots, 10\}$ ile 1'den 10'a kadar olan noktalar. 1024 boyamanın her biri $(\chi(S_1), \chi(S_2))$ noktasını verir ve bir noktanın alanı, oradaki boyamaların sayısıyla orantılıdır. $\Delta = 5/2$ ile gri doğrular düzlemi @eq:dsc-box içindeki kutulara, yani merkezleri 5'in katlarında, kenar uzunluğu 5 olan karelere böler. Ortadaki kutu 460 boyama içerir; bu, bütün kutular içinde en büyük sayıdır.
:::

Boyamaların çoğunun toplamları küçüktür, dolayısıyla birkaç kutu boyamaların çoğunu içerir. İçinde, ikisi birbirinden uzak olacak kadar çok boyama bulunan bir kutuya ihtiyacımız vardır. @fig:dsc-partial, @fig:dsc-boxes içindeki ortadaki kutunun iki boyamasını gösteriyor.

::: figure fig:dsc-partial {fig=d4-dsc-partial width=1}
@fig:dsc-boxes içindeki ortadaki kutuda bulunan iki $\chi_1$ ve $\chi_2$ boyaması; ikisinde de $\chi(S_1) = 0$ ve $\chi(S_2) = -1$'dir. 6 noktada farklıdırlar. Yarı farkları $y = (\chi_1 - \chi_2)/2$, 6 noktası boyalı bir kısmi boyamadır ve $y(S_1) = y(S_2) = 0$'dır.
:::

## Çok boyama içeren bir kutu

Sıradaki sınır, çok boyama içeren bir kutuyu, koordinatlarının değerlerine verilen ağırlıklardan bulur.

::: proposition prop:dsc-box-count (Çok boyama içeren bir kutu) {lean="none: an entropy argument with pigeonhole over boxes; the proof is long"}
$n \ge 1$, $m \ge 1$ ve $c > 0$ olsun. $\chi$, $[n]$'nin düzgün dağılımlı rastgele bir boyaması ve $B_1, \dots, B_m$, $\chi$'ye bağlı tam sayılar olsun. Her $i$ için $w_i \colon \mathbb{Z} \to [0, 1]$, $\sum_{k \in \mathbb{Z}} w_i(k) \le 1$ ve her $\chi$ için $w_i(B_i) > 0$ olan bir fonksiyon olsun.
$$ \sum_{i=1}^{m} \mathbb{E} \left[ \log_2 \frac{1}{w_i(B_i)} \right] \le \frac{c n}{2} , $$ {#eq:dsc-box-condition}
ise en az $2^{(1 - c) n - 1}$ boyama için $B = b$ olacak biçimde bir $b \in \mathbb{Z}^m$ vardır.
:::

::: proof
$b \in \mathbb{Z}^m$ için $W(b) = \prod_i w_i(b_i)$ olsun ve $T$, $W(b) \ge 2^{-cn}$ olan $b$'lerin kümesi olsun. $W(b)$'nin bütün $b$'ler üzerinden toplamı $\prod_i \sum_k w_i(k) \le 1$'dir. Her $b \in T$ buna en az $2^{-cn}$ ekler, dolayısıyla $\lvert T \rvert \le 2^{cn}$'dir.

$L = \log_2 (1/W(B)) = \sum_i \log_2 (1/w_i(B_i))$ olsun. O zaman $L \ge 0$'dır ve @eq:dsc-box-condition gereğince $\mathbb{E}[L] \le cn/2$'dir. $B$ kutusu ancak ve ancak $L > cn$ ise $T$'nin dışındadır. Markov eşitsizliği (@thm:markov-inequality) şunu verir:
$$ \mathbb{P}(B \notin T) \le \mathbb{P}(L \ge c n) \le \frac{c n / 2}{c n} = \frac{1}{2} . $$
Dolayısıyla $2^n$ boyamanın en az $2^{n-1}$ tanesinin kutusu $T$'dedir. $T$ kümesi boş değildir ve en çok $2^{cn}$ elemanı vardır. Güvercin yuvası ilkesi (@thm:pigeonhole-general) gereğince, en az $2^{n-1}/2^{cn}$ boyamanın kutusu olan bir $b \in T$ vardır.
:::

## Binom toplamları

Hamming uzaklıkları $n/10$'dan küçük olan iki boyama, $n/10$'dan az noktası boyalı bir kısmi boyama verir. Bu yüzden verilen bir boyamaya yakın boyamaları saymalıyız; bu sayılar da binom katsayılarının toplamlarıdır.

::: proposition prop:dsc-binomial-sum (Binom toplamları)
$n \ge 1$ ve $0 < \alpha \le 1/2$ olsun ve $h(\alpha) = -\alpha \log_2 \alpha - (1 - \alpha) \log_2 (1 - \alpha)$ olsun. O zaman
$$ \sum_{0 \le i \le \alpha n} \binom{n}{i} \le 2^{h(\alpha) n} . $$
:::

::: proof
$x = \alpha/(1 - \alpha)$ olsun. O zaman $0 < x \le 1$'dir, dolayısıyla her $i \le \alpha n$ için $x^{i - \alpha n} \ge 1$'dir. Böylece
$$ \sum_{0 \le i \le \alpha n} \binom{n}{i} \le \sum_{i=0}^{n} \binom{n}{i} x^{i - \alpha n} = x^{-\alpha n} (1 + x)^n . $$
Burada $1 + x = 1/(1 - \alpha)$ ve $x^{-\alpha n} = \alpha^{-\alpha n} (1 - \alpha)^{\alpha n}$'dir. Dolayısıyla sağ taraf $\alpha^{-\alpha n} (1 - \alpha)^{-(1 - \alpha) n} = 2^{h(\alpha) n}$'dir.
:::

::: lean prop:dsc-binomial-sum
:::

$\sum_{i \le \alpha n} \binom{n}{i}$ sayısı, $\{-1, 1\}^n$ Hamming küpünün, verilen bir noktaya uzaklığı en çok $\alpha n$ olan noktalarını sayar. $\alpha = 1/10$ için üç basamağa kadar $h(0.1) = 0.469$ buluruz. Dolayısıyla verilen bir boyamaya uzaklığı en çok $n/10$ olan $2^{0.469 n}$'den az boyama vardır. @fig:dsc-binomial, $h$'yi kesin toplamlarla karşılaştırıyor.

::: figure fig:dsc-binomial {fig=d4-dsc-binomial width=1}
$0 < \alpha \le 1/2$ ve $n = 10$, $40$, $160$ için $f_n(\alpha) = \frac{1}{n} \log_2 \sum_{i \le \alpha n} \binom{n}{i}$ fonksiyonu ve $h(\alpha)$. Her $f_n$, @prop:dsc-binomial-sum önermesinin söylediği gibi $h$'nin altında kalan bir basamak fonksiyonudur ve $n$ büyüdükçe $h$'ye yaklaşır. $\alpha = 0.1$'de değerler $0.346$, $0.416$ ve $0.450$, $h(0.1)$ ise $0.469$'dur.
:::

## Lemma

$\chi(S_i)$ toplamının standart sapması $\sqrt{\lvert S_i \rvert} \le \sqrt{n}$'dir. Bu yüzden $\Delta = \lambda \sqrt{n}$ ile, genişliği $2 \Delta$ olan kutular alırız. $\lambda$ büyük olduğunda Hoeffding eşitsizliği $B_i \ne 0$ olmasını seyrek kılar.

::: lemma lem:dsc-partial-general (Kısmi boyama lemması) {lean="none: rests on prop:dsc-box-count"}
$n \ge 1$ ve $m \ge 1$ olsun, $\mathcal{S}$, $n$ noktalı bir $X$ kümesi üzerinde $m$ kümeden oluşan bir sistem olsun ve $\lambda \ge 2$ şunu sağlasın:
$$ m \, e^{-\lambda^2/2} \left( \frac{\lambda^2}{\ln 2} + 6 \right) \le \frac{n}{5} . $$ {#eq:dsc-partial-condition}
O zaman $X$'in, en az $n/10$ noktası boyalı olan ve her $i$ için $\lvert y(S_i) \rvert < \lambda \sqrt{n}$ eşitsizliğini sağlayan bir $y$ kısmi boyaması vardır.
:::

::: proof
$n = 1$ için $X$'in tek noktasında $y = 1$ alın: her $\lvert y(S_i) \rvert \le 1 < \lambda$'dır. $n \ge 2$ ve $\Delta = \lambda \sqrt{n}$ olsun ve kutuları @eq:dsc-box ile tanımlayın. $\chi$ düzgün dağılımlı rastgele bir boyama olsun; $i$'yi ve bir $k \ge 1$'i sabitleyin. $S_i = \emptyset$ ise $B_i = 0$'dır. Öteki durumda, @thm:dsc-random teoreminin ispatındaki gibi Hoeffding eşitsizliğiyle
$$ \mathbb{P}(B_i \ge k) = \mathbb{P} \bigl( \chi(S_i) \ge (2k - 1) \Delta \bigr) \le e^{-(2k-1)^2 \lambda^2/2} , $$ {#eq:dsc-box-tail}
ve $\mathbb{P}(B_i \le -k) \le \mathbb{P}(\chi(S_i) \le -(2k - 1) \Delta)$ için de aynı sınır geçerlidir.

$u = 2 e^{-\lambda^2/2}$ olsun; böylece $u \le 2 e^{-2} < 0.271$'dir. $w(0) = 1 - u$ ve $k \ne 0$ için $w(k) = u \, 2^{-\lvert k \rvert - 1}$ ağırlıklarını alın. Bunlar pozitiftir ve toplamları $1 - u + 2u \sum_{k \ge 1} 2^{-k-1} = 1$'dir. $\mathbb{E}[\log_2 (1/w(B_i))]$'nin üç parçasını sınırlarız.

1. $B_i = 0$ değeri en çok $\log_2 (1/(1 - u)) \le u/((1 - u) \ln 2) \le 1.98 u$ ekler, çünkü $\ln(1/(1 - u)) \le u/(1 - u)$'dur.
2. $\log_2 (1/w(k)) = \log_2 (2/u) + \lvert k \rvert$'nin $\log_2 (2/u)$ terimi, $k = 1$ ile @eq:dsc-box-tail gereğince, en çok $\log_2 (2/u) \, \mathbb{P}(B_i \ne 0) \le u \log_2 (2/u)$ ekler.
3. $\lvert k \rvert$ terimi $\sum_{k \ge 1} \bigl( \mathbb{P}(B_i \ge k) + \mathbb{P}(B_i \le -k) \bigr)$ ekler. $k \ge 2$ için $(2k - 1)^2 - 1 = 4k(k - 1) \ge 8(k - 1)$'dir, dolayısıyla bu toplamın $k$ terimi en çok $u e^{-4(k-1) \lambda^2} \le u e^{-16(k-1)}$'dir. Toplam en çok $u (1 + 2 e^{-16}) \le 1.000001 u$'dur.

Hepsi birlikte, $\log_2 (2/u) = \lambda^2/(2 \ln 2)$ ile
$$ \mathbb{E} \left[ \log_2 \frac{1}{w(B_i)} \right] \le u \left( \log_2 \frac{2}{u} + 3 \right) = e^{-\lambda^2/2} \left( \frac{\lambda^2}{\ln 2} + 6 \right) . $$
@eq:dsc-partial-condition gereğince $m$ küme üzerinden toplam, $c = 2/5$ ile, en çok $n/5 = cn/2$'dir. @prop:dsc-box-count gereğince en az $2^{0.6 n - 1}$ boyama içeren bir $b$ kutusu vardır.

$\chi_1$ bu kutudaki bir boyama olsun. $n \ge 8$ için $0.6 n - 1 > 0.469 n$'dir. Dolayısıyla $\alpha = 1/10$ ile @prop:dsc-binomial-sum gereğince kutuda, $\chi_1$'e uzaklığı en çok $n/10$ olan boyamaların yuvarındakinden daha çok boyama vardır. Bu yüzden kutuda $d_H(\chi_1, \chi_2) > n/10$ olan bir $\chi_2$ vardır. $2 \le n \le 7$ için kutu en az $2^{0.2} > 1$ boyama içerir, dolayısıyla ikinci bir $\chi_2$ boyaması vardır ve $d_H(\chi_1, \chi_2) \ge 1 > n/10$'dur. Her iki durumda da $y = (\chi_1 - \chi_2)/2$, $n/10$'dan çok nokta boyar ve @eq:dsc-box ardındaki gözleme göre her $i$ için $\lvert y(S_i) \rvert < \Delta$'dır.
:::

@eq:dsc-partial-condition koşulu, $m e^{-\lambda^2/2}$'nin $n$'nin küçük bir katı olmasını ister. Demek ki $m$, $n$'den çok daha büyük olduğunda $\lambda$ sayısı $\sqrt{\ln(m/n)}$ mertebesinde olmalıdır. $m \ge n$ için elverişli bir seçim sıradaki teoremi verir.

::: theorem thm:dsc-partial-coloring (Kısmi boyamalar) {lean="none: rests on lem:dsc-partial-general"}
$m \ge n \ge 1$ olsun ve $\mathcal{S}$, $n$ noktalı bir $X$ kümesi üzerinde $m$ kümeden oluşan bir sistem olsun. O zaman $X$'in, en az $n/10$ noktası boyalı olan ve şunu sağlayan bir $y$ kısmi boyaması vardır:
$$ \lvert y(S_i) \rvert < 4 \sqrt{n \ln(2m/n)} \quad \text{şu değerlerin her biri için: } i . $$ {#eq:dsc-partial-bound}
:::

::: proof
$x = 2m/n \ge 2$ ve $\lambda = 4 \sqrt{\ln x}$ olsun. O zaman $\lambda^2 = 16 \ln x \ge 16 \ln 2 > 11$, dolayısıyla $\lambda > 3$'tür. Ayrıca $e^{-\lambda^2/2} = x^{-8}$ ve $m = xn/2$'dir. Dolayısıyla @eq:dsc-partial-condition koşulunun sol tarafı şudur:
$$ \frac{n}{2} \, g(x) , \qquad g(x) = x^{-7} \left( 16 \log_2 x + 6 \right) . $$
$g$'nin türevi $x^{-8} (16/\ln 2 - 7 (16 \log_2 x + 6))$'dır. $x \ge 2$ için ikinci terim en az $154$'tür ve $16/\ln 2 < 24$'tür, dolayısıyla $g$ azalandır. Böylece $g(x) \le g(2) = 22/128 < 0.172$'dir ve sol taraf $0.086 n \le n/5$'ten küçüktür. @lem:dsc-partial-general, $\lambda \sqrt{n} = 4 \sqrt{n \ln(2m/n)}$ ile $y$'yi verir.
:::

$m = n$ için @eq:dsc-partial-bound sınırı $4 \sqrt{\ln 2} \sqrt{n} < 3.34 \sqrt{n}$'dir. Demek ki noktaların onda biri, her toplam $\sqrt{n}$ mertebesinde kalacak biçimde renk alır; oysa tam bir rastgele boyamanın toplamları $\sqrt{n \ln n}$ mertebesindedir.

## Program olarak arama

Küçük $n$ için ispatı $2^n$ boyamanın hepsiyle izleyebiliriz.

::: algorithm alg:dsc-partial-search (Bütün boyamaları tarayarak kısmi boyama)
1. $2^n$ tane $\chi$ boyamasının her biri için $B(\chi)$ kutusunu @eq:dsc-box ile hesaplayın
2. en çok boyama içeren bir kutuyu ve onun ilk $\chi_1$ boyamasını alın
3. bu kutunun, $\chi_1$'e Hamming uzaklığı en büyük olan bir $\chi_2$ boyamasını alın
4. $y = (\chi_1 - \chi_2)/2$'yi döndürün
:::

En büyük kutu, en az @prop:dsc-box-count önermesindeki kutu kadar boyama içerir. Dolayısıyla $n \ge 2$ için ve @lem:dsc-partial-general lemmasının varsayımı altında algoritma, lemmadaki özellikleri taşıyan bir kısmi boyama döndürür. `examples/D4/discrepancy` içindeki `PartialSearch` fonksiyonu $n \le 20$ için bu adımları izler. Bir boyamayı, $j$ biti ancak ve ancak $j$ noktasının rengi $+1$ ise 1 olan bir tam sayı olarak kodlar.

```go file=examples/D4/discrepancy/discrepancy.go region=partial
for c := uint32(0); c < 1<<s.N; c++ {
    x := coloring(c, s.N)
    b := make([]byte, 0, 4*len(s.Sets))
    for _, set := range s.Sets {
        v := int32(math.Floor(float64(SetSum(set, x))/(2*delta) + 0.5))
        b = append(b, byte(v), byte(v>>8), byte(v>>16), byte(v>>24))
    }
    k := key(b)
    boxes[k] = append(boxes[k], c)
    if len(boxes[k]) > len(boxes[bigK]) {
        bigK = k
    }
}
box := boxes[bigK]
c1, c2 := box[0], box[0]
for _, c := range box {
    if dist(c, c1) > dist(c2, c1) {
        c2 = c
    }
}
```

Test, 16 nokta üzerinde 16 kümeden oluşan beş rastgele sistemi, $\Delta = 4 \sqrt{16 \ln 2} = 13.3$, $\Delta = 3$ ve $\Delta = 1.5$ ile ele alır. $y$'nin değerlerinin $\{-1, 0, 1\}$'de olduğunu ve her $\lvert y(S_i) \rvert < \Delta$ olduğunu kontrol eder. İlk $\Delta$ için @thm:dsc-partial-coloring teoreminin varsayımı geçerlidir ve test, $y$'nin en az 2 nokta boyadığını kontrol eder.

## Entropi

$w_i$ ağırlıklarını $B_i$'lerin dağılımlarına eşit alın. O zaman @eq:dsc-box-condition koşulunun sol tarafı, $B_i$'lerin bilgi teorisindeki entropilerinin toplamıdır; $h(\alpha)$ ise hileli bir paranın entropisidir. Lemmanın alışılmış ispatı entropiyi kullanır; @prop:dsc-box-count onun yerine Markov eşitsizliğini ve bir sayımı koyar.

::: check chk:dsc-partial
1. $\chi_1 = (1, 1, -1, -1)$ ve $\chi_2 = (1, -1, 1, -1)$ olsun. $y = (\chi_1 - \chi_2)/2$'yi, boyalı noktalarının sayısını ve $y(\{1, 2, 3\})$'ü bulun.
2. @fig:dsc-boxes içinde, $\chi(S_1) = 4$ ve $\chi(S_2) = -3$ olan bir boyama hangi kutudadır? Böyle bir boyama bulun.
3. $n = 100$ ve $m = 1000$ için @eq:dsc-partial-bound sınırını hesaplayın ve @thm:dsc-random teoreminin sınırıyla karşılaştırın.
:::

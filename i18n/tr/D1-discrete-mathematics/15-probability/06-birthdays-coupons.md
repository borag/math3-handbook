---
title: Denemeler, doğum günleri ve kuponlar
source: content/D1-discrete-mathematics/15-probability/06-birthdays-coupons.md
source_hash: "3a1a1252"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda bölümün araçlarını dört klasik deneye uygularız. Bağımsız denemeler binom ve geometrik dağılımları verir. Doğum günü problemi ve kupon toplayıcı problemi, tekrarlı rastgele çekilişler hakkında iki sorudur ve ikisinin de cevapları çoğu insanı şaşırtır.

## Binom dağılımı

Kısım 3'teki çarpım uzayında, her birinin başarı olasılığı $q$ olan $n$ bağımsız deneme alın. $X$ başarı sayısı olsun.

::: proposition prop:dp-binomial (Binom dağılımı)
$k = 0, 1, \dots, n$ için şu eşitlik geçerlidir:
$$ \mathbb{P}(X = k) = \binom{n}{k} q^k (1 - q)^{n - k} . $$
$X$'in beklenen değeri $nq$, varyansı $nq(1 - q)$'dur.
:::

::: proof
Bir sonuç, $\{0, 1\}$ üzerinde $n$ uzunluğunda bir kelimedir ve $k$ tane 1 içeren bir kelimenin ağırlığı $q^k (1 - q)^{n - k}$'dır. @thm:count-subsets gereğince böyle $\binom{n}{k}$ kelime vardır. Beklenen değer ve varyans @ex:dp-variance-trials örneğinden gelir.
:::

::: lean prop:dp-binomial
:::

Binom teoremi gereğince olasılıkların toplamı $(q + (1 - q))^n = 1$'dir. Bu dağılım $\operatorname{Bin}(n, q)$ binom dağılımıdır; @fig:binomial-bars içindeki resim onu $n = 10$ için çiziyor.

::: figure fig:binomial-bars {fig=d1-binomial-bars width=1.0}
$n = 10$ ve $q = 0.2$, $0.5$, $0.8$ başarı olasılıkları için binom dağılımları. Her çubuk $\mathbb{P}(X = k)$'dir. Tepe noktası, bir üçgenle işaretlenen $nq$ ortalamasının yakınındadır. $q = 0.8$ durumu, $q = 0.2$ durumunun aynadaki görüntüsüdür, çünkü başarılar ve başarısızlıklar yer değiştirir.
:::

## Bir başarıyı beklemek

Şimdi uzun bir deneme dizisinde $W$, ilk başarının geldiği denemenin sırası olsun. İlk başarı ancak ve ancak ilk $k$ deneme başarısız olursa $k$ numaralı denemeden sonra gelir; dolayısıyla şu eşitlikler geçerlidir:
$$ \mathbb{P}(W > k) = (1 - q)^k \qquad \text{ve} \qquad \mathbb{P}(W = k) = (1 - q)^{k - 1} q . $$ {#eq:dp-geometric}
Bu, geometrik dağılımdır. $n$ denemelik bir uzayda $W$ ancak en az bir deneme başarılı olduğunda tanımlıdır. Bu yüzden, $n$ denemenin hepsi başarısız olduğunda $n + 1$ değerini alan $W_n = \min(W, n + 1)$ değişkenine bakarız. Onun beklenen değerini bir gösterge toplamı verir.

::: proposition prop:dp-tail-sum (Kuyruklardan beklenen değerler)
$\{0, 1, \dots, m\}$ kümesinde değer alan bir $Y$ rastgele değişkeni için $\mathbb{E}[Y] = \sum_{k=0}^{m-1} \mathbb{P}(Y > k)$ olur. Özel olarak şu eşitlik geçerlidir:
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n} (1 - q)^k = \frac{1 - (1 - q)^{n+1}}{q} . $$
:::

::: proof
Her sonuçta $Y = \sum_{k=0}^{m-1} \chi_{\{Y > k\}}$ olur, çünkü göstergelerden tam $Y$ tanesi 1'dir: $k < Y$ olanlar. Doğrusallığı kullanarak beklenen değeri alın. $W_n$ için $m = n + 1$'dir ve $k \le n$ için $\{W_n > k\}$ olayı “ilk $k$ deneme başarısız olur” olayıdır; geometrik toplam kapalı biçimi verir.
:::

::: lean prop:dp-tail-sum
:::

$n$ büyüdükçe $\mathbb{E}[W_n]$ artarak $1/q$'ya yakınsar. Yani uzun vadede $q$ olasılıklı bir başarı için $1/q$ deneme beklersiniz: örneğin bir zarda 6 gelmesi için ortalama 6 atış. Sonsuz sayıda sonucu olan bir uzay, bütün deneme dizisini içerir ve $\mathbb{E}[W] = 1/q$ değerini kesin olarak verir. P1 böyle uzayları kurar ve aşağıda $1/q$ değerini kullanırız.

## Doğum günü problemi

İçlerinden ikisinin büyük olasılıkla aynı doğum gününü paylaşması için bir odada kaç kişi bulunmalıdır? $N$ tane eş olasılıklı doğum günü olduğunu, $N = 365$ olduğunu ve kişilerin bağımsız olduğunu varsayın. $n$ doğum günü, $N$ harf üzerinde $n$ uzunluğunda bir kelime oluşturur. Bütün kelimelerin ağırlığı aynıdır: $N^{-n}$.

::: proposition prop:birthday (Doğum günü problemi)
$n$ kişinin $n$ farklı doğum günü olma olasılığı şudur:
$$ q_n = \frac{N (N - 1) \cdots (N - n + 1)}{N^n} = \prod_{i=0}^{n-1} \Bigl(1 - \frac{i}{N}\Bigr) \le \exp\Bigl(-\frac{n(n - 1)}{2N}\Bigr) . $$ {#eq:dp-birthday}
Doğum günü aynı olan kişi çiftlerinin beklenen sayısı $\binom{n}{2} / N$'dir.
:::

::: proof
$n$ harfi birbirinden farklı olan kelimeler, $n$ kişiden $N$ güne giden birebir fonksiyonlardır ve @thm:count-injections gereğince bunlardan $N^{\underline{n}}$ tane vardır. $N^n$'ye bölün. Sınır için her çarpanda $1 - x \le e^{-x}$ eşitsizliğini ve $0 + 1 + \dots + (n - 1) = n(n - 1)/2$ eşitliğini kullanın. Çiftler için $A_{ij}$, $i$ ve $j$ numaralı kişilerin doğum gününün aynı olması olayı olsun. Bu olayın olasılığı $1/N$'dir ve @eq:dp-count-mean böyle $\binom{n}{2}$ terimi toplar.
:::

::: lean prop:birthday
:::

$N = 365$ için ortak bir doğum gününün olasılığı $1 - q_n$, $n = 23$'te $1/2$'yi aşar ve değeri yaklaşık $0.507$ olur. 23 kişide $\binom{23}{2} = 253$ çift vardır ve her çift $1/365$ olasılıkla eşleşir, dolayısıyla ortalama $0.69$ çift eşleşir. @fig:birthday-curve içindeki resim eğrinin tamamını gösteriyor; eğri hızla yükselir: 50 kişide ortak bir doğum günü neredeyse kesindir. Sınır nedenini gösterir. Bir çakışma, $n^2$ sayısı $N$ ile kıyaslanabilir olunca olası hâle gelir, yani $N$ çekilişten sonra değil, yaklaşık $\sqrt{N}$ çekilişten sonra.

::: figure fig:birthday-curve {fig=d1-birthday-curve width=0.9}
$N = 365$ için $n$ kişinin arasında aynı gün doğmuş iki kişi bulunma olasılığı $1 - q_n$. Kesikli eğri, yani @eq:dp-birthday eşitsizliğinden gelen $1 - \exp(-n(n-1)/730)$ alt sınırı, neredeyse onun üzerindedir. Noktalar, $T = 20\,000$ çalıştırmayla @alg:simulate-finite algoritmasından elde edilen tahminlerdir. Olasılık $n = 23$'te $1/2$'yi aşar.
:::

Simülasyon, biri tekrar edene kadar doğum günlerini çeker:

```go file=examples/D1/simulate/simulate.go region=birthday
seen := make([]bool, days)
for i := 0; i < n; i++ {
    d := r.IntN(days) // the birthday of person i
    if seen[d] {
        return true
    }
    seen[d] = true
}
return false
```

## Kupon toplayıcı

Bir kahvaltılık gevreğin her kutusunda $n$ çeşit kupondan biri bulunur. Her çeşidin olasılığı $1/n$'dir ve kutular birbirinden bağımsızdır. Bütün $n$ çeşidi toplamak için ortalama kaç kutu almanız gerekir? Bu kutu sayısı $T$ olsun. $n$'inci harmonik sayıyı $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ ile gösteririz.

::: proposition prop:coupon-collector (Kupon toplayıcı) {lean="none: Lean adds only the means of the n waiting times, since the space of infinite runs of boxes and the random variable T are not built"}
Kutuların beklenen sayısı $\mathbb{E}[T] = n H_n$'dir.
:::

::: proof
Kutuları aşamalara bölün. $i = 0, 1, \dots, n - 1$ için $i$ numaralı aşama, elinizde $i$ çeşit olduğunda başlar ve yeni bir çeşit getiren kutuyla biter. $T_i$, $i$ numaralı aşamadaki kutu sayısı olsun, böylece $T = T_0 + T_1 + \dots + T_{n-1}$ olur. $i$ numaralı aşamada her kutu, önceki kutulardan bağımsız olarak $(n - i)/n$ olasılıkla yeni bir çeşit getirir. Dolayısıyla $T_i$, bu olasılıklı bir başarı için bekleme süresidir ve beklenen değeri $n/(n - i)$'dir. Doğrusallıktan şu çıkar:
$$ \mathbb{E}[T] = \sum_{i=0}^{n-1} \frac{n}{n - i} = n \Bigl(\frac{1}{n} + \frac{1}{n - 1} + \dots + \frac{1}{1}\Bigr) = n H_n . $$
:::

Yavaş olanlar son aşamalardır: son çeşit tek başına ortalama $n$ kutu gerektirir. Bölüm 16, $H_n$'nin $\ln n$ ile $\ln n + 1$ arasında kaldığını gösterir, dolayısıyla $\mathbb{E}[T]$, $n \ln n$'ye yakındır. $n = 50$ çeşit için $\mathbb{E}[T] = 50 H_{50} \approx 225$ olur. @fig:coupon-collector içindeki resim formülü bir simülasyonla karşılaştırıyor.

::: figure fig:coupon-collector {fig=d1-coupon-collector width=0.9}
(a) $n$ çeşit kupon için kutuların beklenen sayısı $n H_n$ (sürekli çizgi), $n \ln n$ eğrisi (kesikli çizgi) ve 2000 çalıştırmanın simülasyonla bulunan ortalamaları (noktalar). (b) $n = 10$ için on aşamanın $10/(10 - i)$ ortalamaları. Bunların toplamı $10 H_{10} \approx 29.3$ eder. Son aşama en uzunudur.
:::

Simülasyon, her çeşit görünene kadar çekilişleri sayar:

```go file=examples/D1/simulate/simulate.go region=coupons
have := make([]bool, n)
kinds, draws := 0, 0
for kinds < n {
    c := r.IntN(n) // the kind of the next coupon
    draws++
    if !have[c] {
        have[c] = true
        kinds++
    }
}
return draws
```

::: check chk:dp-trials
1. Hilesiz bir para 6 kez atılıyor. Tam 3 tura gelme olasılığını ve en az bir tura gelme olasılığını bulun.
2. Doğum günü aynı olan çiftlerin beklenen sayısının en az 1 olması için kaç kişiye ihtiyacınız var?
3. $n = 4$ için kupon toplayıcı probleminde $\mathbb{E}[T]$ değerini bulun.
:::

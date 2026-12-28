---
title: Kodlar ve dağılımlar, fazlalık ve pişmanlık
source: content/P5-information-theory/06-universal-coding/02-lziv-redundancy.md
source_hash: "4eae4ba3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaynağı bilinmeyen metinler için kodları karşılaştırmak istiyoruz. Bunun için önce kodların yerine dağılımları koyarız. O zaman bir kodun fazladan maliyeti bir ıraksamadır ve Bölüm 2'nin bütün araçları uygulanabilir.

$\mathcal{X}$ sonlu bir alfabe olsun ve $n$'yi sabitleyin. Tek türlü çözülebilen bir kod $x^n$ kelimesine bit cinsinden $\ell(x^n)$ uzunluğunu versin. @thm:srcd-entropy-bound teoreminin ispatındaki gibi, $q(x^n) = 2^{-\ell(x^n)}$ sayılarının toplamı en çok 1'dir. Toplam daha küçükse sayılardan birini, toplam 1 olana kadar büyütürüz. Demek ki $q$, $\mathcal{X}^n$ üzerinde her kelime için $\log \frac1{q(x^n)} \le \ell(x^n)$ olan bir dağılımdır. Öteki yönde $q$, $\mathcal{X}^n$ üzerinde bütün kelimeler için $q(x^n) > 0$ olan herhangi bir dağılım olsun. @thm:srcd-arithmetic gereğince şu eşitsizliği sağlayan bir önek kodu vardır:
$$ \ell(x^n) < \log \frac1{q(x^n)} + 2 . $$ {#eq:lziv-code-law}
Demek ki $n$ uzunluğundaki kelimeler için kodlar ile bu kelimeler üzerindeki dağılımlar, bütün metin için 2 bit farkıyla aynıdır. Bundan sonra $q$ dağılımlarını seçeriz ve $\log \frac1{q(x^n)}$'ye $x^n$'nin maliyeti deriz.

::: definition def:lziv-regret (Fazlalık ve pişmanlık) {lean="none: not in Mathlib"}
$\mathcal{P}$, $\mathcal{X}^n$ üzerindeki dağılımların bir kümesi ve $q$, $\mathcal{X}^n$ üzerinde bütün kelimeler için $q(x^n) > 0$ olan bir dağılım olsun. $\mathcal{P}$'deki $p$ dağılımı için $q$'nun fazlalığı $D(p \,\Vert\, q)$'dur. Dağılımı $q$ olan **kodun pişmanlığı** (regret of a code), $x^n$ kelimesi için $\mathcal{P}$ ile karşılaştırıldığında, şudur:
$$ \max_{p \in \mathcal{P}} \log \frac{p(x^n)}{q(x^n)} , $$ {#eq:lziv-regret}
$\mathcal{P}$'deki bir dağılımın $x^n$'ye pozitif bir olasılık vermesi ve bu maksimumun var olması koşuluyla.
:::

İki sayı da iki maliyeti karşılaştırır. $X^n$'nin dağılımı $p$ ise $D(p \,\Vert\, q)$, $\log \frac1{q(X^n)} - \log \frac1{p(X^n)}$'nin beklenen değeridir. Demek ki fazlalık, $p$'yi bilen bir kodlayıcıya göre fazladan bitlerin ortalama sayısıdır. Pişmanlık rastgele bir metin gerektirmez. Her şey bittikten sonra bir metne bakın ve $\mathcal{P}$'de ona en iyi uyan dağılımı seçin. Pişmanlık, bu dağılımın tasarruf ettireceği bitlerin sayısıdır. Her fazlalık, en çok pişmanlık kadar olan sayıların bir ortalamasıdır. Demek ki maksimumlar varsa
$$ D(p \,\Vert\, q) = \sum_{x^n} p(x^n) \log \frac{p(x^n)}{q(x^n)} \le \max_{x^n} \max_{p' \in \mathcal{P}} \log \frac{p'(x^n)}{q(x^n)} \qquad \text{şunların her biri için: } p \in \mathcal{P} . $$ {#eq:lziv-red-reg}
Bütün kelimeler için pişmanlığın bir sınırı daha güçlü bir vaattir. Her metin için geçerlidir ve rastlantı hakkında hiçbir şey söylemez.

## Madenî paralar

İlk sınıfımız bütün madenî paraların kümesidir. $[0, 1]$'deki $\theta$ için $p_\theta$, $\theta$ olasılıkla 1 olan $n$ bağımsız bitin dağılımı olsun. $k$ tane bir içeren bir kelime için
$$ p_\theta(x^n) = \theta^k (1 - \theta)^{n - k} . $$ {#eq:lziv-coin}
olur. Kelimeye en iyi hangi para uyar? $t = \frac kn$ yazın. O zaman
$$ \log \frac1{p_\theta(x^n)} = n \Big( t \log \frac1\theta + (1 - t) \log \frac1{1 - \theta} \Big) . $$
olur. Parantez, $\theta$ inancı altında, olasılığı $t$ olan bir paranın maliyetidir. @eq:mutu-cross gereğince $h(t)$ ile bir ıraksamanın toplamıdır. @thm:mutu-nonnegative gereğince en az $h(t)$'dir ve eşitlik ancak ve ancak $\theta = t$ ise geçerlidir. Bu, $0^0 = 1$ olmak üzere $t = 0$ ve $t = 1$'i de kapsar. Demek ki
$$ \max_\theta p_\theta(x^n) = 2^{-n h(k/n)} , $$ {#eq:lziv-best-coin}
olur ve $q$'nun $x^n$ kelimesi için pişmanlığı $\log \frac1{q(x^n)} - n \, h(\frac kn)$'dir. @sec:lziv-opening kısmında fazladan bit dediğimiz sayı budur.

::: proposition prop:lziv-two-part (Önce saymak) {lean="none: not in Mathlib"}
$n \ge 1$ olsun ve $k$ tane bir içeren, bitlerden oluşan bir $x^n$ kelimesi için şöyle tanımlayın:
$$ q^*(x^n) = \frac1{(n + 1) \binom nk} . $$ {#eq:lziv-two-part}
Bu, $\{0, 1\}^n$ üzerinde bir dağılımdır. Bütün madenî paralarla karşılaştırıldığında pişmanlığı her kelime için en çok $\log(n + 1)$'dir ve eşitlik ancak ve ancak $k = 0$ ya da $k = n$ ise geçerlidir.
:::

::: proof
$k$ tane bir içeren $\binom nk$ kelime vardır, bu yüzden bunlar birlikte $\frac1{n + 1}$ alır. $k$'nin $n + 1$ değeri 1 toplamını verir.

$\theta$ bir para olsun ve $x^n$, $k$ tane bir içersin. $k$ tane bir içeren bütün kelimelerin olasılığı aynı $p_\theta(x^n)$'dir ve toplamları en çok 1'dir. Demek ki $\binom nk p_\theta(x^n) \le 1$ ve
$$ \frac{p_\theta(x^n)}{q^*(x^n)} = (n + 1) \binom nk p_\theta(x^n) \le n + 1 . $$
olur. En iyi para olan $\theta = \frac kn$ için eşitlik, bu paranın $n$ atışının her zaman tam olarak $k$ tane bir göstermesi demektir. Bu, $\theta = 0$ ve $\theta = 1$ için doğrudur. $0 < \theta < 1$ için her sayımın olasılığı pozitiftir, bu yüzden eşitlik yoktur.
:::

$q^*$ dağılımı, yuvarlama olmadan, @sec:lziv-opening kısmındaki birinci yöntemin dağılımıdır. $\log (n + 1)$ sınırı çoğu kelime için fazla büyüktür. $n = 1000$ ve $k = 100$ için pişmanlık 5.39 bittir, oysa $\log 1001 = 9.97$'dir. $k$ tane bir içeren kelimelerin sayısı $2^{n h(k/n)}$'den çok daha küçüktür ve bu, bedelin bir kısmını geri öder. @exr:lziv-round aynı bedeli başka bir yolla bulur: $\frac kn$'nin yuvarlanmış bir değerini gönderir.

$m$ harfli bir alfabe için aynı yöntem, biri dışında her harfin sayımını gönderir. Pişmanlığı en çok $(m - 1) \log (n + 1)$'dir. Kısım 4.5 bu fikri, oranı sabit bir kelimeler kümesi için kullandı (@thm:aepr-universal). Burada uzunluk metne uyabilir.

## Evrensel kodlar

Bir kaynaklar sınıfı için, harf başına fazladan maliyetin yok olmasını isteriz.

::: definition def:lziv-universal (Evrensel kod) {lean="none: not in Mathlib"}
$\mathcal{S}$, sonlu $\mathcal{X}$ alfabeli durağan kaynakların bir kümesi olsun. Her $n \ge 1$ için $\mathcal{X}^n$'deki kelimelerin, uzunlukları $\ell_n(x^n)$ olan, tek türlü çözülebilen bir kodu olsun. Entropi oranı $\overline H$ ile gösterilmek üzere $\mathcal{S}$'deki her kaynak için aşağıdaki geçerliyse bu kod dizisine $\mathcal{S}$ için bir **evrensel kod** (universal code) denir:
$$ \frac1n \, \mathbb{E} \, \ell_n(X^n) \to \overline H \qquad (n \to \infty) . $$ {#eq:lziv-universal}
:::

Kodlar kaynağa bağlı olmamalıdır. @thm:srcd-entropy-bound ve @thm:aepr-rate-exists gereğince sol taraf her kod için en az $\frac1n H(X^n) \ge \overline H$'dir. Demek ki tanım, sınıfın bütün kaynakları için aynı anda, mümkün olan en iyi limiti ister. Hız kaynaktan kaynağa değişebilir.

::: example ex:lziv-universal-coins (Bütün madenî paralar)
@prop:lziv-two-part içindeki $q^*$ dağılımı için aritmetik kodu alın. Bir $\theta$ parası için ortalama uzunluk $n h(\theta) + D(p_\theta \,\Vert\, q^*) + 2$'den küçüktür ve @eq:lziv-red-reg gereğince bu en çok $n h(\theta) + \log(n + 1) + 2$'dir. $n$'ye bölün. Limit $h(\theta)$'dır, bu yüzden bu kod bütün madenî paralar için evrenseldir. Burada hız hepsi için aynıdır.

Bütün durağan kaynaklar için evrensel değildir. Hilesiz bir biti sonsuza kadar tekrarlayan kaynağın oranı 0'dır ve kod onun için iyidir, çünkü $00 \ldots 0$ ve $11 \ldots 1$ kelimeleri $\log (n + 1)$ bit tutar. Ama eşit olasılıklarla $0101 \ldots$ ya da $1010 \ldots$ veren, sırayla değişen kaynağı alın. Onun oranı da 0'dır ve bitlerinin yarısı 1'dir. Kod yalnızca sayımı görür ve harf başına yaklaşık 1 bit öder.
:::

::: pitfall pit:lziv-one-text (Bir metin için bir kod)
“Bu kod benim metnim için 5 bit gerektirir.” sözü az şey söyler. Her bir metin için, ona 0 kelimesini veren bir kod vardır. Pişmanlık $q$'yu bir $\mathcal{P}$ sınıfıyla karşılaştırır ve $q$ dağılımı metin görülmeden önce seçilir.
:::

::: check chk:lziv-redundancy
1. $n = 2$ ve $k = 1$ olan bir kelime için $q^*$'ın pişmanlığını hesaplayın.
2. $\mathcal{P}$ yalnızca $\{0, 1\}^n$ üzerindeki düzgün dağılımı içersin. Hangi $q$ dağılımının en büyük pişmanlığı en küçüktür?
3. Bir $\mathcal{P}$ kümesi $M$ dağılım içeriyor. $q$ bunların, her birinin ağırlığı $\frac1M$ olan ortalaması olsun. $q$'nun pişmanlığının en çok $\log M$ olduğunu gösterin.
:::

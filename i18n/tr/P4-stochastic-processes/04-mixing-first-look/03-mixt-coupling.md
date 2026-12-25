---
title: "İki kopyanın bağlaşımı"
source: content/P4-stochastic-processes/04-mixing-first-look/03-mixt-coupling.md
source_hash: "ffa6571c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki dağılımın bir [[coupling|bağlaşımı]] onları aynı olasılık uzayına koyar (@def:coupling). Burada bütün yolları bağlaşıma sokuyoruz. Zincirin $x$ ve $y$'den bir bağlaşımı, aynı olasılık uzayında bir $(X_t, Y_t)$ süreç ikilisidir. İkisi de matrisi $P$ olan zincirlerdir; $(X_t)$ $x$'ten, $(Y_t)$ $y$'den başlar. İkisi birbirine herhangi bir biçimde bağlı olabilir.
$$ T_{x, y} = \min \{ t \ge 0 : X_s = Y_s \text{ şu değerlerin hepsi için: } s \ge t \} $$
ondan itibaren uyuştukları an olsun; bu, iki kopyanın ondan itibaren hep uyuştuğu andır. Böyle bir an yoksa $T_{x, y} = \infty$'dur.

::: theorem thm:mixt-coupling-bound (Bağlaşım sınırı) {lean="none: this library has the coupling inequality for two laws, but not the coupling of the chain"}
Her $x, y$ durum çifti için zincirin $x$ ve $y$'den bir bağlaşımının olduğunu varsayın. O zaman
$$ d(t) \le \bar d(t) \le \max_{x, y \in S} \mathbb{P}(T_{x, y} > t) . $$
:::

::: proof
$(X_t, Y_t)$ ikilisi, $P^t(x, \cdot)$ ve $P^t(y, \cdot)$ dağılımlarının bir bağlaşımıdır. P1'deki bağlaşım eşitsizliği (@lem:coupling-inequality) $d_{TV}(P^t(x, \cdot), P^t(y, \cdot)) \le \mathbb{P}(X_t \ne Y_t)$ verir. $X_t \ne Y_t$ ise $T_{x, y} > t$'dir. $x$ ve $y$ üzerinden maksimumu alın ve $d(t) \le \bar d(t)$'yi kullanın.
:::

Bir bağlaşım çoğunlukla adım adım kurulur: bir kural ikiliyi hareket ettirir ve ikisinden her biri, ona tek başına bakarsak, $P$ ile hareket eder. Kural, iki yürüyüşü buluştuktan sonra birlikte hareket ettirebilir. O zaman $T_{x, y}$, $X_t = Y_t$ olan ilk andır. Teorem, bir matrisin incelenmesini bir kuralın tasarımına çevirir ve iyi bir kural iki kopyayı hızla buluşturur.

## Döngü

::: proposition prop:mixt-cycle (Döngü üzerindeki tembel yürüyüş) {lean="none: the lower and upper bounds for the cycle need the coupling time of two walks, which is not in Lean yet"}
$n \ge 3$ olsun. $\mathbb{Z}_n$ üzerindeki tembel yürüyüş için her $t \ge 1$'de $d(t) \le \frac{n^2}{4t}$'dir ve dolayısıyla $t_{\mathrm{mix}}(\frac14) \le n^2$'dir. $n \ge 5$ için ayrıca $t_{\mathrm{mix}}(\frac14) > \frac{n^2}{64}$'tür.
:::

::: proof
Plan: bağlaşımda her adımda yürüyüşlerden yalnız biri hareket eder (@fig:mixt-cycle-coupling), dolayısıyla farkları basit bir rastgele yürüyüştür. Alt sınır için yürüyüşün uzağa gitmiş olamayacağını gösteririz.

*Üst sınır.* Yürüyüşler farklı durumlarda olsun. Hilesiz bir madenî para hareket eden yürüyüşü, ikinci bir hilesiz madenî para onun yönünü seçer. Öteki yürüyüş yerinde kalır. Her yürüyüş $\frac12$ olasılıkla hareket eder ve o zaman her yöne $\frac12$ olasılıkla gider, dolayısıyla her biri tembel bir yürüyüştür. İlk buluşmadan sonra birlikte hareket ederler.

$k \in \{1, \ldots, n - 1\}$, $x$'ten $y$'ye, pozitif yönde sayılan uzaklık olsun. İki yürüyüşün $D_t$ farkı her adımda, her biri $\frac12$ olasılıkla, $+1$ ya da $-1$ değişir ve yürüyüşler bu fark $0$'a ya da $n$'ye ulaştığında buluşur. Demek ki $T_{x, y}$, uçları $0$ ve $n$ olan, $k$'den başlayan adil kumarbaz oyununun uzunluğudur. Ortalaması $k(n - k) \le \frac{n^2}{4}$'tür (@prop:gamblers-ruin). Markov eşitsizliği $\mathbb{P}(T_{x, y} > t) \le \frac{n^2}{4t}$ verir ve @thm:mixt-coupling-bound uygulanır. $t = n^2$ için sınır $\frac14$'tür.

*Alt sınır.* $\mathbb{Z}$ üzerinde $0$'dan başlayan tembel bir $S_t$ yürüyüşüyle $X_t = S_t \bmod n$ yazın. Adımlarının ortalaması $0$, varyansı $\frac12$'dir, dolayısıyla $\operatorname{Var}(S_t) = \frac t2$'dir. $A$, $|y| < \frac n4$ olan $y \bmod n$ durumlarının kümesi olsun. $r = 0, 1, 2, 3$ için $n = 4m + r$ hâllerinin kontrolü, $A$'nın en çok $\frac{n + 1}{2}$ elemanı olduğunu gösterir. $X_t \notin A$ ise $|S_t| \ge \frac n4$'tür ve Chebyshev eşitsizliği gereğince
$$ \mathbb{P}_0(X_t \notin A) \le \frac{t/2}{(n/4)^2} = \frac{8t}{n^2} . $$
Demek ki $t \le \frac{n^2}{64}$ için şunu elde ederiz:
$$ d(t) \ge P^t(0, A) - \pi(A) \ge 1 - \frac{8t}{n^2} - \frac{n + 1}{2n} \ge \frac38 - \frac{1}{2n} . $$
Bu, $n \ge 5$ için $\frac14$'ten büyüktür.
:::

Demek ki döngünün karışma zamanı $n^2$ mertebesindedir. Nedeni iki yarıda da görülür: rastgele bir yürüyüş $r$ uzaklığını gitmek için yaklaşık $r^2$ adıma ihtiyaç duyar. $n = 20$ için önerme $6.25 < t_{\mathrm{mix}}(\frac14) \le 400$ verir, gerçek değer ise 38 idi. $n = 10, 20, 40, 80$ için program 10, 38, 152 ve 608 bulur, dolayısıyla $n^2$'ye oran $0.095$'e yakındır. İspatın sabitleri kötüdür, ama mertebe doğrudur.

::: figure fig:mixt-cycle-coupling {fig=p4-mixt-cycle-coupling width=1.0 panels=2}
İspattaki bağlaşım, $n = 20$ için, $0$ ve $10$ durumlarından başlatılan bir simülasyonla. (a)'da her seferinde yürüyüşlerden biri hareket eder; 116 adımdan sonra buluşurlar ve birlikte devam ederler. (b)'de $D_t$ farkı, $0$'da ya da $20$'de duran basit bir rastgele yürüyüştür. Ortalama süresi $10 \cdot 10 = 100$'dür.
:::

## Hiperküp

$\{0, 1\}^n$ hiperküpü üzerindeki tembel yürüyüş $\frac12$ olasılıkla yerinde kalır, aksi hâlde $n$ koordinattan düzgün olarak seçilen birini tersine çevirir. Aynı şeyi söylemenin daha iyi bir yolu vardır:

> Bir koordinatı düzgün olarak seçin ve değerinin yerine hilesiz rastgele bir bit koyun.

Yeni bit eskisinden $\frac12$ olasılıkla farklıdır, dolayısıyla her komşuya $\frac{1}{2n}$ olasılıkla ulaşılır. Durağan dağılım $2^n$ durum üzerinde düzgündür.

::: proposition prop:mixt-hypercube (Hiperküp üzerindeki tembel yürüyüş) {lean="none: the proof needs a coupling of the walk on the hypercube with the coupon collector time, which is not in Lean yet"}
$\{0, 1\}^n$ üzerindeki tembel yürüyüş ve $t \ge 0$ için
$$ d(t) \le n \Big( 1 - \frac1n \Big)^t \le n e^{-t/n} . $$
Demek ki $t_{\mathrm{mix}}(\varepsilon) \le \lceil n \log n + n \log \frac1\varepsilon \rceil$'dur.
:::

::: proof
$x$ ve $y$'den başlayan yürüyüşleri aynı seçimlerle bağlaşıma sokun: her adımda ikisi de aynı koordinatı seçer ve oraya aynı rastgele biti koyar. Her biri tembel bir yürüyüştür. Bir koordinat bir kez seçildikten sonra iki yürüyüş onda sonsuza dek uyuşur. $\tau$, $n$ koordinatın hepsinin seçilmiş olduğu ilk an olsun. O zaman $T_{x, y} \le \tau$'dur. Verilen bir koordinatın $t$ adımda seçilmemiş olması olasılığı $(1 - \frac1n)^t$'dir. Birleşim sınırı (@thm:union-bound) gereğince $\mathbb{P}(\tau > t) \le n (1 - \frac1n)^t \le n e^{-t/n}$'dir. Bu, $t \ge n \log n + n \log \frac1\varepsilon$ için en çok $\varepsilon$'dur.
:::

$\tau$ zamanı, kuponları koordinatlar olan, D1'deki kupon toplayıcının zamanıdır (@fig:mixt-hypercube). Ortalaması $n (1 + \frac12 + \cdots + \frac1n)$'dir (@prop:coupon-collector), yani yaklaşık $n \log n$'dir. $n = 20$ için sınır, yaklaşık bir milyon durumu olan bir zincirde, $t_{\mathrm{mix}}(\frac14) \le 88$'dir. Durumdaki 1'lerin sayısından hesaplanan gerçek değer 39'dur. $0$ başlangıcından $X_t$'nin dağılımı yalnızca bu sayıya bağlıdır, dolayısıyla $\{0, \ldots, n\}$ üzerinde bir zincir yeter.

::: figure fig:mixt-hypercube {fig=p4-mixt-hypercube width=1.0}
$\{0, 1\}^8$ üzerinde $0$ durumundan başlayan tembel bir yürüyüşün simülasyonu. Sütunlar anlardır. Her adımda çerçeveli koordinat hilesiz bir bit alır. Boyalı koordinatlar en az bir kez seçilmiştir. $\tau = 20$ anında sonuncusu seçilir ve o zaman durum, 8 hilesiz bitin bir listesidir.
:::

::: pitfall pit:mixt-coupling-upper (Yavaş bir bağlaşım yavaş karışmayı ispatlamaz)
Teorem $d(t)$'yi üstten sınırlar. İki kopya geç buluşuyorsa zincir yavaş ya da kural kötü olabilir. $\{0, 1\}^{20}$ üzerindeki yürüyüşün, düzgün dağılımlı başlangıçlardan başlayan iki bağımsız kopyasını alın. Her anda $2^{-20}$ olasılıkla uyuşurlar, dolayısıyla birleşim sınırı gereğince 500000 anından önce buluşmuş olmalarının olasılığı $\frac12$'den küçüktür. Ama zincir 39 adımda karışır. Bir alt sınır, döngüdeki $A$ kümesi gibi, zincirin ulaşmış olamayacağı bir olay gerektirir.
:::

::: check chk:mixt-coupling
1. Yürüyüşler yeniden ayrılabiliyorsa, $X_t = Y_t$'nin tek bir $t$ anında sağlanması teorem için yeter mi?
2. Hiperküp üzerindeki bağlaşımda yürüyüşler $m$ koordinatta farklı olan $x$ ve $y$'den başlıyor. $\mathbb{P}(T_{x, y} > t)$ için sınırı iyileştirin.
3. $\{0, 1\}^{100}$ üzerinde $d(t) \le 0.01$ için kaç adım yeter?
:::

---
title: Markov zincirleri ve Metropolis algoritması
source: content/P1-probability/13-simulation/07-sim-metropolis.md
source_hash: "5e3fd108"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki örnekleyiciler bağımsız örnekler üretir. Pek çok dağılım için bu çok zordur. Örnekler arasında, bir gazdaki bin atomun konumlarının dağılımı ve veri verildiğinde bir modelin parametrelerinin dağılımı sayılabilir. Bunların her birinin, bir program tarafından bir sabite kadar hesaplanabilen bir yoğunluğu vardır. Uzayın boyutu yüksektir ve reddetme için iyi bir zarfı kimse bilmez. 1953'te Nicholas Metropolis, Arianna Rosenbluth, Marshall Rosenbluth, Augusta Teller ve Edward Teller, ilk bilgisayarlardan birinde bu engeli aşmanın bir yolunu buldu [@metropolis1953]. Bağımsızlıktan vazgeçin. Durağan dağılımı hedef dağılım olan bir Markov zinciri kurun ve onu çalıştırın. Gerisini Bölüm 12'nin ergodik teoremi yapar.

## Bir zinciri simüle etmek

@alg:markov-simulate, verilen bir geçiş matrisine sahip bir Markov zincirini simüle eder: her adımda bir sonraki durumu, @sec:sim-discrete kısmındaki tablo yöntemiyle, şimdiki durumun satırından çeker. Durağan dağılımı $\pi$ olan, sonlu bir küme üzerinde indirgenemez bir zincir için ergodik teorem (@thm:markov-ergodic) her $f$ fonksiyonu için şunu söyler:
$$ \frac1n \sum_{t=0}^{n-1} f(X_t) \to \sum_{i} \pi(i) f(i) \quad \text{1 olasılıkla} . $$
Yani zincirin yolu, $\pi$'den örneklerin bir kaynağıdır. Zincir aynı zamanda aperiyodik ise $X_n$'nin dağılımı $\pi$'ye yakınsar (@thm:markov-convergence) ve yolun geç bir durumu, $\pi$'den bir örneğe yakındır.

Soru, verilen bir durağan dağılıma sahip bir zincirin nasıl kurulacağıdır. Yanıtı ayrıntılı denge verir: her $i, j$ için $\pi(i) P(i, j) = \pi(j) P(j, i)$ olan bir $\pi$ dağılımı, $P$ için durağandır (@prop:detailed-balance-stationary).

## Metropolis zinciri

$S$ sonlu bir küme, $\pi$ da her $i$ için $\pi(i) > 0$ olan, $S$ üzerinde bir dağılım olsun. $Q$, $S$ üzerinde simetrik bir geçiş matrisi olsun: $Q(i, j) = Q(j, i)$. $Q$'ya öneri denir. Rastgele bir komşuya adım atmak gibi basit bir hareket biçimidir ve $\pi$ hakkında hiçbir şey bilmez.

::: algorithm alg:metropolis (Metropolis algoritması)
Girdi: bir sabit çarpana kadar bilinen, $S$ üzerinde bir $\pi$ dağılımı, simetrik bir $Q$ önerisi, bir $x_0$ başlangıcı ve $n$ adım sayısı. Çıktı: bir $x_0, x_1, \dots, x_n$ yolu.

1. $t = 1, 2, \dots, n$ için:
2. | $i = x_{t-1}$ olsun. $Q(i, \cdot)$ satırından bir $j$ önerisi çekin.
3. | $[0, 1)$ üzerinde düzgün bir $V$ çekin. $V \, \pi(i) < \pi(j)$ ise kabul edin: $x_t = j$.
4. | Aksi hâlde reddedin: $x_t = i$.
5. $x_0, x_1, \dots, x_n$ yolunu döndürün.
:::

Adım 3, $\min\big(1, \pi(j) / \pi(i)\big)$ olasılığıyla kabul eder. Daha olası bir duruma doğru yapılan hareket her zaman kabul edilir. Aşağı doğru yapılan hareket, iki olasılığın oranıyla kabul edilir. Algoritma yalnızca $\pi$ değerlerinin oranlarını kullanır, bu yüzden $\pi$'nin sabit çarpanı sadeleşir. Yöntemi yararlı kılan özellik budur: çok büyük bir küme üzerindeki bir dağılımın sabiti, bütün küme üzerinden alınan bir toplamdır ve kimse onu hesaplayamaz.

::: theorem thm:metropolis-stationary (Metropolis zincirinin durağan dağılımı π'dir)
@alg:metropolis algoritmasının yolu, geçiş matrisi şu olan bir Markov zinciridir:
$$ P(i, j) = Q(i, j) \min\Big( 1, \frac{\pi(j)}{\pi(i)} \Big) \quad (j \ne i) , \qquad P(i, i) = 1 - \sum_{j \ne i} P(i, j) . $$
$\pi$ dağılımı $P$ için ayrıntılı dengeyi sağlar, bu yüzden durağandır. $Q$ indirgenemez ise $P$ indirgenemezdir ve yol boyunca alınan ortalamalar, $\pi$ altındaki ortalamalara yakınsar. Ayrıca bir $i$ için $P(i, i) > 0$ ise $x_n$'nin dağılımı $\pi$'ye yakınsar.
:::

::: proof
Her adım yalnızca şimdiki durumu ve yeni bağımsız çekimleri kullanır, bu yüzden yol, @alg:markov-simulate algoritmasındaki gibi bir Markov zinciridir. $i$ durumundan bir sonraki durum, öneri $j$ olduğunda ve adım 3 kabul ettiğinde $j \ne i$ olur. Bu iki olayın olasılıkları $Q(i, j)$ ve $\min(1, \pi(j) / \pi(i))$'dir ve ikinci çekim birinciden bağımsızdır. Bu, $j \ne i$ için $P(i, j)$'yi verir. Diğer bütün durumlar zinciri $i$'de bırakır ve $P(i, i)$ satırın geri kalanıdır. Negatif değildir, çünkü $P(i, j) \le Q(i, j)$ ve $Q$'nun satırının toplamı 1'dir.

Ayrıntılı denge için $i \ne j$ alın. $Q$'nun ve minimumun simetrisi gereğince şu eşitlik vardır:
$$ \pi(i) P(i, j) = Q(i, j) \min\big( \pi(i), \pi(j) \big) = Q(j, i) \min\big( \pi(j), \pi(i) \big) = \pi(j) P(j, i) , $$
$i = j$ için iki taraf eşittir. Böylece @prop:detailed-balance-stationary gereğince $\pi$ durağandır.

$Q(i, j) > 0$ ise $P(i, j) > 0$ olur, çünkü $\pi(j) > 0$'dır. Yani $Q$ altında pozitif olasılıklı her yol, $P$ altında da pozitif olasılıklıdır ve $Q$ indirgenemez olduğunda $P$ da indirgenemezdir. Ergodik teorem (@thm:markov-ergodic) ortalamaların yakınsamasını verir. $P(i, i) > 0$ olan bir $i$ durumunun periyodu 1'dir, bu yüzden indirgenemez zincir aperiyodiktir (@prop:markov-period-class) ve @thm:markov-convergence dağılımın yakınsamasını verir.
:::

Adım 3 $\min\big(1, \pi(j) Q(j, i) / (\pi(i) Q(i, j))\big)$ olasılığıyla kabul ediyorsa, teorem simetrik olmayan bir öneriyle de geçerlidir. Bu, Keith Hastings'in (1970) Metropolis-Hastings algoritmasıdır [@hastings1970]; @exr:sim-hastings alıştırmasında bunu ispatlıyoruz.

## Gerçek doğru üzerinde bir zincir

Aynı algoritma, $\pi$ yerine bir $f$ yoğunluğuyla gerçek doğru üzerinde çalışır. $x$ durumundan $y = x + w (2V' - 1)$ önerin; bu, $[x - w, x + w]$ içinde düzgün bir noktadır. Bu öneri simetriktir: $x$ verildiğinde $y$'nin yoğunluğu $|y - x| \le w$ üzerinde $\frac1{2w}$'dir ve bu, $y$ verildiğinde $x$'in yoğunluğuyla aynıdır. $y$'yi $\min(1, f(y) / f(x))$ olasılığıyla kabul edin. @thm:metropolis-stationary teoreminin ispatını toplamlar yerine integrallerle yazmak, $f$'nin durağan olduğunu gösterir: $X_0$'ın yoğunluğu $f$ ise $X_1$'inki de $f$'dir. Bunu ispatsız kullanıyoruz.

::: example ex:sim-two-humps (Çözümlü bir örnek: iki tümseği olan bir yoğunluk)
$f(x) \propto e^{-(x - 2)^2/2} + e^{-(x + 2)^2/2}$ olsun; bu, $\mathcal N(-2, 1)$ ve $\mathcal N(2, 1)$ dağılımlarının eşit ağırlıklı karışımıdır. Ortalaması 0'dır ve $\mathbb{E}[X^2] = 1 + 4 = 5$'tir. Paketin testi, üç adım büyüklüğü $w$ için $x_0 = 0$'dan $2 \cdot 10^5$ adım çalıştırır ve ilk 1000 durumu atar.

| $w$ | kabul | ortalama | $\mathbb{E}[X^2]$ | $> 0$ oranı |
|---:|---:|---:|---:|---:|
| $0.5$ | $0.915$ | $0.145$ | $5.047$ | $0.533$ |
| $2.5$ | $0.649$ | $0.010$ | $5.009$ | $0.502$ |
| $20$ | $0.155$ | $-0.004$ | $4.993$ | $0.499$ |

$w = 0.5$ ile önerilerin neredeyse hepsi kabul edilir ama zincir yavaş ilerler. Yüzlerce adım boyunca tek bir tümsekte kalır ve uzun çalıştırma zamanının yüzde 53'ünü sağ tarafta geçirir. $0.145$ ortalaması, $2 \cdot 10^5$ örnek için 0'dan uzaktır. $w = 20$ ile önerilerin çoğu kuyruklarda çok uzağa düşer ve reddedilir, zincir de zamanının yüzde 85'inde yerinde durur. Ortadaki $w = 2.5$ adımı tümsekler arasında sık sık geçer ve $0.010$ ortalaması 0'a yakındır.
:::

@fig:metropolis-trace iki yolu ve uzun bir çalıştırmanın histogramını gösteriyor.

::: figure fig:metropolis-trace {fig=p1-metropolis-trace width=1}
$-2$ ve $2$'de iki tümseği olan yoğunluk için, $[x - w, x + w]$ üzerinde düzgün önerilerle Metropolis zinciri. (a) $w = 0.5$ ile ilk 2000 durum: zincir uzun süre bir tümseğin yakınında kalır. (b) $w = 2.5$ ile ilk 2000 durum: tümsekler arasında sık sık geçer. (c) $w = 2.5$ ile 1000 adımlık ısınmadan sonra $10^5$ durumun histogramı ve yoğunluk.
:::

## Bir zincir için hata çubukları

Bir zincirin durumları bağımlıdır, bu yüzden @def:monte-carlo-estimator tanımındaki $s_n / \sqrt n$ standart hatası, onların ortalaması için yanlıştır. Bölüm 12 zincirler için bir merkezî limit teoremi verdi; bu teoremde varyans, bütün $s$ gecikmeleri için $f(X_t)$ ile $f(X_{t+s})$ arasındaki korelasyonları içerir. Yavaş ilerleyen bir zincirde bu korelasyonlar pozitif ve büyüktür, gerçek hata da $s_n / \sqrt n$'nin kat kat üstündedir.

Basit bir çare, grup ortalamaları yöntemidir. $n$ uzunluğundaki yolu, uzunlukları $n / b$ olan $b$ gruba bölün; örneğin $b = 20$. Gruplar, zincirin durumunu unutması için gereken süreden çok daha uzunsa, ortalamaları neredeyse bağımsızdır. O zaman $b$ grup ortalamasının standart hatası, yani bu ortalamaların örneklem standart sapmasının $\sqrt b$'ye bölümü, dürüst bir hata çubuğudur. Paketin `BatchMeans` fonksiyonu bunu hesaplar.

@ex:sim-two-humps örneğindeki çalıştırmalar için, $s_n / \sqrt n$ ile bulunan saf standart hata her iki adım büyüklüğünde $0.0050$'dir. 20 grupla hata çubuğu $w = 2.5$ için $0.0250$, yani beş kat büyüktür; $w = 0.5$ için $0.0957$, yani on dokuz kat büyüktür. Böylece yavaş zincirin $0.145$ ortalaması, gerçek ortalama 0'a, kendi dürüst standart hatasının iki katından daha yakındır; saf hata çubuğu ise bunu açık bir başarısızlık sayardı. Yavaş zincirin grup ortalamaları iki tümsek arasında salınır ve hata çubuğu olması gerektiği gibi geniştir.

::: pitfall pit:sim-mcmc-no-mixing (Karışmamış bir zincir)
Bir zincir durulmuş gibi görünüp yine de yanlış olabilir. @ex:sim-two-humps örneğindeki tümsekleri $-4$ ve $4$'e taşıyın, $w = 0.5$ alın ve $x_0 = 4$'ten başlayın. Her biri $10^4$ adımlık 100 çalıştırmanın 88'i gerçek doğrunun sol yarısına hiç girmedi ve histogramları 4 civarında iyi bir normal dağılım gibi görünüyor. Böyle bir yolda diğer tümseği gösteren hiçbir şey yoktur. $w = 2.5$ ile 100 çalıştırmanın 99'u karşıya geçti. Farklı başlangıçlardan birkaç zincir çalıştırın, ortalamalarını karşılaştırın ve yüksek yoğunluklu bölgeler arasındaki boşlukları geçebilen öneriler seçin.
:::

::: check chk:sim-metropolis
1. $\pi(i) = 0.1$ ve $\pi(j) = 0.04$ olan @alg:metropolis algoritmasında, $i$'den $j$'ye önerilen bir hareketin kabul edilme olasılığı nedir? $j$'den $i$'ye yapılan hareketin olasılığı nedir?
2. Metropolis algoritması neden $\pi$'nin sabitine ihtiyaç duymaz?
3. Bir zincir önerilerinin yüzde 99'unu kabul ediyor. Bu iyi midir?
:::

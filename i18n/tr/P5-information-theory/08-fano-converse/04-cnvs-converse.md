---
title: Zayıf karşıt
source: content/P5-information-theory/08-fano-converse/04-cnvs-converse.md
source_hash: "00f740c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kod, bir mesajı o mesajın bir tahminine dönüştürür ve ikisi arasındaki tek bağ kanaldır. Kanal en çok $nC$ bit taşır. Fano eşitsizliği bunun hata için ne anlama geldiğini söyler.

::: theorem thm:cnvs-weak-converse (Zayıf karşıt) {lean="none: not in Mathlib"}
$W$, kapasitesi $C$ olan ayrık belleksiz bir kanal olsun. $M \ge 2$ olan ve oranı $R = \frac1n \log M$ olan her $(n, M)$ kodunun ortalama hatası en az şudur:
$$ 1 - \frac CR - \frac1{nR} . $$ {#eq:cnvs-weak-converse}
Bu, her kodlayıcı ve her çözücü için, çözücü ek rastgelelik kullansa da geçerlidir. Özel olarak, $C$'nin üstündeki hiçbir oran ulaşılabilir değildir.
:::

::: proof
$m$ mesajı $\{1, \ldots, M\}$ üzerinde düzgün dağılsın. $X^n = x^n(m)$, $Y^n$ çıktı ve $\hat m$ çözücünün cevabı olsun. $X^n$ verildiğinde çıktı mesaja bağlı değildir ve $\hat m$, $Y^n$'den elde edilir. Demek ki $m \to X^n \to Y^n$ ve $m \to Y^n \to \hat m$ Markov üçlüleridir. @thm:mutu-data-processing ve @thm:cpty-n-letters gereğince
$$ I(m; Y^n) \le I(X^n; Y^n) \le n C . $$ {#eq:cnvs-message-information}
Birinci adım, @sec:mutu-data-processing kısmının izin verdiği gibi, $m \to X^n \to Y^n$ üçlüsünü tersten okur. $\hat m \ne m$ olma olasılığı, kodun ortalama hatasıdır. @cor:cnvs-uniform-guess gereğince bu en az $1 - \frac{nC + 1}{\log M}$'dir ve $\log M = nR$'dir.

Şimdi $R > C$ olsun ve $R$'nin ulaşılabilir olduğunu varsayalım. Tanımdaki kodların oranları $R_n \ge R$'dir. En büyük hataları en az ortalama hataları kadardır, bunlar da en az $1 - \frac C{R_n} - \frac1{n R_n} \ge 1 - \frac CR - \frac1{nR}$'dir. Sağ tarafın limiti $1 - \frac CR > 0$'dır. Demek ki hatalar 0'a yakınsamaz.
:::

Bu sonuca **zayıf karşıt** (weak converse) denir. Hataların 0'a yakınsamadığını söyler, ama 1'e yakınsadığını söylemez. İspat kısadır, çünkü her adımın kendi teoremi vardır: tahmin için Fano eşitsizliği, kodlayıcı için veri işleme ve $n$ kullanım için Bölüm 7.

::: corollary cor:cnvs-bsc (İkili simetrik kanal) {lean="none: not in Mathlib"}
$0 \le \varepsilon \le 1$ olsun. Gürültüsü $\varepsilon$ olan ikili simetrik kanal için, $M \ge 2$ mesajlı, uzunluğu $n$ ve oranı $R$ olan her kodun ortalama hatası en az şudur:
$$ 1 - \frac{1 - h(\varepsilon)}R - \frac1{nR} . $$
:::

::: proof
Her girdi dağılımı için $I(X; Y) = H(Y) - h(\varepsilon) \le 1 - h(\varepsilon)$'dur; hilesiz bir $X$ biti için eşitlik geçerlidir, çünkü o zaman $Y$ de hilesizdir. Demek ki bu kanal için $C = 1 - h(\varepsilon)$'dur.
:::

D5'in (Kodlama Teorisi) birinci bölümü bu sınırı aynı sabitlerle ifade eder ve araçlar için bu cilde gönderme yapar. Böylece o bölümdeki boşluk şimdi kapanmıştır.

::: example ex:cnvs-bsc-numbers (0.1 gürültüsü için iki oran)
Burada $C = 0.531$'dir. $R = 0.6$ için hata en az $1 - \frac{0.531}{0.6} - \frac1{0.6 \, n}$'dir. $n = 1000$ için bu 0.1133'tür ve $n \to \infty$ iken 0.115'e yükselir. $R = 0.75$ için bu iki sayı 0.2907 ve 0.292'dir.

Kısa kodlarda durum başkadır. İki denetimli kod için $n = 5$ ve $R = 0.6$'dır. Orada sınır $-0.218$'dir, gerçek hata ise 0.213'tür. $R = 0.6$ için sınır yalnızca $n = 15$'ten itibaren pozitiftir.
:::

## Bitlerin hataları

Yanlış bir blokta bir ya da birçok yanlış bit olabilir. Resim gönderen bir müşteri, yanlış bitlerin payıyla ilgilenir. Mesaj, $k \ge 1$ bağımsız hilesiz bitten oluşan bir $S^k$ kelimesi olsun; yani $M = 2^k$ ve $R = \frac kn$. Çözücü $k$ bitlik bir $\hat S^k$ kelimesiyle cevap verir. Kodun *bit hatası*
$$ b = \frac1k \sum_{j=1}^k \mathbb{P}(\hat S_j \ne S_j) , $$ {#eq:cnvs-bit-error}
sayısıdır, yani yanlış bitlerin ortalama payıdır.

::: proposition prop:cnvs-bit-error (Bitler de yanlıştır) {lean="none: not in Mathlib"}
Yukarıdaki gibi $k = nR$ mesaj biti olan her kod için
$$ R \, \big( 1 - h(b) \big) \le C . $$ {#eq:cnvs-bit-bound}
Demek ki $R > C$ ise $b \ge b_0$'dır; burada $b_0$, 0 ile $\frac12$ arasında $h(b_0) = 1 - \frac CR$ olan sayıdır.
:::

::: proof
$b_j = \mathbb{P}(\hat S_j \ne S_j)$ olsun. @thm:entr-chain-rule teoreminin 3. maddesi ve @thm:entr-conditioning gereğince $H(S^k \mid Y^n) \le \sum_j H(S_j \mid Y^n)$'dir. İki harf için @thm:cnvs-fano gereğince her terim en çok $h(b_j)$'dir. $h$ fonksiyonu $[0, 1]$ üzerinde içbükeydir (@thm:entr-concave). Oradaki eşitsizliği, ortalamanın her yeni terimi için bir kez, $k - 1$ kez kullanır ve şunu elde ederiz:
$$ H(S^k \mid Y^n) \le \sum_{j=1}^k h(b_j) \le k \, h(b) . $$
Öteki yandan @eq:cnvs-message-information gereğince $H(S^k \mid Y^n) = k - I(S^k; Y^n) \ge k - nC$'dir. Birlikte $k (1 - h(b)) \le nC$ olur ve $n$'ye böleriz. $R > C$ ise $h(b) \ge 1 - \frac CR > 0$'dır. $h$ fonksiyonu 0 ile $\frac12$ arasında 0'dan 1'e artar, bu yüzden $b \ge b_0$ ya da $b > \frac12$'dir. İki durumda da $b \ge b_0$'dır.
:::

Sınır $n$'yi içermez. 0.1 gürültüsü ve $R = 0.6$ için $h(b) \ge 0.115$ ve $b \ge 0.0154$ elde ederiz. 600 bitlik bir mesajda ortalama olarak en az 9 yanlış bit vardır. $R = 0.75$ için sınır $b \ge 0.0513$'tür.

@fig:cnvs-weak iki sınırı da gösteriyor. Kapasitenin biraz üstünde bit hatası çok küçük olabilir. Bloklar için olan eğri 1 eğimiyle başlar. Bitler için olan eğri 0 eğimiyle başlar, çünkü $h$, 0'da sonsuz diktir. Eğimi sonra o kadar hızlı büyür ki resim yassı başlangıcı neredeyse hiç göstermez.

::: figure fig:cnvs-weak {fig=p5-cnvs-weak width=1.0}
$C$'nin katı olarak verilen orana göre, kapasitenin üstündeki alt sınırlar. Üst eğri, bloklar için olan sınırın $1 - \frac CR$ limitidir. Alt eğri, $h(b_0) = 1 - \frac CR$ olmak üzere, bitler için $b_0$ sınırıdır.
:::

Sınırlar ne kadar iyidir? Bölüm 9'un ispatladığı gibi, oranı $C$'nin biraz altında olan küçük hatalı kodların var olduğunu varsayalım. O zaman oranı $R > C$ olan bir gönderici, bitlerin $\frac CR$ kadarlık kısmını güvenle gönderebilir ve alıcı ötekiler için para atar. Bit hatası yaklaşık $\frac12 (1 - \frac CR)$'dir. $R = 0.6$ için bu 0.0575'tir, yani 0.0154 sınırının neredeyse dört katıdır.

::: check chk:cnvs-converse
1. $C = 0.5$ olan bir kanal için bir kodun oranı 0.8'dir. $n \to \infty$ iken ortalama hata için hangi sınır kalır?
2. Bir kanalın kapasitesi 0'dır. Zayıf karşıt, $M = 2$ olan bir kod ve $M = 1024$ olan bir kod hakkında ne söyler? $M$ mesaj için en iyi ortalama hata kesin olarak nedir?
3. İspat, kanalın belleksiz olduğunu nerede kullanır?
4. $R = 2C$ olan bir kodun bit hatası $b$'dir. $b \ge 0.11$ olduğunu gösterin.
:::

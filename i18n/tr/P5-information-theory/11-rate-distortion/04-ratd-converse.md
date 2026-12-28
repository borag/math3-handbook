---
title: Karşıt
source: content/P5-information-theory/11-rate-distortion/04-ratd-converse.md
source_hash: "c5451628"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar $R(D)$, tek harfli küçük bir problemin cevabıdır. Şimdi onu kodlara bağlıyoruz. Kelimeler için bir kodun, bir sayı gönderen bir kodlayıcısı ve bu sayıyı bir cevap kelimesine dönüştüren bir çözücüsü vardır.

::: definition def:ratd-code (Bozulmalı kod) {lean="none: not in Mathlib"}
*Bir kaynak için $(n, M)$ kodu*nun bir $f : \mathcal{X}^n \to \{1, \ldots, M\}$ kodlayıcısı ve bir $g : \{1, \ldots, M\} \to \hat{\mathcal{X}}^n$ çözücüsü vardır. $X^n$ kaynak kelimesi için cevap $\hat X^n = g(f(X^n))$'dir. *Oran* $\frac{\log M}n$, *ortalama bozulma* ise $\mathbb{E} \, d(X^n, \hat X^n)$'dir.
:::

Ortalama, kaynak kelimesi üzerinden, @eq:ratd-word-distortion gereğince $n$ yer üzerinden de alınır. Bir yer başka bir yerden, bir kelime başka bir kelimeden daha kötü olabilir.

Açılıştaki, 1000 bitin 500'ünü saklayan kod bir örnektir. İlk 500 yerinin bozulması 0, ötekilerin bozulması $\frac12$'dir. Kaynak için yerler üzerinden ortalama önemlidir ve bu $\frac14$'tür.

Karşıt, hiçbir kodun oranının $R(D)$'nin altına inemediğini söyler. Ana adımı herhangi iki rastgele kelime hakkındadır, bu yüzden onu bunlar için ifade ediyoruz.

::: lemma lem:ratd-words (Kelimeler toplamı gerektirir) {lean="none: not in Mathlib"}
$X_1, \ldots, X_n$ bağımsız ve dağılımları $p$ olsun; $\hat X^n$, $X^n$ ile herhangi bir ortak dağılımı olan rastgele bir cevap kelimesi olsun. $D' = \mathbb{E} \, d(X^n, \hat X^n)$ olsun. O zaman $D' \ge D_{\min}$'dir ve
$$ I(X^n; \hat X^n) \ge \sum_{i=1}^n I(X_i; \hat X_i) \ge n R(D') . $$ {#eq:ratd-words}
:::

::: proof
*Birinci eşitsizlik.* Zincir kuralı (@thm:entr-chain-rule) ve $X_i$'lerin bağımsızlığı gereğince
$$ I(X^n; \hat X^n) = H(X^n) - H(X^n \mid \hat X^n) = \sum_{i=1}^n \big( H(X_i) - H(X_i \mid X^{i-1}, \hat X^n) \big) . $$
Bir koşulun eksilmesi entropiyi azaltmaz (@thm:entr-conditioning), bu yüzden $H(X_i \mid X^{i-1}, \hat X^n) \le H(X_i \mid \hat X_i)$'dir. Toplamın her terimi en az $I(X_i; \hat X_i)$'dir.

*İkinci eşitsizlik.* $D_i = \mathbb{E} \, d(X_i, \hat X_i)$ olsun. $(X_i, \hat X_i)$ çifti, bozulması $D_i$ olan bir test kanalına aittir. Demek ki $D_i \ge D_{\min}$ ve $I(X_i; \hat X_i) \ge R(D_i)$'dir. $R$ fonksiyonu dışbükeydir (@thm:ratd-function) ve $D'$, $D_i$'lerin ortalamasıdır. Sonlu toplamlar için Jensen eşitsizliği (@prop:jensen-finite) $\frac1n \sum_i R(D_i) \ge R(D')$ verir.
:::

Bunu @thm:cpty-n-letters ile karşılaştırın. Belleksiz bir kanal için kelimeler en çok harflerin toplamını taşır. Belleksiz bir kaynak için kelimeler en az toplamı gerektirir.

::: theorem thm:ratd-converse (Bozulmalı kodlar için karşıt) {lean="none: not in Mathlib"}
Kaynak harfleri bağımsız ve dağılımları $p$ olsun. Her $n \ge 1$ için, ortalama bozulması en çok $D$ olan her $(n, M)$ kodu için $D \ge D_{\min}$'dir ve
$$ \frac{\log M}n \ge R(D) . $$ {#eq:ratd-converse}
Kodlayıcı ve çözücü, $X^n$'den bağımsız olan ve sonlu sayıda değer alan rastgele sayılar kullanıyorsa da aynısı geçerlidir.
:::

::: proof
Önce kodun rastgele sayıları olmadığını varsayalım. $\hat X^n$ cevap kelimesinin en çok $M$ değeri vardır. Demek ki @lem:ratd-words gereğince $\log M \ge H(\hat X^n) \ge I(X^n; \hat X^n) \ge n R(D')$'dür; burada $D' \le D$ ortalama bozulmadır. $R$ artmaz, bu yüzden $R(D') \ge R(D)$'dir.

$U$ rastgele sayılarıyla, her $u$ değeri rastgele sayısız bir kod verir. Ortalama bozulma, bu kodların $D'_u$ bozulmalarının ortalamasıdır. Demek ki en az bir $u$ için $D'_u \le D$'dir ve birinci kısım bu koda uygulanır.
:::

İspat, $R$'nin dışbükey olduğunu ve artmadığını kullanır. Sürekliliği kullanmaz. Teorem her $n$ uzunluğu için geçerlidir. Karşıt için uzun bir kelime gerekmez ve kısa bir kelime ondan kaçamaz.

::: example ex:ratd-thousand (Bin hilesiz bit)
1000 hilesiz biti 500 bite yerleştiren her kod için, hatalarının ortalama payı $D$ ise $1 - h(D) \le \frac12$'dir, demek ki $D \ge 0.11002$'dir. Bu, ortalama en az 110.02 hata demektir. @prop:ratd-random-table içindeki rastgele tabloların, bütün tablolar üzerinden ortalaması 111.72 hatadır. Demek ki en az bir tablonun en çok 111.72 hatası vardır ve en iyi kod bu iki sayının arasındadır.

Üç bitin bir bitte saklanması için karşıt $1 - h(D) \le \frac13$, yani $D \ge 0.1739$ verir. Çoğunluk kodunun payı 0.25'tir. Üç bit için hiçbir kod daha yakına gelmez: iki kelimelik bir tablonun ortalama uzaklığı en az $\frac68$'dir, çünkü sekiz kelimeden en çok ikisinin uzaklığı 0'dır.
:::

::: pitfall pit:ratd-mean (Yerler üzerinden bir ortalama)
$D$ sınırı, bütün yerlerin ve bütün kaynak kelimelerinin ortalaması içindir. $D = 0.1$ olan bir kodun, hatalarının payı 0.4 olan kelimeleri olabilir ve her zaman doğru olan yerleri olabilir. Her kelimenin payının en çok $D$ olması isteniyorsa kod ortalama koşulunu da sağlar ve karşıt yine geçerlidir.
:::

::: check chk:ratd-converse
1. Bir kod, hilesiz bir zarın 100 atışını 50 bitte saklıyor. Hataların olanaklı en küçük payını hangi denklem verir?
2. @lem:ratd-words ispatı, $X_i$ harflerinin bağımsız olmasını nerede kullanır? @eq:ratd-words içindeki birinci eşitsizliğin geçerli olmadığı iki bağımlı bit ve bir cevap bulun.
3. Bir kodun ortalama bozulması $D_{\max}$, oranı 0'dır. Bu karşıtla çelişir mi?
:::

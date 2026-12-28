---
title: Lempel-Ziv kodu entropi oranına ulaşır
source: content/P5-information-theory/06-universal-coding/06-lziv-optimal.md
source_hash: "93ff9be8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:lziv-parsing kısmındaki kod kaynak hakkında hiçbir şey bilmez. Şimdi onun, her bir metinde, harf başına 0'a yakınsayan bir kayıp farkıyla, sonlu bellekli her model kadar iyi olduğunu ispatlıyoruz. Ergodik kaynaklar için bu, entropi oranını verir.

## Aynı başlangıcı olan öbekler

$k \ge 0$ olsun ve $k$ harflik her $s$ bloğu için $Q(\cdot \mid s)$, $\mathcal{X}$ üzerinde bir dağılım olsun. Böyle bir aile, $k$ mertebeli bir modeldir. $n > k$ olan bir $x^n$ metni için maliyeti
$$ C_Q(x^n) = \sum_{i=k+1}^n \log \frac1{Q(x_i \mid x_{i-k} \ldots x_{i-1})} , $$ {#eq:lziv-model-cost}
olur; bir çarpan 0 ise değeri $\infty$'dur. İlk $k$ harf bedavadır.

Bir modeli bir öbek listesiyle nasıl karşılaştırabiliriz? Aynı uzunlukta ve aynı $s$ bloğundan sonra başlayan iki farklı öbek alın. Model altında bunlar $s$'nin iki farklı devamıdır. $s$'nin $\ell$ harfli bütün devamlarının olasılıklarının toplamı 1'dir. Demek ki birçok öbeğin uzunluğu ve önündeki blok aynıysa model hepsine büyük bir olasılık veremez.

Bir öbeğin durumu, ilk harfinden önceki $k$ harfin bloğudur. Yalnızca böyle bir bloğu olan ve yeni olan öbekleri sayarız. Demek ki ilk $k$ yerden birinde başlayan öbekleri ve eskiyse son öbeği dışarıda bırakırız. $\ell \ge 1$ ve bir $s$ bloğu için $c_{\ell, s}$, sayılan öbeklerden $\ell$ harfli ve durumu $s$ olanların sayısı olsun. @fig:lziv-states içinde $\ell = 2$, $s = 0$ çiftinin üç öbeği vardır.

::: figure fig:lziv-states {fig=p5-lziv-states width=1.0}
1011010100010'ın öbekleri ve $k = 1$ için durumları. Birinci öbeğin durumu yoktur. Öteki altı öbek dört gruba ayrılır. 11, 00 ve 10 öbeklerinin her birinin iki harfi vardır ve her biri bir 0'dan sonra başlar. Bir model bu üçüne birlikte en çok 1 olasılığını verir.
:::

::: lemma lem:lziv-ziv-inequality (Ziv eşitsizliği) {lean="none: not in Mathlib"}
Her $x^n$ metni ve $k < n$ mertebeli her $Q$ modeli için
$$ C_Q(x^n) \ge \sum_{\ell, s} c_{\ell, s} \log c_{\ell, s} , $$ {#eq:lziv-ziv}
eşitsizliği geçerlidir; burada toplam $c_{\ell, s} \ge 1$ olan çiftler üzerindendir.
:::

::: proof
Bir çarpan 0 ise sol taraf $\infty$'dur. Değilse @eq:lziv-model-cost içindeki bütün terimler en az 0'dır, bu yüzden yalnızca sayılan öbeklerdeki harflerin terimlerini tutabiliriz. Durumu $s$ olan bir $y = y_1 \ldots y_\ell$ öbeği için $Q(y \mid s)$, harflerinin çarpanlarının çarpımı olsun. $y_j$'den önceki harfler $s y_1 \ldots y_{j-1}$'dir, bu yüzden bu çarpım yalnızca $s$'ye ve $y$'ye bağlıdır. $\ell$ uzunluğundaki bütün $y$ kelimeleri üzerinden toplamı 1'dir: önce son harf üzerinden toplayın.

Sayılan öbekler farklı kelimelerdir. Demek ki sabit $\ell$ ve $s$ için $Q(y \mid s)$'nin grup üzerinden toplamı en çok 1'dir. Logaritma konkavdır. Grup üzerinden ortalama için Jensen eşitsizliği (@thm:jensen) şunu verir:
$$ \frac1{c_{\ell, s}} \sum_y \log Q(y \mid s) \le \log \Big( \frac1{c_{\ell, s}} \sum_y Q(y \mid s) \Big) \le \log \frac1{c_{\ell, s}} . $$
$-c_{\ell, s}$ ile çarpın ve bütün gruplar üzerinden toplayın.
:::

@fig:lziv-states için @eq:lziv-ziv eşitsizliğinin sağ tarafı $3 \log 3 = 4.75$'tir. Demek ki 1 mertebeli her model, birinin bu metin için yaptığı bir model bile, onun için en az 4.75 bit gerektirir. Kısa metinler için bu zayıf bir ifadedir. Uzun metinler için, gruplara ayırdıktan sonra $c \log c$'nin neredeyse tamamı hâlâ oradadır.

::: proposition prop:lziv-individual (Bir metin, bütün modeller) {lean="none: not in Mathlib"}
$m \ge 2$, $k \ge 0$ ve $n > \max(k, m^4)$ olsun. @lem:lziv-phrase-count içindeki $\delta_n$ sayısıyla $t_n = \frac{1 + \delta_n}{\log_m n}$ ve $t_n \le 1$ olsun. $c$ öbekli her $x^n$ metni ve $k$ mertebeli her $Q$ modeli için
$$ c \log c \le C_Q(x^n) + n \, \eta_k(n) , $$ {#eq:lziv-individual}
olur; burada
$$ \eta_k(n) = t_n \Big( \log \frac1{t_n} + \log e + k \log m \Big) + \frac{(k + 1)(\log n + \log e)}n . $$
eşitliği geçerlidir. Sabit $k$ için, $n \to \infty$ iken $\eta_k(n) \to 0$ olur.
:::

::: proof
$c'$ sayılan öbeklerin sayısı olsun. İlk $k$ yerde en çok $k$ öbek başlar ve en çok bir öbek eskidir. Demek ki $c - c' \le k + 1$'dir. $t \log t$ fonksiyonunun türevi $\log t + \log e$'dir, bu yüzden
$$ c \log c - c' \log c' \le (k + 1)(\log n + \log e) . $$ {#eq:lziv-few-lost}
olur. $c' = 0$ için $c \le k + 1$'dir ve bu, $0 \log 0 = 0$ ile geçerlidir. O zaman iddia ispatlanmıştır. Şimdi $c' \ge 1$ olsun.

Her birinin olasılığı $\frac1{c'}$ olmak üzere, sayılan öbeklerden birini rastgele seçin. $\Lambda$ uzunluğu, $S$ durumu olsun. $(\Lambda, S)$ çiftinin dağılımı $\frac{c_{\ell, s}}{c'}$'dür, bu yüzden
$$ \sum_{\ell, s} c_{\ell, s} \log c_{\ell, s} = c' \log c' - c' H(\Lambda, S) . $$
olur. En çok $m^k$ durum vardır. Demek ki @thm:entr-chain-rule ve @thm:entr-bounds gereğince $H(\Lambda, S) = H(\Lambda) + H(S \mid \Lambda) \le H(\Lambda) + k \log m$ olur.

Sayılan öbeklerin birlikte en çok $n$ harfi vardır, bu yüzden $\mu = \mathbb{E} \Lambda \le \frac n{c'}$'dür. $\mu > 1$ için $\Lambda$'yı $q(\ell) = \frac1\mu (1 - \frac1\mu)^{\ell - 1}$ geometrik dağılımıyla karşılaştırın. @lem:entr-gibbs gereğince
$$ H(\Lambda) \le \log \mu + (\mu - 1) \log \Big( 1 + \frac1{\mu - 1} \Big) \le \log \mu + \log e . $$
olur. $\mu = 1$ için $H(\Lambda) = 0$'dır. Demek ki @lem:lziv-ziv-inequality ile
$$ c' \log c' \le C_Q(x^n) + n \cdot \frac{c'}n \Big( \log \frac n{c'} + \log e + k \log m \Big) . $$
olur. $t \, (\log \frac1t + \log e + k \log m)$ fonksiyonunun türevi $0 < t \le 1$ için $\log \frac1t + k \log m \ge 0$'dır, bu yüzden orada azalmaz. @lem:lziv-phrase-count gereğince $\frac{c'}n \le t_n \le 1$'dir ve $\frac{c'}n$'nin yerine $t_n$ koyabiliriz. @eq:lziv-few-lost eşitsizliğini ekleyin. $t_n \to 0$ olduğundan $t_n \log \frac1{t_n} \to 0$ da olur.
:::

Bu, hiçbir rastlantı olmadan, her metin hakkında bir ifadedir. $k$ mertebeli en iyi modeli metni gördükten sonra seçin. Lempel-Ziv kodu yine de en çok $n \eta_k(n)$ bit ile @eq:lziv-length içindeki daha küçük terimler kadar fazlasını gerektirir. Bu anlamda her sonlu belleği öğrenir.

## Limit

::: theorem thm:lziv-optimal (Lempel-Ziv kodunun optimalliği) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$, alfabesi $m \ge 2$ harfli ve sonlu, entropi oranı $\overline H$ olan ergodik bir kaynak olsun. O zaman:

1. 1 olasılıkla $\limsup_{n \to \infty} \frac1n L(X^n) \le \overline H$ olur;
2. $\frac1n \, \mathbb{E} \, L(X^n) \to \overline H$ olur, yani Lempel-Ziv kodu bu alfabe üzerindeki ergodik kaynaklar için evrenseldir;
3. $\frac1n L(X^n) \to \overline H$ yakınsaması olasılıkta geçerlidir.
:::

İspatın dört adımı vardır.

- Kodu, @prop:lziv-individual ile, $k$ mertebeli en iyi modelle karşılaştırırız.
- Ergodik bir metindeki blokların sıklıkları, bu modelin harf başına $H(X_{k+1} \mid X^k)$ bit tuttuğunu gösterir.
- $k$'yi büyütürüz ve modelin maliyeti $\overline H$'ye düşer.
- Hiçbir kodun ortalaması $\overline H$'nin altında değildir. Neredeyse bütün metinler için bir üst sınır ve ortalama için bir alt sınır limiti verir.

::: proof
*En iyi model.* $k \ge 0$'ı sabitleyin. $\mathbb{P}(X^k = s) > 0$ olan her $s$ bloğu için $Q(a \mid s) = \mathbb{P}(X_{k+1} = a \mid X^k = s)$ olsun. Öteki bloklar için herhangi bir dağılım alın. $k + 1$ harfli bir $w = sa$ kelimesi için $N_w$, $w$'nin metinde başladığı $i \le n - k$ yerlerinin sayısı olsun. O zaman
$$ \frac1n C_Q(X^n) = \sum_w \frac{N_w}n \log \frac1{Q(a \mid s)} , $$
olur; burada toplam $N_w > 0$ olan $w$ kelimeleri üzerindendir. Olasılığı 0 olan bir kelime 1 olasılıkla hiçbir zaman gelmez, çünkü sayılabilir sayıda yer vardır. Öteki kelimeler için $Q(a \mid s) > 0$'dır ve @eq:aepr-ergodic gereğince 1 olasılıkla $\frac{N_w}n \to \mathbb{P}(X^{k+1} = w)$ olur. Demek ki 1 olasılıkla şu geçerlidir:
$$ \frac1n C_Q(X^n) \to \sum_{s, a} \mathbb{P}(X^{k+1} = sa) \log \frac1{Q(a \mid s)} = H(X_{k+1} \mid X^k) . $$

*Madde 1.* @eq:lziv-length, @prop:lziv-individual ve @lem:lziv-phrase-count gereğince, bütün büyük $n$'ler için
$$ \frac1n L(x^n) \le \frac{c \log c}n + \frac cn (1 + \lceil \log m \rceil) \le \frac1n C_Q(x^n) + \eta_k(n) + t_n (1 + \lceil \log m \rceil) . $$ {#eq:lziv-final}
olur. Son iki terim 0'a yakınsar. Demek ki 1 olasılıkla üst limit en çok $H(X_{k+1} \mid X^k)$'dir. Sayılabilir sayıda $k$ vardır, bu yüzden 1 olasılıkla bu, bütün $k$'ler için aynı anda geçerlidir. @thm:aepr-rate-exists gereğince bu sayılar $\overline H$'ye düşer.

*Madde 2.* $Y_n = \frac1n L(X^n)$ olsun. Sabit $n$ için kod bir önek kodudur. Demek ki @thm:srcd-entropy-bound ve @thm:aepr-rate-exists gereğince $\mathbb{E} \, Y_n \ge \frac1n H(X^n) \ge \overline H$ olur. @eq:lziv-worst ve @eq:lziv-length gereğince, bütün $n$'ler ve bütün metinler için aynı olan, $0 \le Y_n \le B$ koşulunu sağlayan bir $B$ sayısı vardır. $n \le m^4$ için burada $\frac{c \log c}n \le \log n \le 4 \log m$ kullanırız. $\varepsilon > 0$ olsun ve $D_n$, bir $j \ge n$ için $Y_j > \overline H + \varepsilon$ olması olayı olsun. Bu olaylar azalır ve madde 1 gereğince kesişimlerinin olasılığı 0'dır. Demek ki @thm:continuity-of-probability gereğince $\mathbb{P}(D_n) \to 0$ olur. $z^+ = \max(z, 0)$ yazın. O zaman
$$ \mathbb{E} (Y_n - \overline H)^+ \le \varepsilon + B \, \mathbb{P}(D_n) , $$
olur ve sağ taraf büyük $n$ için $2 \varepsilon$'un altındadır. Demek ki $\mathbb{E}(Y_n - \overline H)^+ \to 0$ olur. Bu, $\mathbb{E} \, Y_n \ge \overline H$ ile birlikte madde 2'yi verir.

*Madde 3.* Her $z$ sayısı için $\lvert z \rvert = 2 z^+ - z$'dir. $z = Y_n - \overline H$ ve $\mathbb{E} z \ge 0$ ile $\mathbb{E} \lvert Y_n - \overline H \rvert \le 2 \, \mathbb{E} (Y_n - \overline H)^+ \to 0$ elde ederiz. Markov eşitsizliği (@thm:markov-inequality) olasılıkta yakınsamayı verir.
:::

::: corollary cor:lziv-chains (Madenî paralar ve zincirler) {lean="none: not in Mathlib"}
Kaynağın aynı dağılımlı bağımsız harfleri olsun ya da kaynak durağan indirgenemez bir Markov zinciri olsun ve $m \ge 2$ harf bulunsun. O zaman 1 olasılıkla $\frac1n L(X^n) \to \overline H$ olur.
:::

::: proof
İki kaynak da ergodiktir (@prop:aepr-chains-ergodic), bu yüzden teoremin 1. maddesi üst sınırı verir. @thm:srcd-competitive teoreminin 2. maddesi gereğince, 1 olasılıkla, sonlu sayıda $n$ dışında bütün $n$'ler için $L(X^n) > \log \frac1{p(X^n)} - 2 \log n$ olur. @thm:aepr-iid ya da @thm:aepr-markov-aep gereğince sağ tarafın $n$'ye bölümü $\overline H$'ye yakınsar.
:::

Aynı akıl yürütme @thm:aepr-smb ile, her ergodik kaynak için 1 olasılıkla limiti verir. O teoremi ispatsız ifade ettik, bu yüzden bunu da yalnızca ifade ediyoruz. Akıl yürütmeyi tersine de çevirebiliriz. Madde 1 ve @thm:srcd-competitive, her ergodik kaynak için 1 olasılıkla $\limsup \frac1n \log \frac1{p(X^n)} \le \overline H$ olduğunu ispatlar. Bu, @thm:aepr-smb teoreminin bir yarısıdır ve onu metinleri bölen bir programdan elde ettik.

## Ne kadar hızlı

İspat sayılar verir ve bunlar iyi değildir. $k = 1$, $m = 2$ ve $n = 10^6$ için @eq:lziv-final içinde $\frac1n C_Q$'dan sonraki terimler harf başına 0.74 bittir. Buradaki kayıp $\frac{\log \log n}{\log n}$ büyüklüğündedir ve bu 0'a yavaş gider.

Kod bu sınırdan iyidir, ama o da yavaştır. @fig:lziv-rate, olasılığı 0.1 olan bir madenî paranın bir metnini ve @ex:aepr-chain içindeki, oranı 0.569 olan zincirin bir metnini gösteriyor. Zincir ve $n = 10^6$ için Lempel-Ziv kodu harf başına 0.676 bit gerektirir. Doğru mertebe olan $k = 1$ ile tahmin edici 0.569 gerektirir, $k = 3$ olanı da öyle. Bağlamsız tahmin edici 0.722'de kalır, çünkü belleği göremez.

::: figure fig:lziv-rate {fig=p5-lziv-rate panels=2 width=1.0}
Her uzunluktan birer metinde harf başına bitler. Noktalar: Lempel-Ziv kodu. Daireler: bağlamsız tahmin edici. Kareler: $k = 1$ olan tahmin edici. Kesikli çizgiler entropi oranlarıdır. Sol: olasılığı 0.1 olan bir madenî para. Sağ: Kısım 4.7'deki zincir. Orada bağlamsız tahmin edici çizginin çok üstünde kalır. Lempel-Ziv kodu kısa metinler için ondan kötü, $10^5$ harften başlayarak ondan iyidir.
:::

::: remark rem:lziv-choice (Hangi kodu almalı)
Kaynağınızı içeren küçük bir sınıf biliyorsanız bağlamlı bir tahmin edici ve aritmetik kodlayıcıyı kullanın. Kaybı her bilinmeyen sayı için yaklaşık $\frac{\log n}{2n}$'dir ve bu, öbeklerin kaybından çok daha azdır. Hiçbir şey bilmiyorsanız Lempel-Ziv kodu güvenlidir: limitte bütün ergodik kaynaklar için doğrudur ve her harf için birkaç adım atar.
:::

Durağan ama ergodik olmayan bir kaynak için limitin $\overline H$ sayısı olması gerekmez. Başta iki madenî paradan birini seçip sonra onu bırakmayan kaynak buna bir örnektir (@ex:aepr-mixture). Her metinde kod, seçilen paranın entropisine ulaşır. İki para üzerinden ortalama $\overline H$'dir, bu yüzden kod bu kaynak için de evrenseldir.

::: check chk:lziv-optimal
1. 1011010100010 metni ve $k = 0$ için @eq:lziv-ziv eşitsizliğinin sağ tarafını hesaplayın.
2. @thm:lziv-optimal teoreminin ispatı, kaynağın ergodik olmasını nerede kullanır?
3. $n$ sıfırdan oluşan bir metnin kodu yaklaşık $\sqrt{2n} \log \sqrt{2n}$ bit gerektirir. 0 mertebeli hangi modelin bu metindeki maliyeti 0'dır ve @prop:lziv-individual bu konuda ne der?
:::

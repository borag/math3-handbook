---
title: Güç sınırlı kodlama teoremi
source: content/P5-information-theory/10-gaussian-channel/05-gchn-coding.md
source_hash: "57405810"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$C$ neden sınır olmalıdır? Yuvarların bir resmi ilk cevabı verir. Bir $x^n$ kelimesi gönderin. Gürültünün kareler ortalaması $N$'ye yakındır, bu yüzden çıktı, $x^n$ çevresinde yarıçapı $\sqrt{nN}$ olan bir kürenin yakınındadır. Kelimelerin gücü $P$'dir, bu yüzden bütün çıktılar yarıçapı $\sqrt{n(P + N)}$ olan bir yuvarın içinde ya da yakınındadır. Alıcının kelimeleri karıştırmaması isteniyorsa küçük yuvarlar neredeyse hiç örtüşmemelidir. $\mathbb{R}^n$'de yarıçapı $r$ olan bir yuvarın hacmi $c_n r^n$'dir. Demek ki küçük yuvarların sayısı yaklaşık şudur:
$$ \Big( \frac{\sqrt{n (P + N)}}{\sqrt{nN}} \Big)^n = \Big( 1 + \frac PN \Big)^{n/2} = 2^{nC} . $$ {#eq:gchn-spheres}

@fig:gchn-spheres bunu $n = 2$ için çiziyor. Resim bir ispat değildir. $2^{nC}$'den çok kelimenin sığmadığını düşündürür, ama bu kadar çok kelimenin bulunabildiğini göstermez. Şimdi bunu ispatlıyoruz.

::: figure fig:gchn-spheres {fig=p5-gchn-spheres width=0.7}
$n = 2$ için sayımın fikri. Büyük disk çıktıları içerir, küçük diskler tek tek kelimelerin olası çıktılarıdır. Alanların oranı küçük disklerin sayısını sınırlar. Yüksek boyutta gürültünün çoğu yuvarının kenarına yakındır.
:::

::: theorem thm:gchn-coding (Gauss kanalı için kodlama teoremi) {lean="none: not in Mathlib"}
$N > 0$, $P > 0$ ve $0 \le R < C = \frac12 \log(1 + \frac PN)$ olsun. Her $n \ge 1$ için $M_n \ge 2^{nR}$ olan ve her kelimesi $P$ güç kısıtını sağlayan öyle bir $(n, M_n)$ kodu vardır ki bu kodların en büyük hataları $n \to \infty$ için 0'a yakınsar.
:::

Plan dört satırdır. Normal girdinin yerine sonlu bir düzey kümesi koyarız, çünkü o zaman kod kitapları sonlu bir küme oluşturur. Merkezî limit teoremi, neredeyse hiçbir şey kaybetmeyen düzeyler verir. Sonra Bölüm 9'daki tek kullanım sınırı rastgele bir kod verir. Sonunda kötü kelimeleri ve gücü fazla olan kelimeleri atarız.

## Hilesiz işaretlerden düzeyler

$B_1, B_2, \ldots$ değerleri $1$ ve $-1$ olan bağımsız hilesiz işaretler olsun. $0 < \delta < P$ için şöyle olsun:
$$ X_k = \sqrt{P - \delta} \cdot \frac{B_1 + \cdots + B_k}{\sqrt k} . $$ {#eq:gchn-sign-sum}
Bu değişkenin $k + 1$ değeri vardır, ortalaması 0, kareler ortalaması $P - \delta$'dır.

::: lemma lem:gchn-levels (Sonlu düzey kümeleri neredeyse en iyidir) {lean="none: not in Mathlib"}
$q_k$, $X_k + Z$'nin yoğunluğu, $q$ da $\mathcal{N}(0, P - \delta + N)$'nin yoğunluğu olsun. O zaman $\mathbb{R}$ üzerinde düzgün olarak $q_k \to q$ olur ve
$$ I(X_k; X_k + Z) \to \frac12 \log \Big( 1 + \frac{P - \delta}N \Big) \qquad \text{şu limitte: } k \to \infty . $$ {#eq:gchn-levels-limit}
:::

::: proof
*Yoğunluklar.* $X$'in dağılımı $\mathcal{N}(0, P - \delta)$ olsun ve $F_k$ ile $F$, $X_k$ ile $X$'in dağılım fonksiyonları olsun. @thm:clt-mgf gereğince en büyük uzaklık $\varepsilon_k = \sup_t |F_k(t) - F(t)|$, 0'a yakınsar.

$y$'yi sabitleyin ve $g(x) = \varphi_N(y - x)$ olsun. Her $x$ için $g(x) = -\int_x^\infty g'(t) \, dt$'dir. $x$ yerine $X_k$ koyun ve $k + 1$ değeri üzerinden ortalama alın. $t$ yeri, $X_k \le t$ ise sayılır. Demek ki $\mathbb{E} g(X_k) = -\int g'(t) F_k(t) \, dt$ olur. $F'$, $X$'in yoğunluğu olduğundan aynı formül, kısmi integrasyonla, $X$ için de geçerlidir. @lem:gchn-output ve @ex:jd-normal-sum gereğince bu ortalamalar $q_k(y)$ ve $q(y)$'dir. Buradan
$$ |q_k(y) - q(y)| \le \varepsilon_k \int |g'(t)| \, dt = 2 \varepsilon_k \, \varphi_N(0) , $$ {#eq:gchn-uniform}
çünkü $g$ en büyük değeri olan $\varphi_N(0)$'a yükselir ve yeniden 0'a düşer. Sınır $y$'ye bağlı değildir.

*Entropiler.* $K = \varphi_N(0)$ olsun. @lem:gchn-output gereğince $0 < q_k \le K$ ve $0 < q \le K$'dir. Demek ki $q_k \log \frac K{q_k} \ge 0$'dır ve bu fonksiyonun integrali $h(q_k) + \log K$'dir. Her $L > 0$ için bu, en az $[-L, L]$ üzerindeki integral kadardır. $t \log \frac Kt$ fonksiyonu $[0, K]$ üzerinde süreklidir, dolayısıyla düzgün süreklidir. $q_k \to q$ düzgün yakınsaması ile şunu elde ederiz:
$$ \int_{-L}^L q_k \log \frac K{q_k} \, dy \to \int_{-L}^L q \log \frac Kq \, dy \qquad \text{şu limitte: } k \to \infty . $$
Büyük $L$ için sağ taraf $h(q) + \log K$'ye istediğimiz kadar yakındır. Demek ki her $\varepsilon > 0$ için, bütün büyük $k$'lerde $h(q_k) \ge h(q) - \varepsilon$ olur. $h(Z)$'yi çıkarırız. Öte yandan, $P$ yerine $P - \delta$ ile @thm:gchn-capacity-formula, $h(q_k) \le h(q)$ verir.
:::

Burada $h(q)$, yoğunluğu $q$ olan bir değişkenin entropisini gösterir. @fig:gchn-constellation bunun ne kadar hızlı olduğunu gösteriyor. $P - \delta = 4$ ve $N = 1$ için limit 1.1610'dur. $k = 1$, $4$ ve $16$ işaret için bilgi 0.9128, 1.1558 ve 1.1608'dir.

::: figure fig:gchn-constellation {fig=p5-gchn-constellation width=1.0 panels=3}
Düzeylerin kareler ortalaması 4 ve gürültü gücü 1 iken, $k = 1$, $4$ ve $16$ işaret için $X_k + Z$'nin yoğunluğu. Kesikli eğri, varyansı 5 olan normal yoğunluktur. Alttaki kısa çizgiler düzeylerdir.
:::

## İspat

::: proof (Kodlama teoremi)
*Seçimler.* $(0, P)$ içinde, $\frac12 \log(1 + \frac{P - \delta}N) > R$ olacak kadar küçük bir $\delta$ alın. @lem:gchn-levels gereğince $J = I(X_k; X_k + Z) > R$ olan bir $k$ vardır. $\varepsilon = \frac13 (J - R)$ olsun. $\delta$, $k$ ve $\varepsilon$ sayıları $n$'ye bağlı değildir. $p$, $X_k$'nin dağılımı ve $i(x; y) = \log \frac{\varphi_N(y - x)}{q_k(y)}$ olsun.

*Rastgele kod.* $M = 2 \lceil 2^{nR} \rceil$ olsun. Her biri, dağılımı $p$ olan $n$ bağımsız harften oluşan $M$ bağımsız kelime çekin. Girdi alfabesi sonlu düzey kümesidir ve çıktının pozitif, sürekli $\varphi_N(y - x)$ yoğunluğu vardır. Demek ki @cor:ccth-real-output geçerlidir ve $\gamma = n \varepsilon$ alırız. Bu sonuç her kelime tablosu için öyle bir çözücü verir ki her $m$ mesajı için $\lambda_m$ hatasının tablolar üzerindeki ortalaması en çok şudur:
$$ a_n = \mathbb{P}\Big( \sum_{j=1}^n i(X_j; Y_j) \le \log M + n \varepsilon \Big) + 2^{-n \varepsilon} . $$ {#eq:gchn-random-code}
Burada $(X_j, Y_j)$ çiftleri bağımsızdır ve her birinin dağılımı $(X_k, X_k + Z)$'ninkidir.

*Birinci terim.* @eq:gchn-mean-divergence gereğince $i(X_j; Y_j)$ değişkeninin ortalaması $J$'dir. $v$ varyansı sonludur. Gerçekten $p(x) \varphi_N(y - x) \le q_k(y) \le \varphi_N(0)$'dır, bu yüzden $|i(x; y)|$ en çok $y$'ye göre 2. dereceden bir polinom kadardır. Ayrıca $\log M \le nR + 2$'dir. $n \ge \frac2\varepsilon$ için $\log M + n \varepsilon \le nR + 2n\varepsilon = nJ - n\varepsilon$ olur. Demek ki @thm:chebyshev-inequality gereğince birinci terim en çok $\frac v{n \varepsilon^2}$'dir ve $a_n \to 0$ olur.

*Güç.* Bir mesajın kelimesinin gücü $P$'nin üstündeyse bu mesajın hatasını 1 sayarız. Harflerinin kareleri bağımsızdır, ortalamaları $P - \delta$'dır ve sonlu bir $s$ varyansları vardır. Demek ki @thm:chebyshev-inequality gereğince karelerin toplamı en çok $\frac s{n \delta^2}$ olasılıkla $nP$'nin üstündedir. Bu yeni sayımla her mesajın ortalama hatası en çok $b_n = a_n + \frac s{n \delta^2}$'dir ve $b_n \to 0$ olur. Demek ki ortalama hatanın tablolar üzerindeki ortalaması da en çok $b_n$'dir. En az bir tablo bu ortalamadan daha kötü değildir. Onu tutarız.

*Daha iyi yarı.* Mesajların yarısından çoğunun yeni hatası $2 b_n$'nin üstünde olamaz, çünkü o zaman ortalama $b_n$'nin üstünde olurdu. Yeni hatası en çok $2 b_n$ olan $\lceil 2^{nR} \rceil$ mesajı $D_m$ kümeleriyle birlikte tutun. $2 b_n < 1$ için bunların kelimeleri güç kısıtını sağlar ve en büyük hata en çok $2 b_n$'dir. Sonlu sayıdaki öteki $n$ için güç kısıtını sağlayan herhangi bir kod alın, örneğin bütün kelimeleri 0'a eşit olan kodu.
:::

$M$'deki 2 çarpanı ve mesaj sayısının yuvarlanması $\log M$'ye en çok 2 ekler. Uzun kelimeler için bu $n\varepsilon$'dan azdır, demek ki orandan bir şey götürmez. Bölüm 9'daki gibi ispat iyi kodların var olduğunu gösterir, ama hızlı bir çözücü vermez.

::: example ex:gchn-thousand (Bin kullanım)
$N = 1$, $P = 1$ ve $n = 1000$ olsun, demek ki $C = \frac12$'dir. $1$ ve $-1$ düzeyleriyle 1000 harfli kelimelerde her kelimenin gücü tam olarak 1'dir ve güç sınırı yüzünden hiçbir şey kaybedilmez. Bilgi $J = 0.486$'dır (@ex:gchn-levels). Demek ki uzun kelimeler için bu iki düzey 0.486'nın altındaki her orana ulaşır; bu, $C$'nin $\%97$'sidir.
:::

::: check chk:gchn-coding
1. $n = 100$ ve $\frac PN = 3$ için @eq:gchn-spheres kaç küçük yuvara izin verir?
2. İspat harfleri neden $P$ değil de $P - \delta$ kareler ortalamasıyla çeker?
3. Harfler $\mathcal{N}(0, P - \delta)$ normal dağılımından çekilseydi hangi adım başarısız olurdu?
4. İspat, $X_k$ düzeylerinin $n$'ye bağlı olmadığını nerede kullanır?
:::

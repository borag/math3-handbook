---
title: Doğrusal kodlar yeterince iyidir
source: content/P5-information-theory/09-channel-coding/06-ccth-linear.md
source_hash: "848c278a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir tablo $n 2^{nR}$ bitlik bir bellek gerektirir. Doğrusal bir kod ise küçük bir matris gerektirir. Bu kısım, ikili simetrik kanal için, bütün kod kelimeleri tek bir matristen gelirse hiçbir şey kaybetmediğimizi gösterir.

Bir mesaj şimdi $k$ bitlik bir $u$ satırıdır, demek ki $M = 2^k$'dir. $G$, $k$ satırı ve $n$ sütunu olan, elemanları bit olan bir matris olsun. $u$'nun kod kelimesi $uG$'dir; bütün toplamlar 2 modülünde alınır. $uG$ kelimelerinin kümesi, *üreteç matrisi* $G$ olan bir *doğrusal kod*dur. $n$ bitlik sabit bir $v$ kelimesi için $uG + v$ kelimeleri kaydırılmış bir kod oluşturur.

$G$'nin satırları bağımsız değilse bir $u \ne 0$ için $uG = 0$ olur. O zaman her kod kelimesi en az iki mesaja aittir. Çözücü her çıktı için yalnızca bir mesaj söyleyebilir, bu yüzden ortalama başarı olasılığı en çok $\frac1M \sum_{y^n} \max_u W^n(y^n \mid uG)$'dir. Bu en çok, farklı kod kelimelerinin sayısının $\frac1M$ katıdır, dolayısıyla en çok $\frac12$'dir. Demek ki ortalama hatası $\frac12$'nin altında olan bir kodun matrisinin rankı $k$'dir.

::: lemma lem:ccth-linear-pairs (İki kelime bağımsızdır) {lean="none: not in Mathlib"}
$G$'nin ve $v$'nin bütün bitleri bağımsız ve hilesiz olsun. İki farklı $u$ ve $u'$ mesajı için $uG + v$ ve $u'G + v$ kelimeleri bağımsızdır ve her biri $\{0, 1\}^n$ üzerinde düzgün dağılır.
:::

::: proof
$w = u - u'$ olsun. Bir $w_j$ biti 1'dir. $wG$ kelimesi, $G$'nin $j$ satırı ile öteki bazı satırların bir toplamının toplamıdır. $j$ satırı düzgün dağılır ve öteki satırlardan bağımsızdır, bu yüzden $wG$ düzgün dağılır. $v$ kelimesi düzgün dağılır ve $G$'den bağımsızdır. Demek ki $(u'G + v, \, wG)$ düzgün dağılan bir kelime çiftidir: $G$ verildiğinde birinci kelime düzgün dağılır ve $wG$ yalnızca $G$'ye bağlıdır. Lemmanın birinci kelimesi bu ikisinin toplamıdır ve $(a, b) \mapsto (a + b, a)$, kelime çiftlerinin birebir ve örten bir dönüşümüdür. Demek ki lemmadaki iki kelime de düzgün dağılan bir çifttir.
:::

Kelimelerin herhangi üçü de bağımsızdır, çünkü 0 olmayan iki farklı fark bitler üzerinde doğrusal bağımsızdır. Dört kelimenin bağımsız olması gerekmez. $0$, $u$, $u'$ ve $u + u'$ mesajları için dört kelimenin toplamı 0'dır. Ama @thm:ccth-one-shot yalnızca çiftleri gerektirir.

::: theorem thm:ccth-linear (Doğrusal kodlar kapasiteye ulaşır) {lean="none: not in Mathlib"}
$0 < p < \frac12$ olmak üzere gürültüsü $p$ olan ikili simetrik kanalı alın. $0 < R < 1 - h(p)$ ve $k_n = \lceil nR \rceil$ olsun. Her $n \ge 1$ için $k_n$ satırlı ve $n$ sütunlu öyle bir $G_n$ üreteç matrisi vardır ki bu kodların, en iyi çözücülerle, en büyük hataları $n \to \infty$ için 0'a yakınsar. Büyük $n$ için $G_n$ matrisinin rankı $k_n$'dir.
:::

::: proof
*Kaydırılmış bir kod.* $\{0, 1\}$ üzerindeki düzgün dağılım en iyi bir girdi dağılımıdır, bu yüzden $S_n = i(X^n; Y^n)$ yoğunluğunun ortalaması $C = 1 - h(p)$ olmak üzere $nC$'dir ve varyansı $nV$'dir. $\kappa = C - R > 0$ olsun ve @cor:ccth-simple içinde $M = 2^{k_n}$ ile $\gamma = \frac{n \kappa}2$ kullanın. @lem:ccth-linear-pairs gereğince $uG + v$ kod kelimeleri düzgün dağılır ve ikişer ikişer bağımsızdır; @thm:ccth-one-shot ispatı da daha fazlasını gerektirmez. $k_n \le nR + 1$ olduğundan, ortalama hatanın $(G, v)$ üzerindeki ortalaması, $n \kappa > 2$ için, Chebyshev eşitsizliği gereğince en çok şudur:
$$ \mathbb{P}\Big( S_n \le nC - \frac{n \kappa}2 + 1 \Big) + 2^{-n \kappa / 2} \le \frac{nV}{(\frac{n \kappa}2 - 1)^2} + 2^{-n \kappa / 2} $$
Bu 0'a yakınsar. Her $n$ için ortalamadan daha kötü olmayan bir $(G_n, v_n)$ çifti seçin.

*Kaydırma olmadan.* $g$, kaydırılmış kodun çözücüsü olsun. Kanal, girdiye bağlı olmayan rastgele bir $Z^n$ ters çevirme kelimesi ekler. Demek ki kaydırılmış kodun çıktısı $uG_n + v_n + Z^n$, doğrusal kodun çıktısı $uG_n + Z^n$'dir. Doğrusal koda $y \mapsto g(y + v_n)$ çözücüsünü verin. O zaman iki kod aynı ters çevirmeler için aynı hataları yapar ve ortalama hatalar aynıdır.

*En büyük hata.* Büyük $n$ için ortalama hata $\frac12$'nin altındadır, bu yüzden $G_n$'nin rankı $k_n$'dir. $L$, kod kelimelerinin kümesi olsun. $y + L = \{y + c : c \in L\}$ kelimeleri bir *yan küme* oluşturur ve yan kümeler $\{0, 1\}^n$'yi ayrık parçalara böler. Her yan kümede, en az sayıda bir içeren bir $e$ kelimesini, yani yan kümenin *lideri*ni seçin. Çözücü, $y$'nin yan kümesinin $e$ liderini alır ve $uG_n = y - e$ olan $u$ mesajını cevap olarak verir. Bu kod kelimesi $y$'ye olabildiğince yakındır, bu yüzden @prop:cnvs-ml gereğince hiçbir çözücünün ortalama hatası daha küçük değildir. Cevap, ancak ve ancak $Z^n$ ters çevirme kelimesi bir liderse doğrudur. Bu olay $u$'ya bağlı değildir. Demek ki bütün mesajların hatası aynıdır ve en büyük hata ortalama hataya eşittir.
:::

$p > \frac12$ gürültüsü için alıcı önce bütün bitleri ters çevirir ve $1 - p$ gürültüsünü elde eder. $p = 0$ için $G_n$'nin ilk $k_n$ sütununu birim matris olarak alın.

Demek ki bu kanal için arama matrislerle sınırlanabilir. $n = 1000$ ve $k = 500$ için bir matriste $1000 \cdot 2^{500}$ yerine 500 000 bit vardır. Kodlayıcı satırları toplar. Ama çözücü genel olarak hâlâ yavaştır, çünkü $2^{n - k}$ yan kümenin her biri için bir lider gerektirir.

Küçük $n$ için planlı bir matris rastgele bir tablodan çok daha iyidir.

::: example ex:ccth-hamming (7 uzunluğunda on altı kelime)
Hamming kodu için $k = 4$, $n = 7$'dir ve matris şudur:
$$ G = \begin{pmatrix} 1 & 0 & 0 & 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 & 1 \end{pmatrix} . $$
İki farklı kod kelimesi en az 3 yerde farklıdır. $2^{7 - 4} = 8$ lider, sıfır kelimesi ile tek bir tane bir içeren 7 kelimedir. Demek ki 0.05 gürültüsü için her mesajın hatası şudur:
$$ 1 - 0.95^7 - 7 \cdot 0.05 \cdot 0.95^6 = 0.0444 . $$

Şimdi 7 hilesiz bitlik 16 kelime çekin. Ortalama hatanın bütün $2^{112}$ tablo üzerindeki ortalaması kesin olarak hesaplanabilir ve en iyi çözücüyle 0.181'dir. Bu, Hamming kodundaki hatanın dört katıdır. Bir nedenini görmek kolaydır: 16 rastgele kelimenin hepsinin birbirinden farklı olması olasılığı yalnızca 0.376'dır. @thm:ccth-one-shot sınırı burada 0.360'tır.

Aynı $\frac47$ oranına sahip daha uzun rastgele kodlar daha iyidir. Ortalama $n = 14$ için 0.145, $n = 28$ için 0.103'tür ve $\frac47 < C = 0.714$ olduğundan 0'a yakınsar. Hamming kodunun yalnızca bir uzunluğu vardır. Onu daha uzun bir sayfada kullanmak için tekrarlamamız gerekir ve o zaman daha çok sayfa bozulur.
:::

Rastgele tablonun ortalaması, ters çevirmelerin $t$ sayısı üzerinden bir toplamdan gelir. $a = \binom7t 2^{-7}$, rastgele bir kelimenin çıktıya uzaklığının $t$ olması olasılığı, $b$ de daha büyük bir uzaklığın olasılığı olsun. Çözücü eşit yakınlıktaki kelimeler arasında hilesiz bir para atıyorsa gönderilen kelime $\frac{(a + b)^{16} - b^{16}}{16 a}$ olasılıkla kazanır. Bu sayının $t$ üzerindeki ortalaması başarı olasılığıdır. @exr:ccth-nearest-word bunun nedenini sorar.

::: check chk:ccth-linear
1. $k = 2$ ve $n = 3$ olsun. Rastgele bir $G$ matrisinin rankının 2 olması olasılığı nedir?
2. Rankı $k$ olan bir doğrusal kod için, iki farklı kod kelimesi arasındaki en küçük uzaklığın, 0 olmayan bir kod kelimesindeki birlerin en küçük sayısı olduğunu gösterin.
3. İspat, kanalın girdiden bağımsız bir ters çevirme kelimesi eklediğini nerede kullanır?
:::

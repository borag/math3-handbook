---
title: Çözümler
source: content/D1-discrete-mathematics/04-pigeonhole/solutions.md
source_hash: "0412b41c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pig-principle
1. Altı çorap. Kutular 5 renktir ve 5 kutuya 6 çorap koyunca bir kutuda iki çorap olur. Beş farklı renkte beş çorap, 5 çorabın yetmediğini gösterir.
2. Kutular, her birinin toplamı 11 olan $\{1, 10\}, \{2, 9\}, \{3, 8\}, \{4, 7\}, \{5, 6\}$ beş ikilisidir. Altı sayıyı beş ikiliye koyunca bir ikilide iki sayı olur.
3. $1, 3, 5, 7, 9$ sayıları. @ex:pig-consecutive örneği $n = 5$ için $n + 1 = 6$ sayı ister ve bunlar yalnızca 5 tanedir.
:::

::: answer chk:pig-general
1. $\lceil 7/3 \rceil = 3$, $\lceil 12/4 \rceil = 3$, $\lceil 0.01 \rceil = 1$ ve $\lceil -2.7 \rceil = -2$.
2. Bir yıl en çok 366 gündür ve $400 > 366$ olduğu için iki öğrencinin doğum günü aynı güne denk gelir. Bu yıl doğum günleri 7 hafta gününe dağılır, bu yüzden bir hafta gününde en az $\lceil 400/7 \rceil = 58$ doğum günü vardır, çünkü $57 \cdot 7 = 399 < 400$.
3. On yedi kart. Kutular 4 takımdır ve $\lceil 17/4 \rceil = 5$. Her takımdan dörder olmak üzere on altı kart, 16 kartın yetmediğini gösterir.
:::

::: answer chk:pig-classic
1. $1, 1, 1, 1$ dizisinde bütün dizinin toplamı 4'tür. $2, 3, 2, 3$ dizisinde kısmi toplamlar $0, 2, 5, 7, 10$ olur ve bunların 4'e bölmede kalanları $0, 2, 1, 3, 2$'dir. $s_1$ ile $s_4$'ün kalanları eşittir ve toplamı 8 olan $3, 2, 3$ bloğunu verir.
2. Örneğin $9, 11, 12, 13, 14, 15, 16, 17, 19, 20$: 18 yerine 9 konur. 20'ye kadar olan sayılar arasında 9, kendisinden başka yalnızca 18'i böler ve listedeki başka hiçbir sayı 9'u bölmez.
3. $\sqrt{2}/n \le 0.15$ yani $n \ge \sqrt{2}/0.15 \approx 9.43$ olmalıdır. Böylece $n = 10$ ve $10^2 + 1 = 101$ nokta bulunur.
:::

::: answer chk:pig-dirichlet
1. $\sqrt{2} \approx 1.41421$ ve $f_1, \dots, f_5 \approx 0.41, 0.83, 0.24, 0.66, 0.07$. Altı kutunun uzunluğu $1/6 \approx 0.167$'dir. İlk kutuda $f_0 = 0$ ve $f_5 \approx 0.07$ vardır, başka hiçbir kutuda iki sayı yoktur. Böylece $q = 5$, $p = \lfloor 5\sqrt{2} \rfloor = 7$ ve $\lvert 5\sqrt{2} - 7 \rvert \approx 0.071 \le 1/6$.
2. $\lvert \sqrt{2} - 7/5 \rvert \approx 0.0142 < 0.04$ ve $\lvert \sqrt{2} - 17/12 \rvert \approx 0.00245 < 1/144 \approx 0.00694$.
3. $f_0, \dots, f_n$ sayıları, $n + 1$ kutu için yalnızca $n + 1$ nesnedir ve hepsi farklı kutularda olabilir. 1 sayısı fazladan nesnedir. Bazı $f_k$ değerlerinin 1'e yakın olduğu durumu da kapsar; $\pi$ için $f_7$ böyledir: bu durumda $k\alpha$, üstündeki tam sayıya yakındır.
:::

::: answer chk:pig-monotone
1. Etiketler $(1, 1), (1, 2), (2, 1), (3, 1), (4, 1), (2, 2), (4, 2)$'dir. En büyük $u$ değeri 4'tür ve 9 ile 6 terimlerinde görülür. 9'dan başlayarak $u = 3, 2, 1$ etiketlerinden geriye gidince $3, 4, 5, 9$ bulunur.
2. Desteler, alttan yukarı doğru, $3, 1$, sonra $4, 2$, sonra $5$, sonra $9, 6$'dır. 4 deste vardır ve 6'dan geriye giden bağlantılar $1, 4, 5, 6$ verir.
3. Örneğin $3, 2, 1, 6, 5, 4, 9, 8, 7$; $r = s = 3$ için bloklar.
:::

::: answer chk:pig-infinite
1. Kutular, $0, 1, \dots, 6$ olmak üzere 7 kalandır. @thm:pigeonhole-infinite gereğince bu tam sayılardan sonsuz sayıda olanının kalanı aynıdır.
2. Hayır. Pozitif tam sayılardan kendilerine giden $f(n) = n$ dönüşümünün bütün lifleri 1 elemanlıdır.
3. $a_1 = -1$ ve sonraki bütün terimler daha büyüktür, bu yüzden $c_1$ yukarıdır ve $S_1 = \{2, 3, \dots\}$. Sonra $i_2 = 2$, $a_2 = 1/2$ ve sonraki bütün terimler en çok $1/4$'tür, bu yüzden $c_2$ aşağıdır ve $S_2 = \{3, 4, \dots\}$. Sonra $i_3 = 3$, $a_3 = -1/3$ ve sonraki bütün terimler daha büyüktür, bu yüzden $c_3$ yukarıdır. Renkler $i_k = k$ ile sırayla değişmeye devam eder. İki renk de sonsuz kez görülür. Yukarı renk artan $-1, -1/3, -1/5, \dots$ alt dizisini, aşağı renk $1/2, 1/4, 1/6, \dots$ alt dizisini verir.
:::

## Alıştırmalar

::: solution exr:pig-direct
1. Dört çorap: 3 renk kutulardır. İki siyah çorap aldığınızdan emin olmak için 22 çorap gerekir, çünkü ilk 20 çorap bütün beyaz ve kırmızı çoraplar olabilir.
2. Öğrenciler nesneler, 11 puan da kutulardır. $\lceil 30/11 \rceil = 3$ olduğundan bir puanı en az 3 öğrenci almıştır.
3. Kutular, @ex:pig-remainders içindeki gibi 4'e bölümden kalan 4 değerdir.
4. Kutular çift sayılar ve tek sayılardır. 3 tam sayıdan ikisinin paritesi aynıdır ve paritesi aynı iki sayının toplamı çifttir.
:::

::: solution exr:pig-ceiling
1. $1$, $6$, $0$ ve $4$.
2. $k = \lfloor -x \rfloor$ olsun, yani $k \le -x < k + 1$. O zaman $-k - 1 < x \le -k$. Böylece $-k$, $x$'ten küçük olmayan bir tam sayıdır ve bir küçüğü $-k - 1$, $x$'ten küçüktür. Dolayısıyla $-k$, $x$'ten küçük olmayan en küçük tam sayıdır, yani $\lceil x \rceil = -k$.
3. $m = qn + r$ yazın, $0 \le r < n$. $r = 0$ ise $\lceil m/n \rceil = q$ ve $(m + n - 1)/n = q + (n - 1)/n$ sayısının tam değeri $q$'dur. $r \ge 1$ ise $\lceil m/n \rceil = q + 1$ ve $(m + n - 1)/n = q + 1 + (r - 1)/n$, $0 \le (r - 1)/n < 1$ olduğundan tam değeri $q + 1$'dir.
4. Bir $k$ tam sayısı için $kn \ge m$ ancak ve ancak $k \ge m/n$ ise doğrudur ve böyle en küçük tam sayı @def:pig-ceiling gereğince $\lceil m/n \rceil$'dir. Dolayısıyla “bir kutuda en az $k$ nesne vardır” ifadesi, $(k - 1)n < m$ olur olmaz @thm:pigeonhole-general ile elde edilir. Uygulamada bu eşitsizliği kontrol ederiz: her kutuda en çok $k - 1$ nesne olsaydı, en çok $(k - 1)n$ nesne olurdu.
:::

::: solution exr:pig-patience-hand
1. Desteler, alttan yukarı doğru, $5, 2, 1$, sonra $8, 6, 3$, sonra $6, 4$, sonra $9, 7$'dir. 7 terimi, üçüncü destenin üstü ikinci 6 iken dördüncü desteye gitti. O 6, ikinci destenin üstü 3 iken üçüncü desteye gitti ve 3, birinci destenin üstü 2 iken ikinci desteye gitti. Böylece geriye giden bağlantılar uzunluğu 4 olan $2, 3, 6, 7$'yi verir.
2. Terimleri ters işaretli dizi de 4 deste verir: $-5, -8, -9$, sonra $-2, -6, -6, -7$, sonra $-3, -4$, sonra $-1$. Ters işaretli dizinin artan bir alt dizisi, ilk dizinin azalan bir alt dizisidir. Bu yüzden ilk dizinin en uzun azalan alt dizisinin uzunluğu 4'tür, örneğin $8, 6, 3, 1$.
3. Tek deste, en uzun artan alt dizinin uzunluğunun 1 olduğu anlamına gelir. Yani her terim önceki bütün terimlerden küçüktür: yalnızca $N, N - 1, \dots, 1$. $N$ deste, uzunluğu $N$ olan bir artan alt dizi demektir: yalnızca $1, 2, \dots, N$.
:::

::: solution exr:pig-party
Partide herkesin $0$ ile $n - 1$ arasında arkadaşı vardır. Birinin $n - 1$ arkadaşı varsa o kişi herkesin arkadaşıdır, bu yüzden kimsenin 0 arkadaşı yoktur. Dolayısıyla arkadaş sayıları $\{0, \dots, n - 2\}$ kümesinde ya da $\{1, \dots, n - 1\}$ kümesindedir, yani $n - 1$ değerlik bir kümededir. $n$ kişi vardır, bu yüzden ikisinin arkadaş sayısı aynıdır.
:::

::: solution exr:pig-sum-pairs
1. Kutular, her birinin toplamı $2n + 1$ olan $\{1, 2n\}, \{2, 2n - 1\}, \dots, \{n, n + 1\}$ olmak üzere $n$ ikilidir. $n + 1$ sayıdan ikisi aynı ikiliye düşer. $1, \dots, n$ olan $n$ sayının hiçbir ikilisinin toplamı $2n - 1$'den büyük değildir.
2. Kutular, toplamı $2n$ olan $1 \le k \le n - 1$ için $\{k, 2n - k\}$ olmak üzere $n - 1$ ikili ile $\{n\}$ ve $\{2n\}$ kümeleridir. Bunlar $n + 1$ kutudur. $n + 2$ sayıdan ikisi aynı kutuya düşer ve bunlar farklı olduğundan kutu bir ikilidir. $n, n + 1, \dots, 2n$ olan $n + 1$ sayının hiçbir ikilisinin toplamı $2n$ değildir, çünkü farklı iki sayının toplamı en az $2n + 1$'dir.
3. Kutular, 10'a bölümden kalanların $\{0\}, \{5\}, \{1, 9\}, \{2, 8\}, \{3, 7\}, \{4, 6\}$ biçiminde gruplanmasıdır. Bunlar 6 kutudur, bu yüzden 7 tam sayıdan ikisinin kalanları aynı kutudadır. Kalanlar eşitse fark 10'a bölünür. Kalanlar $r$ ve $10 - r$ ise toplam 10'a bölünür.
:::

::: solution exr:pig-triangle-points
1. Kenarların orta noktalarını birleştiren doğru parçaları üçgeni kenarı $1/2$ olan 4 eşkenar üçgene ayırır. Bir kesim çizgisi üzerindeki nokta iki küçük üçgende yer alır; onu bunlardan birine koyun. 5 noktadan ikisi aynı küçük üçgendedir. Bir üçgenin iki noktası için uzaklık en çok en uzun kenarı kadardır, çünkü bir üçgenin verilen bir noktadan en uzak noktası bir köşedir. Dolayısıyla uzaklık en çok $1/2$'dir.
2. Her kenarı $n$ eşit parçaya bölün ve bölme noktalarından kenarlara paralel doğrular çizin. Bu bölmenin satırlarında sırasıyla kenarı $1/n$ olan $1, 3, 5, \dots, 2n - 1$ üçgen vardır, yani toplam $n^2$ üçgen vardır. Madde 1'deki gibi, $n^2 + 1$ noktadan ikisi aynı küçük üçgendedir.
3. Evet. Üç köşe ve merkez 4 noktadır. İki köşe arasındaki uzaklık 1'dir ve merkez her köşeden $1/\sqrt{3} \approx 0.577$ uzaklıktadır, bu yüzden bütün uzaklıklar $1/2$'den büyüktür.
:::

::: solution exr:pig-lattice-midpoint
1. $(x_1, y_1)$ ile $(x_2, y_2)$ noktalarının orta noktası, ancak ve ancak $x_1 + x_2$ ve $y_1 + y_2$ çift ise bir kafes noktasıdır; yani $x_1$ ile $x_2$ aynı pariteye, $y_1$ ile $y_2$ de aynı pariteye sahiptir. Kutular (çift, çift), (çift, tek), (tek, çift), (tek, tek) olmak üzere 4 parite örüntüsüdür. 5 noktadan ikisinin örüntüsü aynıdır.
2. $(0, 0), (1, 0), (0, 1), (1, 1)$: 4 farklı örüntüleri vardır.
3. Dokuz. Uzayda 8 parite örüntüsü vardır ve birim küpün 8 köşesi, 8 noktanın yetmediğini gösterir.
:::

::: solution exr:pig-decimal-period
1. Hiçbir kalan 0 değilse kalanlar $\{1, \dots, b - 1\}$ içindedir. $r_0, \dots, r_{b-1}$ olan $b$ kalan, $b - 1$ kutuya düşer, bu yüzden ikisi eşittir.
2. Bir $r_k = 0$ ise sonraki bütün kalanlar ve basamaklar 0'dır ve açılım biter. Aksi hâlde $i < j \le b - 1$ için $r_i = r_j$ alın. $r_{k+1}$ ve $d_{k+1}$ yalnızca $r_k$'ye bağlı olduğundan her $t \ge 0$ için $r_{i+t} = r_{j+t}$ ve $d_{i+1+t} = d_{j+1+t}$ bulunur. Böylece $i + 1$. basamaktan itibaren basamaklar, uzunluğu $j - i \le b - 1$ olan $d_{i+1} \cdots d_j$ bloğunu tekrarlar.
3. $1/7 = 0.142857\,142857\ldots$ sayısı $142857$ bloğunu, yani $6 = 7 - 1$ basamaklık bir bloğu tekrarlar; $1, 3, 2, 6, 4, 5$ kalanları sıfırdan farklı bütün kalanlardır. $1/13 = 0.076923\,076923\ldots$ sayısı 6 basamaklık bir bloğu tekrarlar; bu, 12 basamaktan azdır.
:::

::: solution exr:pig-rational-dirichlet
1. $\lvert a/b - p/q \rvert = \lvert aq - bp \rvert/(bq)$ ve $aq - bp$ sıfırdan farklı bir tam sayıdır, bu yüzden mutlak değeri en az 1'dir.
2. $p/q \ne a/b$, en sade biçimde yazılmış ve eşitsizliği sağlayan bir kesir olsun. Madde 1 gereğince $1/(bq) \le \lvert \alpha - p/q \rvert < 1/q^2$ olur, yani $q < b$. Böyle her $q$ için $p$ tam sayısı $\lvert q\alpha - p \rvert < 1/q \le 1$ koşulunu sağlar, bu yüzden $p$ için en çok iki değer vardır. $a/b$'nin kendisiyle birlikte bu, sonlu sayıda rasyonel sayı verir.
3. $\alpha$ irrasyonelse @cor:pig-dirichlet-infinite sonsuz sayıda kesir verir. $\alpha$ rasyonelse madde 2 gereğince yalnızca sonlu sayıda kesir vardır.
:::

::: solution exr:pig-patience-code
1. `examples/D1/lis` içindeki `Patience` fonksiyonu böyle bir programdır. Testi onu, $O(N^2)$ kuralı olan `LongestBrute` ile 8 sayıya kadar bütün permütasyonlarda ve tekrarlı terimleri olan rastgele dizilerde karşılaştırır.
2. $x$'i, üstü $x$'ten küçük olmayan değil, $x$'ten büyük olan en soldaki desteye koyun: programda `a[tops[j]] > x` arayın. O zaman eşit terimler sağdaki yeni destelere gider, her deste alttan yukarı kesin azalır ve geriye giden bağlantılar en çok $x$ olan bir terime işaret eder. @prop:patience-sorting ispatı, “artan” yerine “azalmayan” konarak aynen geçerlidir.
3. Süre $O(N \log N)$'dir; Go'da $N = 10^6$ için bir saniyenin çok altındadır. Uzunluk yaklaşık 1980'dir, yani 2000'in biraz altındadır, çünkü $L_N$'nin ortalaması $2\sqrt{N}$'ye aşağıdan yaklaşır.
:::

::: solution exr:pig-lean
```lean
import Mathlib

theorem two_same_month (f : Fin 13 → Fin 12) : ∃ a b, a ≠ b ∧ f a = f b :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)

theorem not_injective_succ (n : ℕ) (f : Fin (n + 1) → Fin n) :
    ¬ Function.Injective f := by
  intro hf
  have h := Fintype.card_le_of_injective f hf
  simp at h

theorem infinite_digit (f : ℕ → Fin 10) : ∃ d : Fin 10, (f ⁻¹' {d}).Infinite := by
  obtain ⟨d, hd⟩ := Finite.exists_infinite_fiber f
  exact ⟨d, Set.infinite_coe_iff.mp hd⟩
```
İkinci ispatta `h`, `simp` iki kardinaliteyi yeniden yazdıktan sonra $n + 1 \le n$ der ve `simp` bunu bir çelişkiye çevirir. Üçüncüde `Finite.exists_infinite_fiber` sonsuz bir tip verir ve `Set.infinite_coe_iff` bunu sonsuz bir kümeye çevirir.
:::

::: solution exr:pig-erdos-szekeres-full
1. $u_i$, $a_i$'de biten azalmayan en uzun alt dizinin uzunluğu, $d_i$ de $a_i$'de biten kesin azalan en uzun alt dizinin uzunluğu olsun. $i < j$ için ya $a_i \le a_j$ olur ve o zaman $u_j > u_i$ olur, ya da $a_i > a_j$ olur ve o zaman $d_j > d_i$ olur. Dolayısıyla etiketler farklıdır ve @thm:erdos-szekeres ispatı aynen geçerlidir.
2. İspat, $rs$ etiketin farklı olduğunu ve $rs$ ikiliden oluşan $\{1, \dots, r\} \times \{1, \dots, s\}$ kümesinde yer aldığını gösterir. Eleman sayıları aynı olan iki sonlu küme arasındaki birebir bir fonksiyon örtendir (F1 Bölüm 10), bu yüzden her ikili tek bir yerin etiketidir.
3. $101 = 10 \cdot 10 + 1$, bu yüzden $r = s = 10$ ile @thm:erdos-szekeres, uzunluğu 11 olan monoton bir alt dizi verir. On azalan bloktan oluşan $10, 9, \dots, 1, \ 20, 19, \dots, 11, \ \dots, \ 100, 99, \dots, 91$ dizisinde böyle bir alt dizi yoktur.
4. Noktaları $x$ koordinatlarına göre $x_1 < x_2 < \dots < x_N$ diye sıralayın ve teoremi farklı $y_1, \dots, y_N$ sayılarına uygulayın. Artan bir $y_{i_1} < \dots < y_{i_{r+1}}$ alt dizisi, soldan sağa yükselen noktalar verir ve bu noktalardan geçen, iki ucundan eğimi 1 olan doğrularla uzatılmış kırık çizgi, artan bir fonksiyonun grafiğidir. Azalan durum aynıdır.
:::

::: solution exr:pig-dirichlet-full
1. $[j/(n+1), (j+1)/(n+1))$ kutusundaki iki sayının uzaklığı $1/(n + 1)$'den küçüktür. Eşitlik yalnızca, kapalı olan son kutuda, $f_k = n/(n + 1)$ iken $f_k$ ve 1 çifti için mümkündür. Burada $f_0 = 0$ olduğundan $k \ge 1$'dir. O zaman $k\alpha = \lfloor k\alpha \rfloor + n/(n + 1)$ rasyoneldir ve $\alpha$ da öyledir.
2. $1 \le q \le n$ için $q\alpha = q/(n + 1)$ sayısı $1/(n + 1)$ ile $n/(n + 1)$ arasındadır. 0'a uzaklığı $q/(n + 1) \ge 1/(n + 1)$, 1'e uzaklığı $(n + 1 - q)/(n + 1) \ge 1/(n + 1)$'dir ve diğer bütün tam sayılar daha uzaktadır.
3. $k = 0, 1, \dots, n^2$ için $P_k$, $(k\alpha - \lfloor k\alpha \rfloor, \ k\beta - \lfloor k\beta \rfloor)$ noktası olsun. Bu $n^2 + 1$ nokta $[0, 1)^2$ içindedir ve bu küme, $n^2$ tane $[i/n, (i+1)/n) \times [j/n, (j+1)/n)$ karesinin birleşimidir. $k > l$ olan iki $P_k$ ve $P_l$ noktası aynı karede bulunur. $q = k - l$, $p = \lfloor k\alpha \rfloor - \lfloor l\alpha \rfloor$ ve $p' = \lfloor k\beta \rfloor - \lfloor l\beta \rfloor$ alın. O zaman $1 \le q \le n^2$ ve $P_k - P_l$ noktasının iki koordinatı $q\alpha - p$ ve $q\beta - p'$ sayılarıdır; her birinin mutlak değeri $1/n$'den küçüktür.
:::

::: solution exr:pig-random-lis
1. $k$ yerlik bir $I$ kümesi için $\pi$'nin $I$ üzerindeki değerleri, $k!$ sıralamanın her birinde eşit sıklıkta görülür. Nedeni, bu $k$ değeri $I$'nın yerleri arasında permüte etmenin permütasyonların birebir örten bir dönüşümü olmasıdır. Dolayısıyla değerler $1/k!$ olasılıkla artar. $\binom{n}{k}$ tane $I$ kümesi vardır ve sayımların toplamının beklenen değeri $\binom{n}{k}/k!$'dir.
2. $L_n \ge k$ ise $X_k \ge 1$ olur. $X_k \ge 0$ olduğundan $\Pr(X_k \ge 1) \le \mathbb{E} X_k$. Sonra $\binom{n}{k}/k! \le n^k/(k!)^2 \le n^k e^{2k}/k^{2k} = (e^2 n/k^2)^k$. $\varepsilon > 0$ sabitleyin, $k = \lceil (1 + \varepsilon/2) e\sqrt{n} \rceil$ olsun ve $\theta = (1 + \varepsilon/2)^{-2} < 1$ alın. O zaman $e^2 n/k^2 \le \theta$, dolayısıyla $\Pr(L_n \ge k) \le \theta^k \le \theta^{e\sqrt{n}}$. $L_n \le n$ olduğundan, $L_n \ge k$ iken $L_n \le (k - 1) + n$, aksi hâlde $L_n \le k - 1$ olur. Böylece
$$ \mathbb{E} L_n \le (k - 1) + n\theta^{e\sqrt{n}} \le (1 + \varepsilon/2) e\sqrt{n} + n\theta^{e\sqrt{n}} . $$
Son terim 0'a yakınsar, çünkü $\theta^{e\sqrt{n}}$, $n$'nin her kuvvetinden hızlı azalır. Dolayısıyla yeterince büyük bütün $n$ için $\mathbb{E} L_n \le (1 + \varepsilon) e\sqrt{n}$.
3. $\pi'(i) = \pi(n + 1 - i)$ olsun. $\pi \mapsto \pi'$ dönüşümü permütasyonların birebir örten bir dönüşümüdür, bu yüzden $\pi'$ de rastgele bir permütasyondur. $\pi'$'nin artan alt dizileri, $\pi$'nin tersten okunan azalan alt dizileridir, dolayısıyla $D_n(\pi) = L_n(\pi')$ ve $D_n$, $L_n$ ile aynı dağılıma sahiptir. $n \ge L_n D_n + 1$ olsaydı, $r = L_n$ ve $s = D_n$ ile @thm:erdos-szekeres daha uzun bir monoton alt dizi verirdi; bu yüzden $L_n D_n \ge n$. O zaman $L_n + D_n \ge 2\sqrt{L_n D_n} \ge 2\sqrt{n}$ ve $\mathbb{E} L_n = \mathbb{E}(L_n + D_n)/2 \ge \sqrt{n}$.
4. $10^4$'e kadar her $n$ için 200, $10^5$ için 50 permütasyonla ve 7 tohum değeriyle `MeanLongest`, $16.8$, $58.2$, $192.4$ ve $620.2$ ortalamalarını ve $1.68$, $1.84$, $1.92$ ve $1.96$ oranlarını verir. Oran yavaşça 2'ye yükselir; bu değer, madde 2 ve 3'teki 1 ve $e \approx 2.72$ sınırları arasındadır. 1999'da J. Baik, P. Deift ve K. Johansson, $\mathbb{E} L_n$ değerinin yaklaşık $2\sqrt{n} - 1.77\, n^{1/6}$ olduğunu gösterdi; bu, yavaş yaklaşmayı açıklar [@aldous1999].
:::

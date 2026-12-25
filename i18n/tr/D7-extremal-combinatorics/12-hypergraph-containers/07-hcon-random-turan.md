---
title: Rastgele bir çizgenin H içermeyen en büyük alt çizgesi
source: content/D7-extremal-combinatorics/12-hypergraph-containers/07-hcon-random-turan.md
source_hash: "60a62ea8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Soru

Mantel teoremine göre $K_n$'nin en büyük üçgensiz alt çizgesi, $K_n$'nin ayrıtlarının yaklaşık yarısını içerir. Şimdi $K_n$'nin yerine [[binomial-random-graph|rastgele çizge]] $G(n, p)$'yi (@def:gnp-model) koyalım. Burada $[n]$ içindeki her ikili, diğerlerinden bağımsız olarak $p$ olasılıkla bir ayrıttır. Bütün üçgenleri yok etmek için yine ayrıtların yaklaşık yarısını silmemiz gerekir mi?

$p$ küçükse durum böyle değildir.

::: example ex:hcon-random-triangles ($p = n^{-1/2}$ için üçgenler ve ayrıtlar)
$G(n, p)$'nin ayrıt sayısının beklenen değeri $\binom n2 p$, üçgen sayısının beklenen değeri $\binom n3 p^3$'tür. İkincinin birinciye oranı $\frac{n-2}{3} p^2$ olur. $p = n^{-1/2}$ için iki beklenen değer yaklaşık $\frac12 n^{3/2}$ ve $\frac16 n^{3/2}$'dir. Demek ki aynı mertebededirler.

Küçük bir $c$ ile $p = c\, n^{-1/2}$ için her ayrıt başına yaklaşık $\frac13 c^2$ üçgen vardır. Her üçgenden bir ayrıt silebilir ve ayrıtların neredeyse hepsini koruyabiliriz. Büyük bir $c$ ile $p = c\, n^{-1/2}$ için her ayrıt birçok üçgenin içindedir, ortalama olarak yaklaşık $c^2$ üçgenin. O zaman bu yöntem mümkün değildir.
:::

Genel bir $H$ çizgesi için aynı hesap 2-yoğunluğa götürür. $F$, $H$'nin $v(F) \ge 3$ ve $e(F) \ge 2$ olan bir alt çizgesi olsun. $F$'nin $G(n, p)$ içindeki kopyalarının sayısı $n^{v(F)} p^{e(F)}$ mertebesinde, ayrıtların sayısı $n^2 p$ mertebesindedir. İki mertebe $p = n^{-(v(F)-2)/(e(F)-1)}$ için eşittir. Bu kuvvetlerin en büyüğü, $m_2(H)$ maksimumuna ulaşan alt çizgeye aittir ve $n^{-1/m_2(H)}$'dir. @fig:hcon-random-turan üçgenlerin durumunu gösteriyor.

::: figure fig:hcon-random-turan {fig=d7-hcon-random-turan width=1}
$G(n, p)$'nin ayrıtlarının, en büyük bir üçgensiz alt çizgede bulunan kısmı. Solda: her $p = 0.1, 0.2, \dots, 0.9$ için 12 köşeli 200 rastgele çizgede ve $p = 1$'de $K_{12}$ için kesin olarak hesaplanmış değerler. Nokta, iki ayrıt toplamının oranıdır. $K_{12}$ için bu oran $\frac{36}{66}$'dır. Sağda: $p = n^{-a}$ ise $n \to \infty$ için limit, @prop:hcon-sharp ve @thm:hcon-random-turan gereğince. $a > 1$ için tipik olarak hiç üçgen yoktur, $\frac12 < a < 1$ için üçgenler ayrıtlara kıyasla azdır, $a < \frac12$ için ise ayrıtların yalnızca yarısı kalabilir.
:::

## Teorem

Sıradaki teoreme **rastgele Turán teoremi** (random Turán theorem) denir. D. Conlon ile W. T. Gowers [@conlongowers2016] ve M. Schacht [@schacht2016] onu birbirinden bağımsız olarak, başka yöntemlerle buldular. Özel durumlar daha önce biliniyordu.

::: theorem thm:hcon-random-turan (Conlon ve Gowers; Schacht)
$H$, derecesi en az 2 olan bir köşesi bulunan bir çizge olsun ve $\varepsilon > 0$ olsun. Şu özelliği taşıyan bir $C$ sabiti vardır. $p = p(n)$, bütün büyük $n$ için $C n^{-1/m_2(H)} \le p \le 1$ koşulunu sağlasın. O zaman $G(n, p)$'nin $H$ içermeyen her alt çizgesinin ayrıt sayısının en çok
$$ (\pi(H) + \varepsilon)\, p \binom n2 $$
olması olasılığı, $n \to \infty$ iken 1'e yakınsar.
:::

İspat, bütün kapsayıcılar üzerinden bir birleşim alır. En çok $\big( \pi(H) + \frac{\varepsilon}{4} \big) \binom n2$ ayrıtı olan bir $W$ kapsayıcısını sabit tutalım. Rastgele çizgenin $W$ içinde $(\pi(H) + \varepsilon) p \binom n2$'den fazla ayrıtının olması olasılığı yalnızca $e^{-c p n^2}$'dir. Ama $n^{C' n^{2 - 1/m}}$ kapsayıcı vardır. $p$ yalnızca $n^{-1/m}$'nin sabit bir katıysa bu sayı, üste gelen bir $\log n$ çarpanı kadar fazladır. Çıkış yolu, $S$ parmak izinin de rastgele çizgenin içinde bulunmak zorunda olmasıdır. Bunun olasılığı $p^{\lvert S \rvert}$'dir. Bu adımı bütün kümeler için ifade ediyoruz, çünkü başka kullanımları da vardır.

::: lemma lem:hcon-union (Parmak izleri üzerinden toplam)
$V$, $N \ge 1$ elemanlı bir küme olsun. $0 \le \alpha \le 1$, $0 < \varepsilon \le 1$, $0 < p \le 1$ ve $\lambda = \varepsilon^3/400$ olsun. $\mathcal{I}$, $V$'nin alt kümelerinden oluşan bir aile olsun. $f$'nin, $V$'nin alt kümelerinden $V$'nin alt kümelerine bir fonksiyon olduğunu ve her $I \in \mathcal{I}$ kümesinin şu koşulları sağlayan bir $S(I)$ alt kümesi olduğunu varsayalım:
$$ S(I) \subseteq I \subseteq f(S(I)) , \qquad \lvert S(I) \rvert \le \lambda p N , \qquad \lvert f(S(I)) \rvert \le \Big( \alpha + \frac{\varepsilon}{4} \Big) N . $$
$V_p$, $V$'nin her elemanı bağımsız olarak $p$ olasılıkla içeren rastgele bir alt kümesi olsun. O zaman $V_p$'nin, $\mathcal{I}$ ailesinin $\lvert I \rvert \ge (\alpha + \varepsilon) p N$ olan bir $I$ üyesini içermesi olasılığı en çok $\exp \big( {-\frac{\varepsilon^2}{40} p N} \big)$'dir.
:::

::: proof
*Bir parmak izi.* $S$, $S(I)$ kümelerinden biri olsun. $V_p$'nin, $S(I) = S$ ve $\lvert I \rvert \ge (\alpha + \varepsilon) p N$ olan bir $I \in \mathcal{I}$ kümesini içerdiğini varsayalım. O zaman $S \subseteq V_p$ olur. $X$, $V_p$'nin $f(S) \setminus S$ içindeki elemanlarının sayısı olsun. $\lambda \le \frac{\varepsilon}{4}$ olduğundan şu da sağlanır:
$$ X \ge \lvert I \rvert - \lvert S \rvert \ge a , \qquad a = \Big( \alpha + \frac{3 \varepsilon}{4} \Big) p N . $$
$S \subseteq V_p$ ve $X \ge a$ olayları bağımsızdır, çünkü ayrık eleman kümelerine aittirler. Birincinin olasılığı $p^{\lvert S \rvert}$'dir.

*İkinci olay.* $X$ değişkeni, 0 ve 1 değerlerini alan ve beklenen değeri $p$ olan $M \le \big( \alpha + \frac{\varepsilon}{4} \big) N$ bağımsız değişkenin toplamıdır. $0 \le t \le 1$ için şu sağlanır:
$$ \mathbb{E}\, e^{tX} = \big( 1 + p (e^t - 1) \big)^M \le \exp \big( p M (e^t - 1) \big) \le \exp \big( p M (t + t^2) \big) . $$
Chernoff sınırı (@thm:chernoff-bound) gereğince $\mathbb{P}(X \ge a) \le e^{-ta}\, \mathbb{E}\, e^{tX}$ olur. $t = \frac{\varepsilon}{5}$ alırız. Üssün $pN$'ye bölümü en çok şudur:
$$ - t \Big( \alpha + \frac{3\varepsilon}{4} \Big) + (t + t^2) \Big( \alpha + \frac{\varepsilon}{4} \Big) \le - \frac{t \varepsilon}{2} + \frac54 t^2 = - \frac{\varepsilon^2}{10} + \frac{\varepsilon^2}{20} = - \frac{\varepsilon^2}{20} . $$

*Toplam.* $q = \lambda p N$ olsun. Lemmadaki olasılık, bu olasılıkların en çok $q$ elemanlı bütün $S$ kümeleri üzerinden toplamından büyük değildir, bu yüzden en çok şudur:
$$ e^{-\varepsilon^2 p N / 20} \sum_{s \le q} \binom Ns p^s . $$
Burada $s \le q$ olduğunda $\binom Ns p^s \le \frac{(pN)^s}{s!} = \lambda^{-s} \frac{q^s}{s!} \le \lambda^{-q}\, \frac{q^s}{s!}$ olur. Demek ki toplam en çok $\lambda^{-q} e^q = \exp \big( \lambda (1 + \log \frac1\lambda)\, p N \big)$'dir. Son olarak
$$ \lambda \Big( 1 + \log \frac1\lambda \Big) = \frac{\varepsilon^2}{400} \Big( \varepsilon (1 + \log 400) + 3 \varepsilon \log \frac1\varepsilon \Big) \le \frac{\varepsilon^2}{400} \Big( 7 + \frac3e \Big) \le \frac{\varepsilon^2}{40} , $$
çünkü $\log 400 < 6$ ve $\varepsilon \log \frac1\varepsilon \le \frac1e$'dir. Demek ki olasılık en çok $\exp \big( {-\frac{\varepsilon^2}{20} pN + \frac{\varepsilon^2}{40} pN} \big)$'dir.
:::

::: proof {of=thm:hcon-random-turan}
$\varepsilon \le 1$ olduğunu varsayabiliriz. $m = m_2(H)$ ve $N = \binom n2$ olsun. @cor:hcon-few-edges sonucunu, $\frac{\varepsilon}{4}$'ü $\varepsilon$'un yerine koyarak kullanırız. Bu sonuç öyle $K$ ve $n_0$ sabitleri verir ki $n \ge n_0$ için $[n]$ üzerindeki $H$ içermeyen her $G$ çizgesinin şu koşulları sağlayan bir $S$ alt çizgesi vardır:
$$ S \subseteq G \subseteq f(S) , \qquad e(S) \le K n^{2 - 1/m} , \qquad e(f(S)) \le \Big( \pi(H) + \frac{\varepsilon}{4} \Big) N . $$
$C = 1600 K / \varepsilon^3$ ve $p \ge C n^{-1/m}$ olsun. $n \ge 2$ için $n^2 \le 4N$ olur. Bu yüzden
$$ e(S) \le K n^{2 - 1/m} \le \frac{K}{C}\, p n^2 \le \frac{4K}{C}\, p N = \frac{\varepsilon^3}{400}\, p N . $$
Şimdi @lem:hcon-union lemmasını kullanırız. $V$ kümesi $[n]$ içindeki bütün ikililerin kümesidir, $\mathcal{I}$ ailesi $[n]$ üzerindeki $H$ içermeyen çizgelerin ayrıt kümelerinden oluşur ve $\alpha = \pi(H)$'dir. $V_p$ rastgele kümesi, $G(n, p)$'nin ayrıtlarının kümesidir. Demek ki en az $1 - \exp \big( {-\frac{\varepsilon^2}{40} p N} \big)$ olasılıkla, $G(n, p)$'nin $H$ içermeyen her alt çizgesinin ayrıt sayısı $(\pi(H) + \varepsilon) p N$'den azdır. $p N \ge \frac{C}{4} n^{2 - 1/m} \ge \frac C4 n$ olduğundan bu olasılık 1'e yakınsar.
:::

Teoremdeki $\pi(H)$ sayısı doğru sayıdır. $\pi(H) > 0$ ve $p n^2 \to \infty$ ise, $[n]$ üzerinde $\operatorname{ex}(n, H) \ge \pi(H) \binom n2$ ayrıtı olan, $H$ içermeyen bir $W$ çizgesi alın. $G(n, p)$'nin $W$ içindeki ayrıtlarının sayısının beklenen değeri $p\, e(W)$'dir ve varyansı en çok bu beklenen değer kadardır. Demek ki @thm:chebyshev-inequality gereğince bu sayı, 1'e yakınsayan bir olasılıkla en az $(1 - \varepsilon) p\, e(W)$'dir. Dolayısıyla $p$, $n^{-1/m_2(H)}$'den çok daha büyükse $G(n, p)$'nin $H$ içermeyen en büyük alt çizgesinin tipik olarak $(\pi(H) + o(1))\, p \binom n2$ ayrıtı vardır.

## $n$'nin kuvveti en iyisidir

::: proposition prop:hcon-sharp ($n^{-1/m_2(H)}$ yoğunluğunun altında)
$H$, derecesi en az 2 olan bir köşesi bulunan bir çizge olsun ve $0 < \varepsilon \le 1$ olsun. $c = \varepsilon^2/16$ olsun ve $p = p(n)$, bütün büyük $n$ için $p \le c\, n^{-1/m_2(H)}$ ile $p n^2 \to \infty$ koşullarını sağlasın. O zaman bütün büyük $n$ için, en az $1 - \varepsilon$ olasılıkla, $G(n, p)$ rastgele çizgesinin en az $(1 - \varepsilon)\, p \binom n2$ ayrıtı olan, $H$ içermeyen bir alt çizgesi vardır.
:::

::: proof
$m = m_2(H)$ olsun ve $F$, $H$'nin $v \ge 3$ köşesi ve $e = 1 + m(v - 2)$ ayrıtı olan bir alt çizgesi olsun. O zaman $e - 1 = m (v-2) \ge 1$ olur. $X$, $F$'nin $G(n, p)$ içindeki kopyalarının sayısı olsun. $[n]$ üzerindeki tam çizgede $F$'nin en çok $n^v$ kopyası vardır. Bu yüzden
$$ \mathbb{E} X \le n^v p^e = n^2 p \cdot \big( n p^m \big)^{v-2} \le n^2 p \cdot c^{m(v-2)} \le c\, n^2 p , $$
çünkü $n p^m \le c^m$ ve $c \le 1$'dir. $n \ge 2$ için $N = \binom n2 \ge \frac14 n^2$ olsun. Markov eşitsizliği (@thm:markov-inequality) gereğince
$$ \mathbb{P} \Big( X \ge \frac{\varepsilon}{2} p N \Big) \le \frac{2 c\, n^2 p}{\varepsilon p N} \le \frac{8c}{\varepsilon} = \frac{\varepsilon}{2} . $$
$G(n, p)$'nin ayrıt sayısının beklenen değeri $pN$, varyansı en çok $pN$'dir. @thm:chebyshev-inequality gereğince bu sayının $\big( 1 - \frac{\varepsilon}{2} \big) pN$'den küçük olması olasılığı en çok $\frac{4}{\varepsilon^2 p N}$'dir. Bu 0'a yakınsar, bu yüzden büyük $n$ için en çok $\frac{\varepsilon}{2}$'dir.

Bu iki olaydan hiçbiri gerçekleşmezse, $F$'nin $G(n, p)$ içindeki her kopyasından bir ayrıt sileriz. En az $(1 - \varepsilon) pN$ ayrıt kalır. Kalan çizgede $F$'nin hiçbir kopyası yoktur. $F$, $H$'nin bir alt çizgesi olduğundan kalan çizge $H$ içermez.
:::

Demek ki $c$ küçükse @thm:hcon-random-turan, $p = c\, n^{-1/m_2(H)}$ için yanlıştır. Gerçekten de $\pi(H) < 1$'dir, bu yüzden $1 - \varepsilon > \pi(H) + \varepsilon$ olacak şekilde bir $\varepsilon$ seçebiliriz. $p\, n^{1/m_2(H)} \to 0$ ve $p n^2 \to \infty$ ise önerme her $\varepsilon$ için geçerlidir. O zaman $G(n, p)$'nin $H$ içermeyen en büyük alt çizgesinin tipik olarak $(1 - o(1))\, p \binom n2$ ayrıtı vardır.

::: pitfall pit:hcon-threshold (İki farklı yoğunluk)
$n^{-1/m_2(H)}$ kuvveti, $G(n, p)$ içinde $H$'nin bir kopyasının bulunması için eşik değildir. O eşik, en büyük $e(F)/v(F)$ oranına bağlıdır (@thm:gnp-subgraph-threshold). Üçgen için bu eşik $n^{-1}$'dir. $n^{-1}$ ile $n^{-1/2}$ arasında rastgele çizgede tipik olarak birçok üçgen vardır, ama bunlar ayrıtlarına kıyasla azdır.
:::

::: check chk:hcon-random-turan
1. $p = n^{-a}$ ise ve $n$ büyükse, @thm:hcon-random-turan hangi $n^{-a}$ kuvvetleri için $H = K_4$ durumunda geçerlidir?
2. @lem:hcon-union ispatı, $S(I)$'nin $I$ kümesinin bir alt kümesi olduğunu nerede kullanır?
3. $H$ çizgesi, asılı bir ayrıtı olan bir üçgendir. @prop:hcon-sharp içinde hangi $F$ alt çizgesi kullanılır?
:::

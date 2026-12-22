---
title: Markov bölüntüleri
source: content/N10-dynamical-systems/08-symbolic-dynamics/06-symb-markov.md
source_hash: "118e2c75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$4$'ün ötesindeki lojistik dönüşüm için kodlama bir eşleniklikti. İkiye katlama dönüşümü ve çadır dönüşümü gibi bütün aralığı koruyan dönüşümlerde ise kodlama yalnızca bir yarı eşlenikliktir: sayılabilir bir kümenin noktalarının, yani ikili rasyonellerin, ikişer adı vardır. Bu kısım bir dönüşümü, parçaları parçaların birleşimleri üzerine gönderilen bir aralık bölüntüsüyle kodlar ve aynı fikri Bölüm 4'teki simit üzerindeki kedi dönüşümü için de gösterir.

## İkiye katlama dönüşümü

$D(x) = 2x \bmod 1$, $\mathbb{R}/\mathbb{Z}$ çemberi üzerindeki ikiye katlama dönüşümü olsun. $s \in \Sigma_2$ için $\pi(s)$, ikili basamakları $s_0 s_1 s_2 \ldots$ olan şu sayı olsun:
$$ \pi(s) = \sum_{k = 0}^{\infty} \frac{s_k}{2^{k+1}} \bmod 1 $$
O zaman $\pi(\sigma(s)) = 2 \pi(s) - s_0 \equiv D(\pi(s)) \pmod 1$ olur ve bu @eq:orb-doubling-binary denklemidir. $\pi$ dönüşümü süreklidir, çünkü uzunluğu $n$ olan aynı silindirdeki diziler birbirinden en çok $2^{-n}$ uzaklıktaki sayılara gider. Dönüşüm örtendir, çünkü her sayının bir ikili açılımı vardır. Çemberin $j/2^m$ biçimindeki ikili rasyonelleri dışında birebirdir; bunların iki açılımı vardır, örneğin $\frac12$ için $0111\ldots$ ve $1000\ldots$, $0$ için $\overline{0}$ ve $\overline{1}$. Dolayısıyla $\pi$, @def:orb-conjugacy anlamında $\Sigma_2$ üzerindeki kaydırmadan $D$'ye bir yarı eşleniklik olur, eşleniklik olmaz: çember bağlantılıdır, $\Sigma_2$ ise değildir. $s_k$ sembolü, $D^k(x)$ noktasının $[0, \frac12]$ içinde mi yoksa $[\frac12, 1]$ içinde mi olduğunu kaydeder.

## Aralığın Markov bölüntüleri

::: definition def:symb-markov-partition (Markov bölüntüsü)
$f \colon [0, 1] \to [0, 1]$ sürekli olsun ve $0 = c_0 < c_1 < \cdots < c_m = 1$ için $J_i = [c_{i-1}, c_i]$ aralıkları verilsin. $f$ her $J_i$ üzerinde kesin monotonsa ve $\{ c_0, \ldots, c_m \}$ kümesini kendi içine taşıyorsa, $J_1, \ldots, J_m$ aralıklarına $f$'nin bir **Markov bölüntüsü** (Markov partition) denir. Bölüntünün $M$ geçiş matrisinde $J_j \subseteq f(J_i)$ ise $M_{ij} = 1$, değilse $M_{ij} = 0$ olur.
:::

$f$, $J_i$ üzerinde monoton olduğundan ve uçlarını $c_p$ ve $c_q$ noktalarına taşıdığından, $f(J_i)$ görüntüsü $c_p$ ile $c_q$ arasındaki aralıktır. Bu aralık, $M_{ij} = 1$ olan $J_j$ aralıklarının birleşimidir. Bir $c > 1$ için, $x$ ve $y$ aynı $J_i$ içinde olduğunda $|f(x) - f(y)| \ge c\, |x - y|$ oluyorsa, dönüşüm bölüntü üzerinde genişleyendir.

::: proposition prop:symb-markov-semiconjugacy (Bir Markov bölüntüsünün kodlaması)
$J_1, \ldots, J_m$, $f$'nin geçiş matrisi $M$ olan bir Markov bölüntüsü olsun ve $f$ bu bölüntü üzerinde genişleyen olsun. $\Sigma_M$, $1, \ldots, m$ sembolleri üzerinde @eq:symb-sigma-a içindeki alt kaydırma olsun. Her $s \in \Sigma_M$ için, her $n \ge 0$ için $f^n(\pi(s)) \in J_{s_n}$ koşulunu sağlayan tek bir $\pi(s)$ noktası vardır. $\pi \colon \Sigma_M \to [0, 1]$ dönüşümü sürekli ve örtendir ve $\pi \circ \sigma = f \circ \pi$ sağlanır. Bir $x$ noktasının yörüngesi $c_j$ noktalarından birine rastlamıyorsa, $x$'in $\pi$ altında tek bir ters görüntüsü vardır.
:::

::: proof
$s \in \Sigma_M$ ve $n \ge 0$ olsun. $K_n = J_{s_n}$ alın ve $k = n - 1, \ldots, 0$ için $K_k$, $f(x) \in K_{k+1}$ olan $x \in J_{s_k}$ noktalarının kümesi olsun. $K_{k+1} \subseteq J_{s_{k+1}} \subseteq f(J_{s_k})$ olduğundan ve $f$, $J_{s_k}$ üzerinden $f(J_{s_k})$ üzerine bir homeomorfizma olduğundan, her $K_k$ boş olmayan kapalı bir aralıktır, $f$ onu $K_{k+1}$ üzerine taşır ve $|K_k| \le |K_{k+1}|/c$ olur. Böylece $k \le n$ için $f^k(x) \in J_{s_k}$ olan noktaların kümesi $K^{(n)}(s) = K_0$, uzunluğu en çok $c^{-n}$ olan kapalı bir aralıktır. Bu aralıklar $n$ arttıkça iç içedir, bu yüzden tek bir $\pi(s)$ noktasında kesişir. $s$ ve $t$, $n$-inci yere kadar uyuşuyorsa $\pi(s)$ ve $\pi(t)$ noktaları $K^{(n)}(s)$ içinde birbirinden en çok $c^{-n}$ uzaklıktadır, dolayısıyla $\pi$ süreklidir. $f(\pi(s))$ noktası için her $n$ için $f^n(f(\pi(s))) \in J_{s_{n+1}}$ olur, bu yüzden teklik gereğince bu nokta $\pi(\sigma(s))$ noktasıdır.

$x \in [0, 1]$ olsun. $x \in J_{s_0}$ olacak biçimde $s_0$ seçin. $f^n(x) \in J_{s_n}$ olacak biçimde $s_n$ seçildiğinde, $f^{n+1}(x)$ noktası $f(J_{s_n})$ içindedir. Bu küme, $M_{s_n j} = 1$ olan $J_j$ aralıklarının birleşimidir, bu yüzden bunların arasından $f^{n+1}(x) \in J_{s_{n+1}}$ olan $s_{n+1}$ seçilebilir. Bu, $\pi(s) = x$ olan bir $s \in \Sigma_M$ verir. $x$'in yörüngesi hiçbir $c_j$ noktasına rastlamıyorsa, her $f^n(x)$ tek bir $J_i$'nin içinde yer alır, dolayısıyla seçimler zorunludur.
:::

$T(x) = 1 - |2x - 1|$ çadır dönüşümünde $0, \frac12, 1$ noktalarıyla verilen iki aralığın ikisi de $[0, 1]$ üzerine taşınır, geçiş matrisi yalnızca $1$'lerden oluşur ve $T$, $c = 2$ ile genişleyendir. Bu yüzden $\pi$ kodlama dönüşümü, $\Sigma_2$ üzerindeki tam kaydırmadan $T$ üzerine ve @prop:orb-tent-logistic aracılığıyla $\mu = 4$ olan lojistik dönüşüm üzerine bir yarı eşleniklik olur. $0, \frac12, \frac23, 1$ noktaları daha ince bir Markov bölüntüsü verir, çünkü $T(\frac12) = 1$, $T(1) = 0$ ve $T(\frac23) = \frac23$ olur. Bu bölüntü @fig:symb-markov içindeki resimde çizilmiştir.

::: figure fig:symb-markov {fig=n10-symb-markov panels=2 width=1.0}
Çadır dönüşümünün bir Markov bölüntüsü. (a) $T$'nin grafiği ve iki eksen üzerinde $0, \frac12, \frac23, 1$ noktaları. Bu noktalar $[0, 1]$ aralığını $J_1 = [0, \frac12]$, $J_2 = [\frac12, \frac23]$ ve $J_3 = [\frac23, 1]$ aralıklarına böler. Burada $T(J_1) = J_1 \cup J_2 \cup J_3$, $T(J_2) = J_3$ ve $T(J_3) = J_1 \cup J_2$ olur. (b) @eq:symb-tent-matrix içindeki geçiş matrisi $M$'nin çizgesi.
:::

Geçiş matrisi şöyledir:
$$ M = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 0 & 1 \\ 1 & 1 & 0 \end{bmatrix} . $$ {#eq:symb-tent-matrix}
Üç aralığın uzunlukları $(\frac12, \frac16, \frac13)$, $M$'nin $2$ özdeğerine ait bir özvektörünü oluşturur, çünkü $T$ her $J_i$ aralığının uzunluğunu ikiye katlar ve $(M\ell)_i$, $T(J_i)$ aralığının uzunluğudur. $M$'nin özdeğerleri $2$, $-1$ ve $0$'dır, bu yüzden $\operatorname{tr} M^n = 2^n + (-1)^n$ olur. Çadır dönüşümünün $T^n(x) = x$ olan $2^n$ noktası vardır ve bu başka bir sayıdır. Fark, yörüngeleri bölüntü noktalarına rastlayan noktalardan gelir. $\frac23$ sabit noktası $J_2$ ve $J_3$ içinde yer alır ve $M_{22} = M_{33} = 0$ olduğundan kodları $\overline{23}$ ve $\overline{32}$ dizileridir: periyodu $2$ olan iki nokta vardır, sabit nokta yoktur. Yarı eşleniklik, küçük bir kümede periyodik noktaların sayılarını değiştirir ve @exr:symb-tent-markov alıştırması bu değişimi sayar.

## Kedi dönüşümü

Bölüm 4'teki kedi dönüşümü, $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ matrisiyle verilen, $\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerindeki dönüşümdür. Özdeğerleri $\lambda = \varphi^2 = 2.618$ ve $\lambda^{-1}$, birim özvektörleri $u = (\varphi, 1)/\nu$ ve $v = (-1, \varphi)/\nu$ olur; burada $\nu = \sqrt{\varphi^2 + 1}$. Dönüşüm, $u$ boyunca $\lambda$ çarpanıyla uzatır ve $v$ boyunca $\lambda^{-1}$ çarpanıyla kısaltır. Adler ve Weiss, kenarları $u$ ve $v$ boyunca olan iki dikdörtgenden oluşan bir Markov bölüntüsü buldu [@adler1970]. $R_1$, köşesi $0$ ve kenarları $(\varphi/\nu) u$ ile $(\varphi/\nu) v$ olan kare olsun. $R_2$ ise köşesi $(\varphi/\nu) v$ ve kenarları $(1/\nu) u$ ile $(1/\nu) v$ olan kare olsun. Alanlarının toplamı $(\varphi^2 + 1)/\nu^2 = 1$ eder; bu kareler @fig:symb-cat-markov içindeki resimde çizilmiştir.

::: figure fig:symb-cat-markov {fig=n10-symb-cat-markov panels=2 width=1.0}
Kedi dönüşümünün Markov bölüntüsü. (a) Kenarları kararsız yön $u$ ve kararlı yön $v$ boyunca olan $R_1$ ve $R_2$ kareleri, birim karenin yanında. İkisi birlikte $\mathbb{Z}^2$'nin bir temel bölgesini oluşturur. (b) $A(R_1)$ ve $A(R_2)$ görüntüleri, yani $u$ boyunca uzanan uzun ince dikdörtgenler, $R_1$ ve $R_2$'nin ötelemeleriyle yapılan düzlem döşemesinin üzerinde. $A(R_1)$ görüntüsü, $R_1$'in iki ötelemesini ve $R_2$'nin bir ötelemesini baştan başa keser. $A(R_2)$ ise her birinin birer ötelemesini keser.
:::

$R_1$ ve $R_2$'nin $\mathbb{Z}^2$ ile ötelemeleri düzlemi döşer, bu yüzden iki kare simit üzerinde bir bölüntüye izdüşürülür. @fig:symb-cat-markov içindeki resimde görüldüğü gibi her $A(R_i)$ görüntüsü izdüşürülmüş $R_j$ dikdörtgenlerini $u$ boyunca bir kenardan öbür kenara tam şeritlerle keser; şeritlerin sayısı $M_{ij}$ olur, burada $M$ şu matristir:
$$ M = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix} . $$
Bu, iki boyutlu Markov özelliğidir: görüntüler parçaları genişleyen yön boyunca tamamen keser. Bir noktayı, yörüngesinin zamanda ileri ve geri uğradığı şeritlerin dizisiyle kodlayın. Bu, beş ayrıtı beş şeridi etiketleyen, $M$'nin iki yönlü ayrıt kaydırmasını verir (@exr:symb-edge-shift). Aynı zamanda simit üzerine, sınırların yörüngeleri dışında birebir olan bir yarı eşleniklik de verir [@adler1970]. İspat, @prop:symb-markov-semiconjugacy ispatının iki yönde uygulanmasıdır ve iç içe aralıkların yerine iç içe dikdörtgenler kullanılır; Bölüm 9 bunu at nalı için verir. $M^n$'nin izi $\lambda^n + \lambda^{-n}$ iken kedi dönüşümünün $A^n x = x$ olan $\lambda^n + \lambda^{-n} - 2$ noktası vardır; çadır dönüşümünde olduğu gibi farkı sınırlar yaratır.

::: check chk:symb-markov
1. İkiye katlama dönüşümünde $s = \overline{01}$ için $\pi(s)$ noktasını bulun ve $D$'nin onu $\pi(\overline{10})$ noktasına taşıdığını kontrol edin.
2. $[0, 1]$ aralığının $0, \frac13, 1$ noktalarıyla bölüntüsü, çadır dönüşümünün bir Markov bölüntüsü müdür?
3. @eq:symb-tent-matrix matrisi için $\operatorname{tr} M^2$ değerini hesaplayın ve onun saydığı, $T^2(x) = x$ olan noktaların kodlarını sıralayın.
:::

---
title: "Çözümler"
source: content/C6-signal-processing/09-sparse-representations/solutions.md
source_hash: "f685de85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sprs-opening
1. $\lVert x \rVert_0 = 2$ ve $\sigma_1(x) = 3$'tür: $-4$ elemanını tutarız.
2. Hata yalnızca elemanların büyüklüklerine bağlıdır ve bir permütasyon onları değiştirmez.
3. $\frac{6}{2 \sqrt k} \le \frac12$, $\sqrt k \ge 6$ için sağlanır, dolayısıyla $36$ terim yeter.
:::

::: answer chk:sprs-approximation
1. $[0, \frac12)$ üzerinde $f = 1$, $[\frac12, 1)$ üzerinde $0$ olsun. Sabit terimin katsayısı $\frac12$, $\psi_{0,0}$'ın katsayısı $\frac12$'dir. Ötekilerin hepsi $0$'dır, çünkü $f$ onların aralıklarında sabittir.
2. @eq:sprs-fourier-jump bağıntısının sağ tarafı $0$'dır. Demek ki $K \lVert f - f_K \rVert^2 \to 0$'dır ve hata $K^{-1/2}$'den daha hızlı düşer.
3. Uçlar arasındaki, $t = 1$'deki $3$'ten $t = 0$'daki $0$'a olan, $3$ yüksekliğindeki sıçramayı.
:::

::: answer chk:sprs-denoising
1. Değeri $y$'nin ortalaması olan sabit vektörü.
2. $0$'a doğru, $\lambda$ kadar.
3. $\sigma$'nın tahmini on katına çıkar, dolayısıyla $\lambda = 18.5$ olur. Sonuç da $10$ ile çarpılır.
4. Sıçramalar en ince düzeyde birkaç büyük katsayı verir. Bunların kareleri standart sapmaya girer ve onu çok fazla büyütebilir. Ortanca yalnızca kaç katsayının büyük olduğunu sayar.
:::

::: answer chk:sprs-dictionary
1. $|\langle a, -a \rangle| = 1$ olduğundan $\mu = 1$'dir ve spark $2$'dir.
2. Spark, biricikliği yalnızca sıfırdan farklı $\frac{m+1}{2}$'den az eleman için garanti eder. Düzlemde, hiçbir ikisi paralel olmayan üç vektör için spark $3$'tür. Bunların hiçbirine paralel olmayan bir $y$ vektörünün, sıfırdan farklı $2$ elemanı olan üç gösterimi vardır.
3. $\frac12(1 + 10) = 5.5$, dolayısıyla $k = 5$'e kadar.
4. Hayır. Welch sınırı $\sqrt{\frac{90}{10 \cdot 99}} = 0.302$'dir.
:::

::: answer chk:sprs-uncertainty
1. O zaman $\mu = 1$'dir ve teorem $pq \ge 1$ der; bu, her $y \ne 0$ için doğrudur. Ortak vektör için $p = q = 1$'dir.
2. En az $25$'i, çünkü $\mu = \frac1{10}$ ve $4p \ge 100$'dür.
3. @eq:sprs-uncertainty-step bağıntısının sonundaki $\sum_j |\beta_j|^2 = \lVert y \rVert^2$ eşitliği.
:::

::: answer chk:sprs-hardness
1. $\frac{N(N-1)}{2}$ tane iki sütunlu küme vardır, dolayısıyla sayıları yaklaşık $4$ katına çıkar.
2. Her eleman üçlülerin ikisinde olduğundan $x = (\frac12, \frac12, \frac12, \frac12)$.
3. $3q$ denklemi toplayın. Her sütunda üç tane 1 vardır, dolayısıyla $3 \sum_j x_j = 3q$ ve $\sum_j x_j = q$ olur.
:::

::: answer chk:sprs-greedy
1. Büyüklüğü en büyük olan elemanları. Artık her adımda bir katsayı yitirir, dolayısıyla $n$ adımdan sonra $n$ terimli en iyi bir yaklaşım elde ederiz.
2. $0$'dır, çünkü $\mathbb{K}^m$ üzerine izdüşüm $y$'nin kendisidir.
3. $\frac12(1 + 20) = 10.5$, dolayısıyla $10$'a kadar.
:::

::: answer chk:sprs-basis-pursuit
1. Biricik gösterimi, $x = A^* y$'yi.
2. Desteği $S$ olan ve işaretleri $x$'inkilerle aynı olan bütün vektörler için. Elemanların büyüklükleri önemli değildir.
3. $h \ne 0$ ile $A_S h = 0$ olduğunu varsayın ve $h$'yi sıfırlarla genişletin. Küçük $|t|$ için $j \in S$ olan $x_j + t h_j$ elemanlarının işaretleri $x_j$'lerin işaretleridir. Demek ki $\lVert x + th \rVert_1 = \lVert x \rVert_1 + t \sum_{j \in S} \operatorname{sign}(x_j) h_j$'dir. $t > 0$ için ya da $t < 0$ için bu en çok $\lVert x \rVert_1$'dir ve $A(x + th) = Ax$'tir. Demek ki $x$ biricik çözüm değildir.
:::

::: answer chk:sprs-learning
1. Bu koşul olmadan $D$'yi bir sayıyla çarpıp $X$'i ona bölebilirdik. Ayrıca açgözlü seçim $|\langle d_j, r \rangle|$ çarpımlarını karşılaştırır; bu yalnızca eşit uzunluktaki sütunlar için anlamlıdır.
2. $D$'nin sütunları $\frac{y_i}{\lVert y_i \rVert}$'dir ve $X$, elemanları $\lVert y_i \rVert$ olan bir köşegen matristir. Hata $0$'dır.
3. Adım 1. Açgözlü yöntemin $k$ elemanlı en iyi kodu bulması gerekmez, dolayısıyla yeni bir kod eskisinden kötü olabilir.
:::

::: answer chk:sprs-link-d12
1. Matrisin satırları $(1,0,0)$, $(1,0,0)$, $(1,1,0)$, $(0,1,1)$, $(0,1,1)$, $(0,0,1)$'dir. Vektör $\mathbf{1} \in \mathbb{R}^6$, sayı $k = 2$'dir. $x = (1, 0, 1)$ ile cevap evettir.
2. $k = q$ sayısı girdiyle büyür. Sabit tutulan $k$ için bir program en çok $k$ sütunlu bütün kümeleri test edebilir ve bunların sayısı en çok $(N+1)^k$'dir.
3. En büyük çarpım $\frac13$'tür, dolayısıyla $\mu = \frac13$ ve $\frac12(1 + 3) = 2$'dir. Teoremler yalnızca $k = 1$'e uygulanır.
:::

## Çözümler

::: solution exr:sprs-two-entries
Büyüklüğü en büyük olan elemanları tutun: $(5, 0, 0, 3, 0)$. Hata $\sqrt{1 + 4} = \sqrt5 = 2.236$'dır. 1-normu $11$'dir ve sınır $\frac{11}{2\sqrt2} = 3.889$'dur.
:::

::: solution exr:sprs-soft
$S_1(c) = (2, 0, -1, 0.2)$'dir. $u = c$'de değer $\lVert c \rVert_1 = 6.7$'dir. Sonuçta $\frac12(1 + 0.25 + 1 + 1) + 3.2 = 4.825$'tir. Demek ki $1.875$ kadar düşer.
:::

::: solution exr:sprs-three-vectors
Her çarpım $\cos 120^\circ = -\frac12$'dir, dolayısıyla $\mu = \frac12$'dir. Bu, $m = 2$, $N = 3$ için Welch sınırıdır. Vektörlerin hiçbir ikisi paralel değildir ve üçü bağımlıdır (toplamları $0$'dır). Demek ki spark $3$'tür ve $1 + \frac1\mu = 3$ de bir eşitliktir.
:::

::: solution exr:sprs-equality
Hata $\sqrt{k a^2} = a \sqrt k$'dir ve sınır $\frac{2ka}{2\sqrt k} = a \sqrt k$'dir.

Şimdi bir $x \ne 0$ için eşitlik olsun. O zaman @thm:sprs-stechkin teoreminin ispatında $\alpha = \beta > 0$'dır ve $j > k$ olan her $c_j > 0$, $c_1, \dots, c_k$'nin $\frac\alpha k$ ortalamasına eşittir. Böyle bir $j$ vardır, dolayısıyla $c_k \ge c_{k+1} = \frac\alpha k$'dir ve $c_1, \dots, c_k$'nin hiçbiri ortalamalarından büyük olamaz. Demek ki sıfırdan farklı bütün elemanların büyüklüğü aynı $a$'dır. Son olarak $\beta = \alpha = ka$, ilk $k$ tanesinden sonra sıfırdan farklı tam $k$ eleman verir. Demek ki eşitlik yalnızca bu $x$'ler ve $x = 0$ için geçerlidir.
:::

::: solution exr:sprs-vandermonde
Farklı $t_i, t_j, t_l$ ile üç sütun, determinantı $(t_j - t_i)(t_l - t_i)(t_l - t_j) \ne 0$ olan bir Vandermonde matrisi oluşturur (@prop:itp-vandermonde-det). Demek ki herhangi üç sütun bağımsızdır ve $\mathbb{R}^3$'te dört vektör bağımlıdır. Spark $4$'tür. $N > m$ ile $(1, t_j, \dots, t_j^{m-1})$ sütunları için aynı akıl yürütme, olanaklı en büyük değer olan $m + 1$'i verir.
:::

::: solution exr:sprs-sum
$(p - q)^2 \ge 0$ olduğundan $(p + q)^2 \ge 4pq \ge \frac{4}{\mu^2}$'dir. Karekök alın. İkisi de, ancak ve ancak $p = q = \frac1\mu$ ise eşitliktir. $p + q = \frac2\mu$ ise zincir $p = q$ ve $pq = \frac1{\mu^2}$ verir. Tarak bir örnektir.
:::

::: solution exr:sprs-two-steps
$y$'nin sütunlarla çarpımları $2, 1, 4$ ve $\frac13(4 + 1 + 8) = \frac{13}{3}$'tür. En büyüğü sonuncusudur, dolayısıyla $x^{(1)} = (0, 0, 0, \frac{13}3)$ ve şu geçerlidir:
$$ r_1 = (2, 1, 4) - \tfrac{13}{9} (2, 1, 2) = \tfrac19 (-8, -4, 10) . $$
$r_1$'in en büyük çarpımı $a_3$'e aittir. $a_3$ ve $a_4$ ile en küçük kareler probleminin kesin çözümü $y = 2 a_3 + 3 a_4$'tür. Demek ki $r_2 = 0$ ve $x^{(2)} = (0, 0, 2, 3)$'tür.
:::

::: solution exr:sprs-lp
Bilinmeyen $(u, v) \in \mathbb{R}^{2N}$, maliyet vektörü $(1, \dots, 1)$, matris $(A \ -A)$ ve sağ taraf $y$'dir.

Olurlu bir $(u, v)$ için $x = u - v$ vektörü $Ax = y$ ve $|x_j| \le u_j + v_j$ koşullarını sağlar, dolayısıyla $\lVert x \rVert_1$ en çok maliyet kadardır. Tersine, $Ax = y$ için $u_j = \max(x_j, 0)$ ve $v_j = \max(-x_j, 0)$ olsun. Bu, maliyeti $\lVert x \rVert_1$ olan olurlu bir noktadır. Demek ki iki problemin minimumu aynıdır. $(u, v)$ bir çözümse $\lVert u - v \rVert_1$ en çok minimum kadardır, dolayısıyla $u - v$ taban takibini çözer. $x$ taban takibini çözüyorsa yukarıdaki çift doğrusal programı çözer.

Standart biçimdeki bir doğrusal programın bir çözümü varsa, temel olurlu çözüm olan bir çözümü de vardır. @prop:lpsx-bfs-extreme gereğince $(A \ -A)$'nın, bu çözümün pozitif elemanlarına karşılık gelen sütunları bağımsızdır; dolayısıyla bunlar en çok $m$ tanedir ve $x = u - v$'nin sıfırdan farklı en çok $m$ elemanı vardır.
:::

::: solution exr:sprs-risk-limit
@thm:sprs-oracle teoreminin ispatı gereğince $R(\theta) = \mathbb{E}(w - b_\theta(w))^2$'dir; burada $b_\theta(w)$, $\pm\lambda$'da kesilmiş $\theta + w$'dir. Sabit tutulan her $w$ ve bütün $\theta \ge \lambda - w$ için $b_\theta(w) = \lambda$'dır. Ayrıca $(w - b_\theta(w))^2 \le (|w| + \lambda)^2$'dir ve bunun beklenen değeri sonludur. Baskın yakınsaklık gereğince $R(\theta) \to \mathbb{E}(w - \lambda)^2 = 1 + \lambda^2$ olur. Demek ki @eq:sprs-risk-large sınırı iyileştirilemez. $N = 1024$ için $\theta = 8$'deki risk, $14.8629$ limitiyle dört ondalık basamağa kadar zaten uyuşur.
:::

::: solution exr:sprs-symmetry
$P$, sütunların sırasını değiştiren ve bazılarının işaretini değiştiren bir matris olsun. O zaman $P P^{\mathsf T} = I$'dır, dolayısıyla $(DP)(P^{\mathsf T}X) = DX$ olur. $DP$'nin sütunlarının normu $1$'dir ve $P^{\mathsf T} X$'in sütunlarının sıfırdan farklı elemanlarının sayısı $X$'inkilerle aynıdır. Demek ki $(DP, P^{\mathsf T} X)$ bir çözümdür. Böyle $2^N N!$ tane $P$ matrisi vardır. Bunların ikisi yalnızca $D$'nin iki sütunu eşit ya da birbirinin ters işaretlisiyse aynı $DP$'yi verir. $N = 8$ için sayı $256 \cdot 40\,320 = 10\,321\,920$'dir.
:::

::: solution exr:sprs-welch
$G = A^* A$ olsun. $G$, özdeğerleri negatif olmayan bir Hermitsel matristir ve rankı en çok $m$'dir. $\lambda_1, \dots, \lambda_m \ge 0$, $N - m$ sıfır dışında, özdeğerleri olsun. $G$'nin izi $\langle a_i, a_i \rangle = 1$ sayılarının toplamıdır, dolayısıyla $\sum_l \lambda_l = N$'dir. $G^2$'nin izi $\sum_l \lambda_l^2$'dir ve aynı zamanda $\sum_{i,j} |\langle a_i, a_j \rangle|^2$'dir. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ N^2 = \Big( \sum_{l=1}^{m} \lambda_l \Big)^2 \le m \sum_{l=1}^{m} \lambda_l^2 = m \sum_{i,j} |\langle a_i, a_j \rangle|^2 \le m \big( N + N(N-1) \mu^2 \big) . $$
$\mu^2$ için çözerek $\mu^2 \ge \frac{N^2/m - N}{N(N-1)} = \frac{N - m}{m(N-1)}$ elde ederiz.

Eşitlik, ancak ve ancak iki adım da eşitlikse geçerlidir. İkincisi, ancak ve ancak $i \ne j$ olan bütün çarpımların büyüklüğü $\mu$ ise eşitliktir. Birincisi, ancak ve ancak bütün $\lambda_l$'ler eşitse, yani $\lambda_l = \frac Nm$ ise eşitliktir. $AA^*$ matrisinin sıfırdan farklı özdeğerleri $G$'ninkilerle aynıdır ve boyutu $m \times m$'dir. Demek ki bu, $AA^* = \frac Nm I$ demektir.
:::

::: solution exr:sprs-largest-noise
$s \ge t > 0$ için $1 \le \frac st$'dir, dolayısıyla şu geçerlidir:
$$ \mathbb{P}(w > t) = \frac{1}{\sqrt{2\pi}} \int_t^\infty e^{-s^2/2} \, ds \le \frac{1}{t\sqrt{2\pi}} \int_t^\infty s e^{-s^2/2} \, ds = \frac{1}{t \sqrt{2\pi}} e^{-t^2/2} . $$
$t = \sqrt{2 \log N}$ ile $e^{-t^2/2} = \frac1N$ olur. $w_i > t$ ve $-w_i > t$ biçimindeki $2N$ olaya uygulanan birleşim sınırı (@thm:union-bound) gereğince şu geçerlidir:
$$ \mathbb{P}\big( \max_i |w_i| > t \big) \le 2N \cdot \frac{1}{\sqrt{2 \log N} \sqrt{2\pi}} \cdot \frac1N = \frac{1}{\sqrt{\pi \log N}} . $$
:::

::: solution exr:sprs-certificate
$Az = y$ olsun. Her $j$ için $|\langle a_j, \nu \rangle| \le 1$ olduğundan şu geçerlidir:
$$ \langle \nu, y \rangle = \sum_j z_j \langle a_j, \nu \rangle \le \sum_j |z_j| |\langle a_j, \nu \rangle| \le \lVert z \rVert_1 . $$
$z = x$ için yalnızca $j \in S$ indisleri katkı yapar ve $x_j \langle a_j, \nu \rangle = x_j \operatorname{sign}(x_j) = |x_j|$'dir. Demek ki $\langle \nu, y \rangle = \lVert x \rVert_1$'dir ve $x$ bir çözümdür.

$z$ herhangi bir çözüm olsun. O zaman yukarıdaki bütün adımlar $z$ için eşitliktir. Bir $j \notin S$ için $z_j \ne 0$ ise $|\langle a_j, \nu \rangle| < 1$ olduğundan son adım kesin eşitsizliktir. Demek ki $z$'nin desteği $S$ içindedir ve $A_S z_S = y = A_S x_S$'dir. $A_S$'nin sütunları bağımsızdır, dolayısıyla $z = x$ olur.

Örnek için $a_1 = (1, 0)$, $a_2 = (0, 1)$, $a_3 = (0, -1)$ sütunlarını ve $x = (1, 1, 0)$'ı alın. $\nu = (1, 1)$ vektörünün çarpımları $1, 1, -1$'dir. $y = (1, 1) = a_1 + a_2 = a_1 - a_3$ için $(1, 1, 0)$ ve $(1, 0, -1)$ vektörlerinin ikisi de, 1-normu $2$ olan çözümlerdir.
:::

::: solution exr:sprs-greedy-fails
1. $y = (1, 1, 0)$'ın sütunlarla çarpımları $1, 1, \frac43, -\frac13$'tür, dolayısıyla ilk seçim $a_3$'tür. O zaman $r_1 = y - \frac49(2, 2, 1) = \frac19(1, 1, -4)$ olur ve çarpımları $\frac19, \frac19, 0, \frac{7}{27}$'dir. İkinci seçim $a_4$'tür. $r_2$ artığı $a_3$ ve $a_4$'e ortogonaldir, dolayısıyla $(-2, 5, -6)$'nın bir katıdır ve üçüncü seçim $a_2$'dir. Üç sütun bağımsızdır ve $y = \frac35 a_2 + \frac65 a_3 + \frac35 a_4$'tür. Demek ki yöntem, sıfırdan farklı üç elemanı olan $(0, \frac35, \frac65, \frac35)$'i döndürür. $(1, 1, 0, 0)$'ı bulmaz.
2. $\nu_1 = \nu_2 = 1$ gerekir. O zaman $\langle a_3, \nu \rangle = \frac13(4 + \nu_3)$ ve $\langle a_4, \nu \rangle = \frac13(-1 - 2\nu_3)$ olur. $\nu_3 = -\frac32$ için bunlar $\frac56$ ve $\frac23$'tür. Demek ki $\nu = (1, 1, -\frac32)$ bir dual sertifikadır ve @prop:sprs-dual-certificate gereğince taban takibi $(1, 1, 0, 0)$'ı döndürür. 1-normu $2$'dir, açgözlü sonucunki ise $\frac{12}5$'tir.
:::

::: solution exr:sprs-exact-recovery
$\rho = \max_{j \notin S} \lVert A_S^+ a_j \rVert_1 < 1$ olsun.

1. $r \ne 0$, $A_S$'nin gerdiği uzayda bir artık olsun. $A_S A_S^+$ matrisi bu uzay üzerine dik izdüşümdür, dolayısıyla $r = (A_S A_S^+)^* r = (A_S^+)^* A_S^* r$'dir. $j \notin S$ için buradan $\langle a_j, r \rangle = \langle A_S^+ a_j, A_S^* r \rangle$ çıkar, dolayısıyla şu geçerlidir:
$$ |\langle a_j, r \rangle| \le \lVert A_S^+ a_j \rVert_1 \max_{i \in S} |\langle a_i, r \rangle| \le \rho \max_{i \in S} |\langle a_i, r \rangle| . $$
$r \ne 0$ gerilen uzayda olduğundan maksimum pozitiftir. Demek ki yöntem $S$'nin bir indisini seçer ve sonraki artık yine gerilen uzaydadır. Seçilen indisler birbirinden farklıdır. $A_S$'nin sütunları bağımsız olduğundan $y$'nin, desteği $S$ içinde olan yalnız bir gösterimi vardır ve $x_S$'nin $|S|$ elemanının hepsi sıfırdan farklıdır. Demek ki $S$'nin bütün indisleri seçilmeden önce artık $0$ değildir ve $|S|$ adımdan sonra sonuç $x$'tir.
2. $Az = Ax$ ve $z \ne x$ olsun. O zaman, $A_S$'nin sütunları bağımsız olduğundan, bir $j \notin S$ için $z_j \ne 0$'dır. $x_S = A_S^+ A z = \sum_j z_j A_S^+ a_j$'dir. $j \in S$ için $A_S^+ a_j$ vektörü, 1-normu $1$ olan bir birim vektördür; $j \notin S$ için 1-normu en çok $\rho < 1$'dir. Demek ki $\lVert x \rVert_1 \le \sum_j |z_j| \lVert A_S^+ a_j \rVert_1 < \lVert z \rVert_1$'dir.
3. $k = |S|$ ve $A_S^* A_S = I + H$ olsun. $H$'nin köşegeni $0$'dır ve öteki elemanlarının büyüklüğü en çok $\mu$'dür. Demek ki $\lVert Hc \rVert_1 \le (k-1)\mu \lVert c \rVert_1$ ve $\lVert (I + H) c \rVert_1 \ge (1 - (k-1)\mu) \lVert c \rVert_1$'dir. Burada $(k-1)\mu < 1$'dir, dolayısıyla $I + H$ tersinirdir ve $A_S$'nin sütunları bağımsızdır. $j \notin S$ için $\lVert A_S^* a_j \rVert_1 \le k\mu$'dür, dolayısıyla şu geçerlidir:
$$ \lVert A_S^+ a_j \rVert_1 = \lVert (I + H)^{-1} A_S^* a_j \rVert_1 \le \frac{k\mu}{1 - (k-1)\mu} . $$
Bu, ancak ve ancak $(2k-1)\mu < 1$ ise $1$'den küçüktür.
:::

::: solution exr:sprs-donoho-elad
1. $Az = Ax$, $h = z - x \ne 0$ olsun ve $S$, $\operatorname{supp} x$'i içeren $k$ indislik bir küme olsun. @lem:sprs-null-vector lemmasının ispatındaki gibi $|h_i| \le \sum_{j \ne i} |g_{ij}| |h_j|$'dir. Bunu $i \in S$ üzerinden topluyor ve toplamların sırasını değiştiriyoruz. Bir $j \in S$ indisi $\sum_{i \in S, i \ne j} |g_{ij}| \le M(k-1)$ çarpanını, $j \notin S$ ise $\sum_{i \in S} |g_{ij}| \le M(k)$ çarpanını alır. $s = \sum_{j \in S} |h_j|$ ve $t = \sum_{j \notin S} |h_j|$ olsun. O zaman şu geçerlidir:
$$ s \le M(k-1) s + M(k) t , \quad \text{dolayısıyla} \quad (1 - M(k-1)) s \le M(k) t . $$
Varsayım gereğince $M(k) < 1 - M(k-1)$'dir. $t = 0$ ise $s = 0$ ve $h = 0$ olur; bu dışlanmıştır. Demek ki $t > 0$ ve $s < t$'dir. @eq:sprs-bp-step içindeki gibi $\lVert z \rVert_1 \ge \lVert x \rVert_1 + t - s > \lVert x \rVert_1$ olur.
2. Her $|g_{ij}|$ sayısı en çok $\mu$'dür, dolayısıyla $M(k) + M(k-1) \le (2k-1)\mu$'dür. Bu, $k < \frac12(1 + \frac1\mu)$ için $1$'den küçüktür. Aynı akıl yürütme $k = \lVert x \rVert_0$ ile teoremi verir.
3. Koşul $M(k) < \frac12$'dir. $M(k-1) \le M(k)$ olduğundan $M(k) + M(k-1)$ toplamı $1$'den küçüktür.
:::

::: solution exr:sprs-compute
`examples/C6/sparse/sparse_test.go` içindeki `TestRecovery` testi deneyi çalıştırır ve `SPARSE_ALL=1` ile bütün oranları yazdırır. Tablo, her yöntemin $50$ vektörden kaçını bulduğunu gösterir.

| $k$ | açgözlü, büyüklükler $1$ ile $2$ arası | taban takibi, büyüklükler $1$ ile $2$ arası | açgözlü, azalan büyüklükler | taban takibi, azalan büyüklükler |
| --- | --- | --- | --- | --- |
| $9$ | $50$ | $50$ | $50$ | $50$ |
| $12$ | $49$ | $50$ | $50$ | $50$ |
| $15$ | $46$ | $50$ | $50$ | $50$ |
| $17$ | $33$ | $50$ | $50$ | $50$ |
| $18$ | $34$ | $50$ | $50$ | $49$ |
| $19$ | $22$ | $50$ | $50$ | $49$ |
| $20$ | $23$ | $50$ | $50$ | $46$ |
| $21$ | $17$ | $47$ | $50$ | $43$ |
| $22$ | $8$ | $45$ | $50$ | $41$ |
| $23$ | $5$ | $43$ | $50$ | $38$ |
| $24$ | $5$ | $32$ | $50$ | $29$ |
| $25$ | $0$ | $26$ | $50$ | $31$ |
| $26$ | $1$ | $23$ | $50$ | $24$ |
| $28$ | $0$ | $10$ | $50$ | $13$ |
| $30$ | $0$ | $5$ | $50$ | $12$ |

$1$ ile $2$ arasındaki büyüklükler için iki yöntem de $k = 9$'a kadar bütün vektörleri bulur. Açgözlü yöntemin oranı $k = 19$'da, taban takibininki $k = 26$'da yarının altına düşer.

$1, \frac45, (\frac45)^2, \dots$ büyüklükleriyle sıralama tersine döner. Açgözlü yöntem $k = 30$'a kadar bütün vektörleri bulur, taban takibi ise $k = 26$'da yarının altına düşer. Her adımda en büyük eleman öne çıkar, dolayısıyla açgözlü seçim kolaydır. Taban takibi $x$'in yalnızca desteğine ve işaretlerine bağlıdır, büyüklüklere bağlı değildir (bkz. @prop:sprs-dual-certificate).
:::

::: solution exr:sprs-lean
Mathlib'de, bir küme üzerinden sonlu toplamlar için eşitsizlik `sq_sum_le_card_mul_sum_sq` adıyla vardır.

```lean
import Mathlib

example (n : ℕ) (x : Fin n → ℝ) :
    (∑ i, x i) ^ 2 ≤ n * ∑ i, x i ^ 2 := by
  simpa using sq_sum_le_card_mul_sum_sq (s := Finset.univ) (f := x)
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.

Bu, bütün elemanları 1 olan bir vektörle Cauchy-Schwarz eşitsizliğidir. Onu @eq:sprs-uncertainty-step içinde $q$ tane $|\beta_j|$ sayısı için, Welch sınırının ispatında ise $m$ özdeğer için kullanırız.
:::

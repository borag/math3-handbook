---
title: "Dejenere çekirdeklerle en iyi yaklaşım"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/03-hske-schmidt.md
source_hash: "67a091c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dejenere bir çekirdek, sonlu sayıda çarpımın toplamıdır: $a_j \in L^2(J)$ ve $b_j \in L^2(I)$ ile $h(x, y) = \sum_{j=1}^N a_j(x) \overline{b_j(y)}$. Operatörü $H f = \sum_j \langle b_j, f \rangle a_j$'nin rankı en çok $N$'dir. Tersine, rankı en çok $N$ olan sınırlı bir $H$ operatörünün böyle bir çekirdeği vardır: görüntü kümesinin bir $a_1, \dots, a_r$ ortonormal tabanını ve $b_j = H^* a_j$'yi alın. $h$'nin rankı en çok $N$'dir deriz. Dejenere bir çekirdekle bir integral denklemi, @prop:fdet-degenerate önermesindeki gibi, $N$ doğrusal denklemden oluşan bir sisteme dönüşür. Bu yüzden böyle çekirdeklerin $k$'ye ne kadar yaklaşabildiğini bilmek istiyoruz.

Tekil değer açılımının ilk $N$ terimi bir adaydır. Erhard Schmidt 1907'de hiçbir şeyin bundan daha iyi olmadığını ispatladı.

::: theorem thm:hske-schmidt (Schmidt'in yaklaşım teoremi) {lean="none: the library has no Schmidt expansion of a compact operator"}
$k \in L^2(J \times I)$'nın tekil değer açılımı @eq:hske-expansion olsun ve $N \ge 0$ olsun. Rankı en çok $N$ olan her dejenere $h$ çekirdeği için
$$ \lVert k - h \rVert_{L^2(J \times I)} \ge \Big( \sum_{n > N} s_n^2 \Big)^{1/2} , $$ {#eq:hske-best-error}
olur ve $k_N = \sum_{n \le N} s_n \tilde e_n \overline{e_n}$ eşitliği verir. $N \ge 1$ ve $s_N > s_{N+1}$ ise $k_N$, eşitliği veren tek çekirdektir. Burada $K$'nin $n$'den az tekil değeri varsa $s_n = 0$'dır.
:::

::: proof
Plan şudur: $h$'nin görüntü kümesine izdüşürürüz ve izdüşümün her $\tilde e_n$'nin ne kadarını yakalayabildiğini karşılaştırırız.

$k_N$ için eşitlik, @eq:hske-expansion ifadesinin bir parçasıdır. $H$, çekirdeği $h$ olan operatör, $M \subset L^2(J)$, $H$'nin görüntü kümesini içeren $N$ boyutlu bir alt uzay ve $P$, $M$ üzerine ortogonal izdüşüm olsun. $(e_n)$'yi, $K$ operatörünün çekirdeğinin (sıfır uzayının) bir $(z_m)$ ortonormal tabanıyla $L^2(I)$'nın bir tam ortonormal sistemine tamamlayın. $(I - P) H = 0$ olduğundan bu sistemin her $v$ vektörü için $\lVert (K - H) v \rVert \ge \lVert (I - P)(K - H) v \rVert = \lVert (I - P) K v \rVert$ olur. Karelerin toplamı şudur:
$$ \lVert k - h \rVert^2 = \lVert K - H \rVert_{\mathrm{HS}}^2 \ge \sum_n \lVert (I - P) K e_n \rVert^2 = \sum_n s_n^2 \big( 1 - \lVert P \tilde e_n \rVert^2 \big) . $$ {#eq:hske-projected}
$t_n = \lVert P \tilde e_n \rVert^2$ olsun. O zaman $0 \le t_n \le 1$'dir. $\varphi_1, \dots, \varphi_N$, $M$'nin bir ortonormal tabanı ise $t_n = \sum_j |\langle \tilde e_n, \varphi_j \rangle|^2$'dir ve her $\varphi_j$ için Bessel eşitsizliği $\sum_n t_n \le N$ verir. Demek ki $\sum_{n > N} t_n \le N - \sum_{n \le N} t_n = \sum_{n \le N} (1 - t_n)$ olur ve şu geçerlidir:
$$ \sum_n s_n^2 t_n \le \sum_{n \le N} s_n^2 t_n + s_{N+1}^2 \sum_{n \le N} (1 - t_n) = \sum_{n \le N} s_n^2 - \sum_{n \le N} \big( s_n^2 - s_{N+1}^2 \big) (1 - t_n) . $$
Son toplam negatif değildir. @eq:hske-projected ile @eq:hske-best-error elde edilir. Tekil değerlerin listesi $N$'den önce bitiyorsa eksik $n \le N$'ler için $t_n = 1$ ve $s_n = 0$ alırız ve aynı satırlar geçerli kalır.

Şimdi $s_N > s_{N+1}$ olsun ve $h$ eşitliği versin. O zaman $K$'nin en az $N$ tekil değeri vardır ve bütün $n \le N$ için $t_n = 1$'dir. Demek ki $\tilde e_1, \dots, \tilde e_N$, $M$'nin içindedir ve onu gerer. Ayrıca tam sistemin bütün $v$'leri için $\lVert (K - H) v \rVert = \lVert (I - P)(K - H) v \rVert$'dir, dolayısıyla $P (K - H) v = 0$'dır. Buradan $H = PH = PK$ çıkar ve bu, çekirdeği $k_N$ olan operatördür.
:::

$k_N$ çekirdeğine, $N$ rankı için **dejenere çekirdeklerle en iyi yaklaşım** (best degenerate approximation) denir. $s_N = s_{N+1} > 0$ ise aynı derecede iyi başka çekirdekler de vardır, çünkü $e_N$'yi birçok biçimde seçebiliriz.

::: example ex:hske-exp-rank ($e^{xy}$ çekirdeği)
$[0, 1]^2$ üzerinde $e^{xy}$ çekirdeğinin tekil değerleri $1.35303$, $0.105983$, $0.00356075$, $0.0000763797$ ve $1.2 \cdot 10^{-6}$'dır. Bir başka dejenere yaklaşım üstel seriden gelir: $\sum_{n < N} \frac{(xy)^n}{n!}$ toplamının rankı $N$'dir. Tablo, karenin $L^2$'sindeki hataları karşılaştırır.

| $N$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| en iyi yaklaşım | 0.10604 | 0.0035616 | 0.000076389 | 0.0000012129 |
| üstel seri | 0.45402 | 0.12839 | 0.029218 | 0.0054986 |

En iyi yaklaşımın iki çarpımla hatası, serinin dört çarpımla hatasından küçüktür. $e^{xy} = \sum \frac{x^n y^n}{n!}$ olduğundan operatör öz-eşlenik ve pozitiftir. Demek ki $\tilde e_n = e_n$'dir ve $k_2(x, y) = s_1 e_1(x) e_1(y) + s_2 e_2(x) e_2(y)$ aşağıdaki değerlerle verilir.

| $x$ | 0 | 0.25 | 0.5 | 0.75 | 1 |
| --- | --- | --- | --- | --- | --- |
| $e_1(x)$ | 0.7286 | 0.8379 | 0.9685 | 1.1249 | 1.3129 |
| $e_2(x)$ | -1.5819 | -1.0392 | -0.3188 | 0.6269 | 1.8579 |

Örneğin $k_2(1, 1) = 1.35303 \cdot 1.3129^2 + 0.105983 \cdot 1.8579^2 = 2.698$'dir ve $e = 2.718$'dir. Karedeki en büyük hata bu köşededir: $0.0201$. Yaklaşımları köşegen üzerinde @fig:hske-rank gösterir. Orada hata $\sum_{n > N} s_n e_n(x)^2$'dir, yani negatif olmayan terimlerin bir toplamıdır.
:::

::: figure fig:hske-rank {fig=n24-hske-rank width=1.0}
(a) $x = y$ köşegeni üzerinde $k = e^{xy}$ çekirdeği (kalın çizgi) ve dejenere çekirdeklerle 1 ve 2 ranklı en iyi yaklaşımları. (b) 1, 2 ve 3 ranklı yaklaşımların köşegen üzerindeki hataları. İkincisi 20, üçüncüsü 600 ile çarpılmıştır.
:::

## Operatör normunda aynı sayılar

Operatörlerde çoğu zaman operatör normundaki hata gerekir. İlk $N$ terimin toplamı orada da en iyidir ve bu, $s_n$'nin $K^* K$'siz bir betimlemesini verir. Sonraki kısımların aracı budur.

::: definition def:hske-approximation-number (Yaklaşım sayıları) {lean="none: the library has no approximation numbers"}
$T \colon H_1 \to H_2$, Hilbert uzayları arasında sınırlı bir operatör ve $n \ge 1$ olsun. $T$'nin $n$ numaralı **yaklaşım sayısı** (approximation number) şudur:
$$ a_n(T) = \inf \{ \lVert T - F \rVert : F \in B(H_1, H_2), \ \operatorname{rank} F < n \} . $$
:::

::: lemma lem:hske-approximation-numbers (Yaklaşım sayıları olarak tekil değerler) {lean="none: the library has singular values only between spaces of finite dimension"}
$A$, $B$ ve $T$, Hilbert uzayları arasında kompakt operatörler, $R$ ve $Q$ sınırlı operatörler olsun. Aşağıdaki toplam ve çarpımların tanımlı olduğunu varsayıyoruz. $T$'nin $n$'den az tekil değeri varsa $s_n(T) = 0$ alın. $m, n, N \ge 0$ tam sayılar olsun.

1. $s_{N+1}(T) = \min \{ \lVert T - F \rVert : \operatorname{rank} F \le N \}$'dir ve minimumu Schmidt açılımının ilk $N$ terimi verir.
2. $s_{m+n+1}(A + B) \le s_{m+1}(A) + s_{n+1}(B)$'dir.
3. $s_{m+n+1}(AB) \le s_{m+1}(A) \, s_{n+1}(B)$'dir.
4. $j \ge 1$ için $s_j(T^*) = s_j(T)$, $s_j(RTQ) \le \lVert R \rVert \, s_j(T) \, \lVert Q \rVert$ ve $|s_j(A) - s_j(B)| \le \lVert A - B \rVert$'dir.
:::

::: proof
*Madde 1.* $T = \sum s_n \langle e_n, \cdot \rangle \tilde e_n$ ve $T_N$, $n \le N$ olan terimlerin toplamı olsun. Parseval özdeşliği gereğince $\lVert (T - T_N) x \rVert^2 = \sum_{n > N} s_n^2 |\langle e_n, x \rangle|^2 \le s_{N+1}^2 \lVert x \rVert^2$'dir. Demek ki $\lVert T - T_N \rVert \le s_{N+1}$'dir. Şimdi $\operatorname{rank} F \le N$ olsun. $s_{N+1} = 0$ ise gösterilecek bir şey yoktur. Değilse $F$, $e_1, \dots, e_{N+1}$'in germesi üzerinde birebir değildir. Demek ki $F x = 0$ olan bir $x = \sum_{n \le N+1} c_n e_n$ birim vektörü vardır ve şu geçerlidir:
$$ \lVert T - F \rVert^2 \ge \lVert T x \rVert^2 = \sum_{n \le N+1} s_n^2 |c_n|^2 \ge s_{N+1}^2 . $$

*Madde 2.* Rankı en çok $m$ olan ve $\lVert A - F \rVert = s_{m+1}(A)$ koşulunu sağlayan bir $F$ ile rankı en çok $n$ olan ve $\lVert B - G \rVert = s_{n+1}(B)$ koşulunu sağlayan bir $G$ seçin. O zaman $F + G$'nin rankı en çok $m + n$'dir ve $\lVert A + B - (F + G) \rVert \le s_{m+1}(A) + s_{n+1}(B)$'dir.

*Madde 3.* Aynı $F$ ve $G$ ile şu geçerlidir:
$$ (A - F)(B - G) = AB - \big( A G + F (B - G) \big) . $$
Büyük parantezin içindeki operatörün rankı en çok $n + m$'dir. Demek ki $s_{m+n+1}(AB) \le \lVert A - F \rVert \lVert B - G \rVert$'dir.

*Madde 4.* Sonlu ranklı bir operatörün eşleniğinin rankı aynıdır ve $\lVert T^* - F^* \rVert = \lVert T - F \rVert$'dir. $\operatorname{rank} F < j$ ise $\operatorname{rank} RFQ < j$ ve $\lVert RTQ - RFQ \rVert \le \lVert R \rVert \lVert T - F \rVert \lVert Q \rVert$'dir. $\operatorname{rank} F < j$ ve $\lVert B - F \rVert = s_j(B)$ ise $s_j(A) \le \lVert A - F \rVert \le \lVert A - B \rVert + s_j(B)$'dir ve $A$ ile $B$'nin yerlerini değiştirebiliriz.
:::

Madde 1, kompakt bir operatör için $a_n(T) = s_n(T)$ olduğunu söyler. Operatör normunda, $s_N > s_{N+1}$ olsa bile birçok operatör minimumu verebilir. Elemanları 2 ve 1 olan köşegen matrisi ve $N = 1$'i alın. $1 \le c \le 3$ olmak üzere elemanları $c$ ve 0 olan her köşegen matrisin uzaklığı 1'dir.

Madde 4'teki son sınır, orta nokta kuralı üzerine @sec:hske-expansion kısmındaki açıklamayı tamamlar: hesaplanan tekil değerlerin gerçek değerlerden farkı en çok $\lVert K - K_\square \rVert \le \lVert k - k_\square \rVert$'dir. Demek ki küçük bir tekil değerin mutlak hatası küçüktür, ama bağıl hatası büyük olabilir.

::: check chk:hske-schmidt
1. $\min(x, y)$'ye bir $a(x) b(y)$ çarpımıyla en iyi yaklaşım, karenin $L^2$'sinde ve operatör normunda ne kadar iyidir?
2. $T$ kompakt olsun. @lem:hske-approximation-numbers ile $s_{2n+1}(T^2) \le s_{n+1}(T)^2$ olduğunu gösterin.
3. $k = k_1 + k_2$ ve $k_1$, rankı 3 olan dejenere bir çekirdek olsun. $s_{n+3}(K)$'yi $s_n(K_2)$ ile karşılaştırın.
:::

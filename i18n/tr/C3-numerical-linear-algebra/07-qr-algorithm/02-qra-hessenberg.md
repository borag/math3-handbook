---
title: Hessenberg indirgemesi
source: content/C3-numerical-linear-algebra/07-qr-algorithm/02-qra-hessenberg.md
source_hash: "4111f338"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dolu bir $n \times n$ matris üzerinde bir QR adımı, bir QR ayrışımına ve bir çarpıma mal olur; yani $n^{3}$ mertebesinde flop tutar. Algoritma $n$ ya da daha fazla adım atarsa maliyeti $n^{4}$ mertebesinde olur. Çare, matrisi önce adımın koruduğu ve adımı ucuzlatan bir biçime getirmektir.

## Hessenberg biçimi

A2, üst [[hessenberg-matrix|Hessenberg matrisini]] $i > j + 1$ için $h_{ij} = 0$ koşuluyla tanımladı (@def:nla-hessenberg) ve her gerçek kare matrisin böyle bir matrise ortogonal olarak benzer olduğunu ispatladı (@thm:nla-hessenberg). Hessenberg matrisi, bir alt köşegen dışında üçgensel bir matristir. Sıfırdan farklı olabilecek yaklaşık $n^{2} / 2$ elemanı vardır; dolu bir matriste bu sayı $n^{2}$'dir.

Neden doğrudan üçgensel bir matrise kadar gitmiyoruz? 1. sütunu köşegenin altında sıfırlayan bir $P_1$ yansıması bütün satırlara etki eder. $P_1$ ile sağdan çarpmak 1. sütunu diğerleriyle karıştırır ve onu yeniden doldurur. Üçgensel bir biçim özdeğerleri sonlu sayıda adımda verirdi; hiçbir algoritma bunu $n \ge 5$ için yapamaz. Abel ve Ruffini teoremine göre, 5. dereceden polinomların hepsinin köklerini veren, yalnızca sonlu sayıda aritmetik işlem ve kök alma kullanan bir formül yoktur.

Bunun yerine $2, \dots, n$ satırlarına etki eden yansıma, 1. sütunu 2. satırın altında sıfırlar. Onunla sağdan çarpmak $2, \dots, n$ sütunlarını değiştirir ve 1. sütuna dokunmaz. Sıfırlar korunur ve aynı fikir sonraki her sütun için işler.

## İndirgeme

Bu fikri sütun sütun uygulayan yönteme **Hessenberg indirgemesi** (Hessenberg reduction) denir.

::: theorem thm:qra-hessenberg-reduction (Hessenberg indirgemesi) {lean="none: the statement is about a sequence of Householder reflections and counts flops and rounding errors, and the book has no model of the cost or of floating point in Lean"}
$A$ gerçek bir $n \times n$ matris olsun. $k = 1, \dots, n - 2$ için $P_k$, $P_{k - 1} \cdots P_1 A P_1 \cdots P_{k - 1}$ matrisinin $k$. sütununun $k + 2, \dots, n$ elemanlarını sıfırlayan, $k + 1, \dots, n$ koordinatlarındaki Householder yansıması olsun. O zaman
$$ H = Q^{\mathsf T} A Q , \qquad Q = P_1 P_2 \cdots P_{n - 2} , $$ {#eq:qra-hessenberg}
üst Hessenberg matrisidir. İndirgeme $10 n^{3} / 3 + O(n^{2})$ flopa mal olur, $Q$'yu oluşturmak $4 n^{3} / 3$ flop daha ister. $A$ simetrikse $H$ simetrik üç köşegenli bir matristir ve indirgeme $4 n^{3} / 3 + O(n^{2})$ flopa mal olur. Kayan noktalı aritmetikte hesaplanan $\hat H$, kesin olarak ortogonal bir $Q_0$ ve ılımlı bir $c$ sabiti için $\hat H = Q_0^{\mathsf T} (A + E) Q_0$ ve $\lVert E \rVert_F \le c n^{2} u \lVert A \rVert_F$ koşullarını sağlar.
:::

::: proof
$k - 1$ adımdan sonra $1, \dots, k - 1$ sütunları Hessenberg biçimindedir. $P_k$ yansıması $1, \dots, k$ koordinatlarında birim dönüşümdür. Soldan, $1, \dots, k - 1$ sütunlarının zaten sıfır olduğu $k + 1, \dots, n$ satırlarını değiştirir ve $k$. sütunu $k + 1$. satırın altında sıfırlar. Sağdan $k + 1, \dots, n$ sütunlarını değiştirir ve $1, \dots, k$ sütunlarını değiştirmez. Böylece ilk $k$ sütunun sıfırları korunur ve $n - 2$ adımdan sonra matris Hessenberg olur. Her adım ortogonal bir benzerliktir; bu da @eq:qra-hessenberg eşitliğini verir.

$m = n - k$ yansımanın uzunluğu olsun. $I - \beta v v^{\mathsf T}$ matrisini $m$ satırlı ve $r$ sütunlu bir matrise uygulamak $4 m r$ flopa mal olur: $v^{\mathsf T} B$ için $2 m r$, güncelleme için $2 m r$. $k$. adım onu soldan yaklaşık $m$ sütuna, sağdan bütün $n$ satıra uygular. Maliyet yaklaşık $4 m^{2} + 4 n m$ olur ve
$$ \sum_{m = 1}^{n - 1} (4 m^{2} + 4 n m) = \frac{4 n^{3}}{3} + 2 n^{3} + O(n^{2}) = \frac{10 n^{3}}{3} + O(n^{2}) . $$
$Q = P_1 \cdots P_{n - 2}$ çarpımını geriye doğru, $P_{n - 2}$'den $P_1$'e doğru biriktirin. $P_k$ uygulandığında, sonraki yansımaların çarpımı onun son bloğunun dışında birim dönüşümdür. Böylece $P_k$ yalnızca $m$ mertebesindeki bu bloğu değiştirir; maliyeti $4 m^{2}$'dir ve toplam $4 n^{3} / 3$ olur. İleriye doğru biriktirme her adımda $n$ satırı değiştirir ve $2 n^{3}$'e mal olur.

$A$ simetrikse $H = Q^{\mathsf T} A Q$ da simetriktir ve simetrik bir Hessenberg matrisi üç köşegenlidir. O zaman benzerlik, $p = \beta A v$ ve $w = p - (\beta p^{\mathsf T} v / 2) v$ ile $P A P = A - v w^{\mathsf T} - w v^{\mathsf T}$ biçimindedir. $A v$ çarpımı $2 m^{2}$ flopa, bir üçgenin güncellenmesi $2 m^{2}$ flopa mal olur; toplam $\sum 4 m^{2} = 4 n^{3} / 3 + O(n^{2})$ olur.

Hatalara gelince, hesaplanan bir yansımayla yapılan $2 (n - 2)$ çarpımın her biri, Frobenius normunun $\tilde\gamma_{cn}$ katı kadar pertürbe edilmiş bir matrisin, yakın bir ortogonal yansımayla kesin çarpımıdır. Bu, @thm:qrl-householder-stable arkasındaki sütun analizidir. Ortogonal çarpanlar Frobenius normunu değiştirmez, bu yüzden pertürbasyonlar toplamda $2 (n - 2) \tilde\gamma_{cn} \lVert A \rVert_F$ olur [@higham2002, Kısım 19.3].
:::

QR algoritmasının ihtiyacı olan şey geri hata sınırıdır. Sonraki her adım yine aynı türden bir sınırla ortogonal bir benzerliktir. Bu yüzden hesaplanan özdeğerler, $\lVert E \rVert$ değeri $u \lVert A \rVert$'nın ılımlı bir katı olan bir $A + E$ matrisinin kesin özdeğerleridir. Bu özdeğerlerin ne kadar oynadığı Bölüm 6'nın sorusudur.

@fig:qra-hessenberg-steps içindeki resim, $n = 6$ için dört yansımayı gösterir. $P_k$'dan sonra renkli bölge soldan $k + 1, \dots, n$ satırları, sağdan $k + 1, \dots, n$ sütunlarıdır. Alt ve sağ kenar boyunca uzanan bir banttır ve her adımda daralır.

::: figure fig:qra-hessenberg-steps {fig=c3-qra-hessenberg-steps width=1.0}
$6 \times 6$ boyutlu bir matrisin indirgenmesi. Her panel, bir $P_k$ yansımasıyla yapılan bir benzerliktir. Beyaz hücreler sıfırdır; renkli hücreler son yansımanın değiştirdiği satır ve sütunları gösterir. $P_4$'ten sonra matris üst Hessenberg olur.
:::

`examples/C3/hqr/` içindeki `Hessenberg` ispatı izler.

::: algorithm alg:qra-hessenberg (Hessenberg indirgemesi)
1. $k = 1, \dots, n - 2$ için:
2. $\quad$ ilk elemanı 1 olan $v_k$ ve $\beta_k$ değerini, $(I - \beta_k v_k v_k^{\mathsf T}) A(k + 1 : n, k)$ vektörü $e_1$'in katı olacak biçimde bulun
3. $\quad A(k + 1 : n, k : n) \leftarrow (I - \beta_k v_k v_k^{\mathsf T}) A(k + 1 : n, k : n)$
4. $\quad A(1 : n, k + 1 : n) \leftarrow A(1 : n, k + 1 : n) (I - \beta_k v_k v_k^{\mathsf T})$
5. $Q \leftarrow I$
6. $k = n - 2, \dots, 1$ için:
7. $\quad Q(k + 1 : n, k + 1 : n) \leftarrow (I - \beta_k v_k v_k^{\mathsf T}) Q(k + 1 : n, k + 1 : n)$
8. $H = A$ ve $Q$ değerlerini döndürün
:::

Testler, $Q^{\mathsf T} A Q = H$ eşitliğini $10^{-14}$ farkla, $Q$'nun ortogonal olduğunu ve alt köşegenin altındaki elemanların tam sıfır olduğunu kontrol eder. $n = 1000$ için indirgeme yaklaşık $3.3 \cdot 10^{9}$ flopa mal olur. Algoritmanın tamamı yaklaşık $10 n^{3}$ flopa mal olur (@sec:qra-francis), yani indirgeme işin üçte biridir.

::: check chk:qra-hessenberg
1. $P_1$ neden $1, \dots, n$ satırlarına değil de $2, \dots, n$ satırlarına etki eder?
2. 1000 mertebeli simetrik bir matrisin indirgenmesi kaç flopa mal olur?
3. Simetrik bir üst Hessenberg matrisinin üç köşegenli olduğunu gösterin.
:::

---
title: Golub-Kahan iki köşegenleştirmesi
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/03-svdc-bidiagonal.md
source_hash: "808e359f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simetrik bir matris için QR algoritması, matrisi önce üç köşegenli biçime indirgemekle başlar. Böylece her adım $O(n^{3})$ yerine $O(n)$ flop tutar. Tekil değer ayrışımının ilk aşaması da aynıdır. İki yandaki ortogonal dönüşümler tekil değerleri değiştirmez. Golub ve Kahan bunları kullanarak $A$'yı iki köşegeni olan bir biçime getirdiler; bu işleme **Golub-Kahan iki köşegenleştirmesi** (Golub-Kahan bidiagonalization) denir [@golub1965].

::: definition def:svdc-bidiagonal (İki köşegenli matris)
$j = i$ ya da $j = i + 1$ olmadıkça $b_{ij} = 0$ ise $B$ kare matrisine **üst iki köşegenli** (upper bidiagonal) denir. Köşegen için $d_i = b_{ii}$, üst köşegen için $f_i = b_{i, i + 1}$ yazarız. Her $f_i$ sıfırdan farklıysa matris indirgenmemiştir.
:::

::: lean def:svdc-bidiagonal
:::

$n$ mertebeli bir [[bidiagonal-matrix|iki köşegenli matrisin]] sıfırdan farklı olabilecek $2n - 1$ sayısı vardır ve tekil değer ayrışımının $n$ tekil değeri vardır. Bir $f_i = 0$ ise $B$, iki köşegenli iki bloktan oluşan bir blok köşegen matristir ve tekil değer ayrışımı iki küçük ayrışıma bölünür.

## İki yandan yansımalar

İndirgeme, iki türlü [[householder-reflection|Householder yansıması]]nı dönüşümlü olarak uygular (@alg:qrl-householder-qr). Soldan uygulanan $P_k$ yansıması, $k$. sütunu köşegenin altında sıfır yapar. Sağdan uygulanan $Q_k$ yansıması $k + 1$'den $n$'ye kadar olan sütunlara etki eder ve $k$. satırı üst köşegenin ötesinde sıfır yapar. $k$. sütuna dokunmaz, böylece $P_k$'nın yaptığı sıfırlar korunur.

::: algorithm alg:svdc-bidiagonalize (Golub-Kahan iki köşegenleştirmesi)
1. $k = 1, \dots, n$ için:
2. | $(p_k, \beta_k, d_k) \leftarrow \operatorname{House}(A(k{:}m, k))$; $A(k{:}m, k{+}1{:}n) \leftarrow P_k A(k{:}m, k{+}1{:}n)$
3. | eğer $k \le n - 2$ ise:
4. | | $(q_k, \gamma_k, f_k) \leftarrow \operatorname{House}(A(k, k{+}1{:}n)^{\mathsf T})$; $A(k{+}1{:}m, k{+}1{:}n) \leftarrow A(k{+}1{:}m, k{+}1{:}n) Q_k$
5. | aksi hâlde $k = n - 1$ ise: $f_k \leftarrow a_{k, k + 1}$
6. Gerekirse saklanan vektörlerden $U \leftarrow P_1 \cdots P_n$ ve $V \leftarrow Q_1 \cdots Q_{n - 2}$ oluşturun
:::

@fig:svdc-bidiagonal-steps, $6 \times 4$ boyutunda bir matris üzerinde yansımaları birbiri ardına gösterir.

::: figure fig:svdc-bidiagonal-steps {fig=c3-svdc-bidiagonal-steps width=0.95}
$6 \times 4$ boyutlu bir matris üzerinde @alg:svdc-bidiagonalize algoritması. Her panel, bir yansıma daha uygulandıktan sonra matrisi gösterir: $P_1$, $Q_1$, $P_2$, $Q_2$, $P_3$, $P_4$. Yansımanın değiştirdiği elemanlar renklidir, yaptığı sıfırlar boş ve 0 ile işaretlidir, daha önce yapılan sıfırlar boştur, koruduğu elemanlar gridir.
:::

::: theorem thm:svdc-golub-kahan (Golub-Kahan iki köşegenleştirmesi) {lean="none: the counts of flops have no model in Lean, and the existence part needs a sequence of Householder reflections, which Mathlib does not have"}
$A$, $m \ge n$ olan gerçek bir $m \times n$ matris olsun. $m$ mertebesinden bir ortogonal $U$ ve $n$ mertebesinden bir ortogonal $V$ vardır ve
$$ U^{\mathsf T} A V = \begin{pmatrix} B \\ 0 \end{pmatrix} , $$ {#eq:svdc-gk}
eşitliğini sağlar. Burada $B$, $n$ mertebesinden üst iki köşegenli bir matristir ve $A$ ile $B$'nin tekil değerleri aynıdır. @alg:svdc-bidiagonalize, baş mertebede $4 m n^{2} - \tfrac43 n^{3}$ flop ile $B$'yi hesaplar. $U$'nun ilk $n$ sütununu oluşturmak $2 m n^{2} - \tfrac23 n^{3}$ flop daha, $V$'yi oluşturmak $\tfrac43 n^{3}$ flop tutar.
:::

::: proof
$k$. adımdan önce, $1, \dots, k - 1$ sütunlarının köşegenin altında sıfır olduğunu ve $1, \dots, k - 1$ satırlarının üst köşegenin ötesinde sıfır olduğunu varsayalım. $P_k$ yansıması $k$'den $m$'ye kadar olan satırlara etki eder, bu yüzden önceki satırlar desenlerini korur ve $k$. sütun $k$. satırın altında sıfır olur. $1, \dots, k - 1$ sütunlarının $k$'den $m$'ye kadar olan satırlarında sıfır vardır ve $P_k$ bunları korur. Sonra $Q_k$ yalnızca $k + 1$'den $n$'ye kadar olan sütunları birleştirir. Bu sütunlar $1, \dots, k - 1$ satırlarında sıfırdır ve $k$. sütunda hiçbir şey değişmez. Böylece $Q_k$ deseni korur ve $k$. satırı üst köşegenin ötesinde sıfır yapar. $n$. adımdan sonra matris $P_n \cdots P_1 A Q_1 \cdots Q_{n - 2}$ olur ve bu @eq:svdc-gk eşitliğini verir. $B$ ile $A$ yalnızca ortogonal çarpanlarla ayrıldığı için tekil değerleri aynıdır. @exr:svdc-bidiag-cost flop sayısını hesaplar.
:::

Bu sayı Householder QR'ninkinin iki katıdır (@prop:qrl-householder-cost), çünkü her sütun ve her satır bir yansımaya mal olur. @thm:qrl-householder-stable içindeki argüman iki yandaki yansımalara uygulanırsa, hesaplanan $B$, $A + \Delta A$ matrisinin kesin iki köşegenli biçimidir ve $\lVert \Delta A \rVert_F$, $u \lVert A \rVert_F$'nin ılımlı bir katıdır. Dolayısıyla @thm:svdc-perturbation gereğince ilk aşama tekil değerleri en çok bu kadar değiştirir.

## Matris uzunsa önce QR

$m \gg n$ olduğunda @alg:svdc-bidiagonalize algoritmasındaki işin çoğu uzun sol yansımalara gider. Chan, önce $A = Q R$ hesaplanmasını ve $n$ mertebesinden $R$ üçgeninin iki köşegenleştirilmesini önerdi [@chan1982]. Householder QR $2 m n^{2} - \tfrac23 n^{3}$ flop, $R$'nin iki köşegenleştirilmesi $\tfrac83 n^{3}$ flop tutar. $m > \tfrac53 n$ olduğunda toplam $2 m n^{2} + 2 n^{3}$, $4 m n^{2} - \tfrac43 n^{3}$'ten küçüktür (@exr:svdc-chan). $m = 10 n$ için bu $22 n^{3}$'e karşılık $\tfrac{116}{3} n^{3}$ eder.

## Aynı bilgiyi taşıyan iki simetrik matris

$B^{\mathsf T} B$ matrisi simetrik ve üç köşegenlidir. Köşegen elemanları $d_i^{2} + f_{i - 1}^{2}$ ($f_0 = 0$) ve köşegen dışı elemanları $d_i f_i$'dir. Özdeğerleri $\sigma_i^{2}$'dir. Simetrik QR algoritması bu matris üzerinde çalıştırılabilir, ama matrisi oluşturmak tekil değerlerin karesini alır. Bu durumda $\sigma_i < \sqrt{u}\, \sigma_1$ olan bir değer, büyüklüğü $\sigma_1^{2}$ olan elemanlardaki yuvarlama hatalarının altında kalır ve kaybolur.

Jordan-Wielandt matrisi tekil değerleri karesini almadan verir. @eq:svdc-jw içindeki $J(B)$'nin bilinmeyenlerini $(v_1, u_1, v_2, u_2, \dots, v_n, u_n)$ sırasına koyun; yani iki yarının koordinatlarını dönüşümlü olarak yazın. Bu simetrik permütasyondan sonra $J(B)$,
$$ T_{\mathrm{GK}} = \begin{pmatrix} 0 & d_1 & & & & \\ d_1 & 0 & f_1 & & & \\ & f_1 & 0 & d_2 & & \\ & & d_2 & 0 & \ddots & \\ & & & \ddots & \ddots & d_n \\ & & & & d_n & 0 \end{pmatrix} $$ {#eq:svdc-tgk}
üç köşegenli matrisine dönüşür. Bu matrisin mertebesi $2n$'dir, köşegeni sıfırdır ve köşegen dışı elemanları $d_1, f_1, d_2, \dots, f_{n - 1}, d_n$'dir. @prop:svdc-jordan-wielandt gereğince özdeğerleri $\pm \sigma_1, \dots, \pm \sigma_n$'dir. Elemanlar $B$'nin elemanlarıdır, karesi alınmamıştır. Bu matris, iki köşegenli tekil değer ayrışımını Lanczos süreciyle bağlar: bir vektörden başlatılan Golub-Kahan iki köşegenleştirmesi, $J(A)$ üzerinde Bölüm 10'daki Lanczos indirgeme bağıntısıdır (@eq:arn-lanczos).

::: check chk:svdc-bidiagonal
1. @alg:svdc-bidiagonalize algoritması, $6 \times 4$ boyutlu bir matris üzerinde soldan ve sağdan kaç yansıma kullanır?
2. $d = (1, 2)$ ve $f_1 = 3$ olan $B$ için $B^{\mathsf T} B$ matrisini yazın.
3. $m = n$ için önce QR yapmaya değer mi?
:::

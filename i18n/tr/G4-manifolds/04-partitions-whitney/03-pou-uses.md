---
title: Birimin ayrışımının kullanımları
source: content/G4-manifolds/04-partitions-whitney/03-pou-uses.md
source_hash: "45bff0ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir birimin ayrışımı, yerel yapıları global yapılara dönüştürür. Bu kısım, kitabın geri kalanında gereken dört kullanımı verir: kapalı kümeler için tümsek fonksiyonları, pürüzsüz fonksiyonların genişletilmesi, tüketme fonksiyonları ve sıfır kümesi olarak kapalı kümeler. Sonunda hangi nesnelerin yapıştırılabildiğine, hangilerinin yapıştırılamadığına bakarız.

## Kapalı kümeler için tümsek fonksiyonları

::: proposition prop:pou-cutoff (Tümsek fonksiyonları vardır)
$M$ pürüzsüz bir manifold, $A \subseteq M$ kapalı ve $U \supseteq A$ açık olsun. O zaman $A$ için, desteği $U$ içinde olan bir tümsek fonksiyonu vardır. Özel olarak, $A$ ve $B$ ayrık kapalı kümelerse, $A$ üzerinde $\psi = 1$ ve $B$ üzerinde $\psi = 0$ olan pürüzsüz bir $\psi \colon M \to [0, 1]$ vardır.
:::

::: proof
$U$ ve $M \setminus A$ açık kümeleri $M$'yi örter. @thm:pou-partition-exists ile bu örtüye bağlı pürüzsüz bir birimin ayrışımı $(\psi_U, \psi_0)$ alın ve $\psi = \psi_U$ olsun. O zaman $\operatorname{supp} \psi \subseteq U$ olur. $A$ üzerinde $\psi_0 = 0$'dır, çünkü $\operatorname{supp} \psi_0 \subseteq M \setminus A$. Bu yüzden $\psi = 1 - \psi_0 = 1$ olur. İkinci iddia için $U = M \setminus B$ alın.
:::

::: lean prop:pou-cutoff
:::

Bu, G1'deki Urysohn lemmasının pürüzsüz biçimidir. Mathlib'de bu `exists_contMDiffMap_zero_one_of_isClosed` adıyla bulunur (@exr:pou-lean).

## Pürüzsüz fonksiyonları genişletmek

Kapalı bir $A \subseteq M$ kümesi üzerindeki bir $f$ fonksiyonu, her $p \in A$ noktasının $M$ içinde açık bir $W_p$ komşuluğu ve $W_p$ üzerinde, $A \cap W_p$ üzerinde $f$ ile aynı olan pürüzsüz bir fonksiyon varsa, $A$ üzerinde pürüzsüzdür. Kapalı bir altmanifold için bu, Bölüm 3'ün dilim haritalarına göre, $f$'nin manifoldlar arası bir dönüşüm olarak pürüzsüz olmasıyla aynı şeydir.

::: proposition prop:pou-extension (Pürüzsüz fonksiyonların genişletilmesi) {lean="none: this library has smooth partitions of unity, but not this result"}
$A \subseteq M$ kapalı olsun, $f \colon A \to \mathbb{R}^k$ fonksiyonu $A$ üzerinde pürüzsüz olsun ve $U \supseteq A$ açık olsun. O zaman $A$ üzerinde $F = f$ ve $\operatorname{supp} F \subseteq U$ olan pürüzsüz bir $F \colon M \to \mathbb{R}^k$ vardır.
:::

::: proof
Her $p \in A$ için bir $W_p$ ve $W_p$ üzerinde, $A \cap W_p$ üzerinde $f$ ile aynı olan pürüzsüz bir $\tilde{f}_p$ seçin. $W_p$ yerine $W_p \cap U$ alabiliriz. $p \in A$ için $W_p$ kümeleri ve $M \setminus A$, $M$'nin açık bir örtüsünü oluşturur. Bu örtüye bağlı pürüzsüz bir birimin ayrışımı $(\psi_p)_{p \in A}$, $\psi_0$ alın ve şunu tanımlayın:
$$ F = \sum_{p \in A} \psi_p \tilde{f}_p , $$
burada her terim $W_p$ dışında $0$'dır. Her terim, destekler için yapıştırma kuralı gereğince $M$ üzerinde pürüzsüzdür ve toplam yerel sonludur, bu yüzden $F$ pürüzsüzdür. $x \in A$ için $\psi_0(x) = 0$'dır ve $\psi_p(x) \ne 0$ olduğunda $\tilde{f}_p(x) = f(x)$ olur. Böylece $F(x) = \sum_p \psi_p(x) f(x) = f(x)$ bulunur. $F$'nin desteği, $\psi_p$ desteklerinin birleşiminde yer alır. Bu birleşim yerel sonluluk nedeniyle kapalıdır ve $U$ içindedir.
:::

$A$ kümesi kapalı olmalıdır. Kapalı olmayan $A = (0, \infty) \subseteq \mathbb{R}$ üzerinde, pürüzsüz $f(x) = 1/x$ fonksiyonunun $\mathbb{R}$'ye sürekli bir genişletmesi yoktur.

## Tüketme fonksiyonları

::: definition def:pou-exhaustion (Tüketme fonksiyonu)
Sürekli bir $f \colon M \to \mathbb{R}$ fonksiyonunun her $f^{-1}\big( (-\infty, c] \big)$, $c \in \mathbb{R}$, alt seviye kümesi kompakt ise, $f$ fonksiyonuna **tüketme fonksiyonu** (exhaustion function) denir.
:::

::: lean def:pou-exhaustion
:::

Kompakt bir manifold üzerinde her sürekli fonksiyon bir tüketme fonksiyonudur. $\mathbb{R}^n$ üzerinde $f(\mathbf{x}) = \lVert \mathbf{x} \rVert^2$ bir tüketme fonksiyonudur ve alt seviye kümeleri kapalı yuvarlardır. $(0, 1)$ açık aralığında $f(x) = 1/x + 1/(1 - x)$ bir tüketme fonksiyonudur: iki uçta da sonsuza ıraksar. Bir tüketme fonksiyonu, $M$ içinde uzaklarda büyüktür. $M$ üzerinde bir uzaklık olmadan, bir noktanın sabit bir kompakt kümeden ne kadar uzak olduğunu ölçer.

Bir tüketme fonksiyonu, G1 anlamında bir has dönüşümdür (@def:tcpt-proper). $K \subseteq \mathbb{R}$ kompakt bir küme ise bir $(-\infty, c]$ içinde yer alır. Bu yüzden $f^{-1}(K)$, kompakt $f^{-1}\big( (-\infty, c] \big)$ kümesinin kapalı bir alt kümesidir ve kompakttır. Karşıtı için bir alt sınır gerekir: alttan sınırlı bir has fonksiyon bir tüketme fonksiyonudur. $\mathbb{R}$ üzerinde $x \mapsto x$ fonksiyonu hastır ama tüketme fonksiyonu değildir, çünkü $(-\infty, 0]$ kompakt değildir. $x \mapsto e^x$ fonksiyonu has değildir, çünkü $[0, 1]$'in ters görüntüsü $(-\infty, 0]$'dır.

::: proposition prop:pou-exhaustion (Tüketme fonksiyonları vardır) {lean="none: this library has smooth partitions of unity, but not this result"}
Her pürüzsüz $M$ manifoldunun pürüzsüz bir $f \colon M \to [1, \infty)$ tüketme fonksiyonu vardır.
:::

::: proof
@lem:pou-compact-exhaustion ispatındaki gibi, kapanışları kompakt olan ve $M$'yi örten sayılabilir çoklukta $V_1, V_2, \dots$ açık kümesi vardır. $(V_j)$'ye bağlı pürüzsüz bir birimin ayrışımı $(\psi_j)$ alın ve şunu tanımlayın:
$$ f = \sum_{j \ge 1} j \, \psi_j . $$
Toplam yerel sonludur, bu yüzden $f$ pürüzsüzdür ve $f \ge \sum_j \psi_j = 1$ olur. $c \in \mathbb{R}$ olsun ve $N \ge c$ olan bir tam sayı alın. $p \notin \bar{V}_1 \cup \dots \cup \bar{V}_N$ ise $j \le N$ için $\psi_j(p) = 0$ olur. Böylece $f(p) = \sum_{j > N} j \psi_j(p) \ge (N + 1) \sum_{j > N} \psi_j(p) = N + 1 > c$ bulunur. Demek ki $f^{-1}\big( (-\infty, c] \big)$ alt seviye kümesi, kompakt $\bar{V}_1 \cup \dots \cup \bar{V}_N$ kümesi içinde yer alır. $f$ sürekli olduğundan bu küme kapalıdır, dolayısıyla kompakttır.
:::

Pürüzsüz bir tüketme fonksiyonunun $f^{-1}\big( (-\infty, j] \big)$ alt seviye kümeleri bir kompakt tüketim oluşturur. @sec:pou-sard kısmındaki Sard teoremi, hemen hemen her seviye için bunların sınırlarını pürüzsüz yapacaktır. @sec:pou-whitney, kompakt olmayan bir manifoldu $\mathbb{R}^N$'nin kapalı bir alt kümesi olarak gömmek için bir tüketme fonksiyonu kullanır.

## Sıfır kümesi olarak kapalı kümeler

$\mathbb{R}$ üzerinde kapalı bir küme, Cantor kümesi gibi pürüzlü olabilir. Yine de her kapalı küme, pürüzsüz bir fonksiyonun sıfır kümesidir.

::: proposition prop:pou-zero-set (Kapalı kümeler sıfır kümeleridir)
$A$, pürüzsüz bir $M$ manifoldunun kapalı bir alt kümesi olsun. O zaman $f^{-1}(0) = A$ olan pürüzsüz bir $f \colon M \to [0, 1]$ fonksiyonu vardır.
:::

::: proof
Önce $M = \mathbb{R}^n$ ve $W = \mathbb{R}^n \setminus A$ olsun. $W$ açık kümesi, sayılabilir çoklukta $B_j = B_{r_j}(\mathbf{a}_j)$ açık yuvarının birleşimidir. Örneğin merkezleri ve yarıçapları rasyonel olan ve $W$ içinde kalan yuvarlar alınabilir. @eq:pou-flat içindeki düz $g$ fonksiyonuyla $b_j(\mathbf{x}) = g\big( r_j^2 - \lVert \mathbf{x} - \mathbf{a}_j \rVert^2 \big)$ olsun. Bu fonksiyon pürüzsüzdür, $B_j$ üzerinde pozitiftir ve $B_j$ dışında $0$'dır. $c_j$, $b_j$'nin mertebesi en çok $j$ olan kısmi türevlerinin en büyük mutlak değeri olsun. Bu türevler sürekli olduğundan ve kompakt $\bar{B}_j$ yuvarının dışında sıfır olduğundan $c_j$ sonludur. Şöyle tanımlayın:
$$ f = \sum_{j \ge 1} \frac{b_j}{2^j (1 + c_j)} . $$
Her $\alpha$ çoklu indisi için terimlerin $\partial^\alpha$ kısmi türevlerinin serisi, $j = \lvert \alpha \rvert$ teriminden itibaren $\sum 2^{-j}$ ile sınırlanır. Bu yüzden düzgün yakınsar. @thm:uniform-limit-derivative teoremi her seferinde bir değişkene uygulanınca $f$ pürüzsüz olur ve türevleri, terimlerin türevlerinin toplamıdır. $f$ fonksiyonu, $B_j$ kümelerinin birleşimi olan $W$ üzerinde pozitif, $W$ dışında $0$'dır. Ayrıca $f \le \sum 2^{-j} \le 1$ olur.

Şimdi $M$ bir manifold olsun. $M$'nin $(U_i, \varphi_i)$ harita tanım kümeleriyle açık bir örtüsünü ve ona bağlı pürüzsüz bir birimin ayrışımı $(\psi_i)$'yi alın. $\varphi_i(U_i \setminus A)$ kümesi $\mathbb{R}^n$ içinde açıktır. Bu yüzden ilk adım, bu küme üzerinde pozitif ve dışında $0$ olan pürüzsüz bir $f_i \colon \mathbb{R}^n \to [0, 1]$ verir. $f = \sum_i \psi_i \, (f_i \circ \varphi_i)$ olsun; her terim $U_i$ dışında $0$ alınır. Bu fonksiyon pürüzsüzdür ve değerleri $[0, 1]$ içindedir. $p \in A$ ise her terim $p$'de sıfır olur. $p \notin A$ ise bir $\psi_i(p) > 0$ vardır, dolayısıyla $p \in U_i \setminus A$ ve $f_i(\varphi_i(p)) > 0$ olur. Böylece $f(p) > 0$ bulunur.
:::

::: lean prop:pou-zero-set
:::

Demek ki bir manifold üzerinde kapalı kümeler ile pürüzsüz fonksiyonların sıfır kümeleri aynı kümelerdir. Analitik fonksiyonların sıfır kümeleri çok daha özeldir: $\mathbb{R}$ üzerinde ya ayrıktır ya da $\mathbb{R}$'nin tamamıdır.

## Yapıştırma

Bir birimin ayrışımı, nesneler $[0, 1]$ içindeki ağırlıklarla toplanabiliyorsa ve istediğimiz özellik bu toplamlarda korunuyorsa, yerel nesneleri yapıştırır. Bölüm 7 bunu bir Riemann metriği kurmak için kullanır. Bu metrik, her teğet uzay üzerinde noktayla pürüzsüz biçimde değişen bir iç çarpımdır. Bir $(U_\alpha, \varphi_\alpha)$ haritasında $\mathbb{R}^n$'nin iç çarpımı vardır ve bu iç çarpım $d(\varphi_\alpha)_p$ ile $T_pM$'ye taşınır. Ona $\langle \cdot, \cdot \rangle_\alpha$ deyin. O zaman aşağıdaki ifade yine $T_pM$ üzerinde bir iç çarpımdır:
$$ \langle v, w \rangle_p = \sum_\alpha \psi_\alpha(p) \, \langle v, w \rangle_{\alpha, p} $$
Gerçekten, bu ifade simetrik ve çift doğrusaldır; ayrıca $v \ne 0$ için $\langle v, v \rangle_p > 0$ olur, çünkü her terim en az $0$'dır ve $\psi_\alpha(p) > 0$ olan bir terim pozitiftir. İç çarpımların dışbükey bileşimleri iç çarpımdır.

Her özelliğin korunduğu doğru değildir. Sıfırı olmayan bir vektör alanı, $S^2$'nin her haritasında sabit bir alan olarak vardır. Pozitif ağırlıklı sıfırdan farklı vektörlerin toplamı $0$ olabilir, bu yüzden bu tür alanları yapıştırmak sıfırlar doğurabilir. G3, $S^2$ üzerindeki her vektör alanının bir sıfırı olduğunu ispatladı, dolayısıyla bu başarısızlık giderilemez. Sıfırdan farklı olmak dışbükey bir koşul değildir ve birimin ayrışımları yalnızca dışbükey koşulları yapıştırır.

::: check chk:pou-uses
1. $\mathbb{R}$ üzerinde, $[-1, 1]$ için desteği $(-2, 2)$ içinde olan bir tümsek fonksiyonunu $h$ basamağıyla bulun.
2. $f(x, y) = x^2 + y^4$, $\mathbb{R}^2$ üzerinde bir tüketme fonksiyonu mudur? $f(x, y) = x^2$ bir tüketme fonksiyonu mudur?
3. Kompakt olmayan bir manifold üzerindeki pürüzsüz bir tüketme fonksiyonunun üstten sınırlı olmadığını gösterin.
:::

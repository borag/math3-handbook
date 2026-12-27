---
title: "Hücresel homoloji"
source: content/G5-algebraic-topology/08-cellular-homology/03-cell-cellular.md
source_hash: "bf6d1e1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, iskeletleri $X^0 \subseteq X^1 \subseteq \cdots$ olan bir CW kompleksi olsun ve $X^{-1} = \varnothing$ alın. $J_k$, $k$-hücrelerinin kümesi olsun ve $\alpha \in J_k$ için $\Phi_\alpha \colon D^k \to X$ ve $\varphi_\alpha \colon S^{k-1} \to X^{k-1}$, @def:cw-characteristic-map tanımındaki karakteristik dönüşüm ve yapıştırma dönüşümü olsun. @thm:shom-simplicial-singular teoreminin Bölüm 7'deki ispatı, bir Delta kompleksinin iskeletlerinin $(X^k, X^{k-1})$ çiftlerini kullandı. Aynı çiftler her CW kompleksi için işler ve hücresel zincirleri verir.

Her $k \ge 1$ için $H_k(D^k, S^{k-1})$'in bir $\iota_k$ üretecini bir kez seçin ve sabit tutun. Bu grup sonsuz devirlidir, çünkü $D^k$ büzülebilir olduğundan çiftin dizisi $H_k(D^k, S^{k-1}) \cong \tilde{H}_{k-1}(S^{k-1})$ verir. $k = 0$ için $\iota_0$, $D^0$ noktasının sınıfı olsun.

::: lemma lem:cell-skeleta (İskeletlerin homolojisi) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$X$ bir CW kompleksi olsun.

1. $H_k(X^k, X^{k-1})$ grubu, tabanı $\alpha \in J_k$ için $e_\alpha = \Phi_{\alpha *}(\iota_k)$ olan serbest Abel grubudur ve $n \neq k$ için $H_n(X^k, X^{k-1}) = 0$'dır.
2. $n > k$ için $H_n(X^k) = 0$'dır.
3. $n < k$ için $X^k \to X$ içerme dönüşümü bir $H_n(X^k) \to H_n(X)$ izomorfizması indükler.
:::

::: proof
Madde 1 için $k \ge 1$ olsun, çünkü $X^0$ ayrık topolojili bir kümedir ve $k = 0$ durumu @thm:shom-h0 teoremidir. $V$, $X^{k-1}$ ile $\Phi_\alpha(\{ x : |x| \ge \frac{1}{2} \})$ görüntülerinin birleşimi olsun. Her hücrede radyal izdüşüm, $V$'nin $X^{k-1}$ üzerine bir deformasyon retraksiyonunu verir ve bu, @cor:htpy-quotient-homotopy gereğince süreklidir. $V$ kümesi kapalıdır ve içi $X^{k-1}$'i içerir, dolayısıyla $(X^k, X^{k-1})$ bir iyi çifttir (@def:exc-good-pair). $\alpha \in J_k$ için $(D^k_\alpha, S^{k-1}_\alpha)$ çiftlerinin ayrık birleşimi de öyledir.

$\Phi_\alpha$ dönüşümleri, çiftlerin, bu ayrık birleşimden $(X^k, X^{k-1})$'e giden bir $\Phi$ dönüşümünü verir. @def:cw-complex gereğince $X^k$ uzayı, $X^{k-1} \sqcup \bigsqcup_\alpha D^k_\alpha$'dan gelen bölüm topolojisini taşır. Demek ki $X^k / X^{k-1}$, $\bigsqcup_\alpha D^k_\alpha$'nın, bütün sınır kürelerinin tek bir noktaya çökertildiği bölüm uzayıdır ve $\Phi$, iki bölüm uzayı arasında bir homeomorfizma indükler. @prop:exc-good-pair-quotient gereğince $\Phi_*$ bütün $H_n$'ler üzerinde bir izomorfizmadır. Bir tekil simpleksin görüntüsü yol bağlantılıdır, dolayısıyla bir ayrık birleşimin zincirleri, parçalarının zincirlerinin direkt toplamıdır. Demek ki $H_n(X^k, X^{k-1})$, $H_n(D^k, S^{k-1})$'in kopyalarının direkt toplamıdır ve @thm:exc-spheres gereğince bu grup $n = k$ için $\mathbb{Z} \iota_k$, $n \neq k$ için $0$'dır.

Madde 2 için çiftin dizisini ele alın:
$$ H_n(X^{k-1}) \to H_n(X^k) \to H_n(X^k, X^{k-1}) . $$
$n > k$ için sağdaki grup madde 1 gereğince $0$'dır, dolayısıyla soldaki dönüşüm örtendir. Tümevarımla $H_n(X^k)$, $n > 0$ için $0$ olan $H_n(X^0)$'ın görüntüsüdür.

Madde 3 için $(X^{m+1}, X^m)$ çiftinin dizisi şunu verir:
$$ H_{n+1}(X^{m+1}, X^m) \to H_n(X^m) \to H_n(X^{m+1}) \to H_n(X^{m+1}, X^m) . $$
$m \ge k > n$ için dıştaki iki grup madde 1 gereğince $0$'dır. Demek ki bütün $m \ge k$ için $H_n(X^k) \to H_n(X^m)$ bir izomorfizmadır. $X$'in boyutu sonlu bir $N$ ise $m = N$ alın; $X^N = X$'tir. Genel durumda $X$'in bir tekil zinciri, görüntüleri kompakt olan simplekslerin sonlu bir toplamıdır. @thm:cw-compact-finite gereğince her kompakt küme sonlu sayıda hücreyle kesişir, dolayısıyla zincir bir $X^m$ iskeletinin içindedir. Demek ki $X$'in her çevrimi bir $X^m$'nin içindedir ve $X^k$'nin, $X$'te sınır olan bir çevrimi, bir $X^m$'de sınırdır. O hâlde $H_n(X^k) \to H_n(X)$ örten ve birebirdir.
:::

## Hücresel zincir kompleksi

$(X^k, X^{k-1})$ çiftlerinin dizileri @fig:cell-cellular-diagram içindeki diyagramda birbirine eklenir. $\partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1})$, $(X^k, X^{k-1})$ çiftinin sınır dönüşümü ve $j_k \colon H_k(X^k) \to H_k(X^k, X^{k-1})$, içerme dönüşümünün verdiği dönüşüm olsun. Şöyle alın:
$$ d_k = j_{k-1} \circ \partial_k \colon H_k(X^k, X^{k-1}) \to H_{k-1}(X^{k-1}, X^{k-2}) . $$ {#eq:cell-dk}
O zaman $d_{k-1} d_k = j_{k-2} \, (\partial_{k-1} \, j_{k-1}) \, \partial_k = 0$'dır, çünkü $\partial_{k-1} \, j_{k-1}$, $(X^{k-1}, X^{k-2})$ çiftinin dizisindeki ardışık iki dönüşümün bileşkesidir.

::: figure fig:cell-cellular-diagram {fig=g5-cell-cellular-diagram width=0.95}
Hücresel sınırı tanımlayan diyagram. Yatay satır, $d_{n+1} = j_n \partial_{n+1}$ ve $d_n = j_{n-1} \partial_n$ ile, hücresel zincir kompleksidir. Çapraz parçalar $(X^{n+1}, X^n)$, $(X^n, X^{n-1})$ ve $(X^{n-1}, X^{n-2})$ çiftlerinin dizilerinin parçalarıdır. $H_n(X^{n-1})$ ve $H_{n-1}(X^{n-2})$ grupları $0$'dır ve $H_n(X^{n+1}) \cong H_n(X)$'tir.
:::

::: definition def:cell-cellular-complex (Hücresel zincir kompleksi) {lean="none: the definition uses relative homology, which Mathlib does not have"}
$X$ bir CW kompleksi olsun. $X$'in **hücresel zincir kompleksi** (cellular chain complex), grupları $C^{\mathrm{CW}}_k(X) = H_k(X^k, X^{k-1})$ ve sınır dönüşümleri, $d_0 = 0$ olmak üzere, @eq:cell-dk ile verilen $d_k$ olan zincir kompleksidir. $H^{\mathrm{CW}}_k(X)$ homolojisi, $X$'in **hücresel homoloji**sidir (cellular homology).
:::

@lem:cell-skeleta gereğince $C^{\mathrm{CW}}_k(X)$, $k$-hücreler üzerinde serbest Abel grubudur. Sonlu bir kompleks için, $c_k$ $k$-hücrelerin sayısı olmak üzere, $\mathbb{Z}^{c_k}$'dir. Demek ki hücresel homoloji, Bölüm 6'daki gibi tam sayı matrislerinden hesaplanır, ama her simpleks için değil, her hücre için bir satır ve bir sütunla.

::: theorem thm:cell-cellular-singular (Hücresel ve tekil homoloji aynıdır) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Her $X$ CW kompleksi ve her $n \ge 0$ için $H^{\mathrm{CW}}_n(X) \cong H_n(X)$'tir.
:::

::: proof
@fig:cell-cellular-diagram içindeki diyagramı okuyoruz. @lem:cell-skeleta lemmasının 2. maddesi gereğince $H_n(X^{n-1}) = 0$'dır, dolayısıyla $(X^n, X^{n-1})$ çiftinin dizisi $j_n$'nin birebir olduğunu gösterir. Aynı biçimde $H_{n-1}(X^{n-2}) = 0$ olduğundan $j_{n-1}$ birebirdir.

Birincisi, $j_{n-1}$ birebir olduğundan $\ker d_n = \ker (j_{n-1} \partial_n) = \ker \partial_n$'dir. $H_n(X^n, X^{n-1})$'de tamlık gereğince $\ker \partial_n = \operatorname{im} j_n$'dir. $j_n$ birebir olduğundan $H_n(X^n)$'yi izomorfik olarak $\ker d_n$ üzerine gönderir.

İkincisi, $\operatorname{im} d_{n+1} = j_n(\operatorname{im} \partial_{n+1})$'dir. Demek ki $j_n$ şu izomorfizmayı indükler:
$$ H_n(X^n) / \operatorname{im} \partial_{n+1} \to \ker d_n / \operatorname{im} d_{n+1} = H^{\mathrm{CW}}_n(X) . $$
Üçüncüsü, $(X^{n+1}, X^n)$ çiftinin dizisi şudur:
$$ H_{n+1}(X^{n+1}, X^n) \xrightarrow{\partial_{n+1}} H_n(X^n) \to H_n(X^{n+1}) \to H_n(X^{n+1}, X^n) = 0 . $$
Demek ki $H_n(X^{n+1}) \cong H_n(X^n) / \operatorname{im} \partial_{n+1}$'dir. Sonuncusu, @lem:cell-skeleta lemmasının 3. maddesi gereğince $H_n(X^{n+1}) \cong H_n(X)$'tir. Dört izomorfizmayı birleştirmek $H^{\mathrm{CW}}_n(X) \cong H_n(X)$ verir.
:::

Hemen iki olgu çıkar. $X$'in boyutu $N$ ise, $C^{\mathrm{CW}}_n(X) = 0$ olduğundan, $n > N$ için $H_n(X) = 0$'dır. $X$'in $n$ boyutlu $c_n$ hücresi varsa $H_n(X)$, $\mathbb{Z}^{c_n}$'nin bir alt grubunun bölüm grubu olarak, en çok $c_n$ elemanla üretilir. Komşu boyutlarda iki hücresi olmayan bir kompleksin bütün hücresel sınırları $0$'dır. Demek ki bütün hücrelerin boyutu çift sayı ise $H_n(X)$, $n$-hücreler üzerinde serbesttir.

## Derecelerle sınır

$d_k$'nin tanımı homolojiyi kullanır ve hesap için yapıştırma dönüşümleri cinsinden bir formül gerekir. $\beta \in J_{k-1}$ için, $H_{k-1}$'in @prop:exc-good-pair-quotient altında $\iota_{k-1}$'in verdiği üreteciyle, $S^{k-1}_\beta = D^{k-1} / S^{k-2}$ olsun.
$$ q_\beta \colon X^{k-1} \to X^{k-1} / (X^{k-1} \setminus e_\beta) \cong S^{k-1}_\beta $$
dönüşümü, $e_\beta$ açık hücresinin dışındaki her şeyi tek bir noktaya çökertsin. Homeomorfizma, @lem:cell-skeleta ispatındaki gibi, $\Phi_\beta$'dan gelir. $S^{k-1} = \partial D^k$'ye, $\tilde{H}_{k-1}(S^{k-1})$'in $\partial \iota_k$ üretecini verin.

::: theorem thm:cell-boundary-formula (Hücresel sınır formülü) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$X$ bir CW kompleksi ve $\alpha \in J_k$ olsun.

1. $k \ge 2$ için $d_k(e_\alpha) = \sum_{\beta \in J_{k-1}} d_{\alpha \beta} \, e_\beta$'dır; burada $d_{\alpha \beta}$, $q_\beta \circ \varphi_\alpha \colon S^{k-1} \to S^{k-1}_\beta$ dönüşümünün derecesidir. $d_{\alpha \beta}$'ların yalnızca sonlu sayıda olanı sıfırdan farklıdır.
2. $k = 1$ için $\iota_1$'i, $\tilde{H}_0(S^0)$'da $\partial \iota_1 = [1] - [-1]$ olacak biçimde seçin. O zaman $d_1(e_\alpha) = \varphi_\alpha(1) - \varphi_\alpha(-1)$, yani bitiş noktası eksi başlangıç noktasıdır.
:::

::: proof
Madde 1 için, $q$ bölüm dönüşümü olmak üzere, şu diyagramı ele alın:
$$ \begin{array}{ccccc} H_k(D^k, S^{k-1}) & \xrightarrow{\Phi_{\alpha *}} & H_k(X^k, X^{k-1}) & & \\ \downarrow \partial & & \downarrow \partial_k & & \\ \tilde{H}_{k-1}(S^{k-1}) & \xrightarrow{\varphi_{\alpha *}} & \tilde{H}_{k-1}(X^{k-1}) & \xrightarrow{q_*} & \tilde{H}_{k-1}(X^{k-1} / X^{k-2}) \end{array} $$
Kare değişmelidir, çünkü $\Phi_\alpha$, çiftlerin, $S^{k-1}$'e kısıtlaması $\varphi_\alpha$ olan bir dönüşümüdür. $D^k$ büzülebilir olduğundan soldaki dönüşüm bir izomorfizmadır. @prop:exc-good-pair-quotient gereğince $q_*$, $j_{k-1}$'in ardından $H_{k-1}(X^{k-1}, X^{k-2}) \cong \tilde{H}_{k-1}(X^{k-1} / X^{k-2})$ izomorfizmasıdır. Demek ki $d_k(e_\alpha)$, $q_* \varphi_{\alpha *}(\partial \iota_k)$'ye karşılık gelir.

$X^{k-2}$, $e_\beta$'nın dışında olduğundan $q_\beta$ dönüşümü $X^{k-1} / X^{k-2}$ üzerinden çarpanlara ayrılır. $\bar{q}_\beta \colon X^{k-1} / X^{k-2} \to S^{k-1}_\beta$ indüklenen dönüşüm olsun. $(D^{k-1}, S^{k-2})$ üzerindeki $\bar{q}_\beta \circ q \circ \Phi_\gamma$ bileşkesi $\gamma \neq \beta$ için sabittir, $\gamma = \beta$ için ise $S^{k-1}_\beta$ üzerine bölüm dönüşümüdür. Demek ki $\bar{q}_{\beta *}$, $e_\gamma$'nın sınıfını $\gamma \neq \beta$ için $0$'a, $\gamma = \beta$ için üretece gönderir. Yani $e_\beta$'nın katsayısını okur. $q_* \varphi_{\alpha *}(\partial \iota_k)$'ye uygulandığında $(q_\beta \circ \varphi_\alpha)_*(\partial \iota_k)$'yi, yani üretecin $d_{\alpha \beta}$ katını verir. $\varphi_\alpha(S^{k-1})$ görüntüsü kompakttır, dolayısıyla yalnızca sonlu sayıda hücreyle kesişir (@thm:cw-compact-finite). Öteki $\beta$'lar için $q_\beta \circ \varphi_\alpha$ sabittir ve $d_{\alpha \beta} = 0$'dır.

Madde 2 için, $H_0(X^0)$'da $\partial_1(e_\alpha) = \varphi_{\alpha *}([1] - [-1]) = [\varphi_\alpha(1)] - [\varphi_\alpha(-1)]$'dir ve $j_0$, $H_0(X^0)$'ın birim dönüşümüdür.
:::

$d_{\alpha \beta}$ tam sayısı çoğu zaman @lem:cell-local-sum ile bulunur. $e_\beta$ açık hücresinde, $\varphi_\alpha$ altındaki ters görüntüsü sonlu olan bir $y$ noktası seçin. $q_\beta \circ \varphi_\alpha$'nın, her $x$ ters görüntüsünün bir $U$ komşuluğunu $y$'nin bir $V$ komşuluğu üzerine homeomorf olarak gönderdiğini varsayın. O zaman $H_{k-1}(U, U \setminus x)$ yerel grubunu $H_{k-1}(V, V \setminus y)$ üzerine izomorfik olarak gönderir, dolayısıyla her ters görüntünün katkısı $+1$ ya da $-1$'dir. Bir kelime boyunca yapıştırılmış bir $2$-hücre için, $x$ ayrıtının içindeki bir noktanın ters görüntüleri, kelimede $x$ ya da $x^{-1}$ okunan yerlerdedir. Her $x$'in katkısı $+1$, her $x^{-1}$'in katkısı $-1$'dir ve bu, @sec:cell-examples kısmındaki sayımdır.

::: check chk:cell-cellular
1. Bir $0$-hücresi olan ve öteki bütün hücrelerinin boyutu $3$ ya da daha büyük bir tek sayı olan bir CW kompleksinin bütün hücresel sınırlarının $0$ olduğunu gösterin.
2. Sonlu bir çizge $1$ boyutlu bir CW kompleksidir. Çizge bir simpleksel kompleks olduğunda, hücresel kompleksinin Bölüm 6'nın simpleksel kompleksi olduğunu @thm:cell-boundary-formula teoreminin 2. maddesiyle gösterin.
3. Bir $X$ CW kompleksi için $c_0 = 1$, $c_1 = 3$, $c_2 = 3$'tür ve başka hücre yoktur. $H_1(X)$ ve $H_2(X)$'in olabilecek en büyük rankları nedir?
:::

---
title: "Projektif uzaylar"
source: content/G5-algebraic-topology/10-cup-products/05-cup-projective.md
source_hash: "ec4a98c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir projektif uzayın her sınıfının, en düşük dereceli sınıfın bir kuvveti olduğunu gösterir.

::: theorem thm:cup-projective (Projektif uzayların halkaları) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$n \ge 1$ olsun.

1. $\alpha$'nın derecesi $1$ olmak üzere $H^*(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2[\alpha] / (\alpha^{n+1})$'dir.
2. $\alpha$'nın derecesi $2$ olmak üzere $H^*(\mathbb{C}P^n) \cong \mathbb{Z}[\alpha] / (\alpha^{n+1})$'dir.

İki durumda da $\mathbb{R}P^{n-1}$'in ya da $\mathbb{C}P^{n-1}$'in içerme dönüşümü $\alpha$'yı $\alpha$'ya gönderir.
:::

Gruplar bilinmektedir: $0$'dan $2 n$'ye kadar olan çift $k$ sayıları için $H^k(\mathbb{C}P^n) \cong \mathbb{Z}$, öteki durumlarda $0$'dır (@prop:cell-cpn, @prop:coh-free-case) ve $0 \le k \le n$ için $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir (@prop:coh-rpn). Teorem, $k \le n$ için $\alpha^k$'nin $H^{2k}(\mathbb{C}P^n)$'yi ürettiğini, $k$ derecesiyle $\mathbb{R}P^n$ için de aynısını söyler. Madde 2'yi ispatlıyoruz. Madde 1'in ispatı, gerçek koordinatlarla ve $\mathbb{Z}/2$ katsayılarıyla aynıdır ve @exr:cup-rpn-proof alıştırmasıdır.

## Daha küçük bir projektif uzaya kısıtlama

@prop:cw-projective gereğince $\mathbb{C}P^{n-1}$, $\mathbb{C}P^n$'nin $(2n-2)$-iskeletidir ve $\mathbb{C}P^n / \mathbb{C}P^{n-1} \cong S^{2n}$'dir. Çift iyi bir çifttir, dolayısıyla @prop:exc-good-pair-quotient ve @cor:coh-quasi-iso gereğince $H^k(\mathbb{C}P^n, \mathbb{C}P^{n-1}) \cong \tilde{H}^k(S^{2n})$'dir ve bu, $k < 2 n$ için $0$'dır. O zaman çiftin dizisi, $H^k(\mathbb{C}P^n) \to H^k(\mathbb{C}P^{n-1})$ kısıtlamasının $k \le 2 n - 2$ için bir izomorfizma olduğunu gösterir. Böyle dönüşümlerin bileşkesi alınınca, $\mathbb{C}P^i$'ye kısıtlama $k \le 2 i$ derecelerinde bir izomorfizmadır.

Demek ki $n$ üzerinde tümevarımla şunu ispatlamak yeter. $n \ge 2$ ve $1 \le i \le n - 1$ olsun ve $a \in H^{2i}(\mathbb{C}P^n)$ ve $b \in H^{2n-2i}(\mathbb{C}P^n)$ üreteçler olsun. O zaman $a \smile b$, $H^{2n}(\mathbb{C}P^n)$'yi üretir. Gerçekten, $\alpha \in H^2(\mathbb{C}P^n)$'nin kısıtlaması $H^2(\mathbb{C}P^{n-1})$'in üreteci olsun. Kısıtlama bir halka dönüşümüdür, dolayısıyla tümevarım varsayımı gereğince $k \le n - 1$ için $\alpha^k$, $H^{2k}(\mathbb{C}P^n)$'yi üretir. O zaman $\alpha^n = \alpha \smile \alpha^{n-1}$, $H^{2n}$'yi üretir ve $H^{2n+2}(\mathbb{C}P^n) = 0$ olduğundan $\alpha^{n+1} = 0$'dır. $n = 1$ durumu, $\alpha^2 \in H^4(S^2) = 0$ olan $\mathbb{C}P^1 = S^2$'dir.

## Yerel bir çarpım

$A$, $X$'te açık ve $B$, $Y$'de açık olmak üzere $(X, A)$ ve $(Y, B)$ çiftleri için $a \in H^p(X, A; R)$ ile $b \in H^q(Y, B; R)$'nin bağıl çapraz çarpımı $a \times b = p_1^* a \smile p_2^* b$'dir. @eq:cup-relative gereğince $H^{p+q}(X \times Y, A \times Y \cup X \times B; R)$'dedir.

::: lemma lem:cup-local (Yerel çapraz çarpım) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$p, q \ge 1$ olsun ve $a$ ve $b$, $H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0) \cong \mathbb{Z}$ ve $H^q(\mathbb{R}^q, \mathbb{R}^q \setminus 0) \cong \mathbb{Z}$ gruplarını üretsin. O zaman $a \times b$, $H^{p+q}(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0) \cong \mathbb{Z}$'yi üretir.
:::

::: proof
$S^p = \mathbb{R}^p \cup \{ \infty \}$ olsun. $S^p \setminus 0$ kümesi büzülebilirdir, dolayısıyla $H^p(S^p, S^p \setminus 0) \to H^p(S^p)$ bir izomorfizmadır. $\infty$'u eksizyonla çıkarmak bir $H^p(S^p, S^p \setminus 0) \to H^p(\mathbb{R}^p, \mathbb{R}^p \setminus 0)$ izomorfizması verir (@thm:coh-cohomology-axioms). Demek ki $a$ ve $b$, kürelerin $a''$ ve $b''$ sınıflarından gelir ve bunlar $H^p(S^p)$ ve $H^q(S^q)$'nun $a'$ ve $b'$ üreteçlerine gider.

$Z = S^p \times S^q$ ve $o = (0, 0)$ olsun. O zaman $a'' \times b'' \in H^{p+q}(Z, Z \setminus o)$'dur. $H^{p+q}(Z)$'deki görüntüsü, @thm:cup-kunneth gereğince bir üreteç olan $a' \times b'$'dür. $(\mathbb{R}^{p+q}, \mathbb{R}^{p+q} \setminus 0)$'a kısıtlaması $a \times b$'dir ve bu kısıtlama, $S^p \vee S^q = Z \setminus \mathbb{R}^{p+q}$ kapalı kümesinin eksizyonu gereğince bir izomorfizmadır.

Geriye $H^{p+q}(Z, Z \setminus o) \to H^{p+q}(Z)$'nin bir izomorfizma olduğunu görmek kalır. $Z$ uzayı, bir $(p+q)$-hücre yapıştırılmış $S^p \vee S^q$'dur ve $o$ o hücrededir. Demek ki, @thm:svk-attach-cell ispatındaki gibi, $Z \setminus o$'nun $S^p \vee S^q$ üzerine bir deformasyon retraksiyonu vardır. @prop:cup-wedge gereğince $H^{p+q}(S^p \vee S^q) = 0$'dır ve $a' \times 1$ ve $1 \times b'$'nün kısıtlamaları iki kürenin sınıfları olduğundan $H^{p+q-1}(Z) \to H^{p+q-1}(S^p \vee S^q)$ örtendir. $(Z, Z \setminus o)$ çiftinin dizisi iddiayı verir.
:::

## İspat

Noktaları $[z_0 : \cdots : z_n]$ olan $X = \mathbb{C}P^n$ olsun ve $1 \le i \le n - 1$ olsun. Şu doğrusal alt uzayları ele alın:
$$ P = \{ z_{i+1} = \cdots = z_n = 0 \} \cong \mathbb{C}P^i , \qquad Q = \{ z_0 = \cdots = z_{i-1} = 0 \} \cong \mathbb{C}P^{n-i} . $$
Bunlar tek bir $x = [e_i]$ noktasında kesişir; orada yalnızca $z_i$ $0$ değildir. $A = X \setminus Q$ ve $B = X \setminus P$ olsun; bunlar açıktır ve $A \cup B = X \setminus x$'tir. Bazı koordinatları $t \in [0, 1]$ ile ölçeklemek şu deformasyon retraksiyonlarını verir:

1. $A$'nın, $z_i, \ldots, z_n$ ölçeklenerek, $\{ z_i = \cdots = z_n = 0 \} \cong \mathbb{C}P^{i-1}$ üzerine;
2. $B$'nin, $z_0, \ldots, z_i$ ölçeklenerek, $\{ z_0 = \cdots = z_i = 0 \} \cong \mathbb{C}P^{n-i-1}$ üzerine;
3. $X \setminus x$'in, $z_i$ ölçeklenerek, $\Pi = \{ z_i = 0 \} \cong \mathbb{C}P^{n-1}$ üzerine.

$U = \{ z_i \ne 0 \} = X \setminus \Pi$ olsun. $z_i = 1$ almak $U$'yu $\mathbb{C}^n = V \times W$ ile özdeşleştirir; burada $V = \mathbb{C}^i$'nin koordinatları $z_0, \ldots, z_{i-1}$'dir, $W = \mathbb{C}^{n-i}$'ninkiler ise öteki koordinatlardır. O zaman $U \cap A = (V \setminus 0) \times W$, $U \cap B = V \times (W \setminus 0)$ ve $U \cap (A \cup B) = \mathbb{C}^n \setminus 0$'dır. @eq:cup-relative ile verilen bağıl kup çarpımları ve bunların doğallığı, düşey dönüşümleri kısıtlamalar olan değişmeli bir diyagram verir:
$$ \begin{array}{ccccc} H^{2i}(X) & \times & H^{2n-2i}(X) & \to & H^{2n}(X) \\ \uparrow & & \uparrow & & \uparrow \\ H^{2i}(X, A) & \times & H^{2n-2i}(X, B) & \to & H^{2n}(X, X \setminus x) \\ \downarrow & & \downarrow & & \downarrow \\ H^{2i}(U, U \cap A) & \times & H^{2n-2i}(U, U \cap B) & \to & H^{2n}(U, U \setminus x) \end{array} $$ {#eq:cup-projective-diagram}
Altı düşey dönüşümün hepsinin izomorfizma olduğunu gösteriyoruz. O zaman üst satırdaki üreteçlerin bir çarpımı, alt satırdaki üreteçlerin bir çarpımına karşılık gelir; bu da @lem:cup-local gereğince grubu üretir ve ispat tamamlanır.

*Yukarı giden dönüşümler.* $(X, A)$ çiftinin dizisi gereğince, $H^{2i-1}(A) = H^{2i}(A) = 0$ ise $H^{2i}(X, A) \to H^{2i}(X)$ dönüşümü bir izomorfizmadır. Bu sağlanır, çünkü $A$, boyutu $2 i - 2$ olan $\mathbb{C}P^{i-1}$'in homotopi tipine sahiptir. Aynı argüman, 2. ve 3. retraksiyonlarla, $B$ ve $X \setminus x$ için de işler.

*Sağdaki aşağı giden dönüşüm.* $\Pi$ kapalı kümesi $X \setminus x$ açık kümesinin içindedir, dolayısıyla $\Pi$'yi eksizyonla çıkarmak bir izomorfizma verir.

*Soldaki aşağı giden dönüşümler.* Burada $\Pi$, $A$'nın içinde değildir, dolayısıyla $P$ üzerinden karşılaştırıyoruz. Kısıtlama şu dönüşümleri verir:
$$ H^{2i}(X, A) \to H^{2i}(U, U \cap A) \to H^{2i}(U \cap P, U \cap P \setminus x) , $$
ve bunların bileşkesi aynı zamanda $H^{2i}(X, A) \to H^{2i}(P, P \setminus x) \to H^{2i}(U \cap P, U \cap P \setminus x)$ bileşkesidir. İkinci yolda birinci dönüşüm bir izomorfizmadır. Gerçekten, $P \setminus x$'in, $\mathbb{C}P^{i-1}$'in bir kopyası üzerine bir deformasyon retraksiyonu vardır; dolayısıyla yukarı giden dönüşümlerdeki gibi iki grup $H^{2i}(X)$ ve $H^{2i}(P)$'ye eşittir ve $P = \mathbb{C}P^i$'ye kısıtlama bir izomorfizmadır. İkinci dönüşüm $P \cap \Pi$'nin bir eksizyonudur. Birinci yolda ikinci dönüşüm, $(V \times W, (V \setminus 0) \times W)$'den $(V \times 0, (V \setminus 0) \times 0)$'a kısıtlamadır; bu, çiftlerin bir homotopi denkliğidir. Demek ki birinci yolun birinci dönüşümü bir izomorfizmadır. $B$ için dönüşüm, $P$ yerine $Q$ ile aynıdır.

@eq:cup-projective-diagram diyagramının alt satırı, $p = 2 i$ ve $q = 2 n - 2 i$ ile, @lem:cup-local lemmasındaki bağıl çapraz çarpımın $V \times W$'nin izdüşümleri boyunca geri çekilmiş hâlidir. Bu izdüşümler çiftlerin homotopi denklikleridir, dolayısıyla üreteçleri üreteçlere gönderir.

## Sonuçlar

Halka gruplardan daha incedir. $S^2 \vee S^4$ uzayının grupları $\mathbb{C}P^2$'ninkilerle aynıdır, ama @prop:cup-wedge gereğince bu uzaydaki $2$ dereceli her sınıfın karesi $H^4(S^2) = 0$'ın görüntüsündedir. $\mathbb{C}P^2$'de $\alpha^2$ karesi $H^4$'ü üretir, dolayısıyla iki uzay homotopi denk değildir.

$\mathbb{Z}/2$ üzerinde $k \le n$ için $\alpha^k \ne 0$'dır, dolayısıyla $\alpha^n$, $H^n(\mathbb{R}P^n; \mathbb{Z}/2)$'nin üretecidir. Kısım 10.6'nın kullandığı olgu budur. $f^* \alpha = \alpha$ olan bir $f \colon \mathbb{R}P^m \to \mathbb{R}P^n$ dönüşümü için $m \le n$ olmalıdır: aksi hâlde $\mathbb{R}P^n$'nin halkasında $\alpha^{n+1} = 0$, ama $\mathbb{R}P^m$'nin halkasında $f^* \alpha^{n+1} = \alpha^{n+1} \ne 0$ olurdu.

::: check chk:cup-projective
1. @thm:cup-projective ile, $H^*(\mathbb{R}P^5; \mathbb{Z}/2)$'de $\alpha^k \ne 0$ olan bütün $k$'leri ve $H^k(\mathbb{C}P^3) \ne 0$ olan $k$ tam sayılarını bulun.
2. İspatta, $n = 2$ ve $i = 1$ için, $P$, $Q$ ve $\Pi$ alt uzaylarını ve $x$ noktasını belirtin.
3. Her $\mathbb{C}P^2 \to \mathbb{C}P^2$ dönüşümünün, bir $d$ tam sayısı için $\alpha$'yı $d \alpha$'ya ve $\alpha^2$'yi $d^2 \alpha^2$'ye gönderdiğini gösterin.
:::

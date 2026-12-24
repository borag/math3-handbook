---
title: Rank teoremi
source: content/G4-manifolds/03-submersions-immersions/02-sie-rank-theorem.md
source_hash: "b0620836"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rankı $r$ olan bir doğrusal dönüşüm, uygun tabanlarda $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$ dönüşümüdür. Rank teoremi aynı şeyi, tabanlar yerine haritalar kullanarak, sabit rankı $r$ olan bir pürüzsüz dönüşüm için söyler. İspatı, N2'deki ters fonksiyon teoreminin iki kez kullanılmasıdır.

## Teoremin ifadesi

::: theorem thm:sie-rank-theorem (Rank teoremi) {lean="none: Mathlib has no constant rank theorem"}
$F \colon M \to N$, boyutları $m$ ve $n$ olan manifoldlar arasında bir pürüzsüz dönüşüm olsun ve rankı bir $p$ noktasının bir komşuluğunda sabit ve $r$'ye eşit olsun. O zaman $M$'nin $p$ noktasında bir $(U, \varphi)$ haritası ve $N$'nin $F(p)$ noktasında bir $(V, \psi)$ haritası vardır öyle ki $F(U) \subseteq V$ olur ve şu eşitlik sağlanır:
$$ \psi \circ F \circ \varphi^{-1}(x^1, \dots, x^r, x^{r+1}, \dots, x^m) = (x^1, \dots, x^r, 0, \dots, 0) . $$ {#eq:sie-rank-form}
:::

Bu teoreme **rank teoremi** (rank theorem) denir; sabit rank teoremi adı da kullanılır. @eq:sie-rank-form içindeki haritalarda, $F$'nin $p$ yakınındaki seviye kümeleri $x^1, \dots, x^r$ değerlerinin sabit tutulduğu dilimlerdir. $U$'nun görüntüsü ise son $n - r$ koordinatın sıfır olduğu dilimdir. Sabit rank varsayımı önemlidir. @chk:sie-rank içindeki $F(x, y) = (x^2, y)$ dönüşümünün rankı $x = 0$ doğrusu üzerinde $1$, başka yerlerde $2$'dir. $(0, 0)$'ın her komşuluğunun görüntüsü $x \ge 0$ yarı düzleminde kalır ve $(0, 0)$ yakınında $x > 0$ olan noktalar içerir. Bu yüzden görüntü bir doğrunun parçası değildir ve açık küme de değildir. Dolayısıyla hiçbir harita, $r = 1$ ya da $r = 2$ için @eq:sie-rank-form biçimlerinden birini vermez.

## İspat

Plan dört adımdan oluşur. Önce haritalarda çalışır ve koordinatların sırasını değiştiririz, böylece Jacobi matrisinin $r \times r$ boyutunda bir bloğu tersinir olur. Sonra $M$'de ters fonksiyon teoreminden gelen bir koordinat değişimi, $F$'nin ilk $r$ bileşenini $x^1, \dots, x^r$ yapar. Sonra sabit rank, öbür bileşenlerin yalnızca $x^1, \dots, x^r$'ye bağlı olmasını zorunlu kılar. Son olarak $N$'de bir koordinat değişimi onları ortadan kaldırır.

::: proof
*Adım 1: $\mathbb{R}^m$ ve $\mathbb{R}^n$'ye indirgeyin.* $p$ ve $F(p)$ noktalarında haritalar alın ve $F$'yi yerel temsilcisiyle değiştirin. Böylece $F$, $\mathbb{R}^m$'nin açık bir $W_0$ alt kümesinden $\mathbb{R}^n$'ye giden bir pürüzsüz dönüşümdür ve $p = \mathbf{0}$, $F(\mathbf{0}) = \mathbf{0}$ ve $W_0$ üzerinde $\operatorname{rank} DF = r$ olur. $DF(\mathbf{0})$ matrisinin tersinir bir $r \times r$ alt matrisi vardır. $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin koordinatlarının sırasını değiştirirsek, ki bunlar doğrusal haritalardır, bu alt matris sol üst blok olur. $\mathbb{R}^m$'nin noktalarını $\mathbf{x} \in \mathbb{R}^r$ ve $\mathbf{y} \in \mathbb{R}^{m-r}$ olmak üzere $(\mathbf{x}, \mathbf{y})$ biçiminde yazın ve $F = (Q, R)$ yazın; burada $Q$, $F$'nin ilk $r$ bileşenidir. O zaman $\partial Q / \partial \mathbf{x}$ matrisi $\mathbf{0}$ noktasında tersinirdir.

*Adım 2: $Q$'yu düzleştirin.* $W_0$ üzerinde $\varphi(\mathbf{x}, \mathbf{y}) = \big( Q(\mathbf{x}, \mathbf{y}), \mathbf{y} \big)$ olsun. Bu dönüşümün $\mathbf{0}$ noktasındaki Jacobi matrisi şudur:
$$ D\varphi(\mathbf{0}) = \begin{pmatrix} \partial Q / \partial \mathbf{x} & \partial Q / \partial \mathbf{y} \\ 0 & I_{m-r} \end{pmatrix} , $$
Bu matris tersinirdir. Ters fonksiyon teoremine (@thm:inverse-function) göre $\varphi$, $\mathbf{0}$'ı içeren açık bir $U_0$ kümesini, $\mathbf{0}$'ı içeren açık bir $W$ kümesi üzerine difeomorf olarak götürür. Yani $\varphi$, $\mathbb{R}^m$'nin $\mathbf{0}$ yakınında bir haritasıdır. Tersi $\varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big)$ biçimindedir ve $Q\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) = \mathbf{u}$ sağlanır. Dolayısıyla
$$ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, \tilde{R}(\mathbf{u}, \mathbf{y}) \big) , \qquad \tilde{R}(\mathbf{u}, \mathbf{y}) = R\big( A(\mathbf{u}, \mathbf{y}), \mathbf{y} \big) . $$

*Adım 3: Sabit ranktan yararlanın.* $F \circ \varphi^{-1}$ dönüşümünün Jacobi matrisi şudur:
$$ \begin{pmatrix} I_r & 0 \\ \partial \tilde{R} / \partial \mathbf{u} & \partial \tilde{R} / \partial \mathbf{y} \end{pmatrix} . $$
Zincir kuralına göre bu matris, $DF$ ile tersinir $D\varphi^{-1}$ matrisinin çarpımıdır, bu yüzden $W$ üzerinde rankı $r$'dir. İlk $r$ satırla yapılan satır işlemleri $\partial \tilde{R} / \partial \mathbf{u}$ bloğunu sıfırlar ve rankı değiştirmez. Böylece rank $r + \operatorname{rank}(\partial \tilde{R} / \partial \mathbf{y})$ olur ve $W$ üzerinde $\partial \tilde{R} / \partial \mathbf{y} = 0$ bulunur. $W$'yi, $\mathbf{0}$ merkezli açık yuvarların bir $W' \times W''$ çarpımına küçültün. $\mathbf{y}$ yönlerindeki her doğru parçası boyunca $\tilde{R}$ sabittir, bu yüzden $\tilde{R}(\mathbf{u}, \mathbf{y}) = S(\mathbf{u})$ olur, burada $S(\mathbf{u}) = \tilde{R}(\mathbf{u}, \mathbf{0})$ ve $S$, $W'$ üzerinde pürüzsüz bir dönüşümdür.

*Adım 4: $S$'yi düzleştirin.* $\mathbb{R}^n$'nin açık $V = W' \times \mathbb{R}^{n-r}$ kümesi üzerinde $\psi(\mathbf{v}, \mathbf{w}) = \big( \mathbf{v}, \mathbf{w} - S(\mathbf{v}) \big)$ olsun. Bu, $V$'den kendi üzerine bir difeomorfizmadır ve tersi $(\mathbf{v}, \mathbf{w}) \mapsto \big( \mathbf{v}, \mathbf{w} + S(\mathbf{v}) \big)$ dönüşümüdür, dolayısıyla $\psi$ bir haritadır. $(\mathbf{u}, \mathbf{y}) \in W' \times W''$ için $F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) \big)$ noktası $V$ içindedir ve
$$ \psi \circ F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y}) = \big( \mathbf{u}, S(\mathbf{u}) - S(\mathbf{u}) \big) = (\mathbf{u}, \mathbf{0}) . $$
$Z \subseteq \mathbb{R}^n$, $N$'nin, Adım 1'de alınan $F(p)$ noktasındaki haritasının görüntüsü olsun. $F \circ \varphi^{-1}(\mathbf{u}, \mathbf{y})$ noktaları $V \cap Z$ içindedir ve $\psi$'nin açık $V \cap Z$ kümesine kısıtlaması hâlâ bir haritadır. $U = \varphi^{-1}(W' \times W'')$ alınıp ilk haritalarla bileşke yapıldığında bu, @eq:sie-rank-form eşitliğini verir.
:::

## Daldırmalar ve batırmalar

Bir daldırmanın rankı sabit ve $m$'ye eşittir, bir batırmanınki ise sabit ve $n$'ye eşittir. Bu yüzden teorem onlara ek bir varsayım olmadan uygulanır ve yerel biçimlerini verir.

::: corollary cor:sie-local-forms (Daldırmaların ve batırmaların yerel biçimleri) {lean="none: the proof needs the inverse function theorem for manifolds, which Mathlib does not have"}
$F \colon M \to N$ pürüzsüz olsun, $m = \dim M$ ve $n = \dim N$ ve $p \in M$ olsun.

1. $F$, $p$ noktasında bir daldırma ise $p$ ve $F(p)$ noktalarında öyle haritalar vardır ki bunlarda $F$, $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^m, 0, \dots, 0)$ dönüşümüdür.
2. $F$, $p$ noktasında bir batırma ise $p$ ve $F(p)$ noktalarında öyle haritalar vardır ki bunlarda $F$, $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^n)$ dönüşümüdür.
:::

::: proof
@prop:sie-rank-semicontinuous gereğince $F$'nin rankı $p$'nin bir komşuluğunda $m$'dir (ya da $n$'dir), yani olabilecek en büyük değerdedir. $r = m$ (ya da $r = n$) ile @thm:sie-rank-theorem uygulanır. $r = n$ için eklenecek sıfır yoktur.
:::

@fig:sie-normal-forms içindeki resim iki biçimi de gösterir. Solda düzlemde $c(s) = (s, 0.5\sin 1.5s)$ eğrisi ve Adım 4'teki $\psi(x, y) = \big( x, y - 0.5\sin(1.5x) \big)$ haritası var. Bu harita eğriyi $y = 0$ ekseni yapar. Sağda, seviye eğrileri parabol olan $F(x, y) = y - 0.4x^2$ batırması ve Adım 2'deki $\varphi(x, y) = (x, y - 0.4x^2)$ haritası var. Bu haritada $F$, $(u, v) \mapsto v$ izdüşümü olur ve seviye eğrileri yatay doğrulardır.

::: figure fig:sie-normal-forms {fig=g4-sie-normal-forms width=1.0}
@cor:sie-local-forms içindeki yerel biçimler. (a) $c(s) = (s, 0.5\sin 1.5s)$ daldırması ve $\psi$ haritasının, yatay doğruları eğriyi izleyen bir ızgarası. (b) Aynı ızgara $\psi$'den sonra: eğri eksendir. (c) $F(x, y) = y - 0.4x^2$ batırmasının seviye eğrileri, $F = 0$ kalın çizilmiş. (d) $\varphi$ haritasından sonra seviye eğrileri yatay doğrulardır.
:::

$m = n$ için iki durum da ters fonksiyon teoremidir: aynı boyutlu manifoldlar arasındaki bir daldırma ya da batırma bir yerel difeomorfizmadır. Rank teoremi, sabit rankı olan dönüşümler için bir seviye kümesi teoremi de verir. $F$'nin rankı $M$ üzerinde sabit ve $r$'ye eşitse, @eq:sie-rank-form içindeki haritalarda her $F^{-1}(q)$ seviye kümesi $U$ ile $m - r$ boyutlu bir dilimde kesişir. @sec:sie-level-sets kısmında bu sonuç $r = n$ ile kullanılır.

::: check chk:sie-rank-theorem
1. $\mathbb{R}^2$ üzerinde $F(x, y) = x + y^2$ dönüşümünü, $\varphi(x, y) = (x + y^2, y)$ biçimindeki bir harita ile $(u, v) \mapsto u$ biçiminde yazın. $\varphi^{-1}$ nedir?
2. $F(x, y) = (x + y, (x + y)^2)$ dönüşümünün sabit rankı $1$'dir. Adım 3'teki $S$ dönüşümünü $(0, 0)$ noktasında bulun.
3. $m = n = 1$ olmak üzere $F(x) = x^3$ için teorem $0$ noktasında neden geçersizdir?
:::

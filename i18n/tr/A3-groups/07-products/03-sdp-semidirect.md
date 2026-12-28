---
title: Yarı direkt çarpımlar
source: content/A3-groups/07-products/03-sdp-semidirect.md
source_hash: "4f141994"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_3$ grubunun $N = A_3 = \langle (1\ 2\ 3) \rangle$ normal alt grubu ve $H = \langle (1\ 2) \rangle$ alt grubu vardır. Bunlar $\{e\}$ içinde kesişir ve $NH = S_3$ olur, ama $H$ normal değildir, bu yüzden $S_3$ bunların direkt çarpımı değildir. Yine de $S_3$'ün her elemanı tek bir biçimde bir $nh$ çarpımıdır ve bu çarpımları çarpabiliriz. $h_1$'i $n_2$'nin sağına geçirin:
$$ (n_1 h_1)(n_2 h_2) = n_1 (h_1 n_2 h_1^{-1}) \, h_1 h_2 . $$ {#eq:sdp-move}
$N$ normal olduğu için $h_1 n_2 h_1^{-1}$, $N$ içinde yer alır. Böylece $N$'yi, $H$'yi ve $H$'nin $N$ üzerinde eşlemeyle nasıl etki ettiğini bildiğimizde çarpım bilinir. $S_3$ içinde transpozisyon 3-devri ters çevirir: $(1\ 2)(1\ 2\ 3)(1\ 2)^{-1} = (1\ 3\ 2)$. Bu, @fig:sdp-opening içindeki sağ panelde ters çevrilmiş dış üçgendir. Bu kısım, böyle herhangi bir etkiden bir çarpım kurar.

## Tümleyenler

::: definition def:sdp-complement (Tümleyen)
$N$, bir $G$ grubunun normal alt grubu olsun. $N \cap H = \{e\}$ ve $NH = G$ koşullarını sağlayan bir $H$ alt grubuna $N$'nin bir **tümleyen**i (complement) denir.
:::

::: lean def:sdp-complement
:::

$H$, $N$'nin bir tümleyeni ise $G$'nin her elemanı, $n \in N$ ve $h \in H$ olmak üzere tek bir biçimde bir $nh$ çarpımıdır. $n_1 h_1 = n_2 h_2$ ise $n_2^{-1} n_1 = h_2 h_1^{-1}$, $N \cap H = \{e\}$ içinde yer alır. $nhN = hN$ yan kümesini $h$'ye gönderen $G/N \to H$ dönüşümü iyi tanımlıdır ve bir izomorfizmadır. Yani bir tümleyen, $G$ içinde bulunan bir $G/N$ kopyasıdır.

Her $h \in H$ için, $h$ ile eşleme (@def:hom-conjugation), $N$ normal olduğundan $N$'yi $N$'ye gönderir. Kısıtlaması
$$ \varphi_h \colon N \to N, \qquad \varphi_h(n) = h n h^{-1} $$
$N$'nin bir otomorfizmasıdır. Ayrıca $\varphi_{h_1 h_2} = \varphi_{h_1} \circ \varphi_{h_2}$ olur, yani $h \mapsto \varphi_h$, $H$'den $\operatorname{Aut}(N)$'ye bir homomorfizmadır. Bu gösterimle @eq:sdp-move şöyle okunur: $(n_1 h_1)(n_2 h_2) = n_1 \varphi_{h_1}(n_2) \, h_1 h_2$.

## Kuruluş

Şimdi iki gruptan ve bir homomorfizmadan yola çıkarak grubu kuralım.

::: definition def:sdp-semidirect (Yarı direkt çarpım)
$N$ ve $H$ birer grup olsun ve $\varphi \colon H \to \operatorname{Aut}(N)$, $h \mapsto \varphi_h$, bir homomorfizma olsun. $N \times H$ kümesinin şu çarpımla donatılmış hâline **yarı direkt çarpım** (semidirect product) denir ve bu küme $N \rtimes_\varphi H$ ile gösterilir:
$$ (n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), \ h_1 h_2) . $$ {#eq:sdp-semidirect}
:::

::: lean def:sdp-semidirect
:::

Her $\varphi_h$ birim dönüşüm ise @eq:sdp-semidirect, @def:sdp-direct-product içindeki çarpımdır ve $N \rtimes_\varphi H = N \times H$ olur. $\rtimes$ sembolü, $\times$ işaretini $N \trianglelefteq G$ içindeki üçgenle birleştirir ve üçgenin ucu normal çarpan $N$ tarafındadır. $\varphi$ bağlamdan anlaşılıyorsa $N \rtimes H$ yazarız.

::: theorem thm:sdp-semidirect-group (Yarı direkt çarpım bir gruptur)
$G = N \rtimes_\varphi H$ olsun. O zaman

1. $G$ bir gruptur; birimi $(e, e)$'dir ve $(n, h)^{-1} = (\varphi_{h^{-1}}(n^{-1}), h^{-1})$ olur;
2. $\hat N = \{(n, e)\}$, $N$'ye izomorf bir normal alt gruptur ve $\hat H = \{(e, h)\}$, $H$'ye izomorf bir alt gruptur ve $\hat N$'nin bir tümleyenidir;
3. $(e, h)$ ile eşleme $\hat N$ üzerinde $\varphi_h$ ile etki eder: $(e, h)(n, e)(e, h)^{-1} = (\varphi_h(n), e)$.
:::

::: proof
Birleşme özelliği için üç elemanı iki yolla çarpın:
$$ \big((n_1, h_1)(n_2, h_2)\big)(n_3, h_3) = (n_1 \varphi_{h_1}(n_2) \varphi_{h_1 h_2}(n_3), \ h_1 h_2 h_3) , $$
$$ (n_1, h_1)\big((n_2, h_2)(n_3, h_3)\big) = (n_1 \varphi_{h_1}(n_2 \varphi_{h_2}(n_3)), \ h_1 h_2 h_3) . $$
$\varphi_{h_1}$ bir homomorfizma olduğu için $\varphi_{h_1}(n_2 \varphi_{h_2}(n_3)) = \varphi_{h_1}(n_2) \varphi_{h_1}(\varphi_{h_2}(n_3))$ olur. $\varphi$ bir homomorfizma olduğu için $\varphi_{h_1} \circ \varphi_{h_2} = \varphi_{h_1 h_2}$ olur. Böylece iki sonuç aynıdır. $\varphi_e$ birim dönüşüm olduğu ve $\varphi_h(e) = e$ olduğu için $(e, e)$ bir birimdir. Ters için,
$$ (n, h)(\varphi_{h^{-1}}(n^{-1}), h^{-1}) = (n \varphi_h(\varphi_{h^{-1}}(n^{-1})), e) = (n n^{-1}, e) = (e, e) , $$
ve birleşme özelliği olan ve birimi bulunan bir kümede, her elemanın bir sağ tersi varsa bu ters iki yanlı terstir.

$(n, h) \mapsto h$ dönüşümü, @eq:sdp-semidirect içindeki ikinci bileşene göre $G$'den $H$ üzerine bir homomorfizmadır. Çekirdeği $\hat N$'dir, bu yüzden $\hat N$ normaldir. $\hat N$ üzerinde çarpım $(n_1, e)(n_2, e) = (n_1 n_2, e)$, $\hat H$ üzerinde $(e, h_1)(e, h_2) = (e, h_1 h_2)$ olur. Yani bunlar $N$'ye ve $H$'ye izomorf alt gruplardır. $(e, e)$ içinde kesişirler ve $(n, e)(e, h) = (n, h)$ olduğu için $\hat N \hat H = G$ olur. Son olarak,
$$ (e, h)(n, e) = (\varphi_h(n), h) = (\varphi_h(n), e)(e, h) , $$
bu da üçüncü iddiadır.
:::

::: lean thm:sdp-semidirect-group
:::

Bu kuruluş, kısmın ilk parçasındaki çözümlemeyi geri alır.

::: theorem thm:sdp-internal-semidirect (Tümleyeni olan gruplar)
$N$, $G$'nin bir $H$ tümleyeni olan normal alt grubu olsun ve $\varphi_h(n) = h n h^{-1}$ olsun. O zaman $N \rtimes_\varphi H \to G$, $(n, h) \mapsto nh$ dönüşümü bir izomorfizmadır.
:::

::: proof
Dönüşüm, $g = nh$ yazılışının tekliği sayesinde bir birebir örten dönüşümdür. @eq:sdp-move gereğince bir homomorfizmadır: $(n_1, h_1)(n_2, h_2) = (n_1 \varphi_{h_1}(n_2), h_1 h_2)$ çarpımı $n_1 h_1 n_2 h_1^{-1} h_1 h_2 = (n_1 h_1)(n_2 h_2)$ elemanına gider.
:::

::: lean thm:sdp-internal-semidirect
:::

Demek ki bir $N$ normal alt grubu ve bir $H$ tümleyeni olan bir grup, izomorfizma farkıyla $N$'den, $H$'den ve $H$'nin $N$ üzerindeki etkisinden bilinir. Direkt çarpım, her $\varphi_h$'nin birim dönüşüm olduğu, yani $H$'nin de normal olduğu durumdur (@exr:sdp-projection).

## Yarı direkt çarpımda hesap

Bir program, $N$ ve $H$ tablolarından ve $\varphi_h$ otomorfizmalarının bir tablosundan $N \rtimes_\varphi H$ içinde çarpma yapabilir.

::: algorithm alg:sdp-multiply (Yarı direkt çarpımda çarpma)
Girdi: $N$ ve $H$'nin Cayley tabloları, $\Phi[h][n] = \varphi_h(n)$ olan bir $\Phi$ tablosu ve $(n_1, h_1)$ ile $(n_2, h_2)$ ikilileri. Çıktı: bunların çarpımı.

1. $m = \Phi[h_1][n_2]$ değerine, yani $\varphi_{h_1}(n_2)$ görüntüsüne bakın.
2. $(n_1 m, \ h_1 h_2)$ ikilisini döndürün; iki çarpım da tablolardan okunur.
:::

```go file=examples/A3/products/products.go region=multiply
n := s.N[x.N][s.Phi[x.H][y.N]] // n1 phi_h1(n2)
h := s.H[x.H][y.H]             // h1 h2
return Pair{n, h}
```

`products` paketi, grubu kurmadan önce $\Phi$ tablosunun otomorfizmalarla bir etki olduğunu kontrol eder. Örneğin $h \mapsto \mu_{2^h}$, yani $2^h$ ile çarpma, $\mathbb{Z}/2$'nin $\mathbb{Z}/7$ üzerinde bir etkisi değildir, çünkü $\mu_2 \circ \mu_2 = \mu_4$ birim dönüşüm değildir. Testler $n \leq 10$ için $\mathbb{Z}/n \rtimes \mathbb{Z}/2$ grubunu kurar ve bir sonraki sonuçtaki gibi dihedral grupla karşılaştırır.

## Örnekler

::: proposition prop:sdp-dihedral (Dihedral grup)
$n \geq 3$ olsun ve $\mathbb{Z}/2 = \{0, 1\}$, $\mathbb{Z}/n$ üzerinde $\varphi_1(x) = -x$ ile etki etsin. O zaman $D_n \cong \mathbb{Z}/n \rtimes_\varphi \mathbb{Z}/2$.
:::

::: proof
$D_n$ içinde dönmelerin $N = \langle r \rangle$ alt grubunun indeksi 2'dir, bu yüzden @prop:hom-index-two gereğince normaldir. $H = \{e, s\}$ alt grubu onunla $\{e\}$ içinde kesişir, çünkü $s$ bir dönme değildir ve $|N| \cdot |H| = 2n$ olur. Yani $H$, $N$'nin bir tümleyenidir. @prop:grp-dihedral-relations gereğince $s r^k s^{-1} = r^{-k}$ olur. $\mathbb{Z}/n \to N$, $k \mapsto r^k$ izomorfizması altında $s$ ile eşleme $k \mapsto -k$ olur. Şimdi @thm:sdp-internal-semidirect uygulanır.
:::

@fig:sdp-dihedral-twist üçgen için etkiyi gösteriyor. $s$ yansıması bir aynadır ve aynada saat yönünün tersine bir dönme, saat yönünde bir dönmeye dönüşür.

::: figure fig:sdp-dihedral-twist {fig=a3-sdp-dihedral-twist width=0.9}
Solda: $r$ dönmesi üçgenin köşelerini saat yönünün tersine taşır, $p_1 \to p_2 \to p_3$. Sağda: kesikli doğruya göre $s$ yansıması ile eşledikten sonra dönme köşeleri saat yönünde taşır, $p_1 \to p_3 \to p_2$. Yani $s r s^{-1} = r^{-1}$ olur ve $\mathbb{Z}/2$, $\mathbb{Z}/3$ üzerinde $x \mapsto -x$ ile etki eder.
:::

::: example ex:sdp-examples (Yarı direkt çarpımlar)
1. *Simetrik grup.* $n \geq 2$ için $A_n$, $S_n$ içinde normaldir (@def:alt-alternating-group) ve $(1\ 2)$ tek permütasyon olduğu için $\langle (1\ 2) \rangle$ bir tümleyendir. Yani $S_n \cong A_n \rtimes \mathbb{Z}/2$ olur ve burada $\mathbb{Z}/2$, $A_n$ üzerinde $(1\ 2)$ ile eşlemeyle etki eder. $n = 3$ için bu yine $D_3$'tür.
2. *$\mathbb{Z}/p$'nin afin grubu.* $p$ bir asal olsun. $a \in U(p)$ ve $b \in \mathbb{Z}/p$ olmak üzere $\mathbb{Z}/p$'nin $f_{a,b}(x) = ax + b$ dönüşümleri, bileşke altında bir grup oluşturur:
$$ f_{a_1, b_1} \circ f_{a_2, b_2} = f_{a_1 a_2, \ a_1 b_2 + b_1} . $$
$f_{a,b}$'yi $(b, a)$ ikilisi olarak yazın. O zaman kural $(b_1, a_1)(b_2, a_2) = (b_1 + a_1 b_2, a_1 a_2)$ biçiminde okunur ve bu, $\varphi_a = \mu_a$, yani $a$ ile çarpma, alınarak $\mathbb{Z}/p \rtimes U(p)$ için @eq:sdp-semidirect eşitliğidir. $f_{1,b}$ ötelemeleri normal çarpanı, $f_{a,0}$ dönüşümleri bir tümleyeni oluşturur. Grubun mertebesi $p(p-1)$'dir. @fig:sdp-affine-line, $p = 5$ için 20 elemanından üçünü gösteriyor.
3. *Düzlemin izometrileri.* $E$, $A$ bir ortogonal matris (@def:orthogonal-matrix) ve $b \in \mathbb{R}^2$ olmak üzere $\mathbb{R}^2$'nin $x \mapsto Ax + b$ dönüşümlerinin kümesi olsun. Bunlar uzaklıkları korur. Bileşke şunu verir:
$$ A_1(A_2 x + b_2) + b_1 = A_1 A_2 x + (A_1 b_2 + b_1) , $$
bu, afin gruptaki örüntünün aynısıdır. Yani $E \cong \mathbb{R}^2 \rtimes \mathrm{O}(2)$ olur ve burada $\mathrm{O}(2)$, ötelemelerin $\mathbb{R}^2$ grubu üzerinde $\varphi_A(b) = Ab$ ile etki eder. Ötelemeler normal çarpanı oluşturur. $b$ ötelemesini $x \mapsto Ax$ ile eşlemek $Ab$ ötelemesini verir. @fig:sdp-plane-isometries bir elemanı gösteriyor. G2 cildi, düzlemin uzaklıkları koruyan her dönüşümünün bu biçimde olduğunu ispatlar.
:::

::: figure fig:sdp-affine-line {fig=a3-sdp-affine-line width=0.95}
$\mathbb{Z}/5$'in afin grubunun üç elemanı; her $x$'ten görüntüsüne bir ok çizilmiştir. $x \mapsto x + 1$ ötelemesi bir 5-devirdir. $x \mapsto 2x$ çarpması 0'ı sabit tutar ve geri kalanlar üzerinde bir 4-devirdir. $x \mapsto 2x + 1$ dönüşümü 4'ü sabit tutar ve diğer kalanları $(0\ 1\ 3\ 2)$ 4-devri hâlinde taşır.
:::

::: figure fig:sdp-plane-isometries {fig=a3-sdp-plane-isometries width=0.65}
$A$ çeyrek dönüş ve $b = (3, 1)$ olmak üzere $x \mapsto Ax + b$ izometrisi. $x$ bayrağı önce orijin etrafında döndürülür (kesikli), sonra $b$ ile taşınır.
:::

::: check chk:sdp-semidirect
1. $\varphi_1 = \mu_2$ olan $\mathbb{Z}/7 \rtimes \mathbb{Z}/3$ içinde $(1, 1)(3, 1)$ ve $(3, 1)(1, 1)$ çarpımlarını hesaplayın.
2. $\mathbb{Z}/5$'in afin grubunda $x \mapsto 2x + 1$ dönüşümünün tersini bulun.
3. Hangi $a \in U(9)$ için $h \mapsto \mu_{a^h}$, $\mathbb{Z}/3$'ün $\mathbb{Z}/9$ üzerinde bir etkisidir?
:::

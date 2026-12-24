---
title: Modulo 7 bir sayı
source: content/G9-differential-topology/10-exotic-spheres/04-exot-invariant.md
source_hash: "93f8f868"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aradığımız sayı, $W_{h,j}$ 8-manifoldunun teğet demetinden gelir. Bir vektör demetinin, G11'in kurduğu iki sınıfına ihtiyacımız var. Bu sınıfların özelliklerini burada ifade ediyoruz ve başka hiçbir şey kullanmıyoruz.

## Kullandığımız olgular

::: theorem thm:exot-pontryagin-facts (Pontryagin sınıfları, ispatsız) {lean="none: Mathlib has no characteristic classes of vector bundles"}
Bir $B$ CW kompleksi üzerindeki her gerçek $\xi$ vektör demetinin, aşağıdaki özellikleri sağlayan $p_1(\xi) \in H^4(B; \mathbb{Z})$ ve $p_2(\xi) \in H^8(B; \mathbb{Z})$ *Pontryagin sınıfları* vardır.

1. İzomorf demetlerin sınıfları aynıdır. Bir $g$ dönüşümü için $p_i(g^*\xi) = g^* p_i(\xi)$ olur. $\varepsilon$ aşikâr bir demet ise $p_i(\xi \oplus \varepsilon) = p_i(\xi)$ olur.
2. $H^4(B; \mathbb{Z})$ grubunda mertebesi $2$ olan eleman yoksa $p_1(\xi \oplus \eta) = p_1(\xi) + p_1(\eta)$ olur.
3. $S^4$ üzerindeki $E_{1,0}$ totolojik demetinin $p_1$ sınıfı, $H^4(S^4; \mathbb{Z})$ grubunun bir üretecinin $2$ katıdır.
4. $N$ kapalı, yönlendirilmiş bir 8-manifold olsun. $p_1^2[N]$ ve $p_2[N]$, $p_1(TN)^2$ ve $p_2(TN)$ sınıflarının $[N]$ sınıfı üzerindeki değerleri olsun. O zaman şu eşitlik sağlanır:
$$ 45 \, \sigma(N) = 7 \, p_2[N] - p_1^2[N] . $$ {#eq:exot-signature-theorem}
:::

Bu sınıflar Milnor ve Stasheff'in kitabında [@milnorstasheff1974], Kısım 15'te, $\xi \otimes \mathbb{C}$ demetinin Chern sınıflarından tanımlanır. Madde 1 oradaki Lemma 15.2'dir, madde 2 ise Teorem 15.3'ten çıkar. Madde 3, Lemma 20.9'dur. Madde 4, Hirzebruch'un $8$ boyuttaki imza teoremidir, yani oradaki Teorem 19.4'tür ve onunla @eq:cobd-l-genus eşitliğinde karşılaşmıştık. G11 bunların hepsini ispatlar.

Madde 4'te önemli sözcük *tam sayılar*dır. $p_2[N]$ sayısı bir tam sayıdır. Bu yüzden her kapalı pürüzsüz $N$ manifoldu için $45\sigma(N) + p_1^2[N]$ sayısı $7$'ye bölünür. Bu biçimde $p_2$'yi bilmemiz gerekmez.

## Demetin sınıfı

Olgular $E_{h,j}$ demetinin sınıfını içermez. Ama onu belirler.

::: proposition prop:exot-p1-bundle ($E_{h,j}$ demetinin birinci Pontryagin sınıfı) {lean="none: Mathlib has no Pontryagin classes"}
$H^4(S^4; \mathbb{Z})$ grubunun öyle bir $\iota$ üreteci vardır ki bütün $h$ ve $j$ tam sayıları için $p_1(E_{h,j}) = 2(h - j) \, \iota$ olur.
:::

::: proof
Sürekli bir $c \colon S^3 \to GL_m(\mathbb{R})$ dönüşümü, $S^4$ üzerinde bir $E_c$ demeti verir. $D^4 \times \mathbb{R}^m$ ile $D^4 \times \mathbb{R}^m$ uzaylarını $S^3 \times \mathbb{R}^m$ boyunca $(u, v) \sim (u, c(u)v)$ ile yapıştırırız. $c_{h,j}(u)v = u^hvu^j$ için $E_{h,j}$ demetini elde ederiz.

*Homotop dönüşümler izomorf demetler verir.* $c_t$ bir homotopi olsun. O zaman $c_tc_0^{-1}$, $1$ sabit dönüşümünden $d = c_1c_0^{-1}$ dönüşümüne bir homotopidir. Bu yüzden $0 \leq s \leq 1$ için $D(su) = c_s(u)c_0(u)^{-1}$, $d$'yi sürekli bir $D \colon D^4 \to GL_m(\mathbb{R})$ dönüşümüne genişletir. Birinci yarıda özdeşlik dönüşümünü, ikinci yarıda $(u', v') \mapsto (u', D(u')v')$ dönüşümünü alın. Sınır üzerinde $D(u)c_0(u) = c_1(u)$ olur. Bu yüzden iki dönüşüm birbirine uyar ve $E_{c_0}$ demetinden $E_{c_1}$ demetine bir izomorfizma verir.

*Çarpımlar toplamlara dönüşür.* $f, g \colon S^3 \to GL_4(\mathbb{R})$ olsun. $R_t$, $\mathbb{R}^4 \oplus \mathbb{R}^4$ uzayının, birinci toplananı ikinciye doğru götüren $t$ açılı dönmesi olsun. Şu homotopi
$$ \begin{pmatrix} f & 0 \\ 0 & 1 \end{pmatrix} R_t \begin{pmatrix} 1 & 0 \\ 0 & g \end{pmatrix} R_t^{-1} , \qquad 0 \leq t \leq \tfrac{\pi}{2} , $$ {#eq:exot-rotation}
blokları $f, g$ olan matristen blokları $fg, 1$ olan matrise gider. Bu yüzden, $\varepsilon$ rankı $4$ olan aşikâr bir demet olmak üzere, $E_f \oplus E_g \cong E_{fg} \oplus \varepsilon$ olur. Olguların 1 ve 2 numaralı maddeleri gereğince $p_1(E_{fg}) = p_1(E_f) + p_1(E_g)$ olur.

*Formül.* $c_{h,j}c_{h',j'} = c_{h+h',\,j+j'}$ olur. Bu yüzden $p_1(E_{h,j})$, $(h, j)$'ye göre toplamsaldır. Bir $\iota$ üretecini sabit tutalım. Bu sınıf, $r$ ve $s$ tam sayılar olmak üzere $(rh + sj)\iota$ biçimindedir. $|u| = 1$ için $u^hvu^j$'nin eşleniği $u^{-j}\bar{v}u^{-h}$'dir. Bu yüzden her iki yarıda $v \mapsto \bar{v}$ dönüşümü bir $E_{h,j} \cong E_{-j,-h}$ izomorfizmasıdır. Dolayısıyla bütün $h$ ve $j$ için $rh + sj = -rj - sh$ olur ve bu, $s = -r$ demektir. Olguların 3 numaralı maddesi gereğince $r = \pm 2$ olur. $r = 2$ veren üreteci seçeriz.
:::

## Sınırı olan bir manifoldun sayıları

$W$, sınırı boş olan ya da sınırı $S^7$'nin homolojisine sahip olan, kompakt, yönlendirilmiş bir 8-manifold olsun. O zaman $H^3(\partial W) = H^4(\partial W) = 0$ olur. Bu yüzden çiftin dizisi şu izomorfizmayı verir:
$$ J \colon H^4(W, \partial W) \to H^4(W) . $$ {#eq:exot-lift}
@eq:hndl-form ile verilen $Q_W$ kesişim formu sol tarafta yaşar, $p_1(TW)$ sınıfı ise sağ tarafta bulunur.

::: definition def:exot-pontryagin-number ($p_1^2[W]$ sayısı) {lean="none: Mathlib has no Pontryagin classes"}
$W$ yukarıdaki gibi olsun ve $\hat{p} = J^{-1}(p_1(TW))$ olsun. O zaman $p_1^2[W] = Q_W(\hat{p}, \hat{p})$ olarak tanımlanır. Bu bir tam sayıdır.
:::

$\partial W = \emptyset$ için bu, @thm:exot-pontryagin-facts içindeki sayıdır. $H^4(W)$ grubunun sonlu mertebeli elemanları sorun çıkarmaz: $Q_W$ bütün grup üzerinde tanımlıdır ve değerleri $\mathbb{Z}$'dedir. $-W$ için form ve her iki sayı, $\sigma$ ve $p_1^2$, işaret değiştirir.

Böyle iki manifoldun sınırı aynıysa, onları @fig:exot-closed içindeki gibi yapıştırabiliriz. Kapalı manifoldun sayıları farklardır.

::: lemma lem:exot-signature-gluing (Yapıştırılmış bir manifoldun sayıları) {lean="none: Mathlib has no signature of a manifold"}
$W$ ve $W'$, yönlendirilmiş manifoldlar olarak $\partial W = \partial W' = M$ olan kompakt, yönlendirilmiş 8-manifoldlar olsun ve $M$, $S^7$'nin homolojisine sahip olsun. $N = W \cup_M (-W')$ olsun. O zaman $N$ kapalı, yönlendirilmiş, pürüzsüz bir 8-manifolddur ve şunları sağlar:
$$ H^4(N) \cong H^4(W) \oplus H^4(W') , \qquad \sigma(N) = \sigma(W) - \sigma(W') , \qquad p_1^2[N] = p_1^2[W] - p_1^2[W'] . $$ {#eq:exot-gluing-numbers}
:::

::: proof
Pürüzsüz yapı ve yönlendirme, @prop:tubn-gluing gereğince yakalardan gelir. Yakaların içinde $W$ ve $W'$ manifoldlarını, homotopi tipini değiştirmeden biraz kalınlaştırabiliriz. Bu yüzden onlar için eksizyonu ve Mayer-Vietoris dizisini kullanabiliriz.

*Grup.* Kısıtlamalar bir $(r, r') \colon H^4(N) \to H^4(W) \oplus H^4(W')$ dönüşümü verir. Bu dönüşüm Mayer-Vietoris dizisinde $H^3(M) = 0$ ile $H^4(M) = 0$ arasında durur. Bu yüzden bir izomorfizmadır.

*Sıfırla genişletme.* Eksizyon gereğince $H^4(W, M) \cong H^4(N, W')$ olur. $e \colon H^4(W, M) \to H^4(N)$, bunun $H^4(N, W') \to H^4(N)$ dönüşümüyle bileşkesi olsun ve $H^4(W', M)$ üzerinde $e'$ dönüşümünü aynı yolla tanımlayalım. O zaman şunlar sağlanır:
$$ r \circ e = J_W , \qquad r' \circ e = 0 , \qquad r' \circ e' = J_{W'} , \qquad r \circ e' = 0 . $$ {#eq:exot-extension}
Birinci eşitlik sağlanır, çünkü her iki taraf $W \to N \to (N, W')$ içermelerinden gelir. İkincisi sağlanır, çünkü $(N, W')$ çiftinin dizisi tamdır. Bu yüzden $(r, r') \circ (e + e')$, $J_W \oplus J_{W'}$ izomorfizmasıdır. Dolayısıyla $e + e' \colon H^4(W, M) \oplus H^4(W', M) \to H^4(N)$ bir izomorfizmadır.

*Form.* $a, b \in H^4(W, M)$ olsun. $(N, W')$ çiftinin iki sınıfının çarpımı $H^8(N, W')$ grubundadır. $[N]$ sınıfının $H_8(N, W') \cong H_8(W, M)$ içindeki görüntüsü $[W]$'dir. Bu yüzden $Q_N(ea, eb) = Q_W(a, b)$ olur. Öbür tarafta $[N]$ sınıfının görüntüsü $-[W']$'dür ve $Q_N(e'a, e'b) = -Q_{W'}(a, b)$ olur. Karma bir $ea \cup e'b$ çarpımı $H^8(N, W \cup W') = 0$ grubundan gelir. Bu yüzden $Q_N$, $Q_W$ ile $-Q_{W'}$ formlarının ortogonal toplamıdır. Bu, imza formülünü verir.

*Sınıf.* $TN$ demetinin $W$'ye kısıtlaması $TW$'dir. Bu yüzden $r(p_1(TN)) = p_1(TW) = J_W(\hat{p})$ olur ve $W'$ için de aynısı geçerlidir. @eq:exot-extension gereğince $e(\hat{p}) + e'(\hat{p}')$ sınıfının kısıtlamaları aynıdır, dolayısıyla bu sınıf $p_1(TN)$'dir. $Q_N$ formülü son eşitliği verir.
:::

İspat, $W$'nin ya da $W'$'nün bağlantılı olmasını gerektirmez.

::: figure fig:exot-closed {fig=g9-exot-closed width=1.0}
Sınırı olan bir manifoldu kapatmak. (a) Aynı $M$ sınırına sahip iki kompakt 8-manifold $W$ ve $W'$, kapalı pürüzsüz bir $N$ manifoldu verir. (b) $W' = D^8$ ile $M \cong S^7$ durumu. $W = W_{2,-1}$ için bu manifoldda $45\sigma + p_1^2 = 81$ olurdu ve bu sayı $7$'nin katı değildir. Bu yüzden sınırı $S^7$'ye difeomorf değildir.
:::

## Milnor değişmezi

::: theorem thm:exot-milnor-invariant (Milnor değişmezi) {lean="none: it uses the signature theorem, which Mathlib does not have"}
$M$, $S^7$'nin homolojisine sahip, kapalı, yönlendirilmiş bir 7-manifold olsun ve kompakt, yönlendirilmiş bir $W$ 8-manifoldu için $M = \partial W$ olsun. O zaman
$$ \ell(M) = 2 p_1^2[W] - \sigma(W) \bmod 7 $$ {#eq:exot-invariant}
$W$'ye bağlı değildir. Şu özelliklere sahiptir.

1. $M$ ve $M'$, yönlendirmeyi koruyan bir dönüşümle difeomorf ise $\ell(M) = \ell(M')$ olur.
2. $\ell(-M) = -\ell(M)$ ve $\ell(S^7) = 0$ olur.
3. $\ell(M \# M') = \ell(M) + \ell(M')$ olur.
:::

$\ell(M) \in \mathbb{Z}/7$ sayısına **Milnor değişmezi** (Milnor's invariant) denir.

::: proof
$M = \partial W$ ve $M' = \partial W'$ olsun ve $g \colon M \to M'$ yönlendirmeyi koruyan bir difeomorfizma olsun. İki sınırı özdeşleştirmek için $g$'yi kullanırız. @lem:exot-signature-gluing içindeki $N$ manifoldu kapalı ve pürüzsüzdür. Bu yüzden @eq:exot-signature-theorem gereğince $45\sigma(N) + p_1^2[N]$ sayısı $7$'ye bölünür. Onu $2$ ile çarpın. Modulo $7$ olarak $90 \equiv -1$ olduğundan şunu elde ederiz:
$$ 0 \equiv 2p_1^2[N] - \sigma(N) = \bigl( 2p_1^2[W] - \sigma(W) \bigr) - \bigl( 2p_1^2[W'] - \sigma(W') \bigr) \pmod 7 . $$ {#eq:exot-well-defined}
$M = M'$ ve $g = \mathrm{id}$ için bu, $\ell(M)$'nin $W$'ye bağlı olmadığını gösterir. Genel bir $g$ için bu, madde 1'dir.

*Madde 2.* $-W$'nin sınırı $-M$'dir ve her iki sayı işaret değiştirir. $S^7$ küresi $D^8$'in sınırıdır ve $H^4(D^8) = 0$ olur.

*Madde 3.* $W$'nin sınırı olmayan bir bileşeni kapalı bir manifolddur ve $\ell(M)$'ye $0$ ekler, bu yüzden onu çıkarabiliriz. $W$ ve $W'$ bağlantılı olsun. @sec:hndl-order kısmındaki $V = W \natural W'$ sınır bağlantılı toplamı, bir 1-kulp eklenmiş $W \sqcup W'$'dür ve $\partial V = M \# M'$ olur. Bir 1-kulp $H^4$'ü değiştirmez. Bu yüzden kısıtlama $H^4(V) \cong H^4(W) \oplus H^4(W')$ verir ve $p_1(TV)$, $(p_1(TW), p_1(TW'))$ ikilisine gider. @exr:hndl-boundary-sum gereğince $V$'nin formu, $W$ ve $W'$ formlarının ortogonal toplamıdır. Bu yüzden her iki sayı toplanır.
:::

Neden modulo $7$? @eq:exot-signature-theorem eşitliği, bilinmeyen $p_2$ sayısını $7$ çarpanıyla içerir. İçindeki diğer bütün sayılar $W$'den hesaplanabilir.

*Her $M$ bir sınır mıdır?* Evet: yönlendirilmiş 7-manifoldların [[cobordism-group|kobordizm sınıfları]] grubu $\Omega_7$, $0$'dır [@milnorstasheff1974]. Bu yüzden $\ell$, $S^7$'nin homolojisine sahip her kapalı yönlendirilmiş 7-manifold için tanımlıdır. Bu kısımda buna ihtiyacımız yok, çünkü manifoldlarımız bir $W$ ile birlikte gelir. Bunu bir kez, @sec:exot-group kısmında kullanırız.

## Küre olmayan yedi boyutlu küreler

::: theorem thm:exot-seven-spheres (Milnor'un egzotik küreleri) {lean="none: Mathlib has no example of an exotic sphere"}
$k$ tek sayı, $h = (1 + k)/2$ ve $j = (1 - k)/2$ olsun. $M_{h,j}$ manifoldunu, $\sigma(W_{h,j}) = 1$ veren yönlendirmeyle alınan $W_{h,j}$'nin sınırı olarak yönlendirin. O zaman şu eşitlik sağlanır:
$$ \ell(M_{h,j}) = k^2 - 1 \bmod 7 . $$ {#eq:exot-value}
Modulo $7$ olarak $k^2 \not\equiv 1$ ise $M_{h,j}$ egzotik bir küredir: $S^7$'ye homeomorftur ve $S^7$'ye difeomorf değildir.
:::

::: proof
$W = W_{h,j}$ olsun ve $s \colon S^4 \to W$ sıfır kesiti olsun. Bu bir homotopi denkliğidir. Bu yüzden $H^4(W) = \mathbb{Z}x$ olur; burada $s^*x$, @prop:exot-p1-bundle içindeki $\iota$ üretecidir.

*İmza.* $\hat{x} = J^{-1}(x)$ olsun. @prop:hndl-radical gereğince $Q_W$ formu $H^4(W, M) = \mathbb{Z}\hat{x}$ üzerinde unimodülerdir. Bu yüzden $Q_W(\hat{x}, \hat{x}) = \pm 1$ olur. $W$'nin, bu sayıyı $1$ yapan yönlendirmesini seçeriz. O zaman $\sigma(W) = 1$ olur.

*Sınıf.* Sıfır kesiti boyunca $TW$, $TS^4$ ile normal demetin toplamıdır ve normal demet $E_{h,j}$'dir. $TS^4 \oplus \varepsilon^1$ demeti @exr:vbd-tsn-sum gereğince aşikârdır, bu yüzden $p_1(TS^4) = 0$ olur. Dolayısıyla şunlar sağlanır:
$$ s^* p_1(TW) = p_1(TS^4) + p_1(E_{h,j}) = 2k \, \iota , \qquad p_1(TW) = 2k\,x , \qquad p_1^2[W] = 4k^2 . $$ {#eq:exot-p1-w}
Şimdi modulo $7$ olarak $\ell(M_{h,j}) = 8k^2 - 1 \equiv k^2 - 1$ olur.

*Sonuç.* @thm:exot-topological-sphere gereğince $M_{h,j}$, $S^7$'ye homeomorftur. $M_{h,j}$'den $S^7$'ye bir difeomorfizma olduğunu varsayalım. Bu difeomorfizma yönlendirmeyi korur ya da tersine çevirir. Birinci durumda $\ell(M_{h,j}) = \ell(S^7) = 0$ olur. İkinci durumda $-\ell(M_{h,j}) = 0$ olur. Her ikisi $k^2 \not\equiv 1$ ile çelişir.
:::

::: example ex:exot-first-sphere ($81/7$ sayısı)
$h = 2$ ve $j = -1$ olsun. O zaman $k = 3$ ve $\ell(M_{2,-1}) = 8 \equiv 1$ olur. Bu duruma, @fig:exot-closed içindeki (b) resminde olduğu gibi, genel teorem olmadan bakıyoruz. $\sigma(W) = 1$ ve $p_1^2[W] = 4 \cdot 9 = 36$ olur. $M_{2,-1}$'in $S^7$'ye difeomorf olduğunu varsayalım. O zaman $W$'yi bir $D^8$ diskiyle kapatıp pürüzsüz bir $N$ manifoldu elde ederiz. Yönlendirmesi $W$'nin yönlendirmesidir. Disk $H^4$'e hiçbir şey eklemez. Bu yüzden $\sigma(N) = 1$, $p_1^2[N] = 36$ ve şu eşitlik sağlanır:
$$ p_2[N] = \frac{45 \cdot 1 + 36}{7} = \frac{81}{7} . $$ {#eq:exot-eighty-one}
Bu bir tam sayı değildir. Demek ki disk uymaz.

$h = 1$ için aynı hesap $p_2 = (45 + 4)/7 = 7$ verir ve burada disk uyar: $N$, @eq:cobd-hp2 eşitliğindeki gibi $\sigma = 1$, $p_1^2 = 4$ ve $p_2 = 7$ olan kuaterniyonik projektif düzlemdir.
:::

Diski bir homeomorfizmayla yapıştırırsak $N$ yine kapalı bir topolojik manifold olur. Hesap, $N$'nin $W$ üzerindekiyle uyuşan hiçbir pürüzsüz yapısı olmadığını gösterir.

*Hangi değerler ortaya çıkar?* $k$'nin karesi modulo $7$ olarak, $k \equiv 0, \pm 1, \pm 2, \pm 3$ için $0$, $1$, $4$ ya da $2$'dir. Bu yüzden şu sağlanır:
$$ k^2 - 1 \bmod 7 \in \{ 6, 0, 3, 1 \} \quad \text{şu değerler için:} \quad k \equiv 0, \ \pm 1, \ \pm 2, \ \pm 3 . $$ {#eq:exot-values}
Dört değerin hepsi tek $k$ sayıları için ortaya çıkar, çünkü $k$ ile $k + 7$ sayılarından biri tek, öbürü çifttir. Bu yüzden $M_{h,j}$ manifoldları arasında, yönlendirilmiş manifoldlar olarak birbirinden farklı en az üç egzotik küre vardır. $1$ ve $6 = -1$ değerleri, iki yönlendirmesiyle aynı manifolda ait olabilir. Bu yüzden yönlendirmeler olmadan $\ell$ sayısı yalnızca iki tane gösterir. $\ell(M) = 0$ ise hiçbir şey bilmeyiz: bu sayı standart küreyi tanıyacak kadar güçlü değildir. Daha ince bir sayı @sec:exot-table kısmındadır.

::: check chk:exot-invariant
1. $M_{3,-2}$ egzotik midir? $M_{4,-3}$ egzotik midir?
2. @thm:exot-milnor-invariant ispatının neresinde $g$ difeomorfizmasının pürüzsüz olduğunu kullanırız?
3. Ters yönlendirmeyle alınan $W_{h,j}$ manifoldunda $\sigma = -1$ olur. $\ell(-M_{2,-1})$ değerini tanımdan hesaplayın.
4. $p_1^2[W]$ için neden $W$'nin sınırı üzerinde bir koşul gerekir?
:::

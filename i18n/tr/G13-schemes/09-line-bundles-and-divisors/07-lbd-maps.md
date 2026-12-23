---
title: "Projektif uzaya dönüşümler"
source: content/G13-schemes/09-line-bundles-and-divisors/07-lbd-maps.md
source_hash: "2e788b5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerleri bir doğru demetinde olan koordinatlar

$A$ bir halka ve $X$, $A$ üzerinde bir şema olsun. Ortak sıfırı olmayan bir $(a_0, \dots, a_n)$ fonksiyonlar vektörü $\mathbb{P}^n_A$'ya bir morfizma verir (@lem:schm-vector-map). Bir morfizmanın homojen koordinatları fonksiyon olmak zorunda değildir. Bunlar bir doğru demetinin kesitleridir ve ikisinin oranları fonksiyonlardır.

$\mathcal{L}$, $X$ üzerinde tersinir olsun ve onu üreten $s_0, \dots, s_n$ kesitleri verilsin. Bölüm 8'deki gibi $X_{s_i}$, $s_i$'nin sapı ürettiği noktaların açık kümesidir. Demek ki $X_{s_i}$ kümeleri $X$'i örter. Bütün $i$'ler için $s_i \mapsto s_i'$ olan bir $\mathcal{L} \to \mathcal{L}'$ izomorfizması varsa iki $(\mathcal{L}, s_0, \dots, s_n)$ ve $(\mathcal{L}', s_0', \dots, s_n')$ ailesi *izomorftur*. $X_{s_i}$ üzerinde, $s_j = as_i$ olan $a$ fonksiyonu için $s_j/s_i$ yazarız.

::: theorem thm:lbd-maps (Projektif uzaya morfizmalar) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$X$, bir $A$ halkası üzerinde bir şema ve $n \geq 0$ olsun.
$$ \varphi \mapsto (\varphi^\ast\mathcal{O}(1), \varphi^\ast x_0, \dots, \varphi^\ast x_n) $$ {#eq:lbd-maps}
kuralı, $\varphi : X \to \mathbb{P}^n_A$ $A$-morfizmalarından, $X$ üzerindeki bir tersinir demet ve onu üreten $n + 1$ kesitten oluşan $(\mathcal{L}, s_0, \dots, s_n)$ ailelerinin izomorfizma sınıflarına bir birebir eşlemedir. $s_i = \varphi^\ast x_i$ için $\varphi^{-1}(U_i) = X_{s_i}$'dir ve orada $\varphi$, $x_j/x_i \mapsto s_j/s_i$ ile verilir.
:::

::: proof
*Bir morfizmadan bir aileye.* $\mathcal{O}(1)$'in $x_i$ kesiti $U_i$ üzerinde bir tabandır. Demek ki $x_i$'ler $\mathcal{O}(1)$'i üretir ve geri çekmeleri $\varphi^\ast\mathcal{O}(1)$'i üretir. $\varphi^{-1}(U_i)$ üzerinde $s_i$ kesiti bir tabandır. $x \in X$, $\varphi(x) \in U_j$ ve $\varphi(x) \notin U_i$ olan bir nokta olsun. $x_i/x_j$ fonksiyonu $\varphi(x)$'te tersinir değildir, dolayısıyla $s_i/s_j$ de $x$'te tersinir değildir. Bu yüzden $x \notin X_{s_i}$ ve $\varphi^{-1}(U_i) = X_{s_i}$'dir. $x_j = (x_j/x_i)x_i$'den $\varphi^\sharp(x_j/x_i) = s_j/s_i$ elde ederiz.

*Aile morfizmayı belirler.* Son formül gereğince $X_{s_i}$ açık kümelerini ve $X_{s_i} \to U_i = \operatorname{Spec} A[x_0/x_i, \dots, x_n/x_i]$ morfizmalarını belirler. İzomorf bir ailenin kümeleri ve oranları aynıdır.

*Her aile ortaya çıkar.* $(\mathcal{L}, s_0, \dots, s_n)$ verilsin. @thm:aff-adjunction gereğince, $A$ üzerinde, $x_j/x_i \mapsto s_j/s_i$ olan bir $\varphi_i : X_{s_i} \to U_i$ morfizması vardır. $X_{s_i} \cap X_{s_j}$ üzerinde $s_j/s_i$ fonksiyonu tersinirdir, dolayısıyla $\varphi_i$ ve $\varphi_j$ bu kümeyi $U_i \cap U_j$'nin içine gönderir. Orada uyuşurlar, çünkü bütün $l$'ler için $s_l/s_i = (s_l/s_j)(s_j/s_i)$'dir. @prop:lrs-glue-morphisms gereğince bir $\varphi : X \to \mathbb{P}^n_A$'ya yapışırlar. $X_{s_i}$ üzerindeki $\varphi^\ast x_i$ ve $s_i$ tabanları, $X_{s_i}$ üzerinde $\varphi^\ast x_i \mapsto s_i$ olan $\varphi^\ast\mathcal{O}(1) \to \mathcal{L}$ izomorfizmalarını verir. Bunlar $\varphi^\ast x_j = (s_j/s_i)\varphi^\ast x_i$'yi $s_j$'ye gönderir. Demek ki ortak kısımlarda uyuşurlar ve ailelerin tek bir izomorfizmasıdırlar.
:::

$\varphi = (s_0 : \dots : s_n)$ yazarız. $\mathcal{L} = \mathcal{O}_X$ için bu, Bölüm 3'ün $[a]$ morfizmasıdır.

::: example ex:lbd-not-vector (Bölüm 3'ün onarımı)
Bir yerel halka üzerinde $\mathbb{P}^n$'ye giden her morfizma bir vektörle verilir (@thm:schm-local-points), çünkü orada her doğru demeti serbesttir. $B = \mathbb{Z}[\sqrt{-5}]$ üzerinde bu bozulur. $\widetilde{P}$'nin $2$ ve $w = 1 + \sqrt{-5}$ kesitleri onu üretir ve bir $\operatorname{Spec} B \to \mathbb{P}^1_{\mathbb{Z}}$ morfizması verir. $D(2)$ ve $D(3)$ üzerinde bu, @exr:schm-class-group alıştırmasınınkidir. Bir $a$ vektörü için $[a]$ olsaydı teorem gereğince $\widetilde{P} \cong \mathcal{O}$ olurdu, bu ise yanlıştır. Demek ki $\mathbb{P}^n$'nin $B$ değerli noktaları, tersinir elemanlar modülünde unimodüler vektörler ve ayrıca $\mathcal{L} = \widetilde{P}$ olan ailelerdir.
:::

::: example ex:lbd-twisted-cubic (Burulmuş kübik)
$\mathbb{P}^1_A$ üzerinde $\mathcal{O}(3)$'ün $x_0^3, x_0^2x_1, x_0x_1^2, x_1^3$ kesitleri onu üretir, çünkü $x_0^3$, $U_0$ üzerinde, $x_1^3$ ise $U_1$ üzerinde bir tabandır. $\varphi^\ast\mathcal{O}(1) = \mathcal{O}(3)$ olan bir $\varphi : \mathbb{P}^1_A \to \mathbb{P}^3_A$ morfizması verirler. $U_0$ üzerinde, $t = x_1/x_0$ ile, $t \mapsto (t, t^2, t^3)$'tür ve $A[y_1, y_2, y_3] \to A[t]$ homomorfizması örtendir. Aynısı $U_1$ üzerinde de geçerlidir. $\mathbb{P}^3_A$'nın $y_1 \neq 0$ kümesi üzerinde ters görüntü $U_0 \cap U_1$'dir. $A[t, t^{-1}]$'e giden homomorfizma örtendir, çünkü $y_0/y_1 \mapsto t^{-1}$ ve $y_2/y_1 \mapsto t$'dir. $y_2 \neq 0$ için aynı yolla $y_1/y_2$ ve $y_3/y_2$'yi kullanın. Demek ki $\varphi$ bir kapalı daldırma, $A$ tabanı üzerindeki burulmuş kübiktir.

Aynı yöntem $2$ derecesiyle bir konik verir (@fig:lbd-sections).

$x_0x_1^2$'yi dışarıda bırakırsak öteki üç kesit yine $\mathcal{O}(3)$'ü üretir. $\mathbb{P}^2_A$'ya giden morfizma, $x_1 = 0$ yakınında $t \mapsto (t, t^3)$, $x_0 = 0$ yakınında ise, $s = x_0/x_1$ ile, $s \mapsto (s^3, s^2)$'dir. Görüntüsünün bir sivri noktası vardır. Onun yerine $x_0^3$'ü dışarıda bırakırsak üç kesit $x_1 = 0$'da sıfır olur ve bu aileden bir morfizma elde etmeyiz.
:::

::: figure fig:lbd-sections {fig=g13-lbd-sections width=0.95}
Doğru üzerinde $\mathcal{O}(2)$'nin üç $s_0, s_1, s_2$ kesiti ve düzleme giden $(s_0 : s_1 : s_2)$ morfizması. Solda kesitlerin sıfırları vardır, her kesit için iki tane. Sağda görüntü, yani bir konik vardır. Bu konik $y_i = 0$ doğrusuyla, $s_i$'nin sıfırlarının iki görüntüsünde kesişir. Doğrunun hiçbir noktası üç kesitin hepsinin birden sıfırı değildir, çünkü düzlemin hiçbir noktası üç doğrunun hepsinin birden üzerinde değildir.
:::

## Otomorfizmalar

::: corollary cor:lbd-automorphisms (Projektif uzayın otomorfizmaları) {lean="none: the statement uses projective space over a ring as a scheme, which Mathlib does not have"}
$k$ bir cisim ve $n \geq 1$ olsun. $\mathbb{P}^n_k$'nin $k$ üzerindeki her otomorfizması, $k$ üzerinde tersinir bir $g$ matrisi için $(x_0 : \dots : x_n) \mapsto (\sum_j g_{0j}x_j : \dots : \sum_j g_{nj}x_j)$'dir ve $g$, $k^\times$'te bir çarpan farkıyla biriciktir. Demek ki otomorfizmalar grubu $\operatorname{GL}_{n + 1}(k)/k^\times = \mathrm{PGL}_{n + 1}(k)$'dir.
:::

::: proof
$\varphi$ bir otomorfizma olsun. O zaman $\varphi^\ast$, $\operatorname{Pic}(\mathbb{P}^n_k) = \mathbb{Z}$'nin bir otomorfizmasıdır. Demek ki $\varphi^\ast\mathcal{O}(1)$, $\mathcal{O}(1)$ ya da $\mathcal{O}(-1)$'dir. Bir izomorfizmayla geri çekme, global kesitler uzayının boyutunu korur. Bu boyut $\mathcal{O}(1)$ için $n + 1 > 0$, $\mathcal{O}(-1)$ için ise $0$'dır (@thm:qcoh-sections). Bu yüzden $\varphi^\ast\mathcal{O}(1) \cong \mathcal{O}(1)$'dir. Bir izomorfizmayı sabit tutun. $\varphi^\ast x_i$'lerin görüntüleri $\sum_j g_{ij}x_j$ doğrusal formlarıdır ve doğrusal formlar uzayının bir tabanıdır. Demek ki $g$ tersinirdir. Başka bir izomorfizma bundan $\mathcal{O}(1)$'in bir otomorfizmasıyla ayrılır. Bu, tersinir bir global fonksiyon, yani $k^\times$'in bir elemanıdır. Teorem gereğince $\varphi$, $g$ ile verilir ve $g$'yi bir çarpan farkıyla belirler.

Tersine, tersinir bir $g$ için $\sum_j g_{ij}x_j$ formları $\mathcal{O}(1)$'i üretir, çünkü $x_j$'ler bunların doğrusal bileşimleridir. $g^{-1}$'in morfizması $g$'nin morfizmasının tersidir. $g$ ve $h$'nin morfizmalarının bileşkesi, matris çarpımının morfizmasıdır.
:::

## Doğrusal sistemler

::: definition def:lbd-linear-system (Doğrusal sistem) {lean="none: the definition uses invertible sheaves, which this library has not stated yet"}
$X$, bir $k$ cismi üzerinde bir şema olsun. $X$ için **şema üzerinde doğrusal sistem** (linear system on a scheme), bir tersinir demetten ve sonlu boyutlu bir $V \subseteq \Gamma(X, \mathcal{L})$ $k$-alt uzayından oluşan bir $(\mathcal{L}, V)$ ikilisidir. Hiçbir $s \in V$, $\mathcal{L}_x$'i üretmiyorsa $x$ noktası bir *taban noktasıdır*.
:::

$V \ne 0$'ın taban noktası yoksa $V$'nin bir $s_0, \dots, s_n$ tabanı bir $X \to \mathbb{P}^n_k$ morfizması verir. Başka bir taban onu $\mathbb{P}^n_k$'nin bir otomorfizmasıyla değiştirir. Taban noktaları varsa, taban noktalarının kapalı kümesinin tümleyeni üzerinde bir morfizma elde ederiz.

$X$, $k$ üzerinde has, geometrik olarak bağlantılı ve geometrik olarak indirgenmiş bir tamlık şeması olsun. O zaman $\Gamma(X, \mathcal{O}_X) = k$'dir (@prop:vlc-constants). $D$, $X$ üzerinde bir Cartier böleni olsun. $g \in \Gamma(X, \mathcal{O}_X(D))$, $g \neq 0$ için $D + \operatorname{div} g$ böleni efektiftir ve kesit olarak $g$'nin sıfır şemasıdır. İki kesit, ancak ve ancak bir sabit çarpanla ayrılıyorlarsa aynı böleni verir. Demek ki $D$'ye doğrusal denk olan efektif bölenler, $\Gamma(X, \mathcal{O}_X(D))$ vektör uzayındaki doğrulara karşılık gelir. $\mathbb{P}^n_k$ üzerindeki $dH$ için bunlar derecesi $d$ olan hiperyüzeylerdir; burada formun çarpanları katlılıklarıyla sayılır.

::: example ex:lbd-projection (Bir noktadan izdüşüm)
$\mathbb{P}^2_k$ üzerinde $\mathcal{L} = \mathcal{O}(1)$'i ve tabanı $x_1, x_2$ olan $V$ uzayını alın. Biricik taban noktası $(1 : 0 : 0)$'dır. Onun dışında $\mathbb{P}^1_k$'ye giden $(x_1 : x_2)$ morfizmasını, yani taban noktasından izdüşümü elde ederiz. Lifleri, noktanın kendisi çıkarılmış olarak, bu noktadan geçen doğrulardır. Düzleme genişlemez: $(1 : 0 : 0)$'dan geçen doğruların görüntüleri farklıdır. @sec:lbd-blow-up kısmında noktanın yerine bir doğru koyarız ve o zaman izdüşüm genişler.
:::

::: check chk:lbd-maps
1. $\mathcal{O}(2)$'nin $x_0^2, x_0x_1, x_1^2$ kesitleri hangi $\mathbb{P}^1_k \to \mathbb{P}^2_k$ morfizmasını verir? $y_0 = y_2$ doğrusunun geri çekmesini bir bölen olarak bulun.
2. $\mathbb{P}^n_A$'nın birim dönüşümü için bir $(\mathcal{L}, s_0, \dots, s_n)$ ailesi, değeri $(1 : 0 : \dots : 0)$ olan sabit bir morfizma için de bir aile bulun.
3. $\operatorname{Spec}\mathbb{Z}$ üzerinde $\mathcal{O}$'nun iki $f, g$ kesiti $\mathbb{P}^1_{\mathbb{Z}}$'ye bir morfizma verir. $f$ ve $g$ tam sayıları üzerindeki koşul nedir? $(f, g)$ ve $(f', g')$ ne zaman aynı morfizmayı verir?
4. $(1 : 0 : 0)$, $(0 : 1 : 0)$ ve $(0 : 0 : 1)$'den geçen koniklerin doğrusal sisteminin taban noktalarını ve bir tabanını bulun.
:::

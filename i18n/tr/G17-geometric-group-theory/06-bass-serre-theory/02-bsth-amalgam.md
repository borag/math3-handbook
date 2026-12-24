---
title: "Birleştirilmiş serbest çarpımlar"
source: content/G17-geometric-group-theory/06-bass-serre-theory/02-bsth-amalgam.md
source_hash: "d8eccbd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$ içinde $ssuusuuu$ kelimesi $u^2s$ kelimesini verir ve başka hiçbir adım onu kısaltmaz. Bir çarpımın çarpanlarının ortak bir alt grubu olduğunda harfler bir çarpandan öbürüne geçebilir ve daha dikkatli bir normal biçime ihtiyacımız olur.

## Normal biçim

$A$ ve $B$ grup olsun, $C$ de $C \to A$ ve $C \to B$ birebir homomorfizmalarıyla birlikte bir grup olsun. $C$'yi her ikisinin de alt grubu olarak ele alırız. @def:svk-amalgam tanımındaki $A *_C B$ birleştirilmiş çarpımı, $A$ ve $B$'nin görüntüleri tarafından üretilir ve $C$'nin iki kopyasını özdeşleştirir. Ona *birleştirilmiş serbest çarpım* da deriz. $A \to A *_C B$ dönüşümünün birebir olduğu henüz açık değildir.

Her $aC$ yan kümesinden tek bir eleman içeren bir $P \subseteq A$ kümesi ve aynı şekilde bir $Q \subseteq B$ kümesi seçin; $1 \in P$ ve $1 \in Q$ olsun. *Normal biçim*, $n \geq 0$ ve $c \in C$ olan bir $(x_1, \dots, x_n; c)$ dizisidir; burada $x_i$'ler dönüşümlü olarak $P \setminus \{ 1 \}$ ve $Q \setminus \{ 1 \}$ içinde bulunur. Bu dizi $x_1x_2 \cdots x_nc$ elemanını temsil eder.

::: theorem thm:bsth-amalgam-normal (Birleştirilmiş serbest çarpımda normal biçim) {lean="none: Mathlib has Monoid.PushoutI.NormalWord; the tie is not made yet"}
$A *_C B$'nin her elemanı tek bir normal biçimin değeridir.
:::

::: proof
$\Omega$ bütün normal biçimlerin kümesi olsun. $G = A *_C B$ grubunu $\Omega$ üzerinde sağdan etki ettiririz.

*$A$'nın etkisi.* Şu türden $(w, \alpha)$ ikililerini ele alalım. $w = (x_1, \dots, x_m)$ dizisi yukarıdaki gibi dönüşümlüdür ve $P$ içinde bitmez, ayrıca $\alpha \in A$'dır. $x \in P$ ve $c \in C$ olmak üzere $\alpha = xc$ yazalım. $x \neq 1$ için ikili $(x_1, \dots, x_m, x; c)$ normal biçimini, $x = 1$ için $(x_1, \dots, x_m; c)$ normal biçimini verir. Her normal biçim tek bir ikiliden gelir. $A$, ikililer üzerinde $(w, \alpha) \cdot a = (w, \alpha a)$ ile etki eder. Bu, bir normal biçimin değerini $g$ iken $ga$ yapar. Aynı şekilde $B$ de $\Omega$ üzerinde etki eder.

*İki etki $C$ üzerinde aynıdır.* $c' \in C$ için $\alpha c' = x(cc')$ olur. Demek ki her iki etkide de $c'$ yalnızca son bileşeni değiştirir ve onu $c$ iken $cc'$ yapar. Birleştirilmiş serbest çarpımın evrensel özelliği gereğince $G$, $\Omega$ üzerinde etki eder.

*Sonuç.* Normal biçimlerin değerleri $1$'i içerir ve $A$ ile ve $B$ ile sağdan çarpma altında kapalıdır. Demek ki $G$'nin her elemanı bir değerdir. Şimdi $x_1x_2 \cdots x_nc$ elemanını, soldan başlayarak harf harf, $(\,; 1)$ normal biçimine uygulayalım. Her $x_i$ sona eklenir ve $c$ son bileşen olur. Sonuç $(x_1, \dots, x_n; c)$ olur. Demek ki eleman normal biçimi belirler.
:::

::: corollary cor:bsth-amalgam-reduced (İndirgenmiş çarpımlar) {lean="none: Mathlib has Monoid.PushoutI.Reduced.eq_empty_of_mem_range; the tie is not made yet"}
$A$ ve $B$'den $A *_C B$'ye giden dönüşümler birebirdir ve $A *_C B$ içinde $A \cap B = C$ olur. $n \geq 1$ olsun ve $g_1, \dots, g_n$ dönüşümlü olarak $A \setminus C$ ve $B \setminus C$ içinde bulunsun. O zaman $g_1g_2 \cdots g_n$, $C$ içinde değildir. $n$ sayısı ve $g_1$'in ait olduğu çarpan yalnızca çarpıma bağlıdır.
:::

::: proof
$A$'nın bir $xc$ elemanının normal biçimi $(x; c)$ ya da, $x = 1$ için, $(\,; c)$ olur. Demek ki $A$'nın farklı elemanları farklı kalır ve $A \cap B$'nin bir elemanı $C$ içinde bulunur. Çarpım için $g_1 = x_1c_1$, sonra $c_1g_2 = x_2c_2$ yazalım ve böyle devam edelim. $g_i \notin C$ olduğundan bütün $x_i$'ler $1$'den farklıdır. $n$ harfli $(x_1, \dots, x_n; c_n)$ normal biçimini elde ederiz.
:::

$g_1 \cdots g_n$ çarpımına $n$ uzunluğunda bir *indirgenmiş çarpım* deriz.

::: example ex:bsth-normal-forms (Üç normal biçim)
**$\mathbb{Z}/2 * \mathbb{Z}/3$.** Burada $C = 1$, $P = \{ 1, s \}$ ve $Q = \{ 1, u, u^2 \}$ olur. $s u^{-1} s^2 u^{-1} s u^4$ kelimesi $s u^{-2} s u = susu$ olur.

**Yonca düğümü grubu.** @prop:svk-trefoil önermesindeki $\langle a, b \mid a^2 = b^3 \rangle$ grubu, $\mathbb{Z}$'nin iki kopyasının $z = a^2 = b^3$ tarafından üretilen alt grup üzerinde birleştirilmiş serbest çarpımıdır. $P = \{ 1, a \}$ ve $Q = \{ 1, b, b^2 \}$ alırız. $z$ elemanı $a$ ve $b$ ile değişmelidir, bu yüzden kuvvetleri sona taşınır. Örneğin $a^3b^{-1}ab^4a^{-1} = (az)(b^2z^{-1})(a)(bz)(az^{-1}) = ab^2aba$. $(a, b; 1)$ ve $(b, a; 1)$ biçimleri farklıdır, bu yüzden $a$ ile $b$ değişmeli değildir.

**İndirgenmiş değil.** $\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6 = \langle s, u \mid s^4, u^6, s^2 = u^3 \rangle$ içinde $su^3s$ kelimesi dönüşümlüdür, ama $u^3 \in C$ ve $su^3s = s^4 = 1$ olur.
:::

::: pitfall
$C$'den çıkan dönüşümler birebir olmalıdır. Örten dönüşümlerle birlikte $A = \mathbb{Z}/2$, $B = \mathbb{Z}/3$ ve $C = \mathbb{Z}$ için $C$'nin bir üretecinin mertebesi hem $2$ hem $3$ olurdu. Demek ki @def:svk-amalgam tanımındaki grup aşikârdır ve ne $A$'yı ne de $B$'yi içerir.
:::

## Birleştirilmiş serbest çarpımın ağacı

Normal biçim, her harfin bir sonraki ayrıtı seçtiği bir ağaçta bir yoldur.

::: theorem thm:bsth-amalgam-tree (Birleştirilmiş serbest çarpımın ağacı) {lean="none: Mathlib has no Bass-Serre trees"}
$G = A *_C B$ olsun. $T$, köşeleri $gA$ yan kümeleri ve $gB$ yan kümeleri, ayrıtları $gC$ yan kümeleri olan çizge olsun; burada $gC$, $gA$'da başlar ve $gB$'de biter. O zaman $T$ bir ağaçtır. $G$ onun üzerinde soldan, ters çevirme olmadan, bir ayrıt yörüngesi ve iki köşe yörüngesiyle etki eder. $A$ ve $B$ köşelerinin ve aralarındaki ayrıtın sabitleyenleri $A$, $B$ ve $C$'dir.
:::

::: proof
$gA$ ve $gB$'yi, kümeler eşit olsa bile farklı sayarız. Etki iki türü korur, bu yüzden ters çevirme içermez. Yörüngeler ve sabitleyenler tanımdan çıkar.

*Bağlantılı.* $gC$ ayrıtı $gA$ ile $gB$'yi birleştirir ve $a \in A$ için $gaC$, $gaA = gA$ ile $gaB$'yi birleştirir. Demek ki $gB$ ile $gaB$ aynı bileşende bulunur ve $b \in B$ için $gA$ ile $gbA$ da öyledir. $A$ ve $B$, $G$'yi ürettiğinden yalnız bir bileşen vardır.

*Devre yok.* Pozitif uzunluklu kapalı bir yolun ayrıtlarının birbirinden farklı olduğunu varsayalım. Yol iki köşe türü arasında dönüşümlü ilerler, bu yüzden uzunluğu $2n$'dir ve onu bir $gA$ köşesinde başlatabiliriz. $h_1C, \dots, h_{2n}C$ ayrıtları olsun. Art arda gelen iki ayrıt $B$'nin ya da $A$'nın bir yan kümesinde buluşur ve bu ayrıtlar farklıdır. Demek ki $h_{i+1} = h_ig_i$ olur; burada tek $i$ için $g_i \in B \setminus C$ ve çift $i$ için $g_i \in A \setminus C$'dir. İlk ve son ayrıt $gA = h_1A$'da buluşur, bu yüzden $h_{2n} \in h_1A$ olur. Böylece $g_1g_2 \cdots g_{2n-1}$ çarpımı $A$ içinde bulunur. Bu, $B \setminus C$ içinde başlayan bir indirgenmiş çarpımdır, bu yüzden @cor:bsth-amalgam-reduced gereğince ne $C$ içinde ne de $A \setminus C$ içinde bulunur; bu bir çelişkidir.
:::

$gA$ köşesinin derecesi $[A : C]$ indeksidir, $gB$'nin derecesi ise $[B : C]$'dir. @fig:bsth-amalgam, $\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$ için ağacı gösteriyor.

::: figure fig:bsth-amalgam {fig=g17-bsth-amalgam width=0.95}
$s^4 = u^6 = 1$ ve $s^2 = u^3$ için $\langle s \rangle *_C \langle u \rangle$ grubunun ağacı, $C$ ayrıtının (kalın) yakınında. Kareler $A = \langle s \rangle$'nin derecesi $2$ olan yan kümeleridir, noktalar ise $B = \langle u \rangle$'nun derecesi $3$ olan yan kümeleridir. Bir karenin yanındaki $g$ adı $gA$'nın, bir noktanın yanındaki ise $gB$'nin yerine geçer.
:::

Topolojide birleştirilmiş serbest çarpımlar, yapıştırılan uzaylardan gelir.

::: example ex:bsth-surface-separating (Bir yüzeyi ayıran bir eğri)
$M_2$, cinsi $2$ olan kapalı yüzey olsun; $\pi_1(M_2) = \langle a, b, c, d \mid [a, b][c, d] \rangle$ olur (@prop:svk-surfaces). @fig:bsth-surface içindeki $\gamma$ eğrisi onu, cinsi $1$ olan ve birer sınır çemberi bulunan iki yüzeye keser. Bunların grupları $F(a, b)$ ve $F(c, d)$ serbest gruplarıdır ve $\gamma$ birincide $[a, b]$, ikincide $[c, d]^{-1}$ olur. Van Kampen teoremi (@thm:svk-van-kampen) gereğince $\pi_1(M_2) = F(a, b) *_{\mathbb{Z}} F(c, d)$ ve $[a, b] = [d, c]$ olur. $\mathbb{Z}$'den çıkan her iki dönüşüm de birebirdir, çünkü serbest bir grupta $\neq 1$ olan bir komütatörün mertebesi sonsuzdur. @cor:bsth-amalgam-reduced gereğince $a$ ve $b$, $\pi_1(M_2)$ içinde bir serbest grup üretir.
:::

::: figure fig:bsth-surface {fig=g17-bsth-surface width=0.9}
Cinsi $2$ olan yüzey ve iki eğri. Solda: $\gamma$ onu iki parçaya ayırır. Sağda: $a$ eğrisi onu ayırmaz ve kesilen yüzey, iki sınır çemberi olan tek bir parçadır.
:::

::: check chk:bsth-amalgam
1. $C = A$ ise $A *_C B$ nedir? Ağacını betimleyin.
2. $\mathbb{Z}/2 * \mathbb{Z}/3$'ün hangi elemanları ağacın $s\langle u \rangle$ köşesini sabit bırakır?
3. Yonca düğümü grubunda $bab^{-1}a^{-1}$ elemanının normal biçimini bulun.
:::

---
title: Doygun modeller arasında ileri geri yöntemi
source: content/F8-model-theory/07-types-saturation/09-mtyp-back-and-forth.md
source_hash: "acb8579a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.4 niceleyici elemeyi tiplere indirgedi. $\aleph_0$-doygun modellerde sonlu bir küme üzerindeki bir tip, tutarlı olur olmaz gerçeklenir. Bu, indirgemeyi bir yönteme çevirir: sonlu sıralılar arasındaki bir dönüşümü her seferinde bir elemanla genişletmek. Yöntemi ayrık sıralamalara uygular ve onların bütün modellerini buluruz.

## Yöntem

::: theorem thm:mtyp-back-and-forth (İleri geri yöntemiyle eleme)
$T$ bir $\mathcal{L}$-teorisi olsun. $T$'nin bütün $\aleph_0$-doygun $\mathfrak{M}$ ve $\mathfrak{N}$ modelleri, her $n \geq 0$ ve $\operatorname{qftp}(a) = \operatorname{qftp}(b)$ olan bütün $a \in M^n$ ve $b \in N^n$ için şunu varsayalım: her $c \in M$ için $\operatorname{qftp}(a, c) = \operatorname{qftp}(b, d)$ olan bir $d \in N$ vardır. O zaman $T$'de niceleyici eleme vardır.
:::

::: proof
*İddia.* $\mathfrak{M}, \mathfrak{N}$, $T$'nin $\aleph_0$-doygun modelleri ve $\operatorname{qftp}(a) = \operatorname{qftp}(b)$ ise $\operatorname{tp}(a) = \operatorname{tp}(b)$ olur. $\varphi(x)$ üzerinde tümevarımla, böyle bütün $\mathfrak{M}, \mathfrak{N}, a, b$ için birden, $\mathfrak{M} \models \varphi(a)$'nın ancak ve ancak $\mathfrak{N} \models \varphi(b)$ ise geçerli olduğunu gösteririz. Atomik formüller için bu varsayım gereğince geçerlidir, bağlaçlar için de tümevarımdan çıkar. $\varphi = \exists y \, \psi(x, y)$ ve $\mathfrak{M} \models \psi(a, c)$ olsun. Varsayım $\operatorname{qftp}(a, c) = \operatorname{qftp}(b, d)$ olan bir $d$ verir ve tümevarım gereğince $\mathfrak{N} \models \psi(b, d)$ olur. Öbür yön, $\mathfrak{M}$ ile $\mathfrak{N}$ yer değiştirerek, aynıdır, çünkü varsayım bütün ikililer için geçerlidir.

*Herhangi modellerde sıralılar.* $a$ ve $b$, $T$'nin $\mathfrak{M}'$ ve $\mathfrak{N}'$ modellerinde, uzunluğu $n \geq 1$ ve niceleyicisiz tipi aynı olan sıralılar olsun. @cor:mtyp-saturated-size gereğince bu modellerin $\aleph_0$-doygun $\mathfrak{M}$ ve $\mathfrak{N}$ elemanter genişlemeleri vardır. $a$ ile $b$'nin niceleyicisiz tipleri ve tipleri değişmez, dolayısıyla iddia $\operatorname{tp}(a) = \operatorname{tp}(b)$ verir. @cor:mtyp-elimination gereğince $n \geq 1$ serbest değişkenli her formül $T$ modülünde niceleyicisiz bir formüle denktir.

*Cümleler.* $\mathcal{L}$'nin bir sabit sembolü varsa @cor:mtyp-elimination ispatı bitirir. Yoksa herhangi iki modelin boş sıralılarının niceleyicisiz tipi aynıdır, çünkü niceleyicisiz cümleler yalnızca $\bot$'tan kurulanlardır. $n = 0$ için iddia, $T$'nin bütün $\aleph_0$-doygun modellerinin aynı cümleleri sağladığını gösterir; o zaman $T$'nin bütün modelleri de aynı cümleleri sağlar. Demek ki $T$ tamdır ya da modeli yoktur ve @cor:mtyp-elimination yine uygulanır.
:::

$n = 0$ durumu, @ex:qelm-empty örneğinin nedenidir. Sabitler olmadan, $n = 0$ için varsayım, $\mathfrak{M}$'nin her elemanının $\mathfrak{N}$ içinde niceleyicisiz tipi aynı olan bir karşılığı olmasını ister. O örnekte bütün elemanları $P$ içinde olan bir model ile hiçbir elemanı $P$ içinde olmayan bir model bunu bozar.

## Ayrık sıralamalar

$S$ ve $S^{-1}$ fonksiyon sembolleri olmak üzere $\mathcal{L} = \{<, S, S^{-1}\}$ olsun. $T_{\mathrm{dis}}$; $<$'nin bir doğrusal sıralama olduğunu, $S(S^{-1}(x)) = x = S^{-1}(S(x))$ olduğunu, $x < S(x)$ olduğunu ve $x$ ile $S(x)$'in kesin olarak arasında hiçbir $y$ bulunmadığını söylesin. $k$ kez uygulanmış $S$ için $S^k$, $k$ kez uygulanmış $S^{-1}$ için $S^{-k}$ yazın. Her terim, $T_{\mathrm{dis}}$ modülünde, bir $k \in \mathbb{Z}$ için $S^k(x)$'e denktir.

Bir modelde $S$ artandır: $x < y$ ise $S(x) \leq y < S(y)$ olur, çünkü $x$ ile $S(x)$ arasında hiçbir şey yoktur. $a$'dan $b$'ye *uzaklık*, $b = S^k(a)$ ise $k$, böyle bir $k$ yoksa $\infty$'dur. $a \sim b$, uzaklığın sonlu olduğu anlamına gelsin. $a$'nın sınıfı, $\mathbb{Z}$ gibi sıralanmış $\{S^k(a) : k \in \mathbb{Z}\}$ kümesidir. Bu küme dışbükeydir: $k \geq 1$ ile $a < z < S^k(a)$ ise, $k$ üzerinde tümevarımla, $0 < j < k$ olan bir $j$ için $z = S^j(a)$ olur. Demek ki $a < b$ ve $a \not\sim b$ ise $[a] < [b]$ ile sınıflar sıralanır. Bir $I$ doğrusal sıralaması için, sözlük sıralamasıyla ve $S(i, k) = (i, k + 1)$ ile $I \times \mathbb{Z}$ kümesi bir modeldir.

::: theorem thm:mtyp-discrete-orders (Uç noktasız ayrık sıralamalar)

1. $T_{\mathrm{dis}}$'te niceleyici eleme vardır ve $T_{\mathrm{dis}}$ tamdır. Demek ki $\operatorname{Th}(\mathbb{Z}, <, S, S^{-1})$'i aksiyomlaştırır.
2. $T_{\mathrm{dis}}$'in her modeli, boş olmayan bir $I$ doğrusal sıralaması için $I \times \mathbb{Z}$'ye izomorftur; $I$, modelin sınıflarının sıralamasıdır.
3. $I \times \mathbb{Z}$, ancak ve ancak $I$ yoğun ve uç noktasızsa $\aleph_0$-doygundur. Sayılabilir doygun model $\mathbb{Q} \times \mathbb{Z}$'dir.
4. $\mathbb{Z} + \mathbb{Z} = \{0, 1\} \times \mathbb{Z}$ içindeki birinci kopya olarak $\mathbb{Z}$, bir elemanter alt yapıdır.
:::

::: proof
1. @thm:mtyp-back-and-forth teoreminin varsayımını kontrol ederiz. $\aleph_0$-doygun $\mathfrak{M}, \mathfrak{N}$ modellerinde $\operatorname{qftp}(a) = \operatorname{qftp}(b)$ ve $c \in M$ olsun. $\operatorname{qftp}(a)$ tipi $a_i$'ler arasındaki uzaklıkları ve $S^k(a_i)$ elemanlarının sırasını belirler, dolayısıyla $b_i$'lerin sınıfları $a_i$'lerinkiyle aynı sıradadır.

*$c$ en az bir $a_i$'ye sonlu uzaklıktadır,* diyelim $c = S^k(a_i)$. $d = S^k(b_i)$ olsun. Niceleyicisiz bir $\theta(x, y)$ formülü, $x$ değişkenlerinde niceleyicisiz bir formül olan $\theta(x, S^k(x_i))$'ye dönüşür, dolayısıyla $\operatorname{qftp}(a, c) = \operatorname{qftp}(b, d)$ olur.

*$c$ bütün $a_i$'lere sonsuz uzaklıktadır.* $c$'nin sınıfı bazı $a_i$'lerin sınıflarının üstünde, öbürlerininkinin altındadır. $\Sigma(y)$, bütün $k$ ve $[a_i] < [c]$ olan $b_i$'ler için $S^k(b_i) < y$ desin, bütün $k$ ve $[c] < [a_j]$ olan $b_j$'ler için de $y < S^k(b_j)$ desin. $\Sigma$'nın sonlu bir parçasının bir çözümü vardır. $b_i$ alttaki sınıfların en büyüğünde, $b_j$ üstteki sınıfların en küçüğünde olsun. O zaman büyük $m$ için $S^m(b_i)$ işe yarar, çünkü $b_j$, $b_i$'nin bütün sınıfının üstündedir. Altta hiçbir sınıf yoksa $S^{-m}(b_j)$'yi, $n = 0$ ise herhangi bir $d$'yi kullanın. Demek ki $\Sigma$ sonlu bir küme üzerinde bir kısmi tiptir ve bir $d \in N$ onu gerçekler (@lem:mtyp-one-variable). $y$ içeren her atomik formül $S^m(y)$'yi bir $S^l(x_i)$ ile ya da bir $S^l(y)$ ile karşılaştırır ve doğruluk değeri $(a, c)$'de ve $(b, d)$'de aynıdır.

Demek ki $T_{\mathrm{dis}}$'te niceleyici eleme vardır. $\mathcal{L}$'nin sabiti olmadığından, @thm:mtyp-back-and-forth ispatı $T_{\mathrm{dis}}$'in tam olduğunu gösterir. Bölüm 4 elemeyi @exr:qelm-integer-order alıştırmasında elle ispatladı.

2. Seçim aksiyomuyla her $i$ sınıfında bir $e_i$ elemanı seçin. $S^k(e_i) \mapsto (i, k)$ dönüşümü $I \times \mathbb{Z}$ üzerinedir ve dışbükeylik gereğince $<$ ile $S$'yi korur.

3. $I$'nın bir en büyük $i$ elemanı varsa $\{S^k((i, 0)) < y : k \in \mathbb{Z}\}$ tipi $\{(i, 0)\}$ üzerinde bir kısmi tiptir ve $I \times \mathbb{Z}$ onu atlar. En küçük eleman için de aynıdır. $I$ içinde $i < j$'nin arasında hiçbir şey yoksa $I \times \mathbb{Z}$, madde 1'deki gibi bir kısmi tip olan $\{S^k((i, 0)) < y < S^k((j, 0)) : k \in \mathbb{Z}\}$'yi atlar. Tersine, $I$ yoğun ve uç noktasız, $A$ sonlu ve $p \in S_1(A)$ olsun; $p$'yi bir elemanter genişlemede $c$ gerçeklesin. $a \in A$ ile $c = S^k(a)$ ise $c$, $I \times \mathbb{Z}$ içindedir. Aksi hâlde $c$'nin sınıfı $A$'nın elemanlarının iki sınıfı arasındadır ya da hepsinin ötesindedir. $I$ yoğun ve uç noktasız olduğundan bir $(i, 0)$ aynı konumdadır. Madde 1'deki hesap gereğince $(i, 0)$ ile $c$'nin $A$ üzerindeki niceleyicisiz tipi aynıdır, dolayısıyla eleme gereğince tipleri de aynıdır. @thm:dfn-cantor gereğince uç noktasız her sayılabilir yoğun sıralama $\mathbb{Q}$'ya izomorftur.

4. Birinci kopya $S$ ve $S^{-1}$ altında kapalıdır, dolayısıyla bir alt yapıdır ve bir modeldir. $T_{\mathrm{dis}}$'te niceleyici eleme olduğundan bir elemanter alt yapıdır (@prop:qelm-elementary).
:::

@fig:mtyp-discrete $\aleph_0$-doygun bir model gösterir.

::: figure fig:mtyp-discrete {fig=f8-mtyp-discrete width=0.95}
$\mathbb{Q} \times \mathbb{Z}$ modeli: her rasyonel sayı için bir tane olmak üzere, $\mathbb{Z}$'nin yan yana dizilmiş kopyaları. İki kopyanın arasında ve her kopyanın ötesinde başka kopyalar vardır. Resim beş kopyayı ve her birinin birkaç noktasını gösterir.
:::

::: example ex:mtyp-z-plus-z (Z + Z sıralaması homojen değildir)
$\mathfrak{M} = \mathbb{Z} + \mathbb{Z}$ olsun. Tek bir $x$ değişkeninde niceleyicisiz bir formül $S^k(x)$ ve $S^l(x)$ terimlerini karşılaştırır ve doğruluğu $x$'e bağlı değildir. Eleme gereğince bütün elemanların $\emptyset$ üzerindeki tipi aynıdır. Demek ki $f \colon (0, 0) \mapsto (1, 0)$ kısmi elemanterdir. $b = (1, 0)$ alın. $f \cup \{(b, c)\}$'nin kısmi elemanter olduğu bir $c$ karşılığı, bütün $k$ için $S^k((1, 0)) < c$ koşulunu sağlamak zorundadır, çünkü bütün $k$ için $S^k((0, 0)) < (1, 0)$ olur. $\mathfrak{M}$'nin hiçbir elemanı bunu sağlamaz. $\lvert \{(0, 0)\} \rvert < \lvert M \rvert$ olduğundan model homojen değildir ve hiçbir otomorfizma $(0, 0)$'ı $(1, 0)$'a götürmez.
:::

::: check chk:mtyp-back-and-forth

1. $\mathbb{Z} + \mathbb{Z}$ içinde $\operatorname{qftp}((0, 3), (0, 5))$, $x$ ve $y$ değişkenlerinde hangi atomik formülleri içerir? $\operatorname{qftp}((0, 3), (1, 2)) = \operatorname{qftp}((0, 3), d)$ ve $d \neq (1, 2)$ olan bir $d$ verin.
2. $\mathbb{Z} + \mathbb{Z}$ $\aleph_0$-doygun bir model midir? $\mathbb{R} \times \mathbb{Z}$ öyle midir?
3. $S$ ve $S^{-1}$ olmadan $(\mathbb{Z}, <)$'de neden niceleyici eleme yoktur?
:::

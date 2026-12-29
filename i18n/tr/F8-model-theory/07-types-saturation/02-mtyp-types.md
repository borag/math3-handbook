---
title: Tipler
source: content/F8-model-theory/07-types-saturation/02-mtyp-types.md
source_hash: "95320ba3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tip, bir yapının olası bir eleman hakkında, verilen bir kümeden parametrelerle söyleyebileceklerini bir araya getirir. Bu kısım tipleri tanımlar, her tipin bir elemanter genişlemede gerçeklendiğini ispatlar ve üç ana örnekteki bütün tipleri listeler.

## Kısmi tipler ve tam tipler

::: definition def:mtyp-type (Tipler)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$, $n \geq 1$ ve $x = (x_1, \dots, x_n)$ olsun.

1. $A$ üzerinde, $x$ değişkenlerinde bir **kısmi tip** (partial type), serbest değişkenleri $x_1, \dots, x_n$ arasında olan $\mathcal{L}(A)$-formüllerinden oluşan ve her sonlu alt kümesinin $\mathfrak{M}$ içinde bir çözümü bulunan bir $p(x)$ kümesidir.
2. Bir $p$ kısmi tipi, her $\varphi(x)$ $\mathcal{L}(A)$-formülü için $\varphi \in p$ ya da $\neg \varphi \in p$ ise bir **tam tip**tir (complete type). $A$ üzerinde $x$ değişkenlerindeki tam tiplerin kümesi $S_n^{\mathfrak{M}}(A)$'dır; $\mathfrak{M}$ sabitken $S_n(A)$ yazılır.
3. Her $\varphi \in p$ için $\mathfrak{M} \models \varphi(b)$ ise bir $b \in M^n$ sıralısı $p$'yi *gerçekler*. $M$ içinde en az bir sıralı $p$'yi gerçekliyorsa $p$, $\mathfrak{M}$'nin bir **gerçeklenen tip**idir (realized type). Aksi hâlde $\mathfrak{M}$, $p$'yi *atlar*.
4. Bir $b \in M^n$ sıralısının $A$ üzerindeki *tipi* $\operatorname{tp}(b/A) = \{\varphi(x) : \varphi \text{ bir } \mathcal{L}(A)\text{-formülü ve } \mathfrak{M} \models \varphi(b)\}$ kümesidir. Yapıyı belirtmemiz gerekiyorsa $\operatorname{tp}^{\mathfrak{M}}(b/A)$, $\operatorname{tp}(b/\emptyset)$ yerine de $\operatorname{tp}(b)$ yazarız.
:::

$\operatorname{tp}(b/A)$ tipi bir tam tiptir ve $b$ onu gerçekler. Tersine, $b$'nin gerçeklediği bir $p$ tam tipi $\operatorname{tp}(b/A)$'ya eşittir: $b$'nin sağladığı her formülü içerir, çünkü ya o formülü ya da değillemesini içerir. Bir $p$ tam tipi tümel evetleme altında kapalıdır, çünkü $\neg(\varphi \wedge \psi)$ ile $\varphi, \psi$'nin ortak bir çözümü yoktur. $\varphi \in p$ ve $\mathfrak{M} \models \forall x \, (\varphi \to \psi)$ ise $\psi \in p$ olur.

Kısım 7.1'deki $\Sigma$ ve $\Sigma_0$ kümeleri $(\mathbb{Q}, <)$ içinde $\mathbb{Q}$ üzerinde kısmi tiplerdir ve $\mathbb{Q}$ ikisini de atlar. $\Pi$ kümesi $\mathbb{R}$ sıralı cisminde $\emptyset$ üzerinde bir kısmi tiptir ve $\mathbb{R}$ onu atlar.

## Tipler elemanter genişlemelerde gerçeklenir

Tanım, çözümleri $\mathfrak{M}$'nin kendisinde ister. Sıradaki sonuç, bunun $\mathfrak{M}_A$'nın teorisiyle tutarlılıkla aynı şey olduğunu ve tipin bütününün bir elemanter genişlemede bir çözümü olduğunu gösterir.

::: proposition prop:mtyp-realize (Tiplerin gerçeklenmesi)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$ ve $p(x)$, $x = (x_1, \dots, x_n)$ değişkenlerinde bir $\mathcal{L}(A)$-formülleri kümesi olsun. $d = (d_1, \dots, d_n)$ yeni sabit semboller olsun.

1. Şunlar denktir: (a) $p$, $\mathfrak{M}$ içinde $A$ üzerinde bir kısmi tiptir; (b) $\operatorname{Th}(\mathfrak{M}_A) \cup p(d)$'nin bir modeli vardır; (c) $\mathfrak{M}$'nin en az bir elemanter genişlemesi $p$'yi gerçekler.
2. $(p_i)_{i \in I}$, $\mathfrak{M}$ içinde kısmi tipler olsun; $p_i$ bir $A_i \subseteq M$ kümesi üzerindedir. O zaman $\mathfrak{M}$'nin her $p_i$'yi gerçekleyen ve $\lvert N \rvert \leq \lvert M \rvert + \lvert \mathcal{L} \rvert + \lvert I \rvert$ olan bir $\mathfrak{N}$ elemanter genişlemesi vardır.
:::

::: proof
Önce 2'yi ispatlarız. $p_i$'nin değişkenleri, uzunluğu $n_i$ olan $x^i$ sıralısı olsun.

*Adım 1, yeni semboller.* Her $i \in I$ için $n_i$ yeni sabit sembolden oluşan bir $d^i$ sıralısı alın; farklı $i$'ler için semboller farklı olsun.

*Adım 2, cümleler.* $\Sigma = \operatorname{Diag}_{\mathrm{el}}(\mathfrak{M}) \cup \bigcup_{i \in I} p_i(d^i)$ olsun; bu, yeni sabitlerle $\mathcal{L}(M)$'nin bir cümleler kümesidir.

*Adım 3, sonlu bir parça.* Sonlu bir $\Sigma' \subseteq \Sigma$, yalnızca sonlu sayıda $i$ için $p_i(d^i)$'nin formüllerini, böyle her $i$ için de bunlardan sonlu sayıda tanesini içerir.

*Adım 4, sonlu parçanın bir modeli.* Böyle her $i$ için $p_i$'nin bu sonlu sayıda formülünün ortak bir $b^i \in M^{n_i}$ çözümü vardır, çünkü $p_i$ bir kısmi tiptir. $\mathfrak{M}_M$ içinde $d^i$'ye $b^i$ değerini, öbür yeni sabitlere de herhangi değerler verin. Bu yapı $\Sigma'$'nün bir modelidir.

Kompaktlık gereğince $\Sigma$'nın bir $\mathfrak{N}'$ modeli vardır. $\kappa = \lvert M \rvert + \lvert \mathcal{L} \rvert + \lvert I \rvert$ olsun. $\Sigma$'nın dilinin $\kappa$ formülü vardır. $\lvert N' \rvert > \kappa$ ise @thm:mstr-downward, $\mathfrak{N}'$'nün $\kappa$ büyüklüğünde bir elemanter alt yapısını verir ve bu da $\Sigma$'nın bir modelidir. Demek ki $\lvert N' \rvert \leq \kappa$ varsayabiliriz. $\mathfrak{N}'$'nün $\mathcal{L}(M)$'ye indirgemesi elemanter diyagramın bir modelidir. @prop:mstr-diagram gereğince onun yerine $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olan izomorf bir $\mathfrak{N}$ kopyasını koyabiliriz. $d^i$'nin değeri $\mathfrak{N}$ içinde $p_i$'yi gerçekler.

Şimdi 1. Madde 2, bir tek tiple, (a) $\Rightarrow$ (c)'yi verir. (c) $\Rightarrow$ (b) için $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olsun ve $b$, $\mathfrak{N}$ içinde $p$'yi gerçeklesin. O zaman $\operatorname{Th}(\mathfrak{N}_A) = \operatorname{Th}(\mathfrak{M}_A)$ olur, dolayısıyla $d$'nin değeri $b$ olmak üzere $\mathfrak{N}_A$, $\operatorname{Th}(\mathfrak{M}_A) \cup p(d)$'nin bir modelidir. (b) $\Rightarrow$ (a) için $\varphi_1, \dots, \varphi_k \in p$ ve $\sigma$, $\exists x \, (\varphi_1 \wedge \dots \wedge \varphi_k)$ $\mathcal{L}(A)$-cümlesi olsun. $\operatorname{Th}(\mathfrak{M}_A) \cup p(d)$'nin bir modeli, $d$ tanığıyla, $\sigma$'yı sağlar. Demek ki $\neg \sigma \notin \operatorname{Th}(\mathfrak{M}_A)$ ve dolayısıyla $\sigma \in \operatorname{Th}(\mathfrak{M}_A)$ olur. Demek ki formüllerin $\mathfrak{M}$ içinde ortak bir çözümü vardır.
:::

Her kısmi tip bir tam tipin içindedir: onu bir $\mathfrak{N} \succcurlyeq \mathfrak{M}$ içinde bir $b$ ile gerçekleyin ve $\operatorname{tp}^{\mathfrak{N}}(b/A)$'yı alın. Sıradaki açıklama bunun $\mathfrak{M}$ anlamında bir tam tip olduğunu gösterir.

::: remark rem:mtyp-extension-types (Tipler bir elemanter genişlemede değişmez)
$\mathfrak{M} \preccurlyeq \mathfrak{N}$ ve $A \subseteq M$ olsun. O zaman $\operatorname{Th}(\mathfrak{M}_A) = \operatorname{Th}(\mathfrak{N}_A)$ olur. @prop:mtyp-realize önermesinin 1(b) maddesi gereğince iki yapının $A$ üzerindeki kısmi tipleri aynıdır, dolayısıyla $S_n^{\mathfrak{M}}(A) = S_n^{\mathfrak{N}}(A)$ olur. $b \in M^n$ için $\operatorname{tp}^{\mathfrak{M}}(b/A) = \operatorname{tp}^{\mathfrak{N}}(b/A)$ da geçerlidir. $A$ üzerindeki bir tip $\mathfrak{M}$'ye yalnızca $\operatorname{Th}(\mathfrak{M}_A)$ aracılığıyla bağlıdır.
:::

Bir $T$ $\mathcal{L}$-teorisi için $S_n(T)$, $\mathfrak{M} \models T$ ve $b \in M^n$ olan $\operatorname{tp}^{\mathfrak{M}}(b)$ tiplerinin kümesi olsun. $T$ tamsa, @prop:mtyp-realize önermesinin 1. maddesi gereğince $T$'nin her $\mathfrak{M}$ modeli için $S_n(T) = S_n^{\mathfrak{M}}(\emptyset)$ olur, çünkü $T$'nin bütün modellerinin teorisi $\operatorname{Th}(\mathfrak{M})$'dir.

## Eşit tipler ve otomorfizmalar

$A$ üzerindeki tipleri aynı olan iki sıralı, $A$ üzerindeki formüllerle birbirinden ayırt edilemez. Sıradaki sonuç, bir elemanter genişlemenin bir otomorfizmasının birini öbürüne götürebildiğini gösterir. İspatı genişlemeyi bir zincirle kurar; Kısım 7.6 ve 7.7 bu yöntemi yeniden kullanır.

::: proposition prop:mtyp-same-type (Eşit tipler)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$ ve $a, b \in M^n$ olsun. Şunlar denktir.

1. $\operatorname{tp}(a/A) = \operatorname{tp}(b/A)$.
2. $\mathfrak{M}$'den $\mathfrak{M}$'ye, tanım kümesi $A \cup \{a_1, \dots, a_n\}$ olan, $c \in A$ için $f(c) = c$ ve her $i$ için $f(a_i) = b_i$ olan bir $f$ kısmi elemanter dönüşümü vardır.
3. $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesi ve $\mathfrak{N}$'nin, $c \in A$ için $\sigma(c) = c$ ve $\sigma(a) = b$ olan bir $\sigma$ otomorfizması vardır.
:::

::: proof
*1'den 2'ye.* $a_i = a_j$ ise $x_i = x_j$, $\operatorname{tp}(a/A)$ içindedir, dolayısıyla $b_i = b_j$ olur. $a_i = c \in A$ ise $x_i = c$ tipin içindedir, dolayısıyla $b_i = c$ olur. Demek ki $f$ iyi tanımlıdır. $\varphi$ bir $\mathcal{L}$-formülü ve $e$, $A \cup \{a_1, \dots, a_n\}$ içinde bir sıralı olsun. $\varphi(e)$'yi, $c$ $A$ içinde olmak üzere $\psi(a, c)$ olarak yazın. O zaman $\mathfrak{M} \models \psi(a, c)$, ancak ve ancak $\psi(x, c) \in \operatorname{tp}(a/A) = \operatorname{tp}(b/A)$ ise, bu da ancak ve ancak $\mathfrak{M} \models \psi(b, c)$ ise geçerlidir; son formül $\varphi(f(e))$'dir.

*2'den 3'e.* Bir $\mathfrak{M} = \mathfrak{N}_0 \preccurlyeq \mathfrak{N}_1 \preccurlyeq \cdots$ elemanter zincirini ve $f = f_0 \subseteq f_1 \subseteq \cdots$ kısmi elemanter dönüşümlerini kurarız. $\mathfrak{N}$ zincirin birleşimi olsun. @thm:mstr-elementary-chain gereğince her $m$ için $\mathfrak{N}_m \preccurlyeq \mathfrak{N}$ olur. Demek ki $N_m$'nin alt kümeleri arasındaki bir dönüşüm, ancak ve ancak $\mathfrak{N}$'den $\mathfrak{N}$'ye kısmi elemanterse $\mathfrak{N}_m$'den $\mathfrak{N}_m$'ye kısmi elemanterdir. $f_m$'nin tanım kümesini ve görüntüsünü $N_m$ içinde tutarız.

$m$ çift sayı olsun. $\mathfrak{N}_m$'den $\mathfrak{N}_m$'ye $f_m$ dönüşümüne uygulanan @thm:mstr-extend-map gereğince bir $\mathfrak{N}_{m+1} \succcurlyeq \mathfrak{N}_m$ ve $f_m$'yi genişleten bir $g \colon \mathfrak{N}_m \to \mathfrak{N}_{m+1}$ elemanter gömmesi vardır. $f_{m+1} = g$ olsun. Tanım kümesi bütün $N_m$'dir. Tek sayı olan $m$ için aynısını $f_m$ yerine $f_m^{-1}$ ile yapın ve $f_{m+1}$ gömmenin tersi olsun; görüntüsü bütün $N_m$'dir.

$\sigma = \bigcup_m f_m$ olsun. $f_m$'ler bir zincir oluşturduğundan bu bir dönüşümdür. Tanım kümesi çift sayı olan her $m$ için $N_m$'yi, görüntüsü tek sayı olan her $m$ için $N_m$'yi içerir. Demek ki $\sigma$, $N$'yi $N$ üzerine götürür. $N$'nin her sonlu sıralısı bir $f_m$'nin tanım kümesi içindedir, dolayısıyla $\sigma$ kısmi elemanterdir. $N$'den $N$ üzerine bir kısmi elemanter dönüşüm bir otomorfizmadır. $\sigma$, $f$'yi genişletir.

*3'ten 1'e.* Bir otomorfizma formüllerin doğruluğunu korur. Demek ki $A$ içindeki $c$ için $\mathfrak{N} \models \psi(a, c)$, ancak ve ancak $\mathfrak{N} \models \psi(b, c)$ ise geçerlidir. Dolayısıyla $\operatorname{tp}^{\mathfrak{N}}(a/A) = \operatorname{tp}^{\mathfrak{N}}(b/A)$ olur ve @rem:mtyp-extension-types gereğince aynısı $\mathfrak{M}$ içinde geçerlidir.
:::

$\mathbb{C}$ cisminde $\sqrt{2}$ ile $-\sqrt{2}$ sayılarının $\emptyset$ üzerindeki tipleri, aşağıdaki @prop:mtyp-prime-ideals gereğince aynıdır. Demek ki $\mathbb{C}$'nin bir elemanter genişlemesinin en az bir otomorfizması $\sqrt{2}$'yi $-\sqrt{2}$'ye götürür.

## Sonsuz kümeler ve vektör uzayları

::: example ex:mtyp-sets-spaces (İki ana örnekte tipler)
*Sonsuz bir küme.* $\mathfrak{M} \models T_\infty$ ve $A \subseteq M$ olsun. @thm:qelm-examples gereğince $A$ üzerinde $x$ değişkenindeki her formül $\mathfrak{M}$ içinde, $a \in A$ için $x = a$ formüllerinin, $x = x$'in ve $A$ üzerindeki cümlelerin bir Boole bileşimine denktir. Bir tam tip $x = a$ formülünü en çok bir $a$ için içerir. $x = a$'yı içeriyorsa $\operatorname{tp}(a/A)$'dır. Aksi hâlde bütün $a \in A$ için $x \neq a$'yı içerir ve bu her Boole bileşimine karar verir. Demek ki $S_1(A)$, $A$'nın elemanlarının tiplerinden ve bir tane daha $p_A$ tipinden, yani yeni bir elemanın tipinden oluşur. $M$ sonsuz olduğundan $p_A$'nın her sonlu parçasının bir çözümü vardır.

*Bir vektör uzayı.* $\mathfrak{M} \models T_K$ ve $A \subseteq M$ olsun. $A$ üzerinde $x$ değişkenindeki bir atomik formül, $\lambda \in K$ ve $v$, $A$'nın elemanlarının bir doğrusal birleşimi olmak üzere, $\lambda x + v = 0$ der. $\lambda \neq 0$ için $x = -\lambda^{-1} v$ der. @thm:qelm-examples gereğince aynı akıl yürütme şunu verir: $S_1(A)$, $\langle A \rangle$ gereninin elemanlarının tiplerinden ve her $v \in \langle A \rangle$ için $x \neq v$ diyen bir tane daha $q_A$ tipinden oluşur. $q_A$'yı gerçekleyen bir eleman, $\langle A \rangle$ dışında bir vektördür.
:::

## Yoğun bir sıralamada kesimler

$A$ doğrusal sıralı bir küme olsun. $A$'nın bir *kesimi*, $L \cup U = A$ ve $L \cap U = \emptyset$ olan ve $L$'nin her elemanı $U$'nun her elemanının altında bulunan bir $(L, U)$ küme ikilisidir.

::: proposition prop:mtyp-cuts (Yoğun bir sıralamada tipler kesimlerdir)
$\mathfrak{M}$ uç noktasız bir yoğun doğrusal sıralama ve $A \subseteq M$ olsun. $A$'nın bir $(L, U)$ kesimi için şöyle olsun:
$$ \Sigma_{L, U}(x) = \{a < x : a \in L\} \cup \{x < a : a \in U\} . $$
O zaman $\Sigma_{L, U}$, tam olarak bir $p_{L, U} \in S_1(A)$ tam tipinin içindedir. $S_1(A)$ kümesi, $a \in A$ için $\operatorname{tp}(a/A)$ tiplerinden ve $A$'nın kesimleri için $p_{L, U}$ tiplerinden oluşur ve bütün bu tipler birbirinden farklıdır.
:::

::: proof
*$\Sigma_{L, U}$ bir kısmi tiptir.* Sonlu bir parça, sonlu sayıda $a \in L$ ve $a' \in U$ adı içerir. İki tür de geçiyorsa böyle $a$'ların en büyüğünü ve böyle $a'$'lerin en küçüğünü alın. O zaman $a < a'$ olur ve $\mathfrak{M}$ yoğun olduğundan aralarında bir eleman vardır. Bir tür eksikse $\mathfrak{M}$'nin uç noktası olmadığını, ikisi de eksikse $M \neq \emptyset$ olduğunu kullanın.

*Onu en çok bir tam tip içerir.* @thm:dfn-dlo-qe gereğince $A$ üzerindeki her $\varphi(x)$ formülü $\mathfrak{M}$ içinde, $A$ üzerinde niceleyicisiz bir $\theta(x)$ formülüne denktir. $\theta$'nın atomik parçaları $A$ üzerindeki cümleler, $x = x$ ve $x < x$ formülleri ve $a \in A$ için $x = a$, $x < a$ ve $a < x$ formülleridir. Bunların her birinin doğruluk değerini $\Sigma_{L, U}$ ve sıralama aksiyomları belirler. Örneğin $x < a$, $a \in U$ için doğru, $a \in L$ için yanlıştır; $x = a$ ise her zaman yanlıştır. Demek ki $\Sigma_{L, U}$'yu içeren herhangi iki tam tip aynı $\theta$'ları, dolayısıyla aynı $\varphi$'leri içerir.

*En az bir tane.* @prop:mtyp-realize önermesinden sonra gösterildiği gibi, her kısmi tip bir tam tipin içindedir.

*Başka tip yoktur.* $p \in S_1(A)$ olsun. $x = a$ en az bir $a \in A$ için $p$ içindeyse $p = \operatorname{tp}(a/A)$ olur. Aksi hâlde $L = \{a \in A : a < x \in p\}$ ve $U = \{a \in A : x < a \in p\}$ olsun. Her $a$ için $x = a$, $a < x$ ve $x < a$'dan tam olarak biri $p$ içindedir, dolayısıyla $L \cup U = A$ ve $L \cap U = \emptyset$ olur. $a \in L$ ve $a' \in U$ ise $a < x < a'$'nün $\mathfrak{M}$ içinde bir çözümü vardır, dolayısıyla $a < a'$ olur. Demek ki $(L, U)$ bir kesimdir ve $p \supseteq \Sigma_{L, U}$ olur.

*Bunlar farklıdır.* Farklı kesimler, biri için $L$'nin, öbürü için $U$'nun içinde olan en az bir $a$'da ayrılır. $\operatorname{tp}(a/A)$ tipi $x = a$'yı içerir, hiçbir $p_{L, U}$ ise içermez.
:::

::: example ex:mtyp-dlo-types (Rasyonel sayılar üzerindeki bütün tipler)
$\mathfrak{M} = (\mathbb{Q}, <)$ ve $A = \mathbb{Q}$ olsun. $\mathbb{Q}$'nun $(L, U)$ kesimlerini sınıflandırırız.

1. $L = \emptyset$ ya da $L = \mathbb{Q}$. Bunlar, bütün rasyonel sayıların altında ya da hepsinin üstünde olan bir elemanın $-\infty$ ve $+\infty$ tiplerini verir.
2. $L$'nin bir en büyük $q$ elemanı vardır; o zaman $U$'nun en küçük elemanı yoktur, çünkü ikisinin arasında bir rasyonel sayı bulunur. O zaman $L = \{s : s \leq q\}$ olur ve $q^+$ tipi, $q$'nun üstünde ve $q$'dan büyük her rasyonel sayının altında olan bir eleman ister.
3. $U$'nun bir en küçük $q$ elemanı vardır. Bu, $q$'nun altında ve $q$'dan küçük her rasyonel sayının üstünde olan bir elemanın $q^-$ tipini verir.
4. $L$ ve $U$ boş değildir, $L$'nin en büyük, $U$'nun da en küçük elemanı yoktur. $r$, $L$'nin $\mathbb{R}$ içindeki en küçük üst sınırı olsun. $r$ rasyonel olsaydı $L$'nin en büyük ya da $U$'nun en küçük elemanı olurdu. Demek ki $r$ irrasyoneldir ve $L = \{s \in \mathbb{Q} : s < r\}$ olur. Bu, her $r$ irrasyonel sayısı için bir tip verir.

Kısım 7.1'deki $\Sigma$ kümesi, 4. durumun $r = \sqrt{2}$ olan tipinin içindedir. $\Sigma_0$ kümesi, 2. durumun $q = 0$ olan kesimi için $\Sigma_{L, U}$'dur, dolayısıyla $0^+$ tipinin içindedir. Gerçek doğru tam olarak 4. durumun tiplerini ve $\operatorname{tp}(q/\mathbb{Q})$ tiplerini gerçekler.
:::

@fig:mtyp-cuts dört kesim türünü gösterir.

::: figure fig:mtyp-cuts {fig=f8-mtyp-cuts width=0.9}
Yoğun bir sıralamada $\mathbb{Q}$ üzerinde gerçeklenmeyen tiplerin türleri, rasyonel doğrunun kesimleri olarak. Dolu nokta alttaki $L$ kümesine, boş nokta üstteki $U$ kümesine ait bir elemandır. Resim gerçeklenen tipleri göstermez ve yalnızca birkaç rasyonel nokta gösterir.
:::

## Cebirsel kapalı bir cisimde asal idealler

Cebirsel kapalı bir cisimde tipler asal ideallerdir. $f \in k[x]$ olan bir $f(x) = 0$ formülü, sabitleri $k$'den olan iki terim arasında bir denklemdir. Polinomu aynı olan iki terim, cisim kuralları farkıyla, aynı formülü verir; bu yüzden $f(x) = 0$ formülünden söz edebiliriz.

::: proposition prop:mtyp-prime-ideals (Cebirsel kapalı bir cisimde tipler)
$\mathfrak{M}$ cebirsel kapalı bir cisim, $k$ onun bir alt cismi, $n \geq 1$ ve $x = (x_1, \dots, x_n)$ olsun. $p \in S_n(k)$ için şöyle olsun:
$$ I_p = \{f \in k[x] : (f(x) = 0) \in p\} . $$
O zaman $p \mapsto I_p$, $S_n(k)$'den $k[x]$'in asal ideallerinin kümesi üzerine birebir ve örten bir dönüşümdür.
:::

::: proof
*$I_p$ bir asal idealdir.* @prop:mtyp-realize gereğince $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesindeki bir $b$, $p$'yi gerçekler. O zaman $I_p$, $k[x] \to N$, $f \mapsto f(b)$ homomorfizmasının çekirdeğidir. Görüntüsü bir cismin alt halkasıdır, dolayısıyla bir tamlık bölgesidir ve @thm:rquo-prime-maximal gereğince $I_p$ asaldır.

*Dönüşüm birebirdir.* @thm:acfm-elimination gereğince $k$ üzerindeki her $\varphi(x)$ formülü $\mathfrak{M}$ içinde, $k$ üzerinde niceleyicisiz bir $\theta(x)$ formülüne denktir. Bir $t_1 = t_2$ atomik formülü, $f = t_1 - t_2$ olmak üzere, $f(x) = 0$ ile aynıdır. Demek ki $\theta$, $f(x) = 0$ formüllerinin bir Boole bileşimidir ve bunların hangilerinin $p$ içinde olduğuna $I_p$ karar verir. Demek ki $I_p = I_q$ ise $p = q$ olur.

*Dönüşüm örtendir.* $P$, $k[x]$'in bir asal ideali olsun. $D = k[x]/P$ halkası bir tamlık bölgesidir (@thm:rquo-prime-maximal). $F$ onun kesirler cismi (@thm:idom-fraction-field), $\mathfrak{N}$ de $F$'nin bir cebirsel kapanışı (@thm:aclo-existence) olsun. $c \mapsto c + P$ dönüşümü $k$'yi $\mathfrak{N}$ içine gömer, çünkü $P$, $0$'dan başka sabit içermez. $k$'yi görüntüsüyle özdeşleştiririz. $b = (x_1 + P, \dots, x_n + P)$ olsun. O zaman $f \in k[x]$ için $f(b) = f + P$ olur, dolayısıyla ancak ve ancak $f \in P$ ise $f(b) = 0$ olur. $\mathfrak{M}$ ve $\mathfrak{N}$ cisimleri cebirsel kapalıdır, karakteristikleri $k$'ninkidir ve $k$ ortak bir alt halkadır. O karakteristiğin $\operatorname{ACF}_p$ teorisinde niceleyici eleme vardır (@cor:acfm-complete). Demek ki @prop:qelm-elementary gereğince $\mathfrak{M}$ ve $\mathfrak{N}$ içinde $k$ üzerindeki aynı cümleler doğrudur. Dolayısıyla $q = \operatorname{tp}^{\mathfrak{N}}(b/k)$, $\operatorname{Th}(\mathfrak{M}_k)$ ile tutarlıdır ve @prop:mtyp-realize gereğince $q \in S_n^{\mathfrak{M}}(k)$ olur. İdeali $I_q = P$'dir.
:::

$A \subseteq M$, $k$ alt cismini üretiyorsa $k$'nin her elemanı $A$ üzerinde tanımlanabilir. Demek ki $A$ üzerindeki bir tipin $k$ üzerindeki bir tipe tam olarak bir genişletmesi vardır ve önerme $S_n(A)$'yı da betimler.

::: example ex:mtyp-acf-types (Bir elemanın bir cisim üzerindeki tipleri)
*Cebirsel kapalı bir cisim üzerinde.* $\mathfrak{M} = K$ ve $k = K$ olsun. @cor:ufd-polynomial-field gereğince $K[x]$'in asal idealleri $(0)$ ve $f$ indirgenemez olmak üzere $(f)$ idealleridir. Cebirsel kapalı bir cisim üzerinde indirgenemez polinomların derecesi $1$'dir. Demek ki asal idealler $(0)$ ve $a \in K$ için $(x - a)$ idealleridir. $(x - a)$ ideali $\operatorname{tp}(a/K)$'ye karşılık gelir. $(0)$ ideali bir tane daha tipe karşılık gelir: sıfırdan farklı her $f \in K[x]$ için $f(x) \neq 0$ diyen $p_{\mathrm{gen}}$ *jenerik tipine*. Bu, $K$ üzerinde aşkın olan bir elemanın tipidir. Demek ki $S_1(K)$, $K$ ile fazladan bir noktadan oluşur.

*Rasyonel sayılar üzerinde.* $\mathfrak{M} = \mathbb{C}$ ve $k = \mathbb{Q}$ olsun. $S_1(\mathbb{Q})$'daki tipler, jenerik tip ve her monik indirgenemez $f \in \mathbb{Q}[x]$ için bir tiptir. $f$'nin tipi, $f$'nin her kökünün tipidir. Demek ki $\operatorname{tp}(\sqrt{2}/\mathbb{Q}) = \operatorname{tp}(-\sqrt{2}/\mathbb{Q})$ ve $\operatorname{tp}(i/\mathbb{Q}) = \operatorname{tp}(-i/\mathbb{Q})$ olur. $S_1(\mathbb{Q})$ kümesi sayılabilirdir.
:::

::: example ex:mtyp-plane (İki elemanın cebirsel sayılar üzerindeki tipleri)
$K = \overline{\mathbb{Q}}$, $n = 2$ ve değişkenler $x$ ile $y$ olsun. $p \in S_2(K)$ olsun ve $(b_1, b_2)$, bir $\mathfrak{N}$ elemanter genişlemesinde $p$'yi gerçeklesin. $K(b_1, b_2)$'nin $K$ üzerindeki $d$ aşkınlık derecesi $0$, $1$ ya da $2$'dir (@thm:aclo-degree-invariant).

1. *Bir nokta*, $d = 0$. $N$'nin $K$ üzerinde cebirsel olan bir elemanı $K$ içindedir, çünkü $K$ üzerindeki minimal polinomunun derecesi $1$'dir. Demek ki $(b_1, b_2) \in K^2$ olur, $p$ gerçeklenir ve $I_p = (x - b_1, y - b_2)$ olur.
2. *Bir eğrinin jenerik bir noktası*, $d = 1$. $b_1$'in $K$ üzerinde aşkın olduğunu varsayalım; öbür durum aynıdır. O zaman $b_2$'nin $K(b_1)$ üzerinde bir minimal polinomu vardır. Onu $b_1$ yerine $x$ ile yazın, ortak bir paydayla çarpın ve içeriğe bölün. Bu, $f(b_1, b_2) = 0$ olan ilkel bir $f \in K[x][y]$ verir. $g(b_1, b_2) = 0$ ise $f$, $K(x)[y]$ içinde, dolayısıyla @lem:pring-divides-primitive gereğince $K[x][y]$ içinde de $g$'yi böler. Demek ki $I_p = (f)$ olur ve $I_p$ asal olduğundan $f$ indirgenemezdir.
3. *Düzlemin jenerik bir noktası*, $d = 2$. O zaman $b_1$ ve $b_2$, $K$ üzerinde cebirsel bağımsızdır ve $I_p = (0)$ olur.

Tersine, her indirgenemez $f \in K[x, y]$ için $(f)$ ideali asaldır, çünkü $K[x, y]$ tek türlü çarpanlama bölgesidir (@cor:pring-z-ufd, @prop:ufd-ufd-irreducible-prime). Demek ki $f$ indirgenemez olmak üzere her $f = 0$ eğrisinin tam olarak bir jenerik tipi vardır ve düzlemin de bir tane vardır. $K$'nin bir elemanter genişlemesi olan $\mathbb{C}$'de (@cor:acfm-complete, @prop:qelm-elementary) $(t, t^2)$ ikilisi, $\mathbb{Q}$ üzerinde aşkın her $t$ için, örneğin Liouville sayısı için (@ex:aclo-liouville-constant), $y = x^2$ eğrisinin jenerik tipini gerçekler. Böyle bir $t$, $K$ üzerinde de aşkındır, çünkü $K$, $\mathbb{Q}$ üzerinde cebirseldir. $K$ üzerinde cebirsel bağımsız iki karmaşık sayı düzlemin jenerik tipini gerçekler; böyle sayılar vardır, çünkü $K(t)$ sayılabilirdir, dolayısıyla yalnızca sayılabilir sayıda karmaşık sayı onun üzerinde cebirseldir.
:::

@fig:mtyp-plane üç tip türünü gösterir.

::: figure fig:mtyp-plane {fig=f8-mtyp-plane width=0.7}
Cebirsel kapalı bir cisim üzerinde iki değişkenli tiplerin, gerçek düzlemde çizilmiş üç türü. Bir nokta, gerçeklenen bir tiptir. $y = x^2$ eğrisi bir jenerik tip taşır: eğrinin, başka hiçbir denklemi sağlamayan bir noktasının tipi. Düzlem bir jenerik tip taşır ve bu tip hiçbir eğrinin üzerinde değildir. Resim yalnızca gerçek noktaları çizer ve öbür eğrileri göstermez.
:::

::: check chk:mtyp-types

1. $\mathfrak{M}$ sonsuz bir küme ve $a \neq b$ olmak üzere $A = \{a, b\}$ olsun. $S_1(A)$'nın elemanlarını listeleyin.
2. $(\mathbb{Q}, <)$ içinde $A = \{0, 1\}$ ile $S_1(A)$'nın elemanlarını kesimler olarak listeleyin.
3. $\mathbb{C}$ içinde $\operatorname{tp}(\sqrt[3]{2}/\mathbb{Q})$'ya $\mathbb{Q}[x]$'in hangi asal ideali karşılık gelir? Tipi aynı olan başka iki karmaşık sayı söyleyin.
:::

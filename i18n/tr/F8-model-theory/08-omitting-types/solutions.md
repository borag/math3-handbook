---
title: Çözümler
source: content/F8-model-theory/08-omitting-types/solutions.md
source_hash: "c396f4d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:omty-opening
1. $\varphi(x)$, $x = \bar{3}$ olsun. $T$'nin her modelinde tam olarak bir çözümü vardır. $\bar{2} < \bar{3}$ cümlesi $\mathfrak{N}$ içinde doğrudur, dolayısıyla $T$ içindedir ve $T \models \forall x \, (x = \bar{3} \to \bar{2} < x)$ olur.
2. Sonlu bir $\{x \neq \bar{n} : n \in F\}$ parçasının $\mathfrak{N}$ içinde bir çözümü vardır: sonlu $F$ kümesinin dışında bir sayı. @def:omty-isolated tanımından sonraki açıklama gereğince küme $T$'nin bir kısmi tipidir. Her $n \in \mathbb{N}$, $x \neq \bar{n}$ formülünü sağlamaz, dolayısıyla $\mathfrak{N}$ kümeyi atlar.
3. $\psi(x_1, \dots, x_k)$ herhangi bir formül ve $n_1, \dots, n_k \in \mathbb{N}$ olsun. O zaman $\mathfrak{N} \models \psi(n_1, \dots, n_k)$, ancak ve ancak $\psi(\bar{n}_1, \dots, \bar{n}_k)$ cümlesi $T = \operatorname{Th}(\mathfrak{N})$ içindeyse geçerlidir. $\mathfrak{M} \models T$ ve $T$ tam olduğundan bu, ancak ve ancak $\mathfrak{M} \models \psi(\bar{n}_1^{\mathfrak{M}}, \dots, \bar{n}_k^{\mathfrak{M}})$ ise geçerlidir. Demek ki dönüşüm yalnızca atomik formülleri değil, bütün formülleri korur.
:::

::: answer chk:omty-isolated
1. @thm:dfn-dlo-qe gereğince bir elemanın $\{0\}$ üzerindeki tipini yeri belirler: $x < 0$, $x = 0$ ya da $0 < x$. Demek ki $S_1(\{0\})$'ın üç noktası vardır ve bu üç formülün her biri kendi tipini yalıtır. Aynı biçimde $\{0\}$ üzerindeki her $n$-tipi, $x_1, \dots, x_n$ ile $0$'ın sırasını betimleyen formül yalıtır.
2. Genel olarak çıkmaz. $\mathfrak{M}$'nin üç ayrık parçası olsun: her $n$ için bir $d_n$ adıyla $\mathbb{N}$, sayılabilir sonsuz bir $Y$ kümesi ve birebir ve örten bütün $f : Y \to \mathbb{N}$ dönüşümlerinin kümesi. Dilde her parça için bir yüklem ve $f(y) = k$ için bir bağıntı vardır. $\alpha < \omega_1$ için $c_\alpha$ sabitlerini ekleyin. $T$, içlerindeki sonlu sayıda $c_\alpha$, $Y$'nin farklı elemanlarını adlandırdığında $\mathfrak{M}$ içinde her zaman doğru olan cümlelerin kümesi olsun. $Y$'nin bir permütasyonu $\mathfrak{M}$'nin bir otomorfizmasına genişler, dolayısıyla farklı elemanların seçimi önemli değildir ve $T$ tamdır. $\Sigma(x)$, $x$'in birinci parçada olduğunu ve her $n$ için $x \neq d_n$ olduğunu söylesin. $T$'nin bir modelinde birebir ve örten bir dönüşüm, sayılamaz olan ikinci parçayı birinci parça üzerine götürür. Demek ki her model $\Sigma$'yı gerçekler. $\varphi(x)$'in $\Sigma$'yı yalıttığını varsayalım. O zaman $\exists x \, \varphi \in T$ olur, dolayısıyla $\mathfrak{M}$ içinde, $\varphi$'deki $c_\alpha$'lara $Y$'de farklı değerler verilince, $\varphi$ formülünün birinci parçada bir $n$ çözümü vardır. Ama $\varphi$, $x \neq d_n$'yi gerektirir; bu bir çelişkidir. Demek ki $\Sigma$ yalıtılmış değildir. Kısım 8.3, sayılabilir bir dilde cevabın evet olduğunu ekler: $\Sigma$ yalıtılmış olmasaydı @thm:omty-omitting-types onu atlayan bir model verirdi.
3. $\varphi(x)$'in kümeyi yalıttığını varsayalım. O zaman $T$ tam olduğundan $\exists x \, \varphi \in T$ olur, dolayısıyla en az bir $n$ için $\mathfrak{N} \models \varphi(n)$ olur. $T \models \forall x \, (\varphi \to x \neq \bar{n})$ olduğundan $\mathfrak{N} \models n \neq n$ elde ederiz; bu yanlıştır.
:::

::: answer chk:omty-theorem
1. Tanımı gereğince $M$, $c \in C$ olan $c^{\mathfrak{B}}$ değerlerinin kümesidir. İspatta yapılacak iş, bu kümenin bir alt yapının evreni olduğunu ve alt yapının elemanter olduğunu göstermektir. Bu, $3k + 1$ adımının tanıklarını kullanır.
2. Evet, ikisi de yalıtılmıştır; her birini kendi formüllerinin tümel evetlemesi yalıtır: $T$'nin üç farklı elemanı olan bir modeli vardır. $T$ teorisi @thm:qelm-examples gereğince tamdır, dolayısıyla @prop:omty-isolated-realized gereğince her model iki kümeyi de gerçekler. Hiçbir model onları atlamaz. Gerçekten de her model sonsuzdur.
3. $\Sigma$ yalıtılmış olmasaydı @thm:omty-omitting-types, $T$'nin $\Sigma$'yı atlayan sayılabilir bir modelini verirdi. Bu, varsayımla çelişir.
:::

::: answer chk:omty-prime
1. Teori tamdır (@prop:dfn-dlo-complete). $a$, $\mathbb{Q}$ içinde bir sıralı $n$-li ve $\theta(x)$, $a$'nın sağladığı $x_i < x_j$ ve $x_i = x_j$ formüllerinin tümel evetlemesi olsun. $\psi \in \operatorname{tp}(a)$ olsun. @thm:dfn-dlo-qe gereğince $\psi$, teori modülünde niceleyicisiz bir formüle denktir ve bunun bir sıralıdaki doğruluğu yalnızca bileşenlerin sırasına bağlıdır. Demek ki $\theta$, teori modülünde $\psi$'yi gerektirir ve $\theta$, $\operatorname{tp}(a)$'yı yalıtır. Demek ki $\mathbb{Q}$ sayılabilir ve atomiktir ve @thm:omty-prime-atomic teoreminin 2. maddesi gereğince asaldır.
2. Hayır ve hayır. İki cisim de sayılamazdır, sayılabilir bir dilde bir asal model ise @thm:omty-prime-atomic teoreminin 1. maddesi gereğince sayılabilirdir. Asal modeller $\mathbb{R}_{\mathrm{alg}}$ ve $\overline{\mathbb{Q}}$'dur (@ex:omty-prime-fields).
3. Herhangi bir modele uygulanan @thm:mstr-downward ya da atlanacak hiçbir tip olmadan @thm:omty-omitting-types gereğince sayılabilir bir model vardır. $S_1(T)$'deki hiçbir tip yalıtılmış değildir, dolayısıyla hiçbir model atomik değildir ve hiçbir model asal değildir.
:::

::: answer chk:omty-small
1. $X$, asal sayılardan oluşan bir küme olsun ve $\Sigma_X$, $p \in X$ için $\bar{p}$'nin $x$'i böldüğünü, öbür $p$ asal sayıları için bölmediğini söylesin. $\Sigma_X$'in sonlu bir parçası, $p_1, \dots, p_s \in X$ asal sayılarını ve $X$'in dışındaki bazı asal sayıları adlandırır. $p_1 \cdots p_s$ çarpımı onu $\mathfrak{N}$ içinde sağlar, dolayısıyla $\Sigma_X$ bir kısmi tiptir. $S_1(T)$ içinde bir $q_X \supseteq \Sigma_X$ tam tipi seçin. $q_X$ tipi $X$'i belirler, dolayısıyla $X \mapsto q_X$ birebirdir ve $\lvert S_1(T) \rvert \geq 2^{\aleph_0}$ olur.
2. Sonsuz bir kümenin teorisi $\aleph_0$-kategoriktir: iki sayılabilir sonsuz küme arasında birebir ve örten bir dönüşüm vardır. Demek ki tek sayılabilir model, yani sayılabilir sonsuz bir küme, hem asal hem doygundur.
3. $\mathfrak{K}$ sayılabilir bir model olsun. Bölüm 7 gereğince doygun model evrenseldir, dolayısıyla bir $h \colon \mathfrak{K} \to \mathfrak{M}_{\mathrm{sat}}$ elemanter gömmesi vardır. Her $h(k)$'nin yerine $k$'yi, $\mathfrak{M}_{\mathrm{sat}}$'ın öbür elemanlarının yerine de $K$'nin dışında yeni nesneler koyun. Bu, $\mathfrak{M}_{\mathrm{sat}}$'ın, $\mathfrak{K}$'nin bir elemanter alt yapısı olduğu bir kopyasını verir.
:::

::: answer chk:omty-ryll-nardzewski
1. Teori @exr:mstr-two-classes gereğince tamdır. $\mathfrak{M}$ sayılabilir bir model olsun. $M$'nin, sınıfları sınıflar üzerine götüren birebir ve örten bir dönüşümü bir otomorfizmadır. Demek ki iki sıralı $n$-linin $x_i = x_j$ denklemleri ve $E(x_i, x_j)$ bağıntıları aynıysa bunlar aynı yörüngededir. Böyle sonlu sayıda örüntü vardır ve ifade 5, $\aleph_0$-kategorikliği verir. $2$-tipler $M^2$ üzerindeki üç yörüngedir: $x_1 = x_2$; aynı sınıfta $x_1 \neq x_2$; farklı sınıflarda $x_1, x_2$.
2. $n \in \mathbb{Z}$ için $x = c_n$ formülleri ikişer ikişer farklı $1$-tiplerin içindedir, dolayısıyla $S_1$ sonsuzdur. @thm:dfn-dlo-qe gereğince bir $1$-tipi $x$'in yeri belirler: $c_n$'ye eşit, $c_n$ ile $c_{n+1}$ arasında, bütün $c_n$'lerin üstünde ya da bütün $c_n$'lerin altında. Demek ki $\aleph_0$ tip vardır.
3. $P(k) = k!$ ile $1 \cdot 1 + 7 \cdot 2 + 6 \cdot 6 + 1 \cdot 24 = 75$ elde ederiz.
:::

::: answer chk:omty-number
1. $1$ elemanı ya da bütün $c_i$'lerin üstündeki herhangi bir eleman. Tipi $q(x) = \{c_i < x : i \in \mathbb{N}\}$'yi içerir ve $\mathfrak{M}_a$, $q$'yu atlar.
2. @thm:dfn-dlo-qe gereğince $<$'yi ve sabitleri koruyan bir gömme bütün formülleri korur. $\mathfrak{M}_a$ asaldır, dolayısıyla üçünün de içine gömülür. Doygun bir model evrensel olduğundan $\mathfrak{M}_c$, doygun $\mathfrak{M}_b$ modeli içine gömülür. $\mathfrak{M}_b$, $\mathbb{Q} \setminus \{1\} \subseteq \mathbb{Q}$ içermesiyle $\mathfrak{M}_c$ içine gömülür. Ne $\mathfrak{M}_b$ ne de $\mathfrak{M}_c$, $\mathfrak{M}_a$ içine gömülür: bir elemanter gömme $q$'nun bir gerçeklenişini $q$'nun bir gerçeklenişine götürür.
3. $T_a$, $(\mathfrak{N}, a)$ yapısının teorisidir. $\mathcal{L}(d)$'nin her $\sigma$ cümlesi için yapı $\sigma$'yı ya da $\neg \sigma$'yı sağlar.
:::

::: answer chk:omty-vaught
1. Tekli bağıntılarla $\mathcal{L} = \{P_0, P_1, \dots\}$ ve $T = \emptyset$ olsun. $X \subseteq \mathbb{N}$ için, tek elemanı $b$ olan ve ancak ve ancak $n \in X$ ise $P_n = \{b\}$ olan yapı, $P_n(x)$'i ancak ve ancak $n \in X$ ise içeren bir tipi gerçekler. Bu tipler ikişer ikişer farklıdır, dolayısıyla $\lvert S_1(T) \rvert \geq 2^{\aleph_0}$ olur. Bir tip bir formül kümesi olduğundan eşitlik geçerlidir. $\exists x \, P_0(x)$ cümlesi bazı modellerde doğru, bazılarında yanlıştır, dolayısıyla $T$ tam değildir.
2. Alt sınırda. Bir $p$ tipi, $T$ tam olduğundan ve sonsuz modelleri olduğundan sonsuz olan bir $\mathfrak{N}$ modelinde gerçeklenir. Demek ki sayılabilir elemanter alt yapı $T$'nin sayılabilir sonsuz bir modelidir ve izomorfizma farkıyla $\mathfrak{M}_i$'lerden biridir.
3. Morley'nin teoremi $I(T, \aleph_0) = \aleph_1$'e izin verir. Süreklilik hipotezi geçerli değilse $\aleph_0 < \aleph_1 < 2^{\aleph_0}$ olur ve bu değer Vaught sanısıyla çelişirdi.
:::

::: answer chk:omty-arithmetic
1. Evet, Kısım 8.1'deki özdeşleştirme farkıyla. Doğru aritmetiğin standart olmayan bir $\mathfrak{M}$ modeli, $\mathfrak{N}$'nin görüntüsünü bir elemanter alt yapı olarak içerir; @prop:pa-standard-initial önermesinin 2. maddesi gereğince bir uç genişlemedir ve hastır. Tersine, $\mathfrak{N} \preccurlyeq \mathfrak{N}'$ has olsun. O zaman $\mathfrak{N}'$ doğru aritmetiğin bir modelidir ve her $n$ için $\bar{n}^{\mathfrak{N}'} = n$ olur, dolayısıyla yeni bir eleman standart olmayandır.
2. $a = \bar{n}^{\mathfrak{M}}$ ve $k < n$ için $m_k = \bar{k}^{\mathfrak{M}}$ olsun. @prop:pa-standard-initial önermesinin 2. maddesi gereğince $\forall x \, (x < a \to x = m_0 \vee \dots \vee x = m_{n-1})$ cümlesi $\mathfrak{M}_M$ içinde doğrudur, dolayısıyla $T$ içindedir. Demek ki $\Sigma_a$'nın sonlu $\{x < a, x \neq m_0, \dots, x \neq m_{n-1}\}$ parçasının $T$'nin hiçbir modelinde çözümü yoktur.
3. Evet. @thm:mstr-elementary-chain gereğince $\mathfrak{M}_\alpha \preccurlyeq \mathfrak{M}$ olur ve ispatın son paragrafı, $M_\alpha$'nın bir elemanının altındaki her elemanın $M_\alpha$ içinde olduğunu gösterir.
:::

## Alıştırmalar

::: solution exr:omty-two-names
@prop:omty-ehrenfeucht ispatındaki gibi, @thm:dfn-dlo-qe gereğince $0, 1$ sabitleri olan her formül $T$ modülünde niceleyicisiz bir formüle denktir. Böyle bir formülün $b$'deki doğruluğu yalnızca $b$'nin yerine bağlıdır. Demek ki $S_1(T)$'nin $x < 0$, $x = 0$, $0 < x < 1$, $x = 1$ ve $1 < x$ ile verilen beş tipi vardır ve bu formüllerin her biri kendi tipini yalıtır. Hepsi $\mathbb{Q}$ içinde gerçeklenir.
:::

::: solution exr:omty-naturals-order
$\delta_0(x)$, $\forall y \, \neg (y < x)$ ve $\delta_{n+1}(x)$, $\exists y \, (\delta_n(y) \wedge y < x \wedge \neg \exists z \, (y < z \wedge z < x))$ olsun. Tümevarımla, $0$ en küçük elemandır ve $n + 1$, $n$'nin hemen üstündeki tek elemandır.

$a = (a_1, \dots, a_k)$ $\mathbb{N}$ içinde ve $\theta(x) = \bigwedge_i \delta_{a_i}(x_i)$ olsun. O zaman $a$, $\theta$'nın $\mathbb{N}$ içindeki tek çözümüdür. Demek ki her $\psi \in \operatorname{tp}(a)$ için $\forall x \, (\theta \to \psi)$ cümlesi $\mathbb{N}$ içinde doğrudur ve $T$ içindedir. Ayrıca $\exists x \, \theta \in T$ olur. Demek ki $\theta$, $\operatorname{tp}(a)$'yı yalıtır ve $\mathbb{N}$ sayılabilir ve atomiktir, dolayısıyla @thm:omty-prime-atomic teoreminin 2. maddesi gereğince asaldır. $n \neq m$ için $\delta_n$ ile $\delta_m$'nin ortak çözümü olmadığından $0, 1, 2, \dots$ sayılarının tipleri ikişer ikişer farklıdır. Demek ki $S_1(T)$ sonsuzdur.
:::

::: solution exr:omty-three-points
Teori tamdır ve onda niceleyici eleme vardır (@thm:qelm-examples). Atomik formüller yalnızca denklemlerdir, dolayısıyla bir sıralı üçlünün tipini örüntüsü belirler. Beş tip şunlarla verilir: $x_1 = x_2 = x_3$; $x_1 = x_2 \neq x_3$; $x_1 = x_3 \neq x_2$; $x_2 = x_3 \neq x_1$; ve üç farklı eleman. Bir örüntünün denklemlerinin ve “eşit değildir” koşullarının tümel evetlemesi onun tipini yalıtır ve sonsuz bir küme beşini de gerçekler.
:::

::: solution exr:omty-bell
Kısım 8.6 gereğince, her $k$ için bir parça olduğundan, $B_n$, $\{1, \dots, n\}$'nin bölüntülerinin sayısıdır. $\{1, \dots, n + 1\}$'in bir bölüntüsünde $n + 1$'in sınıfı, bir $k$ için, $n - k$ başka yer içerir. Bunlar $\binom{n}{n-k} = \binom{n}{k}$ yolla seçilebilir ve öbür $k$ yer $B_k$ yolla bölünür. Bu, formülü verir. O zaman $B_1 = 1$, $B_2 = 2$, $B_3 = 1 + 2 + 2 = 5$, $B_4 = 1 + 3 + 6 + 5 = 15$ ve $B_5 = 1 + 4 + 12 + 20 + 15 = 52$ olur.
:::

::: solution exr:omty-finite-acl
$A$'yı, $k = 0$'a da izin vererek, $a = (a_1, \dots, a_k)$ olarak listeleyin. $b \in \operatorname{acl}(A)$ olsun; $\varphi(a, y)$, sonlu sayıda çözümü olan ve bunların arasında $b$ bulunan bir formül olsun. $p = \operatorname{tp}(a, b) \in S_{k+1}(T)$ olsun. $\operatorname{tp}(a, b') = p$ ise $\varphi(x, y) \in p$, $\mathfrak{M} \models \varphi(a, b')$ verir. Demek ki bu $b'$'lerin kümesi sonludur.

Dolayısıyla $\operatorname{acl}(A)$, $S_{k+1}(T)$'deki her tip için bir tane olmak üzere, sonlu kümelerin bir birleşiminin içindedir. @thm:omty-ryll-nardzewski gereğince bu uzay sonludur, dolayısıyla $\operatorname{acl}(A)$ sonludur. $(\mathbb{Z}, S)$ içinde $\operatorname{acl}(\{0\}) = \mathbb{Z}$ olur (@ex:mstr-closure-z). Teorisi tamdır ve sonsuz modelleri vardır, dolayısıyla $\aleph_0$-kategorik değildir.
:::

::: solution exr:omty-colors
1. $f$, tanım kümesi $D$ olan böyle bir dönüşüm olsun ve $a \in A \setminus D$'nin rengi $U_j$ olsun. $a$ noktası $D$'nin altındadır, $D$ içindeki iki $d < d'$ komşusunun arasındadır ya da $D$'nin üstündedir. Ortadaki durumda $f(d)$ ile $f(d')$ arasında bir $b \in U_j$ seçin. $a$, $D$'nin altındaysa, $B$'nin uç noktası olmadığından var olan bir $e < \min f[D]$, sonra $e$ ile $\min f[D]$ arasında bir $b \in U_j$ seçin. Öbür durumlar benzerdir ve $D = \emptyset$ ise herhangi bir $b \in U_j$ işe yarar. O zaman $f \cup \{(a, b)\}$ sıralamayı ve renkleri korur. Geri adım $f^{-1}$ ile aynıdır. $A$'yı ve $B$'yi listeleyin ve sırayla $A$'nın ve $B$'nin ilk eksik elemanına genişletin. Birleşim, renkleri koruyan bir izomorfizmadır.
2. $j = 0, \dots, r - 1$ için $U_{j+1}$, en sade biçimde $u/v$, $v > 0$, olarak yazılan ve $v$'deki $2$'nin üssü olan $t$, $t \equiv j \pmod r$ koşulunu sağlayan rasyonel sayıların kümesi olsun. Bu kümeler $\mathbb{Q}$'yu ayrık parçalara ayırır. $x < y$ ve $j$ verilsin. $t \equiv j \pmod r$ ve $2^t (y - x) > 2$ olan bir $t \geq 1$ seçin. $(2^t x, 2^t y)$ aralığı tek sayı olan bir $u$ tam sayısı içerir ve $u/2^t \in U_{j+1}$, $x$ ile $y$ arasındadır. Demek ki $T_r$'nin sayılabilir bir modeli vardır. Modelleri sonsuzdur, madde 1 gereğince iki sayılabilir model izomorftur ve @thm:mstr-vaught gereğince $T_r$ tamdır.
3. $\mathfrak{M}$ sayılabilir olsun. İki sıralı $n$-linin örüntüsü, farklı bileşenlerinin sırası ve renkleri aynıysa, madde 1 gereğince $a_i \mapsto b_i$ bir otomorfizmaya genişler. Otomorfizmalar bu verileri korur, dolayısıyla yörüngeler onlarla eşleşir. $k$ sınıflı bir örüntü, $k$ farklı bileşenin bir sırası ve $k$ renk $S(n, k) \cdot k! \cdot r^k$ yolla seçilebilir ve yoğunluk gereğince her seçim ortaya çıkar. @thm:omty-ryll-nardzewski teoreminden sonraki açıklama gereğince yörüngelerin sayısı $\lvert S_n(T_r) \rvert$'dir. $r = 2$ için $\lvert S_1 \rvert = 2$ ve $\lvert S_2 \rvert = 2 + 8 = 10$ elde ederiz.
:::

::: solution exr:omty-groups
1. $G$'nin teorisi tamdır, dili sayılabilirdir ve sonsuz modelleri vardır. Demek ki @thm:omty-ryll-nardzewski gereğince her $n$ için $S_n$ sonludur. Bir $a$ elemanının mertebesi, ancak ve ancak $\operatorname{tp}(a)$, $x^m = 1$'i ve $0 < j < m$ için $x^j \neq 1$'i içeriyorsa $m$'dir. Mertebesi sonsuz olan bir $a$ bulunduğunu varsayalım. O zaman $k \geq 1$ olan $a^k$ elemanları ikişer ikişer farklıdır. Demek ki $\operatorname{tp}(a, a^k) \in S_2$ tipleri ikişer ikişer farklıdır: $\operatorname{tp}(a, a^k)$, $y = x^k$'yi içerir ve $j \neq k$ için $\operatorname{tp}(a, a^j)$, $y \neq x^k$'yi içerir. Bu bir çelişkidir. Demek ki her mertebe sonludur ve onu sonlu sayıda $1$-tipten biri belirler. Dolayısıyla mertebeler sınırlıdır.
2. $K$, teorisi $\aleph_0$-kategorik olan sonsuz bir cisim olsun. Madde 1'in akıl yürütmesi yalnızca çarpmayı kullanır, dolayısıyla $K$'nin sıfırdan farklı elemanlarına uygulanır. Bunların mertebeleri sonludur ve ortak bir $e$ katları vardır. O zaman sıfırdan farklı her eleman $x^e - 1$'in bir köküdür ve bunun bir cisimde en çok $e$ kökü vardır. Bu, $K$'nin sonsuz olmasıyla çelişir.
:::

::: solution exr:omty-integer-names
*Tamlık.* $T_m$, $c_{-m}, \dots, c_m$ sabitleriyle teori olsun. Sayılabilir bir modelde bunlar sıralamayı $2m + 2$ açık aralığa böler ve her biri sayılabilir bir uç noktasız yoğun sıralamadır. @thm:dfn-cantor gereğince iki sayılabilir model parça parça izomorftur, dolayısıyla $T_m$ @thm:mstr-vaught gereğince tamdır. Her cümle bir $T_m \subseteq T$'nin dilindedir.

*Dokuz model.* $\mathfrak{M}$ sayılabilir, $U$ bütün $c_i$'lerin üstündeki elemanların kümesi ve $D$ bütün $c_i$'lerin altındaki elemanların kümesi olsun. Öbür her eleman bir $[c_i, c_{i+1})$'in içindedir. @prop:omty-ehrenfeucht önermesindeki gibi, $U$ boştur, boş değildir ve en küçük elemanı yoktur ya da bir en küçük elemanı vardır. Aynı biçimde $D$ boştur, boş değildir ve en büyük elemanı yoktur ya da bir en büyük elemanı vardır. Boş olmayan her durumda $U$'nun ya da $D$'nin uç noktası dışındaki kısmı sayılabilir bir uç noktasız yoğun sıralamadır. Aynı durum ikilisindeki iki model parça parça izomorftur ve bir izomorfizma durum ikilisini korur.

Dokuz ikilinin hepsi ortaya çıkar. $i \geq 1$ için $c_i = i$ ya da $2$ noktası çıkarılmış olarak $c_i = 2 - 2^{-i}$ ya da $c_i = 2 - 2^{-i}$ olsun. $i \geq 0$ için $c_{-i} = -i$ ya da $-2$ noktası çıkarılmış olarak $c_{-i} = -2 + 2^{-i}$ ya da $c_{-i} = -2 + 2^{-i}$ olsun. Evren, çıkarılan noktalar dışında $\mathbb{Q}$'dur. $c_0 \leq 0 < 1 \leq c_1$ olduğundan sabitler artar. Demek ki $I(T, \aleph_0) = 9$ olur.
:::

::: solution exr:omty-few-models
1. $T$'nin sonlu bir modeli varsa bütün modeller ona izomorftur ve her tip onda gerçeklenir, dolayısıyla her $S_n(T)$ sonludur. Aksi hâlde $I$ sayılabilir olmak üzere $\mathfrak{M}_i$, $i \in I$, sayılabilir modellerin her sınıfından bir model olsun. Bir $p \in S_n(T)$ tipi bir modelde bir $a$ ile gerçeklenir. @thm:mstr-downward gereğince $a$ sıralısı, bir $\mathfrak{M}_i$'ye izomorf olan sayılabilir bir elemanter alt yapının içindedir. Demek ki $S_n(T)$, $\mathfrak{M}_i$'lerde gerçeklenen tiplerin sayılabilir çokluktaki sayılabilir kümelerinin birleşimidir. @thm:crd-union-bound gereğince sayılabilirdir.
2. $T$, $S$'nin birebir ve örten olduğunu ve her $m \geq 1$ için $S^m(x) \neq x$ olduğunu söyler. Bir modelde, $v = S^m(u)$ olan bir $m \in \mathbb{Z}$ varsa $u \sim v$ olsun. Döngü olmadığından, bir $C$ sınıfındaki $u$ için $m \mapsto S^m(u)$ dönüşümü, $\mathbb{Z}$'den $C$ üzerine, $m \mapsto m + 1$'i $S$'ye çeviren birebir ve örten bir dönüşümdür. Demek ki sayılabilir bir model, $1 \leq k \leq \aleph_0$ olmak üzere, $k$ kopyanın birleşimidir. $k$'si aynı olan modeller izomorftur, dolayısıyla $I(T, \aleph_0) \leq \aleph_0$ olur ve madde 1 gereğince $T$ küçüktür.
3. $m < 0$ için $S^m(x)$, $S^{-m}(y) = x$'in $y$ çözümü demek olsun. @cor:omty-no-prime-many ve @thm:omty-small gereğince bir $\mathfrak{M}_{\mathrm{pr}}$ asal modeli ve sayılabilir doygun bir model vardır. $h \colon \mathfrak{M}_{\mathrm{pr}} \to \mathbb{Z}$ elemanter olsun. $u, v$ farklı kopyalarda olsaydı bir $m$ için $h(v) = S^m(h(u))$ olurdu ve elemanterlik $v = S^m(u)$ verirdi. Demek ki $\mathfrak{M}_{\mathrm{pr}} \cong \mathbb{Z}$ olur. Her $n$ için, $x_1, \dots, x_n$'nin farklı kopyalarda olduğunu söyleyen formüllerin, yani $i < j$ ve $m \in \mathbb{Z}$ için $x_j \neq S^m(x_i)$ formüllerinin kümesi bir kısmi tiptir: her sonlu parçayı $\mathbb{Z}$'nin birbirinden uzak noktaları sağlar. Doygun model onu, Bölüm 7'nin tek değişkenden çok değişkene geçen lemması gereğince gerçekler. Demek ki $\aleph_0$ kopyası vardır.
:::

::: solution exr:omty-class-sizes
1. Sayılabilir bir modelde her sonlu sınıf, kendi büyüklüğündeki tek sınıftır ve öbür sınıflar sonsuzdur. $k$ sonsuz sınıfların sayısı olsun. $k$'si aynı olan iki sayılabilir model izomorftur: aynı sonlu büyüklükteki sınıfları eşleştirin, sonsuz sınıfları eşleştirin ve eşleşen sınıflar arasında birebir ve örten dönüşümler seçin. Bir izomorfizma $k$'yi korur.
2. $a_i \mapsto b_i$, $=$ ve $E$'yi koruyorsa ve her $i$ için $a_i$ ile $b_i$'nin sınıflarının büyüklüğü aynıysa ya da ikisinin de en az $m$ elemanı varsa bir $(a, b)$ konumuna iyi deyin. Boş konum iyidir. Bozan, bileşen sayısı $m$'den az olan iyi bir konumda $c \in A$ oynasın; $c \in B$ durumu aynıdır.

    - $c = a_l$ ise $b_l$ ile cevap verin.
    - $c \in [a_i]$ yeniyse yeni bir $d \in [b_i]$ ile cevap verin. Böyle bir $d$ vardır: iki sınıfın sonlu büyüklüğü aynıysa dönüşüm seçilmiş elemanlarını eşleştirir ve $[a_i]$'de boşta olan $c$ elemanı vardır; ikisi de büyükse seçilmiş eleman sayısı $m$'den azdır.
    - $c$'nin sınıfının büyüklüğü $s < m$ ise ve sınıf hiçbir $a_i$'yi içermiyorsa $B$'deki $s$ büyüklüğündeki sınıfın bir elemanıyla cevap verin. O sınıf hiçbir $b_l$'yi içermez, çünkü aksi hâlde $[a_l]$'nin büyüklüğü $s$ olurdu ve $[a_l]$, $c$'nin sınıfı olurdu.
    - $c$'nin sınıfının büyüklüğü en az $m$ ise ve sınıf hiçbir $a_i$'yi içermiyorsa, büyüklüğü en az $m$ olan ve hiçbir $b_l$'yi içermeyen bir sınıfın bir elemanıyla cevap verin. Böyle sonsuz sayıda sınıf vardır.

    Her cevap konumu iyi tutar. Demek ki $m$ turlu oyunu Kopyalayan kazanır. @thm:dfn-ef teoreminin 1. maddesi gereğince bütün $\mathfrak{M}_j$'lerde aynı cümleler doğrudur. $T$'nin her modeli sonsuzdur ve sayılabilir bir elemanter alt yapısı vardır (@thm:mstr-downward). Madde 1 gereğince bu alt yapı bir $\mathfrak{M}_k$'ye izomorftur, dolayısıyla model $\mathfrak{M}_0$'ın cümlelerini sağlar. Demek ki $T$ tamdır ve madde 1 gereğince $I(T, \aleph_0) = \aleph_0$ olur.
3. $a$, $\mathfrak{M}_0$ içinde bir sıralı olsun; $\theta(x)$, $a$'nın denklemlerini ve $E$ bağıntılarını versin ve $x_i$'nin sınıfının tam olarak $\lvert [a_i] \rvert$ elemanı olduğunu söylesin. $\theta$'nın $\mathfrak{M}_0$ içindeki bir çözümü $a$ ile aynı sonlu sınıfların içindedir, dolayısıyla bu sınıfların içinde birebir ve örten bir dönüşüm $a$'yı ona götürür. Bu dönüşüm bir otomorfizmadır. Demek ki her $\psi \in \operatorname{tp}(a)$ için $\mathfrak{M}_0 \models \forall x \, (\theta \to \psi)$ olur ve bu cümle tam $T$ teorisinin içindedir. Dolayısıyla $\mathfrak{M}_0$ atomiktir ve @thm:omty-prime-atomic gereğince asaldır. @exr:omty-few-models gereğince $T$ küçüktür, dolayısıyla sayılabilir doygun modeli vardır (@thm:omty-small). Bu model her $n$ için, sınıfının büyüklüğü hiçbir sonlu sayı olmayan, farklı sınıflardaki $n$ elemanın kısmi tipini gerçekler. Demek ki $\aleph_0$ sonsuz sınıfı vardır ve $\mathfrak{M}_{\aleph_0}$'dır.
:::

::: solution exr:omty-real-field
1. $p_\infty$'un her sonlu parçasını büyük bir gerçek sayı sağlar, dolayısıyla $p_\infty$ bir kısmi tiptir. Her gerçek sayı en az bir doğal sayının altındadır, dolayısıyla $\mathbb{R}$, $p_\infty$'u atlar. $T$ tam ve $\mathbb{R} \models T$ olduğundan @prop:omty-isolated-realized, $p_\infty$'un yalıtılmış olmadığını gösterir.
2. $b$, $p_\infty$'u gerçekliyorsa $b > 0$ olur ve $\bar{n} < b$ olduğundan $\varepsilon = 1/b$ için $\varepsilon > 0$ ve $\bar{n} \varepsilon < 1$ olur. Tersine, $\varepsilon > 0$ ve bütün $n \geq 1$ için $\bar{n} \varepsilon < 1$ ise bütün $n$ için $1/\varepsilon > \bar{n}$ olur.
3. $K$, $\aleph_0$-doygun bir gerçek kapalı cisim olsun. $T$ tam olduğundan $p_\infty$'un her sonlu parçasının $K$ içinde bir çözümü vardır, dolayısıyla $p_\infty$, $K$ içinde $\emptyset$ üzerinde bir kısmi tiptir. @lem:mtyp-one-variable lemmasının 2. maddesi gereğince $K$ onu gerçekler.
:::

::: solution exr:omty-singletons
1. $T$'nin bir modelinin en az $\aleph_1$ elemanı vardır: $c_\alpha$'ların değerleri. $P_n$ kümelerinin hepsinin birlikte en çok $\aleph_0$ elemanı vardır. Demek ki en az bir eleman hiçbir $P_n$'nin içinde değildir ve $\Sigma$'yı gerçekler. $\varphi(x)$'in $T$'nin bir $\mathfrak{K}$ modelinde bir $b$ çözümü olsun. $b \in P_m$ ise $\varphi$, $\neg P_m(x)$'i gerektirmez. Aksi hâlde $P_N$, $\varphi$'de geçmeyecek biçimde bir $N$ seçin ve $P_N$'yi $\{b\}$ olarak değiştirin. Sonuç, $\varphi(b)$ ile $P_N(b)$'nin doğru olduğu, $T$'nin bir modelidir. Demek ki $\varphi$, $\neg P_N(x)$'i gerektirmez ve $\varphi$, $\Sigma$'yı yalıtmaz.
2. $T_0$, her $P_n$'nin en çok bir elemanı olduğunu söyler. $P_n = \{n\}$ ile $\mathbb{N}$ yapısı $\Sigma$'yı atlayan sayılabilir bir modeldir. $T_0$'ın $\Sigma$'yı atlayan her modeli $P_n$'lerin birleşimidir, dolayısıyla sayılabilirdir. Sabitlerin $\aleph_1$ farklı değerini içeremez.
:::

::: solution exr:omty-binary-space
1. $a$'nın örüntüsünün sınıfları $C_1, \dots, C_k$ ve $b_l$, $C_l$ üzerindeki ortak değer olsun. O zaman $\sum_i \lambda_i a_i = \sum_l \big( \sum_{i \in C_l} \lambda_i \big) b_l$ olur. Demek ki $\lambda \in W_a$, ancak ve ancak sınıflar üzerindeki toplamların vektörü $W_b$ içindeyse geçerlidir. Dolayısıyla örüntü ile $W_b$, $W_a$'yı, böylece Kısım 8.6 gereğince $\operatorname{tp}(a)$'yı belirler. $e_i - e_j \in W_b$ ise $b_i = b_j$ olur; bu yanlıştır.
2. $P(1) = 2$: $\mathbb{F}_2$'nin iki alt uzayı da. $\mathbb{F}_2^2$ içinde $e_1 - e_2$ vektörü $(1, 1)$'dir, dolayısıyla $P(2) = 3$ olur: $\{0\}$, $\langle e_1 \rangle$ ve $\langle e_2 \rangle$. $\mathbb{F}_2^3$ içinde yasak vektörler $110$, $101$ ve $011$'dir. İyi uzaylar $\{0\}$ ile $100$, $010$, $001$ ve $111$'in doğrularıdır. Bir düzlem, bir $f \neq 0$'ın çekirdeğidir ve üç vektörü yalnızca $f$ her birinde $1$ ise içermez. Ama toplamları $0$'dır ve $1 + 1 + 1 = 1$ olur, dolayısıyla hiçbir düzlem iyi değildir. Demek ki $P(3) = 5$ olur. Toplamlar $2$, $2 + 3 = 5$ ve $2 + 3 \cdot 3 + 5 = 16$'dır. $\mathbb{F}_2^3$'ün bütün alt uzayları: $7$ doğru ve sıfırdan farklı doğrusal formların $7$ çekirdeği olduğundan $1 + 7 + 7 + 1 = 16$.
:::

::: solution exr:omty-between
1. Artan ya da azalan birebir ve örten dönüşümler $B$'yi korur. Tersine $f$, $B$'yi korusun. $x \neq y$ için $x < y$ ile $f(x) < f(y)$'nin doğruluğu aynıysa $s(x, y) = +$, değilse $s(x, y) = -$ olsun. $x < y < z$ ise $f(y)$, $f(x)$ ile $f(z)$ arasındadır, dolayısıyla $s(x, y) = s(y, z) = s(x, z)$ olur. $x < y$ ve $u < v$ olsun ve $y$ ile $v$'nin üstünde bir $w$ seçin. Üçlüler $s(x, y) = s(x, w)$, $s(u, v) = s(u, w)$ ve, $x \neq u$ ise $x$, $u$ ve $w$ üçlüsü gereğince, $s(x, w) = s(u, w)$ verir. Demek ki $s$ sabittir ve $f$ artan ya da azalandır.
2. $T$ tamdır ve sonsuz modelleri vardır. Artan birebir ve örten dönüşümler $(\mathbb{Q}, B)$'nin otomorfizmalarıdır. @thm:dfn-dlo-qe ve @thm:omty-ryll-nardzewski teoreminden sonraki açıklama gereğince iki sıralı $n$-li, ancak ve ancak sıra örüntüleri aynıysa $\operatorname{Aut}(\mathbb{Q}, <)$'nin aynı yörüngesindedir. Böyle $F_n$ yörünge vardır. $\operatorname{Aut}(\mathbb{Q}, B)$'nin yörüngeleri bunların birleşimleridir, dolayısıyla sonlu sayıdadır ve @thm:omty-ryll-nardzewski teoreminin 5. ifadesi uygulanır.
3. $\rho(x) = -x$ olsun. Azalan her birebir ve örten dönüşüm, $g$ artan olmak üzere $\rho \circ g$'dir. Demek ki $a$'nın $\operatorname{Aut}(\mathbb{Q}, B)$ altındaki yörüngesi $O \cup \rho(O)$'dur; burada $O$, $a$'nın $\operatorname{Aut}(\mathbb{Q}, <)$ altındaki yörüngesi, $\rho(O)$ ise ters çevrilmiş örüntünün yörüngesidir. Sıralı bir $K_1 < \dots < K_l$ sınıf listesi tersine yalnızca $K_1 = K_l$ ise, yani yalnızca $l = 1$ ise eşittir. Demek ki bir örüntü yerinde kalır, öbür $F_n - 1$ örüntü çiftler oluşturur. Bu, $1 + (F_n - 1)/2 = (F_n + 1)/2$ yörünge ve @thm:omty-ryll-nardzewski teoreminden sonraki açıklama gereğince o kadar tip verir.
:::

::: solution exr:omty-scott
1. $a, b$ $0$-yakın olsun. $0$ ya da $1$ değerinin mutlak değeri $2$'nin altındadır, dolayısıyla iki yanda aynıdır. Şimdi $a_i = a_j$, $\delta(a_i, a_j) = 0$ demektir ve $R(a_i, a_j)$, $\delta(a_i, a_j) = 1$ demektir. Demek ki dönüşüm $=$ ve $R$'yi korur.
2. $\infty$ artı bir sayı $\infty$'a eşit olmak üzere $\delta(a_j, c) = \delta(a_j, a_i) + \delta(a_i, c)$ yazın. Bir $i$ için $\lvert \delta(a_i, c) \rvert < 2^{k+1}$ ise $c' = S^{\delta(a_i, c)}(b_i)$ olsun. Her $j$ için ya $\delta(a_j, a_i) = \delta(b_j, b_i)$ olur ve o zaman $\delta(a_j, c) = \delta(b_j, c')$ olur; ya da ikisinin de mutlak değeri en az $2^{k+2}$'dir ve o zaman yeni değerlerin ikisinin de mutlak değeri en az $2^{k+2} - 2^{k+1} = 2^{k+1}$'dir. Aksi hâlde $c$ her $a_i$'den uzaktır. $N$, $2^{k+1}$ ile bütün sonlu $\lvert \delta(b_1, b_i) \rvert$'lerin toplamından büyük olmak üzere $c' = S^N(b_1)$ seçin; sıralı boşsa herhangi bir $c'$ seçin. O zaman iki yandaki bütün yeni değerlerin mutlak değeri en az $2^{k+1}$'dir. Bir $c \in B$ noktası aynı biçimde ele alınır.
3. Madde 1 ve 2 ile $k$ üzerinde tümevarım gereğince, geriye $k$ tur kalmışken $k$-yakın sıralılardan başlayarak Kopyalayan kazanır. Boş sıralılar her $k$ için $k$-yakındır. @thm:dfn-ef teoreminin 1. maddesi gereğince herhangi iki model her ranktan aynı cümleleri sağlar. Demek ki $T$'nin bütün modellerinin, aralarında $(\mathbb{Z}, R)$'nin de, teorisi aynıdır ve $T$ tamdır.
4. Bir çifti izleyin: $\mathfrak{A}$'nın $\delta = \infty$ olan $u_1, u_2$ noktaları ve $\mathfrak{B}$'nin, $\delta(v_1, v_2) = e$ sonlu, diyelim $e > 0$, olan $v_1, v_2$ noktaları. Bozan $\mathfrak{B}$ içinde $w = S^{\lfloor e/2 \rfloor}(v_1)$ oynar. Kopyalayan $\mathfrak{A}$ içinde bir $w'$ ile cevap verir. Bu nokta $u_1$'den ya da $u_2$'den farklı bir kopyadadır; bu, $\mathfrak{A}$ yanında $\delta = \infty$ ve $\mathfrak{B}$ yanında $\lvert \delta \rvert \leq \lceil e/2 \rceil$ olan yeni bir çift verir. $m$ turdan sonra $\mathfrak{B}$ yanındaki değer en çok $\lceil \lvert d \rvert / 2^m \rceil \leq 1$'dir. O zaman dönüşüm $=$ ya da $R$'yi korumaz, dolayısıyla Kopyalayan kaybeder.
:::

::: solution exr:omty-prime-divisors
1. Sonlu bir parça, $p_1, \dots, p_s \in X$ asal sayılarını ve $X$'in dışındaki bazı asal sayıları adlandırır. $p_1 \cdots p_s$ çarpımı, $s = 0$ ise $1$, onu $\mathfrak{N}$ içinde sağlar.
2. Her $\Sigma_X$ bir modelde, @thm:mstr-downward gereğince de sayılabilir bir modelde gerçeklenir. Bir $b$ elemanı $\Sigma_X$'i yalnızca $b$'yi bölen asal sayıların $X$ kümesi için gerçekler. Demek ki sayılabilir bir model $\Sigma_X$'i sayılabilir çoklukta $X$ için gerçekler ve izomorf modeller aynı $\Sigma_X$'leri gerçekler. Asal sayıların sonsuz kümesinin $2^{\aleph_0}$ tane $X$ alt kümesi vardır ve her $\Sigma_X$, sınıflardan seçilen modellerden birinde gerçeklenir. Sayılabilir çoklukta sınıf olsaydı bütün $X$'lerin kümesi sayılabilir kümelerin sayılabilir bir birleşimi olurdu. Bu, @thm:crd-union-bound gereğince yanlıştır. Demek ki sınıfların $\kappa$ sayısı sonsuzdur ve @thm:crd-hessenberg gereğince $2^{\aleph_0} \leq \kappa \cdot \aleph_0 = \kappa$ olur. $\mathbb{N}$ üzerindeki yapıların sayımı $\kappa \leq 2^{\aleph_0}$ verir.
3. $\mathfrak{N}$ dışında sayılabilir bir model @prop:pa-standard-initial önermesinin 3. maddesi gereğince standart olmayandır. Demek ki sıralaması @thm:pa-order-type gereğince $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$'dir. Bir izomorfizma $+$ ve $\cdot$'yı da korumak zorundadır ve sıralama bunları belirlemez.
4. $n \geq 1$ sayısı $\Sigma_X$'i asal bölenlerinin sonlu $X$ kümesi için, $0$ ise $\Sigma_X$'i bütün asal sayıların kümesi için gerçekler. Demek ki $\mathfrak{N}$, $\Sigma_X$'i ancak ve ancak $X$ sonluysa ya da bütün asal sayıları içeriyorsa gerçekler. Bu durumlarda, $n$ $X$'in çarpımı ya da $n = 0$ olmak üzere, $x = \bar{n}$, $\Sigma_X$'i yalıtır. Öbür $X$'ler için $\Sigma_X$ @prop:omty-isolated-realized gereğince yalıtılmış değildir.
:::

::: solution exr:omty-exactly-n
*Tamlık.* $T_m$, $U_1$ içindeki $c_0 < \dots < c_m$ sabitleriyle birlikte $T_r$ olsun. Sayılabilir bir modelde sabitler sıralamayı $m + 2$ açık aralığa böler. Her aralık $T_r$'nin sayılabilir bir modelidir: boş değildir, uç noktası yoktur ve her renk onun içinde yoğundur. @exr:omty-colors alıştırmasının 1. maddesi gereğince iki modelin aralıkları, renklerle birlikte, birer birer izomorftur. $c_i \mapsto c_i$ ile birlikte bu bir izomorfizma verir, dolayısıyla $T_m$ @thm:mstr-vaught gereğince tamdır. Her cümle sonlu sayıda sabitten söz eder, dolayısıyla $T$ tamdır. Aşağıdaki modeller $T$'nin bir modeli olduğunu gösterir.

*En çok $n$ model.* $\mathfrak{M}$ sayılabilir ve $U$ bütün $c_i$'lerin üstündeki elemanların kümesi olsun. Tam olarak bir durum geçerlidir: $U = \emptyset$; $U \neq \emptyset$ ve en küçük elemanı yoktur; $U$'nun bir en küçük $s$ elemanı vardır ve tek bir $j \leq r$ için $s \in U_j$ olur. Bu $2 + r = n$ durum verir. @prop:omty-ehrenfeucht ispatındaki gibi sabitler $U$'nun dışındaki kısmı, her biri $T_r$'nin bir modeli olan bir aralık dizisine böler. İkinci durumda $U$, üçüncü durumda $U \setminus \{s\}$ da öyledir. Aynı durumdaki iki model, aynı renkten $s \mapsto s'$ ile birlikte, parça parça izomorftur. Bir izomorfizma sabitleri korur, dolayısıyla durumu ve $s$'nin rengini korur.

*$n$ durumun hepsi ortaya çıkar.* @exr:omty-colors alıştırmasının 2. maddesindeki $\mathbb{Q}$ modelini alın. Birinci durum için $c_i \in U_1 \cap (i, i + 1)$ seçin. İkinci durum için, limiti $\sqrt{2}$ olan artan $c_i \in U_1$ seçin. $U_j$ rengi için $s \in U_j$ ve $c_i \in U_1 \cap (s - 2^{-i}, s - 2^{-i-1})$ seçin; böylece $c_i$'lerin en küçük üst sınırı $s$ olur. Demek ki $I(T, \aleph_0) = n$ olur. $n = 3$ için, bütün sıralama olan tek bir renk vardır ve $T$, @prop:omty-ehrenfeucht önermesinin teorisidir.
:::

::: solution exr:omty-triangle-free
1. Bir nokta üzerinde bir, iki nokta üzerinde iki çizge vardır. Üç nokta üzerinde $8$ çizge, üçgen çıkarılınca, $7$ verir. Dört nokta üzerinde $2^6 = 64$ çizge ve olası dört üçgen vardır. Her üçgen $2^3$ çizgenin içindedir, iki üçgenin bir ortak kenarı vardır ve ikisi birlikte $2$ çizgenin içindedir, üç ya da dört üçgen ise bütün kenarları örter. İçerme ve dışlama ilkesi, üçgeni olan $4 \cdot 8 - 6 \cdot 2 + 4 - 1 = 23$ çizge, dolayısıyla üçgensiz $64 - 23 = 41$ çizge verir.
2. `CountTypes(n, TriangleFree)`, $n = 1, \dots, 6$ için $1, 3, 14, 98, 1004, 14967$ verir ve `TestTriangleFree` testi bu değerleri kontrol eder. Elle: $1$; $1 + 2 = 3$; $1 + 3 \cdot 2 + 7 = 14$; $1 + 7 \cdot 2 + 6 \cdot 7 + 41 = 98$. Varsayımlar altında her $S_n(T)$ sonludur ve $T$ tamdır ve sonsuz modelleri vardır. Demek ki $T$ @thm:omty-ryll-nardzewski gereğince $\aleph_0$-kategoriktir.
:::

---
title: Sayılabilir modellerin sayısı
source: content/F8-model-theory/08-omitting-types/07-omty-number.md
source_hash: "ecacfd36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$I(T, \aleph_0)$, $T$'nin sayılabilir sonsuz modellerinin izomorfizma farkıyla sayısı olsun. Kısım 8.6 bunun ne zaman $1$ olduğuna karar verdi. Kısım 8.5, $\aleph_0$ sayılabilir modeli olan $\operatorname{ACF}_0$'ı verdi. Bu kısım tam olarak üç sayılabilir modeli olan bir teori bulur ve hiçbir tam teorinin tam olarak iki sayılabilir modeli olmadığını ispatlar.

## Ehrenfeucht'un örneği

::: proposition prop:omty-ehrenfeucht (Üç sayılabilir model)
$\mathcal{L} = \{<, c_0, c_1, c_2, \dots\}$ olsun ve $T$, uç noktasız yoğun sıralamaların teorisi ile $i \in \mathbb{N}$ için $c_i < c_{i+1}$ cümlelerinden oluşsun. O zaman $T$ tam ve küçüktür ve $I(T, \aleph_0) = 3$ olur. Modeller şunlardır:

1. $\mathfrak{M}_a$: $c_i = i$ olan rasyonel doğru; sabitler onda kofinaldir; asal modeldir;
2. $\mathfrak{M}_b$: $c_i = 1 - 2^{-i}$ olan $\mathbb{Q} \setminus \{1\}$ sıralaması; sabitler onda sınırlıdır ve en küçük üst sınırları yoktur; doygun modeldir;
3. $\mathfrak{M}_c$: $c_i = 1 - 2^{-i}$ olan rasyonel doğru; sabitlerin onda en küçük üst sınırı $1$'dir; ne asaldır ne de doygundur.
:::

::: proof
*Tamlık.* $T_m$, bu sabitlerin bulunduğu dilde, $c_0 < \dots < c_m$ ile birlikte uç noktasız yoğun sıralamaların teorisi olsun. Sayılabilir bir modelde sabitler sıralamayı $m + 2$ açık aralığa böler ve bunların her biri sayılabilir bir uç noktasız yoğun sıralamadır. Cantor teoremi (@thm:dfn-cantor) gereğince iki modelin aralıkları birer birer izomorftur ve izomorfizmalar sabitlerle birlikte birbirine eklenir. Demek ki $T_m$ $\aleph_0$-kategoriktir, sonlu modeli yoktur ve @thm:mstr-vaught gereğince tamdır. $\mathcal{L}$'nin bir cümlesi sonlu sayıda sabitten söz eder, dolayısıyla bir $T_m \subseteq T$ ona karar verir.

*Üç model.* $\mathfrak{M}$ sayılabilir bir model, $L$ en az bir $c_i$'nin altındaki elemanların kümesi ve $U = M \setminus L$ olsun. Üç durumdan tam olarak biri geçerlidir: $U = \emptyset$; $U \neq \emptyset$ ve $U$'nun en küçük elemanı yoktur; $U$'nun bir en küçük $s$ elemanı vardır. Yukarıdaki gibi, $L$'nin sabitler arasındaki parçaları $\mathbb{Q}$'nun kopyalarıdır. İkinci durumda $U$, üçüncü durumda ise $U \setminus \{s\}$ sayılabilir bir uç noktasız yoğun sıralamadır. Cantor teoremi gereğince aynı durumdaki iki model izomorftur. Bir izomorfizma sabitleri korur, dolayısıyla durumu korur. $\mathfrak{M}_a$, $\mathfrak{M}_b$ ve $\mathfrak{M}_c$ modelleri bu üç durumdadır.

*Tipler.* @thm:dfn-dlo-qe gereğince sabitli bir $\varphi(x, c)$ formülü $T$ modülünde niceleyicisiz bir formüle denktir. Demek ki bir $a$ sıralısının tipini, $a_k$'lerin kendi aralarındaki sıraları ve her $a_k$'nin yeri belirler. Her $a_k$ bir $c_i$'ye eşittir, $c_i$ ile $c_{i+1}$ arasındadır, $c_0$'ın altındadır ya da bütün $c_i$'lerin üstündedir. Böyle sayılabilir çoklukta seçim vardır, dolayısıyla $T$ küçüktür. Bütün $a_k$'ler $c_m$'nin altındaysa, $j > m$ için $c_m < c_j$ olduğundan, $c_0, \dots, c_m$'ye göre yerler bütün yerleri verir. Demek ki $\mathfrak{M}_a$ içinde her sıralının tipini bir formül yalıtır ve $\mathfrak{M}_a$ atomiktir, @thm:omty-prime-atomic gereğince de asaldır.

$q(x) = \{c_i < x : i \in \mathbb{N}\}$ tipi $\mathfrak{M}_b$ ve $\mathfrak{M}_c$ içinde gerçeklenir ve $\mathfrak{M}_a$ onu atlar; dolayısıyla yalıtılmış değildir ve $\mathfrak{M}_b, \mathfrak{M}_c$ asal değildir. $\mathfrak{M}_c$ içinde $r(x) = q(x) \cup \{x < 1\}$ kümesi $\{1\}$ üzerinde bir kısmi tiptir, çünkü sonlu parçalarını $c_{m+1}$ sağlar. $\mathfrak{M}_c$ içindeki her $x < 1$ en az bir $c_i$'nin altındadır, dolayısıyla $\mathfrak{M}_c$, $r$'yi atlar ve doygun değildir. Küçük $T$ teorisinin @thm:omty-small gereğince sayılabilir doygun bir modeli vardır, dolayısıyla bu $\mathfrak{M}_b$'dir.
:::

@fig:omty-ehrenfeucht üç modeli çizer.

::: figure fig:omty-ehrenfeucht {fig=f8-omty-ehrenfeucht width=0.9}
Ehrenfeucht'un teorisinin üç sayılabilir modeli. En üst çizgide $c_0 < c_1 < \cdots$ sabitleri bütün sıralama boyunca yükselir. Orta çizgide, üstünde elemanlar olan bir boşluğun altında kalırlar. Alt çizgide en küçük üst sınırları $s$'dir.
:::

## Sayı hiçbir zaman iki değildir

Sıradaki teoremin ispatı, küçük olmayan teoriler için Kısım 8.8'deki @cor:omty-not-small sonucunu kullanır. O sonucun ispatı bu teoremi kullanmaz, dolayısıyla ispatların sırasında bir döngü yoktur.

::: theorem thm:omty-never-two (Vaught: hiçbir zaman tam olarak iki değil)
$\mathcal{L}$ sayılabilir bir dil ve $T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisi olsun. O zaman $I(T, \aleph_0) \neq 2$ olur.
:::

::: proof
$I(T, \aleph_0) = 2$ olduğunu varsayalım. $T$ küçük değilse @cor:omty-not-small gereğince $I(T, \aleph_0) = 2^{\aleph_0}$ olur. Demek ki $T$ küçüktür. @cor:omty-no-prime-many gereğince bir $\mathfrak{M}$ asal modeli, @thm:omty-small gereğince sayılabilir doygun bir $\mathfrak{N}$ modeli vardır. $T$ $\aleph_0$-kategorik olmadığından $\mathfrak{M} \not\cong \mathfrak{N}$ olur, dolayısıyla iki sayılabilir model bunlardır. @thm:omty-ryll-nardzewski gereğince yalıtılmış olmayan bir $p \in S_n(T)$ ve sonsuz bir $S_m(T)$ vardır. Doygun $\mathfrak{N}$ modeli $p$'yi bir $a$ sıralısıyla gerçekler.

$d = (d_1, \dots, d_n)$ yeni sabitler ve $T_a = \operatorname{Th}(\mathfrak{N}, a)$, $d$'nin $a$'yı adlandırdığı $\mathcal{L}(d)$ dilinde olsun. Tamdır ve sonsuz modelleri vardır. Kısım 8.5'teki gibi $q \mapsto q^\flat$, $S_k(T_a)$'yı $S_{n+k}(T)$ içine birebir götürür, dolayısıyla $T_a$ küçüktür. $\mathfrak{K}'$, $T_a$'nın bir asal modeli, $\mathfrak{K}$ da onun $\mathcal{L}$'ye indirgemesi, yani $d$ adları olmadan aynı yapı olsun. O zaman $\mathfrak{K}$, $T$'nin sayılabilir bir modelidir ve $p$'yi $d^{\mathfrak{K}'}$ ile gerçekler. $\mathfrak{M}$ atomik modeli $p$'yi atlar, dolayısıyla $\mathfrak{K} \cong \mathfrak{N}$ olur ve $\mathfrak{K}$ doygundur.

O zaman $\mathfrak{K}'$ de doygundur. Gerçekten de $A \subseteq K$ sonlu olsun. $A$ üzerinde bir $\mathcal{L}(d)$-formülü, $A \cup \{d^{\mathfrak{K}'}_1, \dots, d^{\mathfrak{K}'}_n\}$ üzerinde bir $\mathcal{L}$-formülüdür, dolayısıyla $\mathfrak{K}'$ içinde $A$ üzerinde bir $1$-tip, $\mathfrak{K}$ içinde sonlu bir küme üzerinde bir tiptir ve $\mathfrak{K}$ onu gerçekler.

Şimdi $T_a$'nın tiplerini sayın. Her $p' \in S_m(T)$, $\mathfrak{N}$ içinde bir $c$ ile gerçeklenir ve $c$'nin $(\mathfrak{N}, a)$ içindeki tipi $p'$'nü içerir. Demek ki $\lvert S_m(T_a) \rvert \geq \lvert S_m(T) \rvert$ olur ve $S_m(T_a)$ sonsuzdur. @thm:omty-ryll-nardzewski gereğince $T_a$'nın yalıtılmış olmayan bir $q$ tipi vardır. Atomik olan $\mathfrak{K}'$ modeli $q$'yu atlar, doygun olan $\mathfrak{K}'$ modeli ise @lem:mtyp-one-variable gereğince $q$'yu gerçekler. Bu bir çelişkidir.
:::

@fig:omty-never-two ispatın üç modelini gösterir.

::: figure fig:omty-never-two {fig=f8-omty-never-two width=0.85}
İspatın modelleri. $\mathfrak{M}$ asal modeli $p$ tipini atlar. $\mathfrak{K}$ modeli $p$'nin bir $a$ gerçeklenişi üzerinde asaldır, dolayısıyla $p$'yi gerçekler ve $a$ üzerindeki bir $q$ tipini atlar. Doygun $\mathfrak{N}$ modeli ikisini de gerçekler. Demek ki $\mathfrak{K}$ üçüncü bir modeldir.
:::

Her $n \geq 3$ için, Ehrenfeucht'un örneğinde bir değişiklikle, tam olarak $n$ sayılabilir modeli olan bir tam teori vardır (@exr:omty-exactly-n).

::: check chk:omty-number

1. $\mathfrak{M}_c$ içinde, $\emptyset$ üzerindeki tipi $\mathfrak{M}_a$ içinde gerçeklenmeyen bir eleman bulun.
2. @prop:omty-ehrenfeucht önermesindeki üç modelden hangileri hangilerinin içine elemanter olarak gömülür?
3. @thm:omty-never-two ispatında $T_a$ neden tamdır?
:::

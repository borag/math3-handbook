---
title: Genişlemeler ve derece
source: content/A5-galois-theory/01-field-extensions/02-fext-extensions.md
source_hash: "58a1f4fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:fext-examples içindeki her cisimde daha küçük bir cisim daha büyük bir cismin içinde durur ve büyük cisim, küçük cisim üzerinde bir vektör uzayıdır. Bu kısım ikiliyi ve iki ucu arasındaki cisimleri adlandırır.

## Cisim genişlemeleri

::: definition def:fext-extension (Cisim genişlemesi)
Bir $L$ cisminin $0$ ve $1$'i içeren ve toplamlara, ters işaretlilere, çarpımlara ve sıfırdan farklı elemanların terslerine göre kapalı olan bir $K$ alt kümesine **alt cisim** (subfield) denir. Bir $L$ cismi ile onun bir $K$ alt cisminden oluşan $L/K$ ikilisine **cisim genişlemesi** (field extension) denir. $L/K$ gösterimini “$K$ üzerinde $L$” diye okuruz ve $L$'ye $K$'nin bir genişlemesi deriz.
:::

::: lean def:fext-extension
:::

Buradaki eğik çizgi bir bölüm yapısı belirtmez. Alt cisim, $L$'nin işlemleriyle bir cisimdir ve $L$'nin her alt cismi, $L$'nin asal cismini, yani $\mathbb{Q}$'nun ya da $\mathbb{F}_p$'nin bir kopyasını içerir (A2, @sec:fld-fields). Yani her cisim, asal cisminin bir genişlemesidir.

::: example ex:fext-extension-examples (Genişlemeler)
1. $\mathbb{C}/\mathbb{R}$, $\mathbb{R}/\mathbb{Q}$ ve $\mathbb{C}/\mathbb{Q}$.
2. @sec:fext-examples içindeki $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$, $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}(\sqrt 2)$ ve $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$.
3. $\mathbb{F}_4/\mathbb{F}_2$; burada $\mathbb{F}_2$, $\mathbb{F}_4$'ün $\{0, 1\}$ alt cismidir.
4. $f, g \in K[x]$ ve $g \neq 0$ olmak üzere $f/g$ rasyonel fonksiyonlarının $K(x)$ cismi, yani $K[x]$'in kesirler cismi (A4, @def:idom-field-of-fractions), $K$'nin bir genişlemesidir. $K$ bu cismin içinde sabit fonksiyonlar olarak durur.
5. Genişleme değil: $\mathbb{Z} \subset \mathbb{Q}$, çünkü $\mathbb{Z}$ bir cisim değildir.
:::

Çoğu zaman küçük cisim, büyük cismin bir alt kümesi değildir, ona gönderilir. $\mathbb{F}_2[x]/(x^2 + x + 1)$ içinde $\mathbb{F}_2$'nin elemanları sabitlerin kendisi değil, sabitlerin sınıflarıdır. Sonraki önerme, $K$'yi görüntüsüyle özdeşleştirdiğimizde hiçbir şeyin kaybolmadığını gösterir.

::: proposition prop:fext-hom-injective (Cisimlerin homomorfizmaları birebirdir)
$K$ ve $L$ birer cisim olsun. Her $\sigma \colon K \to L$ halka homomorfizması birebirdir ve görüntüsü $\sigma(K)$, $L$'nin $K$'ye izomorf bir alt cismidir.
:::

::: proof
$\sigma$'nın çekirdeği $K$'nin bir idealidir. Bir cismin yalnızca $(0)$ ve $K$ idealleri vardır (A4, @sec:rng-ideals). $\sigma(1) = 1 \neq 0$ olduğundan çekirdek $K$ değildir. Öyleyse çekirdek $(0)$'dır ve $\sigma$ birebirdir. Görüntü toplamlara, çarpımlara ve ters işaretlilere göre kapalıdır. $\sigma(a)\sigma(a^{-1}) = \sigma(1) = 1$ olduğundan terslere göre de kapalıdır.
:::

::: lean prop:fext-hom-injective
:::

Yani bir $K \to L$ homomorfizması, $L$'yi $K$'nin bir kopyasının genişlemesi yapar ve biz onu $K$'nin bir genişlemesi sayarız. A4'teki @thm:rquo-adjoin-root yapısı ana örnektir: indirgenemez bir $f \in K[x]$ için $K[x]/(f)$ cismi, $K$'nin içinde $f$'nin bir kökü bulunan bir genişlemesidir.

## Derece

Bir $L/K$ genişlemesi $L$'yi $K$ üzerinde bir vektör uzayı yapar: $L$'nin elemanlarını toplarız ve $K$'nin elemanlarıyla çarparız. A2, [[extension-degree|genişlemenin derecesini]] $[L : K] = \dim_K L$ boyutu olarak tanımlamıştı (A2, @def:fld-extension-degree).

::: definition def:fext-finite (Sonlu genişleme)
$[L : K]$ sonlu olduğunda $L/K$ genişlemesine **sonlu genişleme** (finite extension) denir. Aksi hâlde $[L : K] = \infty$ yazarız ve genişleme sonsuzdur.
:::

::: lean def:fext-finite
:::

“Sonlu” sözcüğü eleman sayısını değil, boyutu anlatır: $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$, sonsuz cisimlerin sonlu bir genişlemesidir.

::: example ex:fext-degrees (Dereceler)
1. $[\mathbb{C} : \mathbb{R}] = 2$; taban $1$, $i$'dir.
2. @sec:fext-examples içindeki tabanlarla $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}] = 2$, $[\mathbb{Q}(\sqrt 2, \sqrt 3) : \mathbb{Q}] = 4$ ve $[\mathbb{Q}(\sqrt[3]{2}) : \mathbb{Q}] = 3$.
3. $[\mathbb{F}_4 : \mathbb{F}_2] = 2$; taban $1$, $\alpha$'dır.
4. $[\mathbb{R} : \mathbb{Q}] = \infty$. A2 daha fazlasını ispatladı: $\mathbb{R}$'nin $\mathbb{Q}$ üzerindeki her tabanı sayılamazdır (A2, @prop:fld-r-over-q).
5. $[K(x) : K] = \infty$, çünkü $1, x, x^2, \dots$ kuvvetleri $K$ üzerinde doğrusal bağımsızdır.
:::

::: proposition prop:fext-degree-one (Derece bir)
Ancak ve ancak $L = K$ ise $[L : K] = 1$ olur.
:::

::: proof
$L = K$ ise $\{1\}$ bir tabandır. $[L : K] = 1$ ise $1 \neq 0$ ve boyut 1 olduğundan $\{1\}$ bir tabandır. Böylece $L$'nin her elemanı, $c \in K$ için $c \cdot 1 = c$ biçimindedir.
:::

::: lean prop:fext-degree-one
:::

A2 dereceyi eleman saymak için kullandı: karakteristiği $p$ olan sonlu bir $F$ cisminin $p^n$ elemanı vardır; burada $n = [F : \mathbb{F}_p]$'dir (A2, @prop:fld-finite-field-size). Bölüm 5, her $p$ asalı ve her $n \geq 1$ için $p^n$ elemanlı bir cismin var olduğunu gösterir.

## Ara cisimler

::: definition def:fext-intermediate (Ara cisim)
$L/K$ bir genişleme olsun. $L$'nin $K \subseteq E \subseteq L$ koşulunu sağlayan bir $E$ alt cismine $L/K$ için bir **ara cisim** (intermediate field) denir. Kapsama ile sıralanan ara cisimler, $L/K$'nin **ara cisimler kafesi**ni (lattice of intermediate fields) oluşturur.
:::

::: lean def:fext-intermediate
:::

$K$ ve $L$ olmak üzere iki uç da ara cisimdir. Ara cisimlerden oluşan herhangi bir kümenin kesişimi yine bir ara cisimdir, çünkü @def:fext-intermediate içindeki her koşul bunların her birinde geçerlidir. Bu yüzden iki $E$ ve $F$ ara cismi için ikisinin de altında kalan bir en büyük ara cisim vardır: $E \cap F$. İkisinin de üstünde kalan bir en küçük ara cisim de vardır: $E$ ve $F$'yi içeren bütün alt cisimlerin kesişimi. @sec:fext-tower buna $EF$ bileşik cismi der. Bu iki işlem, ara cisimler kümesini A3'teki [[subgroup-lattice|alt grup kafesi]] anlamında bir kafes yapar (A3, @sec:cos-lattice).

::: example ex:fext-sqrt23-lattice (Beş ara cisim)
$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ genişlemesinin en az beş ara cismi vardır: $\mathbb{Q}$, $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$, $\mathbb{Q}(\sqrt 6)$ ve $\mathbb{Q}(\sqrt 2, \sqrt 3)$ (@fig:fext-sqrt2-sqrt3-lattice). Ortadaki üç cisim birbirinden farklıdır. Örneğin A2, @ex:fld-tower-sqrt2-sqrt3 gereğince $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$ olur. $\sqrt 6 \notin \mathbb{Q}(\sqrt 2)$ de doğrudur, çünkü aksi hâlde $\sqrt 3 = \sqrt 6/\sqrt 2$ bu cismin içinde olurdu. Üçüncü çift @exr:fext-sqrt6-sqrt3 alıştırmasındadır. Üçünün her birinin $\mathbb{Q}$ üzerindeki derecesi 2'dir ve @sec:fext-tower, iki uç dışındaki her ara cismin derecesinin 2 olduğunu gösterir. Başka ara cisim olmadığını Bölüm 6 ispatlar.
:::

::: figure fig:fext-sqrt2-sqrt3-lattice {fig=a5-fext-sqrt2-sqrt3-lattice width=0.6}
$\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ genişlemesinin beş ara cismi, büyük cisim üstte olacak şekilde bir eşkenar dörtgen olarak. Her kenar derecesi 2 olan bir kapsamadır ve derece kenarın üzerinde yazılıdır. Orta sıradaki üç cisim $\mathbb{Q}$'da buluşur ve herhangi ikisi bütün cismi üretir.
:::

Ara cisimler kafeslerinin hepsi bu kadar küçük değildir. $\mathbb{R}/\mathbb{Q}$ genişlemesinin sayılamaz çoklukta ara cismi vardır; örneğin @sec:fext-algebraic içindeki aşkın $t$ sayıları için $\mathbb{Q}(t)$ cisimleri. Bölüm 4, karakteristiği 0 olan bir sonlu genişlemenin yalnızca sonlu çoklukta ara cismi olduğunu ispatlar. Galois teorisi, birçok sonlu genişleme için kafesi, bir alt grup kafesinin ayna görüntüsü olarak hesaplar.

::: pitfall pit:fext-quotient-slash (Eğik çizgi bir bölüm yapısı değildir)
$L/K$ gösterimi A3'teki $G/H$ bölüm grubuna ya da A4'teki $R/I$ bölüm halkasına benzer, ama yalnızca ikilinin adıdır. Bir cismin $(0)$ ve kendisi dışında ideali yoktur, bu yüzden “$L$ bölü $K$” ifadesinin bir anlamı yoktur. $[L : K]$ derecesi bir boyuttur ve bir bölüm yapısının eleman sayısı değildir.
:::

::: check chk:fext-extensions
1. $\mathbb{Q}(i)$, $\mathbb{R}$'nin bir alt cismi midir? $\mathbb{C}$'nin?
2. $[\mathbb{C} : \mathbb{C}]$ kaçtır? $[\mathbb{Q}(\sqrt 2) : \mathbb{Q}(\sqrt 2)]$ kaçtır?
3. İki cismin de sonlu olduğu, derecesi 2 olan bir cisim genişlemesi örneği verin.
4. $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 3) = \mathbb{Q}$ neden doğrudur?
:::

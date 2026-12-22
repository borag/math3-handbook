---
title: Tek türlü çarpanlama bölgeleri
source: content/A4-rings/04-factorization-domains/05-ufd-ufd.md
source_hash: "c2794991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aritmetiğin temel teoremi (@thm:fundamental-theorem-arithmetic) iki kısımdan oluşur: $n \geq 2$ olan her tam sayı asalların çarpımıdır ve bu çarpım sıra farkıyla tektir. Bir tamlık bölgesinde “sıra farkıyla”, “sıra ve ilişkili eleman farkıyla” olur, çünkü $6 = 2 \cdot 3 = (-2)(-3)$.

## Tanım

::: definition def:ufd-ufd (Tek türlü çarpanlama bölgesi)
Aşağıdaki iki özelliği olan bir $R$ tamlık bölgesine **tek türlü çarpanlama bölgesi** (unique factorization domain) ya da kısaca UFD denir.

1. $R$'nin sıfırdan farklı ve tersinir olmayan her $a$ elemanı, indirgenemez elemanların bir çarpımıdır: $a = p_1 p_2 \cdots p_n$.
2. Ayrıca $q_j$'ler indirgenemez olmak üzere $a = q_1 q_2 \cdots q_m$ ise $m = n$ olur ve $q_j$'lerin sırası değiştirildikten sonra her $i$ için $q_i \sim p_i$ olur.
:::

::: lean def:ufd-ufd
:::

$\mathbb{Z}$, F1 gereğince bir UFD'dir ve $F[x]$, @prop:minp-unique-factorization gereğince bir UFD'dir. $\mathbb{Z}[\sqrt{-5}]$ halkası 1. maddeyi sağlar, çünkü bir çarpanın normu çarpımın normundan küçüktür (@exr:ufd-factor-length). @prop:ufd-sqrt-minus-five gereğince 2. maddeyi sağlamaz.

Bir UFD'de ilişkili çarpanları toplayın. @ex:ufd-associates içindeki gibi, ilişkili elemanların her sınıfından bir indirgenemez eleman seçin. O zaman sıfırdan farklı her $a$ için
$$ a = u \, p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k} $$
yazılır. Burada $u$ bir tersinir elemandır, $p_j$ seçilmiş farklı indirgenemez elemanlardır ve $e_j \geq 1$ üslerdir. Bu biçim, çarpanların sırası farkıyla tektir.

## İndirgenemez elemanlar asaldır

Çarpanlamalar var olduktan sonra tek türlü çarpanlama, Öklid lemmasıyla aynı şeydir.

::: proposition prop:ufd-ufd-irreducible-prime (Bir UFD'nin indirgenemez elemanları asaldır)
Bir UFD'de her indirgenemez eleman asaldır.
:::

::: proof
$p$ indirgenemez olsun ve $p \mid ab$ olsun, yani $ab = pc$. $a = 0$ ya da $b = 0$ ise $p$ onu böler. $a$ tersinirse $p \mid b = a^{-1}pc$ olur ve $b$ tersinir olduğunda durum aynıdır. Aksi hâlde $a$, $b$ ve $c$'yi indirgenemez çarpanlarına ayırın ($c$ tersinirse çarpan yoktur). O zaman, bir tersinir çarpan farkıyla, şu eşitlik elde edilir:
$$ (a_1 \cdots a_r)(b_1 \cdots b_s) = p \, (c_1 \cdots c_t) , $$
bu tersinir çarpanı indirgenemezlerden birinin içine katarız. İki taraf da $ab$'nin çarpanlamasıdır, bu yüzden $p$, bir $a_i$'nin ya da bir $b_j$'nin ilişkili elemanıdır. O zaman $p$, $a$'yı ya da $b$'yi böler.
:::

::: lean prop:ufd-ufd-irreducible-prime
:::

::: proposition prop:ufd-prime-criterion (Tek türlü çarpanlama için bir test)
$R$, sıfırdan farklı ve tersinir olmayan her elemanın indirgenemez elemanların çarpımı olduğu ve her indirgenemez elemanın asal olduğu bir tamlık bölgesi olsun. O zaman $R$ bir UFD'dir.
:::

::: proof
@def:ufd-ufd tanımının 2. maddesini $n$ üzerinde tümevarımla ispatlarız. Bütün çarpanlar indirgenemez olmak üzere $p_1 \cdots p_n = q_1 \cdots q_m$ olsun. O zaman $p_n$ asaldır ve $q_j$'lerin çarpımını böler. Yani onlardan birini böler ve sıra değiştirilince $p_n \mid q_m$ olur. $q_m$ indirgenemez ve $p_n$ tersinir olmadığı için, bir $u$ tersinir elemanıyla $q_m = u p_n$ olur. $p_n$ elemanını sadeleştirin:
$$ p_1 \cdots p_{n-1} = (u q_1) q_2 \cdots q_{m-1} . $$
$n = 1$ ise sol taraf $1$'dir, bu yüzden $m = 1$ olur, çünkü indirgenemezlerin çarpımı tersinir değildir. Aksi hâlde $uq_1$ indirgenemez olduğundan tümevarım varsayımı uygulanır.
:::

::: lean prop:ufd-prime-criterion
:::

Bir UFD'de en büyük ortak bölenler vardır (@exr:ufd-lcm). $a = u \prod p_j^{e_j}$ ve $b = v \prod p_j^{f_j}$ ise ($0$ üslerine izin verilir), F1'deki tam sayılarda olduğu gibi $\gcd(a, b) = \prod p_j^{\min(e_j, f_j)}$ olur.

## Esas ideallerin zincirleri

Bir PID'nin UFD olduğunu göstermek için çarpanlamaların var olması gerekir. Bir elemanı tekrar tekrar parçalamak bir yerde durmalıdır. İdeallerde her has çarpan daha büyük bir esas ideal verir. Bu yüzden soru, giderek büyüyen ideallerin bir zincirinin sonsuza kadar sürüp süremeyeceğidir.

::: lemma lem:ufd-ascending-principal (Bir PID'de artan zincirler)
$R$ bir PID olsun ve $I_1 \subseteq I_2 \subseteq I_3 \subseteq \cdots$, $R$'nin idealleri olsun. O zaman her $m \geq n$ için $I_m = I_n$ olacak şekilde bir $n$ vardır.
:::

::: proof
$I$, bütün $I_k$'lerin birleşimi olsun. $I$ bir idealdir: $a \in I_k$ ve $b \in I_l$ ise ikisi de $I_{\max(k, l)}$ içindedir, bu yüzden $a - b$ ve $ra$ da $I$ içindedir. $R$ bir PID olduğundan $I = (d)$ olur. Üreteç $d$, bir $I_n$ içindedir. O zaman $m \geq n$ için şu kapsamalar vardır:
$$ I = (d) \subseteq I_n \subseteq I_m \subseteq I , $$
yani $I_m = I_n$.
:::

::: lean lem:ufd-ascending-principal
:::

$\mathbb{Z}$'de esas ideallerin bir zinciri durur, çünkü her kesin adım üreteci 1'den büyük bir sayıya böler. @fig:ufd-chain böyle bir zinciri gösteriyor.

::: figure fig:ufd-chain {fig=a4-ufd-chain width=0.9}
$\mathbb{Z}$'nin $(360) \subset (120) \subset (40) \subset (20) \subset (10) \subset (5) \subset (1)$ esas ideal zinciri. Her adım üreteci sağda gösterilen tek bir asala böler. Her satır, idealin 360'a kadar olan pozitif elemanlarını işaretler, bu yüzden her satırda bir üsttekinden daha çok işaret vardır. Zincir altı adımdan sonra $(1) = \mathbb{Z}$ ile durur. Bu altı adım, $360 = 2^3 \cdot 3^2 \cdot 5$ sayısının asal çarpanlarının her birine karşılık gelir.
:::

## Bir PID bir UFD'dir

::: theorem thm:ufd-pid-ufd (Bir PID bir UFD'dir)
Her esas ideal bölgesi bir tek türlü çarpanlama bölgesidir.
:::

::: proof
Önce, sıfırdan farklı ve tersinir olmayan her $a$ elemanı indirgenemezlerin çarpımıdır. $a_0$, böyle bir çarpım olmayan, tersinir olmayan sıfırdan farklı bir eleman olsun. O zaman $a_0$ indirgenemez değildir, yani $b$ ve $c$ tersinir olmamak üzere $a_0 = bc$ olur. $b$ ve $c$'nin ikisi de indirgenemezlerin çarpımı olsaydı, $a_0$ da öyle olurdu. Bu yüzden bunlardan biri, ona $a_1$ diyelim, öyle değildir. O zaman $(a_0) \subseteq (a_1)$ olur ve bu kapsama hastır: $(a_0) = (a_1)$ olsaydı @prop:ufd-associates-ideal gereğince $a_0 \sim a_1$ olurdu ve öbür çarpan tersinir olurdu. $a_0$ yerine $a_1$ ile aynısını tekrarlayın ve böyle devam edin. Bu, hiç durmayan bir $(a_0) \subsetneq (a_1) \subsetneq (a_2) \subsetneq \cdots$ zinciri verir ve bu, @lem:ufd-ascending-principal ile çelişir.

İkinci olarak, her indirgenemez eleman @prop:ufd-pid-irreducible-maximal gereğince asaldır. Böylece @prop:ufd-prime-criterion gereğince $R$ bir UFD'dir.
:::

::: lean thm:ufd-pid-ufd
:::

@thm:ufd-euclidean-pid ile birlikte bu, @fig:ufd-hierarchy içindeki tamlık bölgesi sınıfları zincirini verir:
$$ \text{cisimler} \subset \text{Öklid bölgeleri} \subset \text{PID'ler} \subset \text{UFD'ler} \subset \text{tamlık bölgeleri} . $$
Her kapsama kesindir. $\mathbb{Z}$ halkası bir Öklid bölgesidir ve cisim değildir. $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ halkası bir PID'dir ve Öklid bölgesi değildir. $\mathbb{Z}[x]$ halkası bir UFD'dir ve PID değildir: Bölüm 5, $R$ bir UFD ise $R[x]$'in de UFD olduğunu ispatlar ve $(2, x)$ esas değildir. $\mathbb{Z}[\sqrt{-5}]$ halkası bir tamlık bölgesidir ve UFD değildir.

::: figure fig:ufd-hierarchy {fig=a4-ufd-hierarchy width=0.9}
İçte cisimlerden dışta bütün tamlık bölgelerine kadar, iç içe kutular olarak tamlık bölgesi sınıfları. Her bant, o banda giren ve daha küçük hiçbir sınıfa girmeyen örnekleri adlandırır. Cisimlerde $\mathbb{Q}$ ve $\mathbb{F}_p$ vardır, Öklid bölgelerinde $\mathbb{Z}$, $F[x]$ ve $\mathbb{Z}[i]$ vardır. PID'lerde $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$, UFD'lerde $\mathbb{Z}[x]$ ve $F[x, y]$, tamlık bölgelerinde de $\mathbb{Z}[\sqrt{-5}]$ vardır.
:::

::: check chk:ufd-ufd
1. $\mathbb{Z}$'de $-360$ sayısının çarpanlamasını $u \, p_1^{e_1} \cdots p_k^{e_k}$ biçiminde yazın.
2. $x^4 - 1$ polinomunu $\mathbb{Q}[x]$, $\mathbb{R}[x]$ ve $\mathbb{C}[x]$ içinde indirgenemez çarpanlarına ayırın.
3. $\mathbb{Z}$'de $(72)$ ile başlayan, $\mathbb{Z}$ ile biten ve olabildiğince çok adımı olan bir esas ideal zinciri bulun.
4. Üsleri kullanarak $\mathbb{Q}[x]$'te $\gcd(x^3 - x, x^3 + x^2)$ değerini bulun.
:::

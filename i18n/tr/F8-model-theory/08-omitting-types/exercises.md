---
title: Alıştırmalar
source: content/F8-model-theory/08-omitting-types/exercises.md
source_hash: "28751931"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:omty-two-names {level=1}
$T$, $0$ ve $1$ için sabitlerle, $(\mathbb{Q}, <, 0, 1)$'in teorisi olsun. $S_1(T)$'deki bütün tipleri bulun ve her birini yalıtan bir formül verin.
:::

::: exercise exr:omty-naturals-order {level=1}
$T = \operatorname{Th}(\mathbb{N}, <)$ olsun. $\mathbb{N}$ içindeki tek çözümü $n$ olan $\delta_n(x)$ formülleri bulun. $\mathbb{N}$'nin $T$'nin bir asal modeli olduğunu ve $S_1(T)$'nin sonsuz olduğunu gösterin.
:::

::: exercise exr:omty-three-points {level=1}
$T$, boş dilde sonsuz bir kümenin teorisi olsun. $S_3(T)$'deki tipleri, her birini yalıtan bir formülle birlikte listeleyin.
:::

::: exercise exr:omty-bell {level=1}
@exr:omty-three-points alıştırmasının $T$ teorisi için $B_n = \lvert S_n(T) \rvert$ ve $B_0 = 1$ olsun. $B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k$ olduğunu gösterin. İpucu: $n + 1$ yerinin sınıfına bakın. $B_1, \dots, B_5$'i hesaplayın.
:::

::: exercise exr:omty-finite-acl {level=2}
$T$, sayılabilir bir dilde tam ve $\aleph_0$-kategorik bir teori, $\mathfrak{M} \models T$ ve $A \subseteq M$ sonlu olsun. $\operatorname{acl}(A)$'nın (@def:mstr-closure) sonlu olduğunu gösterin. Bunu kullanarak $\operatorname{Th}(\mathbb{Z}, S)$'nin $\aleph_0$-kategorik olmadığını yeniden gösterin.
:::

::: exercise exr:omty-colors {level=2}
$r \geq 1$ olsun. $T_r$, $<$'nin uç noktasız yoğun bir sıralama olduğunu ve $U_1, \dots, U_r$ tekli bağıntılarının evreni $r$ ayrık kümeye ayırdığını söylesin. Her $U_j$'nin yoğun olduğunu da söylesin: iki noktanın arasında $U_j$'nin bir noktası vardır.

1. $\mathfrak{A}, \mathfrak{B}$ sayılabilir modeller olsun. $A$'nın sonlu bir alt kümesinden $B$'ye, sıralamayı ve renkleri koruyan her dönüşümün bir izomorfizmaya genişlediğini gösterin.
2. $T_r$'nin sayılabilir bir modeli olduğunu gösterin. $T_r$'nin tam ve $\aleph_0$-kategorik olduğu sonucunu çıkarın.
3. $\lvert S_n(T_r) \rvert = \sum_{k=1}^{n} S(n, k) \, k! \, r^k$ olduğunu gösterin. $\lvert S_1(T_2) \rvert$ ve $\lvert S_2(T_2) \rvert$'yi hesaplayın.
:::

::: exercise exr:omty-groups {level=2}
$G$, teorisi $\aleph_0$-kategorik olan sonsuz bir grup olsun.

1. $G$'nin her elemanının mertebesinin sonlu olduğunu ve bu mertebelerin sınırlı olduğunu gösterin. İpucu: $a$'nın tipi $a$'nın mertebesini belirler.
2. Hiçbir sonsuz cismin teorisinin $\aleph_0$-kategorik olmadığı sonucunu çıkarın.
:::

::: exercise exr:omty-integer-names {level=2}
$T$, $i \in \mathbb{Z}$ için $c_i$ sabitleri ve $c_i < c_{i+1}$ cümleleriyle birlikte uç noktasız yoğun sıralamaların teorisi olsun. $T$'nin tam olduğunu ve $I(T, \aleph_0) = 9$ olduğunu gösterin.
:::

::: exercise exr:omty-few-models {level=2}
$T$, sayılabilir bir dilde, $I(T, \aleph_0) \leq \aleph_0$ olan tam bir teori olsun.

1. Kısım 8.8'i kullanmadan $T$'nin küçük olduğunu gösterin.
2. $T = \operatorname{Th}(\mathbb{Z}, S)$ olsun. Her sayılabilir modelin, $1 \leq k \leq \aleph_0$ olmak üzere, $\mathbb{Z}$'nin $k$ ayrık kopyasının birleşimi olduğunu gösterin. $T$'nin küçük olduğu sonucunu çıkarın.
3. Bu $T$'nin asal modelini ve sayılabilir doygun modelini bulun. (@exr:omty-scott gereğince $I(T, \aleph_0) = \aleph_0$ olur.)
:::

::: exercise exr:omty-class-sizes {level=2}
$T$, $E$'nin, her $n \geq 1$ için büyüklüğü $n$ olan tam olarak bir sınıfı bulunan bir denklik bağıntısı olduğunu söylesin.

1. $0 \leq k \leq \aleph_0$ için $\mathfrak{M}_k$, $k$ sonsuz sınıfı olan sayılabilir model olsun. Her sayılabilir modelin tam olarak bir $\mathfrak{M}_k$'ye izomorf olduğunu gösterin.
2. $\mathfrak{M}_j$ ve $\mathfrak{M}_k$ üzerindeki $m$ turlu oyunu (@def:dfn-ef-game) Kopyalayan'ın kazandığını gösterin. İpucu: büyüklüğü en az $m$ olan bütün sınıfları aynı biçimde ele alın. $T$'nin tam olduğu ve $I(T, \aleph_0) = \aleph_0$ olduğu sonucunu çıkarın.
3. $\mathfrak{M}_0$'ın asal model ve $\mathfrak{M}_{\aleph_0}$'ın sayılabilir doygun model olduğunu gösterin.
:::

::: exercise exr:omty-real-field {level=2}
$T = \operatorname{RCF}$ (Bölüm 6 gereğince tamdır) ve $\bar{n} = 1 + \dots + 1$ olmak üzere $p_\infty(x) = \{\bar{n} < x : n \in \mathbb{N}\}$ olsun.

1. $\mathbb{R}$'nin $p_\infty$'u atladığını, dolayısıyla $p_\infty$'un yalıtılmış olmadığını gösterin.
2. Gerçek kapalı bir cismin $p_\infty$'u, ancak ve ancak $\{0 < x\} \cup \{\bar{n} \cdot x < 1 : n \geq 1\}$'i gerçekliyorsa gerçeklediğini gösterin.
3. $\aleph_0$-doygun her gerçek kapalı cismin $p_\infty$'u gerçeklediğini gösterin.
:::

::: exercise exr:omty-singletons {level=2}
$\mathcal{L}$'nin, $n \in \mathbb{N}$ için $P_n$ tekli bağıntıları ve $\alpha < \omega_1$ için $c_\alpha$ sabitleri olsun. $T$, $c_\alpha$'ların ikişer ikişer farklı olduğunu ve her $P_n$'nin en çok bir elemanı olduğunu söylesin. $\Sigma(x) = \{\neg P_n(x) : n \in \mathbb{N}\}$ olsun.

1. $T$'nin her modelinin $\Sigma$'yı gerçeklediğini ve $\Sigma$'nın $T$ üzerinde yalıtılmış olmadığını gösterin.
2. $T_0 \subseteq T$ hiçbir sabitten söz etmeyen cümleler olsun. $T_0$'ın $\Sigma$'yı atlayan bir modelini bulun. Böyle hiçbir model neden $T$'nin bir modeline zenginleştirilemez?
:::

::: exercise exr:omty-binary-space {level=2}
$T$, Kısım 8.6'daki gibi, $\mathbb{F}_2$ üzerindeki sonsuz vektör uzaylarının teorisi olsun.

1. $b$, bir $a$ sıralı $n$-lisinin farklı bileşenlerini listelesin. Örüntü ile $W_b$ uzayının $\operatorname{tp}(a)$'yı belirlediğini ve $W_b$'nin $i \neq j$ olan hiçbir $e_i - e_j$'yi içermediğini gösterin.
2. $P(k)$, $\mathbb{F}_2^k$'nin hiçbir $e_i - e_j$ içermeyen alt uzaylarının sayısı olsun. $P(1)$, $P(2)$ ve $P(3)$'ü elle bulun. $\sum_k S(n, k) \, P(k)$'nin $n = 1, 2, 3$ için $2, 5, 16$ verdiğini kontrol edin ve $16$'yı $\mathbb{F}_2^3$'ün bütün alt uzaylarını sayarak kontrol edin.
:::

::: exercise exr:omty-between {level=3}
$\mathbb{Q}$ üzerinde $B(x, y, z)$, $x < y < z$ ya da $z < y < x$ demek olsun ve $T = \operatorname{Th}(\mathbb{Q}, B)$ olsun.

1. $(\mathbb{Q}, B)$'nin otomorfizmalarının, $\mathbb{Q}$'nun artan ve azalan birebir ve örten dönüşümleri olduğunu gösterin.
2. $T$'nin $\aleph_0$-kategorik olduğunu gösterin.
3. $F_n = \lvert S_n(\mathrm{DLO}) \rvert$ olsun; demek ki $n = 1, \dots, 4$ için $F_n = 1, 3, 13, 75$ olur. $\lvert S_n(T) \rvert = (F_n + 1)/2$ olduğunu gösterin; bu $1, 2, 7, 38$ verir.
:::

::: exercise exr:omty-scott {level=3}
$T$, ikili $R$ bağıntısının, döngüsü olmayan, yani $m \geq 1$ için $S^m(x) \neq x$ olan birebir ve örten bir $S$ dönüşümünün grafiği olduğunu söylesin. Her model $(\mathbb{Z}, R)$'nin ayrık kopyalarının birleşimidir. $v = S^m(u)$ ise $\delta(u, v) = m$, böyle bir $m$ yoksa $\delta(u, v) = \infty$ olsun ve $\lvert \infty \rvert = \infty$ olsun. $\mathfrak{A}$ içindeki $a$ ve $\mathfrak{B}$ içindeki $b$, uzunluğu aynı olan sıralılar olsun. Bütün $i, j$ için $\delta(a_i, a_j)$ ile $\delta(b_i, b_j)$ değerleri eşitse ya da ikisinin de mutlak değeri en az $2^{k+1}$ ise bu sıralılara *$k$-yakın* denir.

1. $a$ ve $b$ $0$-yakınsa $a_i \mapsto b_i$'nin bir kısmi izomorfizma olduğunu gösterin.
2. $a$ ve $b$ $(k+1)$-yakın ve $c \in A$ olsun. $ac$ ve $bc'$ $k$-yakın olacak biçimde bir $c' \in B$ bulun. İpucu: $c$ bir $a_i$'ye yakın mıdır?
3. $T$'nin tam olduğu sonucunu çıkarın.
4. $\mathfrak{A}$'nın iki, $\mathfrak{B}$'nin bir kopyası olsun. $a$ farklı kopyalardaki iki nokta, $b$ ise $\delta(b_1, b_2) = d$'nin sonlu olduğu iki nokta olsun. $2^m \geq \lvert d \rvert$ olduğunda, geriye $m$ tur kalmışken, Bozan'ın $(a, b)$'den başlayarak kazandığını gösterin.
:::

::: exercise exr:omty-prime-divisors {level=3}
$T = \operatorname{Th}(\mathfrak{N})$ olsun. Asal sayılardan oluşan bir $X$ kümesi için şöyle olsun:
$$ \Sigma_X(x) = \{\bar{p} \mid x : p \in X\} \cup \{\neg (\bar{p} \mid x) : p \notin X, \ p \text{ asal}\} , $$
burada $\bar{p} \mid x$, $\exists y \, (\bar{p} \cdot y = x)$ formülüdür.

1. Her $\Sigma_X$'in $T$'nin bir kısmi tipi olduğunu gösterin.
2. @cor:omty-not-small sonucunu kullanmadan, doğrudan, $T$'nin izomorfizma farkıyla $2^{\aleph_0}$ sayılabilir modeli olduğunu gösterin.
3. $\mathfrak{N}$ dışında hepsinin sıra tipi neden aynıdır?
4. Hangi $X$'ler için $\Sigma_X$ $\mathfrak{N}$ içinde gerçeklenir? Hangi $\Sigma_X$'ler yalıtılmıştır?
:::

::: exercise exr:omty-exactly-n {level=4 source=vaught1961}
$n \geq 3$ ve $r = n - 2$ olsun. $T$, $i \in \mathbb{N}$ için $c_i$ sabitleri ve $c_i < c_{i+1}$ ile $U_1(c_i)$ cümleleriyle birlikte @exr:omty-colors alıştırmasının $T_r$ teorisi olsun. $T$'nin tam olduğunu ve $I(T, \aleph_0) = n$ olduğunu gösterin. $n = 3$ için bu, @prop:omty-ehrenfeucht önermesidir.
:::

::: exercise exr:omty-triangle-free {level=2 compute=true}
`types` paketini kullanın. $T$, Bölüm 9'daki, üçgensiz her sonlu çizgeyi içeren üçgensiz sayılabilir çizgenin teorisi olsun. Bölüm 9'un ispatladığı gibi, $T$'de niceleyici eleme olduğunu ve üçgensiz her sonlu çizgenin ortaya çıktığını varsayın. Demek ki parçalar $\{1, \dots, k\}$ üzerindeki bu çizgelerdir.

1. Bu çizgeleri $k \leq 4$ için elle sayın: $1, 2, 7, 41$ bulmalısınız.
2. $n \leq 6$ için $\lvert S_n(T) \rvert$'yi `CountTypes` ve `TriangleFree` ile hesaplayın. $T$ $\aleph_0$-kategorik midir?
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Her modelin gerçeklediği bir tipin, onu gerektiren bir formülü olmak zorundadır.” Bu ne zaman doğrudur? @ex:omty-uncountable örneğine bakın.
- *Öğretin.* Asal modelin neden en küçük, doygun modelin neden en büyük olduğunu Ehrenfeucht'un üç modeliyle açıklayın.
- Tip atlama teoreminin ispatını F2'deki tamlık teoreminin ispatıyla karşılaştırın. Yeni olan nedir?

---
title: Dual dönüşüm
source: content/A2-advanced-linear-algebra/03-duality/05-dual-map.md
source_hash: "f4b264fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $T \colon V \to W$ doğrusal dönüşümü vektörleri $V$'den $W$'ye taşır. Fonksiyonelleri de taşır, ama ters yönde: $W$ üzerindeki bir fonksiyonele önce $T$'yi uygularsak, bu fonksiyonel $V$ üzerinde bir fonksiyonel olur. Bu kısımda bu dual dönüşümü tanımlıyoruz ve matrisinin devrik olduğunu gösteriyoruz.

## Tanım

::: definition def:dual-map (Dual dönüşüm)
$T \colon V \to W$ doğrusal olsun. $T$'nin **dual dönüşüm**ü (dual map) şudur:
$$ T' \colon W^{*} \to V^{*}, \qquad T'(\psi) = \psi \circ T . $$
:::

::: lean def:dual-map
:::

$\psi \circ T$ bileşkesi $V$'den $F$'ye doğrusaldır, bu yüzden $V^{*}$ içindedir. $T'$ dönüşümü doğrusaldır: $(\psi_1 + \psi_2) \circ T = \psi_1 \circ T + \psi_2 \circ T$ ve $(c\psi) \circ T = c(\psi \circ T)$. @fig:dual-map-diagram içindeki resim tanımı bir diyagram olarak gösteriyor. $W$ üzerinde bir $\psi$ verildiğinde, $V$ üzerinde bir fonksiyonel elde etmenin apaçık bir yolu vardır ve $T'$ bu yoldur.

::: figure fig:dual-map-diagram {fig=a2-dual-map-diagram width=0.85}
Dual dönüşüm. $W$ üzerindeki bir $\psi$ fonksiyoneli ile $T$ dönüşümü birleşerek $V$ üzerinde $\psi \circ T$ fonksiyonelini oluşturur, bu eğri oktur. Dual dönüşüm $T'$, $\psi \mapsto \psi \circ T$ kuralıdır ve $W^{*}$'dan $V^{*}$'a geri doğru gider.
:::

Dual dönüşüme $T$'nin devriği de denir. Birçok kitap onun için $T^{*}$ ya da $T^{t}$ yazar. Bu cilt $T^{*}$ gösterimini, Bölüm 8'deki, iç çarpım gerektiren eşlenik operatör için saklar.

::: example ex:dual-map-matrix-example (R^2'den R^3'e bir dönüşümün duali)
$T \colon \mathbb{R}^2 \to \mathbb{R}^3$, $T(x, y) = (x + y, 2y, x)$ olsun ve $\mathbb{R}^3$ üzerinde $\psi(u, v, w) = u - w$ olsun. O zaman
$$ T'(\psi)(x, y) = \psi(x + y, 2y, x) = (x + y) - x = y . $$
Satırlarla: $\psi$ satırı $(1, 0, -1)$'dir ve $T'(\psi)$ satırı $(0, 1)$'dir. Bu, $\psi$'nin satırının $T$'nin matrisiyle çarpımıdır:
$$ \begin{pmatrix} 1 & 0 & -1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 2 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \end{pmatrix} . $$
:::

Genel olarak, $T$ sütunlar üzerinde $A$ matrisiyse ve $\psi$ satırı $a$ ise, $T'(\psi)$ satırı $aA$'dır. Sütun olarak yazılırsa bu $A^{\mathsf T} a^{\mathsf T}$ olur, yani $T'$'nin matrisi $A^{\mathsf T}$'dir. Sıradaki teorem bunu herhangi tabanlar için söyler.

## Dual dönüşümün matrisi

::: theorem thm:dual-map-matrix (Dual dönüşümün matrisi devriktir)
$T \colon V \to W$ doğrusal olsun, $b_1, \dots, b_n$, $V$'nin bir tabanı ve $c_1, \dots, c_m$, $W$'nin bir tabanı olsun ve $A$, $T$'nin bu tabanlardaki matrisi olsun. O zaman $T'$'nin, $W^{*}$'ın $\psi_1, \dots, \psi_m$ ve $V^{*}$'ın $\varphi_1, \dots, \varphi_n$ dual tabanlarındaki matrisi $A^{\mathsf T}$'dir.
:::

::: proof
$A = (a_{ij})$ matrisi $T b_j = \sum_i a_{ij} c_i$ ile tanımlanır. $T'(\psi_i)$'yi $b_j$'ye uygulayalım:
$$ T'(\psi_i)(b_j) = \psi_i(T b_j) = \psi_i \Big( \sum_k a_{kj} c_k \Big) = a_{ij} . $$
@eq:dual-expansions gereğince bir fonksiyonel, taban üzerindeki değerlerinin dual tabanla çarpımlarının toplamıdır. Dolayısıyla $T'(\psi_i) = \sum_j a_{ij} \varphi_j$ olur. $T'$'nin matrisinde $\psi_i$'ye karşılık gelen sütun $a_{i1}, \dots, a_{in}$ koordinatlarını taşır ve bunlar $A$'nın $i$. satırını oluşturur. Demek ki $T'$'nin matrisi $A^{\mathsf T}$'dir.
:::

::: lean thm:dual-map-matrix
:::

Yani A1'deki [[transpose|devrik]] biçimsel bir hile değildir. Bu, dual uzaylar arasında ters yönde işleyen bir dönüşümün matrisidir. A1'deki $(AB)^{\mathsf T} = B^{\mathsf T} A^{\mathsf T}$ kuralının da böylece bir nedeni olur ve bunu sıradaki önerme verir.

::: proposition prop:dual-map-rules (Dual dönüşümler için kurallar)
$T \colon U \to V$ ve $S \colon V \to W$ doğrusal olsun. O zaman $(S T)' = T' S'$ ve $I_V' = I_{V^{*}}$ olur. $T$ bir izomorfizma ise $T'$ de öyledir ve $(T^{-1})' = (T')^{-1}$ olur.
:::

::: proof
$W^{*}$ içindeki $\psi$ için $(ST)'(\psi) = \psi \circ S \circ T = T'(\psi \circ S) = T'(S'(\psi))$ olur. Birim dönüşüm için eşitlik açıktır. $T$'nin tersi $T^{-1}$ varsa, $T' (T^{-1})' = (T^{-1} T)' = I'$ olur ve aynı biçimde $(T^{-1})' T' = I'$ olur.
:::

::: lean prop:dual-map-rules
:::

Sıra tersine döner, çünkü $T'$ geriye doğru gider. $W$ üzerindeki bir fonksiyoneli $U$'ya çekmek için önce $S$ aracılığıyla $V$'ye, sonra $T$ aracılığıyla $U$'ya çekeriz.

## Dual dönüşümün çekirdeği

$T'$ hangi fonksiyonelleri 0'a gönderir? $\psi \circ T = 0$ olanları, yani her $Tv$ vektöründe sıfır olanları.

::: proposition prop:dual-map-kernel (Dual dönüşümün çekirdeği)
Her $T \colon V \to W$ doğrusal dönüşümü için, boyuttan bağımsız olarak,
$$ \ker T' = (\operatorname{im} T)^0 . $$ {#eq:dual-kernel}
:::

::: proof
$T'(\psi) = 0$, $V$ içindeki her $v$ için $\psi(Tv) = 0$ demektir, yani $\psi$, $\operatorname{im} T$ üzerinde sıfırdır.
:::

::: lean prop:dual-map-kernel
:::

Dolayısıyla ancak ve ancak $\operatorname{im} T$'nin sıfırlayanı 0 ise, yani $T$ örtense $T'$ birebirdir. Burada, $W$'den farklı bir alt uzayın sıfırlayanının sıfırdan farklı olduğunu kullanırız. Bunu @prop:dual-annihilator-match ispatının ilk adımı her boyutta gösterir. Düzeyi 2 olan bir alıştırma ayna ifadeyi ister: ancak ve ancak $T$ birebir ise $T'$ örtendir.

::: example ex:dual-map-derivative (Türevin duali)
$D$, derecesi en çok 2 olan polinomların $\mathcal{P}_2$ uzayında türev dönüşümü olsun. O zaman $D'(\operatorname{ev}_0)$, $p \mapsto p'(0)$ fonksiyonelidir ve $I(p) = \int_0^1 p$ için $D'(I)$, $p \mapsto \int_0^1 p' = p(1) - p(0)$ fonksiyonelidir. Yani $D'(I) = \operatorname{ev}_1 - \operatorname{ev}_0$: analizin temel teoremi bir dual dönüşüm hakkında bir önermedir. $D$'nin görüntüsü $\mathcal{P}_1$'dir, bu yüzden $\ker D'$, $\mathcal{P}_1^0$'dır; bu da $x^2$'nin katsayısını okuyan fonksiyonelin gerdiği doğrudur.
:::

::: check chk:dual-map
1. $T(x, y) = (2x - y, x + 3y)$ ve $\psi(u, v) = u + v$ olsun. $T'(\psi)$'yi bulun.
2. Bir $A$ matrisi $3 \times 5$ boyutludur. $x \mapsto Ax$ dönüşümünün duali hangi uzaylar arasında gider ve dual standart tabanlardaki matrisi nedir?
3. $T$ sıfır dönüşümse $T'$ nedir?
:::

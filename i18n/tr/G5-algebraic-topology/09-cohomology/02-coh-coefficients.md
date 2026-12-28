---
title: "Tensör çarpımları ve katsayılar"
source: content/G5-algebraic-topology/09-cohomology/02-coh-coefficients.md
source_hash: "7f6e5587"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım değişmeli grupların tensör çarpımını ve katsayılı homolojiyi tanımlar ve $H_n(\mathbb{R}P^2; \mathbb{Z}/2)$'yi hesaplar.

## Değişmeli grupların tensör çarpımı

A2'deki gibi (@def:tp-bilinear), değişmeli grupların bir $\beta \colon A \times B \to C$ dönüşümü, öteki değişken sabitken her değişkende bir homomorfizma ise *çift doğrusal*dır.

::: definition def:coh-tensor (Değişmeli grupların tensör çarpımı)
$A$ ve $B$ değişmeli gruplar olsun. $F$, tabanı $(a, b) \in A \times B$ ikilileri olan serbest Abel grubu olsun ve $R \subseteq F$ şu elemanların ürettiği alt grup olsun:
$$ (a + a', b) - (a, b) - (a', b) , \qquad (a, b + b') - (a, b) - (a, b') . $$
$A$ ile $B$'nin tensör çarpımı $A \otimes B = F / R$'dir. $(a, b)$'nin sınıfı $a \otimes b$ ile gösterilir.
:::

::: lean def:coh-tensor
:::

Buna **değişmeli grupların tensör çarpımı** (tensor product of abelian groups) denir. Bu, A2'nin inşasıdır (@def:tp-tensor-product), cismin yerinde $\mathbb{Z}$ vardır. $(a, b) \mapsto a \otimes b$ dönüşümü, $R$'nin seçimi gereğince çift doğrusaldır. $A \otimes B$'nin her elemanı sonlu bir $\sum_i a_i \otimes b_i$ toplamıdır ve her $n$ tam sayısı için $(n a) \otimes b = n (a \otimes b) = a \otimes (n b)$'dir. Özellikle $0 \otimes b = a \otimes 0 = 0$'dır.

A2'deki gibi (@thm:tp-universal), her $\beta \colon A \times B \to C$ çift doğrusal dönüşümü için $\bar{\beta}(a \otimes b) = \beta(a, b)$ olan tek bir $\bar{\beta} \colon A \otimes B \to C$ homomorfizması vardır. $f \colon A \to A'$ ve $g \colon B \to B'$ homomorfizmaları için bu, $a \otimes b \mapsto f(a) \otimes g(b)$ olan $f \otimes g \colon A \otimes B \to A' \otimes B'$ dönüşümünü verir.

::: lemma lem:coh-tensor-rules (Tensör çarpımlarının kuralları)
$A$, $A'$ ve $B$ değişmeli gruplar ve $n \ge 1$ olsun.

1. $k \otimes b \mapsto k b$ ile $\mathbb{Z} \otimes B \cong B$'dir.
2. $(A \oplus A') \otimes B \cong (A \otimes B) \oplus (A' \otimes B)$'dir ve aynısı herhangi bir gruplar ailesinin direkt toplamı için de geçerlidir.
3. $[k] \otimes b \mapsto k b + n B$ ile $\mathbb{Z}/n \otimes B \cong B / n B$'dir.
4. $a \otimes b \mapsto b \otimes a$ ile $A \otimes B \cong B \otimes A$'dır.
:::

::: proof
1. $(k, b) \mapsto k b$ dönüşümü çift doğrusaldır, dolayısıyla $\mu \colon \mathbb{Z} \otimes B \to B$'yi verir. $b \mapsto 1 \otimes b$ dönüşümü bir $B \to \mathbb{Z} \otimes B$ homomorfizmasıdır. İki bileşke de birim dönüşümdür: $\mu(1 \otimes b) = b$'dir ve her üreteç için $k \otimes b = 1 \otimes k b$'dir.
2. $((a, a'), b) \mapsto (a \otimes b, a' \otimes b)$ çift doğrusal dönüşümü sağ tarafa giden bir dönüşüm verir. İçerme dönüşümlerinin indüklediği $A \otimes B \to (A \oplus A') \otimes B$ ve $A' \otimes B \to (A \oplus A') \otimes B$ dönüşümleri geri dönen bir dönüşüm verir. İki bileşke de üreteçleri sabit bırakır. Bir $(A_i)$ ailesi için $\bigoplus_i A_i$'nin bir elemanının yalnızca sonlu sayıda bileşeni sıfırdan farklıdır ve aynı ispat işler.
3. $([k], b) \mapsto k b + n B$ dönüşümü iyi tanımlıdır, çünkü $k$ ve $k + n$, farkı $n b \in n B$ olan değerler verir. Çift doğrusaldır, dolayısıyla bir $\mathbb{Z}/n \otimes B \to B / n B$ dönüşümü verir. $[1] \otimes n b = [n] \otimes b = 0$ olduğundan $b \mapsto [1] \otimes b$ dönüşümü $n B$'yi $0$'a gönderir. Demek ki geri dönen bir dönüşüm verir ve iki bileşke de üreteçleri sabit bırakır.
4. $(a, b) \mapsto b \otimes a$ dönüşümü çift doğrusaldır, ters yöndeki dönüşüm de öyledir.
:::

::: lean lem:coh-tensor-rules
:::

Demek ki sonlu üreteçli iki değişmeli grubun tensör çarpımı, devirli çarpanlarından elde edilir (@thm:fab-structure). Kural 3 gereğince, $d = \gcd(m, n)$ olmak üzere, $\mathbb{Z}/m \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n) \cong \mathbb{Z}/d$'dir. Ayrıca $\mathbb{Q} = n \mathbb{Q}$ olduğundan $\mathbb{Q} \otimes \mathbb{Z}/n = 0$'dır ve kural 1 ve 2 gereğince $\mathbb{Z}^m \otimes \mathbb{Z}^k \cong \mathbb{Z}^{m k}$'dir.

Tensör çarpımı birebir dönüşümleri korumaz. $\mathbb{Z}$ üzerinde $2$ ile çarpma birebirdir, ama $\mathbb{Z}/2$ ile tensör çarpımı alındığında $\mathbb{Z}/2$ üzerinde $2$ ile çarpma, yani sıfır dönüşümü olur. Tamlığın öteki yarısını ise korur.

::: lemma lem:coh-right-exact (Tensör çarpımı sağdan tamdır)
$A' \xrightarrow{i} A \xrightarrow{j} A'' \to 0$ tam olsun ve $B$ değişmeli bir grup olsun. O zaman $A' \otimes B \xrightarrow{i \otimes 1} A \otimes B \xrightarrow{j \otimes 1} A'' \otimes B \to 0$ tamdır. $0 \to A' \to A \to A'' \to 0$ parçalanan bir tam dizi ise $0 \to A' \otimes B \to A \otimes B \to A'' \otimes B \to 0$ dizisi de öyledir.
:::

::: proof
$j(a) = a''$ olduğunda $a'' \otimes b = j(a) \otimes b$ olduğundan $j \otimes 1$ dönüşümü örtendir. Ayrıca $(j \otimes 1)(i \otimes 1) = j i \otimes 1 = 0$'dır. $Q$, $A \otimes B$'nin $i \otimes 1$'in görüntüsüne göre bölüm grubu olsun; böylece $j \otimes 1$ bir $\bar{j} \colon Q \to A'' \otimes B$ dönüşümü indükler. $\bar{j}$'nin bir tersini kuruyoruz. $a'' \in A''$ ve $b \in B$ için $j(a) = a''$ olan bir $a$ seçin ve $(a'', b)$'yi $a \otimes b$'nin $Q$'daki sınıfına gönderin. Başka bir seçim $a + i(a')$'dür ve $a \otimes b$'yi, görüntünün bir elemanı olan $i(a') \otimes b$ kadar değiştirir. Demek ki dönüşüm iyi tanımlıdır ve çift doğrusaldır. İndüklediği homomorfizma üreteçler üzerinde $\bar{j}$'nin tersidir. Demek ki $\bar{j}$ bir izomorfizmadır ve $j \otimes 1$'in çekirdeği $i \otimes 1$'in görüntüsüdür.

Parçalanan bir dizi için $i$ ve $j$ içerme dönüşümü ve izdüşüm olmak üzere $A \cong A' \oplus A''$'dür ve @lem:coh-tensor-rules lemmasının 2. kuralı iddiayı verir.
:::

::: lean lem:coh-right-exact
:::

## Katsayılı homoloji

$C$ bir zincir kompleksi ve $G$ değişmeli bir grup olsun. $C_n \otimes G$ grupları $\partial \otimes 1$ dönüşümleriyle bir $C \otimes G$ zincir kompleksi oluşturur, çünkü $(\partial \otimes 1)(\partial \otimes 1) = \partial \partial \otimes 1 = 0$'dır. Bunun homolojisine, katsayıları $G$'de olan **katsayılı homoloji** (homology with coefficients) denir ve $H_n(C; G)$ ile gösterilir. Bir $X$ uzayı için $C_n(X; G) = C_n(X) \otimes G$ yazarız ve şöyle alırız:
$$ H_n(X; G) = H_n(C(X) \otimes G) , \qquad H_n(X, A; G) = H_n(C(X, A) \otimes G) . $$ {#eq:coh-coefficients}
$C_n(X)$ tekil simpleksler üzerinde serbest olduğundan, @lem:coh-tensor-rules lemmasının 1. ve 2. kuralları $C_n(X; G)$'yi, katsayıları $G$'de olan tekil simplekslerin sonlu $\sum_i g_i \sigma_i$ toplamlarıyla özdeşleştirir. Sınır, $\partial \sigma$ @eq:shom-singular-boundary eşitliğindeki gibi olmak üzere, $\partial (g \sigma) = g \, \partial \sigma$'dır. Bir $f \colon X \to Y$ dönüşümü, $f_\sharp \otimes 1$ zincir dönüşümünü ve $H_n(X; G)$ üzerindeki $f_*$ dönüşümünü verir.

Bölüm 6 ve 7'nin sonuçları katsayılarla da, aynı ispatlarla geçerlidir: bir $s$ zincir homotopisi $s \otimes 1$'i verir ve zincirlerin parçalanan dizileri $\otimes G$'den sonra da tam kalır (@lem:coh-right-exact).

$\mathbb{Z}/2$ üzerinde bir zincir sonlu bir simpleksler kümesidir ve sınırı, tek sayıda kez geçen yüzlerin kümesidir.

## İki modülünde projektif düzlem

$\mathbb{R}P^2$'nin Kısım 6.3'teki Delta kompleksini alın (@prop:shom-rp2). $v$ ve $w$ olmak üzere iki köşesi, $a$, $b$, $c$ olmak üzere üç ayrıtı ve $\sigma$ ve $\tau$ olmak üzere iki üçgeni vardır ve sınırlar şunlardır:
$$ \partial \sigma = b - a + c , \quad \partial \tau = a - b + c , \quad \partial a = \partial b = w - v , \quad \partial c = 0 . $$ {#eq:coh-rp2-boundary}

::: proposition prop:coh-rp2 (Katsayıları $\mathbb{Z}/2$'de olan projektif düzlem) {lean="none: the statement uses simplicial homology with coefficients, which this library has not defined yet"}
Bu Delta kompleksi için $n = 0, 1, 2$ iken $H^\Delta_n(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve $n \ge 3$ için gruplar $0$'dır. $2$ derecesindeki sınıf $\sigma + \tau$'nun sınıfıdır.
:::

::: proof
$2$ modülünde sınırlar $\partial \sigma = \partial \tau = a + b + c$, $\partial a = \partial b = v + w$ ve $\partial c = 0$'dır. $2$ derecesinde çevrimler $0$ ve $\sigma + \tau$'dur, dolayısıyla $H_2 \cong \mathbb{Z}/2$'dir. $1$ derecesinde $x a + y b + z c$ çevrimleri, $\mathbb{Z}/2$'de $x + y = 0$ olanlardır. Bunlar, tabanı $a + b$ ve $c$ olan, $\mathbb{Z}/2$ üzerinde $2$ boyutlu bir uzay oluşturur. Sınırlar $a + b + c$'nin gerdiği doğruyu oluşturur. Demek ki $H_1$'in boyutu $2 - 1 = 1$'dir ve onu $c$'nin sınıfı üretir. $0$ derecesinde sınırları $v + w$ gerer, dolayısıyla $H_0 \cong (\mathbb{Z}/2)^2 / \langle v + w \rangle \cong \mathbb{Z}/2$'dir.
:::

$H_n(\mathbb{R}P^2) \cong \mathbb{Z}, \mathbb{Z}/2, 0$ tam sayı katsayılı grupları, $\mathbb{Z}/2$ ile tensör çarpımı alındığında $\mathbb{Z}/2, \mathbb{Z}/2, 0$ verir. Demek ki $H_2(\mathbb{R}P^2; \mathbb{Z}/2)$, $H_2(\mathbb{R}P^2) \otimes \mathbb{Z}/2$ değildir. Yeni $\sigma + \tau$ sınıfı $2$ modülünde bir çevrimdir, ama tam sayılarla sınırı $2 c$'dir. Kısım 9.5 bu etkiyi, sıradaki kısmın $\operatorname{Tor}$ grubuyla ölçer.

::: check chk:coh-coefficients
1. $\mathbb{Z}/4 \otimes \mathbb{Z}/6$ ve $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6$'yı hesaplayın.
2. $\mathbb{Z} \otimes \mathbb{Z}/2$'de $2 \otimes 1 = 0$ mıdır? $2 \mathbb{Z} \subseteq \mathbb{Z}$ olmak üzere, $2 \mathbb{Z} \otimes \mathbb{Z}/2$'de $2 \otimes 1 = 0$ mıdır?
3. Bir köşeli ve bir ayrıtlı Delta kompleksinden $H_n(S^1; \mathbb{Z}/2)$'yi hesaplayın.
:::

---
title: Wedderburn'ün küçük teoremi
source: content/A6-modules/13-central-simple-algebras/06-csa-little-wedderburn.md
source_hash: "78cc5704"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde değişmeli olmayan bir bölme cebiri vardır: kuaterniyonlar. Sonlu bir cisim üzerinde böyle bir cebir yoktur. Bu kısım bunu iki kez ispatlar, bir kez sınıf denklemiyle, bir kez de maksimal alt cisimlerle. Sonra $\mathbb{F}_p$ üzerindeki her kuaterniyon cebirini bir algoritmayla parçalar.

::: theorem thm:csa-little-wedderburn (Wedderburn'ün küçük teoremi)
Her sonlu bölme halkası değişmelidir, yani bir cisimdir.
:::

::: lean thm:csa-little-wedderburn
:::

Bu teoreme **Wedderburn'ün küçük teoremi** (Wedderburn's little theorem) denir [@wedderburn1905]. A4, @exr:rng-wedderburn olarak yönlendirmeli bir ispat verdi ve aşağıdaki ispat aynı yolu izler.

## Sayarak bir ispat

$D$, merkezi $Z$ olan sonlu bir bölme halkası olsun. O zaman $Z$, $q \geq 2$ elemanlı bir cisimdir ve $D$, $Z$ üzerinde bir $n$ boyutlu vektör uzayıdır, dolayısıyla $|D| = q^n$ olur. $x \in D$ için $C_D(x) = \{ y \in D : xy = yx \}$ merkezleyeni, $Z$'yi içeren bir bölme halkasıdır, bu yüzden bir $d = d(x)$ için $|C_D(x)| = q^{d}$ olur. $x \notin Z$ ise $C_D(x)$, $Z$'yi ve $x$'i içerir, dolayısıyla $d > 1$ olur. Ayrıca $x$ merkezî olmadığından $d < n$ olur.

**Adım 1: $d$, $n$'yi böler.** $D$ halkası, $C_D(x)$ bölme halkası üzerinde bir $e$ boyutlu sol vektör uzayıdır. Bu yüzden $q^n = (q^d)^e$ ve $n = de$ olur.

**Adım 2: sınıf denklemi.** @thm:act-class-equation teoremini $G = D^\times$ grubuna uygulayın. Bu grubun merkezi $q - 1$ elemanlı $Z^\times$ grubudur ve $x$'in $G$ içindeki merkezleyeni $C_D(x)^\times$ grubudur. Böylece şu eşitlik elde edilir:
$$ q^n - 1 = (q - 1) + \sum_{i=1}^{m} \frac{q^n - 1}{q^{d_i} - 1} , $$ {#eq:csa-class-equation}
burada her $d_i$, $n$'yi böler ve $1 < d_i < n$ olur.

**Adım 3: her terimi bölen bir polinom.** $n \geq 1$ için şu polinomu tanımlayın:
$$ \Phi_n(t) = \prod_{\zeta} (t - \zeta) , $$
burada çarpım, çarpmaya göre mertebesi tam olarak $n$ olan karmaşık $\zeta$ sayıları üzerindendir. $t^n - 1$ polinomunun her kökünün mertebesi $n$'yi böler, dolayısıyla $t^n - 1 = \prod_{e \mid n} \Phi_e(t)$ olur. $n$ üzerinden tümevarımla $\Phi_n$ tam sayı katsayılıdır: $\Phi_n$, $t^n - 1$ polinomunun monik ve tam sayı katsayılı $\prod_{e \mid n,\, e < n} \Phi_e$ polinomuna bölünmesiyle elde edilir ve monik bir polinoma uzun bölme $\mathbb{Z}[t]$ içinde kalır. Bir $p$ asalı için $\Phi_p(t) = t^{p-1} + \dots + t + 1$ olur, tıpkı @prop:irrt-cyclotomic-prime önermesindeki gibi.

$d \mid n$ ve $d < n$ olsun. $t^d - 1$ polinomunun $\Phi_e$ çarpanlarında $e \mid d$ olur, bu yüzden bunlar $t^n - 1$ polinomunun $\Phi_n$ dışındaki çarpanları arasında yer alır. Dolayısıyla şu eşitlik geçerlidir:
$$ \frac{t^n - 1}{t^d - 1} = \Phi_n(t) \cdot \prod_{e \mid n,\ e \nmid d,\ e < n} \Phi_e(t) , $$
bu yüzden $\Phi_n(q)$, $(q^n - 1)/(q^d - 1)$ tam sayısını böler. Aynı zamanda $q^n - 1$ sayısını da böler. @eq:csa-class-equation eşitliğinden, $\Phi_n(q)$ tam sayısı $q - 1$'i böler.

**Adım 4: sınır.** $n \geq 2$ olsun ve $|\zeta| = 1$ olan bir $\zeta \neq 1$ alın. O zaman $\operatorname{Re} \zeta < 1$ ve $|q - \zeta|^2 = q^2 - 2q \operatorname{Re}\zeta + 1 > (q - 1)^2$ olur. Böylece $|\Phi_n(q)|$, $q - 1 \geq 1$ sayısından büyük çarpanların çarpımıdır ve $|\Phi_n(q)| > q - 1$ olur. Bu, Adım 3 ile çelişir. Demek ki $n = 1$ ve $D = Z$ olur.

::: example ex:csa-class-equation (Sağlanamayan bir sınıf denklemi)
Merkezi $\mathbb{F}_2$ olan ve $2^6 = 64$ elemanı bulunan bir bölme halkası olduğunu varsayalım. Olası $d_i$ değerleri $2$ ve $3$'tür, bu yüzden @eq:csa-class-equation eşitliği, $a, b \geq 0$ tam sayıları için $63 = 1 + 21a + 9b$ olurdu. Burada $\Phi_6(t) = t^2 - t + 1$ ve $\Phi_6(2) = 3$ olur. $3$ sayısı $63$, $21$ ve $9$'u böler, dolayısıyla $1$'i de bölmesi gerekirdi. Böyle bir halka yoktur.
:::

@fig:csa-class-equation, $q = 2, 3$ ve küçük $n$ değerleri için $|\Phi_n(q)|$ ile $q - 1$'i karşılaştırır.

::: figure fig:csa-class-equation {fig=a6-csa-class-equation width=0.95}
$n = 2, \dots, 6$ için $\Phi_n(q)$ değerleri, solda $q = 2$, sağda $q = 3$, logaritmik ölçekte. Kesikli çizgi $q - 1$ değeridir. Her değer çizginin üstündedir: $q = 2$ için değerler $3, 7, 5, 31, 3$, $q = 3$ için $4, 13, 10, 121, 7$'dir.
:::

## Maksimal alt cisimlerle bir ispat

$D$ ve $Z = \mathbb{F}_q$ yukarıdaki gibi olsun. @prop:csa-dimension-square gereğince $\dim_Z D = n^2$ olur. Her $x \in D$ bir maksimal alt cisimde yer alır, çünkü $Z[x]$ bir cisimdir (@prop:csa-maximal-subfield ispatındaki gibi) ve onu içeren en büyük boyutlu alt cisim maksimaldir. @prop:csa-maximal-subfield gereğince her maksimal $K$ alt cismi için $[K : Z] = n$ olur. Bu yüzden bunlardan herhangi ikisi, $K$ ve $K'$, $Z$ üzerinde $t^{q^n} - t$ polinomunun parçalanma cisimleridir ve $Z$ üzerinde izomorftur. @thm:csa-skolem-noether gereğince, bir tersinir $u$ elemanı için $K' = uKu^{-1}$ olur. Böylece $G = D^\times$ grubu, $H = K^\times$ alt grubunun eşleniklerinin birleşimidir.

$n \geq 2$ ise $H$'nin $G$ içindeki indeksi bir $m \geq 2$ sayısıdır. $uHu^{-1}$ eşleniği yalnızca $uH$ yan kümesine bağlıdır, dolayısıyla en çok $m$ eşlenik vardır. Her birinin $|H|$ elemanı vardır ve hepsi $1$'i içerir. Birleşimlerinin en çok $m(|H| - 1) + 1 = |G| - m + 1 < |G|$ elemanı vardır. Bu bir çelişkidir. Demek ki $n = 1$ ve $D = Z$ olur.

## Sonlu bir cismin Brauer grubu

$\mathbb{F}_q$ üzerindeki merkezî bir bölme cebiri sonlu bir bölme halkasıdır, dolayısıyla @thm:csa-little-wedderburn gereğince bir cisimdir ve merkezi olan $\mathbb{F}_q$'ya eşittir. Böylece şu eşitlik vardır:
$$ \operatorname{Br}(\mathbb{F}_q) = 0 , $$
ve $\mathbb{F}_q$ üzerindeki her merkezî basit cebir bir $M_n(\mathbb{F}_q)$ matris halkasıdır. $q = p$ tek sayı ise her $(a, b)_{\mathbb{F}_p}$ cebiri $M_2(\mathbb{F}_p)$'dir. $x + yi + j$ elemanının normu, @eq:csa-norm eşitliğinden $x^2 - ay^2 - b$ olur. $x \in \mathbb{F}_p$ için $x^2$ kareleri $(p + 1)/2$ değer alır, $b + ay^2$ elemanları da öyle. $(p + 1)/2 + (p + 1)/2 > p$ olduğundan iki küme kesişir ve normun bir sıfırı vardır. Sonraki algoritma bunu matrislere çevirir.

::: algorithm alg:csa-split (Bir asal cisim üzerinde kuaterniyon cebirini parçalamak) {lean="none: the method needs a solution of a quadratic equation over a prime field and explicit matrices with the quaternion relations, a long computation that is not in Lean yet"}
Girdi: tek sayı olan bir $p$ asalı ve $a, b \neq 0$ olan $a, b \in \mathbb{F}_p$. Çıktı: $x^2 - ay^2 = b$ sağlayan $x, y \in \mathbb{F}_p$ ve $i \mapsto I$, $j \mapsto J$ olacak biçimde bir $(a, b)_{\mathbb{F}_p} \to M_2(\mathbb{F}_p)$ izomorfizması veren $I, J \in M_2(\mathbb{F}_p)$ matrisleri.

1. $x = 0, 1, \dots, p - 1$ ve $y = 0, 1, \dots, p - 1$ için: $x^2 - ay^2 = b$ sağlayan ilk ikilide durun
2. $I = \begin{bmatrix} 0 & a \\ 1 & 0 \end{bmatrix}$ ve $J = \begin{bmatrix} x & -ay \\ y & -x \end{bmatrix}$ olsun
3. $I^2 = a$, $J^2 = b$ ve $IJ = -JI$ eşitliklerini kontrol edin; $x, y, I, J$ değerlerini döndürün
:::

Adım 1, sayma argümanı gereğince en çok $p^2$ denemeden sonra biter. Adım 2'de $J^2 = (x^2 - ay^2) \cdot 1 = b$ ve $IJ = \begin{bmatrix} ay & -ax \\ x & -ay \end{bmatrix} = -JI$ olur. Böylece @lem:csa-quaternion-maps dönüşümü verir ve dönüşüm @prop:csa-quaternion-simple gereğince birebirdir. $a = b = -1$ için matrisler @eq:csa-fp-matrices eşitliğindekilerdir. `examples/A6/quaternion` içindeki `Split` fonksiyonu algoritmayı izler.

Testleri onu $p < 60$ koşulunu sağlayan, tek sayı olan her asal ve birçok $a, b$ ikilisi için çalıştırır; kontrolün her testinin başarısız olduğunu görmek için kontrole yanlış bir $I$, yanlış bir $J$ ve yanlış bir sıfır verir. @exr:csa-compute-split alıştırması $p < 50$ için sıfırlar tablosunu ister.

::: check chk:csa-little-wedderburn
1. $\Phi_4(t)$ ve $\Phi_4(3)$ değerlerini bulun.
2. Merkezi $\mathbb{F}_3$ ve boyutu $4$ olan bir bölme halkasının sağlaması gereken @eq:csa-class-equation sınıf denklemini yazın ve sağlanamadığını gösterin.
3. $x^2 - 2y^2 = 3$ sağlayan $x, y \in \mathbb{F}_5$ elemanlarını bulun.
:::

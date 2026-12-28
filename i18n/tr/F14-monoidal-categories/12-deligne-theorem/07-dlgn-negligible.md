---
title: İhmal edilebilir morfizmalar
source: content/F14-monoidal-categories/12-deligne-theorem/07-dlgn-negligible.md
source_hash: "b4fc5f77"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t = 1$ olsun ve $e \colon X \to X$, @ex:dlgn-standard içindeki iki bloklu diyagram olsun. O zaman $e - 1 \neq 0$'dır. Bir iz bu morfizmayı görebilir mi? $e^2 = e$ ve $\operatorname{tr}(e) = \operatorname{tr}(1) = 1$'dir, dolayısıyla $g = 1$ ve $g = e$ için $\operatorname{tr}(g(e - 1)) = 0$ olur; bu ikisi $\operatorname{End}(X)$'in bir tabanıdır. $S_1$'in temsillerine giden funktör bu morfizmayı $0$'a gönderir. Böyle bütün morfizmaları $0$'a gönderirsek ne elde ederiz?

::: definition def:dlgn-tensor-ideal (Tensör ideali)
$\mathcal{C}$, bir $K$ cismi üzerinde bir doğrusal monoidal kategori olsun. $\mathcal{C}$'nin bir $\mathcal{J}$ **tensör ideali** (tensor ideal), bütün $X, Y$ nesneleri için birer $\mathcal{J}(X, Y) \subseteq \operatorname{Hom}(X, Y)$ alt uzayından oluşur; öyle ki her $f \in \mathcal{J}(X, Y)$ için

- $X$'e giden bütün $h$ ve $Y$'den çıkan bütün $g$ morfizmaları için $g f h$, $\mathcal{J}$'nin içindedir;
- her $Z$ nesnesi için $f \otimes 1_Z$ ve $1_Z \otimes f$, $\mathcal{J}$'nin içindedir.

$\mathcal{C} / \mathcal{J}$ *bölümü*nün nesneleri $\mathcal{C}$'nin nesneleri, morfizmaları ise $\operatorname{Hom}(X, Y) / \mathcal{J}(X, Y)$'dir.
:::

$f \otimes g = (f \otimes 1)(1 \otimes g)$ olduğundan bileşke ve $\otimes$ sınıflar üzerinde iyi tanımlıdır. $\mathcal{C}$'nin birleştiricisi, dualleri, bir pivotal yapısı ve bir simetrisi bölümünkileri verir ve eşitlikleri doğru kalır. $K$-doğrusal, güçlü monoidal bir funktörün çekirdeği bir tensör idealidir. $1_I \in \mathcal{J}$ ise bütün $1_X = 1_I \otimes 1_X$'ler $\mathcal{J}$'nin içindedir ve $\mathcal{J}$ her morfizmayı içerir. $1_I \notin \mathcal{J}$ ise $\mathcal{J}$ *öz*dür.

::: definition def:dlgn-negligible (İhmal edilebilir morfizma)
Bir küresel kategorinin bir $f \colon X \to Y$ morfizması için, bütün $g \colon Y \to X$'lerde $\operatorname{tr}(g f) = 0$ ise $f$ bir **ihmal edilebilir morfizma**dır (negligible morphism).
:::

::: theorem thm:dlgn-negligible (En büyük öz tensör ideali)
$\mathcal{C}$, $\operatorname{End}(I) = K$ olan ve $K$ üzerinde bir doğrusal monoidal kategori olan bir küresel kategori olsun. İhmal edilebilir morfizmalar bir $\mathcal{N}$ öz tensör ideali oluşturur ve $\mathcal{N}$, $\mathcal{C}$'nin her öz tensör idealini içerir. $\mathcal{C} / \mathcal{N}$'de yalnızca $0$ ihmal edilebilirdir.
:::

::: proof
*$\mathcal{N}$ bir tensör idealidir.* İz doğrusaldır, dolayısıyla $\mathcal{N}(X, Y)$ bir alt uzaydır. $f \colon X \to Y$ ihmal edilebilir olsun. $h \colon X' \to X$, $k \colon Y \to Y'$ ve $g \colon Y' \to X'$ için @prop:rgpv-trace-rules içindeki madde 1, $\operatorname{tr}(g k f h) = \operatorname{tr}((h g k) f) = 0$ verir. $g \colon Y \otimes Z \to X \otimes Z$ için $Z$ ipini kapatırız. @lem:dlgn-partial-trace içindeki madde 2 ve 1 gereğince
$$ \operatorname{tr}(g \circ (f \otimes 1_Z)) = \operatorname{tr}(\operatorname{ptr}_Z(g \circ (f \otimes 1_Z))) = \operatorname{tr}(\operatorname{ptr}_Z(g) \circ f) = 0 . $$
$1_Z \otimes f$ için $Z$'yi solda kapatırız. Lemmanın ayna görüntüsü sol iz için geçerlidir ve kategori küreseldir, dolayısıyla sol iz $\operatorname{tr}$'dir. Son olarak $\operatorname{tr}(1_I) = 1$'dir, dolayısıyla $\mathcal{N}$ özdür.

*En büyüğüdür.* $\mathcal{J}$ bir öz tensör ideali, $f \in \mathcal{J}(X, Y)$ ve $g \colon Y \to X$ olsun. $g f$'nin izi, $g f \otimes 1_{X^*}$ ile bir bileşkedir, dolayısıyla $\mathcal{J}(I, I)$'nın içindedir. Bu, $\operatorname{End}(I) = K$'nin $1_I$'yı içermeyen bir alt uzayıdır, dolayısıyla $0$'dır. Buna göre $f$ ihmal edilebilirdir.

*Bölüm.* $\mathcal{C} / \mathcal{N}$'ye giden funktör izleri korur. $f$'nin sınıfı orada ihmal edilebilirse bütün $g$'ler için $\operatorname{tr}(g f) = 0$ ve $f \in \mathcal{N}$ olur.
:::

::: example ex:dlgn-natural-quotient (Bir doğal sayıda Deligne kategorisi)
$K$'nin karakteristiği 0 ve $t = n$ olsun. @cor:dlgn-interpolation içindeki $F \colon \operatorname{Rep}(S_t) \to \operatorname{Rep}_K(S_n)$ funktörü tamdır ve izleri korur. Demek ki $f$ ancak ve ancak $F(f)$ ihmal edilebilirse ihmal edilebilirdir. $\operatorname{Rep}_K(S_n)$'de bu yalnızca $0$ için geçerlidir: $a \colon V \to W$, $0$ değilse @thm:rphf-maschke gereğince bir $b \colon W \to V$ vardır; öyle ki $b a$, $\ker a$'nın bir tümleyeni üzerine bir izdüşümdür. İzi $a$'nın rankıdır ve bu, $K$ içinde $0$ değildir. Demek ki $F$'nin çekirdeği $\mathcal{N}$'dir ve $F$ bir $\operatorname{Rep}(S_t) / \mathcal{N} \simeq \operatorname{Rep}_K(S_n)$ denkliği verir.
:::

## Bölüm yarı basittir

$0$ olmayan ve sıfırdan farklı iki nesnenin direkt toplamı olmayan bir nesneye *ayrışmaz* denir.

::: theorem thm:dlgn-semisimplification (Yarı basitleştirme)
$\mathcal{C}$, @thm:dlgn-negligible içindeki gibi olsun. Ayrıca $\mathcal{C}$'nin sonlu direkt toplamları olduğunu ve idempotentlerinin parçalandığını, bütün $\operatorname{Hom}(X, Y)$ uzaylarının sonlu boyutlu olduğunu ve her nilpotent endomorfizmanın izinin $0$ olduğunu varsayın. O zaman:

1. $\mathcal{C} / \mathcal{N}$ kategorisi bir Abel kategorisidir ve her nesne basit nesnelerin sonlu bir direkt toplamıdır;
2. $\mathcal{C}$'nin ayrışmaz bir $X$ nesnesi, $1_X$ ihmal edilebilirse $\mathcal{C} / \mathcal{N}$'de $0$, aksi hâlde basit olur. Bu, $\mathcal{C}$'nin $1_X \notin \mathcal{N}$ olan ayrışmaz nesnelerinin izomorfizma sınıfları ile $\mathcal{C} / \mathcal{N}$'nin basit nesnelerininkiler arasında birebir bir eşleme verir;
3. $\operatorname{End}(X)$, $K$ ile bir nilpotent idealin toplamı ise $1_X$ ancak ve ancak $\dim X = 0$ ise ihmal edilebilirdir.
:::

$\mathcal{C} / \mathcal{N}$ kategorisine $\mathcal{C}$'nin **yarı basitleştirme**si (semisimplification) denir.

::: proof
$A = \operatorname{End}_{\mathcal{C}}(X)$ ve $R$ onun radikali, yani $A$'nın en büyük nilpotent ideali olsun. $r \in R$ ve $g \in A$ için $g r$ elemanı nilpotenttir, dolayısıyla $\operatorname{tr}(g r) = 0$ olur. Buna göre $R \subseteq \mathcal{N}(X, X)$'tir ve $\overline{A} = A / \mathcal{N}(X, X)$ cebiri, yarı basit $A / R$ cebirinin bir bölümüdür.

*Adım 1: ayrışmaz nesneler.* $\operatorname{End}(X)$ sonlu boyutlu olduğundan $\mathcal{C}$'nin her nesnesi ayrışmaz nesnelerin sonlu bir direkt toplamıdır. $X$ ayrışmaz olsun. $\mathcal{C}$'de idempotentler parçalanır, dolayısıyla $A$'nın yalnızca $0$ ve $1$ idempotentleri vardır. $R$ nilpotent olduğundan $A / R$'nin idempotentleri $A$'ya kaldırılır. Demek ki yarı basit $A / R$ cebirinin de yalnızca $0$ ve $1$ idempotentleri vardır ve bu cebir bir bölme cebiridir. $\overline{A}$ bölümü $0$ ya da $A / R$'dir. Ancak ve ancak $1_X \in \mathcal{N}$ ise $0$'dır.

*Adım 2: aralarındaki morfizmalar.* $X$ ve $Y$, $\mathcal{C}$'de ayrışmaz ve $1_X, 1_Y \notin \mathcal{N}$ olsun; $f \colon X \to Y$ de ihmal edilebilir olmayan bir morfizma olsun. $\operatorname{tr}(g f) = \operatorname{tr}(f g) \neq 0$ olan bir $g$ vardır. Demek ki $g f \notin R$'dir. $A$'nın $R$'nin içinde olmayan bir elemanı $R$ modülüne göre tersinirdir ve o zaman tersinirdir. Aynısı $\operatorname{End}(Y)$'deki $f g$ için de geçerlidir. Demek ki $f$, zaten $\mathcal{C}$'de bir izomorfizmadır.

*Adım 3: bölüm.* Adım 1 ve 2 gereğince $\mathcal{C} / \mathcal{N}$'nin her nesnesi, $D_i = \operatorname{End}(S_i)$ bir bölme cebiri olmak üzere, $S_i^{m_i}$ nesnelerinin bir toplamıdır. $i \neq j$ için $S_i$ ile $S_j$ arasında sıfırdan farklı bir morfizma yoktur. Demek ki bir morfizma, $D_i$'ler üzerinde matrislerin sonlu bir ailesidir. Satır indirgeme bir çekirdek ve bir koçekirdek verir ve her birebir matris bir çekirdek, her örten matris bir koçekirdektir. $S_i$'ler basittir. Bu, madde 1'dir; madde 2 ise adım 1 ve 2'nin içindedir.

*Madde 3.* $g \in \operatorname{End}(X)$'i, $c \in K$ ve $r$ nilpotent olmak üzere, $c + r$ olarak yazın. O zaman $\operatorname{tr}(g) = c \dim X$ olur.
:::

$\mathcal{C}$ kompakt kapalıysa bölüm de öyledir. $\mathsf{Vect}_K$'ye giden simetrik, güçlü monoidal, $K$-doğrusal bir funktör varsa nilpotent endomorfizmalar üzerindeki koşul sağlanır, çünkü böyle bir funktör izleri korur.

## Verlinde kategorisi

$K$, karakteristiği $p > 0$ olan bir cisim ve $\mathbb{Z}/p = \langle g \rangle$ olsun. @prop:modr-cyclic-p gereğince $\mathbb{Z}/p$'nin ayrışmaz temsilleri $J_1, \dots, J_p$'dir; burada $g$, $J_j = K[x] / ((x - 1)^j)$ üzerinde $x$ ile çarpma olarak etki eder. Bu, büyüklüğü $j$ ve özdeğeri 1 olan bir Jordan bloğudur. Endomorfizmaları $J_j$'nin elemanlarıyla çarpmalardır, yani $K$ ile bir nilpotent idealin toplamıdır. $K$ içindeki boyutu $j$'dir. Bu yalnızca $j = p$ için $0$'dır.

::: definition def:dlgn-verlinde (Verlinde kategorisi)
$K$, karakteristiği $p > 0$ olan bir cisim olsun. $\mathsf{Ver}_p$ **Verlinde kategorisi** (Verlinde category), $\operatorname{Rep}_K(\mathbb{Z}/p)$'nin yarı basitleştirmesidir. $J_j$'nin görüntüsü için $L_j$ yazarız.
:::

Demek ki $\mathsf{Ver}_p$, basit nesneleri $I = L_1, \dots, L_{p - 1}$ olan bir simetrik füzyon kategorisidir ve $L_p = 0$'dır. @fig:dlgn-jordan içindeki gibi, Jordan bloklarının çarpımlarına ihtiyacımız var.

::: lemma lem:dlgn-jordan-two (Büyüklüğü 2 olan blokla çarpımlar)
$1 \leq k < p$ için, $J_0 = 0$ olmak üzere, $J_2 \otimes J_k \cong J_{k - 1} \oplus J_{k + 1}$ olur.
:::

::: proof
$g$, $K[x, y]$ üzerinde $x \mapsto x$, $y \mapsto y + x$ yerine koymasıyla etki etsin ve $V_k$, derecesi $k - 1$ olan homojen polinomların uzayı olsun. $k \leq p$ için bu, $J_k$'nin bir kopyasıdır: boyutu $k$'dir ve $(g - 1)^{k - 1}$, $y^{k - 1}$'i $(k - 1)! \, x^{k - 1} \neq 0$'a gönderir. Şuna bakın:
$$ 0 \to V_{k - 1} \xrightarrow{ i } V_2 \otimes V_k \xrightarrow{ m } V_{k + 1} \to 0 , \qquad i(f) = x \otimes y f - y \otimes x f , \qquad m(a \otimes b) = a b . $$
Her iki dönüşüm de $g$ ile değişmelidir. $i$ için $x \otimes (y + x) - (y + x) \otimes x = x \otimes y - y \otimes x$ eşitliğini kullanırız. $i$ dönüşümü birebir, $m$ örtendir, $m i = 0$ ve $(k - 1) + (k + 1) = 2k$ olur. Demek ki dizi tamdır. Şimdi $h \in V_{k + 1}$ için $s(h) = x \otimes \partial_x h + y \otimes \partial_y h$ olsun. Zincir kuralı gereğince $\partial_x (g h) = g(\partial_x h) + g(\partial_y h)$ ve $\partial_y (g h) = g(\partial_y h)$ olur, dolayısıyla $s$, $g$ ile değişmelidir. $h$'nin derecesi $k$ olduğundan Euler formülü $m(s(h)) = k h$ der. $K$ içinde $k \neq 0$ olduğundan dizi parçalanır.
:::

::: figure fig:dlgn-jordan {fig=f14-dlgn-jordan width=0.95}
$p = 5$ için $J_r \otimes J_s$ çarpımları. Her kutu satırı bir Jordan bloğudur. Üstü çizili satırların uzunluğu 5'tir. $K$ içindeki boyutları $0$'dır ve $\mathsf{Ver}_5$'te sıfır olurlar.
:::

::: proposition prop:dlgn-verlinde-small (İlk üç Verlinde kategorisi)
$K$, karakteristiği $p$ olan bir cisim olsun.

1. $p = 2$ için $\mathsf{Ver}_2$ kategorisi, sonlu boyuta kısıtlanmış $\mathsf{Vect}_K$'ye denktir.
2. $p = 3$ için sonlu boyutlu süper uzayların $\mathsf{sVect}_K$ kategorisine denktir.
3. $p = 5$ için $X = L_3$ nesnesi $X \otimes X \cong I \oplus X$ sağlar. $\mathsf{Ver}_5$'ten sonlu boyutlu uzaylara ya da süper uzaylara giden $K$-doğrusal, güçlü monoidal hiçbir funktör yoktur.

Denklikler $K$-doğrusal, simetrik ve güçlü monoidaldir.
:::

::: proof
*Madde 1.* Tek basit nesne, $\operatorname{End}(I) = K$ olan $I$'dır. Demek ki $K^n \mapsto I^n$ bir denkliktir.

*Madde 2.* Basit nesneler $I$ ve $L = L_2$'dir. @lem:dlgn-jordan-two gereğince $J_2 \otimes J_2 \cong J_1 \oplus J_3$'tür, dolayısıyla bir $u \colon L \otimes L \to I$ izomorfizması vardır. $\operatorname{End}(L \otimes L) \cong K$ olduğundan $\sigma_{L, L}$ simetrisi bir $s$ skaleridir. @prop:dlgn-cycles gereğince $\dim L = \operatorname{tr}(\sigma_{L, L}) = s (\dim L)^2$ olur. $K$ içinde $\dim L = 2 = -1$'dir, dolayısıyla $s = -1$ olur. $V_0 \oplus V_1$'i $V_0 \otimes I \oplus V_1 \otimes L$'ye gönderir ve paritesi tek olan iki parçanın çarpımı için $u$'yu kullanırız. Paritesi tek olan üç parça için, birleştirici farkıyla, $u \otimes 1_L = 1_L \otimes u$ gerekir. Altıgen gereğince $\sigma_{L, L \otimes L} = s^2 = 1$'dir ve $\sigma$'nın $u$ için doğallığı bu eşitliği verir. $u \circ \sigma_{L, L} = -u$ olduğundan funktör simetriktir. Bir denkliktir, çünkü $I$ ve $L$ basit nesnelerdir ve endomorfizmaları $K$'dir.

*Madde 3.* Lemma gereğince $J_2 \otimes J_2 \cong J_1 \oplus J_3$, $J_2 \otimes J_3 \cong J_2 \oplus J_4$ ve $J_2 \otimes J_4 \cong J_3 \oplus J_5$ olur. $J_2 \otimes J_2 \otimes J_3$'ü iki yolla hesaplarız:
$$ J_3 \oplus (J_3 \otimes J_3) \cong J_2 \otimes (J_2 \oplus J_4) \cong J_1 \oplus J_3 \oplus J_3 \oplus J_5 . $$
Blokların sayıları tek olarak belirlidir, dolayısıyla $J_3 \otimes J_3 \cong J_1 \oplus J_3 \oplus J_5$ olur. $\mathsf{Ver}_5$'te son blok $0$'dır. İddiadaki gibi bir funktör $X$'i, $N$ taban vektörü olan ve $N^2 = 1 + N$ sağlayan bir uzaya gönderirdi. Hiçbir doğal sayının bu özelliği yoktur.
:::

$X$'in boyutu $3$'tür ve karakteristik 5'te $3^2 = 9 = 1 + 3$ olur. $X^{\otimes n}$ nesnesi $J_3^{\otimes n}$'nin görüntüsüdür, dolayısıyla uzunluğu en çok $3^n$'dir. Demek ki $\mathsf{Ver}_5$ bir simetrik füzyon kategorisidir, nesnelerinin büyümesi ılımlıdır ve bir süper grubun temsillerinin kategorisi değildir. @thm:dlgn-deligne ve @cor:dlgn-fusion içindeki “karakteristiği 0” sözleri gereklidir.

::: check chk:dlgn-negligible
1. @thm:dlgn-semisimplification ispatı, nilpotent endomorfizmaların izinin $0$ olmasını nerede kullanır?
2. $\operatorname{Rep}_K(\mathbb{Z}/p)$'de $0$ olmayan bir ihmal edilebilir $J_1 \to J_2$ morfizması bulun. $\mathsf{Ver}_p$'ye giden funktör iki yandan tam mıdır?
3. @fig:dlgn-jordan içinde $p = 5$ için $J_4 \otimes J_4$'ü okuyun. $\mathsf{Ver}_5$'in hangi nesnesi paritesi tek olan doğru gibi davranır?
:::

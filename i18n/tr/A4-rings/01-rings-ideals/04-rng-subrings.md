---
title: Alt halkalar
source: content/A4-rings/01-rings-ideals/04-rng-subrings.md
source_hash: "d9ef73e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss tam sayıları $\mathbb{C}$ içinde yer alır ve $\mathbb{C}$'nin işlemlerini kullanır. A3'te, bir grubun, aynı işlemle grup olan alt kümesine [[subgroup|alt grup]] denmişti. Alt halka, aynı fikrin halkalar için olan biçimidir.

## Alt halka testi

::: definition def:rng-subring (Alt halka)
$R$ halkasının bir $S$ alt kümesi, $R$'nin toplama ve çarpma işlemleriyle bir halka ise ve birim elemanı $R$'ninkiyle aynı $1$ ise $S$'ye $R$'nin bir **alt halka**sı (subring) denir.
:::

::: lean def:rng-subring
:::

Alt gruplarda olduğu gibi, bütün aksiyomları kontrol etmemiz gerekmez. Birleşme ve dağılma özellikleri $R$'de geçerli olduğu için $S$'de de geçerlidir.

::: proposition prop:rng-subring-test (Alt halka testi)
$R$ halkasının bir $S$ alt kümesi, ancak ve ancak şu koşullar sağlanırsa bir alt halkadır:

1. $1 \in S$;
2. her $a, b \in S$ için $a - b \in S$;
3. her $a, b \in S$ için $ab \in S$.
:::

::: proof
Bir alt halka işlemlere göre kapalıdır, $1$'i ve elemanlarının negatiflerini içerir, bu yüzden bu özelliklere sahiptir. Tersine, $S$'nin bu üç özelliğe sahip olduğunu varsayalım. 1. ve 2. maddelerden $S$ boş değildir ve $a - b$ işlemine göre kapalıdır. Bu yüzden A3'teki alt grup testine göre (@prop:cos-subgroup-test) $(R, +)$'nın bir alt grubudur. $(R, +)$ değişmeli olduğu için bu alt grup da değişmelidir. 3. maddeden, $R$'nin çarpması $S$ üzerinde bir çarpma verir. Bu çarpma birleşmelidir ve toplamaya göre dağılmalıdır, çünkü bu özellikler $R$'nin bütün elemanları için geçerlidir. Son olarak, $1 \in S$ elemanı $S$ için birim elemandır.
:::

::: lean prop:rng-subring-test
:::

::: example ex:rng-subrings (Alt halkalar)
1. $\mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$ zincirindeki her halka, bir sonrakinin alt halkasıdır.
2. $\mathbb{Z}[i]$, $\mathbb{C}$'nin; $\mathbb{Z}[\sqrt{2}]$ ise $\mathbb{R}$'nin alt halkasıdır: $1$'i içerirler ve @sec:rng-examples içindeki formüller, farklara ve çarpımlara göre kapalı olduklarını gösterir.
3. $R$ değişmeli bir halka olsun. Köşegen matrisler $M_n(R)$'nin bir alt halkasını oluşturur. Üst üçgen matrisler de öyledir, çünkü iki üst üçgen matrisin çarpımı üst üçgendir. Köşegen elemanları sıfır olan üst üçgen matrisler alt halka oluşturmaz, çünkü $I_n$'i içermezler.
4. Sürekli fonksiyonlar, bütün $[0, 1] \to \mathbb{R}$ fonksiyonlarının halkasının bir alt halkası olan $C[0, 1]$'i oluşturur. Polinom fonksiyonlar $C[0, 1]$'in bir alt halkasını oluşturur.
5. Sabit polinomlar $R[x]$'in bir alt halkasını oluşturur ve bu alt halka $R$'nin bir kopyasıdır. $R$'yi bu alt halkayla özdeşleştiririz.
:::

## Alt halka olmayan alt kümeler

$1 \in S$ koşulu önemlidir. Çift tam sayılar $2\mathbb{Z}$, farklara ve çarpımlara göre kapalıdır ama $1$'i içermez, bu yüzden $\mathbb{Z}$'nin alt halkası değildir.

::: pitfall pit:rng-other-identity (Halka içinde birim elemanı başka olan bir halka)
Bir alt küme kendi birim elemanıyla bir halka olabilir ve yine de alt halka olmayabilir. $\mathbb{Z}/6$ içinde $S = \{0, 3\}$ kümesi toplamlara ve çarpımlara göre kapalıdır ve $3 \cdot 3 = 9 = 3$ olur. Yani $S$, birim elemanı $3$ olan bir halkadır ve $\mathbb{Z}/2$'nin bir kopyasıdır. Ama $\mathbb{Z}/6$'nın birim elemanı $1$'dir ve $S$ içinde değildir, bu yüzden $S$ alt halka değildir. Aynı şekilde, $R \times R$ içindeki $R \times \{0\}$ kümesi, birim elemanı $(1, 0)$ olan bir halkadır ve $R$'de $1 \neq 0$ ise alt halka değildir.
:::

## Kesişimler ve üretilen alt halkalar

$R$'nin herhangi bir alt halkalar ailesinin kesişimi bir alt halkadır, çünkü @prop:rng-subring-test içindeki üç özelliğin her biri ailenin her üyesinde geçerlidir. $R$'nin bir $X$ alt kümesi için, $X$'i içeren bütün alt halkaların kesişimi, $X$'i içeren en küçük alt halkadır. Buna $X$'in ürettiği alt halka deriz.

Örneğin $\mathbb{C}$ içinde $i$'nin ürettiği alt halka $\mathbb{Z}[i]$'dir. Gerçekten de $i$'yi içeren bir alt halka $1$'i ve dolayısıyla tam sayı $a$ ve $b$ için bütün $a + bi$ toplamlarını içerir. Tersine, $\mathbb{Z}[i]$, $i$'yi içeren bir alt halkadır. Aynı şekilde $\mathbb{R}$ içinde $\sqrt{2}$'nin ürettiği alt halka $\mathbb{Z}[\sqrt{2}]$'dir. $\mathbb{R}$ içinde $\sqrt[3]{2}$'nin ürettiği alt halka $\sqrt[3]{4}$ karesini de gerektirir ve tam sayı $a, b, c$ için $a + b\sqrt[3]{2} + c\sqrt[3]{4}$ sayılarının kümesidir.

## Merkez

::: definition def:rng-center (Halkanın merkezi)
$R$ halkasının merkezi $Z(R) = \{a \in R : \text{her } b \in R \text{ için } ab = ba\}$ kümesidir.
:::

::: lean def:rng-center
:::

Merkez bir alt halkadır. $1$'i içerir. $a$ ve $a'$ her $b$ ile değişmeliyse $(a - a')b = ab - a'b = ba - ba' = b(a - a')$ ve $(aa')b = a(ba') = (ab)a' = b(aa')$ olur. Yani $Z(R)$ alt halka testini geçer. $R$ halkası ancak ve ancak $Z(R) = R$ ise değişmelidir. $R^{\times}$ grubunun A3 anlamındaki merkezi başka bir kümedir: tersinir elemanlar grubunun [[center-of-group|merkezi]].

::: proposition prop:rng-matrix-center (Matris halkasının merkezi)
$F$ bir cisim olsun ve $n \geq 1$ olsun. $M_n(F)$'nin merkezi, $c \in F$ için $cI_n$ skaler matrislerinin kümesidir.
:::

::: proof
Skaler bir matris her matrisle değişmelidir, çünkü $(cI_n)B = cB = B(cI_n)$. Tersine, $A$ her matrisle değişmeli olsun ve @eq:rng-matrix-units içindeki $E_{ij}$ matrislerini kullanalım. $AE_{ij}$ çarpımının $j$. sütunu $A$'nın $i$. sütununa eşittir ve diğer yerlerde $0$'dır. $E_{ij}A$ çarpımının $i$. satırı $A$'nın $j$. satırına eşittir ve diğer yerlerde $0$'dır. İkisini $(i, j)$ yerinde ve $i$. satırın ile $j$. sütunun diğer yerlerinde karşılaştırın. $i \neq j$ için bu, $A_{ii} = A_{jj}$ ve $k \neq i$ için $A_{ki} = 0$ verir. Yani $A$, köşegen elemanları eşit olan bir köşegen matristir.
:::

::: lean prop:rng-matrix-center
:::

Kuaterniyonların merkezi $\mathbb{R}$'dir, yani $a + 0i + 0j + 0k$ kuaterniyonlarıdır. Bir gerçek sayı bütün kuaterniyonlarla değişmelidir. Tersine, $q = a + bi + cj + dk$, $i$ ile değişmeliyse $c = d = 0$ olur. $j$ ile de değişmeliyse $b = 0$ olur.

::: check chk:rng-subrings
1. $\{a + 2bi : a, b \in \mathbb{Z}\}$ kümesi $\mathbb{Z}[i]$'nin alt halkası mıdır? $\{2a + bi : a, b \in \mathbb{Z}\}$ kümesi alt halka mıdır?
2. Determinantı $1$ olan $2 \times 2$ gerçek matrislerin kümesi $M_2(\mathbb{R})$'nin alt halkası mıdır?
3. $a, b \in \mathbb{R}$ için $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$ matrislerinin kümesi $M_2(\mathbb{R})$'nin alt halkası mıdır? Değişmeli midir?
4. $q = a + bi + cj + dk$ kuaterniyonunun ancak ve ancak $c = d = 0$ ise $i$ ile değişmeli olduğunu gösterin.
:::

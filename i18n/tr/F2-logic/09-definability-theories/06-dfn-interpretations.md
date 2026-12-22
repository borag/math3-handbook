---
title: Yorumlar
source: content/F2-logic/09-definability-theories/06-dfn-interpretations.md
source_hash: "19bab040"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, doğal sayı çiftlerinden tam sayıları ve tam sayı çiftlerinden rasyonel sayıları kurdu. Her adım, daha büyük sistemi tanımlamak için yalnızca daha küçük sistemin işlemlerini kullandı. Bu kısım böyle bir kuruluşu bir formüller kümesi olarak okur ve bu formüllerin, daha büyük sistem hakkındaki cümleleri daha küçük sisteme taşıdığını gösterir.

## Tanım

Bir $\mathfrak{A}$ yapısı ve $d \geq 1$ için $\bar{x}$ ile $(x_1, \dots, x_d)$ değişken demetini, $\bar{a}$ ile de $A$'nın elemanlarından oluşan bir demeti gösteririz. Tanımı kısa tutmak için, kurulacak yapının $\mathcal{L}'$ dilinde yalnızca bağıntı sembolleri olsun. Argüman sayısı $k$ olan bir $f$ fonksiyon sembolü, grafiği, yani argüman sayısı $k + 1$ olan $f(y_1, \dots, y_k) = y$ bağıntısı üzerinden ele alınır.

::: definition def:dfn-interpretation (Yorum)
$\mathfrak{A}$ bir $\mathcal{L}$-yapısı ve $\mathfrak{B}$ bir $\mathcal{L}'$-yapısı olsun. $\mathfrak{B}$'nin $\mathfrak{A}$ içindeki bir **yorum**u (interpretation) şunlardan oluşur: bir $d \geq 1$ sayısı ve $\mathcal{L}$'nin parametresiz şu formülleri:

1. $D \subseteq A^d$ kümesini, yani *tanım kümesini* tanımlayan bir $\delta(\bar{x})$ formülü;
2. $D$ üzerinde bir denklik bağıntısı olan $E$'yi tanımlayan bir $\varepsilon(\bar{x}, \bar{y})$ formülü;
3. $\mathcal{L}'$'nin argüman sayısı $k$ olan her $R$ bağıntı sembolü için, $D$ üzerindeki doğruluğu yalnızca $E$'nin sınıflarına bağlı olan bir $\varphi_R(\bar{x}_1, \dots, \bar{x}_k)$ formülü;

bunlarla birlikte, her $\bar{a}_i \in D$ için ancak ve ancak $\mathfrak{B} \models R[h[\bar{a}_1], \dots, h[\bar{a}_k]]$ ise $\mathfrak{A} \models \varphi_R[\bar{a}_1, \dots, \bar{a}_k]$ olacak biçimde, $D / E$ kümesinden $B$ üzerine birebir örten bir $h$ fonksiyonu. Burada $[\bar{a}]$, $\bar{a}$'nın sınıfıdır. Bu durumda $\mathfrak{B}$, $\mathfrak{A}$ içinde *yorumlanabilir*dir.
:::

Formüller, $\mathfrak{A}$ içinde $\mathfrak{B}$'nin bir kopyasını kurar: evren $D / E$ bölümüdür ve bağıntılar $\varphi_R$ ile tanımlananlardır. $h$ dönüşümü, bu kopyanın $\mathfrak{B}$'ye izomorf olduğunu söyler.

::: example ex:dfn-z-in-n (Doğal sayılarda tam sayılar)
$\mathfrak{A} = (\mathbb{N}, +, \cdot)$ ve $\mathfrak{B} = (\mathbb{Z}, +, \cdot, <)$ olsun. $d = 2$ alın; böylece @def:int-pair içindeki gibi $(a, b)$ çifti $a - b$ sayısını temsil eder. $\delta(x_1, x_2)$ formülü $x_1 = x_1$ olsun, yani $D = \mathbb{N}^2$ olsun ve
$$
\varepsilon(x_1, x_2, y_1, y_2) = (x_1 + y_2 = x_2 + y_1) .
$$
Toplamanın grafiği $x_1 + y_1 + z_2 = x_2 + y_2 + z_1$ ile tanımlanır; bu, $(x_1 - x_2) + (y_1 - y_2) = z_1 - z_2$ demektir. Çarpmanın grafiği
$$
x_1 y_1 + x_2 y_2 + z_2 = x_1 y_2 + x_2 y_1 + z_1 ,
$$
ile tanımlanır; bu, $(x_1 - x_2)(y_1 - y_2) = (x_1 y_1 + x_2 y_2) - (x_1 y_2 + x_2 y_1)$ eşitliğinden gelir. Sıralama $\exists w \, (\neg (w = w + w) \wedge x_1 + y_2 + w = x_2 + y_1)$ ile tanımlanır; bu, $x_1 - x_2 < y_1 - y_2$ demektir. $h[(a, b)] = a - b$ dönüşümü $D / E$ kümesinden $\mathbb{Z}$ üzerine birebir örtendir ve geri kalanını F1 kontrol etti. @fig:dfn-interpretation sınıfları gösteriyor.
:::

::: figure fig:dfn-interpretation {fig=f2-dfn-interpretation width=0.9}
$(\mathbb{N}, +, \cdot)$ içinde yorumlanan tam sayılar. Tanım kümesi, doğal sayıların $(a, b)$ çiftlerinin kümesidir ve $\varepsilon$ formülü, burada $x_1 + y_2 = x_2 + y_1$, çiftleri köşegenler boyunca gruplar. Her köşegen tek bir sınıftır ve $h$ onu ucuna yazılan $a - b$ sayısına gönderir.
:::

::: example ex:dfn-q-in-z (Tam sayılarda rasyonel sayılar)
$\mathfrak{A} = (\mathbb{Z}, +, \cdot)$ ve $\mathfrak{B} = (\mathbb{Q}, +, \cdot)$ olsun. $d = 2$ alın; tanım kümesi $\neg (x_2 = 0)$ olsun, burada $0$ sayısı $x + x = x$ ile tanımlanır, denklik ise @def:rat-pair içindeki gibi $x_1 y_2 = x_2 y_1$ olsun. Toplamanın grafiği $(x_1 y_2 + x_2 y_1) z_2 = x_2 y_2 z_1$ ile, çarpmanın grafiği $x_1 y_1 z_2 = x_2 y_2 z_1$ ile tanımlanır. Her formül, kesirler arasındaki bir denklemin paydalarını yok eder.
:::

::: example ex:dfn-c-in-r (Gerçek sayılarda karmaşık sayılar)
$\mathfrak{A} = (\mathbb{R}, +, \cdot)$ ve $\mathfrak{B} = (\mathbb{C}, +, \cdot)$ olsun. $d = 2$, tanım kümesi $\mathbb{R}^2$ ve denklik $x_1 = y_1 \wedge x_2 = y_2$ olsun; böylece her sınıfın tek bir elemanı vardır. Toplamanın grafiği $z_1 = x_1 + y_1 \wedge z_2 = x_2 + y_2$ ile, çarpmanın grafiği
$$
z_1 + x_2 y_2 = x_1 y_1 \wedge z_2 = x_1 y_2 + x_2 y_1 ,
$$
ile tanımlanır; bu, $(x_1 + i x_2)(y_1 + i y_2) = (x_1 y_1 - x_2 y_2) + i (x_1 y_2 + x_2 y_1)$ eşitliğinden gelir. $h(a, b) = a + i b$ dönüşümü, kopyanın $\mathbb{C}$ üzerine bir izomorfizmasıdır.
:::

## Cümleleri çevirmek

Bir yorum, $\mathfrak{B}$ hakkındaki her formülü $\mathfrak{A}$ hakkında bir formüle çevirir. $\psi(y_1, \dots, y_k)$, yalnızca bağıntı sembolleri olan $\mathcal{L}'$'nin bir formülü olsun. Onun *çevirisi* $\psi^*(\bar{x}_1, \dots, \bar{x}_k)$, her $y_i$ değişkenini $d$ değişkenli bir $\bar{x}_i$ demetiyle değiştirir ve özyineleme ile tanımlanır:

- $(y_i = y_j)^*$ formülü $\varepsilon(\bar{x}_i, \bar{x}_j)$, $R(y_{i_1}, \dots, y_{i_r})^*$ formülü $\varphi_R(\bar{x}_{i_1}, \dots, \bar{x}_{i_r})$ olur;
- $\bot^* = \bot$ olur ve çeviri bağlaçlarla değişmeli olarak işler;
- $(\exists y \, \psi)^*$ formülü $\exists \bar{x} \, (\delta(\bar{x}) \wedge \psi^*)$, $(\forall y \, \psi)^*$ formülü $\forall \bar{x} \, (\delta(\bar{x}) \to \psi^*)$ olur; burada $\exists \bar{x}$, $\exists x_1 \cdots \exists x_d$ anlamına gelir.

::: proposition prop:dfn-interpretation-transfer (Yorumlar cümleleri taşır)
$\mathfrak{B}$'nin $\mathfrak{A}$ içinde bir yorumu verilsin. $\mathcal{L}'$'nin her $\psi(y_1, \dots, y_k)$ formülü ve her $\bar{a}_1, \dots, \bar{a}_k \in D$ için
$$
\mathfrak{B} \models \psi[h[\bar{a}_1], \dots, h[\bar{a}_k]] \quad \text{ancak ve ancak} \quad \mathfrak{A} \models \psi^*[\bar{a}_1, \dots, \bar{a}_k] .
$$
Özel olarak, $\mathcal{L}'$'nin her $\sigma$ cümlesi için ancak ve ancak $\mathfrak{A} \models \sigma^*$ ise $\mathfrak{B} \models \sigma$ olur.
:::

::: proof
$\psi$ üzerinde tümevarım yaparız. $y_i = y_j$ için, $[\bar{a}_i]$ ve $[\bar{a}_j]$ sınıfları ancak ve ancak $\varepsilon$ sağlanıyorsa eşittir ve $h$ birebirdir. $R$ için bu, @def:dfn-interpretation içindeki $\varphi_R$ koşuludur. Bağlaçlar hemen çıkar. $\exists y \, \psi$ için: sol taraf, $\psi$'yi sağlayan bir $b \in B$ olduğunda doğrudur. $h$ örten olduğundan bir $\bar{a} \in D$ için $b = h[\bar{a}]$ olur ve tümevarımla bu, sağ taraftır. $\forall$ durumu aynıdır.
:::

$\sigma \mapsto \sigma^*$ çevirisi, yorumun sonlu sayıdaki formüllerinden bir program tarafından hesaplanır. Bu yüzden $\operatorname{Th}(\mathfrak{A})$ için karar veren bir program, $\operatorname{Th}(\mathfrak{B})$ için karar veren bir program verir: $\sigma$'yı çevirin, sonra $\sigma^*$ hakkında karar verin. Ters yönde okursak: $\operatorname{Th}(\mathfrak{B})$ karar verilebilir değilse $\operatorname{Th}(\mathfrak{A})$ da karar verilebilir değildir. F5 bunu kesinleştirir ve biz onu bu biçimiyle kullanırız.

A. Tarski, $\operatorname{Th}(\mathbb{R}, +, \cdot, 0, 1)$ teorisinin karar verilebilir olduğunu ispatladı [@tarski1951]. @ex:dfn-c-in-r örneği gereğince $\operatorname{Th}(\mathbb{C}, +, \cdot)$ de karar verilebilirdir. Diğer yönde, Bölüm 11 $\operatorname{Th}(\mathbb{N}, +, \cdot)$ teorisinin karar verilebilir olmadığını ispatlar. Doğal sayılar, $d = 1$ ile $(\mathbb{Z}, +, \cdot)$ içinde yorumlanabilir: Lagrange teoremine göre doğal sayılar, dört tam sayı karesinin toplamlarıdır; bu yüzden $\exists u \, \exists v \, \exists w \, \exists t \, (x = u u + v v + w w + t t)$ tanım kümesi $\mathbb{N}$'dir. Böylece $\operatorname{Th}(\mathbb{Z}, +, \cdot)$ de karar verilebilir değildir.

::: check chk:dfn-interpretations
1. @ex:dfn-z-in-n içinde hangi çiftler $-2$ tam sayısını temsil eder?
2. $\mathbb{R}$ içinde $\mathbb{C}$'nin yorumu neden eşitlikten başka bir denkliğe ihtiyaç duymaz?
3. $(\mathbb{Z}, <)$ hakkındaki $\forall y \, \exists z \, (y < z)$ cümlesinin çevirisini @ex:dfn-z-in-n içindeki formüllerle yazın.
:::

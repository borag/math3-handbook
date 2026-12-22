---
title: Halkaların çarpımı
source: content/A4-rings/07-chinese-remainder-rings/03-rcrt-products.md
source_hash: "6cce171b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Teorem, bir bölüm halkasını halkaların bir çarpımına dönüştürür. Bu kısım çarpımları kendi başlarına inceler. Bir çarpım, çarpanlarından basit bir biçimde kurulur ve tersinir elemanları, idealleri ve idempotent elemanları çarpanlarınkilerden gelir. Tersine, $0$ ve $1$ dışında bir idempotent eleman bir halkayı bir çarpıma ayırır.

## Çarpım halkası

::: definition def:rcrt-product-ring (Halkaların çarpımı)
$R_1, \dots, R_k$ halkalar olsun. $r_i \in R_i$ olmak üzere $(r_1, \dots, r_k)$ dizilimlerinin kümesine **halkaların çarpımı** (product of rings) denir ve bu küme $R_1 \times \dots \times R_k$ ile gösterilir. İşlemler her bileşende ayrı ayrı yapılır:
$$ (r_i) + (s_i) = (r_i + s_i), \qquad (r_i)(s_i) = (r_i s_i) . $$
Sıfırı $(0, \dots, 0)$, birim elemanı $(1, \dots, 1)$'dir.
:::

::: lean def:rcrt-product-ring
:::

Halka aksiyomları her bileşende geçerlidir, bu yüzden dizilimler için de geçerlidir. Her çarpan değişmeli ise çarpım da değişmelidir. $\pi_i \colon (r_1, \dots, r_k) \mapsto r_i$ izdüşümü örten bir homomorfizmadır. Çekirdeği, $i$. bileşeni $0$ olan dizilimlerdir.

Bir çarpımın evrensel bir özelliği vardır, grupların çarpımı için A3'te olduğu gibi. $f_i \colon S \to R_i$ homomorfizmaları tek bir homomorfizma verir:
$$ f \colon S \to R_1 \times \dots \times R_k, \qquad f(s) = (f_1(s), \dots, f_k(s)) , $$
ve çarpıma giden her $f$ homomorfizması, $f_i = \pi_i \circ f$ alınarak bu biçimde yazılır. @eq:rcrt-map içindeki $\varphi$ dönüşümü, $f_i$ dönüşümlerinin bölüm dönüşümleri olduğu durumdur.

Sıfırdan farklı iki halkanın çarpımı hiçbir zaman bir tamlık bölgesi değildir. $R \times S$ içinde şu eşitlik vardır:
$$ (1, 0) \cdot (0, 1) = (0, 0) , $$
ve iki çarpandan hiçbiri sıfır değildir. Bu yüzden $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ halkasında sıfır bölenler vardır ve $\mathbb{Q} \times \mathbb{Q}$, iki çarpanı da cisim olduğu hâlde, bir cisim değildir.

## Tersinir elemanlar, idealler ve idempotent elemanlar

::: proposition prop:rcrt-units-product (Bir çarpımın tersinir elemanları, idealleri ve idempotent elemanları)
$R_1, \dots, R_k$ değişmeli halkalar olsun ve $P = R_1 \times \dots \times R_k$ olsun.

1. $(r_1, \dots, r_k)$ elemanı ancak ve ancak her $r_i$, $R_i$'nin bir tersinir elemanı ise $P$'nin tersinir elemanıdır. Bu yüzden grup olarak $P^\times = R_1^\times \times \dots \times R_k^\times$ olur.
2. $P$'nin her ideali $I_1 \times \dots \times I_k$ biçimindedir ve $I_i$, $R_i$'nin bir idealidir.
3. $(e_1, \dots, e_k)$ elemanı ancak ve ancak her $e_i$, $R_i$ içinde idempotent ise idempotenttir.
:::

::: proof
1. $(r_i)(s_i) = (1, \dots, 1)$ ise her bileşende $r_i s_i = 1$ olur, tersi de doğrudur. $P^\times$ üzerindeki grup işlemi her bileşende çarpmadır, bu da grupların çarpımıdır.
2. $I_1 \times \dots \times I_k$ idealler çarpımı, $P$'nin bir idealidir. Tersine, $K$, $P$'nin bir ideali olsun ve $I_i = \pi_i(K)$ olsun. $\pi_i$ örten olduğu için her $I_i$, $R_i$'nin bir idealidir. $K$'nin bir elemanının $i$. bileşeni $I_i$ içinde olduğundan $K \subseteq I_1 \times \dots \times I_k$ olur. $\epsilon_i$, $i$. bileşeni $1$ ve öbür bileşenleri $0$ olan dizilim olsun. $K$ içindeki $(r_1, \dots, r_k)$ için $\epsilon_i (r_1, \dots, r_k)$ çarpımının $i$. bileşeni $r_i$, öbür bileşenleri $0$'dır ve bu çarpım $K$ içindedir. Şimdi $(s_1, \dots, s_k)$, $I_1 \times \dots \times I_k$ içinde olsun. Her $i$ için $K$'nin bir elemanının $i$. bileşeni $s_i$'dir, bu yüzden $i$. bileşeni $s_i$ ve öbür bileşenleri $0$ olan dizilim $K$ içindedir. Bu $k$ dizilimin toplamı $(s_1, \dots, s_k)$'dir, yani bu eleman $K$ içindedir.
3. $(e_i)^2 = (e_i^2)$ olur ve bu, ancak ve ancak her bileşende $e_i^2 = e_i$ ise $(e_i)$'ye eşittir.
:::

::: lean prop:rcrt-units-product
:::

2\. madde bölüm halkalarını ve maksimal idealleri verir. $P$'nin $I_1 \times \dots \times I_k$ idealine göre bölüm halkası, her bileşeni indirgeyen dönüşüme uygulanan birinci izomorfizma teoremiyle $R_1/I_1 \times \dots \times R_k/I_k$ olur. Bu bölüm halkası ancak ve ancak çarpanlardan biri olan $R_i/I_i$ bir cisim ve öbür bütün çarpanlar sıfır ise bir cisimdir. Bu yüzden $R \times S$ halkasının maksimal idealleri, $M$, $R$ içinde ve $N$, $S$ içinde maksimal olmak üzere $M \times S$ ve $R \times N$ idealleridir.

3\. madde idempotent elemanları sayar. Bir $D$ tamlık bölgesinin yalnızca $0$ ve $1$ idempotent elemanları vardır: $e^2 = e$ ise $e(1 - e) = 0$ olur, dolayısıyla $e = 0$ ya da $e = 1$ olur. Bu yüzden $k$ tamlık bölgesinin çarpımının tam olarak $2^k$ idempotent elemanı vardır: sıfırlardan ve birlerden oluşan dizilimler. @fig:rcrt-idempotents içindeki resim bunları $\mathbb{Z}/30 \cong \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/5$ için gösteriyor.

::: figure fig:rcrt-idempotents {fig=a4-rcrt-idempotents width=0.8}
$\mathbb{Z}/30$ halkasının sekiz idempotent elemanı bir küpün köşelerinde. Bir köşenin $abc$ etiketi, idempotent elemanın $2$, $3$ ve $5$ modülündeki kalanlarını verir ve her biri $0$ ya da $1$'dir. $000$ köşesi $0$, $111$ köşesi $1$'dir. $100$, $010$ ve $001$ köşeleri $15$, $10$ ve $6$'dır, yani teoremdeki $e_i$ elemanlarıdır.
:::

$\mathbb{Z}/30$ halkasının her idempotent elemanı, $15$, $10$ ve $6$ sayılarından bazılarının toplamıdır. Örneğin $25 = 15 + 10$ elemanı $110$ köşesinde durur ve $25^2 = 625 = 20 \cdot 30 + 25$ olur.

## Bir halkayı ayırmak

$R \times S$ halkasının $(1, 0)$ ve $(0, 1)$ idempotent elemanları iki çarpanı taşır. Karşıtı da doğrudur: bir idempotent eleman bir halkayı iki çarpana ayırır.

::: proposition prop:rcrt-idempotent-split (Bir idempotent eleman bir halkayı ayırır)
$R$ değişmeli bir halka ve $e$, $R$'nin bir idempotent elemanı olsun. O zaman $1 - e$ idempotenttir, $e(1 - e) = 0$ olur ve
$$ R \cong R/(1 - e) \times R/(e) . $$
$Re$ kümesi, birim elemanı $e$ olan ve $R/(1 - e)$ halkasına izomorf bir halkadır. $e \neq 0, 1$ ise iki çarpan da sıfırdan farklıdır. Bu yüzden $R$ ancak ve ancak $0$ ve $1$ dışında bir idempotent elemanı varsa sıfırdan farklı iki halkanın çarpımıdır.
:::

::: proof
$(1 - e)^2 = 1 - 2e + e^2 = 1 - e$ ve $e(1 - e) = e - e^2 = 0$ olur. $e + (1 - e) = 1$ olduğundan $(e)$ ve $(1 - e)$ idealleri aralarında asaldır. Çarpımları $(e(1 - e)) = (0)$'dır. Böylece @thm:rcrt-crt, $R \cong R/(1 - e) \times R/(e)$ sonucunu verir.

$R \to Re$, $r \mapsto re$ dönüşümü toplamsaldır ve çarpımları korur, çünkü $e^2 = e$ olduğunda $(rs)e = (re)(se)$ olur. Dönüşüm $1$'i $e$'ye gönderir ve $e$, $Re$ halkasının birim elemanıdır. Dönüşüm örtendir ve çekirdeği $re = 0$ olan $r$ elemanlarının kümesidir. $(1 - e)$ idealinin her elemanı için $r(1 - e)e = 0$ olur ve $re = 0$ ise $r = r(1 - e)$ olur. Bu yüzden çekirdek $(1 - e)$'dir ve $Re \cong R/(1 - e)$ olur.

$e \neq 0, 1$ olsun. $1 = r(1 - e)$ ise $e$ ile çarparak $e = r(1 - e)e = 0$ buluruz, bu yanlıştır. Bu yüzden $(1 - e) \neq R$ olur ve $R/(1 - e)$ sıfır değildir. Aynı biçimde, $e$ ile $1 - e$ yer değiştirerek, $R/(e) \neq 0$ olur. Son cümle için bir yönde $(1, 0)$ elemanını, öbür yönde izomorfizmayı kullanın.
:::

::: lean prop:rcrt-idempotent-split
:::

Böylece $R$, $Re \times R(1 - e)$ olarak ayrılır. $Re$ kümesi, Bölüm 1 anlamında $R$'nin bir alt halkası değildir, çünkü birim elemanı olan $e$, $R$'nin birim elemanı $1$ değildir. Ama kendi başına bir halkadır.

::: example ex:rcrt-split-z6 (6 modülünde tam sayıları ayırmak)
$\mathbb{Z}/6$ halkasının idempotent elemanları $0$, $1$, $3$ ve $4$'tür. $e = 3$ alın. O zaman $Re = \{0, 3\}$ olur ve birim elemanı $3$'tür, çünkü $3 \cdot 3 = 9 = 3$. Bu halka $\mathbb{Z}/2$'dir. $R(1 - e) = 4R = \{0, 2, 4\}$ olur ve birim elemanı $4$'tür, çünkü $4 \cdot 2 = 2$ ve $4 \cdot 4 = 4$. Bu halka $\mathbb{Z}/3$'tür. Her $r$ elemanı $3r + 4r$ biçimindedir, örneğin $5 = 3 + 2$, ve bu, $\mathbb{Z}/6$ halkasını $\mathbb{Z}/2 \times \mathbb{Z}/3$ olarak yazar.
:::

::: check chk:rcrt-products
1. $\mathbb{Z} \times \mathbb{Z}/4$ halkasının tersinir elemanlarını ve idempotent elemanlarını sıralayın.
2. $\mathbb{Q} \times \mathbb{Q}$ halkasının bütün ideallerini bulun. Hangileri maksimaldir?
3. $\mathbb{Z}/10$ halkasında $0$ ve $1$ dışında bir idempotent eleman bulun ve $\mathbb{Z}/10$ halkasını onunla ayırın.
:::

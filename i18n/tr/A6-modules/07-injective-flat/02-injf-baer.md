---
title: Baer ölçütü
source: content/A6-modules/07-injective-flat/02-injf-baer.md
source_hash: "1073466f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İdeallerden genişletmek

$\mathbb{Z}/4$ halkası kendi üzerinde injektif modül müdür? Tanım her birebir $A \to B$ dönüşümü hakkında soru sorar ve hepsini kontrol edemeyiz. Baer, $B = R$ almanın ve $A$ olarak bir ideal seçmenin yeterli olduğunu gösterdi. $\mathbb{Z}/4$ halkasının idealleri $0$, $(2) = \{0, 2\}$ ve $\mathbb{Z}/4$'tür. Bir $f: (2) \to \mathbb{Z}/4$ doğrusal dönüşümü $y = f(2)$ ile belirlenir ve $2y = f(4) = f(0) = 0$ olduğundan $y = 0$ ya da $y = 2$ olur. $y = 0$ ise $f$, $0$ dönüşümünün kısıtlamasıdır. $y = 2$ ise $f$, birim dönüşümün kısıtlamasıdır. Yani bir idealden tanımlı her dönüşüm $\mathbb{Z}/4$'e genişler ve aşağıdaki teorem $\mathbb{Z}/4$ halkasının injektif olduğunu gösterir.

$\mathbb{Z}/4$-modülü $\mathbb{Z}/2$ bu sınamadan geçemez. $f(2) = 1$ olan $f: (2) \to \mathbb{Z}/2$ dönüşümü doğrusaldır, çünkü $\mathbb{Z}/4$ içinde $r \cdot 2 = 0$ yalnızca çift $r$ için olur. Bir $g$ genişlemesi için $g(2) = 2g(1) = 0 \neq 1$ olurdu.

::: theorem thm:injf-baer (Baer ölçütü)
$R$ bir halka ve $E$ bir sol $R$-modül olsun. O zaman $E$, ancak ve ancak $R$'nin her sol ideali $I$ için her $R$-doğrusal $f: I \to E$ dönüşümü bir $R$-doğrusal $R \to E$ dönüşümüne genişliyorsa injektiftir. Denk olarak, böyle her $f$ için, öyle bir $e \in E$ vardır ki her $a \in I$ için $f(a) = ae$ olur.
:::

::: lean thm:injf-baer
:::

Koşulun iki biçimi birbirine denktir, çünkü bir $R$-doğrusal $g: R \to E$ dönüşümü $r \mapsto r\,g(1)$ biçimindedir. Dolayısıyla $g$, ancak ve ancak $e = g(1)$ için $I$ üzerinde $f(a) = ae$ ise $f$'yi genişletir.

::: proof
Koşul, tanımın $A = I$, $B = R$ durumudur, bu yüzden her injektif modül bu koşulu sağlar. Tersine, koşulun sağlandığını varsayın. $i: A \to B$ birebir ve $f: A \to E$ olsun. $A$ yerine $i(A)$ alırız; böylece $A \subseteq B$ olur ve $i$ içerme dönüşümüdür.

Kısmi genişleme, $A \subseteq C \subseteq B$ olan bir $C$ alt modülü ile $A$ üzerinde $f$ ile uyuşan bir $h: C \to E$ doğrusal dönüşümünden oluşan $(C, h)$ ikilisidir. $C \subseteq C'$ ve $h'$, $C$ üzerinde $h$ ile uyuşuyorsa $(C, h) \leq (C', h')$ yazın. $(A, f)$ ikilisi bir kısmi genişlemedir. $(C_k, h_k)$ kısmi genişlemelerden oluşan bir zincir olsun. $C_k$'lerin birleşimi olan $C$ bir alt modüldür, çünkü $C$'nin herhangi iki elemanı aynı $C_k$ içinde yer alır. $c \in C_k$ için $h(c) = h_k(c)$ alın. Bu, $k$'ye bağlı değildir, çünkü $h_k$'ler kesiştikleri yerde uyuşur. Böylece $(C, h)$ zincirin bir üst sınırıdır. Zorn lemması (@thm:fld-zorn) gereğince maksimal bir $(C, h)$ kısmi genişlemesi vardır.

$C \neq B$ olduğunu varsayın ve $b \notin C$ olacak biçimde $b \in B$ seçin. $I = \{r \in R : rb \in C\}$ kümesi bir sol idealdir ve $\varphi(r) = h(rb)$, $I \to E$ doğrusal dönüşümüdür. Koşul gereğince öyle bir $e \in E$ vardır ki her $r \in I$ için $h(rb) = re$ olur. $C' = C + Rb$ ve $h'(c + rb) = h(c) + re$ olsun. Bu iyi tanımlıdır: $c + rb = c' + r'b$ ise $(r - r')b = c' - c \in C$ olur, dolayısıyla $r - r' \in I$ ve $h(c') - h(c) = h((r - r')b) = (r - r')e$ bulunur. $h'$ doğrusaldır ve $C$ üzerinde $h$ ile uyuşur, bu yüzden $(C', h')$, $(C, h)$'den büyük bir kısmi genişlemedir. Bu mümkün değildir, dolayısıyla $C = B$ ve $g = h$, $f$'yi genişletir.
:::

@fig:injf-zorn ispatı gösteriyor. Zorn lemması $g$'yi bulmak için bir yöntem vermez. Sonlu üreteçli bir $B$ için, $C$'den $C + Rb$'ye geçiş adımını her üreteç için bir kez uygulamak $g$'yi sonlu sayıda adımda verir.

::: figure fig:injf-zorn {fig=a6-injf-zorn width=0.9}
Baer ölçütünün ispatı. $f: A \to E$ dönüşümünün $(C, h)$ kısmi genişlemeleri $B$ içinde büyür ve bir zincirin birleşimi de bir kısmi genişlemedir. Maksimal bir $(C, h)$ için $b \notin C$ elemanı $I = \{r : rb \in C\}$ idealini verir. $I$ üzerinde $h(rb) = re$ olan bir $e$ elemanı, $h$'yi $h(c + rb) = h(c) + re$ ile $C + Rb$'ye genişletir.
:::

## Bölünebilir modüller

$\mathbb{Z}$ üzerinde Baer koşulunu okumak kolaydır. Sıfırdan farklı bir ideal $n \geq 1$ için $n\mathbb{Z}$ biçimindedir ve bir $f: n\mathbb{Z} \to E$ dönüşümü, $E$'nin herhangi bir elemanı olabilen $d = f(n)$ ile belirlenir. Bir $e$ için $ne = d$ ise $f$ genişler. Yani $E$'nin her elemanı her $n \geq 1$ ile bölünebiliyorsa $E$ injektiftir.

::: definition def:injf-divisible (Bölünebilir modül)
$R$ bir tamlık bölgesi olsun. Her $d \in D$ ve sıfırdan farklı her $r \in R$ için $rx = d$ olan bir $x \in D$ varsa, yani her $r \neq 0$ için $rD = D$ ise $R$-modülü $D$'ye **bölünebilir modül** (divisible module) denir. Bölünebilir bir $\mathbb{Z}$-modüle bölünebilir grup denir.
:::

::: lean def:injf-divisible
:::

::: theorem thm:injf-pid-divisible (İnjektif olmak bölünebilir olmaktır)
$R$ bir tamlık bölgesi ve $E$ bir $R$-modül olsun.

1. $E$ injektif ise $E$ bölünebilirdir.
2. $R$ bir esas ideal bölgesi ve $E$ bölünebilir ise $E$ injektiftir.
:::

::: proof
1. $d \in E$ ve $r \neq 0$ olsun. $R$ bir tamlık bölgesi olduğundan $sr = 0$ yalnızca $s = 0$ için olur, dolayısıyla $f: Rr \to E$, $f(sr) = sd$, iyi tanımlı bir doğrusal dönüşümdür. @thm:injf-baer gereğince $Rr$ üzerinde $f(a) = ae$ olan bir $e$ vardır. $a = r$ için $re = d$ bulunur.

2. $I$ bir ideal ve $f: I \to E$ doğrusal olsun. O zaman bir $a$ için $I = (a)$ olur. $a = 0$ ise $0$ dönüşümü $f$'yi genişletir. $a \neq 0$ ise $ae = f(a)$ olacak biçimde bir $e$ seçin. O zaman her $sa \in I$ için $f(sa) = s f(a) = (sa)e$ olur. @thm:injf-baer gereğince $E$ injektiftir.
:::

::: lean thm:injf-pid-divisible
:::

::: example ex:injf-divisible-groups (Bölünebilir gruplar)
1. $\mathbb{Q}$ bölünebilirdir, çünkü $d = n(d/n)$. $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{Q}$ üzerindeki her vektör uzayı da öyledir.
2. $\mathbb{Q}/\mathbb{Z}$ bölünebilirdir: $a/b + \mathbb{Z} = n\bigl(a/(bn) + \mathbb{Z}\bigr)$. Yani $\mathbb{Q}$ ve $\mathbb{Q}/\mathbb{Z}$ injektif $\mathbb{Z}$-modüllerdir.
3. $\mathbb{Z}$ bölünebilir değildir, çünkü $1 \notin 2\mathbb{Z}$. Sonlu bir $A \neq 0$ grubu bölünebilir değildir, çünkü $\lvert A \rvert$ ile çarpma $A$ üzerinde $0$'dır.
4. Bir $k$ cismi için, rasyonel fonksiyonların $k(x)$ cismi bölünebilir bir $k[x]$-modülüdür, dolayısıyla injektiftir.
:::

Teoremin 2. maddesi bir tamlık bölgesinden fazlasını ister. Örneğin $k[x, y]$ üzerinde injektif olmayan bölünebilir modüller vardır [@lam1999, Kısım 3].

::: check chk:injf-baer
1. @thm:injf-baer ile $\mathbb{Z}/9$'un injektif bir $\mathbb{Z}/9$-modülü olduğunu gösterin.
2. $\mathbb{Z} \oplus \mathbb{Q}$, $\mathbb{Q}/\mathbb{Z} \oplus \mathbb{Q}$ ve $\mathbb{Z}[1/2]$ modüllerinden hangileri injektif $\mathbb{Z}$-modüllerdir?
3. $\mathbb{Z}/6$ içinde $nx = d$ denkleminin çözümü olmayacak biçimde $n \geq 1$ ve $d \in \mathbb{Z}/6$ bulun.
:::

---
title: Nilpotent ideali olmayan Artin halkaları
source: content/A6-modules/11-artin-wedderburn/05-artw-nilpotent.md
source_hash: "625cdffd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Brauer lemması

Wedderburn teoremini, Bölüm 10 anlamındaki yarı basit halkalar için ifade etmedi. Onun koşulu, cebirin $0$ dışında nilpotent ideali olmamasıydı. Bu kısım, sol Artin halkaları için iki koşulun örtüştüğünü gösterir.

Bir $I$ sol idealine, bir $m$ için $I^m = 0$ ise *nilpotent* denir. Burada $I^m$, tüm $x_i \in I$ olmak üzere $x_1 \cdots x_m$ çarpımlarının toplamlarından oluşan kümedir. Üst üçgen matrislerin $T_2(k)$ halkasında $I = k E_{12}$ nilpotent bir sol idealdir, çünkü $E_{12}^2 = 0$. Yarı basit bir halkanın $0$ dışında nilpotent sol ideali yoktur. Her $I$ sol idealinin bir $J$ tümleyeni vardır ve $e \in I$, $f \in J$ olmak üzere $1 = e + f$ yazılır. $x \in I$ için $x - xe = xf$ elemanı $I \cap J = 0$ içinde yer alır, yani $x = xe$ olur. $x = e$ alınırsa $e^2 = e$ çıkar ve $I = Re$ olur. Böylece her $m$ için $e = e^m \in I^m$ olur ve $I \neq 0$ iken $I^m \neq 0$ olur.

Karşıtı için her minimal sol idealin içinde bir idempotent eleman gerekir.

::: lemma lem:artw-brauer (Brauer lemması) {lean="none: Brauer's lemma needs an annihilator and a minimality argument in several steps, a long argument that is not in Lean yet"}
$L$, bir $R$ halkasının $L^2 \neq 0$ olan bir minimal sol ideali olsun. O zaman bir $e \in L$ idempotent elemanı için $L = Re$ olur.
:::

::: proof
$L^2 \neq 0$ olduğundan $La \neq 0$ olan bir $a \in L$ vardır. $La$ kümesi $L$ içinde bir sol idealdir, dolayısıyla minimallik gereği $La = L$ olur. Özellikle bir $e \in L$ için $ea = a$ olur. $N = \{ x \in L : xa = 0 \}$ olsun. $N$, $L$ içinde bir sol idealdir ve $La \neq 0$ olduğundan $N \neq L$ olur. Öyleyse $N = 0$ olur. Şimdi $e^2 - e \in L$ ve $(e^2 - e)a = e(ea) - ea = 0$ olduğundan $e^2 - e \in N$ ve $e^2 = e$ olur. $ea = a \neq 0$ olduğundan $e \neq 0$ olur. Böylece $Re$, $L$ içinde sıfırdan farklı bir sol idealdir ve $Re = L$ olur.
:::

@fig:artw-brauer içindeki resim ispatı $R = M_2(\mathbb{Q})$ halkasında gösteriyor. $L$, ikinci sütunu $0$ olan matrislerin sol ideali olsun ve birinci sütunların $(u, v)$ düzlemi olarak çizilsin. Birinci sütunu $(2, 1)$ olan $a$ için kısa bir hesap, her $x \in L$ için $xa = 2x$ verir. Böylece $La = L$, $N = 0$ ve $e = \tfrac{1}{2} a$ olur; $e$'nin birinci sütunu $(1, \tfrac{1}{2})$'dir. Sonra $e^2 = e$ olur ve $x \in L$ için $xe = x$ olur, yani $Re = L$ olur.

::: figure fig:artw-brauer {fig=a6-artw-brauer width=0.6}
$M_2(\mathbb{Q})$ içinde Brauer lemması. $L$'nin bir matrisi, birinci sütunu $(u, v)$ olarak çizilir. Birinci sütunu $(2, 1)$ olan $a$ ile sağdan çarpma her noktayı iki katına çıkarır: $e = (1, \tfrac{1}{2})$ noktasını $a$'ya, $x = (\tfrac{3}{2}, -1)$ noktasını $(3, -2)$'ye götürür. $ea = a$ olan $e$ elemanı, lemmadaki idempotent elemandır.
:::

$L^2 \neq 0$ koşulu gereklidir. $T_2(k)$ içinde $L = kE_{12}$ sol ideali minimaldir ve $L^2 = 0$ olur. $L = Re$ ve $e^2 = e$ olsaydı $e \in L^2 = 0$ olurdu, yani $L = 0$ olurdu. Bu ise yanlıştır.

## Ölçüt

::: theorem thm:artw-no-nilpotent (Nilpotent idealler yoluyla yarı basit halkalar)
$0$ dışında nilpotent sol ideali olmayan bir sol Artin halkası yarı basittir. Yani bir sol Artin halkası, ancak ve ancak sıfırdan farklı nilpotent sol ideali yoksa yarı basittir.
:::

::: proof
$R$, sıfırdan farklı nilpotent sol ideali olmayan bir sol Artin halkası olsun. Her $L$ minimal sol ideali için $L^2 \neq 0$ olur, aksi hâlde $L$ nilpotent olurdu. $\mathcal{J}$, bazı $m \geq 0$ ve bazı $L_1, \dots, L_m$ minimal sol idealleri için
$$ R = L_1 \oplus \dots \oplus L_m \oplus J $$
olacak şekildeki $J$ sol ideallerinin kümesi olsun. $R$ bu kümededir, dolayısıyla kümenin bir minimal elemanı $J$ vardır (@def:flen-artinian-module).

$J \neq 0$ olsun. O zaman $J$, kendi içindeki sıfırdan farklı sol ideallerin bir minimal elemanı olan bir $L$ minimal sol idealini içerir. @lem:artw-brauer gereğince $e^2 = e$ olmak üzere $L = Re$ olur. $J' = J \cap R(1 - e)$ olsun. Her $x \in J$ için $x = xe + x(1 - e)$ yazılır. Burada $xe \in L \subseteq J$ olduğundan $x(1 - e) \in J'$ olur. $y = re = s(1 - e)$ elemanı $L \cap J'$ içinde yer alırsa $y = ye = s(1 - e)e = 0$ olur. Böylece $J = L \oplus J'$ olur ve şu eşitlik elde edilir:
$$ R = L_1 \oplus \dots \oplus L_m \oplus L \oplus J' . $$
Dolayısıyla $J' \in \mathcal{J}$ olur ve $L \neq 0$ olduğundan $J' \subsetneq J$ olur. Bu, $J$'nin seçimiyle çelişir. Öyleyse $J = 0$ olur ve $R$, basit sol modüller olan minimal sol ideallerin direkt toplamıdır. Yani $R$ yarı basittir. İkinci ifade, yukarıda gösterilen karşıtı ekler.
:::

::: lean thm:artw-no-nilpotent
:::

Her halkada sol ideal ve iki yanlı ideal sürümleri örtüşür. $L^m = 0$ olan nilpotent bir $L$ sol ideali için $LR$ iki yanlı bir idealdir ve $RL \subseteq L$ olduğundan $(LR)^m \subseteq L^m R = 0$ olur. Dolayısıyla sonlu boyutlu bir cebir için @thm:artw-no-nilpotent, Wedderburn'ün koşuludur. Artin koşulu olmadan teorem geçersizdir: $\mathbb{Z}$'nin $0$ dışında nilpotent ideali yoktur ve $\mathbb{Z}$ yarı basit değildir. Bölüm 12, bir Artin halkasının en büyük nilpotent idealini, yani Jacobson radikalini inceler.

Teorem, Maschke teoreminin karşıtını da verir. $G$ sonlu bir grup, $k$ ise karakteristiği $|G|$'yi bölen bir cisim olsun ve $s = \sum_{g \in G} g \in k[G]$ olsun. Her $h \in G$ için $hs = sh = s$ olur, dolayısıyla $ks$ iki yanlı bir idealdir. Ayrıca $s^2 = \sum_{h} hs = |G| \, s = 0$ olur. Böylece $ks$ sıfırdan farklı bir nilpotent idealdir ve $k[G]$ yarı basit değildir. Örneğin $\mathbb{F}_2[S_3]$ ve $\mathbb{F}_3[S_3]$ yarı basit değildir, oysa $\mathbb{F}_5[S_3]$ Maschke teoremi gereğince yarı basittir. $G = C_2$ ve $k = \mathbb{F}_2$ için $ks$, @prop:ssm-f2-c2 içindeki $L = \{0, 1 + g\}$ doğrusudur.

::: check chk:artw-nilpotent
1. $\mathbb{Z}/12$ içinde sıfırdan farklı bir nilpotent ideal bulun. $\mathbb{Z}/30$ yarı basit midir?
2. $M_2(\mathbb{Q})$ içinde $L$, birinci sütunu $0$ olan matrislerin kümesi ve $a = E_{12} + 3E_{22}$ olsun. $La = L$ midir? $ea = a$ olan bir $e \in L$ bulun.
3. $\mathbb{Q}[x]$ yarı basit midir? Sıfırdan farklı bir nilpotent ideali var mıdır?
:::

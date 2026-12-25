---
title: "Hilbert sembolü"
source: content/T5-local-fields/11-hilbert-symbol/04-lqfm-symbol.md
source_hash: "629ba8d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi rankı $3$ olan formlara bakıyoruz. $ax^2 + by^2 + cz^2$'yi $-c$ ile çarpar ve $cz$ yerine $z$ yazarsak $(-ac)x^2 + (-bc)y^2 - z^2$ elde ederiz. Demek ki $z^2 = ax^2 + by^2$ denklemini incelemek yeterlidir.

::: definition def:lqfm-symbol (Hilbert sembolü)
$K$, karakteristiği $2$ olmayan bir yerel cisim ya da $K = \mathbb{R}$ ya da $K = \mathbb{C}$ olsun. $a, b \in K^\times$ için **Hilbert sembolü** (Hilbert symbol) şudur:
$$ (a, b) = \begin{cases} 1 & \text{eğer } z^2 = ax^2 + by^2 \text{ denkleminin şöyle bir çözümü varsa: } (x, y, z) \neq (0, 0, 0) \text{, uzay: } K^3 , \\ -1 & \text{yoksa.} \end{cases} $$ {#eq:lqfm-symbol}
$\mathbb{Q}$'nun bir $v$ yeri ve $a, b \in \mathbb{Q}^\times$ için, $\mathbb{Q}_\infty = \mathbb{R}$ olmak üzere, $\mathbb{Q}_v$'deki sembolü $(a, b)_v$ ile yazıyoruz.
:::

::: lean def:lqfm-symbol
:::

Demek ki $(a, b) = 1$, $\langle a, b, -1 \rangle$ formunun izotrop olduğunu söyler. @cor:lqfm-represents gereğince bu, $\langle a, b \rangle$ formunun $1$'i temsil etmesiyle aynıdır. Üç kural hemen görülür. Sembol simetriktir: $(a, b) = (b, a)$. Yalnızca $a$ ve $b$'nin kareler modülündeki sınıflarına bağlıdır. Ayrıca bütün $b$'ler için $(1, b) = 1$'dir. Rank $3$ için şu kural geçerlidir:
$$ \langle a, b, c \rangle \text{ ancak ve ancak şu durumda izotroptur: } (-ac, -bc) = 1 . $$ {#eq:lqfm-ternary}

$\mathbb{C}$ üzerinde sembol her zaman $1$'dir. $\mathbb{R}$ üzerinde, $a$ ve $b$'nin ikisi de negatifse $-1$, öteki durumlarda $1$'dir (@exr:lqfm-real).

## Sembol ve normlar

$a$ bir kare değilse $z^2 - ax^2$, $z + x\sqrt a$'nın $K(\sqrt a)$ cisminden normudur.

::: proposition prop:lqfm-norm (Bir norm koşulu olarak sembol) {lean="none: the proof is long and is left to a later pass"}
$K$, karakteristiği $2$ olmayan bir cisim ve $a, b \in K^\times$ olsun. $z^2 = ax^2 + by^2$ denkleminin ancak ve ancak $b$, $K(\sqrt a)^\times$'in bir elemanının normuysa $K$'de aşikâr olmayan bir çözümü vardır. $a$ bir kareyse $K(\sqrt a) = K$'dir, norm birim dönüşümdür ve iki önerme de her $b$ için doğrudur.
:::

::: proof
$a = c^2$ ise $(1, 0, c)$ bir çözümdür ve $b$, $b$'nin normudur. Şimdi $a$ bir kare olmasın. $b = N(z + x\sqrt a) = z^2 - ax^2$ ise $(x, 1, z)$ bir çözümdür. $(x, y, z)$ aşikâr olmayan bir çözüm olsun. $y = 0$ ise $z^2 = ax^2$'dir ve $x \neq 0$, $a$'yı bir kare yapar, $x = 0$ ise $z = 0$ verir. Demek ki $y \neq 0$'dır ve $b = (z/y)^2 - a(x/y)^2$, $\frac zy + \frac xy\sqrt a$'nın normudur.
:::

$K(\sqrt a)^\times$'ten gelen normlar bir gruptur. Şöyle yazıyoruz:
$$ N_a = N\bigl( K(\sqrt a)^\times \bigr) = \{ b \in K^\times : z^2 = ax^2 + by^2 \text{ denkleminin aşikâr olmayan bir çözümü vardır} \} . $$ {#eq:lqfm-norm-group}
$a$ bir kare değilse $\sqrt a$'nın normu $-a$'dır, dolayısıyla her durumda $-a \in N_a$'dır. Demek ki ancak ve ancak $-ab \in N_a$ ise $b \in N_a$'dır. Sembol için bu şunu verir:
$$ (a, -a) = 1 , \qquad (a, b) = (a, -ab) , \qquad (a, a) = (a, -1) . $$ {#eq:lqfm-rules}
Son kural, $b = a$ alınan ikinci kuraldır, çünkü $-a^2$ ve $-1$ aynı sınıftadır.

$N_a$ grubu bütün $c^2 = N(c)$ karelerini içerir. Bir $K$ yerel cismi için büyüklüğü bilinir.

::: theorem thm:lqfm-symbol (Hilbert sembolü çift çarpımsaldır ve dejenere değildir) {lean="none: the proof needs the index of the squares and the norm groups of quadratic extensions, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim olsun. Bütün $a, a', b, b' \in K^\times$ için şu geçerlidir:
$$ (a, bb') = (a, b)(a, b') , \qquad (aa', b) = (a, b)(a', b) . $$ {#eq:lqfm-bimultiplicative}
$a$ bir kare değilse $(a, b) = -1$ olan bir $b \in K^\times$ vardır. Bu durumda $N_a$, $K^\times$'in indeksi $2$ olan bir alt grubudur.
:::

::: proof
$a$ bir kareyse bütün $b$'ler için $(a, b) = 1$'dir ve birinci kural geçerlidir. $a$ bir kare olmasın. O zaman $L = K(\sqrt a)$, derecesi $2$ olan bir genişlemedir. Karakteristik $2$ olmadığından bir Galois genişlemesidir ve $L$ bir yerel cisimdir. $r = 2$ asal derecesiyle @thm:lrmg-norm-index gereğince $N_a$ grubunun $K^\times$'teki indeksi $2$'dir. Bu teorem kalan sınıfı cisminin her karakteristiği için, $2$ için de, geçerlidir. Demek ki bir $b \notin N_a$ vardır ve $(a, b) = -1$'dir.

$K^\times \to K^\times/N_a \cong \{1, -1\}$ dönüşümü bir homomorfizmadır. $1$ değerini tam olarak $N_a$ üzerinde alır, dolayısıyla @prop:lqfm-norm gereğince $b \mapsto (a, b)$ dönüşümüdür. Bu, birinci kuraldır. İkincisi simetriden çıkar.
:::

::: pitfall pit:lqfm-any-field (Her cisim üzerinde doğru değildir)
$\mathbb{Q}$ üzerinde bir işareti @eq:lqfm-symbol ile tanımlarsak bu işaret çarpımsal olmaz. $a = -1$ için denklem $z^2 + x^2 = by^2$'dir. $3$, $7$ ve $21$ sayılarından hiçbiri iki rasyonel karenin toplamı değildir, dolayısıyla üçünün de işareti $-1$'dir. Ama çarpım kuralı $21 = 3 \cdot 7$ için $(-1)(-1) = 1$ verirdi. $N_a$ kümesi her cisim üzerinde bir gruptur. $2$ indeksi yerel cisimlere özgüdür.
:::

$K^\times/K^{\times 2}$ grubu $\mathbb{F}_2$ üzerinde bir vektör uzayıdır. Boyutu, $q$ tek sayıysa $2$, $K$, $\mathbb{Q}_2$'nin derecesi $d$ olan bir genişlemesiyse $d + 2$'dir (@cor:lcdv-square-classes, $\mathbb{Q}_p$ için ise @prop:padl-squares). $1$ ve $-1$ değerlerini $\mathbb{F}_2$'de $0$ ve $1$ olarak yazarsak sembol bu uzay üzerinde simetrik bir çift doğrusal formdur ve teorem onun dejenere olmadığını söyler. O zaman doğrusal cebir, sonra kullanacağımız iki olgu verir.

::: corollary cor:lqfm-duality (Önceden verilen semboller) {lean="none: the proof needs the nondegeneracy of the Hilbert symbol, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim olsun.

1. $a, a' \in K^\times$, $a$, $a'$ ve $aa'$'nün hiçbiri kare olmayacak biçimde verilsin. O zaman bütün $s, s' \in \{1, -1\}$ işaretleri için $(a, x) = s$ ve $(a', x) = s'$ olan bir $x \in K^\times$ vardır.
2. $N_a = N_{a'}$ ise $aa'$ bir karedir. Demek ki $K$'nin $\bar K$ içindeki iki farklı kuadratik genişlemesinin norm grupları farklıdır. $K^\times$'in indeksi $2$ olan her alt grubu $K^{\times 2}$'yi içerir ve tam olarak bir kuadratik genişlemenin norm grubudur.
:::

::: proof
1. $x \mapsto \bigl( (a, x), (a', x) \bigr)$ dönüşümü $\{1, -1\}^2$'ye bir homomorfizmadır. Örten değilse görüntüsü, mertebesi $2$ olan üç alt gruptan birinin içindedir ya da aşikârdır. Her durumda $(a, x)$, $(a', x)$ ya da $(aa', x)$ çarpımı bütün $x$'ler için $1$'dir. O zaman @thm:lqfm-symbol gereğince $a$, $a'$ ya da $aa'$ bir karedir.

2. $N_a = N_{a'}$ ise bütün $x$'ler için $(a, x) = (a', x)$'tir. Demek ki bütün $x$'ler için $(aa', x) = 1$'dir ve $aa'$ bir karedir. O hâlde $\sqrt{a'} \in K(\sqrt a)$'dır. $K^\times/K^{\times 2}$ vektör uzayının $N$ elemanı olsun. İndeksi $2$ olan $N - 1$ alt uzayı vardır, çünkü bunların her biri, sıfırdan farklı tam olarak bir doğrusal formun çekirdeğidir. Kuadratik genişlemeler de $N - 1$ tanedir; her $a \neq 1$ sınıfı için bir tane vardır. Norm grupları farklıdır, dolayısıyla her alt grup ortaya çıkar.
:::

::: example ex:lqfm-norm-groups ($\mathbb{Q}_2$'nin yedi norm grubu)
$\mathbb{Q}_2^\times$'in kareler modülündeki sınıfları $1, 3, 5, 7, 2, 6, 10, 14$'tür. @ex:lrmg-norms-three ve @ex:lrmg-norms-two örneklerinde $N_3 = \{1, 5, 6, 14\}$ ve $N_2 = \{1, 2, 7, 14\}$ bulduk. $\mathbb{Q}_2(\sqrt5)$ cismi dallanmamıştır, dolayısıyla @prop:lunr-norm-units gereğince normları, değerlemesi çift sayı olan sayılardır: $N_5 = \{1, 3, 5, 7\}$. Üç grup da sonraki kısımdaki @eq:lqfm-two formülünden çıkar. Geri kalanı çift doğrusal formdan çıkar. Örneğin $(6, b) = (2, b)(3, b)$'dir. Demek ki $N_6$, $N_2$ ve $N_3$'ün ikisinde de olan ya da hiçbirinde olmayan sınıfları içerir ve bu $\{1, 14, 3, 10\}$'dur.

@fig:lqfm-norms yedi grubun hepsini gösterir. Bu, yedi noktası ve yedi doğrusu olan düzlemdir: bir doğru, mertebesi $4$ olan ve $1$ sınıfı çıkarılmış bir alt gruptur.
:::

::: figure fig:lqfm-norms {fig=t5-lqfm-norms width=0.72}
$\mathbb{Q}_2$'nin yedi kuadratik genişlemesinin norm grupları. Yedi nokta, $\mathbb{Q}_2^\times$'in kareler modülündeki, $1$'den farklı sınıflarıdır. Altı doğru parçasının ve çemberin her birinin üç noktası vardır. Bunlar $1$ ile birlikte, doğrunun yanında yazılı olan cismin norm grubudur.
:::

$\mathbb{Q}_2(\sqrt a)$'nın doğrusu üzerinde her zaman $-a$ sınıfı vardır. $a$ sınıfının kendisi ancak ve ancak $(a, a) = (a, -1) = 1$ ise oradadır; örneğin $a = 2$ için oradadır, $a = 3$ için değildir.

::: check chk:lqfm-symbol
1. Yalnızca tanımla, $a + b$ sıfırdan farklı bir kareyse $(a, b) = 1$ olduğunu gösterin. $\mathbb{Q}_2$ üzerinde $(2, 7)$, $(-3, 7)$ ve $(5, -1)$ sembollerini bu yolla bulun.
2. $\mathbb{Q}_2$ üzerinde $(3, 3)$, $(3, 7)$ ve $(6, 6)$ sembollerini, kuralları kullanarak $N_3$ ve $N_2$'den bulun.
3. $K$, $q$'su tek sayı olan bir yerel cisim olsun. $K^\times/K^{\times 2}$'deki kaç $(a, b)$ sınıf çifti için $(a, b) = 1$'dir? $\mathbb{Q}_2$ için kaç tane vardır?
:::

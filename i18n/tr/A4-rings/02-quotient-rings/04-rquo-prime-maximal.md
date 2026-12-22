---
title: Asal ve maksimal idealler
source: content/A4-rings/02-quotient-rings/04-rquo-prime-maximal.md
source_hash: "f063a3a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Buradan bölümün sonuna kadar bütün halkalar [[commutative-ring|değişmelidir]]. Bir bölüm halkasının nasıl bir halka olduğunu soruyoruz. İki cevap en çok önem taşır: sıfır böleni olmayan bir bölüm halkası ve cisim olan bir bölüm halkası. Her iki durumda da cevabı idealin bir özelliği belirler.

$R$ değişmeli halkasında $1 \neq 0$ ise ve $ab = 0$ olduğunda $a = 0$ ya da $b = 0$ oluyorsa, $R$ bir tamlık bölgesidir. Yani tamlık bölgesi, $1 \neq 0$ olan ve [[zero-divisor|sıfır bölen]] içermeyen değişmeli bir halkadır. $\mathbb{Z}$, $\mathbb{Z}[i]$ ve bir $F$ cismi üzerindeki $F[x]$ halkaları tamlık bölgeleridir ve her cisim bir tamlık bölgesidir: $ab = 0$ ve $a \neq 0$ ise $b = a^{-1}ab = 0$ olur. Bölüm 3 tamlık bölgelerini ayrıntılı inceler.

## İki tür ideal

::: definition def:rquo-prime-ideal (Asal ideal)
Bir $R$ değişmeli halkasının $P$ idealine, $P \neq R$ ise ve $R$ içindeki her $a$, $b$ için $ab \in P$ olduğunda $a \in P$ ya da $b \in P$ oluyorsa **asal ideal** (prime ideal) denir.
:::

::: lean def:rquo-prime-ideal
:::

::: definition def:rquo-maximal-ideal (Maksimal ideal)
Bir $R$ değişmeli halkasının $M$ idealine, $M \neq R$ ise ve $M \subseteq J \subseteq R$ koşulunu sağlayan $J$ idealleri yalnızca $J = M$ ve $J = R$ ise **maksimal ideal** (maximal ideal) denir.
:::

::: lean def:rquo-maximal-ideal
:::

::: theorem thm:rquo-prime-maximal (Bölüm halkalarıyla asal ve maksimal idealler)
$R$ değişmeli halkasının bir $I$ ideali olsun.

1. $I$, ancak ve ancak $R/I$ bir tamlık bölgesi ise asaldır.
2. $I$, ancak ve ancak $R/I$ bir cisim ise maksimaldir.
:::

::: proof
1. $R/I$ içinde ancak ve ancak $1 \notin I$, yani $I \neq R$ ise $\bar 1 \neq \bar 0$ olur. Bir $\bar a$ sınıfı ancak ve ancak $a \in I$ ise sıfırdır ve $\bar a \bar b = \overline{ab}$ olur. Bu yüzden “$\bar a \bar b = \bar 0$ ise $\bar a = \bar 0$ ya da $\bar b = \bar 0$” koşulu, “$ab \in I$ ise $a \in I$ ya da $b \in I$” koşuluyla aynıdır.
2. @thm:rquo-correspondence gereğince $R/I$ halkasının idealleri, $R$ halkasının $I$'yı içeren idealleriyle eşleşir. $I$'nın kendisi sıfır idealle, $R$ ise $R/I$'nın tamamıyla eşleşir. Bu yüzden $I$, ancak ve ancak $R/I \neq \{\bar 0\}$ ise ve $R/I$ halkasının $\{\bar 0\}$ ile $R/I$ dışında ideali yoksa maksimaldir. @thm:rng-field-ideals gereğince bu, ancak ve ancak $R/I$ bir cisim ise gerçekleşir.
:::

::: lean thm:rquo-prime-maximal
:::

@exr:rquo-prime-maximal-proof, 2. madde için karşılık teoremi yerine elemanlarla ikinci bir ispat ister.

::: proposition prop:rquo-maximal-is-prime (Maksimal idealler asaldır)
Değişmeli bir halkada her maksimal ideal asaldır.
:::

::: proof
$M$ maksimalse $R/M$ bir cisimdir, dolayısıyla bir tamlık bölgesidir ve @thm:rquo-prime-maximal gereğince $M$ asaldır.
:::

::: lean prop:rquo-maximal-is-prime
:::

::: corollary cor:rquo-zn-field ($n$ modülünde tam sayılar ne zaman cisim olur)
$n \geq 2$ olsun. $\mathbb{Z}/n$ halkası, ancak ve ancak bir tamlık bölgesi ise cisimdir; bu da ancak ve ancak $n$ asal ise gerçekleşir.
:::

::: proof
$n$ asal ise $n\mathbb{Z}$ maksimaldir, dolayısıyla $\mathbb{Z}/n$ bir cisimdir. $1 < a, b < n$ olmak üzere $n = ab$ ise $\bar a$ ve $\bar b$ sınıfları sıfırdan farklıdır ama $\bar a \bar b = \bar 0$ olur, yani $\mathbb{Z}/n$ bir tamlık bölgesi değildir.
:::

::: lean cor:rquo-zn-field
:::

## Tam sayıların asal idealleri

$\mathbb{Z}$ halkasının idealleri, $n \geq 0$ için $n\mathbb{Z}$ kümeleridir. $\{0\}$ ideali asaldır, çünkü $\mathbb{Z}/\{0\} \cong \mathbb{Z}$ bir tamlık bölgesidir. Ama maksimal değildir, çünkü $\{0\} \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$. $\mathbb{Z}$ ideali ne asaldır ne maksimaldir. $n \geq 2$ için $n\mathbb{Z}$ ideali, ancak ve ancak maksimal ise asaldır; bu da ancak ve ancak $n$ asal ise gerçekleşir. Yani $\mathbb{Z}$ halkasının asal idealleri $(0)$ ve $(p)$ idealleridir, maksimal idealleri ise $(p)$ idealleridir (@fig:rquo-spec-z).

::: figure fig:rquo-spec-z {fig=a4-rquo-spec-z width=0.9}
$\mathbb{Z}$ halkasının asal idealleri. $(0)$ ideali en üstte, $(2), (3), (5), \dots, (19)$ maksimal idealleri alt sıradadır. $(0) \subseteq (p)$ olduğu için $(0)$ her $(p)$ idealine bir çizgiyle bağlanır. İki $(p)$ ve $(q)$ idealini birleştiren çizgi yoktur.
:::

## Asal ama maksimal olmayan idealler

$\mathbb{Z}$ içinde maksimal olmayan tek asal ideal $(0)$'dır. Daha büyük halkalarda daha fazlası vardır.

::: example ex:rquo-zx-chain ($\mathbb{Z}[x]$ içinde asal ideallerden bir zincir)
$0$ noktasında değerlendirme, $\mathbb{Z}[x]$ halkasını $\mathbb{Z}$'ye örten biçimde gönderir ve çekirdeği $(x)$'tir: sabit terimi $0$ olan bir polinom, $x$ ile bir polinomun çarpımıdır. Yani $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$. Bu bir tamlık bölgesidir ama cisim değildir, bu yüzden $(x)$ asaldır ama maksimal değildir.

Şimdi $\varphi : \mathbb{Z}[x] \to \mathbb{F}_2$ dönüşümü $\varphi(f) = \overline{f(0)}$ olsun, yani $0$ noktasında değerlendirmenin ardından 2 modülünde indirgeme. Bu dönüşüm örtendir ve çekirdeği, sabit terimi çift olan $f$ polinomlarının kümesidir. Böyle her $f$, $f(0) = 2k$ olmak üzere $f(0) + xg$ biçimindedir, dolayısıyla $(2, x)$ idealindedir. Tersine, $2$ ve $x$ çekirdekte yer alır. Yani $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ ve $(2, x)$ maksimaldir.

$\mathbb{Z}[x]$ bir tamlık bölgesidir, bu yüzden $(0)$ da asaldır. Bu, üç asal idealden oluşan bir zincir verir:
$$ (0) \subsetneq (x) \subsetneq (2, x), $$
bölüm halkaları sırasıyla $\mathbb{Z}[x]$, $\mathbb{Z}$ ve $\mathbb{F}_2$'dir (@fig:rquo-prime-chain). @exr:rquo-2x-not-principal, $(2, x)$ idealinin bir [[principal-ideal|esas ideal]] olmadığını gösterir.
:::

::: figure fig:rquo-prime-chain {fig=a4-rquo-prime-chain width=0.9}
Solda: $\mathbb{Z}[x]$ halkasının $(0) \subset (x) \subset (2, x)$ asal ideal zinciri. Sağda: her ideale göre bölüm halkası; bunlar $\mathbb{Z}[x]$, $\mathbb{Z}$ ve $\mathbb{F}_2$'dir. Yalnızca sonuncusu bir cisimdir, bu yüzden yalnızca $(2, x)$ maksimaldir.
:::

Bir $F$ cismi üzerinde $F[x]$ halkasının $(x - a)$ ideali @ex:rquo-evaluation gereğince maksimaldir ve @sec:rquo-adjoin, $F[x]$ halkasının bütün maksimal ideallerini bulur.

## Ters görüntüler

@prop:rquo-image-preimage gereğince bir idealin ters görüntüsü bir idealdir. Bir asal idealin ters görüntüsü asaldır (@exr:rquo-preimage-prime). Bir maksimal idealin ters görüntüsü maksimal olmak zorunda değildir: $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü, $\mathbb{Q}$ cisminin maksimal ideali $(0)$'ı $(0)$'a geri çeker ve bu ideal $\mathbb{Z}$ içinde maksimal değildir.

::: pitfall pit:rquo-whole-ring (Bütün halka asal değildir)
Tanımlar $P \neq R$ ve $M \neq R$ koşulunu ister. Bu kural olmasa sıfır halkası $R/R$ hem tamlık bölgesi hem cisim sayılırdı ve teoremler bozulurdu. Kural, 1'in asal sayı sayılmaması uzlaşmasıyla uyumludur. Aynı şekilde $(0)$ yalnızca bir tamlık bölgesinde asaldır: $\mathbb{Z}/6$ içinde $\bar 2 \cdot \bar 3 = \bar 0$ olduğu için $(\bar 0)$ asal değildir.
:::

::: check chk:rquo-prime-maximal
1. $\mathbb{Z}$ halkasının $(4)$, $(7)$ ve $(0)$ ideallerinden hangileri asaldır? Hangileri maksimaldir?
2. $(x)$ ideali $\mathbb{Q}[x]$ içinde maksimal midir? $\mathbb{Z}[x]$ içinde maksimal midir?
3. $\mathbb{Z}/12$ halkasının asal ideallerini bulun.
4. $(3, x)$ ideali $\mathbb{Z}[x]$ içinde maksimal midir?
:::

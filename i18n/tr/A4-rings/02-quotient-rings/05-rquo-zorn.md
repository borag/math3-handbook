---
title: Maksimal idealler vardır
source: content/A4-rings/02-quotient-rings/05-rquo-zorn.md
source_hash: "d92f61a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Maksimal idealler cisimleri verir, bu yüzden onlardan çok sayıda isteriz. $\mathbb{Z}$ içinde $n \geq 2$ olmak üzere $n\mathbb{Z}$ ideali, $n$'yi bölen her $p$ asalı için $p\mathbb{Z}$ içinde yer alır. Genel bir halkada böyle bir çarpanlara ayırma yoktur ve başka bir argümana ihtiyaç duyarız.

## Tam sayılarda tırmanış

$\mathbb{Z}$ içinde has bir $I_1$ idealiyle başlayın. Bu ideal maksimal değilse, $I_1 \subsetneq I_2$ olacak şekilde has bir $I_2$ ideali seçin ve sürdürün. $I_k = n_k\mathbb{Z}$ ile bu şunu verir:
$$ n_1\mathbb{Z} \subsetneq n_2\mathbb{Z} \subsetneq n_3\mathbb{Z} \subsetneq \cdots , $$
ve her $n_{k+1}$, $n_k$'nin $n_k$'den küçük bir bölenidir. Pozitif tam sayılar sonsuza kadar azalamaz, bu yüzden tırmanış bir maksimal idealde durur. Bu argüman, ideallerin kesin artan her zincirinin sonlu olduğu her halkada işler. Bölüm 11 bu halkaları inceler.

@ex:rquo-continuous içindeki $[0, 1]$ üzerinde sürekli fonksiyonlar gibi başka halkaların sonsuz ideal zincirleri vardır. Bunlar için [[zorns-lemma|Zorn lemması]] gerekir (@thm:fld-zorn).

## Krull teoremi

::: proposition prop:rquo-maximal-exists (Maksimal idealler vardır)
$R$ değişmeli bir halka ve $I \neq R$ bir ideal olsun. O zaman $I$, $R$'nin bir maksimal idealinde yer alır.
:::

::: proof
$\mathcal{S}$, $I \subseteq J$ ve $J \neq R$ olacak şekilde $R$'nin $J$ idealleri kümesi olsun ve kapsama ile sıralansın. $I \in \mathcal{S}$ olduğundan bu küme boş değildir. $\mathcal{S}$ içindeki her [[chain-in-order|zincirin]] $\mathcal{S}$ içinde bir üst sınırı olduğunu kontrol ederiz (@def:fld-chain). Boş zincirin üst sınırı $I$ idealidir.

$\mathcal{C}$, $\mathcal{S}$ içinde boş olmayan bir zincir olsun ve $U$, $\mathcal{C}$ içindeki ideallerin birleşimi olsun. O zaman $U$ bir idealdir:

- $a, b \in U$ olsun; $a \in J_1$ ve $b \in J_2$ ve $J_1$, $J_2$ ikisi de $\mathcal{C}$ içinde olsun. $\mathcal{C}$ bir zincir olduğundan biri ötekini içerir; örneğin $J_1 \subseteq J_2$ olsun. O zaman $a - b \in J_2 \subseteq U$.
- $a \in U$ ve $r \in R$ olsun; örneğin $a \in J_1$ olsun. O zaman $ra \in J_1 \subseteq U$.

Ayrıca $I \subseteq U$ ve $1 \notin U$, çünkü $1$ hiçbir has idealde yer almaz. Yani $U \in \mathcal{S}$ ve $U$, $\mathcal{C}$'nin her üyesini içerir.

Zorn lemmasına göre $\mathcal{S}$'nin bir [[maximal-element|maksimal elemanı]] $M$ vardır. O zaman $M$ bir maksimal idealdir. Gerçekten, $M \subseteq J \neq R$ olacak şekilde bir $J$ ideali alalım. O zaman $J \in \mathcal{S}$ olur, dolayısıyla $M$'nin seçimine göre $J = M$.
:::

::: lean prop:rquo-maximal-exists
:::

Dikkat isteyen adım $1 \notin U$ olmasıdır. Has ideal, $1$'i içermeyen bir idealdir ve $1$ içermeyen ideallerin birleşiminde de $1$ yoktur. Halkanın birim elemanına ihtiyaç duyduğu yer burasıdır.

::: corollary cor:rquo-nonunit-maximal (Tersinir olmayan her eleman bir maksimal idealde yer alır)
$R$, $1 \neq 0$ olan değişmeli bir halka olsun.

1. $R$'nin bir maksimal ideali vardır.
2. $R$'nin [[ring-unit|tersinir eleman]] olmayan bir $a$ elemanı bir maksimal idealde yer alır.
:::

::: proof
1. @prop:rquo-maximal-exists önermesini $I = \{0\}$ için uygulayın; $1 \neq 0$ olduğundan bu ideal hastır.
2. $(a) = \{ra : r \in R\}$ ideali, ancak ve ancak bir $r$ için $ra = 1$ ise, yani $a$ tersinir ise $1$'i içerir. Dolayısıyla $(a)$ hastır ve @prop:rquo-maximal-exists ona uygulanır.
:::

::: lean cor:rquo-nonunit-maximal
:::

::: pitfall pit:rquo-no-one (Birim elemanı olmayan halka)
Bu kitapta bir halkanın $1$'i vardır. Onsuz teorem bozulabilir. $(\mathbb{Q}, +)$ grubuna, bütün $a$ ve $b$ için $ab = 0$ çarpımını verin. O zaman her alt grup bir idealdir. $H$'nin maksimal bir ideal olduğunu varsayalım. O zaman $\mathbb{Q}/H$, kendisinden ve $\{0\}$'dan başka alt grubu olmayan bir grup olurdu, dolayısıyla mertebesi bir $p$ asalı olan devirli bir grup olurdu. O zaman her rasyonel $a$ için $pa \in H$ olur. Ama her rasyonel $p \cdot (a/p)$ biçimindedir, yani $H = \mathbb{Q}$, bu bir çelişkidir. Demek ki bu halkanın maksimal ideali yoktur.
:::

Zorn lemması $M$'nin var olduğunu ispatlar ama onu nasıl bulacağımızı söylemez (@pit:fld-zorn-not-algorithm). Bu kitaptaki halkalar için bir maksimal ideal çoğu zaman doğrudan bulunabilir. $F[x]$ içinde, @sec:rquo-adjoin kısmında gösterildiği gibi, has bir $(f)$ ideali, $f$'nin her indirgenemez $g$ çarpanı için $(g)$ içinde yer alır. Bir sonraki örnekte Zorn lemmasının işini kompaktlık görür.

## Sürekli fonksiyonlar

::: example ex:rquo-continuous ($C[0, 1]$ halkasının maksimal idealleri)
$R = C[0, 1]$, $[0, 1]$ üzerinde sürekli gerçek fonksiyonların halkası olsun; toplam ve çarpım değerler üzerinden alınır. Her $c \in [0, 1]$ için $c$ noktasında değerlendirme $R$'yi $\mathbb{R}$'ye örten biçimde gönderir, bu yüzden çekirdeği
$$ M_c = \{f \in R : f(c) = 0\} $$
@thm:rquo-first-isomorphism ve @thm:rquo-prime-maximal gereğince bir maksimal idealdir.

Her maksimal $M$ idealinin bir $M_c$ olduğunu gösteririz. Önce $M$'nin hiçbir $M_c$ içinde yer almadığını varsayalım. O zaman her $c$ için $f_c(c) \neq 0$ olan bir $f_c \in M$ vardır ve süreklilikten dolayı $f_c$'nin $c$ çevresindeki açık bir $U_c$ aralığında sıfırı yoktur. $[0, 1]$ aralığı kompakt olduğundan bu aralıklardan sonlu tanesi, örneğin $U_{c_1}, \dots, U_{c_k}$, onu örter. $g$ şu fonksiyon olsun:
$$ g = f_{c_1}^2 + \cdots + f_{c_k}^2 . $$
O zaman $g \in M$ ve her $t$ için $g(t) > 0$ olur, çünkü $f_{c_i}$ fonksiyonlarından birinin $t$ yakınında sıfırı yoktur. Dolayısıyla $1/g$ süreklidir, $g$ tersinirdir ve $M = R$ olur; bu bir çelişkidir. Yani bir $c$ için $M \subseteq M_c$ ve $M$ maksimal olduğundan $M = M_c$.

Böylece $C[0, 1]$ halkasının maksimal idealleri $[0, 1]$ aralığının noktalarına karşılık gelir. Bölüm 11 noktalar ile maksimal idealler arasındaki bu bağa geri döner.
:::

::: check chk:rquo-zorn
1. $\mathbb{Z}$ içinde $(60)$'ı içeren bir maksimal ideal bulun. Kaç tane vardır?
2. @prop:rquo-maximal-exists ispatında $\mathcal{C}$'nin bir zincir olduğu nerede kullanılıyor?
3. $\{f \in C[0,1] : f(0) = f(1) = 0\}$ ideali maksimal midir? Onu içeren bir maksimal ideal söyleyin.
:::

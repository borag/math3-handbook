---
title: Yansıyan, simetrik, ters simetrik ve geçişken bağıntılar
source: content/F1-proofs/06-relations/02-relation-properties.md
source_hash: "c7776b31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küme üzerindeki bir bağıntının dört özelliği tekrar tekrar karşımıza çıkar. Her biri “her” içeren bir önermedir. Bu yüzden onu keyfî bir elemanla ispatlar, tek bir karşı örnekle çürütürsünüz. Bu kısımda $R$, bir $A$ kümesi üzerinde bir bağıntıdır.

## Dört özellik

::: definition def:reflexive (Yansıyan bağıntı)
Her $a \in A$ için $a \mathrel{R} a$ ise $R$ bağıntısına **yansıyan** (reflexive) denir.
:::

::: lean def:reflexive
:::

::: definition def:rel-symmetric (Simetrik bağıntı)
Her $a, b \in A$ için $a \mathrel{R} b$ koşulu $b \mathrel{R} a$ koşulunu gerektiriyorsa $R$ bağıntısına **simetrik** (symmetric) denir.
:::

::: lean def:rel-symmetric
:::

::: definition def:antisymmetric (Ters simetrik bağıntı)
Her $a, b \in A$ için $a \mathrel{R} b$ ve $b \mathrel{R} a$ birlikte $a = b$ eşitliğini gerektiriyorsa $R$ bağıntısına **ters simetrik** (antisymmetric) denir.
:::

::: lean def:antisymmetric
:::

::: definition def:transitive (Geçişken bağıntı)
Her $a, b, c \in A$ için $a \mathrel{R} b$ ve $b \mathrel{R} c$ birlikte $a \mathrel{R} c$ koşulunu gerektiriyorsa $R$ bağıntısına **geçişken** (transitive) denir.
:::

::: lean def:transitive
:::

Her özelliğin yönlü çizgede bir resmi vardır ve @fig:relation-properties içindeki resim her özellik için birer bağıntı gösterir.

- Yansıyan: her noktada bir ilmek vardır. Tabloda köşegende yalnızca birler bulunur.
- Simetrik: iki nokta arasındaki her okun bir geri oku vardır. Tablo, köşegene göre yansıtılınca aynı kalır.
- Ters simetrik: farklı hiçbir iki noktanın iki yönde de oku yoktur.
- Geçişken: iki ok $a \to b \to c$ yolunu oluşturduğunda $a \to c$ kestirmesi de vardır.

::: figure fig:relation-properties {fig=f1-relation-properties width=0.95}
$\{1, 2, 3\}$ üzerinde dört bağıntı, her özellik için bir tane. (a) Her noktada bir ilmek. (b) Her okun bir geri oku var. (c) Hiçbir iki noktanın iki yönde oku yok ve ilmeğe izin var. (d) $1 \to 2 \to 3$ yolunun $1 \to 3$ kestirmesi var.
:::

## Örnekler

Tablo, bildiğiniz bazı bağıntıların özelliklerini verir. Her satırda “evet”, özelliğin bütün elemanlar için sağlandığı anlamına gelir.

| Bağıntı | Küme | Yansıyan | Simetrik | Ters simetrik | Geçişken |
| --- | --- | --- | --- | --- | --- |
| $a = b$ | herhangi bir küme | evet | evet | evet | evet |
| $a < b$ | $\mathbb{R}$ | hayır | hayır | evet | evet |
| $a \leq b$ | $\mathbb{R}$ | evet | hayır | evet | evet |
| $a$, $b$'yi böler | pozitif tam sayılar | evet | hayır | evet | evet |
| $a$, $b$'yi böler | $\mathbb{Z}$ | evet | hayır | hayır | evet |
| $S \subseteq T$ | $\mathcal{P}(X)$ | evet | hayır | evet | evet |
| $\lvert a - b \rvert \leq 1$ | $\mathbb{R}$ | evet | evet | hayır | hayır |
| $a$, $b$'nin kardeşidir | insanlar | hayır | evet | hayır | hayır |

Bazı satırlar için bir açıklama gerekir. $<$ bağıntısı ters simetriktir, çünkü “$a < b$ ve $b < a$” hiçbir zaman doğru olmaz. Bu yüzden @def:antisymmetric tanımındaki koşullu önerme, hipotezi yanlış olduğu için doğrudur (Bölüm 1). Tam sayılarda bölünebilme ters simetrik değildir, çünkü $2$, $-2$'yi böler ve $-2$, $2$'yi böler ama $2 \neq -2$. Sonraki örneğin gösterdiği gibi, pozitif tam sayılarda bu olamaz. $\lvert a - b \rvert \leq 1$ bağıntısı geçişken değildir: $\lvert 0 - 1 \rvert \leq 1$ ve $\lvert 1 - 2 \rvert \leq 1$ ama $\lvert 0 - 2 \rvert = 2$.

## İspatlar ve karşı örnekler

Dört tanım, Bölüm 5'te birebir ve örten tanımlarının verdiği gibi kalıplar verir.

- $R$'nin geçişken olduğunu ispatlamak için: $a \mathrel{R} b$ ve $b \mathrel{R} c$ olacak biçimde $a, b, c \in A$ alın ve $a \mathrel{R} c$ sonucunu çıkarın.
- $R$'nin geçişken olmadığını ispatlamak için: $a \mathrel{R} b$ ve $b \mathrel{R} c$ olduğu hâlde $a \mathrel{R} c$ olmayan üç eleman bulun.

Diğer üç özellik de aynı biçimde işler.

::: example ex:rel-divides-order (Pozitif tam sayılarda bölünebilme)
$A$ pozitif tam sayılar kümesi olsun ve $a \mathrel{D} b$, “$a$, $b$'yi böler” anlamına gelsin.

- Yansıyan: $a = a \cdot 1$ olduğundan $a \mathrel{D} a$.
- Geçişken: $a \mathrel{D} b$ ve $b \mathrel{D} c$ olsun. O zaman bazı $k$ ve $l$ tam sayıları için $b = ak$ ve $c = bl$ olur. Yani $c = (ak)l = a(kl)$ ve $kl$ bir tam sayıdır. Dolayısıyla $a \mathrel{D} c$.
- Ters simetrik: $a \mathrel{D} b$ ve $b \mathrel{D} a$ olsun. O zaman $b = ak$ ve $a = bl$ olur ve $a$ ile $b$ pozitif olduğu için $k, l$ de pozitiftir. Böylece $a = akl$, dolayısıyla $kl = 1$, dolayısıyla $k = l = 1$ ve $a = b$.
- Simetrik değil: $1 \mathrel{D} 2$ ama 2, 1'i bölmez.
:::

Ters simetri ispatında $a$ ve $b$'nin pozitif olduğunu kullandık. İspat, $k = l = -1$ olabilen $\mathbb{Z}$ üzerinde tam burada bozulur.

::: pitfall pit:rel-symmetric-transitive (Simetrik ve geçişken olmak yansıyan olmak demek değildir)
İşte simetrik ve geçişken bir bağıntının yansıyan olduğunu savunan yanlış bir ispat. “$a \in A$ olsun. $a \mathrel{R} b$ olacak biçimde bir $b$ alın. Simetriden $b \mathrel{R} a$ olur. Geçişkenlikten, $a \mathrel{R} b$ ve $b \mathrel{R} a$ koşullarından $a \mathrel{R} a$ elde ederiz.” Hata ikinci adımdadır: $a \mathrel{R} b$ olan hiçbir $b$ olmayabilir. Örneğin $\{1, 2\}$ üzerinde $\{(1, 1)\}$ bağıntısı simetrik ve geçişkendir ama $(2, 2)$ eksik olduğu için yansıyan değildir. İspat doğru bir şey de gösterir: her $a$ en az bir elemanla ilişkiliyse simetrik ve geçişken bir bağıntı yansıyandır.
:::

::: remark rem:rel-antisymmetric-not-opposite (Ters simetrik, “simetrik değil” demek değildir)
“Ters simetrik”, “simetrik değil” anlamına gelmez. Eşitlik hem simetrik hem ters simetriktir. $\{1, 2, 3\}$ üzerindeki $\{(1, 2), (2, 1), (1, 3)\}$ bağıntısı ikisi de değildir: $(1, 2)$ ikilisini ve onun aynadaki karşılığı $(2, 1)$'i içerdiği için ters simetrik değildir, $(1, 3)$'ü içerip $(3, 1)$'i içermediği için de simetrik değildir.
:::

::: check chk:rel-properties
1. $\{1, 2, 3\}$ üzerindeki $\{(1, 1), (1, 2), (2, 1), (2, 2), (3, 3)\}$ bağıntısı dört özellikten hangilerine sahiptir?
2. $\mathbb{Z}$ üzerinde $a \mathrel{R} b$, “$a + b$ çifttir” anlamına gelsin. $R$'nin yansıyan, simetrik ve geçişken olduğunu ispatlayın.
3. Boş olmayan bir küme üzerindeki boş bağıntı yansıyan mıdır? Simetrik midir? Geçişken midir?
:::

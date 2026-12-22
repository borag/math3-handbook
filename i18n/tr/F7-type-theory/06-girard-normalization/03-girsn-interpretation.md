---
title: "Tiplerin yorumu"
source: content/F7-type-theory/06-girard-normalization/03-girsn-interpretation.md
source_hash: "9f051cf9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Serbest tip değişkenleri içeren bir tip, her serbest değişkene bir aday verildiğinde bir aday olarak okunur. Ok, adayların oku olur ve $\forall X$, bütün adaylar üzerindeki kesişim olur.

::: definition def:girsn-interpretation (Tiplerin yorumu)
Bir değerleme $\rho$, her $X$ tip değişkenine bir $\rho X$ adayı atar ve $\rho[X \mapsto R]$, $X$'in $R$'ye gönderildiği $\rho$ değerlemesidir. Bir $A$ tipinin $[\![A]\!]\rho$ yorumu, $A$ üzerinde özyineleme ile tanımlanır:
$$ [\![X]\!]\rho = \rho X, \qquad [\![A \to B]\!]\rho = [\![A]\!]\rho \to [\![B]\!]\rho, \qquad [\![\forall X.A]\!]\rho = \bigcap_{R \in \mathcal{C}} [\![A]\!]\rho[X \mapsto R]. $$
:::

::: lean def:girsn-interpretation
:::

$\forall X.A$ için olan madde yalnızca $A$'yı, başka değerlemelerle kullanır. Bu yüzden tanım, tip üzerinde bir özyinelemedir. @fig:girsn-interpretation içindeki resim, maddeleri $\mathrm{Nat}$ tipine uygular. @thm:girsn-candidates ile gösterildiği gibi, tiplerin yorumları üçüncü maddedeki $R$ adayları arasındadır, ama tanımın buna ihtiyacı yoktur. İlk örnek olarak, $[\![\forall X.X]\!]\rho$ bütün adayların kesişimidir ve bu, @prop:girsn-forall gereğince $\mathrm{N}_0$'dır. $\lambda x.x$ terimi $[\![\forall X.X \to X]\!]\rho$ içindedir: her $R$ adayı ve her $N \in R$ için $(\lambda x.x) N$ terimi nötrdür. Onun indirgenmiş terimleri $N$ ve $N \to_\beta N'$ olan $(\lambda x.x) N'$ terimleridir, bu yüzden CR3 ve $\nu(N)$ üzerinde bir tümevarımla $R$ içindedir. $\lambda x.\lambda y.y$ terimi ise bu kümenin içinde değildir, çünkü $R = \mathrm{N}_0$ ve $N = x$ için $(\lambda x.\lambda y.y)\,x$ terimi $\lambda y.y$ soyutlamasına indirgenir.

::: figure fig:girsn-interpretation {fig=f7-girsn-interpretation width=1.0}
$\mathrm{Nat} = \forall X.(X \to X) \to X \to X$ tipi bir ağaç olarak, her düğüm için @def:girsn-interpretation ile $\rho[X \mapsto R]$ altında verilen kümeyle birlikte. Her $X$ yaprağı $R$ verir, her ok iki çocuğunun adaylarının okunu verir ve kök, bütün $R$ adayları üzerindeki kesişimi alır.
:::

::: theorem thm:girsn-candidates (Tipler adaydır)
Her $A$ tipi ve her $\rho$ değerlemesi için $[\![A]\!]\rho$ kümesi bir adaydır.
:::

::: proof
$A$ üzerinde tümevarımla. Bir değişken için $\rho X$ bir adaydır. $A \to B$ için $[\![A]\!]\rho$ ve $[\![B]\!]\rho$ kümeleri tümevarım hipotezi gereğince adaydır ve onların oku da @prop:girsn-arrow gereğince adaydır. $\forall X.A$ için her $[\![A]\!]\rho[X \mapsto R]$ kümesi, $A$ için tümevarım hipotezi ve $\rho[X \mapsto R]$ değerlemesi gereğince bir adaydır. Ailenin en az bir üyesi vardır, çünkü SN bir adaydır (@prop:girsn-sn-candidate). Bu yüzden kesişimi @prop:girsn-forall gereğince bir adaydır.
:::

::: lean thm:girsn-candidates
:::

Tümevarım hipotezi bütün değerlemeler için aynı anda kullanılır. Sabit bir $A$ tipi için $[\![A]\!]\rho$ kümesi, ikinci mertebeden aritmetiğin bir formülüyle tanımlanır: terimler sayılarla kodlanır ve $A$'nın her $\forall$'ı için terim kümeleri üzerinde bir niceleyici kullanılır. Bu niceleyicilerin sayısı $A$ ile birlikte büyür. Bu yüzden bu formüller bütün $A$ tipleri için tek bir formül vermez ve $A$ üzerindeki tümevarım ikinci mertebeden aritmetiğin bir tümevarımı değildir. @sec:girsn-consistency bunun önlenemeyeceğini gösterir: @thm:girsn-unprovable gereğince başka hiçbir formül hepsinin işini yapamaz.

## Yerine koyma

${\forall}\mathrm{E}$ kuralı, $\forall X.A$ tipini bir $A[X := B]$ örneğiyle değiştirir. Sonraki kısmın ispatındaki bu kural durumu, örneğin yorumunu gerektirir. Bunu sonraki önerme verir.

::: proposition prop:girsn-substitution (Tiplerde yerine koyma)
1. $\operatorname{FTV}(A)$ içindeki her $X$ için $\rho X = \sigma X$ ise $[\![A]\!]\rho = [\![A]\!]\sigma$ olur.
2. Bütün $A$ ve $B$ tipleri için $[\![A[X := B]]\!]\rho = [\![A]\!]\rho[X \mapsto [\![B]\!]\rho]$ olur.
:::

::: proof
İki madde de $A$ üzerinde, bütün değerlemeler için aynı anda tümevarımla gösterilir.

1. Değişken durumu hipotezden, $\to$ durumu tümevarım hipotezinden gelir. $\forall Y.D$ için $\rho[Y \mapsto R]$ ve $\sigma[Y \mapsto R]$ değerlemeleri $\operatorname{FTV}(D) \subseteq \operatorname{FTV}(\forall Y.D) \cup \{Y\}$ üzerinde uyuşur. Bu yüzden tümevarım hipotezi her $R$ için aynı kümeyi verir ve kesişimler eşittir.
2. $\rho' = \rho[X \mapsto [\![B]\!]\rho]$ olsun. $A = X$ için iki taraf da $[\![B]\!]\rho$'dur ve $Y \ne X$ olan bir değişken için ikisi de $\rho Y$'dir. $\to$ durumu tümevarım hipotezinden gelir. $A = \forall Y.D$ için $Y$'yi, $Y \ne X$ ve $Y \notin \operatorname{FTV}(B)$ olacak şekilde yeniden adlandırın. O zaman $A[X := B] = \forall Y.D[X := B]$ olur ve her $R$ adayı için tümevarım hipotezi şunu verir:
$$ [\![D[X := B]]\!]\rho[Y \mapsto R] = [\![D]\!]\rho[Y \mapsto R][X \mapsto [\![B]\!]\rho[Y \mapsto R]]. $$
Birinci madde gereğince, $Y$ $B$ içinde serbest olmadığından $[\![B]\!]\rho[Y \mapsto R] = [\![B]\!]\rho$ olur. $X \ne Y$ olduğundan $X$ ve $Y$ üzerindeki güncellemeler değişmelidir, bu yüzden sağ taraf $[\![D]\!]\rho'[Y \mapsto R]$ olur. $R$ üzerindeki kesişim $[\![A[X := B]]\!]\rho = [\![\forall Y.D]\!]\rho'$ eşitliğini verir.
:::

::: lean prop:girsn-substitution
:::

Önerme, Bölüm 5'teki bağıntısal yorum için @lem:sysf-relation lemmasının 3. maddesinin biçimindedir. Orada bir tip bir bağıntı olarak, burada ise bir terim kümesi olarak okunur. İki okumada da $\forall$, okumanın bütün nesneleri üzerinde değişir.

::: check chk:girsn-interpretation
1. $\rho X = \mathrm{SN}$ olsun. $\lambda x.x\,x$ terimi $[\![X \to X]\!]\rho$ içinde midir?
2. $[\![\forall X.\forall Y.X]\!]\rho = \mathrm{N}_0$ olduğunu gösterin.
3. $A$ kapalı olduğunda $[\![A]\!]\rho$ neden $\rho$'ya bağlı değildir?
:::

---
title: Sonlu ötesi tümevarım
source: content/F3-set-theory/04-transfinite-recursion/01-tfr-induction.md
source_hash: "0c8f870b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{N}$ üzerinde güçlü tümevarım (@thm:strong-induction) şunu söyler: bir özellik, $n$'nin altındaki bütün sayılar için sağlandığı her durumda $n$ için de sağlanıyorsa, bu özellik bütün $n$ için sağlanır. İspat yalnızca şunu kullanır: doğal sayıların boş olmayan her kümesinin bir en küçük elemanı vardır. Her iyi sıralamanın bu özelliği vardır; bu yüzden aynı ispat her iyi sıralamada ve bütün ordinallerin sınıfında da işe yarar.

## İyi sıralamada tümevarım

Bir $(W, <)$ iyi sıralaması ve $a \in W$ için $W_a = \{x \in W : x < a\}$ dilimi, @def:wo-initial-segment içindeki gibi, $a$'nın altındaki noktaların kümesidir.

::: theorem thm:tfr-induction (Sonlu ötesi tümevarım)
1. $(W, <)$ bir iyi sıralama ve $A \subseteq W$ olsun. Her $a \in W$ için, $W_a \subseteq A$ ise $a \in A$ olduğunu varsayalım. O zaman $A = W$ olur.
2. $\varphi(x)$ bir formül olsun. Her $\alpha$ ordinali için, bütün $\beta < \alpha$ değerlerinde $\varphi(\beta)$ sağlanıyorsa $\varphi(\alpha)$ da sağlandığını varsayalım. O zaman her $\alpha$ ordinali için $\varphi(\alpha)$ sağlanır.
:::

::: proof
1. $A \ne W$ olduğunu varsayalım. O zaman $W \setminus A$, $W$'nin boş olmayan bir alt kümesidir ve bir en küçük elemanı $a$ vardır. $a$ en küçük olduğu için her $x < a$ elemanı $A$'dadır, yani $W_a \subseteq A$ olur. Hipotez $a \in A$ sonucunu verir, bu bir çelişkidir.
2. Bir $\gamma$ ordinali için $\varphi(\gamma)$ sağlanmadığını varsayalım. Ayırma ile $S = \{\beta \in \gamma + 1 : \neg \varphi(\beta)\}$ bir kümedir. $\gamma \in S$ olduğundan $S$, ordinallerden oluşan boş olmayan bir kümedir ve @prop:wo-sup gereğince bir en küçük elemanı $\alpha$ vardır. Her $\beta < \alpha$ elemanı $\gamma + 1$ içindedir ve $S$ içinde değildir, bu yüzden $\varphi(\beta)$ sağlanır. Hipotez $\varphi(\alpha)$ sonucunu verir, bu bir çelişkidir.
:::

::: lean thm:tfr-induction
:::

Teoremin ilkesine **sonlu ötesi tümevarım** (transfinite induction) denir. Hipotez tümevarım adımıdır ve ayrı bir başlangıç adımı yoktur. $W$'nin en küçük noktası $a$ için $W_a$ boştur, bu yüzden $a$ için adım, $a \in A$ olduğunu hiçbir yardım almadan ispatlamanızı ister.

Madde 2, bütün ordinallerin sınıfı hakkında bir önermedir ve bu sınıf bir küme değildir (@thm:wo-burali-forti). Bu yüzden bir şemadır: her $\varphi$ formülü için bir teorem. İspat, en küçük karşı örneği bulmak için $\gamma + 1$ kümesine geçer, çünkü bütün karşı örneklerin sınıfı bir küme olmak zorunda değildir.

## Üç durum

Uygulamada $\alpha$ için adım üç duruma ayrılır, çünkü her ordinal $0$, bir ardıl ya da bir limittir (@prop:wo-three-kinds).

::: proposition prop:tfr-induction-three (Üç durumlu tümevarım)
$\varphi(x)$ bir formül olsun. Şunları varsayalım:

1. $\varphi(0)$ sağlanır;
2. her $\alpha$ ordinali için $\varphi(\alpha)$, $\varphi(\alpha + 1)$ sonucunu verir;
3. her $\lambda$ limit ordinali için, bütün $\beta < \lambda$ değerlerinde $\varphi(\beta)$ sağlanıyorsa $\varphi(\lambda)$ da sağlanır.

O zaman her $\alpha$ ordinali için $\varphi(\alpha)$ sağlanır.
:::

::: proof
@thm:tfr-induction içindeki hipotezi kontrol ederiz. $\alpha$, bütün $\beta < \alpha$ için $\varphi(\beta)$ sağlanan bir ordinal olsun. $\alpha = 0$ ise madde 1 gereğince $\varphi(\alpha)$ sağlanır. $\alpha = \beta + 1$ ise $\beta < \alpha$ olduğundan $\varphi(\beta)$ sağlanır ve madde 2 $\varphi(\alpha)$ sonucunu verir. $\alpha$ bir limit ise madde 3 $\varphi(\alpha)$ sonucunu verir.
:::

::: lean prop:tfr-induction-three
:::

::: example ex:tfr-increasing (Artan dönüşümler yukarı gider)
$f$, ordinallerden ordinallere giden ve kesin artan bir sınıf fonksiyonu olsun: $\alpha < \beta$ ise $f(\alpha) < f(\beta)$. O zaman her $\alpha$ ordinali için $\alpha \le f(\alpha)$ olur. Bunu @thm:tfr-induction ile ispatlarız. Her $\beta < \alpha$ için $\beta \le f(\beta)$ olsun. $\beta < \alpha$ için $\beta \le f(\beta) < f(\alpha)$ buluruz. Demek ki $\alpha$'nın her elemanı $f(\alpha)$'nın altındadır, yani $\alpha \subseteq f(\alpha)$ ve $\alpha \le f(\alpha)$ olur. Bu, bütün ordinallerin sınıfı için @lem:wo-increasing sonucudur ve Kısım 4.5 onu kullanır.
:::

::: pitfall
Limit durumunu unutmayın. $\varphi(\alpha)$, “$\alpha$ sonludur” demek olsun. O zaman $\varphi(0)$ sağlanır ve $\varphi(\alpha)$, $\varphi(\alpha + 1)$ sonucunu verir. Ama $\varphi(\omega)$ sağlanmaz. Durum 1 ve 2 her doğal sayıya ulaşır; bir önermeyi $\omega$'nın ötesine yalnızca durum 3 taşır.
:::

## Tümevarım bir iyi sıralama ister

Madde 1'in ispatı tek bir olguyu kullanır: $W$'nin boş olmayan her alt kümesinin bir en küçük elemanı vardır. Bu olgu olmadan ilke bozulur. $\mathbb{Z}$ üzerinde kendi sıralamasıyla $A = \emptyset$ alalım. Her $a \in \mathbb{Z}$ için, $a$'nın altındaki tam sayıların kümesi $A$'nın alt kümesi değildir, bu yüzden hipotez her $a$ için sağlanır. Ama $A \ne \mathbb{Z}$ olur. Sonraki kısım, doğrusal bir sıralamanın gerekmediğini gösterir: boş olmayan her alt kümede bir minimal eleman olması yeterlidir.

::: check chk:tfr-induction
1. $W = \omega + 1$ olsun. $W$'nin hangi $a$ elemanları için $W_a = \emptyset$ olur? Hangileri için $W_a = \omega$ olur?
2. $F$, ordinaller üzerinde $F(\alpha) = \bigcup \{F(\beta) + 1 : \beta < \alpha\}$ koşulunu sağlayan bir sınıf fonksiyonu olsun. $F(\alpha) = \alpha$ olduğunu tümevarımla ispatlayın.
3. @thm:tfr-induction içindeki madde 2'nin ispatı ayırmayı nerede kullanır? İspat neden bütün karşı örneklerin sınıfını almaz?
:::

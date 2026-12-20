---
title: Karmaşık sayılar
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/02-complex-numbers.md
source_hash: "cc41fcef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her gerçek sayının karesi 0 ya da pozitiftir. Bu yüzden $x^2 = -1$ denkleminin gerçek çözümü yoktur: $y = x^2$ parabolü $y = -1$ doğrusuyla hiçbir zaman kesişmez (@fig:cx-square-graph). Yine de Bombelli, $\sqrt{-1}$ sayısıyla hesap yaptı. Biz şimdi bu sayıya bir ad ve bir sembol veriyoruz ve onun için kesin kurallar koyuyoruz.

::: figure fig:cx-square-graph {fig=s23-cx-square-graph width=0.75}
$x^2 = c$ denkleminin gerçek çözümleri, $y = x^2$ parabolünün $y = c$ doğrusuyla kesiştiği noktaların $x$ değerleridir. (a) $c = 4$ için $x = -2$ ve $x = 2$ olan iki nokta vardır. (b) $c = -1$ için hiç nokta yoktur, çünkü bir karenin değeri hiçbir zaman negatif olmaz.
:::

## Sanal birim

Gerçek sayılara $i$ ile gösterilen ve şu eşitliği sağlayan yeni bir sayı ekliyoruz:
$$ i^2 = -1. $$ {#eq:cx-i-squared}
$i$ sayısı bir gerçek sayı değildir ve sayı doğrusu üzerinde yer almaz. Onu gerçek sayılarla çarparız, ona gerçek sayılar ekleriz ve cebirin her zamanki kurallarıyla hesap yaparız. $i^2$ ne zaman ortaya çıksa, yerine $-1$ yazarız.

::: definition def:cx-number (Karmaşık sayı)
Şu biçimdeki bir sayıya **karmaşık sayı** denir:
$$ z = a + bi, $$
burada $a$ ve $b$ gerçek sayılardır ve $i$, $i^2 = -1$ olan **sanal birim**dir. $z$ sayısında $a$ gerçek sayısına **gerçek kısım** denir ve $\operatorname{Re} z$ ile yazılır. $b$ gerçek sayısına da **sanal kısım** denir ve $\operatorname{Im} z$ ile yazılır. İki karmaşık sayı, gerçek kısımları eşit ve sanal kısımları eşit olduğunda eşittir:
$$ a + bi = c + di \quad \text{ancak ve ancak} \quad a = c \text{ ve } b = d. $$ {#eq:cx-equal}
Bütün karmaşık sayıların kümesi $\mathbb{C}$ ile yazılır.
:::

::: lean def:cx-number
:::

$a + bi$ biçimi, $z$'nin [cebirsel biçim]{.idx}idir. $a + (-b)i$ yerine $a - bi$, $a + 0i$ yerine $a$, $0 + bi$ yerine $bi$ yazarız. Yani $3 - 2i$ sayısının gerçek kısmı 3, sanal kısmı $-2$'dir ve $5$ sayısının sanal kısmı 0'dır.

Her $a$ gerçek sayısı, $a + 0i$ karmaşık sayısıdır. Demek ki gerçek sayılar karmaşık sayıların bir parçasıdır. Sanal kısmı 0 olan bir karmaşık sayı gerçektir. Gerçek kısmı 0 ve sanal kısmı 0 olmayan bir karmaşık sayıya, örneğin $3i$ ya da $-i$ sayısına, **saf sanal** denir. @fig:cx-sets, $\mathbb{C}$ kümesinin önceki bütün sayı kümelerini nasıl içerdiğini gösteriyor.

::: figure fig:cx-sets {fig=s23-cx-sets width=0.85}
Doğal sayılar $\mathbb{N}$, tam sayılar $\mathbb{Z}$, rasyonel sayılar $\mathbb{Q}$, gerçek sayılar $\mathbb{R}$ ve karmaşık sayılar $\mathbb{C}$. Her küme kendinden öncekini içerir. Renkli halkadaki sayılar, gerçek olmayan karmaşık sayılardır.
:::

::: example ex:cx-parts
| $z$ | $\operatorname{Re} z$ | $\operatorname{Im} z$ | tür |
| --- | --- | --- | --- |
| $4 + 7i$ | 4 | 7 | ne gerçek ne saf sanal |
| $-\tfrac{1}{2} - 3i$ | $-\tfrac{1}{2}$ | $-3$ | hiçbiri |
| $\sqrt{2}$ | $\sqrt{2}$ | 0 | gerçek |
| $-6i$ | 0 | $-6$ | saf sanal |
| $i$ | 0 | 1 | saf sanal |
:::

::: pitfall pit:cx-imaginary-part (Sanal kısım bir gerçek sayıdır)
$3 + 4i$ sayısının sanal kısmı 4'tür, $4i$ değil. Bir karmaşık sayının iki kısmı da gerçek sayıdır. $i$ sayısı hangi kısmın hangisi olduğunu gösterir ve $\operatorname{Im} z$ değerinin bir parçası değildir. Bu kuralla, her $z$ karmaşık sayısı için $z = \operatorname{Re} z + (\operatorname{Im} z)\,i$ olur.
:::

@eq:cx-equal eşitliği, karmaşık sayılar arasındaki bir denklemin gerçek sayılar arasındaki iki denklem olduğunu söyler. Bir karmaşık denklemden bilinmeyen gerçek sayıları böyle buluruz.

::: example ex:cx-equal
$(x + 2y) + (x - y)i = 5 + 2i$ olacak şekilde $x$ ve $y$ gerçek sayılarını bulun. Gerçek kısımları ve sanal kısımları karşılaştırın:
$$ x + 2y = 5, \qquad x - y = 2. $$
Birinci denklemden ikincisini çıkarın: $3y = 3$, yani $y = 1$ ve $x = 3$. Kontrol edin: $(3 + 2) + (3 - 1)i = 5 + 2i$.
:::

::: remark rem:cx-pairs
Bir $a + bi$ karmaşık sayısı $(a, b)$ gerçek sayı ikilisiyle belirlenir ve iki karmaşık sayı ancak ve ancak ikilileri eşitse eşittir. Birçok kitap ve bu kitabın Lean kütüphanesi, karmaşık sayıyı böyle bir ikili olarak tanımlar. Bölüm 7, $(a, b)$ ikilisini düzlemin bir noktası olarak çizer.
:::

Gerçek sayılara yeni bir sayı eklemek gerçekten doğru mudur? $i$ sayısını sayı doğrusu üzerine çizemeyiz. Ama Kısım 3'teki kurallar hiçbir zaman bir çelişkiye götürmez: bunlar gerçek sayı ikilileri için geçerli kurallardır ve bu ikililer vardır. Ayrıca Bölüm 7, her karmaşık sayıya düzlemde bir yer verir.

::: check chk:cx-numbers
1. $-2 + 5i$, $7$, $-i$ ve $\frac{1 - 3i}{2}$ sayılarının gerçek ve sanal kısımlarını yazın.
2. Bu sayılardan hangileri gerçek, hangileri saf sanaldır: $0 + 4i$, $\pi$, $2 - i$, $-\tfrac{1}{3}i$?
3. $2x + (x + y)i = 6 + i$ olacak şekilde $x$ ve $y$ gerçek sayılarını bulun.
:::

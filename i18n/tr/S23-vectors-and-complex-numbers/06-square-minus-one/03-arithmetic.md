---
title: Toplama ve çarpma
source: content/S23-vectors-and-complex-numbers/06-square-minus-one/03-arithmetic.md
source_hash: "fc0d8ad9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a + bi$ sayılarıyla, $i$ harfini içeren bir ifadeyle hesap yapar gibi hesap yaparız. Tek bir ek kural vardır: her $i^2$ yerine $-1$ yazılır. Toplamlarda yeni bir şey olmaz. Çarpımlarda ise $i^2 = -1$ kuralı sonucu değiştirir.

::: definition def:cx-operations (Toplam ve çarpım)
$z = a + bi$ ve $w = c + di$ karmaşık sayılar olsun. Bunların toplamı, farkı ve çarpımı şöyledir:
$$ z + w = (a + c) + (b + d)i, \qquad z - w = (a - c) + (b - d)i, $$ {#eq:cx-sum}
$$ zw = (ac - bd) + (ad + bc)i. $$ {#eq:cx-product}
:::

::: lean def:cx-operations
:::

Yani gerçek kısımları toplarız ve sanal kısımları toplarız. Çarpım formülü, @fig:cx-product-grid içindeki gibi, $(a + bi)(c + di)$ ifadesindeki terimlerin dört çarpımından gelir:
$$ (a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i. $$
@eq:cx-product formülünü ezberlemeniz gerekmez. Parantezleri açın ve $i^2$ yerine $-1$ yazın.

::: figure fig:cx-product-grid {fig=s23-cx-product-grid width=0.85}
İki parantezin çarpımı bir tablo olarak. Her hücre, satırının ve sütununun çarpımıdır. (a) $bdi^2$ hücresi $-bd$ gerçek sayısıdır, bu yüzden gerçek kısma gider. (b) $(2 + 3i)(4 - i)$ için hücreler $8 + 3 + (-2 + 12)i = 11 + 10i$ olarak toplanır.
:::

::: example ex:cx-products
$$ (2 + 3i) + (4 - i) = 6 + 2i, \qquad (2 + 3i) - (4 - i) = -2 + 4i, $$
$$ (2 + 3i)(4 - i) = 8 - 2i + 12i - 3i^2 = 11 + 10i, $$
$$ (1 + i)^2 = 1 + 2i + i^2 = 2i, \qquad i\,(4 + 3i) = 4i + 3i^2 = -3 + 4i, \qquad 5\,(2 - i) = 10 - 5i. $$
$a + bi$ sayısını bir gerçek sayıyla çarpmak iki kısmı da o sayıyla çarpar. Gerçek olmayan iki karmaşık sayının çarpımı gerçek olabilir: $(3 + 2i)(3 - 2i) = 9 - 4i^2 = 13$.
:::

## Aritmetik kuralları

Karmaşık sayıların toplamı ve çarpımı, gerçek sayılardakiyle aynı kurallara uyar.

::: proposition prop:cx-rules (Aritmetik kuralları)
Her $z$, $w$ ve $u$ karmaşık sayısı için:

(a) $z + w = w + z$ ve $zw = wz$;

(b) $(z + w) + u = z + (w + u)$ ve $(zw)u = z(wu)$;

(c) $z(w + u) = zw + zu$;

(d) $z + 0 = z$ ve $1 \cdot z = z$ ve $z = a + bi$ için $-z = -a - bi$ sayısı $z + (-z) = 0$ eşitliğini sağlar.
:::

::: proof
Her kural, @eq:cx-sum ve @eq:cx-product formüllerinden ve gerçek sayıların kurallarından çıkar. (a) maddesindeki çarpım kuralını gösterelim. $z = a + bi$ ve $w = c + di$ olsun. O zaman şu eşitlik vardır:
$$ wz = (ca - db) + (cb + da)i = (ac - bd) + (ad + bc)i = zw. $$
Toplamla ilgili kurallar gerçek ve sanal kısımlarda ayrı ayrı geçerlidir. Çarpımla ilgili öbür kurallar aynı türden daha uzun hesaplardır (@exr:cx-associative).
:::

::: lean prop:cx-rules
:::

Bu kuralların büyük bir sonucu vardır. Yalnızca bu kurallardan ispatlanan her cebir özdeşliği karmaşık sayılar için de geçerlidir. $(z + w)^2 = z^2 + 2zw + w^2$, $(z + w)(z - w) = z^2 - w^2$ ve $(z + w)^3$ ifadesinin açılımı bunlara örnektir. Bu yüzden Kısım 1'deki Bombelli hesabı, karmaşık sayılarla yapılmış doğru bir hesaptır. Bizim gösterimimizde $\sqrt{-1}$ sayısı $i$, $\sqrt{-121}$ sayısı $11i$'dir ve şu eşitlik vardır:
$$ (2 + i)^3 = (2 + i)^2 (2 + i) = (3 + 4i)(2 + i) = 6 + 3i + 8i + 4i^2 = 2 + 11i. $$

## $i$'nin kuvvetleri

$i$'nin kuvvetleri dört adımdan sonra kendini tekrar eder:
$$ i^1 = i, \qquad i^2 = -1, \qquad i^3 = i^2 \cdot i = -i, \qquad i^4 = i^2 \cdot i^2 = 1, \qquad i^5 = i^4 \cdot i = i. $$
$i$ ile her çarpma, @fig:cx-powers içindeki döngüde bir adım ilerletir. Dört adımdan sonra başlangıca döneriz. Bu yüzden $i^n$ yalnızca $n$'nin 4'e bölümünden kalana bağlıdır.

::: figure fig:cx-powers {fig=s23-cx-powers width=0.4}
$i$'nin kuvvetleri. Her ok $i$ ile bir çarpmadır ve dört ok başlangıca geri götürür. Bölüm 7'de bu dört sayı, düzlemde bu yerlerde duran dört nokta olur.
:::

::: example ex:cx-powers-of-i
$2026 = 4 \cdot 506 + 2$ olduğundan $i^{2026} = (i^4)^{506}\, i^2 = -1$ bulunur. $i \cdot (-i) = -i^2 = 1$ olduğundan $-i$ sayısı $i$'nin çarpmaya göre tersidir: $\frac{1}{i} = -i$. Ayrıca $1 + i + i^2 + i^3 = 1 + i - 1 - i = 0$. $(1 + i)^2 = 2i$ eşitliğiyle $(1 + i)^4 = (2i)^2 = -4$ ve $(1 + i)^8 = 16$ bulunur.
:::

## Karmaşık sayılarda sıralama yoktur

Gerçek sayılarda iki sayıdan hangisinin büyük olduğunu söyleyebiliriz. Karmaşık sayılarda böyle bir sıralama yoktur.

::: pitfall pit:cx-no-order (Karmaşık sayılar için “küçüktür” yoktur)
Gerçek olmayan karmaşık sayılar için $z < w$ yazmayın. Bir $<$ sıralamasının olağan kurallara uyduğunu varsayalım: farklı iki sayıdan biri büyüktür ve iki pozitif sayının çarpımı pozitiftir. $i > 0$ ise $i \cdot i > 0$, yani $-1 > 0$ olur. $i < 0$ ise $-i > 0$ olur ve $(-i)(-i) = i^2 = -1 > 0$ olur. İki durum da $-1 > 0$ sonucunu verir ve bu yanlıştır. Bölüm 7'de karmaşık sayıların büyüklüklerini, gerçek bir sayı olan modülle karşılaştırırız.
:::

::: check chk:cx-arithmetic
1. $(3 - 2i) + (-1 + 5i)$, $(3 - 2i) - (-1 + 5i)$ ve $(3 - 2i)(-1 + 5i)$ işlemlerini yapın.
2. $i^7$, $i^{100}$ ve $i^{2027}$ değerlerini bulun.
3. $(1 - i)^2$ ve $(1 - i)^4$ değerlerini bulun.
:::

---
title: Bölüm kümeleri ve iyi tanımlı fonksiyonlar
source: content/F1-proofs/06-relations/05-quotient-sets.md
source_hash: "a4f09251"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir denklik bağıntısı bir kümeyi sınıflara ayırır. Sonraki adım, her sınıfı tek bir nesne olarak ele almaktır. Bir saatin on iki saati, tam sayıların 12 modülündeki sınıflarıdır ve saatleri toplayabilirsiniz: saat 10'a 4 saat eklenirse saat 2 olur. Bu kısım, böyle sınıf kümelerini kesin hâle getirir ve onlarla çalışırken karşılaşılan tek tehlikeyi açıklar.

## Bölüm kümesi

::: definition def:quotient-set (Bölüm kümesi)
$\sim$, bir $A$ kümesi üzerinde bir denklik bağıntısı olsun. $A$'nın $\sim$ bağıntısına göre **bölüm kümesi** (quotient set), denklik sınıflarının kümesidir:
$$ A/{\sim} = \{[a] : a \in A\} . $$
Bölüm dönüşümü, $q(a) = [a]$ olan $q \colon A \to A/{\sim}$ fonksiyonudur.
:::

::: lean def:quotient-set
:::

$A/{\sim}$ kümesinin elemanları kümelerdir, yani sınıflardır, ama her sınıfı tek bir nesne olarak düşünürüz. Bölüm dönüşümü örtendir, çünkü her $[a]$ sınıfı $q(a)$ değeridir. @prop:class-equal-or-disjoint gereğince iki elemanın değerleri ancak ve ancak bu elemanlar denk ise aynıdır.

::: example ex:rel-integers-mod-n (n modülünde tam sayılar)
$\mathbb{Z}$ üzerinde $n$ modülünde denklik için bölüm kümesi $\mathbb{Z}_n$ ya da $\mathbb{Z}/n\mathbb{Z}$ diye yazılır. Tam $n$ elemanı vardır:
$$ \mathbb{Z}_n = \{[0], [1], \dots, [n - 1]\} . $$
Her tam sayı, $n$'ye bölümünden kalanına denktir, bu yüzden her sınıf $[0], \dots, [n - 1]$ sınıflarından biridir. Bu $n$ sınıf birbirinden farklıdır, çünkü $\{0, \dots, n - 1\}$ içindeki $r \neq s$ gibi iki kalanın farkı $n$'den küçüktür, bu yüzden $n$, $r - s$'yi bölmez. Saatin on iki saati $\mathbb{Z}_{12}$'dir.
:::

## İyi tanımlı fonksiyonlar

Bir bölüm kümesi üzerinde fonksiyonlar tanımlamak istiyoruz. Doğal fikir, bir sınıf almak, bir temsilci seçmek ve onunla hesap yapmaktır. Bunun anlamlı olması için cevap, seçtiğimiz temsilciye bağlı olmamalıdır.

::: example ex:rel-not-well-defined (Fonksiyon olmayan bir kural)
$f([a]) = a$ ile $f \colon \mathbb{Z}_4 \to \mathbb{Z}$ tanımlamayı deneyin. O zaman $[0] = [4]$ olur, ama kural $f([0]) = 0$ ve $f([4]) = 4$ verir. Kural, $\mathbb{Z}_4$'ün tek bir elemanına iki farklı değer verir, bu yüzden bir fonksiyon tanımlamaz. Bunun yerine, $\mathbb{Z}_4$'ten $\mathbb{Z}_4$'e $g([a]) = a^2$ kuralını, değeri $[a^2]$ olacak şekilde deneyin. Şimdi $[0] = [4]$ ve $[0^2] = [0] = [16] = [4^2]$ olur ve sonraki önerme bu kuralın bir fonksiyon verdiğini gösterir.
:::

Denk temsilciler her zaman aynı değeri veriyorsa, bir bölüm kümesi üzerindeki kural iyi tanımlıdır. Aşağıdaki önerme, ihtiyacınız olan her şeyin bu koşul olduğunu söyler.

::: proposition prop:well-defined-quotient-map (Bölüm kümesi üzerinde fonksiyonlar)
$\sim$, $A$ üzerinde bir denklik bağıntısı olsun ve $g \colon A \to B$ şu koşulu sağlayan bir fonksiyon olsun:
$$ a \sim a' \implies g(a) = g(a') \qquad \text{şu değerlerin her biri için: } a, a' \in A . $$
O zaman öyle tek bir $\bar g \colon A/{\sim} \to B$ fonksiyonu vardır ki her $a \in A$ için $\bar g([a]) = g(a)$ olur. Başka bir deyişle, $\bar g \circ q = g$.
:::

::: proof
$\bar g$'yi, @def:function tanımında olduğu gibi grafiğiyle tanımlarız: $\Gamma$, $a \in A$ için $([a], g(a))$ ikililerinin kümesi olsun. Her $C \in A/{\sim}$ sınıfının, $\Gamma$'nın tek bir ikilisinin birinci bileşeni olduğunu kontrol ederiz. En az bir ikili vardır, çünkü bir $a$ için $C = [a]$ olur. $([a], g(a))$ ve $([a'], g(a'))$, $[a] = [a']$ olan iki $\Gamma$ ikilisi olsun. O zaman @prop:class-equal-or-disjoint gereğince $a \sim a'$ olur, hipotez gereğince $g(a) = g(a')$ çıkar ve iki ikili eşittir. Böylece $\Gamma$ bir $\bar g$ fonksiyonunun grafiğidir ve $\bar g([a]) = g(a)$ olur.

Her $a$ için $h([a]) = g(a)$ olan başka bir $h$ fonksiyonu varsa, her sınıf $[a]$ biçiminde olduğundan $h$ ve $\bar g$ her sınıfta aynı değeri alır. Böylece @prop:fun-equal-functions gereğince $h = \bar g$ olur.
:::

::: lean prop:well-defined-quotient-map
:::

Bir bölüm kümesi üzerinde bir fonksiyonu, bir temsilciye bağlı bir formülle tanımladığımızda, formülün iyi tanımlı olduğunun ispatı, @prop:well-defined-quotient-map önermesindeki hipotezin kontrolüdür.

::: example ex:rel-addition-mod-n (n modülünde toplama ve çarpma)
$\mathbb{Z}_n$ içinde iki sınıfın toplamını ve çarpımını şöyle tanımlarız:
$$ [a] + [b] = [a + b], \qquad [a] \cdot [b] = [ab] . $$
Her iki kuralın da iyi tanımlı olduğunu kontrol edelim. $a \equiv a'$ ve $b \equiv b' \pmod{n}$ olsun, yani $a - a' = nk$ ve $b - b' = nl$. O zaman
$$ (a + b) - (a' + b') = n(k + l), \qquad ab - a'b' = a(b - b') + (a - a')b' = n(al + kb') . $$
Böylece $a + b \equiv a' + b'$ ve $ab \equiv a'b' \pmod{n}$ olur ve sağdaki sınıflar temsilcilere bağlı değildir. Saatte, $\mathbb{Z}_{12}$ içinde $[10] + [4] = [14] = [2]$ olur.
:::

Bu kurallar iki sınıf alır, bu yüzden $\mathbb{Z}_n \times \mathbb{Z}_n$ üzerinde fonksiyonlardır. Kontrol, @prop:well-defined-quotient-map önermesindekiyle aynıdır; tek fark, bir temsilci yerine bir temsilci ikilisinin kullanılmasıdır.

## Doğal sayı ikililerinden tam sayılar

$\mathbb{N} = \{0, 1, 2, \dots\}$ doğal sayılarını toplamalarıyla birlikte bildiğinizi, ama negatif sayıları henüz bilmediğinizi varsayın. Bir bölüm kümesi tam sayıları kurar. Fikir şudur: doğal sayılardan oluşan bir $(a, b)$ ikilisi, negatif olabilen $a - b$ farkını temsil eder. Birçok ikili aynı farkı temsil eder: $(3, 1)$, $(4, 2)$ ve $(7, 5)$ ikililerinin hepsi 2'yi temsil eder. $a - b = c - d$ koşulu henüz sahip olmadığımız çıkarmayı kullanır, bu yüzden onu $a + d = b + c$ olarak yazarız.

::: definition def:int-pair (İkililerin sınıfları olarak tam sayılar)
$\mathbb{N} \times \mathbb{N}$ üzerinde $(a, b) \sim (c, d)$, $a + d = b + c$ anlamına gelsin. Tam sayılar, $(\mathbb{N} \times \mathbb{N})/{\sim}$ bölüm kümesinin elemanlarıdır.
:::

::: lean def:int-pair
:::

$\sim$ bağıntısının bir denklik bağıntısı olduğunu kontrol etmeliyiz. Bağıntı yansıyandır, çünkü $a + b = b + a$. Simetriktir, çünkü $a + d = b + c$ eşitliğinden $c + b = d + a$ çıkar. Geçişkenlik için $a + d = b + c$ ve $c + f = d + e$ olsun. İki eşitliği toplayınca şunu elde ederiz:
$$ a + d + c + f = b + c + d + e . $$
Şimdi iki taraftan $c + d$'yi sadeleştirin (bu, $\mathbb{N}$ içinde yapılabilir) ve $a + f = b + e$ elde edin, yani $(a, b) \sim (e, f)$. @fig:int-from-pairs içindeki resim sınıfları gösterir: her sınıf, $\mathbb{N} \times \mathbb{N}$ ızgarasında bir köşegen doğrudur.

::: figure fig:int-from-pairs {fig=f1-int-from-pairs width=0.45}
$0 \leq a, b \leq 5$ olan $(a, b)$ ikilileri. Her kesikli doğru bir sınıfın ikililerini birleştirir ve etiketi, sınıfın temsil ettiği $a - b$ tam sayısıdır. $(3, 1)$ ikilisinin sınıfı 2 tam sayısıdır.
:::

::: proposition prop:int-from-pairs (İkililerden tam sayılar)
$\sim$, @def:int-pair tanımındaki bağıntı olsun.

1. Her sınıf, $m \in \mathbb{N}$ için $(m, 0)$ ya da $(0, m)$ biçiminde tek bir ikili içerir; burada $(0, 0)$ bir kez sayılır.
2. $[(a, b)] + [(c, d)] = [(a + c, b + d)]$ kuralı iyi tanımlıdır.
3. $\mathbb{N} \to (\mathbb{N} \times \mathbb{N})/{\sim}$, $m \mapsto [(m, 0)]$ dönüşümü birebirdir ve toplamayı korur: $[(m, 0)] + [(k, 0)] = [(m + k, 0)]$.
:::

::: proof
1. $(a, b)$ bir ikili olsun. $a \geq b$ ise $m = a - b \in \mathbb{N}$ olsun. O zaman $a + 0 = b + m$ olur, yani $(a, b) \sim (m, 0)$. $a < b$ ise $m = b - a$ olsun. O zaman $a + m = b + 0$ olur, yani $(a, b) \sim (0, m)$. Bu biçimdeki iki farklı ikili denk değildir: $(m, 0) \sim (k, 0)$ ifadesi $m = k$ demektir, $(0, m) \sim (0, k)$ ifadesi $k = m$ demektir ve $(m, 0) \sim (0, k)$ ifadesi $m + k = 0$ demektir, yani $m = k = 0$.

2. $(a, b) \sim (a', b')$ ve $(c, d) \sim (c', d')$ olsun, yani $a + b' = b + a'$ ve $c + d' = d + c'$. Toplayınca $(a + c) + (b' + d') = (b + d) + (a' + c')$ elde edilir ve bu, $(a + c, b + d) \sim (a' + c', b' + d')$ demektir.

3. $[(m, 0)] = [(k, 0)]$ ise $m + 0 = 0 + k$ olur, yani $m = k$. Toplam, madde 2'deki kural gereğince $[(m + k, 0 + 0)] = [(m + k, 0)]$ olur.
:::

::: lean prop:int-from-pairs
:::

Böylece $[(m, 0)]$ sınıfı $m$ doğal sayısının yerine geçebilir ve $[(0, m)]$ sınıfı için $-m$ yazarız. Madde 1, beklediğiniz gibi, her tam sayının bir $m$ doğal sayısı için $m$ ya da $-m$ olduğunu söyler. Bölüm 11 bu kurulumu tamamlar: çarpmayı ve sıralamayı tanımlar, aritmetik kurallarını ispatlar ve rasyonel sayıları tam sayılardan aynı yöntemle kurar.

::: check chk:rel-quotients
1. $\mathbb{Z}_{12}$ içinde $[5] + [9]$ ve $[5] \cdot [9]$ değerlerini, $0 \leq r < 12$ olan $[r]$ sınıfları olarak hesaplayın.
2. $\mathbb{Z}_6$'dan $\mathbb{Z}_6$'ya $f([a]) = [2a]$ kuralı iyi tanımlı mıdır? $\mathbb{Z}_6$'dan $\mathbb{Z}_4$'e $h([a]) = [a]$ kuralı iyi tanımlı mıdır?
3. $(2, 7)$ ikilisinin sınıfında $(m, 0)$ ya da $(0, m)$ biçimindeki hangi ikili vardır? Bu sınıf hangi tam sayıdır?
:::

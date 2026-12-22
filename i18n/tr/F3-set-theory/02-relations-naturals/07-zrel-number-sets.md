---
title: Sayı sistemleri birer küme olarak
source: content/F3-set-theory/02-relations-naturals/07-zrel-number-sets.md
source_hash: "c13d5626"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, Bölüm 11, $\mathbb{Z}$ kümesini $\mathbb{N}$'den, $\mathbb{Q}$ kümesini $\mathbb{Z}$'den kurdu. Bunu her seferinde bir ikililer kümesinin bölüm kümesi olarak yaptı ve $\mathbb{R}$ kümesini $\mathbb{Q}$'nun kesimlerinden oluşan bir küme olarak tanımladı. Her adım yalnızca çarpımları, bölüm kümelerini, kuvvet kümelerini ve ayırmayı kullanır. Kısım 2.2 ve 2.3, bu işlemlerin küme verdiğini gösterdi. Dolayısıyla $\mathbb{N} = \omega$ alındığında F1'in her sayı sistemi ZF'nin bir kümesidir. Bu kısım adımları sırayla gözden geçirir ve her adımın kullandığı aksiyomu belirtir. @fig:zrel-number-tower içindeki resim planı gösterir.

::: figure fig:zrel-number-tower {fig=f3-zrel-number-tower width=1.0}
Sırayla kurulan sayı sistemleri. Sonsuzluk aksiyomu $\mathbb{N}$ olan $\omega$'yı verir. $\omega \times \omega$'nın bir bölüm kümesi $\mathbb{Z}$'yi, $\mathbb{Z} \times \mathbb{Z}^{*}$'ın bir bölüm kümesi $\mathbb{Q}$'yu verir. Burada $\mathbb{Z}^{*}$, $0$ çıkarılmış $\mathbb{Z}$'dir. $\mathcal{P}(\mathbb{Q})$ üzerinde ayırma, kesimlerin kümesi olan $\mathbb{R}$'yi verir. Her okun altında o adımın bağıntısı ya da aksiyomu yazılıdır.
:::

## Tam sayılar

$\omega \times \omega$ üzerinde $(a, b) \sim (c, d)$ ifadesi $a + d = b + c$ anlamına gelsin. Bu bir denklik bağıntısıdır (F1, @def:int-pair) ve bir kümedir: ayırma ile $(\omega \times \omega) \times (\omega \times \omega)$ kümesinden ayrılır. Tam sayılar bu sınıflardır:
$$ \mathbb{Z} = (\omega \times \omega)/{\sim} , $$
ve bu küme, Kısım 2.2'deki gibi, $\mathcal{P}(\omega \times \omega)$'nın bir alt kümesidir. $(a, b)$ ikilisinin sınıfı $a - b$ sayısını temsil eder. Toplama, çarpma ve sıralama, sınıflar üzerinde F1, Kısım 11.3'teki (@sec:integer-pairs) formüllerle tanımlanır ve F1 bunların iyi tanımlı olduğunu ispatladı. Her işlem, bilinen kümelerin bir çarpımından ayrılmış bir ikililer kümesidir.

::: example ex:zrel-minus-three (-3 tam sayısı bir küme olarak)
$-3$ tam sayısı $[(0, 3)] = \{(0, 3), (1, 4), (2, 5), \dots\}$ sınıfıdır, yani $a \in \omega$ için $(a, a + 3)$ ikililerinin kümesidir. Bu, von Neumann doğal sayılarından oluşan Kuratowski ikililerinin sonsuz bir kümesidir. Yani $-3$, doğal sayı kümelerinin kümelerinin kümesidir.
:::

## Rasyonel sayılar

$\mathbb{Z}^{*}$, $0$ dışındaki tam sayıların kümesi olsun. $\mathbb{Z} \times \mathbb{Z}^{*}$ üzerinde $(a, b) \sim (c, d)$ ifadesi $ad = bc$ anlamına gelsin. F1 bunun bir denklik bağıntısı olduğunu ispatladı (@def:rat-pair) ve
$$ \mathbb{Q} = (\mathbb{Z} \times \mathbb{Z}^{*})/{\sim} $$
öncekiyle aynı adımlarla bir kümedir. F1, Kısım 11.4'teki cisim işlemleri ve sıralama yine ikililer kümeleridir.

## Gerçek sayılar, özetle

F1, Kısım 11.6 (@sec:reals-preview), $\mathbb{Q}$'dan $\mathbb{R}$ kurmanın iki yolunu anlattı. Biz kesimlerle kurma yolunu izliyoruz. $\mathbb{Q}$'nun şu koşulları sağlayan bir $C$ alt kümesine *kesim* denir:

1. $C \ne \emptyset$ ve $C \ne \mathbb{Q}$;
2. $q \in C$ ve $r < q$ ise $r \in C$;
3. $C$'nin en büyük elemanı yoktur.

$\{q \in \mathbb{Q} : q < 0 \text{ veya } q^2 < 2\}$ kesimi $\sqrt{2}$ sayısını temsil eder. Her koşul, $C$ hakkında $\mathbb{Q}$ ve sıralaması parametreleriyle yazılmış bir formüldür. Bu yüzden ayırma şu kümeyi verir:
$$ \mathbb{R} = \{C \in \mathcal{P}(\mathbb{Q}) : C \text{ bir kesimdir}\} . $$
Kuvvet kümesi aksiyomuna ihtiyaç duyan adım budur. Büyüklüğün sıçradığı adım da budur. $\omega$, $\mathbb{Z}$ ve $\mathbb{Q}$ kümeleri sayılabilirdir ama F1, Bölüm 10'a göre $\mathbb{R}$ sayılamaz.

$\mathbb{R}$ üzerindeki sıralama kapsamadır: $C \le D$ ifadesi $C \subseteq D$ anlamına gelir. Sınırlı ve boş olmayan bir $\mathcal{S}$ kesimler kümesinin en küçük üst sınırı, bir kesim olan birleşimi $\bigcup \mathcal{S}$'dir. Yani $\mathbb{R}$'nin tamlığı birleşim aksiyomundan gelir. İki kesimin toplamı $C + D = \{q + r : q \in C, r \in D\}$ kümesidir ve çarpım için işaretlerde biraz özen gerekir. $\mathbb{R}$'nin tam ve sıralı bir cisim olduğunun ispatlarını vermiyoruz. Bunlar rasyonel sayı kümeleri hakkında ispatlardır ve burada adı geçenlerin ötesinde hiçbir aksiyom kullanmazlar.

## Alt küme değil, kopya

Okulda $\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$ yazılır. Bu kısmın kümelerinde bu kapsamalar sağlanmaz.

::: pitfall
$2$ doğal sayısı $\{0, 1\}$ kümesidir, $2$ tam sayısı ise sonsuz bir ikililer kümesi olan $[(2, 0)]$ sınıfıdır. Bu kümeler farklıdır, bu yüzden $\omega \not\subseteq \mathbb{Z}$. Doğru olan şudur: $n \mapsto [(n, 0)]$ dönüşümü, $\omega$'dan $\mathbb{Z}$'ye toplamayı, çarpmayı ve sıralamayı koruyan birebir bir fonksiyondur (F1, @prop:int-from-pairs). Yani $\mathbb{Z}$, $\omega$'nın bir kopyasını içerir; aynı biçimde $\mathbb{Q}$, $\mathbb{Z}$'nin ve $\mathbb{R}$, $\mathbb{Q}$'nun bir kopyasını içerir. Matematik her kümeyi kopyasıyla özdeşleştirir ve bunun bir zararı yoktur, çünkü teoremler yalnızca işlemleri ve sıralamayı kullanır.
:::

Aynı nokta, kurulumların ortaya çıkardığı bir soruyu da yanıtlar: $3 \in \pi$ midir? Bu bölümün kümeleriyle $\pi$ bir kesimdir, yani tam sayı ikilileri sınıflarının bir kümesidir ve $3 = \{0, 1, 2\}$'dir. $3 \in \pi$ olup olmadığı ikili, bölüm kümesi ve kesim seçimlerine bağlıdır ve hiçbir analiz teoremi buna bağlı değildir. Bu türden bir sorunun ZF içinde bir yanıtı vardır ama seçilen kodlamanın dışında yanıtın bir anlamı yoktur.

Doğal sayılar farklıdır. Dedekind'in ispatladığı gibi [@dedekind1888], herhangi iki Peano sistemi izomorftur, yani her Peano sistemi başka adlarla yazılmış $\omega$'dır. Kitabın geri kalanında von Neumann doğal sayılarını doğal sayılar olarak alırız ve $\omega$ ile $\mathbb{N}$'yi aynı küme için yazarız.

::: check chk:zrel-number-sets
1. $0$ tam sayısını doğal sayı ikililerinin bir kümesi olarak yazın ve üç elemanını söyleyin.
2. $\mathbb{Q}$'dan $\mathbb{R}$'ye geçiş adımı hangi aksiyomları kullanır?
3. $\{q \in \mathbb{Q} : q < 1\}$ kümesinin bir kesim olduğunu gösterin.
:::

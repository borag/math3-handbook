---
title: Jenerik bir nesne ne yapar
source: content/F9-forcing/04-forcing-posets/04-fpos-what-it-does.md
source_hash: "65fd32f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, jenerik bir filtrenin verebileceği üç yeni nesneyi gösterir. Sonra tanımın dört biçimini verir.

Bu kısımda $M$, ZFC'nin sayılabilir geçişken bir modelidir. Burada *gerçek sayı*, $\omega$'dan $2$'ye bir fonksiyon ya da böyle bir $g$ fonksiyonuna ait olan $\{n : g(n) = 1\}$ kümesidir.

## Jenerik bir filtrenin fonksiyonu

$\mathbb{P} = \operatorname{Fn}(\omega, 2)$ kısmi sıralı kümesini ve $\{(0, 1)\}$, $\{(0, 1), (1, 0)\}$, $\{(0, 1), (1, 0), (2, 0)\}$ ve böyle devam eden koşulları içeren $G$ filtresini alalım. Bunların birleşimi, $g(0) = 1$, $g(1) = 0$, $g(2) = 0, \dots$ olan $g$ fonksiyonudur. Demek ki filtre yerine $\bigcup G$ fonksiyonundan söz edebiliriz.

::: proposition prop:fpos-generic-function (Jenerik bir filtrenin fonksiyonu)
$I, J \in M$ ve $J \ne \emptyset$ olsun, $\kappa$ da $M$'nin sonsuz bir kardinali olsun. $\mathbb{P} = \operatorname{Fn}(I, J, \kappa)^M$ olsun, $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun ve $g = \bigcup G$ olsun.

1. $g$, $I$'dan $J$'ye bir fonksiyondur ve $G = \{p \in \mathbb{P} : p \subseteq g\}$ olur.
2. $M$'de $|I| \ge \kappa$ ise $g$ her $j \in J$ değerini alır.
3. $M$'de $|I| \ge \kappa$ ise ve $J$'nin en az iki elemanı varsa $g \notin M$ olur.
:::

::: proof
*Madde 1.* $G$'nin herhangi iki elemanı bağdaşır, bu yüzden her ortak yerde aynı değeri alırlar ve $g$ bir fonksiyondur. Her $i \in I$ için $D_i = \{p \in \mathbb{P} : i \in \operatorname{dom}(p)\}$ kümesi $M$'dedir. Bu küme yoğundur, çünkü $i$'de bir değer ekleyebiliriz. O hâlde $G \cap D_i \ne \emptyset$ ve $i \in \operatorname{dom}(g)$ olur.

$p \in G$ ise $p \subseteq g$ olur. Şimdi $p \in \mathbb{P}$ ve $p \subseteq g$ olsun. $\{q \in \mathbb{P} : q \le p \text{ veya } q \perp p\}$ kümesi $M$'dedir ve yoğundur: $p$ ile bağdaşmaz olmayan bir koşulun $p$'nin altında bir genişlemesi vardır. $G$'nin bu kümede olan bir $q \in G$ elemanını alalım. $q$ ve $p$ fonksiyonlarının her ikisi de $g$'nin parçasıdır, bu yüzden bağdaşırlar. Dolayısıyla $q \le p$ ve $p \in G$ olur.

*Madde 2.* $j \in J$ olsun. $\{p \in \mathbb{P} : p(i) = j \text{ en az bir eleman için: } i \in \operatorname{dom}(p)\}$ kümesi $M$'dedir. Bu küme yoğundur, çünkü her koşul bir $i \in I$ elemanını serbest bırakır. O hâlde $G$ bu kümeyle kesişir.

*Madde 3.* Kısmi sıralı küme atomsuzdur, bu yüzden @prop:fpos-not-in-model gereğince $G \notin M$ olur. Madde 1 gereğince $M$, $G$'yi $g$'den tanımlayabilirdi. O hâlde $g \notin M$ olur.
:::

## Üç nesne

*Yeni bir gerçek sayı.* $I = \omega$ ve $J = 2$ için $M$'de olmayan bir $g: \omega \to 2$ fonksiyonu elde ederiz. Bu fonksiyon $M$'nin her isteğini karşılar. Demek ki $\{n : g(n) = 1\}$, Kısım 4.1'deki $b$ kümesidir.

*Büyük bir ordinale $\omega$'dan örten bir dönüşüm.* $\lambda \in M$ sonsuz bir ordinal olsun ve $\operatorname{Fn}(\omega, \lambda)$ kısmi sıralı kümesini alalım. Bir koşul, $\{(0, \omega + 1), (3, 7)\}$ gibi sonlu bir değer listesidir. Madde 2, $g$'nin $\omega$'dan $\lambda$'ya *örten* bir dönüşüm olduğunu söyler. $\lambda$, $M$'de sayılamaz olsun, örneğin $\lambda = \omega_1^M$ olsun. $M$'de $\omega$'dan $\lambda$'ya örten bir dönüşüm yoktur. Ama $M$'nin elemanlarını ve $G$'yi içeren her geçişken ZF modelinde böyle bir dönüşüm vardır ve $\lambda$ orada sayılabilirdir. Demek ki $M$'nin $\omega_1$ dediği ordinal, daha büyük modelde bir kardinal değildir. Bu durumda $\operatorname{Fn}(\omega, \lambda)$, $\lambda$'yı *çökertir* deriz.

*Farklı gerçek sayılardan oluşan uzun bir liste.* $\lambda = \omega_2^M$, yani $M$'nin $\omega_2$ dediği ordinal olsun ve $\operatorname{Fn}(\lambda \times \omega, 2)$ kısmi sıralı kümesini alalım. Bir koşul, her $\alpha < \lambda$ için bir satırı ve her $n \in \omega$ için bir sütunu olan bir sıfırlar ve birler tablosunda sonlu sayıda yerin değerine karar verir. Jenerik $g: \lambda \times \omega \to 2$ fonksiyonu tabloyu doldurur. $\alpha$ numaralı satır, $g_\alpha(n) = g(\alpha, n)$ ile verilen $g_\alpha$ gerçek sayısıdır.

İki satır birbirinden farklıdır. $\alpha \ne \beta$ için şu kümeyi ele alalım:
$$ D_{\alpha, \beta} = \{p : p(\alpha, n) \ne p(\beta, n) \text{ şu koşulu sağlayan en az bir } n \text{ için: } (\alpha, n), (\beta, n) \in \operatorname{dom}(p)\} . $$
Bu küme $M$'dedir. Yoğundur: bir $p$ koşulu sonludur, bu yüzden $p$'nin hiçbir şeye karar vermediği bir $n$ sütunu vardır. $p(\alpha, n) = 0$ ve $p(\beta, n) = 1$ değerlerini ekleriz. O hâlde $G$, $D_{\alpha, \beta}$ ile kesişir ve $g_\alpha \ne g_\beta$ olur. $\alpha \mapsto g_\alpha$ dönüşümü, $\omega_2^M$ ordinalinden gerçek sayılara birebirdir.

::: pitfall
Bu, [[continuum-hypothesis]] önermesinin daha büyük bir modelde yanlış olduğunu henüz göstermez. $\omega_2^M$ kümesi, $\mathbf{V}$'de sayılabilir bir ordinaldir. Daha büyük modelde en az $\omega_2^M$ tane gerçek sayı vardır, ama $\omega_2^M$ orada hâlâ ikinci sayılamaz kardinal midir? Yukarıdaki $\operatorname{Fn}(\omega, \lambda)$ örneği, jenerik bir filtrenin kardinalleri yok edebileceğini gösterir. Bölüm 6, bu soruyu $\operatorname{Fn}(\lambda \times \omega, 2)$ için cevaplar.
:::

## Tanımın dört biçimi

::: proposition prop:fpos-equivalent (Jenerik bir filtre hangi kümelerle kesişmelidir?)
$\mathbb{P} \in M$ bir zorlama kısmi sıralı kümesi, $G$ de $\mathbb{P}$ üzerinde bir filtre olsun. Aşağıdakiler denktir.

1. $G$ her yoğun $D \in M$ kümesiyle kesişir, yani $G$, $M$'ye göre jeneriktir.
2. $G$ her açık yoğun $D \in M$ kümesiyle kesişir.
3. $G$ her ön yoğun $D \in M$ kümesiyle kesişir.
4. $G$ her maksimal antizincir $A \in M$ ile kesişir.
:::

::: proof
*1'den 2'ye.* Açık yoğun bir küme yoğundur.

*2'den 3'e.* $D \in M$ ön yoğun olsun. Aşağı doğru kapanışı $\mathord{\downarrow} D$, $M$'dedir ve açık yoğundur (Kısım 4.2). Bir $q \in G \cap \mathord{\downarrow} D$ alalım. O zaman en az bir $d \in D$ için $q \le d$ olur ve $G$ yukarı doğru kapalı olduğundan $d \in G$ olur.

*3'ten 4'e.* Maksimal bir antizincir, @lem:fpos-maximal-antichain içindeki madde 2 gereğince ön yoğundur.

*4'ten 1'e.* $D \in M$ yoğun olsun. Seçim aksiyomu $M$'de doğrudur, bu yüzden @lem:fpos-maximal-antichain de $M$'de doğrudur. Bu lemmanın 3. maddesi, $A \subseteq D$ olan ve $M$'de maksimal bir antizincir olan bir $A \in M$ kümesi verir. Bu kavram mutlaktır, bu yüzden $A$ maksimal bir antizincirdir. Bir $p \in G \cap A$ alalım. O zaman $p \in G \cap D$ olur.
:::

Dördüncü biçim “karar” sözcüğünü açıklar. Maksimal bir antizincir $A \in M$, her $a \in A$ için bir cevabı olan bir sorudur. Jenerik bir filtre $A$'nın *tek bir* elemanını içerir: önerme gereğince en az bir, $A$'nın iki elemanı bağdaşmadığı için de en çok bir. Örneğin $\{(5, 0)\}$ ve $\{(5, 1)\}$ koşulları, “$g(5)$ nedir?” sorusunun iki cevabıdır.

## Bir koşulun altında yoğun

Çoğu zaman bir küme yalnızca, $G$'de olduğunu bildiğimiz bir koşulun altında yoğundur. Bu yeterlidir.

::: proposition prop:fpos-dense-below (Bir elemanın altında yoğun)
$G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun ve $E \in M$, $E \subseteq \mathbb{P}$ olsun.

1. $E$ en az bir $p \in G$ koşulunun altında yoğunsa $G \cap E \ne \emptyset$ olur.
2. Ya $G \cap E \ne \emptyset$ olur ya da her $e \in E$ ile bağdaşmayan bir $q \in G$ vardır.
3. $G'$, $\mathbb{P}$ üzerinde $G \subseteq G'$ olan bir filtre ise $G' = G$ olur.
:::

::: proof
*Madde 1.* $D = E \cup \{q \in \mathbb{P} : q \perp p\}$ olsun. Bu küme $M$'dedir. Yoğundur: $q \in \mathbb{P}$ olsun. $q \perp p$ ise $q \in D$ olur. Değilse $r \le p$ ve $r \le q$ olan bir $r$, sonra da $e \le r$ olan bir $e \in E$ alalım. O hâlde $G$, $D$ ile kesişir. $G$'nin hiçbir elemanı $p$ ile bağdaşmaz değildir, bu yüzden $G$, $E$ ile kesişir.

*Madde 2.* $D$, en az bir $e \in E$ için $q \le e$ olan ya da bütün $e \in E$ için $q \perp e$ olan $q$ koşullarının kümesi olsun. Bu küme $M$'dedir ve yoğundur: ikinci türden olmayan bir koşul en az bir $e \in E$ ile bağdaşır, bu yüzden birinci türden bir genişlemesi vardır. Bir $q \in G \cap D$ alalım. $e \in E$ olmak üzere $q \le e$ ise $e \in G \cap E$ olur. Değilse $q$ istediğimiz gibidir.

*Madde 3.* $p \in G'$ olsun. $p \notin G$ ise $E = \{p\}$ için madde 2, $q \perp p$ olan bir $q \in G$ verir. Ama $q$ ve $p$'nin her ikisi de $G'$ filtresindedir. Bu bir çelişkidir.
:::

::: example ex:fpos-generic-ultrafilter (Jenerik bir filtrenin seçtiği taraflar)
$\mathbb{P}$, $\omega$'nın $M$'de olan sonsuz alt kümelerinin kapsama ile sıralanmış kısmi sıralı kümesi olsun ve $G$, $M$'ye göre jenerik olsun. Çift sayıların $a$ kümesinin $G$'de olduğunu varsayalım. $E$, $x \subseteq a$ olan ve yalnızca 4'ün katlarını içeren ya da 4'ün hiçbir katını içermeyen bütün $x \in \mathbb{P}$ elemanlarının kümesi olsun. Bu küme $a$'nın altında yoğundur, çünkü çift sayılardan oluşan sonsuz bir kümenin iki parçasından biri sonsuzdur. O hâlde $G$, 4'ün katlarının kümesini ya da öbür çift sayıların kümesini içerir. Aynı şekilde, $X \subseteq \omega$ olan her $X \in M$ için $G$ filtresi, $X$ ve $\omega \setminus X$ kümelerinden tek birini içerir.
:::

::: check chk:fpos-what-it-does
1. $g: \omega \to 2$, $\operatorname{Fn}(\omega, 2)$ üzerindeki jenerik bir filtrenin fonksiyonu olsun. Sonsuz sayıda $n$ için $g(n) = g(n + 1) = g(n + 2)$ olduğunu gösterin.
2. $\lambda = \omega_1^M$ olsun ve $g: \omega \to \lambda$, $\operatorname{Fn}(\omega, \lambda)$ üzerindeki jenerik bir filtreyle verilsin. Her $\alpha < \lambda$ için $g(n) = \alpha$ ve $g(n + 1) = \alpha + 1$ olan bir $n$ bulunduğunu gösterin.
3. Satırları $g_\alpha$ olan tabloda $\alpha \ne \beta$ olsun. Sonsuz sayıda $n$ için $g_\alpha(n) = g_\beta(n)$ olduğunu gösterin.
4. $E \in M$, $\mathbb{P}$'nin $G \cap E = \emptyset$ olan bir alt kümesi olsun. $E$ ön yoğun olabilir mi?
:::

---
title: Ne kadar büyüktür
source: content/F8-model-theory/03-ultraproducts/03-ulpr-size.md
source_hash: "0b029b7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ultraçarpımların elemanlarını sayar; önce sayılabilir bir indis kümesi üzerinde, sonra herhangi bir sonsuz indis kümesi üzerinde.

## Sayılabilir bir küme üzerinde sayılabilir çarpanlar

$U$'ya göre hemen hemen bütün $i$ için çarpanların en çok $n$ elemanı varsa ultraçarpımın da en çok $n$ elemanı vardır, çünkü bunu bir cümle söyler (@prop:fol-at-least-n). Sonraki teorem öbür durumu ele alır.

::: theorem thm:ulpr-size-countable (Sayılabilir yapıların bir ultraçarpımının büyüklüğü)
$U$, sayılabilir sonsuz bir $I$ kümesi üzerinde esas olmayan bir ultrafiltre olsun. $U$'ya göre hemen hemen bütün $i$ için $\lvert M_i \rvert \leq \aleph_0$ olduğunu ve her $n \in \mathbb{N}$ için, $U$'ya göre hemen hemen bütün $i$ için $\lvert M_i \rvert \geq n$ olduğunu varsayalım. O zaman $\prod_{i \in I} \mathfrak{M}_i / U$ ultraçarpımının tam olarak $2^{\aleph_0}$ elemanı vardır.
:::

Üst sınır fonksiyonları sayar. Alt sınır için, hiçbir ikisi $U$'nun bir kümesi üzerinde uyuşmayan çok sayıda fonksiyona ihtiyacımız var. Bunları, @fig:ulpr-tree içinde görüldüğü gibi, bir ağacın dalları verir: farklı iki dal bir düzeyde ayrılır ve bir daha hiç buluşmaz.

::: figure fig:ulpr-tree {fig=f8-ulpr-tree width=0.9}
İkili ağacın ilk düzeyleri. $k$ düzeyinde $2^k$ nokta vardır ve bunlar, en az $2^k$ elemanı olan bir çarpanın $2^k$ farklı elemanıdır. Bir dal her düzeyde bir nokta seçer, dolayısıyla çarpımın bir elemanıdır. İşaretli iki dal 0 ve 1 düzeylerinde uyuşur, daha sonraki bütün düzeylerde farklıdır. Resim 4 düzeyinde durur, dallar durmaz.
:::

::: proof
$I$'dan $\mathbb{N}$'ye bir birebir örten fonksiyon $U$'yu $\mathbb{N}$ üzerinde bir ultrafiltreye taşır, bu yüzden $I = \mathbb{N}$ olsun.

*Üst sınır.* $X \in U$, $\lvert M_i \rvert \leq \aleph_0$ olan $i$'lerin kümesi olsun. $[a]$ sınıfı yalnızca $a$'nın $X$ üzerindeki değerlerine bağlıdır. Dolayısıyla en çok $\prod_{i \in X} M_i$ içindeki fonksiyonlar kadar sınıf vardır ve bunların sayısı en çok $\aleph_0^{\aleph_0} = 2^{\aleph_0}$'dır (@prop:crd-continuum).

*Alt sınır.* $i \in \mathbb{N}$ için $k(i)$, $2^k \leq \lvert M_i \rvert$ olan en büyük $k \leq i$ olsun. $M_i$ boş olmadığından böyle bir sayı vardır. Her $m$ için, $i \geq m$ ve $\lvert M_i \rvert \geq 2^m$ ise $k(i) \geq m$ olur, dolayısıyla $U$'ya göre hemen hemen bütün $i$ için $k(i) \geq m$ olur. Uzunluğu $k(i)$ olan dizilerin $\{0, 1\}^{k(i)}$ kümesinden $M_i$'ye birebir bir $e_i$ dönüşümü seçin. Bir $\beta \colon \mathbb{N} \to \{0, 1\}$ dizisi için şöyle olsun:
$$ a_\beta(i) = e_i\bigl( \beta(0), \beta(1), \dots, \beta(k(i) - 1) \bigr) . $$
$\beta \neq \gamma$ olsun ve $\beta(m) \neq \gamma(m)$ olsun. $k(i) \geq m + 1$ ise $a_\beta(i) \neq a_\gamma(i)$ olur. Bu, $U$'ya göre hemen hemen bütün $i$ için geçerlidir, dolayısıyla $[a_\beta] \neq [a_\gamma]$. $2^{\aleph_0}$ tane $\beta$ dizisi vardır, dolayısıyla en az $2^{\aleph_0}$ sınıf vardır.
:::

Demek ki $\mathbb{K}$'nin $2^{\aleph_0}$ elemanı vardır; $(\mathbb{Z}, +)$ ya da $(\mathbb{Q}, <)$ yapısının $\mathbb{N}$ üzerindeki esas olmayan bir ultrafiltreye göre her ultrakuvvetinin de öyle. Böyle bir $U$ üzerinde sayılabilir yapıların bir ultraçarpımı ya sonludur ya da $2^{\aleph_0}$ elemanı vardır. Esas bir ultrafiltreyle teorem yanlıştır, çünkü o zaman ultraçarpımın büyüklüğü çarpanlardan birininkidir.

::: example ex:ulpr-complex (Sonlu cisimlerden karmaşık sayılar)
$\overline{\mathbb{F}_p}$, $\mathbb{F}_p$'nin bir cebirsel kapanışı olsun ve asallar üzerinde esas olmayan bir $U$ ile $L = \prod_p \overline{\mathbb{F}_p} / U$ olsun. Her $n \geq 1$ için bir cümle, $n$. dereceden her monik polinomun bir kökü olduğunu söyler. Bu cümle bütün çarpanlarda doğrudur, dolayısıyla $L$ cebirsel kapalıdır. @ex:ulpr-characteristic örneğinde olduğu gibi $L$'nin karakteristiği 0'dır. Her $\overline{\mathbb{F}_p}$, sonlu cisimlerin kesin artan bir zincirinin birleşimi olarak sayılabilir sonsuzdur (@prop:aclo-fpbar). Dolayısıyla $\lvert L \rvert = 2^{\aleph_0} = \lvert \mathbb{C} \rvert$. Karakteristiği 0 olan ve aynı sayılamaz büyüklükte olan iki cebirsel kapalı cisim izomorftur (@prop:mstr-spectra). Demek ki
$$ \prod_p \overline{\mathbb{F}_p} / U \cong \mathbb{C} . $$
İzomorfizmayı seçim aksiyomu verir ve elimizde onun için bir kural yoktur. Ama sonuç somuttur: halkaların dilindeki bir cümle, sonlu sayıda $p$ dışında bütün $p$ için $\overline{\mathbb{F}_p}$ içinde doğruysa $\mathbb{C}$ içinde de doğrudur. Bölüm 5 bu olgudan başlar.
:::

## Düzenli ultrafiltreler

$\kappa = \lvert I \rvert$ herhangi bir sonsuz kardinal olsun. $\mathfrak{M}$'nin $I$ üzerindeki bir ultrakuvvetinin en çok $\lvert M \rvert^{\kappa}$ elemanı vardır, çünkü yalnızca bu kadar fonksiyon vardır. Sonraki kavram, bu sayıya ulaşılmasını güvence altına alır.

::: definition def:ulpr-regular (Düzenli ultrafiltre)
Sonsuz bir $I$ kümesi üzerinde bir **düzenli ultrafiltre** (regular ultrafilter), $I$ üzerinde şu özelliği olan bir $U$ ultrafiltresidir: $\lvert E \rvert = \lvert I \rvert$ olan öyle bir $E \subseteq U$ kümesi vardır ki her $i \in I$, $E$'nin yalnızca sonlu sayıda elemanının içindedir.
:::

$\mathbb{N}$ üzerinde esas olmayan her ultrafiltre düzenlidir. $E$ olarak $n \in \mathbb{N}$ için $\{n, n + 1, n + 2, \dots\}$ kümelerini alın. Tümleyenleri sonlu olduğundan bunlar $U$ içindedir ve $i$ bunların $i + 1$ tanesinin içindedir. Esas bir ultrafiltre düzenli değildir: elemanlarının her biri aynı $i_0$ noktasını içerir.

::: proposition prop:ulpr-regular-exists (Düzenli ultrafiltreler vardır)
Her sonsuz $I$ kümesi üzerinde düzenli bir ultrafiltre vardır.
:::

::: proof
$J$, $I$'nın sonlu alt kümelerinin kümesi olsun. O zaman $\lvert J \rvert = \lvert I \rvert$ olur, çünkü $I$ içinde uzunluğu $n \geq 1$ olan $\lvert I \rvert^n = \lvert I \rvert$ dizi vardır (@thm:crd-hessenberg). Dolayısıyla $J$ üzerinde düzenli bir ultrafiltre bulmak yeter; $J$'den $I$'ya bir birebir örten fonksiyon onu $I$'ya taşır.

$i \in I$ için $X_i = \{\Delta \in J : i \in \Delta\}$ olsun. $\{i_1, \dots, i_n\}$ kümesi $X_{i_1} \cap \dots \cap X_{i_n}$ içindedir, bu yüzden @lem:lsk-fip gereğince $J$ üzerinde her $X_i$'yi içeren bir $U$ ultrafiltresi vardır. $E = \{X_i : i \in I\}$ olsun. $i \neq j$ ise $\{i\}$, $X_i$ içindedir ve $X_j$ içinde değildir. Dolayısıyla $\lvert E \rvert = \lvert I \rvert = \lvert J \rvert$ olur. Bir $\Delta \in J$ elemanı yalnızca sonlu sayıdaki $i \in \Delta$ için $X_i$ içindedir.
:::

::: theorem thm:ulpr-size-regular (Düzenli bir ultrafiltre üzerindeki ultrakuvvetler)
$U$, $I$ üzerinde düzenli bir ultrafiltre ve $\mathfrak{M}$ sonsuz bir yapı olsun. O zaman $\lvert M^I / U \rvert = \lvert M \rvert^{\lvert I \rvert}$ olur.
:::

::: proof
Sınıfların sayısı, $I$'dan $M$'ye fonksiyonların $\lvert M \rvert^{\lvert I \rvert}$ sayısından büyük değildir. Öbür yön için $E$, @def:ulpr-regular tanımındaki gibi olsun. $\lvert M \rvert^{\lvert E \rvert} = \lvert M \rvert^{\lvert I \rvert}$ tane $g \colon E \to M$ fonksiyonu vardır ve bunların her birine bir $a_g \colon I \to M$ fonksiyonu atarız.

$E$ üzerinde bir doğrusal sıralama seçin. $M$ sonsuz olduğundan $M$'nin elemanlarının yalnızca $\lvert M \rvert$ tane sonlu dizisi vardır. Dolayısıyla bu dizilerin kümesinden $M$'ye birebir bir $c$ dönüşümü vardır. $i \in I$ için $X_1 < \dots < X_n$, $E$'nin $i$'yi içeren elemanları olsun ve şöyle tanımlayalım:
$$ a_g(i) = c\bigl( g(X_1), \dots, g(X_n) \bigr) . $$
$g \neq h$ olsun ve bir $X \in E$ için $g(X) \neq h(X)$ olsun. Her $i \in X$ için $X$ kümesi $X_1, \dots, X_n$ kümelerinden biridir, dolayısıyla iki dizi onun yerinde farklıdır ve $a_g(i) \neq a_h(i)$ olur. $X \in U$ olduğundan $[a_g] \neq [a_h]$ elde ederiz. Demek ki en az $\lvert M \rvert^{\lvert I \rvert}$ sınıf vardır.
:::

Bu yine ağacın fikridir: bir değer $g$'nin sonlu bir parçasını kodlar. Teorem gereğince, sayılabilir sonsuz bir yapının her sonsuz $\kappa$ için büyüklüğü $\aleph_0^\kappa = 2^\kappa$ olan bir elemanter genişlemesi vardır.

::: check chk:ulpr-size
1. $i \in \mathbb{N}$ için $M_i = \{0, 1, \dots, i\}$ olsun ve $U$ esas olmasın. $\prod_i M_i / U$ ultraçarpımının kaç elemanı vardır? Her çift $i$ için $M_i$ yerine $\{0, 1, 2\}$ koyarsak kaç eleman olur?
2. @thm:ulpr-size-countable teoreminin ispatı, $U$'nun esas olmadığını nerede kullanır?
3. $(\mathbb{R}, <)$ yapısının $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltreye göre bir ultrakuvvetinin kaç elemanı vardır?
:::

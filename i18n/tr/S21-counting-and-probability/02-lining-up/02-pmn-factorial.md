---
title: "Faktöriyel"
source: content/S21-counting-and-probability/02-lining-up/02-pmn-factorial.md
source_hash: "7cb4258f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n \cdot (n - 1) \cdots 2 \cdot 1$ çarpımları bu kitaptaki hemen her sayımda karşımıza çıkar. Onlara kısa bir ad ve bir sembol veriyoruz.

::: definition def:pmn-factorial (Faktöriyel)
$n \ge 1$ bir doğal sayı olsun. $n!$ sayısı şu çarpımdır:
$$ n! = n \cdot (n - 1) \cdot (n - 2) \cdots 2 \cdot 1. $$
Ayrıca $0! = 1$ olarak alınır. $n!$ ifadesini “$n$ faktöriyel” diye okuruz.
:::

$n!$ sayısı $n$'nin **faktöriyel**idir. Bu sembolle @thm:pmn-orders, $n$ nesneden oluşan bir kümenin $n!$ sıralaması olduğunu söyler. İlk faktöriyeller tabloda verilmiştir.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $n!$ | 1 | 1 | 2 | 6 | 24 | 120 | 720 | 5040 | 40 320 | 362 880 | 3 628 800 |

## Sonraki faktöriyel için bir kural

Her faktöriyel, bir önceki faktöriyelin bir çarpan daha eklenmiş hâlidir. Bu kural, tabloyu doldurmanın en hızlı yoludur.

::: proposition prop:pmn-step (Bir faktöriyelden sonrakine)
Her $n \ge 1$ doğal sayısı için şu eşitlik vardır:
$$ n! = n \cdot (n - 1)!. $$
:::

::: proof
$n \ge 2$ için $(n - 1)!$ çarpımı $(n - 1) \cdots 2 \cdot 1$ çarpımıdır. $n!$ ise aynı çarpımın başına bir çarpan $n$ eklenmiş hâlidir. $n = 1$ için $0! = 1$ olduğundan iki taraf da 1'dir.
:::

$0! = 1$ neden iyi bir seçimdir? İki nedeni var. Birincisi, @prop:pmn-step önermesi $n = 1$ için $1! = 1 \cdot 0!$ der ve bu yalnızca $0! = 1$ ise doğrudur. İkincisi, hiç nesnesi olmayan bir kümenin tek bir sıralaması vardır: boş liste. Böylece “$n$ nesnenin $n!$ sıralaması vardır” sayımı $n = 0$ için de doğru kalır.

## Büyük sayılar

::: example ex:pmn-guests (Sırada on konuk)
Bölümün başında on konuk, bir sıradaki on sandalyeye oturuyor. @thm:pmn-orders gereğince $10! = 3\,628\,800$ sıralama vardır. Konuklar her akşam bir kez buluşur ve her seferinde yeni bir sıralama kullanırsa 3 628 800 akşama ihtiyaç duyarlar. Bu, 9900 yıldan fazladır.
:::

Faktöriyeller, sabit bir sayının kuvvetlerinden daha hızlı büyür. Örneğin $10! > 10^6$ ve $20!$ yaklaşık $2.4 \cdot 10^{18}$'dir. 52 oyun kartından oluşan bir destenin $52!$ sıralaması vardır. $52!$ yaklaşık $8.07 \cdot 10^{67}$'dir ve 68 basamaklı bir sayıdır.

Faktöriyellerin bölümünü hesaplarken faktöriyelleri hesaplamayın. Önce ortak çarpanları sadeleştirin.

::: example ex:pmn-cancel (Faktöriyellerin bölümleri)
$$ \frac{10!}{8!} = \frac{10 \cdot 9 \cdot 8!}{8!} = 10 \cdot 9 = 90, \qquad \frac{100!}{98!} = 100 \cdot 99 = 9900. $$
Aynı biçimde, her $n \ge 0$ doğal sayısı için $\frac{(n + 1)!}{n!} = n + 1$ olur.
:::

## Bir arada kalan nesneler

::: example ex:pmn-together (Yan yana oturan iki arkadaş)
Altı arkadaş, 6 sandalyelik bir sıraya oturuyor. Ayşe ile Eren yan yana oturmak istiyor. Arkadaşlar kaç farklı sırayla oturabilir?

Ayşe ile Eren'i tek bir blok olarak bağlayın. O zaman sıralanacak 5 birim vardır: blok ve diğer 4 arkadaş. Bunların $5! = 120$ sıralaması vardır. Bu sıralamaların her biri için blok “Ayşe, Eren” ya da “Eren, Ayşe” olabilir. Böylece Ayşe'nin Eren'in yanında olduğu $2 \cdot 120 = 240$ sıralama vardır.

Bütün sıralamaların sayısı $6! = 720$'dir. Yani $720 - 240 = 480$ sıralamada Ayşe ile Eren yan yana oturmaz.
:::

::: pitfall pit:pmn-factorial-algebra (Faktöriyeller çarpımların kurallarına uymaz)
Bir çarpımın ya da bir toplamın faktöriyeli, parçaların faktöriyellerinden bulunmaz. Örneğin $(2 \cdot 3)! = 720$ ama $2 \cdot 3! = 12$'dir. Ayrıca $(2 + 3)! = 120$ ama $2! + 3! = 8$'dir. Ve $\frac{6!}{3!} = 120$'dir, $2!$ değil. Emin olmadığınızda çarpımları açıp yazın.
:::

::: check chk:pmn-factorial
1. $7!$ ve $\frac{8!}{6!}$ değerlerini hesaplayın.
2. $\frac{(n + 2)!}{n!}$ ifadesini iki çarpanın çarpımı olarak yazın.
3. Kim'in iki uçtan birine oturması gerekiyorsa, 7 kişi bir sıraya kaç farklı sırayla oturabilir?
4. $0! = 1$ olmasının nedenini kendi sözlerinizle açıklayın.
:::

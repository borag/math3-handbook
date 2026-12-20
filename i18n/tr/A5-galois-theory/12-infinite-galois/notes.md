---
title: Notlar
source: content/A5-galois-theory/12-infinite-galois/notes.md
source_hash: "3ebbb782"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Steinitz [@steinitz1910], 1910'da her cismin cebirsel kapanışını kurdu ve $\mathbb{F}_p$ cisminin cebirsel genişlemelerini bugün onun adını taşıyan sayılarla betimledi (@exr:igal-steinitz). Sonsuz genişlemeler için temel teorem olduğu gibi geçerli değildir, çünkü çok fazla alt grubun sabit cismi aynıdır. Krull [@krull1928] bunu 1928'de düzeltti. Galois grubuna @def:igal-krull içindeki topolojiyi verdi ve kapalı alt grupların ara cisimlere karşılık geldiğini ispatladı.

$p$-adik tam sayılar daha eskidir. Hensel onları 1897 civarında, sayıları $p$'nin bütün kuvvetleri modülünde aynı anda incelemek için tanıttı. Profinit tamlama $\widehat{\mathbb{Z}}$ ve profinit grup kavramı daha sonra, 1950'lerin Galois kohomolojisiyle birlikte geldi. Kronecker [@kronecker1853] 1853'te $\mathbb{Q}$ üzerindeki Abel genişlemelerinin siklotomik cisimlerde bulunduğunu ileri sürdü, Weber [@weber1886] ise 1886'da bir ispat yayımladı. Bu bölümün diliyle, $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \cong \widehat{\mathbb{Z}}^\times$.

## Buradan nereye

T2 Cebirsel Sayılar Teorisi, bir sayı cisminin mutlak Galois grubunu Frobenius elemanları, Chebotarev teoremi ve Abel bölüm grubunu betimleyen sınıf cisimleri teorisi üzerinden inceler. T4 Eliptik Eğriler, $G_{\mathbb{Q}}$ grubunu bir eliptik eğrinin sonlu mertebeli noktaları üzerinde etki ettirir; bu, $\operatorname{GL}_2(\mathbb{Z}_\ell)$ grubuna bir homomorfizmadır. $p$-adik tam sayılar N3'te, $\mathbb{Q}_p$ cisminin kapalı birim yuvarı olarak geri gelir.

`profinite` paketi bölümdeki sayıları kontrol eder: `Odd` ailesini, `Match` ile bulunan kuvvetleri, `CountIrreducible` sayımlarını ve `FrobOrder` ile `Order` mertebelerini. Mathlib [@mathlib2026] içinde `krullTopology`, @def:igal-krull içindeki topolojidir ve `krullTopology_t2` onun noktaları ayırdığını söyler. `InfiniteGalois.IntermediateFieldEquivClosedSubgroup`, her Galois genişlemesi için @thm:igal-fundamental teoremidir. İki yarısı `InfiniteGalois.fixedField_fixingSubgroup` ve `InfiniteGalois.fixingSubgroup_fixedField` olarak yazılır. `InfiniteGalois.isOpen_iff_finite` bu teoremin 3. maddesi, `InfiniteGalois.normal_iff_isGalois` ise 4. maddesidir. `InfiniteGalois.mulEquivToLimit`, @thm:igal-galois-limit teoremidir ve `InfiniteGalois.profiniteGalGrp` Galois grubunu bir `ProfiniteGrp` yapar. `Field.absoluteGaloisGroup`, kısıtlama yoluyla $G_K$ ile izomorf olan $\operatorname{Aut}(\overline{K}/K)$ grubudur ve `PadicInt`, $\mathbb{Z}_p$'dir.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.9], $\overline{\mathbb{F}}_p$ ve siklotomik kuleleri örnek alarak sonsuz Galois gruplarını ve Krull topolojisini işler. Neukirch [@neukirch1999, Bölüm IV, Kısım 1], temel teoremi sonsuz genişlemeler için ifade eder ve sınıf cisimleri teorisi için kullanır. Ribes ve Zalesskii [@ribeszalesskii2010], profinit gruplar, onların kapalı alt grupları ve sunumları için başvuru kaynağıdır.

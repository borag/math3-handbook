---
title: "Sıfır-bir yasası"
source: content/F8-model-theory/09-fraisse-limits/07-frai-zero-one.md
source_hash: "e455cfee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1, $n$ köşe üzerinde, bir $(U, V)$ ikilisinin tanığı olmayan çizgeleri saydı. Burada bütün ikilileri sayarız ve sayımı $\mathfrak{R}$'nin teorisinin tamlığıyla birleştiririz. Sonuç bütün sonlu çizgeler hakkında bir yasadır: birinci mertebeden her özellik bunların ya hemen hemen hepsinde doğrudur ya da hemen hemen hepsinde yanlıştır.

## Çizgeleri saymak

*$\{1, \dots, n\}$ üzerinde bir çizge*, köşe kümesi bu olan bir çizgedir. Böyle bir çizge, $\binom{n}{2}$ çift arasından bir ayrıt kümesi seçimidir, dolayısıyla bunlardan $2^{\binom{n}{2}}$ tane vardır. Çizge dilindeki bir $\sigma$ cümlesi için $\mu_n(\sigma)$, $\{1, \dots, n\}$ üzerindeki çizgelerden $\sigma$'nın doğru olduklarının oranı olsun. Etiketli çizgeleri sayarız: ayrıt kümeleri farklı olan iki izomorf çizge iki kez sayılır.

Bu oran, her çift için hilesiz bir para attığımızda $\sigma$'nın doğru olma olasılığıdır. Sayma dilini kullanırız ve bir olguya ihtiyacımız vardır. Çiftleri ayrık gruplara ayırın ve her $i$ grubu için $S_i$, o gruptaki ayrıtlar için seçimlerin bir kümesi olsun. O zaman her $i$ grubunda $S_i$'deki bir seçime uyan çizgelerin oranı, $S_i$'lerin oranlarının çarpımıdır.

::: lemma lem:frai-count (Hemen hemen bütün çizgeler bir genişletme aksiyomunu sağlar)
$m \geq 1$ ve $n \geq m$ olsun. $\{1, \dots, n\}$ üzerindeki çizgelerden, $k + l = m$ olan $k$ ve $l$ için genişletme aksiyomlarının en az birini sağlamayanların oranı en çok
$$ f(n, m) = \binom{n}{m} \, 2^m \, \big(1 - 2^{-m}\big)^{n - m} , $$
olur ve $n \to \infty$ iken $f(n, m) \to 0$ olur.
:::

::: proof
Bir çizge, $|U \cup V| = m$ olan ve $U \cup V$ dışında tanığı olmayan ayrık $U$ ve $V$ kümeleri varsa böyle bir aksiyomu sağlamaz. Böyle $U$ ve $V$'yi sabit tutalım. Her $z \notin U \cup V$ köşesi için $z$'den $U \cup V$'ye giden $m$ çift bir grup oluşturur ve farklı $z$'lerin grupları ayrıktır. Her grupta $2^m$ seçimden biri $z$'yi bir tanık yapar. Yukarıdaki olgu gereğince tanığı olmayan çizgelerin oranı $(1 - 2^{-m})^{n - m}$'dir. $U \cup V$ için $\binom{n}{m}$ seçim, onu $U$ ve $V$'ye ayırmanın da $2^m$ yolu vardır. Çizge kümelerinin bir birleşiminin oranı en çok oranların toplamıdır ve bu, sınırı verir.

Limit için $c = 1 - 2^{-m}$ olsun; o zaman $0 < c < 1$ olur. $\binom{n}{m} 2^m \leq (2n)^m$ olduğundan $f(n, m) \leq (2n)^m c^{n - m}$ olur. $n^m c^n$'nin $n + 1$'deki ve $n$'deki değerlerinin oranı $(1 + 1/n)^m c$'dir ve $c$'ye yakınsar. Demek ki bir $n_0$'dan başlayarak oran en çok $(1 + c)/2 < 1$'dir ve $n^m c^n$ en az bir geometrik dizi kadar hızla $0$'a yakınsar.
:::

Sınır yalnızca küçük $m$ için işe yarar. $m = 1, 2, 3, 4$ için $n = 5, 28, 111, 363$'ten başlayarak $1$'in altında, $n = 13, 48, 153, 448$'den başlayarak $0.01$'in altındadır. @fig:frai-bound onu gösterir. Kısım 9.9'daki bir program aksiyomları gerçek çizgelerde test eder.

::: figure fig:frai-bound {fig=f8-frai-bound width=0.85}
@lem:frai-count lemmasındaki $f(n, m)$ sınırı, $m = 1, 2, 3, 4$ ve en çok $500$ olan $n$ için, logaritmik ölçekte; her eğrinin üzerinde $m$ değeri yazılıdır. $m \geq 2$ için eğri, $\binom{n}{m}$ çarpanı nedeniyle önce yükselir. Her eğri, $(1 - 2^{-m})^{n - m}$ çarpanı nedeniyle, sonunda $0$'a iner. Noktalı çizgi $1$ değeridir.
:::

## Yasa

::: theorem thm:frai-zero-one (Çizgeler için sıfır-bir yasası)
$\sigma$ çizge dilinde bir cümle olsun. O zaman $n \to \infty$ iken $\mu_n(\sigma)$ $1$'e ya da $0$'a yakınsar. Ancak ve ancak $\mathfrak{R} \models \sigma$ ise $1$'e yakınsar.
:::

::: proof
$\mathcal{K}$ sonlu çizgelerin sınıfı olsun ve önce $\mathfrak{R} \models \sigma$ olduğunu varsayalım. @thm:frai-random-graph ve @thm:frai-theory gereğince $T_{\mathcal{K}}$ teorisi tamdır ve $\mathfrak{R}$'nin teorisidir. Demek ki $T_{\mathcal{K}} \models \sigma$ olur. @cor:lsk-compactness-consequence gereğince, $T_{\mathcal{K}}$'nin aksiyomlarının sonlu bir $T_0$ kümesi de $\sigma$'yı verir. Birinci türden aksiyomlar her çizgede geçerlidir. $T_0$'daki her genişletme aksiyomu, çizgeler için, @def:frai-extension-property içindeki genişletme aksiyomlarından çıkar, çünkü yeni köşeleri her seferinde bir tane olmak üzere ekleyebiliriz. Demek ki $T_0$, o aksiyomları $k + l \leq M$ olan bütün $k$ ve $l$ için sağlayan her çizgede geçerli olacak biçimde bir $M$ sayısı vardır. $k = l = 0$ aksiyomu köşesi olan her çizgede geçerlidir. @lem:frai-count gereğince $n \geq M$ için bu aksiyomlardan en az birini sağlamayan çizgelerin oranı en çok $f(n, 1) + \cdots + f(n, M)$'dir ve bu $0$'a yakınsar. Öbür her çizge $T_0$'ı sağlar, dolayısıyla $\sigma$'yı sağlar. Demek ki $\mu_n(\sigma) \to 1$ olur.

$\mathfrak{R} \not\models \sigma$ ise $\mathfrak{R} \models \neg \sigma$ olur, dolayısıyla $\mu_n(\neg \sigma) \to 1$ ve $\mu_n(\sigma) = 1 - \mu_n(\neg \sigma) \to 0$ olur.
:::

Bir bağıntı dili için aynı ifadeye **birinci mertebeden mantık için sıfır-bir yasası** (zero-one law for first-order logic) denir. Bu yasa, her $\sigma$ cümlesi için, evreni $\{1, \dots, n\}$ olan yapılardan $\sigma$'nın doğru olduklarının oranının $0$'a ya da $1$'e yakınsadığını söyler. Yukarıdaki ispat her sonlu bağıntı dili için işler. Bütün sonlu yapıların sınıfı, serbest amalgamlama gereğince, bir Fraïssé sınıfıdır ve limitinin genişletme aksiyomları, aynı sayım gereğince, hemen hemen bütün sonlu yapılarda geçerlidir.

Yasa, oranların limitleri için bir karar yöntemi verir. $\mu_n(\sigma)$'nın limitini bulmak için $\mathfrak{R} \models \sigma$ olup olmadığını sorun. $T_{\mathcal{K}}$, aksiyomlarının listesini bir programın yazabildiği tam bir teori olduğundan, $T_{\mathcal{K}}$'den $\sigma$'nın ya da $\neg \sigma$'nın bir ispatını arayan bir arama sona erer. Örneğin, bütün öbür köşelere bağlı olan bir köşe bulunduğunu söyleyen cümle, $k = 0$ ve $l = 1$ için genişletme aksiyomu gereğince, $\mathfrak{R}$ içinde yanlıştır. Demek ki sonlu çizgelerin hemen hemen hiçbirinde böyle bir köşe yoktur.

## Birinci mertebeden mantığın söyleyemediği

::: example ex:frai-even (Çift sayıda köşe)
Çizge dilinde, tam olarak köşe sayısı çift olan sonlu çizgelerde doğru olan hiçbir $\sigma$ cümlesi yoktur. Böyle bir $\sigma$ olduğunu varsayalım. O zaman $n$ çift sayı ise $\mu_n(\sigma) = 1$, $n$ tek sayı ise $\mu_n(\sigma) = 0$ olur, dolayısıyla $\mu_n(\sigma)$'nın limiti yoktur. Bu, @thm:frai-zero-one ile çelişir. Benzer bir akıl yürütme ayrıt sayısı için de işler. $n \geq 2$ için $\{1, \dots, n\}$ üzerindeki çizgelerin tam olarak yarısının ayrıt sayısı çifttir, çünkü sabit bir çiftteki değişiklik iki türün yerlerini değiştirir. Demek ki tam olarak ayrıt sayısı çift olan sonlu çizgelerde doğru olan hiçbir cümle yoktur, çünkü oranı $1/2$'ye yakınsardı.
:::

## Sözde sonlu yapılar

@def:ulpr-pseudofinite tanımından hatırlayın: sonsuz bir yapı, onda doğru olan her cümlenin sonlu bir modeli varsa sözde sonludur.

::: corollary cor:frai-pseudofinite (Rastgele çizge sözde sonludur)
$\mathfrak{R}$ rastgele çizgesi sözde sonludur.
:::

::: proof
$\mathfrak{R}$ çizgesi sonsuzdur. $\mathfrak{R} \models \sigma$ olsun. @thm:frai-zero-one gereğince bütün büyük $n$'ler için $\mu_n(\sigma) > 0$ olur, dolayısıyla $\{1, \dots, n\}$ üzerindeki en az bir çizge $\sigma$'yı sağlar.
:::

$\mathfrak{H}_3$ Henson çizgesi için sayım yardımcı olmaz. Yaşı üçgensiz sonlu çizgelerin sınıfıdır ve sonlu çizgelerin hemen hemen hiçbiri bu sınıfta değildir. Gerçekten de $\{1, \dots, n\}$'yi $\lfloor n/3 \rfloor$ ayrık üçlüye ve belki bir artığa ayırın. Her üçlü, çizgelerin $1/8$'inde bir üçgendir. Farklı üçlülerin içindeki çiftler ayrık gruplardır, dolayısıyla üçgensiz çizgelerin oranı en çok $(7/8)^{\lfloor n/3 \rfloor}$'tür ve bu $0$'a yakınsar.

$\mathfrak{H}_3$ için soru şudur. $\mathcal{K}$ üçgensiz sonlu çizgelerin sınıfı olsun. O zaman $\mathfrak{H}_3$, ancak ve ancak her $k$ için, $T_{\mathcal{K}}$'nin en çok $k$ elemanlı yapılara ait her genişletme aksiyomunu sağlayan üçgensiz sonlu bir çizge varsa sözde sonludur. Bir yön geçerlidir, çünkü bu aksiyomlar, $n \leq 3$ için birinci türden aksiyomlarla birlikte, $\mathfrak{H}_3$ içinde doğru olan sonlu sayıda cümledir. Öbür yön için: $\mathfrak{H}_3$ içinde doğru olan bir cümle, @thm:frai-theory ve kompaktlık gereğince, $T_{\mathcal{K}}$'nin sonlu sayıda aksiyomundan çıkar. $n \leq 3$ için birinci türden aksiyomlar bu türün bütün öbür aksiyomlarını verir, çünkü üçgensiz bir çizgenin bir alt çizgesinde üçgen yoktur. Bölümün sonundaki notlar bu sonlu çizgeler hakkında ne bilindiğini anlatır.

::: check chk:frai-zero-one

1. Bir üçgen olduğunu söyleyen $\sigma$ cümlesi için $\mu_3(\sigma)$ nedir?
2. Herhangi ikisi arasında ayrıt olmayan beş köşe bulunduğunu söyleyen $\sigma$ cümlesi için $\mu_n(\sigma)$ $0$'a mı $1$'e mi yakınsar?
3. Ayrıtsız, sayılabilir sonsuz çizge sözde sonlu mudur?

:::

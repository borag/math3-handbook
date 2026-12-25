---
title: "Düzey ifadeleri"
source: content/F7-type-theory/10-universes/03-univ-levels.md
source_hash: "b694d8d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

`List` gibi bir bildirim aynı anda her evrende çalışmalıdır. Lean ona bir düzey değişkeni verir: `List.{u} : Type u → Type u`. Tiplerin evrenlerini de bu değişkenlerle kurulmuş ifadelerle hesaplar. Bu kısımda ifadeleri tanımlıyoruz, bir Π-tipini evrenine yerleştiren kuralı veriyoruz ve bir ifadenin değişkenlerin bütün değerleri için ne zaman bir diğerinden küçük ya da ona eşit olduğuna karar veriyoruz.

## Düzeyler ve imax

::: definition def:univ-level (Düzey ifadesi)
**Düzey ifadesi** (level expression), şu gramerin bir terimidir:
$$ l ::= 0 \mid u \mid l + 1 \mid \max\,l\,l \mid \mathrm{imax}\,l\,l, $$
burada $u$ düzey değişkenleri üzerinde değişir. Bir $n$ sayı terimi $0 + 1 + \cdots + 1$ ifadesini gösterir. Bir $\rho$ değerlemesi her değişkeni bir doğal sayıya gönderir ve $[\![l]\!]_\rho$, $l$'nin değeridir. Burada $\max$ ve $\mathrm{imax}$ @def:univ-imax içindeki gibi okunur. Her $\rho$ değerlemesi için $[\![l]\!]_\rho \le [\![m]\!]_\rho$ olduğunda $l \le m$ yazarız. $l \le m$ ve $m \le l$ olduğunda $l \equiv m$ yazarız.
:::

::: lean def:univ-level
:::

Lean, $l$ düzeyindeki evreni `Sort l` diye yazar. Böylece `Prop`, `Sort 0` ve `Type u`, `Sort (u + 1)` olur. Lean'in tip teorisinde `Sort l` ve `Sort m` sıraları ancak ve ancak $l \equiv m$ ise tanımsal olarak eşittir [@carneiro2019]. Çekirdek, iki tipi her karşılaştırdığında bunu düzeylerin bir normal biçimiyle test eder. Yeni işlem `imax`'tır.

::: definition def:univ-imax (imax)
$a$ ve $b$ doğal sayıları için, $b = 0$ ise $\mathrm{imax}\,a\,b = 0$ olsun. $b \ge 1$ ise $\mathrm{imax}\,a\,b = \max\,a\,b$ olsun. Lean bir Π-tipinin tipini şu kuralla verir:
$$ \dfrac{\Gamma \vdash A : \mathrm{Sort}\,u \qquad \Gamma, x : A \vdash B : \mathrm{Sort}\,v}{\Gamma \vdash \Pi x{:}A.\,B : \mathrm{Sort}\,(\mathrm{imax}\,u\,v)}. $$
:::

::: lean def:univ-imax
:::

Kapalı düzeylerde bu kural, @def:dept-pts anlamında, $\mathrm{Sort}\,n$ sıralarına, $\mathrm{Sort}\,n : \mathrm{Sort}\,(n + 1)$ aksiyomlarına ve $(\mathrm{Sort}\,m, \mathrm{Sort}\,n, \mathrm{Sort}\,(\mathrm{imax}\,m\,n))$ kurallarına sahip bir saf tip sistemidir. @fig:univ-imax işlemin tablosunu veriyor.

::: figure fig:univ-imax {fig=f7-univ-imax width=1.0}
$a, b \in \{0, 1, 2, 3\}$ için $\mathrm{imax}\,a\,b$ tablosu. $b = 0$ sütununun hepsi sıfırdır ve mavi çizilmiştir: `Prop` içine giden bir Π-tipi bir önermedir. Öteki sütunlar $\max\,a\,b$ ile aynıdır. Sağda Lean'in üç tipi ve düzeyleri var: $\mathrm{imax}\,1\,1 = 1$ düzeyinde `ℕ → Prop`, $\mathrm{imax}\,1\,0 = 0$ düzeyinde `∀ n : ℕ, n = n` ve $\mathrm{imax}\,2\,1 = 2$ düzeyinde `∀ α : Type, α → α`.
:::

::: proposition prop:univ-imax-prop (imax ve önermeler)
Her $a$ ve $b$ doğal sayısı için:

1. ancak ve ancak $b = 0$ ise $\mathrm{imax}\,a\,b = 0$ olur;
2. $b \ge 1$ ise $\mathrm{imax}\,a\,b = \max\,a\,b$ olur ve her durumda $\mathrm{imax}\,a\,b \le \max\,a\,b$ olur.

Demek ki bir Π-tipi, ancak ve ancak değer kümesi bir önerme ise bir önermedir. Değer kümesi bir tip olduğunda Π-tipi, tanım kümesinin ve değer kümesinin evrenlerinden büyük olanında yaşar.
:::

::: proof
$b = 0$ ise $\mathrm{imax}\,a\,b = 0 \le \max\,a\,b$ olur. $b \ge 1$ ise $\mathrm{imax}\,a\,b = \max\,a\,b \ge b \ge 1$ olur. Bu, iki maddeyi de verir. $A : \mathrm{Sort}\,u$ ve $B : \mathrm{Sort}\,v$ olan bir Π-tipi için 1. madde, ancak ve ancak $v = 0$ ise $\mathrm{imax}\,u\,v = 0$ olduğunu söyler. $v \ge 1$ ise 2. madde $\max\,u\,v$ düzeyini verir.
:::

::: lean prop:univ-imax-prop
:::

## Kısıtlara karar vermek

Lean bir bildirimi denetlerken düzeyler arasındaki kısıtlarla karşılaşır. Bir tanım, gövdesinin evreninin bildirilen evren olmasını ister. $l \ge 1$ olmak üzere `Sort l` içindeki bir tümevarımsal tipin kurucusu, her argümanın evreninin en çok $l$ olmasını ister. Bu tür kısıtlar değişkenlerin her değeri için sağlanmalıdır. Değişkenler sonsuz sayıda değer alır, ama bir sonraki sonuç denetimi sonlu sayıda duruma indirger.

::: algorithm alg:univ-levels (Düzey ifadelerini karşılaştırmak)
Girdi: $u_1, \dots, u_n$ değişkenlerinde $l$ ve $m$ düzey ifadeleri. Çıktı: $l \le m$ olup olmadığı, her durum için bir satır izle birlikte.

1. Her $Z$ değişken kümesi için, $Z$ içindeki değişkenlerin 0, ötekilerin en az 1 olduğu durumu alın.
2. Bu durumda $l$ ve $m$'yi, $Z$ dışında ve birbirinden farklı $u_{i_j}$ ile $\max(c, u_{i_1} + k_1, \dots, u_{i_r} + k_r)$ biçiminde yazın. $Z$ içindeki bir değişken 0 sabitini verir. $l + 1$ her parçaya ve sabite 1 ekler. $\max$ her değişken için büyük olan parçayı tutar. $\mathrm{imax}\,l\,m$ ifadesi, $m$'nin biçimi $0$ ise $0$, değilse $\max\,l\,m$ olur. Bir $u + k$ parçası için $k + 1 \ge c$ ise $c$'yi atın.
3. $l$'nin $\max(c, \dots)$ biçimini $m$'nin $\max(d, \dots)$ biçimiyle karşılaştırın. Birincinin her $u + k$ parçası için ikincide $k' \ge k$ olan bir $u + k'$ parçası gerekir. $c$ için ya $d \ge c$ ya da ikincide $k' + 1 \ge c$ olan bir $u + k'$ parçası gerekir.
4. Adım 3 her durumda başarılı olursa evet döndürün.
:::

::: lean alg:univ-levels
:::

::: theorem thm:univ-level-decidable (Düzey kısıtlarına karar verilebilir)
@alg:univ-levels, $l \le m$ olup olmadığına karar verir. Demek ki düzey ifadeleri arasındaki $l \le m$ ve $l \equiv m$ bağıntılarına karar verilebilir.
:::

::: proof
Bir $Z$ durumunda, bu durumun her $\rho$ değerlemesi için adım 2'nin biçimi ifadeyle aynı değeri alır. Bunu ifade üzerinde tümevarımla görürüz. $\mathrm{imax}\,l\,m$ için $m$'nin biçimi $0$'dır ya da bir $u + k$ parçası ya da $c \ge 1$ sabiti vardır. Birinci durumda $m$'nin değeri 0'dır. Öteki durumlarda değer en az 1'dir, çünkü bu durumda $u \ge 1$'dir. Yani adım 2'nin kuralı @def:univ-imax ile uyuşur. $c$'yi atmak değeri korur, çünkü $u + k \ge k + 1 \ge c$.

Adım 3 başarılı olursa, durumun her $\rho$ değerlemesi için birinci biçimin her parçası ikincinin bir parçasından büyük değildir, yani orada $l \le m$ olur. Adım 3'ün başarısız olduğunu varsayalım. Bir $u + k$ parçası için $k' \ge k$ olan bir $u + k'$ parçası yoksa, $u = N$ alın ve $Z$ dışındaki öteki değişkenleri 1 alın. Birinci biçim en az $N + k$ olur. İkinci biçim en çok, bir sabit ile $N + k - 1$ değerinin büyüğüdür; $u$ yoksa en çok bir sabittir. Büyük $N$ için bu, $[\![l]\!]_\rho > [\![m]\!]_\rho$ verir. $c$ başarısız olursa, $Z$ dışındaki bütün değişkenleri 1 alın: birinci biçim en az $c$ olur, ikinci biçim ise $\max(d, 1 + k'_1, \dots) < c$ olur. Böylece $l \le m$ ancak ve ancak adım 3, $2^n$ durumun her birinde başarılı ise geçerlidir.
:::

::: lean thm:univ-level-decidable
:::

Adım 3'ün denetimi `examples/F7/univ` içindeki `leq` fonksiyonudur:

```go file=examples/F7/univ/levels.go region=univ-levels
func leq(a, b Norm) bool {
    for u, k := range a.Off {
        if k2, ok := b.Off[u]; !ok || k2 < k {
            return false
        }
    }
    if a.C == 0 || b.C >= a.C {
        return true
    }
    for _, k := range b.Off {
        if k+1 >= a.C {
            return true
        }
    }
    return false
}
```

`univ -leq "max u v" -than "imax u v"` dört durumu ve kararı yazdırır. $u \ge 1$, $v = 0$ durumu başarısız olur, çünkü $\max\,u\,0 = u$ ve $\mathrm{imax}\,u\,0 = 0$:

```text
u≥1 v≥1: max(u, v) ≤ max(u, v) yes
u=0 v≥1: v ≤ v yes
u≥1 v=0: u ≤ 0 no
u=0 v=0: 0 ≤ 0 yes
max u v ≤ imax u v: false
```

Öbür yön her durumda başarılı olur ve bu, @prop:univ-imax-prop önermesinin değişkenlerle verilmiş 2. maddesidir. @fig:univ-constraints programı bir kısıt kümesi üzerinde gösteriyor. Lean'in çekirdeği düzeyleri durumlara ayırmadan, kendi normal biçimiyle karşılaştırır. Biz ayırmayı kullanıyoruz, çünkü ispatı kısadır.

::: figure fig:univ-constraints {fig=f7-univ-constraints width=1.0}
Düzey kısıtlarının bir çizgesi ve @alg:univ-levels algoritmasının kararları. $l$'den $m$'ye giden her ok $l \le m$ ister. Mavi oklar her değer için geçerlidir: $u \le u + 1$, $\mathrm{imax}\,u\,v \le \max\,u\,v$ ve $1 \le \max\,1\,(u + 1)$. Turuncu oklar başarısız olur ve her biri başarısız olduğu durumla etiketlenmiştir: $\max\,u\,v \le \mathrm{imax}\,u\,v$, $u = 1$, $v = 0$ için başarısızdır. $2 \le \max\,1\,(u + 1)$, $u = 0$ için başarısızdır.
:::

## Evren çok biçimliliği

Düzey değişkenleri olan bir bildirim, düzeylerin her seçimi için bir tane olmak üzere bir bildirimler ailesidir. Buna **evren çok biçimliliği** (universe polymorphism) denir. Lean bir bildirimin değişkenlerini adından sonra listeler: `List.{u}`, `ULift.{r, s}`. Sabitin bir kullanımı düzeyleri seçer. Kullanıcı hiçbir şey yazmadıysa Lean onları birleştirmeyle bulur.

::: proposition prop:univ-polymorphism (Çok biçimli bir bildirimin örnekleri) {lean="none: no kernel with level parameters is defined in Lean"}
Çekirdek, $u_1, \dots, u_n$ düzey değişkenlerine sahip `c : A := t` bildirimini kabul etsin. Herhangi $l_1, \dots, l_n$ düzey ifadeleri için, $A$ ve $t$ içinde $u_i := l_i$ konularak elde edilen örnek de kabul edilir.
:::

::: proof
$\theta$, $u_i := l_i$ yerine koymasını göstersin. Bir $\rho$ değerlemesi için $\rho'$, $u_i$'yi $[\![l_i]\!]_\rho$ değerine, her öteki değişkeni $\rho$ altındaki değerine göndersin. Düzey ifadeleri üzerinde tümevarımla $[\![k\theta]\!]_\rho = [\![k]\!]_{\rho'}$ olur. Tipleme kuralları düzeylerden dört yerde söz eder: `Sort k : Sort (k + 1)`, @def:univ-imax içindeki Π-kuralı, bir sabitin $d.\{\vec{k}\}$ örneği ve $k \equiv k'$ ile $k \le k'$ denetimleri. İlk ikisi $\theta$ ile değişmelidir. $d.\{\vec{k}\}$ örneğinin tipi, $d$'nin tipinde değişkenlerin yerine $\vec{k}$ konarak elde edilir. $\theta$ bunu $d.\{\vec{k}\theta\}$ örneğinin tipine gönderir, çünkü iki yerine koymanın bileşkesi alınır. Bütün değerlemeler için geçerli olan bir denetim $\rho'$ için de geçerlidir. Dolayısıyla onun örneği $\rho$'da geçerlidir; bu, her $\rho$ için doğrudur. Böylece $\theta$, $t$ için türetimin her adımını aynı kuralın bir adımına gönderir.
:::

Bir bildirimin değişkenleri onun parametreleridir, terim değildir. Lean'in hiçbir tipi düzeyler üzerinde niceleme yapmaz ve `∀ u, Sort u` bir tip değildir. Harper ve Pollack, bir denetleyicinin bu tür parametreleri nasıl çıkarsayabileceğini ve aralarındaki kısıtları nasıl çözebileceğini gösterdi [@harper1991].

::: check chk:univ-levels
1. $\mathrm{imax}\,3\,0$, $\mathrm{imax}\,0\,3$ ve $\mathrm{imax}\,u\,(v + 1)$ değerlerini hesaplayın.
2. $\max\,u\,u \equiv u$ geçerli mi? $\mathrm{imax}\,u\,u \equiv u$ geçerli mi?
:::

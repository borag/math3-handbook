---
title: Konfluentlik
source: content/F7-type-theory/01-untyped-lambda/06-ulc-confluence.md
source_hash: "15e3e522"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir terimin birçok redeksi olabilir, bu yüzden birçok indirgemesi de olabilir. Bu kısım, seçimin son sonucu değiştirmediğini ispatlar: bir terimin iki indirgemesi her zaman ortak bir terime kadar sürdürülebilir. Bu, Church ve Rosser'ın teoremidir [@churchrosser1936]. Tait ve Martin-Löf'ün ispatını, paralel indirgemeyi ve bir terimin tam açılımını kullanan Takahashi'nin sürümüyle [@takahashi1995] veriyoruz.

## Elmas özelliği

$\to$, bir küme üzerinde bir [[relation|bağıntı]] olsun. $\twoheadrightarrow$ da @def:ulc-beta-eta içindeki gibi $\to$ bağıntısının sıfır ya da daha fazla adımından oluşan bağıntı olsun.

::: definition def:ulc-confluent (Elmas özelliği ve konfluentlik)
1. $M \to N_1$ ve $M \to N_2$ olan her $M$, $N_1$ ve $N_2$ için $N_1 \to P$ ve $N_2 \to P$ olacak bir $P$ varsa, $\to$ bağıntısı **elmas özelliği** (diamond property) taşır.
2. $\twoheadrightarrow$ elmas özelliğini taşıyorsa $\to$ bağıntısı **konfluent**tir (confluent): $M \twoheadrightarrow N_1$ ve $M \twoheadrightarrow N_2$ ise bir $P$ için $N_1 \twoheadrightarrow P$ ve $N_2 \twoheadrightarrow P$ olur.
:::

::: lean def:ulc-confluent
:::

En basit plan, $\to_\beta$ bağıntısının elmas özelliğini taşıdığını ispatlamaktır. Bu, küçük bir nedenle başarısız olur: $(\lambda x.x)y \to_\beta y$ ve $y$'nin hiçbir adımı yoktur, bu yüzden $(\lambda x.x)y$ teriminden çıkan iki eşit adım kapatılamaz. Sonraki plan sıfır adıma izin vermek ve “$M \to_\beta N$ ya da $M = N$” bağıntısı için elmas özelliğini ispatlamaktır. Bu da başarısız olur, hem de daha iyi bir nedenle.

::: proposition prop:ulc-diamond-fails (En çok bir β-adımı bağıntısı elmas özelliğini taşımaz)
$M = (\lambda x.x x)((\lambda y.y)z)$ terimi için $M \to_\beta (\lambda y.y)z((\lambda y.y)z)$ ve $M \to_\beta (\lambda x.x x)z$ adımları vardır. Bu iki terimden en çok bir adımla ulaşılan ortak bir terim yoktur.
:::

::: proof
Kökteki adım $(x x)[x := (\lambda y.y)z]$ verir, argümanın içindeki adım ise $(\lambda x.x x)z$ verir. $(\lambda x.x x)z$ teriminin bir redeksi vardır ve tek adımlık tek indirgenmiş terimi $z z$'dir. $(\lambda y.y)z((\lambda y.y)z)$ teriminin iki redeksi vardır ve tek adımlık indirgenmiş terimleri $z((\lambda y.y)z)$ ve $(\lambda y.y)z z$'dir. Yani birinci terim en çok bir adımla kendisine, $z((\lambda y.y)z)$ terimine ve $(\lambda y.y)z z$ terimine ulaşır. İkinci terim ise kendisine ve $z z$ terimine ulaşır. İki kümenin ortak terimi yoktur.
:::

::: lean prop:ulc-diamond-fails
:::

@fig:ulc-diamond sorunu gösteriyor. Kökteki adım $(\lambda y.y)z$ redeksinden iki kopya yaptı, bu yüzden sol tarafın sağdaki tek adıma yetişmesi için iki adıma ihtiyacı var. Bir adım, $(\lambda x.y)\,\Omega \to_\beta y$ örneğindeki gibi bir redeksi silebilir de. O zaman öbür tarafın sıfır adıma ihtiyacı olur.

::: figure fig:ulc-diamond {fig=f7-ulc-diamond width=1.0}
Solda elmas özelliği: $M$ teriminden çıkan verilmiş iki adım düz çizgiyle, $P$'de buluşan iki adım kesikli çizgiyle gösterilmiştir. Sağda @fig:ulc-opening içindeki $(\lambda x.x x)((\lambda y.y)z)$ terimi var. Tek adımlık iki indirgenmiş terimi $z z$ teriminde buluşur, ama soldakinin iki adıma ihtiyacı vardır, çünkü kökteki adım $(\lambda y.y)z$ redeksini kopyalamıştır.
:::

Bir bağıntının elmas özelliği, elmasları döşeyerek ardışık adımlarına geçer.

::: lemma lem:ulc-tiling (Döşeme)
$\to$ elmas özelliğini taşıyorsa $\twoheadrightarrow$ da taşır, yani $\to$ konfluenttir.
:::

::: proof
$N$'ye $M$'den tam $n$ adımda ulaşılıyorsa $M \to^n N$ yazın. Önce $n$ üzerinde [[proof-by-induction|tümevarımla]] şunu ispatlayalım: $M \to N_1$ ve $M \to^n N_2$ ise $N_1 \to^n P$ ve $N_2 \to P$ olacak bir $P$ vardır. $n = 0$ için $P = N_1$ alın. $n + 1$ için $M \to^n N' \to N_2$ olsun. Tümevarım hipotezi, $N_1 \to^n P'$ ve $N' \to P'$ olan bir $P'$ verir. Elmas özelliğini $N' \to P'$ ve $N' \to N_2$ adımlarına uygularsak $P' \to P$ ve $N_2 \to P$ olan bir $P$ buluruz. Böylece $N_1 \to^{n+1} P$ ve $N_2 \to P$ olur.

Şimdi $M \to^m N_1$ ve $M \twoheadrightarrow N_2$ olsun ve $m$ üzerinde tümevarım yapalım. $m = 0$ için $P = N_2$ alın. $m + 1$ için $M \to^m N' \to N_1$ olsun. Tümevarım hipotezi, $N' \twoheadrightarrow P'$ ve $N_2 \twoheadrightarrow P'$ olan bir $P'$ verir. İspatın ilk kısmını $N' \to N_1$ ve $N' \twoheadrightarrow P'$ adımlarına uygularsak $P' \to P$ ve $N_1 \twoheadrightarrow P$ olan bir $P$ buluruz. Böylece $N_2 \twoheadrightarrow P' \to P$ olur.
:::

::: lean lem:ulc-tiling
:::

Döşeme lemması, $\to$ yerine ikinci bir bağıntıyla da çalışır. Bir $\Rightarrow$ bağıntısı için $\to \subseteq \Rightarrow \subseteq \twoheadrightarrow$ ise, $\Rightarrow$ bağıntısının sıfır ya da daha fazla adımı, $\to$ bağıntısının sıfır ya da daha fazla adımıyla aynıdır. Dolayısıyla $\Rightarrow$ elmas özelliğini taşırsa $\to$ konfluent olur. Plan, β için böyle bir $\Rightarrow$ bağıntısı bulmaktır.

## Paralel indirgeme

Paralel bir adım, bir terimin herhangi bir redeks kümesini, boş küme dahil, aynı anda indirger.

::: definition def:ulc-parallel (Paralel indirgeme)
Terimler üzerindeki $M \Rightarrow N$ bağıntısı, şu dört kurala uyan en küçük bağıntıdır.

1. Her $x$ değişkeni için $x \Rightarrow x$.
2. $M \Rightarrow M'$ ise $\lambda x.M \Rightarrow \lambda x.M'$.
3. $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $M N \Rightarrow M' N'$.
4. $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $(\lambda x.M) N \Rightarrow M'[x := N']$.
:::

::: lean def:ulc-parallel
:::

$(\lambda x.M) N$ için 3. kural redeksi korur, 4. kural onu indirger. $M \Rightarrow N$ olan bir $N$ terimi, $M$'nin paralel indirgenmiş terimidir. Bu yüzden $(\lambda x.x x)((\lambda y.y)z)$ teriminin dört paralel indirgenmiş terimi vardır: kendisi, $(\lambda y.y)z((\lambda y.y)z)$, $(\lambda x.x x)z$ ve $z z$. Sonuncusu iki redeksi tek bir paralel adımda indirger ve @prop:ulc-diamond-fails içindeki boşluğu kapatır.

::: lemma lem:ulc-parallel (Paralel indirgeme)
1. Her $M$ terimi için $M \Rightarrow M$.
2. $M \to_\beta N$ ise $M \Rightarrow N$. $M \Rightarrow N$ ise $M \twoheadrightarrow_\beta N$.
3. $M \Rightarrow M'$ ve $N \Rightarrow N'$ ise $M[x := N] \Rightarrow M'[x := N']$.
:::

::: proof
1. $M$'nin boyutu üzerinde tümevarımla, 1, 2 ve 3. kurallarla.
2. İlk iddia için $M \to_\beta N$ adımı üzerinde tümevarım yapın. Kökteki adım, 1. maddeden gelen $M \Rightarrow M$ ve $N \Rightarrow N$ ile 4. kuraldır. Bir terimin içindeki adım, değişmeyen parça için 1. maddeyle birlikte 2. ya da 3. kuraldır. İkinci iddia için $\Rightarrow$ kuralları üzerinde tümevarım yapın. 4. kuralda tümevarım hipotezi $M \twoheadrightarrow_\beta M'$ ve $N \twoheadrightarrow_\beta N'$ verir, dolayısıyla $(\lambda x.M) N \twoheadrightarrow_\beta (\lambda x.M') N' \to_\beta M'[x := N']$ olur. Öbür kurallar benzerdir.
3. $M \Rightarrow M'$ kuralları üzerinde tümevarımla, 4. kural durumunda yerine koyma lemması (@thm:ulc-substitution-lemma) ile. Ayrıntıları @exr:ulc-triangle-proof alıştırması istiyor.
:::

::: lean lem:ulc-parallel
:::

Böylece $\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$ olur, plan da bunu ister.

## Tam açılım

Bir terimin paralel indirgenmiş terimlerinden biri özeldir: bütün redekslerini indirgeyen terim.

::: definition def:ulc-development (Tam açılım)
Bir $M$ teriminin $M^*$ ile gösterilen **tam açılım**ı (complete development), $M$ üzerinde özyinelemeyle tanımlanır:
$$ \begin{gathered} x^* = x, \qquad (\lambda x.M)^* = \lambda x.M^*, \\ ((\lambda x.M) N)^* = M^*[x := N^*], \\ (M N)^* = M^* N^* \text{ eğer } M \text{ bir } \lambda\text{-soyutlaması değilse}. \end{gathered} $$
:::

::: lean def:ulc-development
:::

4\. kuralla ve $M$ üzerinde tümevarımla $M \Rightarrow M^*$ olur. Paketteki `Develop` fonksiyonu, indisli terimler üzerinde dört maddeyi izler ve üçüncü madde için @alg:ulc-subst içindeki `Beta` fonksiyonunu kullanır.

```go file=examples/F7/ulc/develop.go region=develop
// Develop gives the complete development M* of m: it contracts every redex
// of m at once, from the inside out. x* = x, (λx.M)* = λx.M*,
// ((λx.M)N)* = M*[x := N*], and (MN)* = M* N* when M is not a λ.
func Develop(m *Term) *Term {
    switch m.Kind {
    case Lam:
        return &Term{Kind: Lam, Name: m.Name, Body: Develop(m.Body)}
    case App:
        if m.Fun.Kind == Lam {
            return Beta(Develop(m.Fun.Body), Develop(m.Arg))
        }
        return A(Develop(m.Fun), Develop(m.Arg))
    }
    return m
}

```

@fig:ulc-development, @sec:ulc-beta-eta içindeki $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ teriminin tam açılımını, içten dışa üç adımda gösteriyor. `ExampleDevelop`, $M^*$ terimini ve $M$'nin paralel indirgenmiş terimlerini yazdırır. Her birinin yanında, $M^*$ terimine tek paralel adımda ulaşıp ulaşmadığı sorusunun cevabı vardır:

```text
(λx.x((λy.y)x))((λz.z)w) * = ww redexes 3
  => (λx.x((λy.y)x))((λz.z)w) true
  => (λx.x((λy.y)x))w true
  => (λx.xx)((λz.z)w) true
  => (λx.xx)w true
  => (λz.z)w((λy.y)((λz.z)w)) true
  => w((λy.y)w) true
  => (λz.z)w((λz.z)w) true
  => ww true
```

Terimin üç redeksi vardır, dolayısıyla indirgenecek en çok $2^3 = 8$ redeks kümesi vardır. Burada sekiz küme sekiz farklı terim verir.

::: figure fig:ulc-development {fig=f7-ulc-development width=1.0}
$M = (\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ teriminin tam açılımı, içten dışa her seferinde bir redeks. Her okun üstündeki etiket, adımın indirgediği redekstir: önce fonksiyonun içindeki $(\lambda y.y)x$, sonra $(\lambda z.z)w$ argümanı, sonra kökteki redeks. Sonuç $M^* = w w$ olur.
:::

::: theorem thm:ulc-triangle (Üçgen özelliği)
$M \Rightarrow N$ ise $N \Rightarrow M^*$.
:::

::: proof
$M$'nin boyutu üzerinde tümevarımla.

1. $M$ bir değişkense $N = M = M^*$ olur.
2. $M = \lambda x.P$ ise $N = \lambda x.P'$ ve $P \Rightarrow P'$ olur, çünkü bir λ-soyutlaması için tek kural 2. kuraldır. Tümevarım hipotezi $P' \Rightarrow P^*$ verir ve 2. kural $N \Rightarrow \lambda x.P^* = M^*$ verir.
3. $M = P Q$ ise ve $P$ bir λ-soyutlaması değilse, 3. kurala göre $N = P' Q'$, $P \Rightarrow P'$ ve $Q \Rightarrow Q'$ olur. Tümevarım hipotezi ve 3. kural $N \Rightarrow P^* Q^* = M^*$ verir.
4. $M = (\lambda x.P) Q$ ise $M^* = P^*[x := Q^*]$ olur ve iki durum vardır. Son kural 3. kuralsa $N = (\lambda x.P') Q'$, $P \Rightarrow P'$ ve $Q \Rightarrow Q'$ olur. 4. kural ile $P' \Rightarrow P^*$ ve $Q' \Rightarrow Q^*$ tümevarım hipotezleri $N \Rightarrow P^*[x := Q^*]$ verir. Son kural 4. kuralsa $N = P'[x := Q']$, $P \Rightarrow P'$ ve $Q \Rightarrow Q'$ olur. @lem:ulc-parallel lemmasının 3. maddesi ve aynı tümevarım hipotezleri $N \Rightarrow P^*[x := Q^*]$ verir.
:::

::: lean thm:ulc-triangle
:::

@fig:ulc-triangle üçgeni çiziyor ve dört paralel indirgenmiş terimi olan bir terim üzerinde gösteriyor.

::: figure fig:ulc-triangle {fig=f7-ulc-triangle width=1.0}
Solda üçgen özelliği: $M \Rightarrow N$ ise $N \Rightarrow M^*$ olur, yani $M$'nin her paralel indirgenmiş terimi bir paralel adım daha atarak $M^*$ ile buluşur. Sağda $(\lambda x.x x)((\lambda y.y)z)$ teriminin dört paralel indirgenmiş terimi var. Hepsi tek paralel adımda $M^* = z z$ terimine ulaşır.
:::

Paketteki `TriangleCounterexample` fonksiyonu, serbest değişkenleri $\{ z \}$ içinde olan, kapalı terimler dahil, boyutu en çok $8$ olan bütün terimlerde üçgen özelliğini kontrol eder. `ExampleTriangleCounterexample` her $n$ boyutu için bu boyuttaki terim sayısını, şimdiye kadar kontrol edilen $M \Rightarrow N$ çiftlerinin sayısını ve bütün çiftlerin özelliği sağlayıp sağlamadığını yazdırır:

```text
1 1 1 true
2 2 3 true
3 4 7 true
4 12 21 true
5 38 72 true
6 127 254 true
7 464 973 true
8 1763 3949 true
```

## Church ve Rosser teoremi

::: theorem thm:ulc-church-rosser (Church ve Rosser)
$\to_\beta$ bağıntısı konfluenttir: $M \twoheadrightarrow_\beta N_1$ ve $M \twoheadrightarrow_\beta N_2$ ise $N_1 \twoheadrightarrow_\beta P$ ve $N_2 \twoheadrightarrow_\beta P$ olan bir $P$ terimi vardır.
:::

::: proof
$M \Rightarrow N_1$ ve $M \Rightarrow N_2$ ise @thm:ulc-triangle gereğince $N_1 \Rightarrow M^*$ ve $N_2 \Rightarrow M^*$ olur, yani $\Rightarrow$ elmas özelliğini taşır. @lem:ulc-parallel gereğince $\to_\beta \subseteq \Rightarrow \subseteq \twoheadrightarrow_\beta$ olur, dolayısıyla $\Rightarrow$ bağıntısının sıfır ya da daha fazla adımı $\to_\beta$ bağıntısının sıfır ya da daha fazla adımıyla aynıdır. @lem:ulc-tiling gereğince $\twoheadrightarrow_\beta$ elmas özelliğini taşır.
:::

::: lean thm:ulc-church-rosser
:::

Teoremin, cildin geri kalanında sürekli kullanılan sonuçları vardır.

::: proposition prop:ulc-unique-normal-form (Konfluentliğin sonuçları)
1. $M =_\beta N$ eşitliği ancak ve ancak $M$ ile $N$'nin ortak bir indirgenmiş terimi varsa sağlanır: bir $P$ için $M \twoheadrightarrow_\beta P$ ve $N \twoheadrightarrow_\beta P$.
2. Bir terimin en çok bir normal biçimi vardır.
3. İki farklı normal biçim β-eşit değildir. Özellikle $\lambda x.\lambda y.x \neq_\beta \lambda x.\lambda y.y$ olur, yani birbirine β-eşit olmayan terimler vardır.
:::

::: proof
1. Ortak bir indirgenmiş terim $M =_\beta P =_\beta N$ verir. Karşıtı için @exr:ulc-church-rosser-proof, “ortak bir indirgenmiş terimi olmak” bağıntısının bir [[equivalence-relation|denklik bağıntısı]] olduğunu gösterir. Geçişkenlik için @thm:ulc-church-rosser kullanılır. Bu bağıntı $\to_\beta$'yı içerir, dolayısıyla $=_\beta$'yı da içerir.
2. $N_1$ ve $N_2$, $M$'nin normal biçimleriyse, @thm:ulc-church-rosser gereğince ortak bir $P$ indirgenmiş terimleri vardır. Normal biçimdeki bir terimin adımı yoktur, bu yüzden $N_1 = P = N_2$ olur.
3. $N_1 =_\beta N_2$ ve ikisi de normal biçimdeyse, 1. madde ortak bir indirgenmiş terim verir ve 2. maddedeki gibi $N_1 = N_2$ olur. $\lambda x.\lambda y.x$ ve $\lambda x.\lambda y.y$ terimleri normal biçimdedir ve α-denk değildir.
:::

::: lean prop:ulc-unique-normal-form
:::

3\. madde, hesabın tutarlılığıdır: $M =_\beta N$ denklemleriyle ispatlanamayan denklemler de vardır. Church ve Rosser teoremlerini bu nedenle ispatladı [@churchrosser1936].

## η ile konfluentlik

Aynı sorular η ve βη için de ortaya çıkar. η için ispat kısadır, çünkü bir η-adımı hiçbir redeksi kopyalamaz ya da silmez.

::: proposition prop:ulc-eta-confluent (η konfluenttir)
$M \to_\eta N_1$ ve $M \to_\eta N_2$ ise $N_1 = N_2$ olur ya da $N_1 \to_\eta P$ ve $N_2 \to_\eta P$ olan bir $P$ vardır. Dolayısıyla $\to_\eta$ konfluenttir.
:::

::: proof
İlk iddia @exr:ulc-eta alıştırmasıdır. Bu iddia, “$M \to_\eta N$ ya da $M = N$” bağıntısının elmas özelliğini taşıdığını söyler. Bu bağıntının sıfır ya da daha fazla adımı $\to_\eta$ bağıntısının sıfır ya da daha fazla adımıyla aynıdır, bu yüzden @lem:ulc-tiling ikinci iddiayı verir.
:::

::: lean prop:ulc-eta-confluent
:::

$\to_{\beta\eta}$ bağıntısı da konfluenttir. İspat, $\twoheadrightarrow_\beta$ ile $\twoheadrightarrow_\eta$ bağıntılarının birbiriyle değişmeli olduğunu gösterir, sonra iki konfluent bağıntıyı birleştirir. Bkz. Barendregt [@barendregt1984, Bölüm 3]. Böylece bir terimin en çok bir βη-normal biçimi vardır ve $M =_{\beta\eta} N$ eşitliği ancak ve ancak bir $P$ için $M \twoheadrightarrow_{\beta\eta} P$ ve $N \twoheadrightarrow_{\beta\eta} P$ ise sağlanır.

::: check chk:ulc-confluence
1. $(\lambda x.y)((\lambda z.z)w)$ teriminin paralel indirgenmiş terimlerini sıralayın ve tam açılımını bulun.
2. $\to_\eta$ bağıntısının kendisi elmas özelliğini taşır mı? $\lambda x.f x$ terimine bakın.
3. @prop:ulc-unique-normal-form önermesinin 2. maddesi neden bir terimin tek bir normal biçimi olduğunu söylemez?
:::

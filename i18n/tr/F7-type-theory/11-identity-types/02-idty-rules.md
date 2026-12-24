---
title: "Özdeşlik tipi"
source: content/F7-type-theory/11-identity-types/02-idty-rules.md
source_hash: "be4faca2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Martin-Löf, özdeşlik tipine dört kural verdi: oluşum, giriş, eleme ve hesaplama kuralları [@martinlof1984]. Bunlar tek kurucusu olan bir tümevarımsal ailenin kurallarıdır ve elle yazılmıştır.

::: definition def:idty-identity (Özdeşlik tipi)
$\Gamma \vdash A : \mathrm{Type}$ olsun. Kuralları aşağıdaki gibi olan $\mathrm{Id}_A(a, b)$ tipine **özdeşlik tipi** (identity type) denir:
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A}{\Gamma \vdash \mathrm{Id}_A(a, b) : \mathrm{Type}}\ \mathrm{IdF} \qquad \dfrac{\Gamma \vdash a : A}{\Gamma \vdash \mathrm{refl}_a : \mathrm{Id}_A(a, a)}\ \mathrm{IdI} $$
$p : \mathrm{Id}_A(a, b)$ terimi, eşitliğin bir ispatıdır ya da $a$'dan $b$'ye bir yoldur. $\mathrm{refl}_a$ ise yansıma yoludur.
:::

::: lean def:idty-identity
:::

Eleme kuralı, bir yolun nasıl kullanılacağını söyler. Kuralın motifi, iki uç noktaya ve yola bağlı olabilen bir $C$ ailesidir.

::: definition def:idty-j (J eleyicisi)
$\Gamma, x : A, y : A, p : \mathrm{Id}_A(x, y) \vdash C : \mathrm{Type}$ olsun ve $\Gamma, x : A \vdash c : C[x, y, p := x, x, \mathrm{refl}_x]$ olsun. O zaman
$$ \dfrac{\Gamma \vdash a : A \quad \Gamma \vdash b : A \quad \Gamma \vdash q : \mathrm{Id}_A(a, b)}{\Gamma \vdash \mathrm{J}_C(c, a, b, q) : C[x, y, p := a, b, q]}\ \mathrm{IdE} $$
olur. Hesaplama kuralı $\mathrm{J}_C(c, a, a, \mathrm{refl}_a) \to c[x := a]$ biçimindedir. Tek bir sabit olarak,
$$ \begin{aligned} \mathrm{J} : {} & \Pi A{:}\mathrm{Type}.\,\Pi C{:}(\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Type}). \\ &(\Pi x{:}A.\,C\,x\,x\,\mathrm{refl}_x) \to \Pi x\,y{:}A.\,\Pi p{:}\mathrm{Id}_A(x, y).\,C\,x\,y\,p. \end{aligned} $$
:::

::: lean def:idty-j
:::

Bir ispat kuralı olarak okunduğunda J şunu söyler: bütün $x$, $y$ ve $x$'ten $y$'ye giden bütün $p$ yolları için $C\,x\,y\,p$ önermesini ispatlamak için, her $x$ için $C\,x\,x\,\mathrm{refl}_x$ önermesini ispatlamak yeter. Bu kurala **yol tümevarımı** (path induction) denir. Tek durumlu doğal sayı tümevarımı ilkesine benzer ve hesaplama kuralı onun ι-adımıdır. @fig:idty-j içindeki resim fikri gösterir: serbest bir uç noktası olan bir yol, sabit yol olana kadar kendi üzerinden geri çekilebilir ve özellik de onunla birlikte taşınır.

::: figure fig:idty-j {fig=f7-idty-j width=1.0}
Yol tümevarımı. Solda bir $x$ noktası ve serbest bir $y$ uç noktasına giden bir $p$ yolu var. İspatlanacak özellik $C\,x\,y\,p$'dir. Ortada uç nokta $p$ boyunca geri kayıyor ve yol da onunla birlikte kısalıyor. Sağda $y$, $x$'e ulaşmış ve $p$, $\mathrm{refl}_x$ olmuştur. Burada özellik, J'nin istediği $c\,x$ durumudur. İki uç noktası da sabit olan bir yol bu biçimde geri çekilemez.
:::

Resim, yol tümevarımının neyi vermediğini de söyler. $C\,x\,y\,p$ motifinde yolun iki uç noktası da değişir, en azından $y$ değişir. İki ucu da $a$'da sabit olan bir $p : \mathrm{Id}_A(a, a)$ ilmeği geri çekilemez, çünkü motifin $y$'yi $a$'da sabitlemesi gerekirdi. Bu yüzden J, her ilmeğin $\mathrm{refl}_a$'ya eşit olduğunu ispatlamaz. Kısım 11.4 bunu kesinleştirir.

Kuralın, bir uç noktası sabit olan ikinci bir biçimi vardır. $a : A$ sabitlensin ve motif $C : \Pi y{:}A.\,\mathrm{Id}_A(a, y) \to \mathrm{Type}$ olsun. Tabanlı yol tümevarımı, $c : C\,a\,\mathrm{refl}_a$ terimi verildiğinde, bütün $y$ ve $p : \mathrm{Id}_A(a, y)$ için bir $C\,y\,p$ terimi verir ve hesaplama kuralı aynıdır. Bu, @def:indt-recursor anlamında, `inductive Id (α : Type) (x : α) : α → Type | refl : Id α x x` tümevarımsal ailesinin özyineleyicisidir. Burada $a$ bir parametre, $y$ ise bir indistir. Tabansız J, tabanlı biçimden hemen çıkar: $x$ noktasında motif olarak $C\,x$'i alın. Öbür yön de geçerlidir ve @rem:idty-based, daha büyük bir evren kullanan kısa bir ispat verir.

::: remark rem:idty-based (J'den tabanlı biçim)
$D\,x\,y\,p$, $\Pi C{:}(\Pi z{:}A.\,\mathrm{Id}_A(x, z) \to \mathrm{Type}).\,C\,x\,\mathrm{refl}_x \to C\,y\,p$ tipi olsun ve $d\,x = \lambda C\,c.\,c$, $D\,x\,x\,\mathrm{refl}_x$ tipinde bir terim olsun. O zaman $\mathrm{J}_D(d, a, b, q)$ ifadesinin $C$ ve $c$'ye uygulanması, tabanlı yol tümevarımının istediği terimdir ve J'nin hesaplama kuralı onun hesaplama kuralını verir. $D$ ailesi $\mathrm{Type}$'a giden bütün $C$ aileleri üzerinde niceleme yaptığı için $D$, $\mathrm{Type}\,1$ içinde yaşar ve J'nin $\mathrm{Type}\,1$'e eleme yapması gerekir. HoTT kitabı bu ispatı Kısım 1.12'de verir [@hottbook2013].
:::

Lean'in `Eq.rec` terimi tabanlı biçimdir ve motifi herhangi bir $\mathrm{Sort}\,u$ içine gidebilir. `Eq`, `Prop` içinde yaşadığından, `Type` içine giden bir motif `Prop`'tan büyük eleme demektir. Lean buna `Eq` için izin verir, çünkü `Eq`'in parametreleri dışında argümanı olmayan tek bir kurucusu vardır. Bu kuralı Bölüm 10 inceler. Böylece Lean'de J, tabanlı biçimiyle vardır ve hesaplama kuralı `Eq.rec c (Eq.refl a) ≡ c`, bir ι-adımıdır.

## Çekirdekte J

Bölüm 9'daki çekirdek, yukarıdaki `Id` bildirimini zaten kabul eder. Özyineleyicisi `Id.rec.{1}`, `Type` içine giden motifli tabanlı yol tümevarımıdır ve bu bölümdeki yollar üzerindeki bütün işlemler onun üstüne kurulan tanımlardır.

::: algorithm alg:idty-j (Çekirdekte özdeşlik tipi ve J) {lean="none: the kernel of Chapter 9 has no inductive declarations, so Id and its recursor cannot be checked by it"}
Girdi: `Nat` ve `Bool` içeren @alg:cic-kernel ortamı. Çıktı: `Id`, özyineleyicisi ve `J` tanımı eklenmiş ortam; her biri denetlenmiştir.

1. `Id` bildirimini ekleyin. Çekirdek @def:cic-inductive içindeki beş koşulu denetler ve tip oluşturucuyu, `Id.refl` kurucusunu ve `Id.rec.{u}` özyineleyicisini oluşturur.
2. $\mathrm{J}\,\alpha\,C\,c\,x\,y\,p$ ifadesini $\mathrm{Id.rec}.\{1\}\,\alpha\,x\,(\lambda z\,q.\,C\,x\,z\,q)\,(c\,x)\,y\,p$ olarak tanımlayın ve bu gövdeyi @def:idty-j içindeki tipe karşı denetleyin.
3. Yol tümevarımıyla yapılan sonraki her tanım için, gövdesini tipine karşı aynı biçimde denetleyin.
:::

`idty -env` komutu algoritmayı çalıştırır. Çıktısı önce `Nat` ve `Bool`'u, sonra çekirdeğin gösteriminde şu satırları, sonra da sonraki `sym`, `trans`, `ap` ve `transport` tanımlarını listeler:

```text
inductive Id : Π(α : Type). α → α → Type
  constructor Id.refl : Π(α : Type). Π(x : α). Id α x x
  recursor Id.rec.{1} : Π(α : Type). Π(x : α). Π(motive : Π(a : α). Id α x a → Type). motive x (Id.refl α x) → Π(a : α). Π(t : Id α x a). motive a t
def J : Π(α : Type). Π(C : Π(x : α). Π(y : α). Id α x y → Type). (Π(x : α). C x x (Id.refl α x)) → Π(x : α). Π(y : α). Π(p : Id α x y). C x y p
```

Özyineleyici tabanlı biçimdir: `x` bir parametre, `a` uç noktası ise motifin bir indisidir. Adım 2'deki `J` denetimi bir çevrim ister: `c x` teriminin tipi `C x x (Id.refl α x)`'tir ve küçük öncülün tipi `(λz q. C x z q) x (Id.refl α x)` olmalıdır. İki β-adımı bunu aynı terime çevirir. Hesaplama kuralı, çekirdeğin bir ι-adımıdır. `idty -whnf` komutu bunu `transport Nat (λ(_ : Nat). Bool) 2 2 (Id.refl Nat 2) Bool.true` kapalı teriminde gösterir, zayıf baş normal biçimini ve adımları yazdırır:

```text
Bool.true
δ transport, β, β, β, β, β, β, ι Id.rec
```

Buradaki `transport`, bir sonraki kısımdaki @def:idty-transport tanımıdır. Bir δ-adımı onu açar, altı β-adımı gövdeye altı argümanını verir ve `Id.rec`'in bir ι-adımı `Id.refl` kurucusuyla karşılaşır.

::: check chk:idty-rules
1. $\Pi x\,y{:}A.\,\mathrm{Id}_A(x, y) \to \mathrm{Id}_A(y, x)$ önermesini ispatlayan J motifi $C$'yi yazın.
2. `Id` bildirimi çekirdekte neden `Eq` gibi `Prop` içinde değil de `Type` içinde yaşar?
:::

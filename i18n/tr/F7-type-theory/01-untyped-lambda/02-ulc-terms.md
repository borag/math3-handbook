---
title: Saf λ-terimleri
source: content/F7-type-theory/01-untyped-lambda/02-ulc-terms.md
source_hash: "9b39bc45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda terimleri tanımlıyoruz, onları ağaç olarak çiziyoruz ve serbest ve bağlı değişkenlerini tanımlıyoruz. Kısım, yalnızca bağlı değişkenlerinin adları farklı olan iki terimi eşit sayan anlaşmayla biter.

## Terimler ve ağaçlar

::: definition def:ulc-term (Saf λ-terimi)
Sonsuz bir değişken kümesi seçin: $x, y, z, x', y', \dots$. Şu kurallarla tanımlanan terimlere **saf λ-terimleri** (pure λ-term) denir:

1. her $x$ değişkeni bir saf λ-terimidir;
2. $M$ ve $N$ saf λ-terimleriyse $(M N)$ uygulaması da bir saf λ-terimidir;
3. $x$ bir değişken ve $M$ bir saf λ-terimiyse $(\lambda x.M)$ soyutlaması da bir saf λ-terimidir.

Başka saf λ-terimi yoktur. Bu bölümde “terim”, saf λ-terimi demektir.
:::

::: lean def:ulc-term
:::

Parantezler üç anlaşmayla atlanır. Dıştaki parantezler yazılmaz. Uygulama soldan gruplanır, yani $M N P$ ifadesi $((M N) P)$ demektir. Bir $\lambda$'nın gövdesi sağa doğru gidebildiği kadar gider, yani $\lambda x.M N$ ifadesi $\lambda x.(M N)$ demektir, $(\lambda x.M) N$ değil. Ayrıca $\lambda x.\lambda y.M$ yerine $\lambda x y.M$ yazarız. Örneğin $\lambda x.x(\lambda y.yx)z$ ifadesi $(\lambda x.((x (\lambda y.(y x))) z))$ demektir.

Bir terim bir ağaçtır. Bir değişken bir yapraktır. Bir uygulama iki çocuklu bir düğümdür: solda fonksiyon, sağda argüman bulunur. $\lambda x.M$ soyutlaması ise tek çocuklu bir düğümdür ve çocuğu $M$ gövdesidir. @fig:ulc-tree, $\lambda x.x(\lambda y.yx)z$ teriminin ağacını çiziyor. Terimler kurallarla kurulduğu için, bütün terimler hakkındaki önermeleri bu kurallar üzerinde tümevarımla ispatlarız ve terimler üzerindeki fonksiyonları bu kurallar üzerinde özyinelemeyle tanımlarız ([[recursive-definition|özyinelemeli tanımlar]]). Bir terimin boyutu, ağacındaki düğüm sayısıdır. Bir değişkenin boyutu $1$'dir, $M N$ teriminin boyutu $1$ artı $M$ ile $N$'nin boyutlarıdır, $\lambda x.M$ teriminin boyutu da $1$ artı $M$'nin boyutudur. @fig:ulc-tree içindeki terimin boyutu $9$'dur.

::: figure fig:ulc-tree {fig=f7-ulc-tree width=0.8}
$\lambda x.x(\lambda y.yx)z$ teriminin ağacı. Bir @ uygulama düğümünün solunda fonksiyon, sağında argüman vardır. Kesikli bir yay, bir değişkenin her bağlı bulunuşunu onu bağlayan $\lambda$'ya, yani üstündeki aynı adlı en yakın $\lambda$'ya bağlar. İkinci renkle gösterilen $z$ değişkeni serbesttir.
:::

## Serbest ve bağlı değişkenler

Bir terimdeki $x$ bulunuşu, ağaçta üstünde yer alan bir $\lambda x$'in gövdesindeyse bağlıdır, değilse serbesttir. Onu bağlayan $\lambda x$, üstündeki en yakın olandır. Bu, yeni bir bağlayıcı için F1'deki [[bound-variable|bağlı değişken]] ile F2'deki [[free-occurrence|serbest bulunuş]]tur.

::: definition def:ulc-free-variables (Serbest değişkenler)
Bir $M$ teriminin serbest değişkenlerinin $\operatorname{FV}(M)$ kümesi, $M$ üzerinde özyinelemeyle tanımlanır:
$$ \operatorname{FV}(x) = \{ x \}, \qquad \operatorname{FV}(M N) = \operatorname{FV}(M) \cup \operatorname{FV}(N), \qquad \operatorname{FV}(\lambda x.M) = \operatorname{FV}(M) \setminus \{ x \}. $$
$\operatorname{FV}(M) = \varnothing$ ise $M$ terimi kapalıdır.
:::

::: lean def:ulc-free-variables
:::

@fig:ulc-tree içindeki terim için $\operatorname{FV}(\lambda y.yx) = \{ x \}$ ve $\operatorname{FV}(\lambda x.x(\lambda y.yx)z) = \{ z \}$ olur. Bir değişken aynı terimde hem serbest hem bağlı bulunabilir: $x(\lambda x.x)$ teriminde ilk $x$ serbest, ikinci $x$ bağlıdır.

## Bağlı değişkenleri yeniden adlandırmak

$\lambda x.x$ ve $\lambda y.y$ terimleri farklı ağaçlardır ama ikisi de birim fonksiyonu gösterir, tıpkı $\int_0^1 t^2 \, dt$ ve $\int_0^1 s^2 \, ds$ ifadelerinin aynı sayı olması gibi. Yeni ad gövdede bulunmuyorsa, bağlı bir değişkeni yeniden adlandırmak güvenlidir. $M$ teriminde $x$'in her serbest bulunuşu $y$ ile değiştirilmiş hâlini $M\{y/x\}$ diye yazarız. Bu, bir değişkenin bir başkasıyla yalın biçimde değiştirilmesidir ve yeniden adlandırma içermez.

::: definition def:ulc-alpha (α-denkliği)
$M =_\alpha N$ bağıntısı, $M$'nin boyutu üzerinde özyinelemeyle tanımlanır:

1. her $x$ değişkeni için $x =_\alpha x$;
2. $M =_\alpha M'$ ve $N =_\alpha N'$ ise $M N =_\alpha M' N'$;
3. $M$ ve $N$'nin hiçbirinde bulunmayan bir $z$ değişkeni için $M\{z/x\} =_\alpha N\{z/y\}$ ise $\lambda x.M =_\alpha \lambda y.N$.

$M =_\alpha N$ olan iki terim α-denktir.
:::

::: lean def:ulc-alpha
:::

3\. madde, iki bağlı değişken de yeni bir $z$ değişkeniyle yeniden adlandırıldıktan sonra gövdeleri karşılaştırır. Yeniden adlandırılmış gövdeler soyutlamalardan küçüktür, bu yüzden özyineleme sona erer. Böylece $\lambda x.x =_\alpha \lambda y.y$ ve $\lambda x.\lambda y.x y =_\alpha \lambda y.\lambda x.y x$ olur: önce $z$'ye, sonra $w$'ye yeniden adlandırın, iki taraf da $z w$ olur. Ama $\lambda x.x y \neq_\alpha \lambda y.y y$, çünkü yeniden adlandırılmış gövdeler $z y$ ve $z z$ farklıdır. 3. maddede $z$'nin seçimi önemli değildir: gövdeler bir yeni değişken için aynıysa, iki terimin hiçbirinde bulunmayan her değişken için de aynıdır. Bunu boyut üzerinde tümevarımla görürüz.

::: proposition prop:ulc-alpha (α-denkliğinin özellikleri)
1. $=_\alpha$ bağıntısı bir [[equivalence-relation|denklik bağıntısı]]dır.
2. $M =_\alpha N$ ise $\operatorname{FV}(M) = \operatorname{FV}(N)$.
3. Her $M$ terimi ve her sonlu $X$ değişken kümesi için, bütün bağlı değişkenleri birbirinden ve $X$'in değişkenlerinden farklı olan bir $N =_\alpha M$ terimi vardır.
:::

::: proof
1. 1'den 3'e kadar olan maddeler simetrik olduğu için yansıma ve simetri, boyut üzerinde tümevarımla çıkar. Geçişkenlik için $M =_\alpha N$ ve $N =_\alpha P$ olsun ve $M$'nin boyutu üzerinde tümevarım yapın. 3. maddede, üç terimin hiçbirinde bulunmayan bir $z$ değişkeni seçin. Seçim önemli olmadığı için bu değişken iki çift için de yeter ve tümevarım hipotezi yeniden adlandırılmış gövdeleri birleştirir.
2. $M$'nin boyutu üzerinde tümevarımla. 3. maddede $z$, $M$'de bulunmadığı için $\operatorname{FV}(\lambda x.M) = \operatorname{FV}(M\{z/x\}) \setminus \{ z \}$ olur ve aynısı $\lambda y.N$ için de geçerlidir. Tümevarım hipotezi $\operatorname{FV}(M\{z/x\}) = \operatorname{FV}(N\{z/y\})$ eşitliğini verir.
3. Önce şunu gösterelim: $A =_\alpha B$ ise ve bir $v$ değişkeni ne $A$'da ne $B$'de bulunuyorsa, her $u$ değişkeni için $A\{v/u\} =_\alpha B\{v/u\}$ olur. Bunu $A$'nın boyutu üzerinde tümevarımla gösteririz ve 3. maddede $u$ ile $v$'den farklı yeni bir değişken alırız. Şimdi $M$'nin boyutu üzerinde tümevarım yapın. Bir değişkenin bağlı değişkeni yoktur. $M = P Q$ ise tümevarım hipotezi $X$ kümesi için bir $P' =_\alpha P$ verir. Sonra $X$'e $P'$'nin değişkenleri eklenerek elde edilen küme için bir $Q' =_\alpha Q$ verir ve 2. madde $P' Q' =_\alpha P Q$ sonucunu verir. $M = \lambda x.P$ ise ne $M$'de ne $X$'te bulunan bir $z$ değişkeni alın. Değişkenler kümesi sonsuz olduğu için böyle bir değişken vardır. $P\{z/x\}$ teriminin boyutu $P$'nin boyutuna eşittir, bu yüzden tümevarım hipotezi, bağlı değişkenleri birbirinden ve $X \cup \{ z \}$'den farklı olan bir $P' =_\alpha P\{z/x\}$ verir. O zaman 3. maddeye göre $\lambda z.P' =_\alpha \lambda x.P$ olur: iki terimin hiçbirinde bulunmayan bir $w$ değişkeni için, bu maddenin başındaki olgu $P'\{w/z\} =_\alpha P\{z/x\}\{w/z\} = P\{w/x\}$ sonucunu verir.
:::

::: lean prop:ulc-alpha
:::

Bundan sonra α-denk terimleri eşit sayarız ve $M =_\alpha N$ yerine $M = N$ yazarız. @prop:ulc-alpha önermesinin 3. maddesiyle birlikte Barendregt'in anlaşmasını da izleriz [@barendregt1984, Kısım 2.1]. Sonlu sayıda terim içeren bir ispatta ya da tanımda, bu terimlerin bağlı değişkenleri birbirinden ve serbest değişkenlerinden farklı seçilir. Aşağıdaki her tanım, α-denk terimler üzerinde α-denk sonuçlar verir, bu yüzden anlaşma güvenlidir. @sec:ulc-de-bruijn bunu, α-denk terimlerin aynı olduğu bir gösterimle kesinleştirir.

Lean bağlı adları aynı biçimde ele alır. Terimleri, bağlı değişkenlerin adlarını yalnızca yazdırma için ipucu olarak tutar (@sec:ulc-de-bruijn). Bu yüzden bağlı adları farklı olan iki fonksiyon aynı terimdir ve `rfl` onların eşit olduğunu ispatlar.

```lean
example : (fun x : Nat => x) = (fun y : Nat => y) := rfl
example : (fun (f : Nat → Nat) (x : Nat) => f x) = (fun (g : Nat → Nat) (y : Nat) => g y) := rfl
```

Lean iki satırı da hiçbir mesaj vermeden kabul eder.

::: check chk:ulc-terms
1. $\lambda x y.x y x$ teriminin bütün parantezlerini koyun ve boyutunu söyleyin.
2. $\operatorname{FV}(\lambda x.x y(\lambda y.y z))$ kümesini bulun.
3. $\lambda x.x y$ ve $\lambda y.y x$ α-denk midir? $\lambda x.\lambda y.y$ ve $\lambda y.\lambda y.y$ α-denk midir?
:::

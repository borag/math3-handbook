---
title: "Monadlar ve komonadlar"
source: content/F6-category-theory/08-monads/02-mnd-definition.md
source_hash: "4700e9b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, herhangi bir kategori üzerinde monadı ve onun duali olan komonadı tanımlar. Bir kısmi sıralı küme üzerinde bir monad, bir kapanış operatörüdür. Her eşleniklik bir monad verir ve serbest monoid eşlenikliği liste monadını verir.

## Tanım

::: definition def:mnd-monad (Monad)
$\mathcal{C}$ bir kategori olsun. $\mathcal{C}$ üzerinde bir **monad**, bir $T \colon \mathcal{C} \to \mathcal{C}$ funktörü ile iki doğal dönüşümden, $\eta \colon 1_{\mathcal{C}} \Rightarrow T$ ve $\mu \colon T \circ T \Rightarrow T$'den oluşan ve her $X$ nesnesi için şu eşitlikleri sağlayan bir $(T, \eta, \mu)$ üçlüsüdür:
$$ \mu_X \circ T(\mu_X) = \mu_X \circ \mu_{T(X)} , \qquad \mu_X \circ \eta_{T(X)} = 1_{T(X)} = \mu_X \circ T(\eta_X) . $$
$\eta$ dönüşümü birim, $\mu$ ise çarpmadır. Birinci eşitlik birleşme yasası, öbür ikisi birim yasalarıdır.
:::

::: lean def:mnd-monad
:::

Bir monad, iki [[natural-transformation|doğal dönüşümü]] olan bir $T$ [[functor|funktörüdür]] ve yasalar, $T(T(T(X)))$'ten ve $T(X)$'ten çıkan morfizmaları karşılaştırır. @fig:mnd-laws içindeki resim yasaları listeler için izler.

::: figure fig:mnd-laws {fig=f6-mnd-laws width=0.95}
Bir monadın birim yasaları ve birleşme yasası, $X = \{a, b\}$ üzerindeki liste monadı için izlenmiştir. Solda: $[a, b]$ listesi üzerinde $\mu \circ \eta_T = 1 = \mu \circ T(\eta)$ birim yasaları. $\eta_T$ birimi bütün listeyi sarar, $T(\eta)$ her harfi sarar ve $\mu$ ikisini de yeniden $[a, b]$'ye düzleştirir. Sağda: liste listelerinden oluşan bir liste üzerinde $\mu \circ T(\mu) = \mu \circ \mu_T$ birleşme yasası. $T(\mu)$ her üyeyi düzleştirir, $\mu_T$ dış düzeyi düzleştirir ve iki yol da $[a, b, a, b]$ verir. Program, birim yasalarını uzunluğu en çok $3$ olan $15$ liste üzerinde, birleşme yasasını da her düzeyde en çok $2$ üyesi olan liste listelerinden oluşan $3307$ liste üzerinde kontrol eder.
:::

Üç örnek verelim.

1. @sec:mnd-examples kısmındaki liste, belki, kuvvet kümesi ve etki monadları $\mathsf{Set}$ üzerinde monadlardır.
2. $\eta = 1$ ve $\mu = 1$ ile birim funktör, herhangi bir kategori üzerinde birim monaddır.
3. $M$, birimi $e$ olan bir [[monoid|monoid]] olsun. O zaman $\eta_X(x) = (e, x)$ ve $\mu_X(m, (n, x)) = (mn, x)$ ile $T(X) = M \times X$, $\mathsf{Set}$ üzerinde bir monaddır. Monadın yasaları $M$'nin yasalarıdır. Bir $M = G$ grubu için bu, etki monadıdır.

`monad` paketi, sonlu kümeler üzerindeki bir monadı tablolarla saklar. $n$ elemanlı bir küme $\{0, \dots, n - 1\}$'dir ve pakette $T(X)$'in eleman sayısı, $\eta_X$ ile $\mu_X$'in tabloları ve her $f$ fonksiyonu için $T(f)$'nin tablosu vardır. @alg:mnd-laws üç yasayı kontrol eder.

::: algorithm alg:mnd-laws (Sonlu bir küme üzerinde monad yasaları)
1. $t = |T(X)|$ olsun ve $\eta_X$, $\mu_X$, $\eta_{T(X)}$, $T(\eta_X)$, $\mu_{T(X)}$ ve $T(\mu_X)$ tablolarını hesaplayın
2. $T(X)$'in $t$ elemanı üzerinde $\mu_X \circ \eta_{T(X)} \ne 1$ ise durun: sol birim yasası bozulur
3. $\mu_X \circ T(\eta_X) \ne 1$ ise durun: sağ birim yasası bozulur
4. $T(T(T(X)))$ üzerinde $\mu_X \circ T(\mu_X) \ne \mu_X \circ \mu_{T(X)}$ ise durun: birleşme yasası bozulur
5. doğru döndürün
:::

::: lean alg:mnd-laws
:::

Adım 2 ve 3, $O(t)$ adım, adım 4 ise $O(|T(T(T(X)))|)$ adım alır. $2$ nokta üzerindeki kuvvet kümesi monadı için $t = 4$ ve $|T(T(T(X)))| = 2^{16}$ olur. `CheckLaws` fonksiyonu, küçük kümeler arasındaki bütün fonksiyonlar üzerinde doğallığı da kontrol eder. Üç yasa şunlardır.

```go file=examples/F6/monad/monad.go region=laws
t := T.Size(n)
mu, eta := T.Mult(n), T.Unit(n)
if !equal(then(T.Unit(t), mu), identity(t)) { // μ ∘ η_T = 1
    return fmt.Errorf("monad: the left unit law fails on %d points", n)
}
if !equal(then(T.Map(eta, t), mu), identity(t)) { // μ ∘ T(η) = 1
    return fmt.Errorf("monad: the right unit law fails on %d points", n)
}
left := then(T.Map(mu, t), mu) // μ ∘ T(μ) on T(T(T(X)))
right := then(T.Mult(t), mu)   // μ ∘ μ_T on T(T(T(X)))
if !equal(left, right) {
    return fmt.Errorf("monad: the associative law fails on %d points", n)
}
```

## Komonadlar

Okları ters çevirelim. $\mathcal{C}$ üzerinde bir **komonad** (comonad), bir $T \colon \mathcal{C} \to \mathcal{C}$ funktörü ile $\varepsilon \colon T \Rightarrow 1_{\mathcal{C}}$ ve $\delta \colon T \Rightarrow T \circ T$ doğal dönüşümlerinden oluşan ve şu eşitlikleri sağlayan bir $(T, \varepsilon, \delta)$ üçlüsüdür:
$$ T(\delta_X) \circ \delta_X = \delta_{T(X)} \circ \delta_X , \qquad \varepsilon_{T(X)} \circ \delta_X = 1_{T(X)} = T(\varepsilon_X) \circ \delta_X . $$
$\mathcal{C}$ üzerinde bir komonad, $\mathcal{C}^{\mathrm{op}}$ karşıt kategorisi üzerinde bir monaddır. Üç örnek verelim.

1. $X$ üzerindeki bir topolojinin iç operatörü, $X$'in alt kümelerinin kısmi sıralı kümesi üzerinde bir komonaddır, çünkü $\mathrm{int}(A) \subseteq A$ ve $\mathrm{int}(A) \subseteq \mathrm{int}(\mathrm{int}(A))$ olur.
2. $\mathsf{Top}$ üzerinde $T(X)$, ayrık topolojiyle donatılmış $X$ kümesi olsun. $T(X) \to X$ birim fonksiyonu süreklidir ve bu $\varepsilon_X$'tir. $\delta_X$ dönüşümü $T(X)$'in birim fonksiyonudur.
3. $\mathsf{Set}$ üzerinde bir $A$ kümesini sabitleyelim. O zaman $\varepsilon_X(x, a) = x$ ve $\delta_X(x, a) = ((x, a), a)$ ile $T(X) = X \times A$ bir komonaddır. Bir $T(X) \to Y$ fonksiyonu, $A$'dan bir değer okuyabilen bir $X \to Y$ fonksiyonudur.

## Bir kısmi sıralı küme üzerindeki monadlar

Bir $P$ kısmi sıralı kümesi, $x \le y$ olduğunda bir $x \to y$ morfizması olan bir kategoridir (@def:cat-preorder). $P$ üzerinde bir kapanış operatörünün, $x \le c(x)$ ve $c(c(x)) = c(x)$ koşullarını sağlayan monoton bir $c$ fonksiyonu olduğunu hatırlayalım.

::: proposition prop:mnd-closure-operator (Kısmi sıralı kümeler üzerindeki monadlar kapanış operatörleridir)
$P$ bir kısmi sıralı küme olsun. $P$ üzerinde bir monad, her $x$ için $x \le c(x)$ ve $c(c(x)) \le c(x)$ koşullarını sağlayan monoton bir $c \colon P \to P$ fonksiyonuyla aynı şeydir. Böyle bir fonksiyon $c(c(x)) = c(x)$ eşitliğini sağlar, yani bir kapanış operatörüdür.
:::

::: proof
Bir $c \colon P \to P$ funktörü, nesneler üzerinde $x \le y$'yi $c(x) \le c(y)$'ye gönderen bir fonksiyondur, çünkü her hom-kümesinin en çok bir elemanı vardır. Bir $1 \Rightarrow c$ doğal dönüşümü, $x \to c(x)$ morfizmalarının bir ailesidir, dolayısıyla ancak ve ancak her $x$ için $x \le c(x)$ ise vardır ve o zaman tektir. Doğallık kareleri değişmelidir, çünkü uçları aynı olan iki morfizma eşittir. Aynı biçimde, bir $c \circ c \Rightarrow c$ doğal dönüşümü ancak ve ancak her $x$ için $c(c(x)) \le c(x)$ ise vardır. Üç yasa, uçları aynı olan morfizmalar arasındaki eşitliklerdir, bu yüzden geçerlidir. Son olarak, $x \le c(x)$ koşulunu $c(x)$ elemanına uygulayınca $c(x) \le c(c(x))$ bulunur, bu yüzden $c(c(x)) = c(x)$ olur.
:::

::: lean prop:mnd-closure-operator
:::

Üç örnek verelim.

1. $X$ bir topolojik uzay olsun. $(\mathcal{P}(X), \subseteq)$ kısmi sıralı kümesi üzerinde $A \mapsto \overline{A}$ kapanışı, $A \subseteq \overline{A}$ ve $\overline{\overline{A}} = \overline{A}$ koşullarını sağlar. Sonlu birleşimleri korur, dolayısıyla monotondur (@thm:tsp-closure-axioms). Demek ki her Kuratowski [[kuratowski-closure-operator|kapanış operatörü]] $\mathcal{P}(X)$ üzerinde bir monaddır. @fig:mnd-closure içindeki resim, $3$ nokta üzerinde bir tanesini gösterir.
2. $G$ bir grup olsun. Bir $A$ alt kümesini, onun ürettiği $\langle A \rangle$ alt grubuna gönderen fonksiyon, $(\mathcal{P}(G), \subseteq)$ üzerinde bir monaddır. Bu, alt kümeler ile alt gruplar arasındaki [[galois-connection|Galois bağlantısının]] kapanış operatörüdür (@prop:adj-galois-closure).
3. $(\mathbb{R}, \le)$ kısmi sıralı kümesi üzerinde $x \mapsto \lceil x \rceil$ tavan fonksiyonu bir monaddır, çünkü $x \le \lceil x \rceil$ ve $\lceil \lceil x \rceil \rceil = \lceil x \rceil$ olur.

::: figure fig:mnd-closure {fig=f6-mnd-closure width=0.85}
$3$ nokta üzerindeki bir topolojinin kapanışı, $8$ alt kümenin kısmi sıralı kümesi üzerinde bir monad olarak. $X = \{a, b, c\}$ uzayının açık kümeleri $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ ve $X$'tir, dolayısıyla kapalı kümeleri $X$, $\{b, c\}$, $\{a, c\}$, $\{c\}$ ve $\varnothing$'dir. Alt kümelerin kısmi sıralı kümesi Hasse diyagramıyla çizilmiştir, kapalı kümeler renklidir ve kapalı olmayan $3$ kümenin her birinden kapanışına kesikli bir ok gider. Birim $A \subseteq \mathrm{cl}(A)$, çarpma ise $\mathrm{cl}(\mathrm{cl}(A)) \subseteq \mathrm{cl}(A)$'dır. Program, $\mathrm{cl}$'nin monoton olduğunu ve bu iki özelliği taşıdığını, cebirlerin, yani $\mathrm{cl}(A) \subseteq A$ olan $A$ kümelerinin, $5$ kapalı küme olduğunu kontrol eder.
:::

## Eşlenikliklerden monadlar

$F \dashv G$, $F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{C}$ olan bir [[adjunction|eşleniklik]] olsun. [[adjunction-unit|Birimi]] $\eta \colon 1 \Rightarrow G F$, [[adjunction-counit|kobirimi]] $\varepsilon \colon F G \Rightarrow 1$'dir. Bunlar $\varepsilon_{F(X)} \circ F(\eta_X) = 1$ ve $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ [[triangle-identities|üçgen özdeşliklerini]] sağlar (@thm:adj-unit-counit).

::: theorem thm:mnd-from-adjunction (Bir eşlenikliğin monadı)
$F \dashv G$, birimi $\eta$ ve kobirimi $\varepsilon$ olan bir eşleniklik olsun; burada $F \colon \mathcal{C} \to \mathcal{D}$. O zaman $T = G F$, $\eta$ birimi ve $\mu_X = G(\varepsilon_{F(X)})$ çarpmasıyla $\mathcal{C}$ üzerinde bir monaddır. Dual olarak $F G$, $\varepsilon$ kobirimi ve $\delta_Y = F(\eta_{G(Y)})$ ile $\mathcal{D}$ üzerinde bir komonaddır.
:::

::: proof
$\mu_X = G(\varepsilon_{F(X)})$ ailesi $X$'te doğaldır. $f \colon X \to X'$ için $\varepsilon$'nun $F(f)$ morfizmasındaki doğallığı $\varepsilon_{F(X')} \circ F G F(f) = F(f) \circ \varepsilon_{F(X)}$ verir. $G$ uygulanınca $\mu_{X'} \circ T(T(f)) = T(f) \circ \mu_X$ bulunur.

Sol birim yasası, $Y = F(X)$ için ikinci üçgen özdeşliğidir:
$$ \mu_X \circ \eta_{T(X)} = G(\varepsilon_{F(X)}) \circ \eta_{G(F(X))} = 1_{G(F(X))} . $$
Sağ birim yasası, birinci üçgen özdeşliğine $G$ uygulanınca elde edilir:
$$ \mu_X \circ T(\eta_X) = G(\varepsilon_{F(X)}) \circ G(F(\eta_X)) = G(\varepsilon_{F(X)} \circ F(\eta_X)) = 1 . $$
Birleşme yasası için $\varepsilon$'nun doğallığını $\varepsilon_{F(X)} \colon F G F(X) \to F(X)$ morfizmasına uygulayalım. Bu, $\varepsilon_{F(X)} \circ F G(\varepsilon_{F(X)}) = \varepsilon_{F(X)} \circ \varepsilon_{F G F(X)}$ verir. $G$ uygulanınca şu bulunur:
$$ \mu_X \circ T(\mu_X) = G(\varepsilon_{F(X)}) \circ G(\varepsilon_{F G F(X)}) = \mu_X \circ \mu_{T(X)} . $$
Komonad kısmı, $\eta$ ile $\varepsilon$'nun rolleri değiştirilmiş aynı ispattır ve @exr:mnd-from-adjunction alıştırmasında yazılır.
:::

::: lean thm:mnd-from-adjunction
:::

Üç örnek verelim.

1. *Listeler.* $F \colon \mathsf{Set} \to \mathsf{Mon}$ funktörü $S$'yi $S^\ast$ serbest monoidine göndersin ve $G$ yapıyı unutsun. O zaman $G F(S) = S^\ast$ ve $\eta_S(s) = [s]$ olur. $\varepsilon_M$ kobirimi, bir $M$ monoidinin elemanlarından oluşan bir listenin çarpımını hesaplar. $M = S^\ast$ için bir liste listesini art arda yazarak birleştirir, yani $\mu_S$ düzleştirir. Bu, liste monadıdır.
2. *Belki.* $F$, bir $X$ kümesini $(X + 1, \ast)$ noktalı kümesine göndersin ve $G$ taban noktasını unutsun. Noktalı kümeler arasında bir $X + 1 \to Y$ fonksiyonu, bir $X \to Y$ fonksiyonudur, çünkü $\ast$ taban noktasına gitmek zorundadır. $\varepsilon_{(Y, y_0)} \colon G(Y) + 1 \to Y$ kobirimi $Y$ üzerinde birim fonksiyondur ve $\ast$'ı $y_0$'a gönderir. $F(X)$'te iki yeni noktayı birleştirir. Bu, belki monadıdır.
3. *Ayrık uzaylar.* $D \dashv U$ için (@prop:adj-discrete-indiscrete) $U D(S) = S$ olur ve $\eta$ ile $\mu$ birim dönüşümlerdir. $\mathsf{Set}$ üzerindeki monad birim monaddır. $\mathsf{Top}$ üzerindeki $D U$ komonadı, yukarıdaki ikinci komonaddır.

@sec:mnd-examples kısmındaki iki monad daha eşlenikliklerden gelir. Etki monadı, serbest $G$-kümesi $G \times X$ ile unutkan funktörden gelir. Kuvvet kümesi monadı, @sec:mnd-algebras kısmının gösterdiği gibi, serbest tam üst yarı kafesten gelir. Kısmi sıralı kümeler arasındaki bir $f \dashv g$ Galois bağlantısı, eşlenikliğin monadı olan $g \circ f$ kapanış operatörünü verir.

::: check chk:mnd-definition
1. $\mathsf{Set}$ üzerinde $- \times Y \dashv (-)^Y$ eşlenikliğinin $G F$ monadı nedir? $\eta_X$'i yazın.
2. $\{0 < 1 < 2\}$ kısmi sıralı kümesi üzerinde $c(0) = 1$, $c(1) = 1$ ve $c(2) = 2$ olan $c$ fonksiyonu bir monad mıdır? $c(0) = 2$, $c(1) = 1$ ve $c(2) = 2$ olan fonksiyon bir monad mıdır?
3. Serbest grup eşlenikliği için $\mu_S$'nin, kelimelerden oluşan bir kelime üzerinde ne yaptığını açıklayın.
:::

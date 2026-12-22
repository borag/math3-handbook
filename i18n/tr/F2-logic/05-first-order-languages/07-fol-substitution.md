---
title: Yerine koyma
source: content/F2-logic/05-first-order-languages/07-fol-substitution.md
source_hash: "e7074ed4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Her $x$'in $\varphi$ özelliği vardır” önermesinden, bir $t$ teriminin adlandırdığı nesnenin de bu özelliğe sahip olduğunu çıkarabiliriz. Bu kuralı söylemek için $\varphi$ içinde $x$'in yerine $t$'yi koymamız gerekir. Bölüm 1'de önerme değişkenlerinin yerine formüller koyduk ve bir sorun çıkmadı (@def:plf-substitution). Burada bir şey ters gidebilir: $t$'nin bir değişkeni bir niceleyicinin kapsamına düşebilir ve anlamını değiştirebilir. Bu kısım yerine koymayı tanımlar, anlamı koruyan koşulu bulur ve Bölüm 6'daki kuralların dayandığı yerine koyma lemmasını ispatlar.

## Bir terimi yerine koyma

::: definition def:fol-term-substitution (Terim yerine koyma)
$t$ bir terim ve $x$ bir değişken olsun. Bir $u$ terimi için $u[t/x]$ terimi, $u$ içindeki $x$'in her bulunuşunun yerine $t$ konarak elde edilen terimdir. Bir $\varphi$ formülü için $\varphi[t/x]$ formülü, $\varphi$ üzerinde özyineleme ile şöyle tanımlanır:

1. atomik bir formülde, terimlerinin her birinde $x$'in yerine $t$ konur; yani $R(u_1, \dots, u_n)[t/x] = R(u_1[t/x], \dots, u_n[t/x])$ ve $(u_1 = u_2)[t/x] = (u_1[t/x] = u_2[t/x])$ ve $\bot[t/x] = \bot$;
2. $(\neg \psi)[t/x] = \neg \psi[t/x]$ ve $(\psi \circ \chi)[t/x] = (\psi[t/x] \circ \chi[t/x])$;
3. $y = x$ olduğunda $(\forall y \, \psi)[t/x] = \forall y \, \psi$, $y \neq x$ olduğunda $(\forall y \, \psi)[t/x] = \forall y \, \psi[t/x]$; $\exists$ için de aynıdır.

Bu işleme $x$ yerine $t$ teriminin konması, kısaca **terim yerine koyma** (substitution) denir.
:::

Böylece $\varphi[t/x]$, $x$'in serbest bulunuşlarını, yalnızca onları değiştirir: Madde 3, $x$'i niceleyen bir niceleyicide durur. $x \notin \operatorname{FV}(\varphi)$ ise $\varphi[t/x] = \varphi$ olur; bu, $\varphi$ üzerinde tümevarımla görülür. Bir formülü $\varphi(x)$ diye yazdığımızda $\varphi[t/x]$ için $\varphi(t)$ yazarız. F1'de bir $P(x)$ yüklemi $P(a)$ önermesini vermişti, burada da öyledir.

Örneğin $\varphi$, bir sıralamada $x$'in en büyük eleman olmadığını söyleyen $\exists y \, (x < y)$ olsun. O zaman $\varphi[S(z)/x]$ formülü $\exists y \, (S(z) < y)$ olur ve beklediğimiz gibi $S(z)$'nin en büyük eleman olmadığını söyler. Ama $\varphi[y/x]$ formülü $\exists y \, (y < y)$ olur ve başka bir şey söyler: kendisinden küçük olan bir eleman vardır. Yeni $y$, $\exists y$ niceleyicisi tarafından *yakalandı*. @fig:fol-capture içindeki resim iki durumu gösterir.

::: figure fig:fol-capture {fig=f2-fol-capture width=0.95}
Yakalanma. Solda: $\exists y \, (x < y)$ içinde serbest $x$'in yerine $y$ terimi konur ve yeni $y$, onu bağlayan $\exists y$ niceleyicisinin altına düşer; elde edilen $\exists y \, (y < y)$ her katı sıralamada yanlıştır. Sağda: önce bağlı $y$ yeni bir $z$ değişkenine yeniden adlandırılır, sonra yerine koyulur; elde edilen $\exists z \, (y < z)$ istendiği gibi $y$'nin en büyük eleman olmadığını söyler.
:::

## Yerine konabilir terimler

::: definition def:fol-substitutable (Yerine konabilir terim)
$\varphi$ üzerinde özyinelemeyle tanımlanan şu koşul sağlandığında bir $t$ terimine $\varphi$ içinde $x$ için **yerine konabilir** (substitutable) denir:

1. $\varphi$ atomiktir; ya da
2. $\varphi$, $\neg \psi$ ya da $(\psi \circ \chi)$ biçimindedir ve $t$, $\psi$ ve $\chi$ içinde $x$ için yerine konabilirdir; ya da
3. $\varphi$, $\forall y \, \psi$ ya da $\exists y \, \psi$ biçimindedir ve ya $x \notin \operatorname{FV}(\varphi)$, ya da $y \notin \operatorname{var}(t)$ ve $t$, $\psi$ içinde $x$ için yerine konabilirdir.
:::

Sözle söylersek, $\varphi$ içindeki hiçbir serbest $x$ bulunuşu, $y$'si $t$'nin bir değişkeni olan bir $\forall y$ ya da $\exists y$ niceleyicisinin kapsamında değilse $t$ terimi $\varphi$ içinde $x$ için yerine konabilirdir. İki durum her zaman güvenlidir. Kapalı bir terim her formülde her değişken için yerine konabilirdir; $\varphi$ içinde geçmeyen bir değişken de öyledir. $y$ terimi, madde 3 gereğince, $\exists y \, (x < y)$ içinde $x$ için yerine konabilir değildir.

Önce terimler hakkında bir lemmaya ihtiyacımız var. $u[t/x]$'in değeri, $u$'nun $x$'e $t$'nin değeri verildiğinde aldığı değerdir.

::: lemma lem:fol-term-substitution (Terimlerde yerine koyma)
Her $\mathfrak{A}$ yapısı, $s$ ataması ve $u$ ile $t$ terimleri için:
$$
(u[t/x])^{\mathfrak{A}}[s] = u^{\mathfrak{A}}[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
$b = t^{\mathfrak{A}}[s]$ olsun ve $u$ üzerinde tümevarım kullanalım. $u = x$ ise iki taraf da $b$'dir. $u$ başka bir $y$ değişkeni ise iki taraf da $s(y)$'dir. $u$ bir $c$ sabit sembolü ise iki taraf da $c^{\mathfrak{A}}$'dır. $u = f(u_1, \dots, u_n)$ ise $u[t/x] = f(u_1[t/x], \dots, u_n[t/x])$ olur ve iddia, her $u_i$ için tümevarım hipotezinden ve @prop:fol-term-value önermesinin 3. maddesinden çıkar.
:::

::: lean lem:fol-term-substitution
:::

::: theorem thm:fol-substitution (Yerine koyma lemması)
$t$, $\varphi$ içinde $x$ için yerine konabilir olsun. Her $\mathfrak{A}$ yapısı ve her $s$ ataması için,
$$
\mathfrak{A} \models \varphi[t/x][s] \quad \text{ancak ve ancak} \quad \mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])] .
$$
:::

::: proof
$\varphi$ üzerinde tümevarımla, bütün $s$ atamaları için aynı anda. $b_s = t^{\mathfrak{A}}[s]$ yazalım.

$\varphi$ atomik ve örneğin $R(u_1, \dots, u_n)$ ise $\varphi[t/x] = R(u_1[t/x], \dots, u_n[t/x])$ olur. @lem:fol-term-substitution gereğince, her $i$ için $u_i[t/x]$'in $s$ altındaki değeri, $u_i$'nin $s(x \mid b_s)$ altındaki değeridir. Böylece iki taraf da aynı demetin $R^{\mathfrak{A}}$ içinde olduğunu söyler. $u_1 = u_2$ ve $\bot$ formülleri benzerdir. $\neg \psi$ ve $(\psi \circ \chi)$ için $t$, $\psi$ ve $\chi$ içinde $x$ için yerine konabilirdir ve iddia tümevarım hipotezinden çıkar.

$\varphi = \forall y \, \psi$ olsun. İki durum vardır.

Durum 1: $x \notin \operatorname{FV}(\varphi)$. O zaman $\varphi[t/x] = \varphi$. $s$ ve $s(x \mid b_s)$ atamaları $\operatorname{FV}(\varphi)$ üzerinde uyuşur, bu yüzden @thm:fol-coincidence gereğince iki taraf birlikte doğru ya da birlikte yanlıştır.

Durum 2: $x \in \operatorname{FV}(\varphi)$. O zaman $y \neq x$ olur ve $t$ yerine konabilir olduğundan $y \notin \operatorname{var}(t)$ ve $t$, $\psi$ içinde $x$ için yerine konabilirdir. Şimdi $\varphi[t/x] = \forall y \, \psi[t/x]$ ve her $a \in A$ için:

- $y \notin \operatorname{var}(t)$ olduğundan $s(y \mid a)$ ve $s$ atamaları $\operatorname{var}(t)$ üzerinde uyuşur, dolayısıyla terimler için çakışma lemması gereğince $b_{s(y \mid a)} = b_s$;
- $x \neq y$ olduğundan $s(y \mid a)(x \mid b_s) = s(x \mid b_s)(y \mid a)$.

Böylece $\mathfrak{A} \models \varphi[t/x][s]$, ancak ve ancak her $a$ için $\mathfrak{A} \models \psi[t/x][s(y \mid a)]$ ise doğrudur. Tümevarım hipotezi gereğince bu, her $a$ için $\mathfrak{A} \models \psi[s(y \mid a)(x \mid b_{s(y \mid a)})]$ demektir, iki olgu gereğince de her $a$ için $\mathfrak{A} \models \psi[s(x \mid b_s)(y \mid a)]$ demektir. Bu da $\mathfrak{A} \models \forall y \, \psi[s(x \mid b_s)]$ demektir. $\exists y \, \psi$ durumu, “her $a$ için” yerine “bir $a$ için” denerek aynı biçimde gösterilir.
:::

::: lean thm:fol-substitution
:::

İspat, hipotezi tek bir yerde kullanır: $b_{s(y \mid a)} = b_s$ eşitliği için $y \notin \operatorname{var}(t)$ gerekir. Yakalanma örneğinde $t = y$ idi ve $t$'nin değeri $a$ ile değişir; bozulma tam da buradadır.

::: corollary cor:fol-instance (Özel durumlar)
$t$, $\varphi$ içinde $x$ için yerine konabilir ise $\forall x \, \varphi \to \varphi[t/x]$ ve $\varphi[t/x] \to \exists x \, \varphi$ formülleri geçerlidir.
:::

::: proof
$\mathfrak{A} \models \forall x \, \varphi[s]$ olsun. O zaman her $a$ için, özellikle $a = t^{\mathfrak{A}}[s]$ için, $\mathfrak{A} \models \varphi[s(x \mid a)]$ olur. @thm:fol-substitution gereğince bu, $\mathfrak{A} \models \varphi[t/x][s]$ demektir. İkinci formül için $\mathfrak{A} \models \varphi[t/x][s]$ ise $\mathfrak{A} \models \varphi[s(x \mid t^{\mathfrak{A}}[s])]$ olur, yani $t^{\mathfrak{A}}[s]$, $\exists x \, \varphi$ için bir tanıktır.
:::

Demek ki $\forall x \, R(x) \to R(c)$ geçerlidir. Hipotez olmadan bu sonuç bozulur: $\varphi = \exists y \, (x < y)$ için $t = y$ durumu olan $\forall x \, \exists y \, (x < y) \to \exists y \, (y < y)$ formülünün $(\mathbb{N}, <)$ içinde öncülü doğru, sonucu yanlıştır.

## Bağlı değişkenleri yeniden adlandırmak

Bir formülün anlamı, bağlı değişkenlerinin adlarına bağlı değildir. $t$ yerine konabilir değilken $x$ yerine $t$'yi koymak için önce yeniden adlandırırız.

::: proposition prop:fol-renaming (Bağlı bir değişkeni yeniden adlandırma)
$y$, $\varphi$ içinde geçmeyen bir değişken olsun. O zaman $\forall x \, \varphi$ formülü $\forall y \, \varphi[y/x]$ ile, $\exists x \, \varphi$ formülü de $\exists y \, \varphi[y/x]$ ile mantıksal olarak denktir.
:::

::: proof
$y$ değişkeni $\varphi$ içinde geçmez, bu yüzden $\varphi$'nin hiçbir niceleyicisi $y$'yi bağlamaz ve $y$, $\varphi$ içinde $x$ için yerine konabilirdir. Her $a$ için yerine koyma lemması, $\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$ ancak ve ancak $\mathfrak{A} \models \varphi[s(y \mid a)(x \mid a)]$ olduğunu verir. $y \notin \operatorname{FV}(\varphi)$ olduğundan $s(y \mid a)(x \mid a)$ ve $s(x \mid a)$ atamaları $\operatorname{FV}(\varphi)$ üzerinde uyuşur. Böylece @thm:fol-coincidence gereğince $\mathfrak{A} \models \varphi[y/x][s(y \mid a)]$ ancak ve ancak $\mathfrak{A} \models \varphi[s(x \mid a)]$ ise doğrudur. İki tarafta da “her $a$ için” ya da “bir $a$ için” alın.
:::

Yeniden adlandırma bir formülün içinde de işe yarar, çünkü bir formülün bir parçası denk bir parçayla değiştirildiğinde mantıksal denklik korunur.

::: lemma lem:fol-replacement (Değiştirme)
$\psi$ ve $\psi'$ mantıksal olarak denk olsun ve $\varphi'$, $\varphi$ içindeki $\psi$ alt formülünün bir bulunuşunun $\psi'$ ile değiştirilmesiyle elde edilen formül olsun. O zaman $\varphi$ ve $\varphi'$ mantıksal olarak denktir.
:::

::: proof
@prop:plf-replacement önermesindeki gibi, $\varphi$ üzerinde tümevarımla. Bulunuş $\varphi$'nin kendisiyse iddia hipotezin kendisidir. Değilse bulunuş $\varphi$'nin bir parçasındadır ve tümevarım hipotezi, parçanın ve değiştirilmiş hâlinin aynı yapılar ve atamalar tarafından sağlandığını söyler. O zaman $\varphi$ ve $\varphi'$ de, dıştaki bağlaç ya da niceleyici için @def:fol-satisfaction tanımının ilgili maddesi gereğince, aynı yapılar ve atamalar tarafından sağlanır. Bir niceleyicide hipotez her $s(x \mid a)$ ataması altında kullanılır; mantıksal denkliğin yalnızca cümleler için değil de bütün atamalarla tanımlanmasının nedeni budur.
:::

@prop:fol-renaming ve @lem:fol-replacement ile her formül, hiçbir değişkenin hem serbest hem bağlı olmadığı ve her niceleyicinin farklı bir değişkeni bağladığı bir formüle mantıksal olarak denktir. Verilen bir $t$ terimi için de, $\varphi$'nin $t$ içinde geçen her bağlı değişkenini yeni bir değişkene yeniden adlandırabiliriz. Sonuçta $t$ her değişken için yerine konabilirdir.

## Program ile yerine koyma

Program, yerine koymayı ve yeniden adlandırmayı tek geçişte yapar. Kapsamında serbest bir $x$ bulunan bir $\forall y$ ya da $\exists y$ niceleyicisinde, $y$'nin $t$'nin bir değişkeni olup olmadığına bakar; öyleyse devam etmeden önce $y$'yi yeni bir $z$ değişkenine yeniden adlandırır.

::: algorithm alg:fol-substitute (Yeniden adlandırmalı yerine koyma)
Girdi: bir $\varphi$ formülü, bir $x$ değişkeni, bir $t$ terimi. Çıktı: $t$'nin bir değişkenini yakalayacak her bağlı değişken yeniden adlandırıldıktan sonra hesaplanan $\varphi[t/x]$ formülü.

1. $\varphi$ atomik ise terimlerinde $x$'in yerine $t$'yi koyun
2. $\varphi$, $\neg \psi$ ya da $(\psi \circ \chi)$ ise $\psi$ ve $\chi$ içinde yerine koyun
3. $\varphi$, bir $Q$ niceleyicisi için $Q y \, \psi$ ise ve $y = x$ ya da $x \notin \operatorname{FV}(\psi)$ ise $\varphi$'yi döndürün
4. $y \in \operatorname{var}(t)$ ise $\operatorname{var}(t)$ içinde olmayan, $\psi$ içinde olmayan ve $x$'ten farklı bir $z$ değişkeni seçin; $\psi \gets \psi[z/y]$ ve $y \gets z$ yapın
5. $Q y \, \psi'$ formülünü döndürün; burada $\psi'$, algoritmanın $\psi$, $x$ ve $t$ üzerindeki sonucudur
:::

```go file=examples/F2/fol/subst.go region=subst
switch {
case f.Kind == Atom || f.Kind == Eq || f.Kind == Bot:
    return SubstNaive(f, x, t)
case f.Kind == Not:
    return Neg(Subst(f.A, x, t))
case f.Kind.IsBinary():
    return Binary(f.Kind, Subst(f.A, x, t), Subst(f.B, x, t))
}
y, body := f.Var, f.A // f is ∀y body or ∃y body
if y == x || !body.IsFree(x) {
    return f // no free occurrence of x: nothing to replace
}
if slices.Contains(t.Vars(), y) { // y would capture a variable of t
    z := Fresh(append(append(t.Vars(), body.Vars()...), x))
    body = Subst(body, y, V(z)) // rename the bound variable y to z
    y = z
}
return &Formula{Kind: f.Kind, Var: y, A: Subst(body, x, t)}
```

Adım 4'te $z$, $\psi$ içinde geçmez, bu yüzden $\psi[z/y]$, @prop:fol-renaming önermesindeki gibi bir yeniden adlandırmadır. $z$ ayrıca $t$'nin bir değişkeni değildir, bu yüzden yeni niceleyici $t$'yi yakalayamaz. $t = y$ ile $\exists y \, (x < y)$ üzerinde `Subst` fonksiyonu $\exists z \, (y < z)$ döndürür; hiç yeniden adlandırmayan `SubstNaive` fonksiyonu ise $\exists y \, (y < y)$ döndürür.

::: check chk:fol-substitution
1. $(\forall x \, R(x, y) \wedge \exists y \, R(y, x))[f(x)/y]$ formülünü tanıma göre hesaplayın. $f(x)$, bu formülde $y$ için yerine konabilir mi?
2. $f(z)$, $\forall y \, (R(x, y) \to \exists z \, R(z, x))$ içinde $x$ için yerine konabilir mi?
3. $t$, $\varphi$ içinde $x$ için yerine konabilir olduğu hâlde $\exists x \, \varphi \to \varphi[t/x]$ formülünün geçerli olmadığı bir $\varphi$ formülü ve bir $t$ terimi bulun.
:::

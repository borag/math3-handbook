---
title: "Kombinatörler"
source: content/F5-computability/05-lambda-calculus/07-lcalc-combinators.md
source_hash: "9f122601"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Schönfinkel 1924'te bağlı değişkenlerin ortadan kaldırılabileceğini gösterdi: iki sabit terim ve uygulama yeter.

Kapalı bir λ-terimine **kombinatör** (combinator) denir. Bunlardan üçünün adı vardır:
$$ \mathsf{I} = \lambda x.\, x, \qquad \mathsf{K} = \lambda x y.\, x, \qquad \mathsf{S} = \lambda x y z.\, x z (y z). $$ {#eq:lcalc-ski}
$\mathsf{K}$ sabit fonksiyonlar üretir. $\mathsf{S}$ ise iki fonksiyonu aynı argümana uygular ve birinci sonucu ikinciye uygular.

*Kombinatör mantığı*, terimleri $\mathsf{S}$, $\mathsf{K}$ ve değişkenlerden uygulama ile kurulan ve $\lambda$ içermeyen bir hesaptır. Tek adımları şunlardır:
$$ \mathsf{K}\, a\, b \to a, \qquad \mathsf{S}\, a\, b\, c \to a c (b c), $$ {#eq:lcalc-weak}
Bu adımlar bir terimin herhangi bir yerinde uygulanır. Buna zayıf indirgeme denir. Yerine koyma da yeniden adlandırma da gerekmez. @eq:lcalc-ski ile λ-terimi olarak okunduğunda her zayıf adım iki ya da üç β-adımıdır.

::: theorem thm:lcalc-bracket (Parantez soyutlaması)
Kombinatör mantığındaki bir $c$ terimi ve bir $x$ değişkeni için $[x]\, c$ şöyle tanımlanır:
$$ [x]\, x = \mathsf{S}\, \mathsf{K}\, \mathsf{K}, \qquad [x]\, c = \mathsf{K}\, c \ \text{ eğer } x \text{ şu terimde yoksa: } c, \qquad [x]\, (c\, d) = \mathsf{S}\, ([x]\, c)\, ([x]\, d) \ \text{ diğer durumlarda}. $$
O zaman $x$, $[x]\, c$ içinde bulunmaz ve her $a$ terimi için $([x]\, c)\, a$ zayıf adımlarla $c[a/x]$ terimine indirgenir.
:::

::: proof
$c$ üzerinden tümevarımla: $\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, a \to \mathsf{K}\, a\, (\mathsf{K}\, a) \to a$ ve $x$, $c$ içinde yoksa $\mathsf{K}\, c\, a \to c = c[a/x]$. $x$ içeren $c\, d$ için: $\mathsf{S}\, ([x]\, c)\, ([x]\, d)\, a \to ([x]\, c)\, a\, (([x]\, d)\, a)$ olur. Bu terim, tümevarım hipoteziyle $c[a/x]\, d[a/x] = (c\, d)[a/x]$ terimine indirgenir.
:::

::: lean thm:lcalc-bracket
:::

Böylece $[x]$, $\lambda x$ işini görür ve bir λ-terimi @alg:lcalc-ski ile içeriden dışarıya doğru çevrilir. Çeviri λ-terimi olarak okunduğunda asıl terime β-eşittir (@exr:lcalc-bracket-beta). Dolayısıyla her λ-tanımlanabilir fonksiyon, $\mathsf{S}$ ve $\mathsf{K}$'dan uygulama ile kurulan bir terimle tanımlanır.

::: algorithm alg:lcalc-ski (Kombinatörlere çevirme)
Girdi: bir $M$ λ-terimi. Çıktı: aynı serbest değişkenlere sahip, kombinatör mantığından bir terim.

1. $M$ bir değişken ise onu döndürün
2. $M = P N$ ise $P$'nin çevirisinin $N$'nin çevirisine uygulanmasını döndürün
3. $M = \lambda x.\, N$ ise $N$'yi çevirip $c$ elde edin ve @thm:lcalc-bracket içindeki üç kuralı sırayla deneyerek $[x]\, c$ terimini döndürün
:::

```go file=examples/F5/lambda/ski.go region=ski
// Bracket returns [x] c, a term with no x such that ([x] c) a reduces to
// c with a for x (thm:lcalc-bracket): [x] x = S K K, [x] c = K c when x
// does not occur in c, and [x] (c d) = S ([x] c) ([x] d).
func Bracket(x string, c *CL) *CL {
    switch {
    case c.Op == 'v' && c.Name == x:
        return CApp(CS, CK, CK)
    case !c.occurs(x):
        return CApp(CK, c)
    }
    return CApp(CS, Bracket(x, c.F), Bracket(x, c.A))
}
```

Çeviriyi yazmak kısadır, çalıştırmak uzundur. $\mathsf{K}$, $6$ harfli $\mathsf{S}\, (\mathsf{K}\, \mathsf{K})\, (\mathsf{S}\, \mathsf{K}\, \mathsf{K})$ terimi olur. $c_2$ için $24$, $\mathsf{S}$ için $39$, $\mathsf{succ}$ için $45$ harf gerekir (@fig:lcalc-ski). $x$, $c$ içinde yoksa $[x]\, (c\, x) = c$ diyen dördüncü bir kural çıktıyı kısaltır. Ancak o zaman sonuç, $M$'ye yalnızca $\lambda x.\, c x = c$ η-kuralı farkıyla eşit olur.

::: figure fig:lcalc-ski {fig=f5-lcalc-ski width=1.0}
Solda: $\mathsf{S}\, \mathsf{K}\, \mathsf{K}\, x$ terimi $x$'e $2$ zayıf adımda ulaşır. Sağda: $c_2 = \lambda f x.\, f (f x)$ teriminin $\mathsf{S}$ ve $\mathsf{K}$'ya çevirisinin ağacı, $24$ yapraklıdır. $f$ ve $x$'e uygulandığında her seferinde en soldaki en dıştaki redeks indirgenerek $21$ zayıf adımda $f (f x)$ terimine ulaşır.
:::

Zayıf indirgeme β-indirgeme değildir: $\mathsf{S}\, \mathsf{K}$ zayıf normal biçimdedir, ama λ-terimi olarak $\lambda y z.\, z$ terimine indirgenir. Bazı fonksiyonel diller programları $\mathsf{S}$ ve $\mathsf{K}$'ya derler ve bunların çizgelerini indirger.

::: check chk:lcalc-combinators
1. $[x]\, (y\, x)$ ve $[x]\, (x\, y)$ terimlerini hesaplayın ve her birini bir $a$ argümanı üzerinde kontrol edin.
2. $\mathsf{S}\, (\mathsf{K}\, a)\, (\mathsf{K}\, b)\, c$ terimini zayıf adımlarla indirgeyin.
:::

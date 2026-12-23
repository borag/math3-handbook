---
title: "β-indirgeme"
source: content/F5-computability/05-lambda-calculus/02-lcalc-beta.md
source_hash: "4853c0a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir terim, soyutlamalarını argümanlarına birer birer uygulayarak hesap yapar.

::: definition def:lcalc-beta (β-indirgeme)
$(\lambda x.\, M) N$ biçimindeki terime **redeks** (redex) denir ve onun sonucu $M[N/x]$'tir. Bir $P$ terimi, içindeki tek bir redeks sonucuyla değiştirilerek $Q$ elde edildiğinde bir adımda $Q$'ya indirgenir ve bu $P \to_\beta Q$ ile yazılır. **β-indirgeme** (β-reduction) $P \twoheadrightarrow_\beta Q$, $\to_\beta$ bağıntısının yansıyan ve geçişken kapanışıdır: $Q$'ya $P$'den sıfır ya da daha çok adımda ulaşılır. β-çevrim $P =_\beta Q$, $\to_\beta$ bağıntısını içeren en küçük denklik bağıntısıdır.
:::

::: lean def:lcalc-beta
:::

Redeks $P$ içinde her yerde olabilir, bir $\lambda$'nın altında bile. Böylece $(\lambda x.\, x x) a \to_\beta a a$ olur ve $(\lambda x y.\, x) a b \to_\beta (\lambda y.\, a) b \to_\beta a$ $2$ adımda gerçekleşir.

Birkaç redeksi olan bir terimin birkaç indirgenmişi vardır. @fig:lcalc-reduction-graph, $(\lambda x.\, x x)((\lambda y.\, y) z)$ teriminin indirgendiği bütün terimleri çiziyor. Önce dıştaki redeksi indirgemek içtekini kopyalar, bu yüzden içteki redeksin sonra iki kez indirgenmesi gerekir.

::: figure fig:lcalc-reduction-graph {fig=f5-lcalc-reduction-graph width=1.0}
Solda: $(\lambda x.\, x x)((\lambda y.\, y) z)$ teriminin $6$ terimli ve $7$ adımlı indirgeme çizgesi. Normal sıra, yani soldaki yol, $z z$'ye $3$ adımda varır; uygulamalı sıra $2$ adımda varır. Sağda: $\Omega = (\lambda x.\, x x)(\lambda x.\, x x)$ yalnızca kendisine indirgenir. $(\lambda x.\, y)\, \Omega$ ise normal sırayla bir adımda $y$'ye ulaşır, uygulamalı sıra ise $\Omega$'yı sonsuza kadar indirger.
:::

## Normal biçimler

::: definition def:lcalc-normal-form (β-normal biçim)
Hiç redeks içermeyen bir terim **β-normal biçim**dedir (β-normal form). $M \twoheadrightarrow_\beta N$ ise ve $N$ β-normal biçimdeyse, $M$ teriminin $N$ normal biçimi vardır.
:::

::: lean def:lcalc-normal-form
:::

Normal biçimdeki bir terim, $\lambda f x.\, f (f x)$ ya da $x (\lambda y.\, y)$ gibi, bitmiş bir sonuçtur. Normal biçimi olmayan terimler de vardır. Şu terimin kendisinden başka indirgenmişi yoktur:
$$ \Omega = (\lambda x.\, x x)(\lambda x.\, x x) $$ {#eq:lcalc-omega}
Bu yüzden indirgemesi, bitmeyen bir döngü gibi sonsuza kadar sürer. Normal biçimi olan bir terimin yine de sonsuz bir indirgemesi olabilir: $(\lambda x.\, y)\, \Omega$ bir adımda $y$'yi verir, ya da tekrar tekrar kendisini verir.

## Stratejiler

Bir strateji, hangi redeksin indirgeneceğini seçer. İki strateji standarttır.

- *Normal sıra*, en soldaki en dıştaki redeksi indirger. Bu, en solda başlayan redekstir: önce fonksiyonlar, sonra argümanlar.
- *Uygulamalı sıra*, başka redeks içermeyen redeksler arasında en soldakini indirger: önce argümanlar, sonra fonksiyonlar.

@fig:lcalc-reduction-graph ikisini karşılaştırıyor. Normal sıra bazı terimlerde daha yavaştır ama normal biçim varsa onu her zaman bulur (@thm:lcalc-standardization).

::: algorithm alg:lcalc-reduce (Bir indirgeme adımı)
Girdi: bir $t$ terimi ve bir strateji, normal ya da uygulamalı. Çıktı: bir adım sonraki terim ya da $t$ β-normal biçimdeyse “normal”.

1. $t = \lambda x.\, M$ ise ve $M$, $M'$ terimine adım atıyorsa, $\lambda x.\, M'$ döndürün
2. $t = P Q$ ise, strateji normal ise ve $P = \lambda x.\, M$ ise, $M[Q/x]$ döndürün
3. $t = P Q$ ise, önce $P$ içinde, sonra $Q$ içinde bir adım deneyin ve başarılı olan ilkini döndürün
4. $t = P Q$ ise ve $P = \lambda x.\, M$ ise, $M[Q/x]$ döndürün
5. “normal” döndürün: $t$ bir değişkendir ya da hiçbir durum uygulanmadı
:::

```go file=examples/F5/lambda/reduce.go region=reduce
// Step contracts one redex of t, chosen by s, and reports false when t is
// in β-normal form. A redex is a term (λx. M) N, and its contractum is M
// with N for x.
func Step(t *Term, s Strategy) (*Term, bool) {
    switch t.Kind {
    case KLam:
        if b, ok := Step(t.F, s); ok {
            return Lam(t.Name, b), true
        }
    case KApp:
        if s == Normal && t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
        if f, ok := Step(t.F, s); ok {
            return App(f, t.A), true
        }
        if a, ok := Step(t.A, s); ok {
            return App(t.F, a), true
        }
        if t.F.Kind == KLam {
            return inst(t.F.F, 0, t.A), true
        }
    }
    return t, false
}
```

`Normalize`, adımı bir sınıra kadar tekrarlar. Sınır gereklidir, çünkü bir terimin normal biçimi olup olmadığına karar veren hiçbir program yoktur (@exr:lcalc-undecidable).

::: check chk:lcalc-beta
1. $(\lambda x y.\, y x) a (\lambda z.\, z)$ terimini normal biçime indirgeyin ve adımları sayın.
2. $\lambda x.\, x x$, $x (\lambda y.\, y)\, z$ ve $\lambda x.\, (\lambda y.\, y) x$ terimlerinden hangileri β-normal biçimdedir?
:::

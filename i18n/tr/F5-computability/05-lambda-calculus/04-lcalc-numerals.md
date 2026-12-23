---
title: "Sayılar, doğruluk değerleri ve ikililer"
source: content/F5-computability/05-lambda-calculus/04-lcalc-numerals.md
source_hash: "902cb90a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Church, $n$ sayısını bir şeyi $n$ kez yapma eylemi olarak kodlar.

::: definition def:lcalc-church-numeral (Church sayısı)
$n \in \mathbb{N}$ için $n$'nin **Church sayısı** (Church numeral) şu terimdir:
$$ c_n = \lambda f x.\, f^n x, $$ {#eq:lcalc-numeral}
Burada $f^0 x = x$ ve $f^{n + 1} x = f (f^n x)$. Yani $c_0 = \lambda f x.\, x$, $c_1 = \lambda f x.\, f x$ ve $c_2 = \lambda f x.\, f (f x)$.
:::

::: lean def:lcalc-church-numeral
:::

Church sayıları normal biçimlerdir. Bu yüzden @thm:lcalc-unique-normal-form gereğince birbirinden farklı iki Church sayısı β-eşit değildir. $c_n F A \twoheadrightarrow_\beta F^n A$ olduğundan işlemler şöyledir:
$$ \begin{aligned} \mathsf{succ} &= \lambda n f x.\, f (n f x), & \mathsf{add} &= \lambda m n f x.\, m f (n f x), \\ \mathsf{mult} &= \lambda m n f.\, m (n f), & \mathsf{exp} &= \lambda m n.\, n m. \end{aligned} $$ {#eq:lcalc-arith}

::: proposition prop:lcalc-arithmetic (Church sayılarında aritmetik) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
Her $m, n \in \mathbb{N}$ için: $\mathsf{succ}\, c_n \twoheadrightarrow_\beta c_{n + 1}$, $\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta c_{m + n}$, $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$ ve $n \ge 1$ için $\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta c_{m^n}$.
:::

::: proof
$\mathsf{succ}\, c_n \twoheadrightarrow_\beta \lambda f x.\, f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f (f^n x)$ olur ve bu $c_{n + 1}$'dir. $\mathsf{add}\, c_m c_n \twoheadrightarrow_\beta \lambda f x.\, c_m f (c_n f x) \twoheadrightarrow_\beta \lambda f x.\, f^m (f^n x)$ olur ve bu $c_{m + n}$'dir. $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_n f)$ olur ve $c_n f \twoheadrightarrow_\beta \lambda y.\, f^n y$ ile bunu $x$'e $m$ kez uygulamak $f^{m n} x$ verir. Böylece $\mathsf{mult}\, c_m c_n \twoheadrightarrow_\beta c_{m n}$ bulunur.

Kuvvet için $\mathsf{exp}\, c_m c_n \twoheadrightarrow_\beta \lambda f.\, c_m (c_m (\cdots (c_m f)))$ olur. Burada $c_m$'den $n$ tane vardır. $k \ge 1$ üzerinden tümevarımla, $f$'ye uygulanan $k$ tane $c_m$, $\mathsf{mult}$ için olduğu gibi $\lambda y.\, f^{m^k} y$ terimine indirgenir.
:::

$n = 0$ için kuvvet $c_1$ değil, $\lambda x.\, x$ verir (@exr:lcalc-exp-zero). Normal sırada $\mathsf{succ}\, c_2$ için $3$ adım, $\mathsf{add}\, c_2 c_3$ için $6$ adım, $\mathsf{mult}\, c_2 c_3$ için $7$ adım ve $\mathsf{exp}\, c_2 c_3$ için $16$ adım gerekir. Uygulamalı sırada sonuncusu $10$ adım sürer. @fig:lcalc-numerals, $c_2 c_2$ indirgemesini izler.

::: figure fig:lcalc-numerals {fig=f5-lcalc-numerals width=1.0}
$2^2$ kuvveti olan $c_2 c_2$ teriminin $6$ adımda normal sıralı indirgemesi. Her adımda indirgenen redeksin altı çizilmiştir. İki bağlı değişken aynı ada sahip olacaksa, değişkenler üs işaretiyle yeniden adlandırılmıştır.
:::

::: algorithm alg:lcalc-church (Church sayılarını yazmak ve okumak)
Girdi: $n \in \mathbb{N}$ ya da bir $t$ terimi. Çıktı: $c_n$, ya da $t = c_n$ olan $n$, ya da “Church sayısı değil”.

1. $c_n$'yi kurmak için $f$'yi $x$'e $n$ kez uygulayın ve başa $\lambda f x$ koyun
2. $t = \lambda f x.\, B$ terimini okumak için $B$ içindeki $f (\cdot)$ uygulamalarını soyup sayın ve sonunda $x$'in kaldığını kontrol edin
:::

`church.go` içindeki `Numeral` ve `Int` bunu yapar.

## Doğruluk değerleri ve ikililer

Bir doğruluk değeri, iki argüman arasında bir seçim olarak kodlanır:
$$ \mathsf{true} = \lambda x y.\, x, \quad \mathsf{false} = \lambda x y.\, y, \quad \mathsf{if} = \lambda b x y.\, b x y, \quad \mathsf{iszero} = \lambda n.\, n (\lambda z.\, \mathsf{false})\, \mathsf{true}. $$ {#eq:lcalc-bool}
O zaman $\mathsf{if}\, \mathsf{true}\, M N \twoheadrightarrow_\beta M$ ve $\mathsf{if}\, \mathsf{false}\, M N \twoheadrightarrow_\beta N$ olur. $\mathsf{iszero}\, c_0$ testi $\mathsf{true}$'ya, $\mathsf{iszero}\, c_{n + 1}$ ise $\mathsf{false}$'a indirgenir.

İkili, bir seçici bekleyen bir terimdir:
$$ \mathsf{pair} = \lambda x y p.\, p x y, \quad \mathsf{fst} = \lambda p.\, p\, \mathsf{true}, \quad \mathsf{snd} = \lambda p.\, p\, \mathsf{false}. $$ {#eq:lcalc-pair}
Böylece $\mathsf{fst}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta a$ ve $\mathsf{snd}\, (\mathsf{pair}\, a b) \twoheadrightarrow_\beta b$ olur.

## Öncül

Bir Church sayısına bir eklemek kolaydır, ama bir Church sayısı $f$'yi bir kez eksik uygulayamaz. Kleene yolu 1932'de buldu: ikililer üzerinde yineleyin ve önceki değeri tutun. Şunları tanımlayalım:
$$ \mathsf{next} = \lambda p.\, \mathsf{pair}\, (\mathsf{snd}\, p)\, (\mathsf{succ}\, (\mathsf{snd}\, p)), \qquad \mathsf{pred} = \lambda n.\, \mathsf{fst}\, (n\, \mathsf{next}\, (\mathsf{pair}\, c_0 c_0)). $$ {#eq:lcalc-pred}

::: proposition prop:lcalc-predecessor (Öncül) {lean="none: the proof follows the reductions of the terms for every numeral, and it is long"}
$\mathsf{pred}\, c_0 \twoheadrightarrow_\beta c_0$ ve her $n$ için $\mathsf{pred}\, c_{n + 1} \twoheadrightarrow_\beta c_n$.
:::

::: proof
$P_0 = \mathsf{pair}\, c_0 c_0$ olsun. $\mathsf{next}\, (\mathsf{pair}\, a\, c_k) =_\beta \mathsf{pair}\, c_k c_{k + 1}$ olduğundan, $k \ge 1$ üzerinden tümevarımla $\mathsf{next}^k P_0 =_\beta \mathsf{pair}\, c_{k - 1} c_k$ bulunur. $c_{n + 1}\, \mathsf{next}\, P_0 \twoheadrightarrow_\beta \mathsf{next}^{n + 1} P_0$ olduğundan $\mathsf{pred}\, c_{n + 1} =_\beta \mathsf{fst}\, (\mathsf{pair}\, c_n c_{n + 1}) =_\beta c_n$ ve $\mathsf{pred}\, c_0 =_\beta \mathsf{fst}\, P_0 =_\beta c_0$ elde ederiz. Church sayısı bir normal biçimdir, bu yüzden @thm:lcalc-unique-normal-form teoreminin 3. maddesi her $=_\beta$'yı $\twoheadrightarrow_\beta$'ya çevirir.
:::

$\mathsf{pred}\, c_3$ normal sırada $36$ adım, uygulamalı sırada $43$ adım sürer. Uygulamalı sıra, ikililerdeki kullanılmayan değerleri de indirger.

::: check chk:lcalc-numerals
1. $\mathsf{succ}\, c_1$ terimini normal biçime indirgeyin ve her adımı yazın.
2. $\mathsf{if}\, (\mathsf{iszero}\, c_2)\, M N \twoheadrightarrow_\beta N$ olduğunu gösterin.
:::

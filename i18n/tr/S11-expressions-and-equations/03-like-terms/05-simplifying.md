---
title: Sadeleştirme
source: content/S11-expressions-and-equations/03-like-terms/05-simplifying.md
source_hash: "b5afb82c"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Ayşe ve Eren, $3(x + 2) - 2(x - 1)$ ifadesini daha kısa bir biçimde yazıyor. Ayşe $x + 8$ buluyor. Eren $x + 4$ buluyor. Kimin dediği doğru? @fig:lik-check-table içindeki değer tablolarını yapıyorlar. Ayşe'nin ifadesi, tablodaki her sayı için başlangıçtaki ifadeyle aynı değeri veriyor. Eren'in ifadesi ise her sayı için farklı değer veriyor, demek ki Eren bir hata yapmış.

::: figure fig:lik-check-table {fig=s11-lik-check-table width=0.6}
Değer tablosuyla iki kontrol. (a)'da $3(x + 2) - 2(x - 1)$ ve $x + 8$ ifadelerinin değerleri her sütunda aynıdır. (b)'de $3(x + 2) - 2(x - 1)$ ve $x + 4$ ifadelerinin değerleri her sütunda farklıdır.
:::

Eren, $-2(x - 1)$ ifadesini $-2x - 2$ olarak açmış. $-2$ çarpanının $-1$ terimiyle çarpımı $+2$'dir, bu yüzden doğru sonuç $-2x + 2$ olur. Böylece, Ayşe'nin bulduğu gibi, $3x + 6 - 2x + 2 = x + 8$ elde edilir.

## Birinci dereceden ifadeler

$x + 8$ ve $x + 4$ ifadelerinin biçimi aynıdır: bir sayı çarpı $x$, artı bir sayı.

::: definition def:lik-linear-expression (Birinci dereceden ifade)
$x$ cinsinden **birinci dereceden ifade**, $a$ ve $b$ birer sayı olmak üzere $ax + b$ biçiminde yazılabilen bir ifadedir.
:::

::: lean def:lik-linear-expression
:::

Birçok ders kitabı bu tanımda $a \ne 0$ olmasını da ister. Bu kitapta $a = 0$ da olabilir.

Örneğin, $3x - 5$, $7 - x$, $\frac{x}{2}$ ve $4$ birinci dereceden ifadelerdir: $7 - x = (-1)x + 7$, $\frac{x}{2} = \frac{1}{2}x + 0$ ve $4 = 0x + 4$. $3(x + 2) - 2(x - 1)$ ifadesi de birinci derecedendir, çünkü $x + 8$ ifadesine eşittir.

$x^2 + 1$ ifadesi birinci dereceden değildir. $x = 0, 1, 2, 3$ için değer tablosunda değerler $1, 2, 5, 10$ olur ve $1, 3, 5$ adımları sabit değildir. $ax + b$ ifadesinin değer tablosunun adımı sabit $a$'dır. $\frac{1}{x}$ ifadesi de birinci dereceden değildir: $x = 0$ için tanımsızdır, oysa $ax + b$ ifadesinin her sayı için bir değeri vardır.

::: definition def:lik-simplify (Sadeleştirme) {lean="none: the name of a step of work, not a statement"}
Birinci dereceden bir ifadeyi **sadeleştirmek**, onu $x$'li terim önce ve sabit terim en sonda olacak şekilde $ax + b$ biçiminde yazmaktır. $ax + b$ biçimine onun **en sade hâl**i denir. Katsayısı $0$ olan terim yazılmaz.
:::

## Nasıl sadeleştirilir

Birinci dereceden bir ifadeyi sadeleştirmek için şu adımları izleyin:

1. Her parantezi açın. Parantezin önündeki eksi işaretine dikkat edin.
2. Benzer terimleri bir araya getirin: $x$'li terimleri ve sabit terimleri.
3. $x$'li terimi önce, sabit terimi en sona yazın.
4. Bir sayıyla kontrol edin: aynı sayıyı başlangıçtaki ifadede ve elde ettiğiniz ifadede yerine koyun.

::: example ex:lik-simplify (Sadeleştirin)
$5(2x - 1) - (3x - 4)$ ifadesini sadeleştirin.

$$
\begin{aligned} 5(2x - 1) - (3x - 4) &= 10x - 5 - 3x + 4 && \text{her parantezi açın} \\ &= (10x - 3x) + (-5 + 4) && \text{benzer terimleri bir araya getirin} \\ &= 7x - 1 && \text{toplayın} \end{aligned}
$$

$x = 1$ ile kontrol: başlangıçtaki ifade $5 \cdot 1 - (-1) = 6$, sonuç ise $7 - 1 = 6$ olur.
:::

Kontrol için $1$, $2$ ya da $3$ gibi bir sayı kullanın. $0$ sayısı, $x$'li terimlerdeki hataları gizler, çünkü $x = 0$ için bu terimlerin her biri $0$ olur.

## Bir kontrol ne gösterebilir

Sayılarla yapılan bir kontrol bir hatayı bulabilir. Değerler bir sayı için farklıysa, Eren'in durumunda olduğu gibi, iki ifade birbirinden farklıdır. Değerler bazı sayılar için aynıysa sonuç muhtemelen doğrudur, ama tablo bunu ispatlamaz: sonraki sayı farklı değerler verebilir. Çalışmanın adımları bunu ispatlar, çünkü her adım bütün sayılar için doğru olan bir özellik kullanır. Bölüm 4'te, birinci dereceden ifadeler için iki sayının yeterli olduğunu öğreneceksiniz.

::: pitfall pit:lik-check-zero (0 ile yapılan kontrol bir hatayı gözden kaçırabilir)
Lina, $4(x + 1) - x$ ifadesini $5x + 4$ biçiminde sadeleştiriyor. $x = 0$ için ikisi de $4$ olur, bu yüzden kontrol bir yanlışlık ortaya çıkarmaz. $x = 1$ için başlangıçtaki ifade $8 - 1 = 7$ olur, ama $5x + 4 = 9$ olur. Doğru sonuç $3x + 4$'tür.
:::

::: check chk:lik-simplify
1. $2(3x + 4) + 5x - 1$ ifadesini sadeleştirin.
2. $6 - 2(x - 3)$ ifadesini sadeleştirin.
3. $\frac{x + 6}{2}$ birinci dereceden bir ifade midir? Öyleyse $ax + b$ biçiminde yazın.
4. Tom, $3(x - 2) - (x + 1)$ ifadesini $2x - 5$ biçiminde sadeleştiriyor. Sonucunu $x = 1$ ile kontrol edin. Haklı mı?
:::

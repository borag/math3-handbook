---
title: "Sıraya bağlı bölme"
source: content/A7-commutative-algebra/13-groebner-bases/01-grob-opening.md
source_hash: "b6b653a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölüm boyunca $k$ bir cisimdir ve $n \ge 1$ olmak üzere $P = k[x_1, \dots, x_n]$'dir. Örneklerde değişkenler $x, y, z$'dir ve sıraları için $x > y > z$ yazarız. A4, Bölüm 11'i izleriz: bir *tek terimli*, $\alpha \in \mathbb{N}^n$ olmak üzere, katsayısı $1$ olan bir $x^\alpha = x_1^{\alpha_1} \cdots x_n^{\alpha_n}$ çarpımıdır. Bir *terim*, $c \in k$ sıfırdan farklı olmak üzere $c x^\alpha$'dır. Katsayıları arasında $0$ ve $\pm 1$'den başkası bulunan bir örnek, metin başka bir şey söylemedikçe, $\mathbb{Q}$ üzerindedir.

## Tek değişken

$k[x]$ içinde her ideal tek bir $g$ elemanıyla üretilir. $g \ne 0$ ise bölme, $r = 0$ ya da $\deg r < \deg g$ olmak üzere $f = qg + r$ verir. $r$ kalanı biriciktir ve ancak ve ancak $r = 0$ ise $f \in (g)$'dir. Bölmenin her adımı, $f$'den geriye kalanın baş terimini kaldırır.

## İki değişken

$f = x^2y + xy^2 + y^2$ olsun; onu $k[x, y]$ içinde $f_1 = xy - 1$ ve $f_2 = y^2 - 1$'e bölün. Önce dereceleri, sonra $x$'in kuvvetini karşılaştırırız. Demek ki $f_1$'in baş terimi $xy$, $f_2$'nin baş terimi $y^2$'dir. @fig:grob-opening içindeki gibi, baş terimi geriye kalanın baş terimini böldüğü her durumda $f_1$'i, yoksa $f_2$'yi kullanırız. Hiçbiri bölmüyorsa baş terim kalana taşınır. Üç çıkarma şunu verir:
$$ f = (x + y)(xy - 1) + 1 \cdot (y^2 - 1) + (x + y + 1) . $$ {#eq:grob-first}
Önce $f_2$ kullanılırsa $xy^2$ terimi $f_2$'ye gider ve sonuç şudur:
$$ f = (x + 1)(y^2 - 1) + x(xy - 1) + (2x + 1) . $$ {#eq:grob-second}
İki kalanda da $xy$'nin ya da $y^2$'nin bir katı yoktur, dolayısıyla bölmelerin hiçbiri sürdürülemez.

Yanlış giden neydi? İki denklemi birbirinden çıkarın. Kalanların farkı $y - x$'tir ve $I = (xy - 1, y^2 - 1)$ içindedir. Gerçekten de şu geçerlidir:
$$ x - y = y(xy - 1) - x(y^2 - 1) . $$ {#eq:grob-hidden}
Bu elemanın $x$ baş terimi $xy$'ye de $y^2$'ye de bölünmez. Demek ki bölme $x - y$'nin $I$ içinde olduğunu görmez ve onun kalanı $x - y$'nin kendisidir.

Çare, $x - y$'yi listeye eklemektir. $x - y$ ve $y^2 - 1$ ile $f$'nin kalanı, iki bölenin iki sırasında da, $2y + 1$'dir. Bu bölüm bunun nedenini ve herhangi bir ideal için eksik elemanların nasıl bulunacağını gösterir.

::: check chk:grob-opening
1. @eq:grob-second eşitliğini çarpımları açarak kontrol edin.
2. $f = x^2y + xy^2 + y^2$'yi $x - y$ ve $y^2 - 1$'e bölün ve $2y + 1$ kalanını bulun.
3. $2x + 1$, $\mathbb{Q}[x, y]$'nin $(xy - 1, y^2 - 1)$ idealinin içinde midir? İki üretecin de $0$ olduğu noktaları kullanın.
:::

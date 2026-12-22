---
title: "Noktası olmayan bir eğri"
source: content/A7-commutative-algebra/06-nullstellensatz/01-nlst-opening.md
source_hash: "be3ebbbe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ bir cisim ve $f_1, \dots, f_m \in k[x_1, \dots, x_n]$ olsun. Bu polinomların bir ortak sıfırı, $f_1(a) = \dots = f_m(a) = 0$ olan bir $a \in k^n$ noktasıdır. A4, @def:noeth-variety gösterimiyle ortak sıfırlar, $J = (f_1, \dots, f_m)$ idealinin $V(J)$ varyetesini oluşturur. Bu varyete ne zaman boştur?

## Sertifikalar

Bir neden bütünüyle cebirseldir. Şu koşulu sağlayan $g_1, \dots, g_m$ polinomlarının var olduğunu varsayalım:
$$ 1 = g_1 f_1 + g_2 f_2 + \dots + g_m f_m . $$ {#eq:nlst-certificate}
Bir $a$ ortak sıfırında sağ taraf $0$ olurdu, sol taraf ise $1$'dir. Demek ki ortak sıfır yoktur. @eq:nlst-certificate eşitliğine, sistemin çözümünün olmadığını gösteren bir sertifika deriz. Böyle bir sertifika ancak ve ancak $J$ halkanın tamamı ise vardır.

Örneğin $f_1 = xy - 1$ ile $f_2 = x$'in ortak sıfırı yoktur ve
$$ 1 = (-1) \cdot (xy - 1) + y \cdot x . $$ {#eq:nlst-first-certificate}

Çözümü olmayan her sistemin bir sertifikası var mıdır? Başka bir deyişle, her $J$ has ideali için $V(J) \neq \emptyset$ mudur?

## Gerçek sayılar üzerinde cevap hayırdır

$\mathbb{R}[x, y]$ içinde $f = x^2 + y^2 + 1$ olsun. $f$'nin sıfırdan farklı bir katının toplam derecesi en az $2$'dir, dolayısıyla $1 \notin (f)$ ve ideal hastır. Ama bütün gerçek $a$ ve $b$ için $f(a, b) \geq 1$'dir, dolayısıyla $V(f) = \emptyset$ olur (@fig:nlst-opening, sol).

$\mathbb{C}$ üzerinde birçok sıfır vardır, çünkü her $a \in \mathbb{C}$ için $y^2 = -1 - a^2$ denkleminin bir $y$ çözümü vardır.

Tek değişkenli durum, cisim üzerinde bir koşulun gerekli olduğunu gösterir. $k$ cebirsel kapalı değilse, $k$ içinde kökü olmayan ve sabit olmayan bir $f \in k[x]$ vardır (A5, @def:aclo-closed). O zaman $(f)$, $k[x]$'in, $k$ içinde sıfırı olmayan bir has idealidir. Nullstellensatz, bu tek koşulun her değişken sayısı için yeterli olduğunu söyler.

## Noktalar ve maksimal idealler

$V(J)$'nin bir $a$ noktası, $J$'yi içeren bir ideal verir: $a$'da sıfır olan bütün polinomların ideali. Bu ideal, örten olan $k[x_1, \dots, x_n] \to k$, $f \mapsto f(a)$ değerlendirme homomorfizmasının çekirdeğidir. Demek ki bir maksimal idealdir. $J$ has ideal ise bir $\mathfrak{m}$ maksimal idealinin içindedir (A4, @prop:rquo-maximal-exists). $J$'nin bir sıfırını bulmak için $\mathfrak{m}$'nin bir noktadan geldiğini bilmek yeter. $K = k[x_1, \dots, x_n]/\mathfrak{m}$ bölüm halkası, $k$'yi içeren bir cisimdir ve halka olarak $k$ ile değişkenlerin $a_1, \dots, a_n$ görüntüleri tarafından üretilir. $(a_1, \dots, a_n) \in K^n$ noktası $J$'nin bir ortak sıfırıdır, ama koordinatları daha büyük olan $K$ cismindedir. Her şey $K$'nin ne kadar büyük olabileceğine bağlıdır.

Sıradaki kısım $K$'nin $k$'nin sonlu bir genişlemesi olduğunu ispatlar.

::: check chk:nlst-opening
1. $x^2 + y^2 - 1$ ile $x^2 + y^2 - 4$'ün $\mathbb{Q}$ üzerinde ortak sıfırı olmadığını gösteren bir sertifika bulun.
2. $x^2 + y^2 - 1$ ile $x - 2$'nin gerçek ortak sıfırı olmadığını gösterin. Gerçek katsayılı bir sertifika var mıdır?
3. $\mathbb{Q}[x]$'in, $\mathbb{Q}$ içinde sıfırı olmayan bir has idealini ve $\mathbb{F}_2[x]$'in, $\mathbb{F}_2$ içinde sıfırı olmayan bir has idealini bulun.
:::

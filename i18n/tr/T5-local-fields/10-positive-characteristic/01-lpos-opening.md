---
title: "İki sütun"
source: content/T5-local-fields/10-positive-characteristic/01-lpos-opening.md
source_hash: "b93b9c54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki global cisim arasındaki sözlük şudur.

| Sayılar | Polinomlar |
| --- | --- |
| $\mathbb{Z}$ halkası | $A = \mathbb{F}_q[t]$ halkası |
| $\mathbb{Q}$ cismi | $F = \mathbb{F}_q(t)$ cismi |
| $\pm1$ birimleri | $\mathbb{F}_q^\times$ birimleri |
| pozitif bir sayı | monik bir polinom |
| bir $p$ asal sayısı | monik indirgenemez bir $P$ polinomu |
| $\lvert n \rvert$, $\mathbb{Z}/n$'nin eleman sayısı | $\lvert a \rvert = q^{\deg a}$, $A/(a)$'nın eleman sayısı |
| $\mathbb{R}$ | $F_\infty = \mathbb{F}_q((1/t))$ |
| $\mathbb{Q}_p$ | $d = \deg P$ ile $F_P \cong \mathbb{F}_{q^d}((X))$ |

**Aynı olan nedir?** Sıfırdan farklı her eleman, bir birim ile asalların bir çarpımının çarpımıdır. Tamlamalar yerel kompakttır ve bir elemanın bütün normalleştirilmiş mutlak değerlerinin çarpımı $1$'dir (@prop:labs-product-formula). İki sütunda da $\lvert ab \rvert = \lvert a \rvert\lvert b \rvert$'dir.

**Daha kolay olan nedir?** Arşimetçi yer yoktur. Bir polinomun türevi vardır ve $\lvert a + b \rvert \leq \max(\lvert a \rvert, \lvert b \rvert)$ toplamları zararsız kılar. Ayrıca hata terimi olmadan sayabiliriz.

::: example ex:lpos-primes (Asalları saymak)
$\lvert a \rvert = q^n$ olan tam olarak $q^n$ monik $a$ polinomu vardır. $x$'ten $2x$'e kadar olan sayılar için böyle bir sayımın bir yuvarlama hatası vardır. $q = 3$ olsun. Derecesi $2$ olan monik polinomlar dokuz tanedir. Bunların üçü $t$, $t + 1$ ve $t + 2$'nin kareleridir, üçü de bunlardan iki farklı olanın çarpımıdır. Demek ki üçü indirgenemezdir:
$$ t^2 + 1 , \qquad t^2 + t + 2 , \qquad t^2 + 2t + 2 . $$
Genel olarak derecesi $2$ olan $\frac{q^2 - q}2$ monik indirgenemez polinom vardır. @sec:lpos-zeta kısmı onları her derecede sayar. Asal sayılar için, bu türden her formülün bir hata terimi ya da sonsuz sayıda terimi vardır.
:::

**Yeni olan nedir?** $F$ cisminin karakteristiği $p$'dir ve $x \mapsto x^p$ bir homomorfizmadır. Üç olgu hemen çıkar.

1. $\mathbb{F}_q((t))$'nin, $p$-inci kökü olmayan ve kökünün eklenmesi ayrılamaz bir genişleme veren bir elemanı vardır.
2. $y^p - y = a$ denklemi $y^p = a$'nın yerini alır ve sonsuz sayıda sağ taraf farklı cisimler verir.
3. $\sum \frac{x^n}{n!}$ serisi anlamsızdır ve logaritma yoktur. $u \equiv 1$ olan birimlerin grubunun bir kafesten çok daha büyük olduğunu @sec:lcdv-units kısmında gördük.

::: example ex:lpos-seven-or-more (Yedi kuadratik genişleme ya da sonsuz sayıda)
$\mathbb{Q}_2$ cisminin yedi kuadratik genişlemesi vardır; $1$'in sınıfı dışında $\mathbb{Q}_2^\times/\mathbb{Q}_2^{\times2}$'nin her sınıfı için bir tane. Diferentlerinin üsleri $0, 2, 2, 3, 3, 3, 3$'tür (@ex:ldif-seven-quadratic). $\mathbb{F}_2((t))$ cisminin kalan sınıfı cismi aynıdır. Şu denklemlerin kökleri,
$$ y^2 + y = t^{-1} , \qquad y^2 + y = t^{-3} , \qquad y^2 + y = t^{-5} , \qquad \dots $$
@ex:ldif-characteristic-p gereğince, üsleri $2, 4, 6, \dots$ olan kuadratik genişlemeler verir. Demek ki bunların hiçbir ikisi eşit değildir ve sonu yoktur.
:::

::: check chk:lpos-opening
1. $q = 3$ için $A/(t^3 + t)$'nin kaç elemanı vardır? Bunların kaçı birimdir?
2. $t$ ve $\infty$'daki mutlak değeri ne olursa olsun, öteki bütün yerlerde mutlak değeri $1$ olan bütün $f \in \mathbb{F}_5(t)^\times$'leri bulun. $5$ ve $\infty$ yerleriyle $\mathbb{Q}$ için benzeri nedir?
3. Türevi $0$ olan ve sabit olmayan bir $a \in \mathbb{F}_p[t]$ polinomu verin. $\mathbb{F}_p[t]$'deki hangi polinomların türevi $0$'dır?
:::

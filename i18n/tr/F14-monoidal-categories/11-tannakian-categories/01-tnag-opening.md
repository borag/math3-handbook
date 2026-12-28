---
title: Her cebir için bir grup
source: content/F14-monoidal-categories/11-tannakian-categories/01-tnag-opening.md
source_hash: "b9d8fdee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elemanları $a, b, c, d$ olan bir matris, $ad - bc = 1$ ise $\operatorname{SL}_2$'nin içindedir. Bu, herhangi bir değişmeli halkanın elemanları için anlamlıdır. O hâlde $\operatorname{SL}_2$ hangi gruptur?

Bir $K$ cismi seçip sabit tutun. Bu bölümde $K$ üzerinde bir cebir birleşmelidir ve bir birimi vardır; $\mathsf{CAlg}_K$ ise $K$ üzerindeki değişmeli cebirlerin ve onların homomorfizmalarının kategorisidir. $\mathsf{CAlg}_K$'deki bir $R$ için $\operatorname{SL}_2(R)$, $R$ üzerindeki, determinantı 1 olan $2 \times 2$ matrislerin grubu olsun. Şunu tanımlayın:
$$ H = K[a, b, c, d] / (ad - bc - 1) . $$
Bir $H \to R$ cebir homomorfizması, $R$'nin $ad - bc = 1$ olan dört elemanının $a, b, c, d$ için seçilmesidir. Demek ki kümeler olarak
$$ \operatorname{SL}_2(R) = \operatorname{Hom}(H, R) $$ {#eq:tnag-sl2-points}
olur; burada Hom, $\mathsf{CAlg}_K$ içinde alınır. Bir tek $H$ cebiri bütün $\operatorname{SL}_2(R)$ gruplarını saklar.

::: example ex:tnag-sl2 ($\operatorname{SL}_2$'nin grup işlemi cebirinin içinde)
$H$'nin $a, b, c, d$ elemanları fonksiyonlardır: $a(g)$, $g$ matrisinin 1. satır ve 1. sütundaki elemanıdır. Matris çarpımı $a(gh) = a(g) a(h) + b(g) c(h)$ olduğunu söyler. Bunu, $g$'nin fonksiyonları solda, $h$'nin fonksiyonları sağda olmak üzere, $H \otimes H$'nin bir elemanı olarak yazarız. Bu, *koçarpımı* verir:
$$ \begin{aligned} \Delta(a) &= a \otimes a + b \otimes c , & \Delta(b) &= a \otimes b + b \otimes d , \\ \Delta(c) &= c \otimes a + d \otimes c , & \Delta(d) &= c \otimes b + d \otimes d . \end{aligned} $$ {#eq:tnag-sl2-coproduct}
Bu dört eleman, $H \otimes H$ değişmeli cebiri üzerinde, determinantı 1 olan iki matrisin çarpımının elemanlarıdır. Demek ki $\Delta(a) \Delta(d) - \Delta(b) \Delta(c) = 1$ olur ve $\Delta$ bir $H \to H \otimes H$ homomorfizmasıdır. Birim matris $\varepsilon(a) = \varepsilon(d) = 1$ ve $\varepsilon(b) = \varepsilon(c) = 0$ verir. Ters matris $S(a) = d$, $S(b) = -b$, $S(c) = -c$, $S(d) = a$ antipodunu verir. Örneğin $\sum S(a_1) a_2 = S(a) a + S(b) c = da - bc = 1 = \varepsilon(a)$ olur.
:::

Demek ki $H$ bir değişmeli Hopf cebiridir ve onun üç dönüşümü grubun çarpımı, birim elemanı ve tersidir.

## Cisim üzerindeki noktalar neden yetmez

$K = \mathbb{F}_2$'yi ve sonlu boyutlu, $\mathbb{Z}$-dereceli $V = \bigoplus_n V_n$ uzaylarının kategorisini alın. Doğal olan ve $\otimes$'i koruyan bir $\theta_V \colon V \to V$ doğrusal dönüşümleri ailesi, $t_0 = 1$ ve $t_{m + n} = t_m t_n$ olmak üzere, her $n$ derecesi üzerinde bir $t_n$ sayısıdır. Demek ki bir tersinir $t$ elemanı için $t_n = t^n$ olur. $\mathbb{F}_2$ üzerinde tek tersinir eleman $1$'dir. Bu ailelerin grubu aşikârdır ve kategori, uzayların kategorisi değildir.

Şimdi $\theta_V$, bir $R$ cebiri için $V \otimes R$'nin $R$-doğrusal bir dönüşümü olsun. Aynı hesap $t \in R^\times$ verir. Büyük bir $R$ için $R^\times$ grubu bütün dereceleri görür. $R \mapsto R^\times$ kuralı, bu bölümün anlamında bir gruptur. Hiçbir sonlu grubun bu kategorisi yoktur, çünkü kategorinin sonsuz sayıda basit nesnesi vardır.

İhtiyacımız olan gruplar, $\operatorname{SL}_2$ gibi, polinom denklemleriyle verilir ya da böyle grupların limitleridir. Bu limitlere *pro-cebirsel grup* da denir. @sec:tnag-main-theorem kısmındaki ana teorem, başka grupların ortaya çıkmadığını söyler.

::: check chk:tnag-opening
1. $H$ içinde $\sum S(b_1) b_2 = \varepsilon(b)$ olduğunu kontrol edin.
2. $\operatorname{SL}_2(\mathbb{F}_2)$'nin kaç elemanı vardır? $e^2 = 0$ olmak üzere, hangi $1 + eN$ matrisleri $\operatorname{SL}_2(\mathbb{F}_2[e])$'nin içindedir?
3. $K = \mathbb{F}_3$ için bu kısımdaki $\theta$ ailelerini bulun.
:::

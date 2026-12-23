---
title: "Paydasında sonlu sayıda asal olan birimler"
source: content/T2-algebraic-number-theory/07-unit-theorem/07-unth-s-units.md
source_hash: "1305d502"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$'de birimler yalnızca $1$ ve $-1$'dir. Paydalarda $2$ asalına izin verirsek $2, \frac12, 4, \frac14, \dots$ de birim olur. Yeni birimler sınıf grubuyla bulunur ve o zaman birim teoremi daha büyük bir rankla yeniden geçerlidir.

## S-birimler grubu

$S$, $\mathcal{O}_K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun. Bölüm 6, [[s-integers|S-tam sayıların]] $\mathcal{O}_{K,S}$ halkasını tanımlar (@def:fcls-s-integers): $\alpha = 0$ olan ya da bütün $\mathfrak{p} \notin S$ asalları için $v_{\mathfrak{p}}(\alpha) \geq 0$ olan $\alpha \in K$ elemanları.

::: definition def:unth-s-unit (S-birim)
$\mathcal{O}_{K,S}$ halkasının bir birimine $K$'nin bir **S-birim**i (S-unit) denir. Bu, her $\mathfrak{p} \notin S$ asalı için $v_{\mathfrak{p}}(u) = 0$ olan bir $u \in K^{\times}$ elemanıdır. $S$-birimlerin grubu $\mathcal{O}_{K,S}^{\times}$ diye yazılır.
:::

::: lean def:unth-s-unit
:::

Başka bir deyişle, $(u)$ ideali, $S$'deki asalların üsleri $\mathbb{Z}$'de olan kuvvetlerinin bir çarpımıdır. $K = \mathbb{Q}$ ve $S = \{2, 3\}$ için $S$-birimler $\pm2^a3^b$ sayılarıdır. $S = \emptyset$ için bunlar $K$'nin birimleridir.

::: theorem thm:unth-s-units (S-birimler için birim teoremi) {lean="none: Mathlib does not have the theorem on S-units, whose proof extends the unit theorem by the primes in S"}
$K$, imzası $(r_1, r_2)$ olan bir sayı cismi ve $S$, $\mathcal{O}_K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun. O zaman şu geçerlidir:
$$ \mathcal{O}_{K,S}^{\times} \cong \mu_K \times \mathbb{Z}^{r_1+r_2-1+\lvert S\rvert} . $$
:::

::: proof
$S = \{\mathfrak{p}_1, \dots, \mathfrak{p}_s\}$ olsun. Şu dönüşüm bir homomorfizmadır:
$$ v \colon \mathcal{O}_{K,S}^{\times} \to \mathbb{Z}^s, \qquad v(u) = (v_{\mathfrak{p}_1}(u), \dots, v_{\mathfrak{p}_s}(u)) $$
$v(u) = 0$ ise $u$'nun bütün değerlemeleri $0$'dır, dolayısıyla $(u) = (1)$'dir ve $u$, $\mathcal{O}_K$'nin bir birimidir. Demek ki çekirdek $\mathcal{O}_K^{\times}$'tir. Görüntü için $h = h_K$ sınıf sayısı olsun (@def:fcls-class-number). @thm:fcls-finite gereğince sonludur. $\mathfrak{p}_i$'nin sınıfının mertebesi $h$'yi böler, dolayısıyla $\mathfrak{p}_i^h = (\pi_i)$ esastır. Buradan $\pi_i$ bir $S$-birimdir ve $v(\pi_i)$, $i$-inci standart vektörün $h$ katıdır. Demek ki $h\mathbb{Z}^s \subseteq v(\mathcal{O}_{K,S}^{\times}) \subseteq \mathbb{Z}^s$ olur. A3, @thm:fab-subgroup-free gereğince görüntü serbesttir ve rankı $s$'dir.

Görüntüleri $v(\mathcal{O}_{K,S}^{\times})$'in bir tabanı olan $\eta_1, \dots, \eta_s$ $S$-birimlerini seçin. Her $u$ $S$-birimi için $v(u) = \sum_il_iv(\eta_i)$ olan biricik $l_i$ tam sayıları vardır. O zaman $u\eta_1^{-l_1}\cdots\eta_s^{-l_s}$, $\mathcal{O}_K^{\times}$ çekirdeğindedir. Demek ki $\mathcal{O}_{K,S}^{\times} \cong \mathcal{O}_K^{\times} \times \mathbb{Z}^s$'dir ve birinci çarpanı @thm:unth-dirichlet verir.
:::

İspat, üreteçlerin nasıl bulunacağını gösterir: temel birimler ve görüntünün bir tabanının her vektörü için bir $S$-birim. Görüntü ancak ve ancak $S$'deki her asal esas ise $\mathbb{Z}^s$'nin tamamıdır.

::: example ex:unth-s-units (İki S-birimler grubu)
1. $K = \mathbb{Q}(\sqrt2)$ olsun ve $S$, $(\sqrt2)$'den ve $7$'nin üstündeki iki asaldan, yani $(3 + \sqrt2)$ ve $(3 - \sqrt2)$'den oluşsun. Hepsi esastır. Demek ki $S$-birimler $\pm(1 + \sqrt2)^a(\sqrt2)^b(3 + \sqrt2)^c(3 - \sqrt2)^d$'dir ve rank $4$'tür.
2. $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$ ile $K = \mathbb{Q}(\sqrt{-5})$ ve $S = \{\mathfrak{p}_2\}$ olsun. Rank $0 + 1$'dir. $\mathfrak{p}_2$ ideali esas değildir, çünkü $x^2 + 5y^2 = 2$'nin tam sayılarda çözümü yoktur. Ama $\mathfrak{p}_2^2 = (2)$'dir. Demek ki görüntü $2\mathbb{Z}$'dir ve $S$-birimler $\pm2^a$'dır.
:::

$K = \mathbb{Q}$ için, @fig:unth-s-units içindeki gibi, grubu çizebiliriz. $(\log\lvert u\rvert, v_2(u), v_3(u))$ vektörü son iki koordinatıyla belirlenir. Demek ki $S = \{2, 3\}$ için pozitif $S$-birimler $\mathbb{Z}^2$'nin noktalarıdır.

::: figure fig:unth-s-units {fig=t2-unth-s-units width=0.72}
$S = \{2, 3\}$ için $\mathbb{Q}$'nun $2^a3^b$ pozitif $S$-birimleri, rankı $2$ olan bir kafesin $(a, b)$ noktaları olarak. $a\log2 + b\log3 = 0$ doğrusu üzerinde $2^a3^b$ sayısı $1$ olurdu. Orijinden başka hiçbir nokta onun üzerinde değildir. İşaretli $(3, 0)$ ve $(0, 2)$ noktaları, doğrunun birbirine yakın iki paraleli üzerindeki $8$ ve $9$'dur.
:::

## $x + y = 1$ denklemi

Şeklin $8$ ve $9$ noktaları, farkı $1$ olan $S$-birimlerdir. Bu ne sıklıkta olur? $8 + 1 = 9$'u $9$'a böler ve $x + y = 1$'in bir çözümünü elde ederiz. Şu denkleme **S-birim denklemi** (S-unit equation) denir:
$$ x + y = 1, \qquad x, y \in \mathcal{O}_{K,S}^{\times} . $$ {#eq:unth-s-unit-equation}
Birçok soru ona götürür, çünkü birimlerin $0$ olan bir toplamı bunlardan birine bölünebilir.

::: example ex:unth-two ($K = \mathbb{Q}$, $S = \{2\}$ durumu)
$x + y = 1$ olmak üzere $x = \pm2^a$ ve $y = \pm2^b$ olsun. İkisi de pozitifse ikisi de $1$'den küçüktür. Demek ki ikisi de en çok $\frac12$'dir ve $x = y = \frac12$ olur. Biri, diyelim ki $y$, negatifse $x = 1 + \lvert y\rvert$ ve $2^a = 1 + 2^b$ olur. Demek ki $2^a > 1$, çift sayı olan bir tam sayıdır, $2^b$ tek sayıdır ve $b = 0$, $a = 1$'dir. Çözümler şunlardır:
$$ (\tfrac12, \tfrac12), \quad (2, -1), \quad (-1, 2) . $$
:::

::: proposition prop:unth-two-three ($S = \{2, 3\}$ durumu) {lean="none: the 21 solutions for the primes 2 and 3 need a full case analysis that Mathlib does not have"}
$S = \{2, 3\}$ için $x + y = 1$ denkleminin $\mathbb{Q}$'nun $S$-birimlerinde tam olarak $21$ $(x, y)$ çözümü vardır. Bunlar,
$$ 1 + 1 = 2, \qquad 1 + 2 = 3, \qquad 1 + 3 = 4, \qquad 1 + 8 = 9 $$
biçimindeki dört eşitliği terimlerinden birine böldüğümüzde ve işaretleri değiştirdiğimizde elde edilir.
:::

İspat @exr:unth-two-three alıştırmasıdır. Ortak çarpanlar çıkarıldıktan sonra $2^a - 3^b = \pm1$'i çözmek gerekir ve bu yalnızca denklikler ve bir çarpanlara ayırma ister. Örneğin $1 + 8 = 9$ şu altı çözümü verir: $(\frac19, \frac89)$, $(\frac89, \frac19)$, $(9, -8)$, $(-8, 9)$, $(\frac98, -\frac18)$ ve $(-\frac18, \frac98)$.

Daha büyük cisimler ve $S$ kümeleri için böyle temel argümanlar yetmez. Ama sonluluk geneldir.

::: theorem thm:unth-s-unit-equation (Sonluluk, ispatsız ifade edildi) {lean="none: the finiteness of the S-unit equations needs the theory of Baker or of Schmidt, which Mathlib does not have"}
$K$ bir sayı cismi ve $S$, $\mathcal{O}_K$'nin sıfırdan farklı asallarının sonlu bir kümesi olsun. $x + y = 1$ denkleminin $K$'nin $S$-birimlerinde yalnızca sonlu sayıda çözümü vardır.
:::

Siegel'in 1921 tarihli çalışması $K$'nin birimleri durumunu verir [@siegel1921a] ve Mahler 1933'te herhangi bir $S$ ile $K = \mathbb{Q}$'yu ele aldı [@mahler1933]. [@evertsegyory2013] kitabının girişinin açıkladığı gibi, genel durum Parry'nin 1950 tarihli bir teoreminden çıkar [@parry1950]. Onu kullanmıyoruz. İlk ispatlar çözümlerin büyüklüğü için bir sınır vermez, dolayısıyla hepsini bulmak için bir yöntem de vermez. Sonraki ispatlar verir. $S$ kümesi sabit tutulmalıdır. Her $x \neq 0, 1$ rasyonel sayısı, sonlu bir $S$ kümesi için bir $x + (1 - x) = 1$ çözümü verir.

::: check chk:unth-s-units
1. $S$, $2$ ve $5$'in üstündeki bütün asallardan oluştuğunda $K = \mathbb{Q}(\sqrt[3]2)$ için $S$-birimler grubunun rankını bulun.
2. $K = \mathbb{Q}(\sqrt{-5})$ olsun ve $S$, $3$'ün üstündeki iki asaldan oluşsun. $S$-birimlerin üreteçlerini bulun.
3. $S = \{2, 3\}$ için $x + y = 1$'in hangi çözümleri $1 + 1 = 2$ ve $1 + 2 = 3$'ten gelir?
:::

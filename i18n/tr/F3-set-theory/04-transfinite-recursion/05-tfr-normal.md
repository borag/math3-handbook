---
title: Normal fonksiyonlar ve sabit noktalar
source: content/F3-set-theory/04-transfinite-recursion/05-tfr-normal.md
source_hash: "02a2a662"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özyinelemenin tanımladığı ordinaller üzerindeki birçok fonksiyonun iki özelliği vardır: kesin artandırlar ve bir limitte önceki değerlerin supremumunu alırlar. Bu tür fonksiyonların sabit noktaları vardır ve sabit noktalar kitabın geri kalanında sık sık karşımıza çıkar. Bölüm 5'teki $\varepsilon$-sayıları $\alpha \mapsto \omega^\alpha$ fonksiyonunun sabit noktalarıdır ve Bölüm 9'da bir normal fonksiyonun sabit noktaları kapalı sınırsız kümeler verir.

## Normal fonksiyonlar

::: definition def:tfr-normal (Normal fonksiyon)
Ordinallerden ordinallere giden bir $f$ sınıf fonksiyonu aşağıdaki koşulları sağlıyorsa ona **normal fonksiyon** (normal function) denir:

1. kesin artandır: $\alpha < \beta$ ise $f(\alpha) < f(\beta)$;
2. süreklidir: her $\lambda$ limit ordinali için $f(\lambda) = \sup_{\beta < \lambda} f(\beta)$.
:::

::: lean def:tfr-normal
:::

Sürekli sözcüğünün bir nedeni vardır: ordinaller üzerindeki sıralama topolojisinde 2. koşul olağan anlamda süreklilik demektir. @fig:tfr-normal içindeki resim, gerçek doğru üzerinde bir normal fonksiyon modeli gösterir: sıçraması olmayan, köşegenin üstünde ya da köşegen üzerinde kalan artan bir grafik.

::: figure fig:tfr-normal {fig=f3-tfr-normal width=0.6}
Gerçek doğru üzerinde çizilmiş bir $f$ normal fonksiyonu modeli. Renkli grafiği yükselir ve sıçraması yoktur. @ex:tfr-increasing gereğince $y = \alpha$ köşegeninin üstünde ya da köşegen üzerindedir. Köşegene sabit noktalarda değer, yani $f(\beta) = \beta$ olduğu yerlerde.
:::

::: example ex:tfr-normal-examples (Normal mi, değil mi)
1. Her $\gamma$ ordinali için @ex:tfr-ordinal-sum içindeki $\alpha \mapsto \gamma + \alpha$ dönüşümü normaldir. Limit kuralı gereğince süreklidir. $\beta$ üzerinde @prop:tfr-induction-three ile kesin artan olduğu gösterilir. Bütün $\alpha < \beta$ için $\gamma + \alpha < \gamma + \beta$ önermesi $0$'da doğrudur. $\gamma + \beta < (\gamma + \beta) + 1$ olduğundan $\beta + 1$'e geçer. Her $\alpha < \lambda$ için $\alpha + 1 < \lambda$ ve $\gamma + \alpha < \gamma + (\alpha + 1) \le \gamma + \lambda$ olduğundan bir $\lambda$ limitine de geçer.
2. Ardıl dönüşümü $\alpha \mapsto \alpha + 1$ kesin artandır ama normal değildir. $\omega$ limitinde $\sup_{n < \omega} (n + 1) = \omega$ iken $\omega$'daki değer $\omega + 1$'dir.
3. $\alpha \mapsto \alpha$ birim fonksiyonu normaldir ve her ordinal bir sabit noktadır.
:::

@ex:tfr-increasing gereğince bir $f$ normal fonksiyonu için her $\alpha$'da $\alpha \le f(\alpha)$ olur. Sabit nokta, $f(\beta) = \beta$ olan bir $\beta$ ordinalidir; grafiğin köşegenle buluştuğu yerdir.

## Sabit nokta teoremi

::: theorem thm:tfr-fixed-point (Normal fonksiyonların sabit noktaları)
$f$ bir normal fonksiyon ve $\alpha$ bir ordinal olsun.

1. $\beta = \sup_{n < \omega} f^n(\alpha)$ ordinali $f$'nin bir sabit noktasıdır ve $\alpha$'dan büyük ya da $\alpha$'ya eşit en küçük sabit noktadır.
2. $f$'nin sabit noktalarından oluşan boş olmayan bir kümenin supremumu da bir sabit noktadır.

Demek ki $f$'nin sabit noktaları, üst sınırı olmayan ve kümelerin supremumları altında kapalı olan bir sınıf oluşturur.
:::

::: lean thm:tfr-fixed-point
:::

Madde 1'in ispatının fikri şudur; @fig:tfr-fixed-point-chain içindeki resim onu gösterir. $\alpha \le f(\alpha) \le f^2(\alpha) \le \dots$ yinelemeleri @ex:tfr-increasing gereğince yükselir. İkisi eşitse, örneğin $f^{n+1}(\alpha) = f^n(\alpha)$ ise $f^n(\alpha)$ bir sabit noktadır ve dizi orada durur. Değilse yinelemeler kesin artar ve onların $\beta$ supremumu bir limittir. O zaman süreklilik şunu verir:
$$ f(\beta) = \sup_{\gamma < \beta} f(\gamma) = \sup_{n < \omega} f(f^n(\alpha)) = \sup_{n < \omega} f^{n+1}(\alpha) = \beta . $$
Ortadaki eşitlik geçerlidir, çünkü her $\gamma < \beta$ bir $f^n(\alpha)$'nın altındadır. @exr:tfr-fixed-point-proof alıştırmasında ayrıntıları kontrol edecek, $\beta$'nın $\alpha$'ya eşit ya da ondan büyük en küçük sabit nokta olduğunu ispatlayacak ve madde 2'yi ispatlayacaksınız.

::: figure fig:tfr-fixed-point-chain {fig=f3-tfr-fixed-point-chain width=0.62}
Gerçek doğru üzerindeki bir modelde, $\alpha$, $f(\alpha)$, $f(f(\alpha))$ ve devamı yinelemeleri; $f$'nin grafiği ile köşegen arasında bir merdiven olarak çizilmiştir. Yinelemeler yükselir ve supremumları olan $\beta$'ya doğru sıklaşır. Grafik köşegenle orada buluşur: $f(\beta) = \beta$.
:::

Teoremin 2. maddesi, sabit noktalardan oluşan bir kümenin supremumunu kullanır. Sabit noktalar bir küme oluşturmaz: madde 1 gereğince her ordinalin üstünde bir tane vardır, bu yüzden @prop:wo-bounded gereğince bir öz sınıf oluştururlar.

## $\alpha \mapsto \omega + \alpha$ fonksiyonunun ilk sabit noktası

$f(\alpha) = \omega + \alpha$ olsun; @ex:tfr-normal-examples gereğince bu bir normal fonksiyondur. @thm:tfr-fixed-point gereğince en küçük sabit noktası $\beta = \sup_n f^n(0)$'dır. Yinelemeler şunlardır:
$$ 0 , \quad \omega , \quad \omega + \omega = \omega \cdot 2 , \quad \omega + \omega \cdot 2 = \omega \cdot 3 , \quad \dots $$
Burada $\omega \cdot k$, Bölüm 3'teki gibi, $\omega$'nın art arda dizilmiş $k$ kopyasının sıra tipidir ve $\omega + \omega \cdot k = \omega \cdot (k + 1)$, öne eklenen bir kopya daha demektir. Yani $\beta = \sup_k \omega \cdot k$. @fig:wo-lex-plane düzlem resminde $\omega \cdot k$, ilk $k$ satırın noktalarından oluşan kümedir ve supremum, sözlük sıralamasındaki $\omega \times \omega$'nın tamamıdır, yani $\omega^2$ ordinalidir.

Demek ki $\omega + \beta = \beta$ olan en küçük ordinal $\beta = \omega^2$'dir. Daha küçük hiçbir ordinal sabit nokta değildir. $\gamma < \omega^2$ olsun ve $k$, $\gamma < \omega \cdot (k + 1)$ olan en küçük sayı olsun. O zaman $\omega \cdot k \le \gamma$ olur ve $f$ artan olduğundan $f(\gamma) \ge f(\omega \cdot k) = \omega \cdot (k + 1) > \gamma$ bulunur. Bölüm 5'teki aritmetikle $f$'nin sabit noktalarının tam olarak $\beta \ge \omega^2$ olan ordinaller olduğunu gösterebilirsiniz.

::: check chk:tfr-normal
1. $\alpha \mapsto \alpha + 2$ normal midir? $\alpha < \omega$ için $f(\alpha) = \alpha$ ve $\alpha \ge \omega$ için $f(\alpha) = \alpha + 1$ olan dönüşüm normal midir?
2. $f(\alpha) = \omega + \alpha$ için $n \le 3$ olmak üzere $f^n(1)$ yinelemelerini hesaplayın. Supremumları nedir?
3. Yinelemeler kesin arttığında $\beta = \sup_n f^n(\alpha)$ neden bir limit ordinalidir?
:::

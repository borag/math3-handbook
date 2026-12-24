---
title: "Hasse-Minkowski teoremi"
source: content/T5-local-fields/12-hasse-minkowski/index.md
source_hash: "8f27dcca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$5x^2 + 7y^2 = 13z^2$ denkleminin tam sayılarda sıfırdan farklı bir çözümü var mıdır? Bir arama birkaç adımdan sonra $(3, 1, 2)$'yi bulur. Ama hiçbir şey bulmayan bir arama hiçbir şey ispatlamaz. $3x^2 + 5y^2 = 7z^2$ için bir yıl boyunca arayabilirsiniz. Daha iyi bir yol vardır. Soruyu $\mathbb{R}$'de ve $\mathbb{Q}_p$ cisimlerinde soruyoruz; orada Bölüm 11 onu birkaç işaretle cevaplar. Bu bölümün teoremi, bu cisimlerdeki cevapların, bu türden her kuadratik denklem ve herhangi bir sayıda değişken için, $\mathbb{Q}$'daki soruyu belirlediğini söyler.

::: figure fig:lhmk-opening {fig=t5-lhmk-opening width=0.73}
$5X^2 + 7Y^2 = 13$ eğrisi ve $z \leq 13$ olan $(x/z, y/z)$ rasyonel noktaları. $(3, 1, 2)$ çözümü $(\frac32, \frac12)$ noktasını ve onun üç ayna görüntüsünü verir. @sec:lhmk-opening, bir noktanın ötekilerin hepsini nasıl verdiğini gösterir.
:::

@fig:lhmk-opening küçük çözümlerin ne kadar seyrek olduğunu gösterir. Teorem, $\mathbb{Q}$ için Minkowski'nin, bütün sayı cisimleri için Hasse'nindir. Onu üç araçla ispatlıyoruz. Birincisi Hilbert'in bir formülüdür: işaretlerin bütün yerler üzerinden çarpımı $1$'dir. Bu, Gauss'un karşılıklılık yasasının yeni bir biçimidir. İkincisi, aritmetik dizilerdeki asallar üzerine Dirichlet teoremidir. Üçüncüsü zayıf yaklaşımdır. Bunlarla, her yerde verilen bir biçimde davranan bir rasyonel sayı kuruyoruz.

Sonra teoremi kullanıyoruz. Teorem, bir formun hangi sayıları temsil ettiğini ve iki formun ne zaman denk olduğunu söyler. $4^a(8b + 7)$ biçiminde olmayan bir sayının üç karenin toplamı olduğunu ispatlar. Sonunda sınıra bakıyoruz. Derecesi $4$ olan denklemler için ilke geçersizdir ve bunu bir denklem için ispatlıyoruz. $\mathbb{Z}$ üzerindeki kuadratik formlar için de, betimleyebileceğimiz bir biçimde, geçersizdir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir koniğin hiçbir noktasının olmadığı bütün yerleri bulmak ve bunların sayısının çift sayı olmasını kullanmak;
- $\mathbb{Q}$ üzerindeki bir kuadratik formun rasyonel bir sıfırı olup olmadığına karar vermek ve bir konik için böyle bir sıfır bulmak;
- bir formun bir sayıyı temsil edip etmediğine ve iki formun $\mathbb{Q}$ üzerinde denk olup olmadığına karar vermek;
- $x^2 + y^2 + z^2 = n$'nin rasyonel bir çözümünü tam sayılarda bir çözüme dönüştürmek;
- bir denklemin her yerde çözümleri olduğunu ve $\mathbb{Q}$'da hiç çözümü olmadığını ispatlamak;
- $\mathbb{Q}$ üzerinde, bütün $\mathbb{Z}_p$'ler üzerinde ve $\mathbb{Z}$ üzerinde denklik arasındaki farkı açıklamak.

## Ön koşullar

Bölüm 11'den Hilbert sembolü ve formülleri (@def:lqfm-symbol, @thm:lqfm-formulas), Hasse değişmezi (@def:lqfm-hasse) ve formların sıfırları ve sınıfları üzerine sonuçlar (@thm:lqfm-isotropy, @thm:lqfm-classification) gerekir. Bölüm 1'den zayıf yaklaşım (@thm:labs-weak-approximation) gerekir. T1'den kuadratik karşılıklılık (@thm:rcp-reciprocity), T2'den ise konikler üzerine teorem (@thm:padl-ternary) ve Dirichlet teoremi (@thm:dzet-dirichlet) gerekir.

Bu bölümde $v$, $\mathbb{Q}$'nun bir yeridir. Bir $p$ asalıdır ya da $v = \infty$'dur ve $\mathbb{Q}_\infty = \mathbb{R}$'dir. Bir formun bir *sıfırı*, $Q(x) = 0$ olan bir $x \neq 0$ vektörüdür ve bir sıfırı olan bir form izotroptur. $\mathbb{Q}$ üzerindeki bir $Q$ formu, her $\mathbb{Q}_v$ üzerinde de bir formdur. $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$'deki diskriminantı için $d(Q)$, $\mathbb{Q}_v$ üzerindeki Hasse değişmezi için $\varepsilon_v(Q)$ yazıyoruz. $v = \infty$ için bu, sembollerin aynı çarpımıdır. $s$ negatif elemanı olan bir form için bu $(-1)^{s(s - 1)/2}$'dir, dolayısıyla @thm:form-sylvester gereğince yalnızca forma bağlıdır. @eq:lqfm-hasse-sum kuralı onun için de geçerlidir. $\langle a_1, \dots, a_n \rangle$ ile, $a_i \neq 0$ olan $a_1x_1^2 + \dots + a_nx_n^2$ formunu kastediyoruz.

---
title: Teknikler ve has olmayan integraller
source: content/N1-calculus/12-techniques/index.md
source_hash: "1150f44c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 11, bir integralin hesaplanmasını bir ters türev aramaya indirgedi ve bu arama için iki araç verdi: kısmi integrasyon ve değişken değiştirme. Bu bölüm bu araçları işe koşar, sonra integrali iki yönde genişletir. Önce bir ters türev tablosu toplarız ve her satırı ispatlarız. Her rasyonel fonksiyonun, rasyonel fonksiyonlardan, logaritmadan ve arktanjanttan kurulmuş bir ters türevi olduğunu gösteririz. Sonra sinüsün ve kosinüsün kuvvetlerinin integralini alırız. Bu fonksiyonlar Bölüm 16'dan gelir ve onları kullanan her örnek bunu söyler.

İkinci yarı, kapalı aralıklardaki sınırlı fonksiyonları geride bırakır. $1/x^2$ eğrisinin altında, 1'den sonsuza kadar uzanan bölgenin sağ ucu yoktur, ama alanı sonludur. @fig:tech-improper-tail nedenini gösterir: $b$'ye kadar olan alan $1 - 1/b$'dir ve bu $1$'e yakınsar. $1/x$ eğrisinin altındaki bölgenin sonlu bir alanı yoktur, çünkü $b$'ye kadar olan alan $\ln b$'dir. Böyle has olmayan integralleri limit olarak tanımlarız ve onları serilerle karşılaştırırız. Bu karşılaştırma integral testini verir, onunla birlikte de Euler sabitini, yani $\gamma = \lim (H_n - \ln n)$ sayısını verir. Burada $H_n$, $n$-inci harmonik toplamdır.

::: figure fig:tech-improper-tail {fig=n1-improper-tail width=1}
$[1, 8]$ üzerinde $1/x^2$ (koyu) ve $1/x$ (açık) fonksiyonlarının grafikleri. $1/x^2$ eğrisinin altında, 1'den $b = 6$'ya kadar olan boyalı bölgenin alanı $1 - 1/6 \approx 0.833$'tür ve $b$'ye kadar olan alan her $b$ için 1'in altında kalır. $1/x$ eğrisinin altında, 1'den $b$'ye kadar olan bölgenin alanı $\ln b$'dir. Burada bu $\ln 6 \approx 1.792$'dir ve sınırsız büyür.
:::

Bölüm üç klasik sonuçla biter. Gauss integrali $\int_{-\infty}^{\infty} e^{-x^2} \, dx$, $\sqrt \pi$'ye eşittir ve bunu yalnızca tek değişkenle ispatlarız. Gama fonksiyonu faktöriyeli tam sayılardan pozitif gerçek sayılara genişletir. Wallis çarpımı $\frac21 \cdot \frac23 \cdot \frac43 \cdot \frac45 \cdots = \frac\pi2$ ve Stirling formülü $n! \approx \sqrt{2\pi n} \, (n/e)^n$, sinüsün kuvvetlerinin integrallerinden gelir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ters türev tablosuyla, kısmi integrasyonla ve değişken değiştirmeyle integral hesaplamak ve tablonun her satırını ispatlamak;
- bir rasyonel fonksiyonu kısmi kesirlerine ayırmak ve integralini almak;
- sinüsün ve kosinüsün kuvvetlerinin integralini almak ve $x = \sin \theta$ değişken değiştirmesini kullanmak;
- bir has olmayan integralin yakınsak olup olmadığına tanımla ve karşılaştırma testiyle karar vermek;
- integral testini kullanmak ve $H_n$'yi $\ln n + \gamma$ ile tahmin etmek;
- $\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi$ ve $\Gamma(n + 1) = n!$ eşitliklerini, Wallis çarpımını ve Stirling formülünü ispatlamak.

## Ön koşullar

Bölüm 11'den ikinci biçimdeki temel teoremi (@thm:ftc-second), kısmi integrasyonu (@thm:integration-by-parts) ve değişken değiştirmeyi (@thm:substitution) ve doğrusal değişken değiştirme sonucunu (@cor:ftc-linear-substitution) bilmeniz gerekir. Bölüm 10'dan integralin özelliklerini (@thm:integral-properties) ve monoton fonksiyonların integrallenebilirliğini (@thm:monotone-integrable) bilmeniz gerekir. Bölüm 8'den ortalama değer teoremini (@thm:mean-value), onun sonucu olan @prop:mvt-lipschitz önermesini ve dışbükey fonksiyonları (@def:convex-function, @prop:convex-second-derivative) bilmeniz gerekir. Bölüm 5'ten sonsuzda limiti (@def:limit-at-infinity) bilmeniz gerekir. Bölüm 16'dan üstel fonksiyonu (@def:exp), doğal logaritmayı (@def:log), sinüsü ve kosinüsü (@def:sin, @def:cos), $\pi$ sayısını (@def:pi) ve bu fonksiyonların türevlerini kullanırız. Bunlara ihtiyaç duyan örnekler bunu söyler.

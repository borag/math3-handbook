---
title: "Bir bakışta tanınacak on iki fonksiyon"
source: content/S24-precalculus/01-twelve-functions/index.md
source_hash: "7e925741"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:twf-opening adsız on iki grafiği gösteriyor. Her biri S17, S18 ya da S19'da tanıdığınız bir fonksiyonun grafiğidir: bir kuvvet, bir kök, bir üstel fonksiyon, bir logaritma, bir dalga, bir mutlak değer ya da bir merdiven. On ikisinin de adını söyleyebilir misiniz? Hangisi $\ln x$ fonksiyonunun, hangisi $\cos x$ fonksiyonunun grafiğidir? On ikisinden biri yenidir. 0'dan 1'e yükselir ve bu sayılardan hiçbirine ulaşmaz. Hangisidir?

::: figure fig:twf-opening {fig=s24-twf-opening width=0.95}
Aynı pencerede on iki grafik: yatayda $-4$ ile $4$ arası, düşeyde $-2.5$ ile $2.5$ arası. İşaretler $\pm 2$ noktalarındadır. Her grafik bu bölümün on iki fonksiyonundan birine aittir.
:::

Bir matematik kitabını okuyan kişi bu on iki grafikle sık sık karşılaşır. Bir fizikçi ekranda bir sinüs dalgası görür, bir iktisatçı gelir grafiğinde bir logaritma görür. Bir formül tam okunmadan önce çoğu zaman grafiği görülür. Bu bölüm on iki fonksiyonu tek bir yerde toplar. Onları birbirinden ayıran özellikleri sıralar: tanım kümesi, görüntü kümesi, sıfırlar, simetri, sınırlar ve çok sola ile çok sağdaki davranış. Bölümün sonunda, @sec:twf-features kısmında, @fig:twf-opening içindeki on iki grafiğin adını söyler ve nedenini açıklarsınız.

::: note {for=teachers}
Bu bölüm bir amaç taşıyan bir tekrardır: kitabın geri kalanının üzerine kurulduğu bir grafik kataloğu oluşturur. @sec:twf-powers, $x$, $x^2$, $x^3$, $\frac{1}{x}$ ve $\sqrt{x}$ fonksiyonlarını, kuvvetlerin 1'in iki yanındaki sıralamasıyla ve $y = x$ doğrusundaki ayna görüntüsüyle birlikte ele alır. @sec:twf-exp-log, $e^x$ ve $\ln x$ fonksiyonlarını ayna görüntüleri olarak ele alır ve tek yeni fonksiyon olan lojistik fonksiyonu, bir dedikoduyu model alarak tanıtır. @sec:twf-waves, $\sin x$ ve $\cos x$ fonksiyonlarını radyanla ele alır ve kosinüsün ötelenmiş bir sinüs olduğunu ispatlar. @sec:twf-corners-steps, $|x|$ ve tam değer fonksiyonunu, yuvarlama ve ağırlığa göre fiyat örnekleriyle ele alır. @sec:twf-features, sınırlı fonksiyonları tanımlar, bir grafiğin sona erebileceği dört biçimi adlandırır ve on iki fonksiyonun özelliklerini bir tabloda verir. Sık yapılan hatalar şunlardır: hesap makinesinin derece kipinde olması, negatif bir sayının tam değeri, $\frac{1}{x}$ fonksiyonunun bütün tanım kümesinde azaldığı iddiası ve artan her fonksiyonun sınırsız arttığı inancı. Öğrencilerden her grafiği ezberden çizmelerini, sonra üç değeri hesap makinesiyle kontrol etmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. on iki temel fonksiyonun grafiklerini özel noktalarıyla birlikte ezberden çizmek;
2. on iki fonksiyonun her birinin tanım kümesini, görüntü kümesini ve sıfırlarını söylemek;
3. hangilerinin çift, hangilerinin tek, hangilerinin ikisi de olmadığını söylemek ve bunu formülden ispatlamak;
4. $x$, $x^2$ ve $x^3$ fonksiyonlarını 0 ile 1 arasında ve 1'den sonra karşılaştırmak;
5. $y = x$ doğrusundaki ayna görüntüsünü kullanarak $x^2$ grafiğinden $\sqrt{x}$ grafiğini, $e^x$ grafiğinden $\ln x$ grafiğini çizmek;
6. lojistik fonksiyonla ve tam değer fonksiyonuyla hesap yapmak ve bunları modellerde kullanmak;
7. bir fonksiyonun sınırlı olup olmadığına karar vermek ve uç davranışını anlatmak;
8. bir grafiğin adını özelliklerinden söylemek.

## Başlamadan önce

S17'den bir fonksiyonun [[function-domain|tanım kümesi]], [[function-range|görüntü kümesi]] ve [[function-graph|grafiği]], [[even-function|çift]] ve [[odd-function|tek]] fonksiyonlar, [[absolute-value-function|mutlak değer fonksiyonu]], [[floor-function|tam değer fonksiyonu]], [[inverse-of-function|ters fonksiyonlar]], [[increasing-function|artan fonksiyonlar]] ve rasyonel fonksiyonların [[horizontal-asymptote|yatay asimptotları]] gerekir. Bir polinomun [[end-behaviour|uç davranışı]] da gerekir. S18'den [[number-e|e sayısı]], [[natural-exponential|doğal üstel fonksiyon]] $e^x$ ve [[natural-log|doğal logaritma]] $\ln x$ gerekir. S19'dan [[unit-circle|birim çember]], [[radian|radyan]] cinsinden açılar ve bir dalganın [[function-period|periyodu]] ile [[amplitude|genliği]] gerekir.

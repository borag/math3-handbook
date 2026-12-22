---
title: Moment üreten fonksiyonlar ve limitler
source: content/P1-probability/11-central-limit-theorem/04-clt-mgf-continuity.md
source_hash: "21c9f995"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

De Moivre ve Laplace'ın ispatı kesin binom olasılıklarını kullandı. Genel değişkenlerin toplamında $S_n$'nin dağılımı $n$ dağılımın evrişimidir ve bunun için hazır bir formül yoktur. Bölüm 9, bağımsız değişkenlerin toplamını bir çarpıma çeviren bir araç verdi: moment üreten fonksiyon $M_X(t) = \mathbb{E}[e^{tX}]$ (@def:mgf). Bağımsız $X$ ve $Y$ için $M_{X+Y} = M_X M_Y$ olur (@thm:mgf-sum-independent). $n$ eşit çarpanın çarpımı bir kuvvettir ve kuvvetlerin hesaplayabildiğimiz limitleri vardır. Eksik halka, moment üreten fonksiyonların yakınsamasını dağılımda yakınsamaya çeviren bir teoremdir.

## Süreklilik teoremi

::: theorem thm:mgf-continuity (Moment üreten fonksiyonlar için süreklilik teoremi)
$Z, Z_1, Z_2, \ldots$ rastgele değişkenler olsun ve $t_0 > 0$ olsun. $|t| < t_0$ için $M_Z(t)$ ve her $M_{Z_n}(t)$ sonlu olsun ve şu koşul sağlansın:
$$ M_{Z_n}(t) \to M_Z(t) \quad \text{şu değerlerin her biri için: } t \in (-t_0, t_0) . $$
O zaman $Z_n \xrightarrow{d} Z$ olur.
:::

::: lean thm:mgf-continuity
:::

İspat, dağılım fonksiyonları için bir kompaktlık teoremine, yani Helly seçim teoremine ihtiyaç duyar ve P3 cildine aittir. Curtiss onu 1942'de verdi [@curtiss1942] ve Billingsley'in kitabında tam bir ispat vardır [@billingsley1995]. Burada onun iki fikrini anlatıyoruz.

1. Hiçbir kütle kaçmaz. $0 < s < t_0$ sabit olsun. Markov eşitsizliğini $e^{sZ_n}$ ve $e^{-sZ_n}$ için uygularsak şu eşitsizlik elde edilir:
$$ \mathbb{P}(|Z_n| \ge a) \le e^{-sa} \big(M_{Z_n}(s) + M_{Z_n}(-s)\big) . $$
Parantez yakınsar, dolayısıyla $n$ bakımından sınırlıdır. Böylece büyük bir $a$ için $\mathbb{P}(|Z_n| \ge a)$, $n$'den bağımsız olarak küçüktür.
2. Her limit aynıdır. Helly teoremi, $Z_n$'nin her alt dizisi için, bir $W$ değişkenine dağılımda yakınsayan daha ileri bir alt dizi verir. 1. adım, $W$'nin $\pm\infty$'da kütlesi olmayan, gerçek anlamda bir rastgele değişken olduğunu ve $0$ civarında $M_W = M_Z$ olduğunu gösterir. Moment üreten fonksiyonlar için teklik teoremi gereğince (@thm:mgf-uniqueness) $W$, $Z$'nin dağılımına sahiptir. Bir sayı dizisinin her alt dizisinin $L$ limitli daha ileri bir alt dizisi varsa, dizinin kendisi $L$'ye yakınsar. Bunu, $F_Z$'nin her $x$ süreklilik noktasında $F_{Z_n}(x)$ için uygulayın.

Teorem, moment üreten fonksiyon yerine karakteristik fonksiyon $\mathbb{E}[e^{itX}]$ ile de doğrudur ve o zaman hiçbir sonluluk koşulu gerekmez. Bu sürüm Lévy'nin süreklilik teoremidir ve @sec:clt-general onu kullanır.

## Kuvvetlerin limiti

$n$ bağımsız ve aynı dağılımlı değişkenin toplamının moment üreten fonksiyonu bir $n$'inci kuvvettir. Limiti, @prop:elem-exp-limit önermesinin küçük bir genişlemesinden gelir.

::: lemma lem:clt-exp-limit (Değişen tabanlı kuvvetler)
$c_n$ gerçek sayılar olsun ve $c_n \to c$ olsun. O zaman $\big(1 + \frac{c_n}{n}\big)^n \to e^c$ olur.
:::

::: proof
Büyük $n$ için $|c_n| < \frac n2$ olur, dolayısıyla $1 + \frac{c_n}{n} > \frac12$ ve logaritma tanımlıdır. $|y| \le \frac12$ için $\ln(1 + y)$'nin Taylor açılımı $|\ln(1 + y) - y| \le y^2$ verir. $y = \frac{c_n}{n}$ alırsak şu eşitsizlik çıkar:
$$ \Big| n \ln\Big(1 + \frac{c_n}{n}\Big) - c_n \Big| \le \frac{c_n^2}{n} \to 0 , $$
çünkü $c_n$ sınırlıdır. Böylece $n \ln(1 + \frac{c_n}{n}) \to c$ olur ve üstel fonksiyon süreklidir.
:::

::: lean lem:clt-exp-limit
:::

$|y| \le \frac12$ için $|\ln(1 + y) - y| \le y^2$ sınırı, $\ln(1 + y) - y = -\frac{y^2}{2} + \frac{y^3}{3} - \cdots$ serisinden gelir. İlk teriminden sonraki terimlerin mutlak değerleri en çok $\frac{y^2}{2}(|y| + |y|^2 + \cdots) \le \frac{y^2}{2}$ eder.

## İki örnek

::: example ex:clt-poisson-normal (Ortalaması büyük bir Poisson değişkeni)
$X_\lambda$, ortalaması $\lambda$ olan bir Poisson değişkeni olsun (@def:poisson) ve $Z_\lambda = \frac{X_\lambda - \lambda}{\sqrt\lambda}$ olsun. $X_\lambda$'nın moment üreten fonksiyonu $\exp(\lambda(e^t - 1))$ olduğundan şu eşitlik vardır:
$$ \ln M_{Z_\lambda}(t) = -t\sqrt\lambda + \lambda\big(e^{t/\sqrt\lambda} - 1\big) = -t\sqrt\lambda + \lambda\Big(\frac{t}{\sqrt\lambda} + \frac{t^2}{2\lambda} + \frac{t^3}{6\lambda^{3/2}} + \cdots\Big) = \frac{t^2}{2} + \frac{t^3}{6\sqrt\lambda} + \cdots . $$
$\lambda \to \infty$ iken sağ taraf $\frac{t^2}{2}$'ye yakınsar. Bu, standart normal dağılımın moment üreten fonksiyonunun logaritmasıdır (@prop:mgf-normal). Süreklilik teoremi $Z_\lambda \xrightarrow{d} Z$ verir. Yani ortalaması büyük bir Poisson sayımı yaklaşık olarak normaldir. Bu, merkezî limit teoreminden de çıkar, çünkü ortalaması $n$ olan bir Poisson değişkeni, ortalaması 1 olan $n$ bağımsız Poisson değişkeninin toplamıdır.
:::

::: example ex:clt-binomial-poisson (Yeniden Poisson limiti)
Aynı yöntem, binom dağılımının Poisson limitini verir (@thm:poisson-limit). $S_n$, parametreleri $n$ ve $\frac{\lambda}{n}$ olan binom dağılımlı bir değişken olsun. Moment üreten fonksiyonu için şu yakınsama vardır:
$$ M_{S_n}(t) = \Big(1 + \frac{\lambda(e^t - 1)}{n}\Big)^n \to \exp\big(\lambda(e^t - 1)\big) $$
bu, @lem:clt-exp-limit lemmasının $c_n = \lambda(e^t - 1)$ sabitiyle uygulanmasından gelir. Limit, ortalaması $\lambda$ olan Poisson dağılımının moment üreten fonksiyonudur, bu yüzden $S_n$ bu dağılıma dağılımda yakınsar. Burada limit kesiklidir. Yeniden ölçekleme merkezî limit teoremindekinden farklıdır: $p$, $n$ ile değişir ve $S_n$ standartlaştırılmaz.
:::

::: pitfall pit:clt-mgf-exists (Bazı dağılımların moment üreten fonksiyonu yoktur)
Süreklilik teoremi, $0$ civarında sonlu olan moment üreten fonksiyonlara ihtiyaç duyar. Birçok dağılımın böyle bir fonksiyonu yoktur. Cauchy dağılımında (@def:cauchy-law) her $t \ne 0$ için $\mathbb{E}[e^{tX}] = \infty$ olur. $x \ge 1$ için yoğunluğu $3x^{-4}$ olan Pareto dağılımında da öyledir, oysa bu ikinci dağılımın varyansı sonludur. Böyle dağılımlar için bir sonraki kısmın ispatı uygulanamaz. Karakteristik fonksiyonlar her zaman vardır, çünkü $|e^{itX}| = 1$ olur ve sorunu ortadan kaldırırlar.
:::

::: check chk:clt-mgf-continuity
1. $Z_n$, $[-\frac1n, \frac1n]$ üzerinde düzgün dağılımlı olsun. $M_{Z_n}(t)$ ifadesini ve limitini hesaplayın. Süreklilik teoremi ne söylüyor?
2. @lem:clt-exp-limit lemmasını kullanarak $\lim_{n \to \infty} \big(1 - \frac{2}{n} + \frac{1}{n^2}\big)^n$ değerini bulun.
3. $[1, \infty)$ üzerinde yoğunluğu $3x^{-4}$ olan Pareto dağılımının varyansı neden sonludur ama moment üreten fonksiyonu yoktur?
:::

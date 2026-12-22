---
title: Sayma ve maliyet
source: content/F2-logic/01-propositional-formulas/07-plf-counting.md
source_hash: "e4babffb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ değişkenli bir doğruluk tablosunun $2^n$ satırı vardır. Bu kısım doğruluk fonksiyonlarını, belirli bir biçimdeki formülleri ve F1'deki yöntemin maliyetini sayar. Son sayım, sonraki iki bölüme götürür.

## Doğruluk fonksiyonları

$n$ değişkenli bir *doğruluk fonksiyonu*, $\{0, 1\}^n$ kümesinden $\{0, 1\}$ kümesine giden bir fonksiyondur. $\operatorname{var}(\varphi) \subseteq \{p_1, \dots, p_n\}$ olan her $\varphi$ formülü bir doğruluk fonksiyonu tanımlar: bu fonksiyon $(a_1, \dots, a_n)$ girdisini $\overline{v}(\varphi)$ değerine götürür, burada $v(p_i) = a_i$ olur. @prop:plf-coincidence gereğince $v$'nin diğer değişkenler üzerindeki değerlerinin önemi yoktur. $\varphi$'nin doğruluk fonksiyonu, doğruluk tablosunun bir fonksiyon olarak okunmasıdır. İki formül, ancak ve ancak aynı doğruluk fonksiyonunu tanımlıyorsa denktir.

::: proposition prop:plf-truth-function-count (Doğruluk fonksiyonlarının sayısı)
$n$ değişkenli $2^{2^n}$ doğruluk fonksiyonu vardır. Bu yüzden $p_1, \dots, p_n$ değişkenlerindeki formüller, en çok $2^{2^n}$ tane denk formül sınıfına ayrılır.
:::

::: proof
$\{0, 1\}^n$ kümesinin $2^n$ elemanı vardır. Bu kümeden $\{0, 1\}$ kümesine giden bir fonksiyon, bu $2^n$ elemanın her birinde 2 değerden birini birbirinden bağımsız olarak seçer. Bu yüzden böyle $2^{2^n}$ fonksiyon vardır. Denk formüller aynı fonksiyonu tanımlar ve aynı fonksiyonu tanımlayan formüller denktir. Dolayısıyla sınıflar, fonksiyonlardan bazılarıyla eşleşir.
:::

::: lean prop:plf-truth-function-count
:::

$n = 1$ için 4 doğruluk fonksiyonu vardır: 0 ve 1 sabitleri, birim fonksiyon ve değilleme. Bunlar $\bot$, $\neg \bot$, $p$ ve $\neg p$ formüllerine aittir. $n = 2$ için 16 fonksiyon vardır. Bunların arasında $\wedge$, $\vee$, $\to$ ve $\leftrightarrow$ fonksiyonları ile F1'in NAND olarak tanıdığı “ikisi birden değil” fonksiyonu bulunur. Bölüm 2, her doğruluk fonksiyonunun bir formülün fonksiyonu olduğunu ispatlar. Böylece sınıfların sayısı tam $2^{2^n}$ olur.

@fig:plf-truth-function-growth içindeki resim iki sayıyı logaritmik ölçekte karşılaştırıyor. Satır sayısı $2^n$ gibi büyür ve bu ölçekte düz bir doğrudur. Doğruluk fonksiyonlarının sayısı $2^{2^n}$ gibi büyür ve bu ölçekte kendisi üsteldir: $n = 5$ için dört milyardan fazla doğruluk fonksiyonu vardır ve her birinin tablosu yalnızca 32 satırdır.

::: figure fig:plf-truth-function-growth {fig=f2-plf-truth-function-growth width=0.5}
Bir doğruluk tablosunun $2^n$ satır sayısı ve $2^{2^n}$ doğruluk fonksiyonu sayısı, $n = 1, \dots, 5$ için, logaritmik ölçekte.
:::

## Formülleri saymak

Tek değişkende bile sonsuz sayıda formül vardır: $p$, $\neg p$, $\neg \neg p$ ve böyle devam eder. $T_n$, yalnızca $p$ değişkeninden ve $\wedge$ bağlacından kurulan, tam olarak $n$ tane $\wedge$ içeren formüllerin sayısı olsun. O zaman $T_0 = 1$ olur, bu $p$ formülüdür. $T_1 = 1$ olur, bu $(p \wedge p)$ formülüdür. $n = 2$ için $((p \wedge p) \wedge p)$ ve $(p \wedge (p \wedge p))$ vardır, yani $T_2 = 2$.

::: proposition prop:plf-catalan (Sayım için bir özyineleme)
$T_0 = 1$ ve $n \geq 1$ için
$$ T_n = \sum_{k=0}^{n-1} T_k \, T_{n-1-k} . $$ {#eq:plf-catalan}
:::

::: proof
$n \geq 1$ bağlaçlı bu biçimdeki bir formül $(\psi \wedge \chi)$ biçimindedir ve $\psi$ ile $\chi$ aynı biçimdedir. $\psi$'nin $k$ bağlacı varsa $\chi$'nin $n - 1 - k$ bağlacı vardır ve $k$, 0'dan $n - 1$'e kadar gider. Her $k$ için $\psi$ için $T_k$ seçenek, $\chi$ için $T_{n-1-k}$ seçenek vardır. @thm:plf-unique-readability gereğince farklı seçimler farklı formüller verir: formül, $\psi$ ve $\chi$'yi belirler. Bu yüzden sayı, toplama eşittir.
:::

::: lean prop:plf-catalan
:::

Özyineleme, $n = 0, \dots, 6$ için $1, 1, 2, 5, 14, 42, 132$ değerlerini verir. Bunlar Catalan sayılarıdır ve kapalı biçim $T_n = \frac{1}{n+1} \binom{2n}{n}$'dir (@exr:plf-catalan). İspat, “farklı seçimler farklı formüller verir” adımında tek türlü okunabilirliği kullandı. O olmasaydı toplam, dizgileri değil okumaları sayardı. Catalan sayıları, $p \wedge p \wedge \dots \wedge p$ ifadesine parantez yerleştirme yollarını sayar ve bu aynı sayıdır, yalnızca öbür yönden okunmuştur.

Dört ikili bağlacın hepsini ve $m$ değişkeni alın. $n$ bağlaç düğümünün her birinin 4 etiketi, $n + 1$ yaprağın her birinin $m$ etiketi vardır. Bu yüzden $n$ ikili bağlaçlı ve $\neg$ ya da $\bot$ içermeyen $T_n \, 4^n \, m^{n+1}$ formül vardır. examples/F2/formula paketinin Go testi, $\neg$ ve $\wedge$ ile kurulan $p$ ve $q$ formüllerini sayar. Her bağlaç sayısı için sayıyı bu türden bir özyinelemeyle kontrol eder (@exr:plf-count-neg-and).

## Doğruluk tablolarının maliyeti

Doğruluk tablosu bu bölümün her sorusuna karar verir. $\varphi$ bir totoloji mi? Sonlu bir $\Gamma$ için $\Gamma$ sağlanabilir mi? $\Gamma \models \varphi$ mi? @prop:plf-coincidence ve @prop:plf-consequence-unsat gereğince her soru, ilgili $n$ değişkenin $2^n$ atamasının hepsinin kontrolüne dönüşür. Uzunluğu $\ell$ olan bir formül için maliyet $2^n \ell$ mertebesindedir. Bu $n = 10$ için uygundur, $n = 100$ için işe yaramaz: $2^{100}$, $10^{30}$'dan büyüktür ve hiçbir bilgisayar bu kadar satırı listeleyemez.

Yüzlerce değişkenli formüller yaygındır. 64 bitlik iki sayıyı toplayan bir devrenin 128 girdisi vardır ve devrenin doğru topladığı iddiası, bu değişkenlerde bir totolojidir. İleriye iki yol var ve sonraki iki bölüm bu yolları izler.

- Daha dikkatli arayın. Bir tablonun çoğu satırı birbirine benzer ve iyi bir yöntem birçok satırı aynı anda eler. Bölüm 2 normal biçimleri ve DPLL algoritmasını geliştirir. Bu algoritma, pratikte ortaya çıkan birçok formülde sağlanabilirliğe hızla karar verir, ama en kötü durumda hâlâ üsteldir.
- Kontrol etmek yerine ispatlayın. $\varphi$'nin bir totoloji olduğunun ispatı, tablosundan çok daha kısa olabilir. Bölüm 3 ispatları biçimsel nesneler olarak tanımlar, Bölüm 4 ise her totolojinin bir ispatı olduğunu gösterir.

Bilindiği kadarıyla iki yoldan hiçbiri üstel maliyeti her durumda ortadan kaldırmaz. Bir programın sağlanabilirliğe, formülün uzunluğunda polinom zamanda karar verip veremeyeceği, açık olan P-NP problemidir. Bölüm 2 problemi daha dikkatli ifade eder.

::: check chk:plf-counting
1. 3 değişkenli kaç doğruluk fonksiyonu vardır? Bunlardan kaçı tek bir satırda 1 değerini alır?
2. $T_4$'ü hesaplamak için @eq:plf-catalan kullanın ve $T_3$'ün saydığı beş formülü listeleyin.
3. Bir formülün 20 değişkeni var ve her değerlendirmesi bir mikrosaniye sürüyor. Doğruluk tablosu ne kadar sürer?
:::

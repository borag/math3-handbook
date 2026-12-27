---
title: $\aleph_0$ ile süreklilik arasında
source: content/F9-forcing/09-martins-axiom/01-itma-opening.md
source_hash: "1870c160"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x_0, x_1, x_2, \dots$ gerçek sayıların bir listesi olsun ve $\varepsilon > 0$ olsun. $x_n$'nin çevresine uzunluğu $\varepsilon / 2^{n + 2}$ olan bir açık aralık koyun. Aralıklar kümeyi örter ve toplam uzunlukları $\varepsilon / 2$'dir. Demek ki sayılabilir bir küme sıfır ölçülüdür.

Şimdi $X$, $\aleph_1$ gerçek sayıdan oluşan bir küme olsun. $X$'i, $\alpha < \omega_1$ olmak üzere $x_\alpha$ diye listeleyebiliriz. Ama $\alpha < \omega_1$ için toplamı sonlu olan pozitif $\ell_\alpha$ uzunlukları yoktur. En az bir $n$ için bu uzunlukların sayılamaz çoklukta bir kısmı $1 / n$'den büyük olurdu. Demek ki basit örtü işe yaramaz. Yalnızca sayılabilir çoklukta aralıkla daha iyi bir örtü var mıdır?

## Cevap modele bağlıdır

CH doğruysa $[0, 1]$ aralığının $\aleph_1$ elemanı vardır ve bu aralık sıfır ölçülü değildir (@thm:leb-interval-not-null). Demek ki soru yalnızca CH yanlış olduğunda ilginçtir. Bu cildin modelleri şunları söyler.

- CH'nin bir modelini alın ve koşul olarak pozitif ölçülü kümeleri kullanarak $\aleph_2$ *rastgele* gerçek sayı ekleyin. O zaman CH yanlıştır ve $\aleph_1$ gerçek sayıdan oluşan, sıfır ölçülü *olmayan* bir küme vardır [@blass2010]. Bundan yalnızca söz ediyoruz. Aşağıda buna ihtiyaç yoktur.
- Kısım 9.7'nin sonunda, CH'nin yanlış olduğu ve $\aleph_1$ gerçek sayıdan oluşan *her* kümenin sıfır ölçülü olduğu bir modelimiz olur.

Demek ki ZFC tutarlıysa, ZFC ile CH'nin değillemesi birlikte bu soruyu karara bağlamaz. Bu türden başka sorularda da aynı şey olur.

1. $\aleph_1$ gerçek sayıdan oluşan her küme sıfır ölçülü müdür?
2. Sıfır ölçülü $\aleph_1$ kümenin birleşimi sıfır ölçülü bir küme midir?
3. $\aleph_1$ tane $f_\alpha: \omega \to \omega$ fonksiyonu için, öyle bir $g$ fonksiyonu var mıdır ki her $\alpha$ için, sonlu sayıda $n$ dışında bütün $n$'ler için $f_\alpha(n) \le g(n)$ olsun?

$\aleph_1$ yerine $\aleph_0$ konursa cevap üçünde de evettir. $2^{\aleph_0}$ konursa üçünde de hayırdır: bütün gerçek sayıları, tek noktalı bütün kümeleri ve bütün fonksiyonları alın.

## Bir örtünün yapması gereken

Soru 1'e dönün ve bir örtüyü, jenerik bir nesneyi aradığımız gibi arayalım. $\varepsilon > 0$ sayısını sabit tutalım. Bir *koşul*, uç noktaları rasyonel olan açık aralıkların, toplam uzunluğu $\varepsilon$'dan küçük olan sonlu bir $p$ birleşimidir. Bu bir sözdür: $p$'nin noktaları örtülecektir. Daha güçlü bir koşul, daha büyük bir birleşimdir. Örneğin $\varepsilon = 1$ olsun ve $p$ şu olsun:
$$ p = \left(0, \tfrac{1}{4}\right) \cup \left(1, \tfrac{3}{2}\right) . $$
Toplam uzunluk $\frac{3}{4}$'tür, bu yüzden geriye $\frac{1}{4}$ uzunluk kalır. Biri hangi $x$ gerçek sayısını söylerse söylesin, $x$'in çevresine uç noktaları rasyonel olan $\frac{1}{8}$ uzunluğunda bir aralık ekleyebiliriz. Demek ki her $x$ için şu küme yoğundur:
$$ D_x = \{p : x \in p\} $$
Bir $G$ filtresi $D_x$ ile kesişirse $U = \bigcup G$ açık kümesi $x$'i içerir.

Sayılabilir çoklukta $x$ noktası için böyle bir filtre, Rasiowa ve Sikorski'nin lemması gereğince vardır (@lem:fpos-rasiowa-sikorski). Bu, yukarıdaki ispatın başka sözcüklerle anlatımıdır. $X$'in $\aleph_1$ noktası için, $\aleph_1$ yoğun kümeyle kesişen bir filtreye ihtiyacımız var. Lemma böyle bir filtre vermez. Lemmanın ispatı, her yoğun küme için bir adım atarak bir $p_0 \ge p_1 \ge p_2 \ge \dots$ dizisi boyunca aşağı iner. Sonsuz sayıda adımdan sonra, bir koşulun bunların hepsinin altında olması için bir neden yoktur. Böyle bir koşulu olmayan bir dizi şudur: $p_n$, uzunlukları $1$'e yaklaşan birleşimlerin bir zinciri olsun.

Yine de bir $G$ filtresinin her $x \in X$ için $D_x$ ile kesiştiğini varsayalım. O zaman $X \subseteq U$ olur. $G$'deki herhangi sonlu sayıda koşul, $G$'nin bir koşulunun içinde kalır. Demek ki $U$'nun herhangi bir sonlu parçasının uzunluğu $\varepsilon$'dan küçüktür ve $U$'nun, toplam uzunluğu en çok $\varepsilon$ olan aralıklarla örtüldüğünü göreceğiz. Bu her $\varepsilon$ için mümkündür, dolayısıyla $X$ sıfır ölçülüdür.

Demek ki *bir* kısmi sıralı küme üzerine bir varsayım, yani “bu $\aleph_1$ yoğun kümeyle kesişen bir filtre vardır”, soru 1'i cevaplar. Öbür iki sorunun her biri de bir kısmi sıralı kümeye götürür. Her biri için bir aksiyom eklememiz mi gerekir? Burada ortak bir özellik yardımcı olur: bu kısmi sıralı kümelerin hiçbirinin sayılamaz bir antizinciri yoktur. Martin aksiyomu, böyle bütün kısmi sıralı kümeler için filtrenin var olduğunu söyler.

::: check chk:itma-opening
1. $\varepsilon = 1$ ve $p = (0, \frac{1}{4}) \cup (1, \frac{3}{2})$ olsun. $p$'nin $2$, $3$ ve $4$ noktalarını içeren bir genişlemesini verin.
2. $\varepsilon = 1$ için, bu kısmi sıralı kümede alt sınırı olmayan bir $p_0 \ge p_1 \ge \dots$ koşul dizisi yazın.
3. Bütün $f: \omega \to \omega$ fonksiyonları için soru 3'ün cevabı neden hayır olmak zorundadır? Verilen bir $g$ için, hemen hemen bütün yerlerde $g$'nin altında olmayan bir fonksiyon söyleyin.
4. CH'yi varsayın. Üç sorunun cevapları nedir?
:::

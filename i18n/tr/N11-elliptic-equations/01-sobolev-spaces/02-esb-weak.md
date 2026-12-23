---
title: "Zayıf türevler"
source: content/N11-elliptic-equations/01-sobolev-spaces/02-esb-weak.md
source_hash: "d1504dac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:esb-weak-derivative (Zayıf türev)
$u \in L^1_{\mathrm{loc}}(U)$ ve $\alpha$ bir çoklu indis olsun. Bir $g \in L^1_{\mathrm{loc}}(U)$ fonksiyonu şunu sağlıyorsa $u$'nun $\alpha$ mertebesinden **zayıf türev**idir (weak derivative) ve $g = \partial^\alpha u$ yazılır:
$$ \int_U u \, \partial^\alpha \varphi \, dx = (-1)^{|\alpha|} \int_U g \, \varphi \, dx \qquad \text{şunların hepsi için: } \varphi \in C_c^\infty(U) . $$ {#eq:esb-weak-derivative}
$\partial_i u$ zayıf türevleri $i = 1, \dots, n$ için varsa $\nabla u = (\partial_1 u, \dots, \partial_n u)$'dur.
:::

N7'nin diliyle, $u$ fonksiyonu bir distribüsyondur ve distribüsyon olarak $\partial^\alpha u$ türevi her zaman vardır (@def:lcvx-derivative). Bu distribüsyon bir fonksiyonsa $u$'nun bir *zayıf* türevi vardır. İşaret ve simge aynıdır. Şu olgular hemen çıkar.

- **Türev biriciktir.** @eq:esb-weak-derivative eşitliğini sağlayan iki $g$ fonksiyonu yalnızca sıfır ölçülü bir küme üzerinde farklıdır (@prop:lcvx-function-determined). Onları birbirinden ayırt etmeyiz.
- **Klasik türevler zayıf türevlerdir.** $u \in C^k(U)$ ve $|\alpha| \le k$ ise, $\varphi$, $U$'nun kompakt bir alt kümesinin dışında $0$ olduğundan, her seferinde bir değişkene göre kısmi integrasyon @eq:esb-weak-derivative eşitliğini verir.
- **Türev yereldir.** $U$ üzerinde $g = \partial^\alpha u$ ise bu, $U$'nun her açık alt kümesi üzerinde de geçerlidir, çünkü onun daha az test fonksiyonu vardır.
- **Sıra önemli değildir.** $\partial^\alpha u$ ve $\partial^\beta(\partial^\alpha u)$ varsa ikincisi $\partial^{\alpha + \beta} u$'dur. $\varphi$'nin yerine $\partial^\beta \varphi$ koyun.
- **Daha az pürüzsüz test fonksiyonlarına izin vardır.** @eq:esb-weak-derivative test fonksiyonları için geçerliyse, $C^{|\alpha|}$ sınıfından olan ve $U$'da kompakt desteği bulunan bütün $\varphi$'ler için geçerlidir. Gerçekten, bu mertebeye kadar bütün türevlerle birlikte düzgün olarak $\varphi * \rho_\varepsilon \to \varphi$'dir ve destekler ortak bir kompakt kümenin içinde kalır.

::: example ex:esb-abs ($|x|$ fonksiyonu)
$(-1, 1)$ üzerinde $u(x) = |x|$ olsun. İntegrali $0$'da böler ve her iki yanda kısmi integrasyon yaparız:
$$ \int_{-1}^1 |x| \, \varphi' \, dx = -\int_0^1 \varphi \, dx + \int_{-1}^0 \varphi \, dx = -\int_{-1}^1 \operatorname{sgn}(x) \, \varphi \, dx . $$
$0$'daki sınır terimleri $0$'dır, çünkü orada $|x| = 0$'dır. Demek ki $u' = \operatorname{sgn}$'dir; bu, değerleri $\pm 1$ olan fonksiyondur.

İkinci bir zayıf türev yoktur. $g$ böyle bir türev olsaydı bütün test fonksiyonları için $\int g \varphi \, dx = -\int \operatorname{sgn}(x) \, \varphi' \, dx = 2 \varphi(0)$ olurdu. $0$'ın yakınında $0$ olan $\varphi$'ler için bu, $(-1, 0)$ ve $(0, 1)$ üzerinde hemen her yerde $g = 0$ verir. O zaman bütün $\varphi$'ler için $2\varphi(0) = 0$'dır; bu ise yanlıştır. Distribüsyon olarak $|x|'' = 2\delta$'dır ve $\delta$ bir fonksiyon değildir.
:::

@fig:esb-weak tanımın iki tarafını alanlar olarak gösteriyor.

::: figure fig:esb-weak {fig=n11-esb-weak width=0.95}
(a) $u(x) = \max(1 - |x|, 0)$ şapka fonksiyonu ve bir $\varphi$ test fonksiyonu. (b) $u \varphi'$ çarpımı. (c) $(-1, 1)$ üzerinde $u' = -\operatorname{sgn} x$ zayıf türeviyle $u' \varphi$ çarpımı. Boyalı alanların, işaretleriyle sayıldığında, toplamı $0$'dır.
:::

## Yumuşatılmış fonksiyonlar

$u \in L^1_{\mathrm{loc}}(U)$ ve $V \Subset U$ olsun; $\varepsilon$, $V$'nin $\mathbb{R}^n \setminus U$'ya uzaklığının yarısından küçük olsun. $x \in V$ için
$$ u_\varepsilon(x) = (u * \rho_\varepsilon)(x) = \int_{B_\varepsilon(x)} u(y) \, \rho_\varepsilon(x - y) \, dy $$
konvolüsyonu $u$'nun yalnızca $U$'daki değerlerini gerektirir. $U$'nun kompakt bir alt kümesinin dışında $u = 0$ koyabiliriz; o zaman @thm:lcvx-mollifier-density, $u_\varepsilon$'un $V$ üzerinde pürüzsüz olduğunu söyler.

::: lemma lem:esb-mollify (Yumuşatılmış bir fonksiyonun türevi)
$u$'nun $U$ üzerinde $\partial^\alpha u$ zayıf türevi varsa $V$ üzerinde $\partial^\alpha u_\varepsilon = (\partial^\alpha u) * \rho_\varepsilon$'dur.
:::

::: proof
$x \in V$'yi sabit tutalım. $y \mapsto \rho_\varepsilon(x - y)$ fonksiyonu $U$ üzerinde bir test fonksiyonudur ve $\partial_y^\alpha [\rho_\varepsilon(x - y)] = (-1)^{|\alpha|} (\partial^\alpha \rho_\varepsilon)(x - y)$'dir. Demek ki @eq:esb-weak-derivative şunu verir:
$$ \partial^\alpha u_\varepsilon(x) = \int_U u(y) \, (\partial^\alpha \rho_\varepsilon)(x - y) \, dy = \int_U \partial^\alpha u(y) \, \rho_\varepsilon(x - y) \, dy . $$
:::

Zayıf türevler hakkındaki olguların çoğu bu lemmadan gelir: onları pürüzsüz fonksiyonlar için ispatlayın ve $\varepsilon \to 0$ olsun.

::: proposition prop:esb-constant (Sıfır gradyan)
$U$ bağlantılı olsun ve $u \in L^1_{\mathrm{loc}}(U)$'nun zayıf gradyanı $\nabla u = 0$ olsun. O zaman öyle bir $c$ sabiti vardır ki $U$ üzerinde hemen her yerde $u = c$ olur.
:::

Bir $B \Subset U$ yuvarı üzerinde $u_\varepsilon$ pürüzsüz fonksiyonlarının gradyanı $0$'dır, dolayısıyla bunlar sabittir ve $L^1(B)$'de $u$'ya yakınsarlar. @exr:esb-constant ispatı tamamlar.

## Cantor fonksiyonu

Hemen her yerde türevlenebilir bir fonksiyonun bir zayıf türevi olmayabilir. @pit:esb-almost kutusundaki basamak fonksiyonu sıçrar. Sıradaki örnek süreklidir.

::: example ex:esb-cantor (Sürekli ve hemen her yerde düz)
$(0, 1)$ üzerindeki $c$ Cantor fonksiyonu süreklidir, $0$'dan $1$'e artar ve Cantor kümesinin kuruluşunda çıkarılan her aralık üzerinde sabittir. Bu aralıkların toplam uzunluğu $1$'dir, dolayısıyla hemen her yerde $c' = 0$'dır (@prop:ldiff-cantor).

$c$'nin bir $g$ zayıf türevi olduğunu varsayalım. Çıkarılan her aralık üzerinde $c$ sabittir, dolayısıyla orada $g = 0$'dır. Buradan $(0, 1)$ üzerinde hemen her yerde $g = 0$'dır ve @prop:esb-constant gereğince $c$ sabittir. Bu yanlıştır. Demek ki $c$'nin zayıf türevi yoktur ve klasik türevi onun büyümesini betimlemez.
:::

$1$ boyutta N6'nın teorisi soruyu tam olarak cevaplar. Sınırlı bir aralık üzerindeki bir fonksiyonun $L^1$'de bir zayıf türevi olması, ancak ve ancak fonksiyon mutlak sürekli bir fonksiyonla hemen her yerde aynıysa geçerlidir (@thm:ldiff-ftc ve @exr:esb-interval). Daha yüksek boyutlarda, zayıf türevleri $L^p$'de olan bir fonksiyon, eksenlere paralel hemen her doğru üzerinde mutlak süreklidir (@exr:esb-lines). Ama sıradaki kısmın gösterdiği gibi, sürekli olmayabilir.

::: check chk:esb-weak
1. $u(x) = |x|^{1/2}$'nin $(-1, 1)$ üzerinde bir zayıf türevi var mıdır? Ya $u(x) = |x|^{-1/2}$'nin?
2. $f$, $x < \frac12$ için $f = 0$ ve $x > \frac12$ için $f = 1$ olan basamak fonksiyonu olmak üzere birim kare üzerinde $u(x, y) = f(x)$ olsun. $\partial_1 u$, $\partial_2 u$ ve $\partial_1 \partial_2 u$'dan hangileri zayıf türev olarak vardır?
3. @ex:esb-cantor içindeki ispat, çıkarılan aralıkların toplam uzunluğunun $1$ olduğunu nerede kullanır?
:::

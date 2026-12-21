---
title: "Bağlantı: cinsi bir olan yüzey olarak simit"
source: content/T4-elliptic-curves/08-complex-tori/07-ctor-link-g3.md
source_hash: "d9477678"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, kompakt yüzeyleri cinslerine göre sıralar. Bu kısım, bir kübiğin karmaşık noktalarını o sıralamada yerine koyar. Sonraki bölümler bu kısmı kullanmaz.

## Cinsi bir olan yüzey olarak simit {#sec:ctor-genus-surface link=G3}

G3, Bölüm 10, kompakt bağlantılı bir yüzeyin kulpunu tanımlar ve bir yüzey, $g$ kulplu bir küre olduğunda yüzeyin cinsinin $g$ olduğunu söyler (@def:ggb-genus). Böyle bir yüzeyin Euler karakteristiği $2 - 2g$'dir (@prop:ggb-genus-chi). $\mathbb{R}^3$ içindeki böyle iki yüzey, ancak ve ancak cinsleri aynı ise difeomorftur (@thm:ggb-classification). N2'deki dönel simidin (@eq:surf-torus, @fig:surf-torus) cinsi 1'dir.

$z = s\omega_1 + t\omega_2$ yazın; burada $s, t$ gerçek sayılardır. $z + \Lambda$ noktasını, $u = 2\pi s$ ve $v = 2\pi t$ alınarak @eq:surf-torus ile verilen noktaya götüren dönüşüm iyi tanımlıdır, pürüzsüzdür ve tersi de pürüzsüzdür. Yani $\mathbb{C}/\Lambda$, dönel simittir (@fig:ctor-torus). @thm:ell-uniformization ve @prop:ell-torus-curve gereğince, $\mathbb{C}$ üzerindeki her eliptik eğrinin karmaşık noktaları simide homeomorf bir yüzey oluşturur, dolayısıyla cinsi 1'dir. Kompakt simitten $E(\mathbb{C})$ üzerine giden sürekli birebir örten $\Phi$ dönüşümü bir homeomorfizmadır. Cins, $\mathbb{C}$ üzerindeki her tekil olmayan projektif eğri için tanımlıdır. İspatlamayacağımız klasik bir formül, derecesi $d$ olan tekil olmayan bir düzlem eğrisi için cinsi $(d - 1)(d - 2)/2$ olarak verir. Bu yüzden bir doğru ya da bir konik küre verir, bir kübik ise simit verir.

::: definition def:ctor-genus-one (Cinsi bir olan eğri)
$K$, $\mathbb{C}$'nin bir alt cismi olsun. $K$ üzerinde **cinsi bir olan eğri** (curve of genus one), $K$ üzerinde tanımlı tekil olmayan bir düzlem kübiği $C$'dir.
:::

$\mathbb{C}$ üzerinde böyle bir eğrinin bir bükümü vardır, çünkü Hesse eğrisi onu keser (@exr:cubc-nine-flexes). O hâlde @thm:glaw-cubic-to-weierstrass gereğince $\mathbb{C}$ üzerinde bir Weierstrass denklemi vardır, dolayısıyla $C(\mathbb{C})$ bir simittir ve ad yerindedir. Aritmetik soru $K$ ile ilgilidir. $C$'nin $C(K)$ içinde bir noktası varsa $C$, $K$ üzerinde bir eliptik eğridir. Nokta bir büküm ise bu, @thm:glaw-cubic-to-weierstrass teoremidir. Herhangi bir nokta için bu, ispatsız olarak verdiğimiz bir teoremdir [@silverman2009, Önerme III.3.1].

Nokta yoksa eğrinin $K$ üzerinde eliptik olması gerekmez. Selmer kübiği $3x^3 + 4y^3 + 5z^3 = 0$, $\mathbb{Q}$ üzerinde cinsi bir olan bir eğridir ve rasyonel noktası yoktur (@prop:tdsc-selmer-cubic). $\mathbb{C}$ üzerinde yine bir simittir ve hem $\mathbb{R}$ üzerinde hem de her $\mathbb{Q}_p$ üzerinde noktaları vardır.

::: check chk:ctor-link-g3
1. $\mathbb{C}/\Lambda$'nın Euler karakteristiği kaçtır?
2. $x^3 + y^3 = z^3$ Fermat kübiği $\mathbb{Q}$ üzerinde bir eliptik eğri midir? Bir rasyonel nokta söyleyin.
:::

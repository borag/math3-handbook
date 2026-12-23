---
title: "Bir tam taban"
source: content/T2-algebraic-number-theory/01-number-fields/05-nfld-basis.md
source_hash: "822f6c90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\sqrt d)$'nin tam sayıları, $a$ ve $b$ tam sayılarıyla $a + b\omega$ toplamlarıdır. Şimdi her sayı cisminin tam sayılarının böyle bir biçimi olduğunu gösteriyoruz. O zaman $K$'nin bir tam sayısı, $n$ rasyonel tam sayıdan oluşan bir vektör olarak saklanır.

::: definition def:nfld-integral-basis (Tam taban)
Bir $K$ sayı cisminin bir **tam taban**ı (integral basis), $K$'nin tam sayılarından oluşan ve şu özelliği taşıyan bir $\omega_1, \dots, \omega_n$ listesidir: her $\alpha \in \mathcal{O}_K$, $a_1, \dots, a_n \in \mathbb{Z}$'nin tek bir seçimi için $a_1\omega_1 + \dots + a_n\omega_n$'e eşittir.
:::

::: lean def:nfld-integral-basis
:::

Demek ki bir tam taban, $\mathcal{O}_K$ değişmeli grubunun bir tabanıdır. $K$'nin $\mathbb{Q}$ üzerinde, tam sayılardan oluşan bir tabanının bir tam taban olması gerekmez. $1, \sqrt{-3}$ listesi $\mathbb{Q}(\sqrt{-3})$'ün bir tabanıdır, ama $(1 + \sqrt{-3})/2$ onun tam sayı katsayılı bir bileşimi değildir.

::: theorem thm:nfld-integral-basis (Bir tam taban vardır)
$K$ derecesi $n$ olan bir sayı cismi olsun. O zaman $\mathcal{O}_K$, rankı $n$ olan bir serbest Abel grubudur. $K$'nin her tam tabanı aynı zamanda $K$'nin $\mathbb{Q}$ üzerinde bir tabanıdır.
:::

::: proof
$K$'nin $\mathbb{Q}$ üzerinde bir tabanını seçin. @prop:nfld-fractions gereğince, elemanlarının her birinin pozitif bir tam sayıyla çarpımı $\mathcal{O}_K$'nin içindedir. Demek ki $K$'nin $\mathbb{Q}$ üzerinde, bütün $e_i$'leri $\mathcal{O}_K$'nin içinde olan bir $e_1, \dots, e_n$ tabanı vardır.

$\alpha \in \mathcal{O}_K$ için $\alpha e_i$ çarpımları $K$'nin tam sayılarıdır, dolayısıyla $\mathbb{Q}$ üzerindeki izleri $\mathbb{Z}$'nin içindedir (A7, @lem:intx-trace-integral). Bu, değişmeli grupların şu homomorfizmasını verir:
$$ T \colon \mathcal{O}_K \to \mathbb{Z}^n, \qquad T(\alpha) = (\operatorname{Tr}(\alpha e_1), \dots, \operatorname{Tr}(\alpha e_n)) . $$ {#eq:nfld-trace-map}
$T$'nin birebir olduğunu gösterelim. $T(\alpha) = 0$ olsun. İz $\mathbb{Q}$ üzerinde doğrusaldır ve $e_i$'ler bir tabandır, dolayısıyla her $\beta \in K$ için $\operatorname{Tr}(\alpha\beta) = 0$ olur. $\alpha \neq 0$ ise $\beta = \alpha^{-1}$, $\operatorname{Tr}(1) = 0$ verir. Ama $\operatorname{Tr}(1) = n \neq 0$'dır. Demek ki $\alpha = 0$ olur.

O zaman $\mathcal{O}_K$, $\mathbb{Z}^n$'nin bir alt grubuna izomorftur ve bir $r \leq n$ rankıyla serbesttir (A4, @thm:snf-submodule-free). $\mathcal{O}_K$'nin $n$ tane $e_1, \dots, e_n$ elemanı $\mathbb{Z}$ üzerinde doğrusal bağımsızdır. Rankı $r$ olan bir serbest Abel grubunda herhangi $r + 1$ eleman bağımlıdır, dolayısıyla $r = n$ olur.

$\omega_1, \dots, \omega_n$ bir tam taban olsun. $\omega_i$'ler arasındaki rasyonel katsayılı bir bağıntı, ortak bir paydayla çarpıldıktan sonra tam sayı katsayılı bir bağıntı verir. Demek ki $\omega_i$'ler $\mathbb{Q}$ üzerinde bağımsızdır ve $n$ bağımsız eleman $K$'nin bir tabanını oluşturur.
:::

::: lean thm:nfld-integral-basis
:::

İspat, ifadenin söylediğinden fazlasını verir. Birebir $T$ dönüşümü $e_1, \dots, e_n$'yi bağımsız vektörlere gönderir ve bunlar $\mathbb{Z}^n$'nin sonlu indeksli bir alt grubunu üretir. Demek ki $e_i$'lerin tam sayı katsayılı toplamlarının $\mathcal{O}_K$ içindeki indeksi sonludur ve yalnızca sonlu sayıda payda olanaklıdır. Bölüm 2 bunu, ölçü olarak $(\operatorname{Tr}(e_ie_j))$ matrisinin determinantını alan bir algoritmaya dönüştürür.

::: corollary cor:nfld-ideal-rank (İdealler, rankı $n$ olan serbest gruplardır)
$I$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. O zaman $I$, rankı $n$ olan bir serbest Abel grubudur ve $\mathcal{O}_K/I$ halkası sonludur.
:::

::: proof
@prop:nfld-fractions gereğince $I$ ideali pozitif bir $m$ tam sayısı içerir, dolayısıyla $m\mathcal{O}_K \subseteq I \subseteq \mathcal{O}_K$ olur. $I$, rankı $n$ olan serbest bir grubun alt grubu olarak, bir $r \leq n$ rankıyla serbesttir. Rankı $n$ olan serbest $m\mathcal{O}_K$ grubunu içerir, dolayısıyla $r = n$ olur. $\mathcal{O}_K/I$ bölüm halkası $\mathcal{O}_K/m\mathcal{O}_K$'nin bir bölüm grubudur ve bu ikinci grup, $m^n$ elemanlı $(\mathbb{Z}/m\mathbb{Z})^n$'ye izomorftur.
:::

::: lean cor:nfld-ideal-rank
:::

::: example ex:nfld-ideal-basis (Bir idealin bir tabanı)
$\mathbb{Z}[\sqrt{-5}]$ içinde $I = (2, 1 + \sqrt{-5})$ olsun. $I$'nın elemanları $2$, $2\sqrt{-5}$, $1 + \sqrt{-5}$ ve $\sqrt{-5}(1 + \sqrt{-5}) = -5 + \sqrt{-5}$'in tam sayı katsayılı toplamlarıdır. $2\sqrt{-5} = 2(1 + \sqrt{-5}) - 2$ ve $-5 + \sqrt{-5} = (1 + \sqrt{-5}) - 3 \cdot 2$ olduğundan dördü de $2$ ile $1 + \sqrt{-5}$'in bileşimleridir. Demek ki $2, 1 + \sqrt{-5}$, $I$ grubunun bir tabanıdır ve $I$, $a \equiv b \pmod 2$ olan bütün $a + b\sqrt{-5}$ sayılarından oluşur. Bölüm halkasının iki elemanı vardır.
:::

Bu örnekte idealin iki üreteci aynı zamanda grubun bir tabanıdır. Bu şanstır. $(3)$ idealinin tek bir üreteci ve $3, 3\sqrt{-5}$ tabanı vardır.

## Tabanı değiştirmek

Bir cismin birçok tam tabanı vardır. $\omega_1, \dots, \omega_n$ bunlardan biri olsun ve $c_{ij} \in \mathbb{Z}$ olmak üzere $\eta_j = \sum_i c_{ij}\omega_i$ olsun. $\eta_j$'ler ancak ve ancak $C = (c_{ij})$ matrisinin, elemanları tam sayı olan bir tersi varsa, yani $\det C = \pm 1$ ise bir tam tabandır. $\mathbb{Q}(\sqrt{-5})$ için $1, \sqrt{-5}$ ve $1, 7 + \sqrt{-5}$ listeleri tam tabanlardır. $1, 2 + 3\sqrt{-5}$ listesinin determinantı $3$'tür ve bu liste, indeksi $3$ olan bir alt grubun tabanıdır.

## Halka için tek bir üreteç

Kuadratik bir cisim için $1, \omega$ bir tam tabandır, dolayısıyla $\mathcal{O}_K = \mathbb{Z}[\omega]$ olur. Cismin bir ilkel elemanı vardır ve burada tam sayılar halkasının da böyle bir elemanı vardır.

::: definition def:nfld-power-basis (Kuvvetlerden oluşan tam taban)
$K$'nin $1, \alpha, \dots, \alpha^{n-1}$ biçimindeki bir tam tabanına **kuvvetlerden oluşan tam taban** (power integral basis) denir. Böyle bir taban ancak ve ancak bir $\alpha \in \mathcal{O}_K$ için $\mathcal{O}_K = \mathbb{Z}[\alpha]$ ise vardır. Böyle bir tabanı olan bir cisme monojen denir.
:::

::: lean def:nfld-power-basis
:::

İki koşul şu nedenle uyuşur. $\mathcal{O}_K = \mathbb{Z}[\alpha]$ ise $\alpha$, $K$'yi üretir ve minimal polinomu, derecesi $n$ olan, tam sayı katsayılı monik bir polinomdur. Onunla bölme, $\mathbb{Z}[\alpha]$'nın her elemanını $\alpha^{n-1}$'e kadar olan kuvvetlerle yazar.

::: example ex:nfld-power-basis ($\mathbb{Q}(\sqrt[3]{10})$ içindeki $R$ halkası)
@ex:nfld-cbrt10 örneğinde ve @eq:nfld-cbrt10-products eşitliklerinde, $\theta = \sqrt[3]{10}$ olmak üzere $R = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}b$ halkasıyla karşılaştık. Ne $\mathbb{Z}[\theta]$ ne de $b$'nin paydası, $R$ için bir tek üreteç olduğunu düşündürür. Ama $b^2 = b + 2 + \theta$'dır, dolayısıyla $\theta = b^2 - b - 2$, $\mathbb{Z}[b]$'nin içindedir ve $R = \mathbb{Z}[b]$ olur. Bölüm 2 $R = \mathcal{O}_K$ olduğunu gösterir, dolayısıyla $1, b, b^2$ kuvvetlerden oluşan bir tam tabandır.
:::

Siklotomik cisimler de monojendir. $1, \zeta_5, \zeta_5^2, \zeta_5^3$ sayıları tam sayılardır ve $\mathbb{Q}(\zeta_5)$'in $\mathbb{Q}$ üzerinde bir tabanıdır; Bölüm 9, $\mathbb{Z}[\zeta_m]$'nin her $m$ için $\mathbb{Q}(\zeta_m)$'nin tam sayılar halkası olduğunu ispatlar. $1, \sqrt{-3}$'ün gösterdiği gibi, tam sayılardan oluşan ve $\mathbb{Q}$ üzerinde bir taban olan bir liste hiçbir zaman yeterli bir ispat değildir.

Her sayı cisminin kuvvetlerden oluşan bir tam tabanı var mıdır? Hesapladığımız her tam sayılar halkasının vardır. Ama cevap hayırdır: $x^3 - x^2 - 2x - 8$'in bir kökünün cisminin yoktur. Bu, Dedekind'in bir örneğidir ve Bölüm 4 onu, $2$'nin üstündeki asalların bir sayımıyla açıklar. Demek ki teoriyi bir tek üreteç üzerine kuramayız ve grubun $n$ üretecini veren yukarıdaki teorem, doğru genel ifadedir.

::: check chk:nfld-basis
1. $1, \sqrt 2, \sqrt 3, \sqrt 6$, $\mathbb{Q}(\sqrt 2, \sqrt 3)$'ün bir tam tabanı mıdır? $(\sqrt 2 + \sqrt 6)/2$'ye bakın.
2. Kübik bir cisimde $\mathcal{O}_K/2\mathcal{O}_K$'nin kaç elemanı vardır?
3. Hangi $a, b$ tam sayıları için $1, a + bi$, $\mathbb{Q}(i)$'nin bir tam tabanıdır?
:::

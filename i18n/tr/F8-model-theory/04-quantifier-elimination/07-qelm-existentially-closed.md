---
title: Olabilecek bütün çözümleri olan modeller
source: content/F8-model-theory/04-quantifier-elimination/07-qelm-existentially-closed.md
source_hash: "6a47a82f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y^2 = 2$ denkleminin $\mathbb{Q}$ içinde çözümü yoktur, ama daha büyük bir cisimde vardır. Cebirciler bir cismi, böyle her denklem çözülünceye kadar büyütür. Bu kısım aynısını herhangi bir tümevarımsal teorinin modelleri için yapar.

## Boşlukları olan sıralamalar

$T$'nin bir $\mathfrak{M}$ modelinin, $M$ içindeki parametrelerle, $T$'nin daha büyük bir modelinde doğru olan her ilkel formül $\mathfrak{M}$'de zaten doğruysa varlıksal kapalı olduğunu hatırlayın (@def:qelm-existentially-closed). Bu $T$'ye bağlıdır: daha büyük yapı olarak yalnızca $T$'nin modelleri sayılır.

::: example ex:qelm-existential-orders (Varlıksal kapalı sıralamalar)
$T$ doğrusal sıralamaların teorisi olsun. *Varlıksal kapalı doğrusal sıralamalar tam olarak uç noktasız yoğun doğrusal sıralamalardır.*

$\mathfrak{M}$ varlıksal kapalı olsun. $M$ içindeki $a < b$ noktalarının arasında hiçbir nokta olmadığını varsayalım. Bir $c$ noktası ekleyip onu $a$'nın ve $a$'nın altındaki bütün noktaların üstüne, $b$'nin ve $b$'nin üstündeki bütün noktaların altına koyabiliriz. Sonuç, $\exists y \, (a < y \wedge y < b)$'nin doğru olduğu bir doğrusal sıralamadır, ama bu formül $\mathfrak{M}$'de yanlıştır; bu bir çelişkidir. Aynı biçimde $\mathfrak{M}$'nin son noktası ve ilk noktası yoktur, çünkü iki uca da bir nokta ekleyebiliriz.

Tersine, $\mathfrak{M}$ uç noktasız ve yoğun, $\mathfrak{N} \supseteq \mathfrak{M}$ bir doğrusal sıralama olsun ve bir $\varphi$ ilkel formülü ile $M$ içindeki bir $a$ için $\mathfrak{N} \models \varphi(a)$ olsun. $\mathfrak{N}' = N \times \mathbb{Q}$ sözlük sıralaması uç noktasız ve yoğundur ve $\mathfrak{N}$'yi $(b, 0)$ noktaları olarak içerir. Bir varlıksal formül daha büyük yapıya geçer, dolayısıyla $\mathfrak{N}' \models \varphi(a)$ olur. $\operatorname{DLO}$ model tam olduğundan $\mathfrak{M} \preccurlyeq \mathfrak{N}'$ ve $\mathfrak{M} \models \varphi(a)$ olur.
:::

@fig:qelm-existential örneğin birinci yarısını gösterir.

::: figure fig:qelm-existential {fig=f8-qelm-existential width=0.95}
Üstte: gerçek sayıların sıralamasıyla $[0, 1] \cup [2, 3]$ sıralaması. $1$ ile $2$ arasında bir boşluğu ve iki uç noktası vardır. Altta: boşlukta bir $c$ noktası, $0$'dan önce bir noktası ve $3$'ten sonra bir noktası olan daha büyük bir sıralama. Üç ilkel formül üstte yanlış, altta doğrudur. Resim, daha büyük sıralamanın yine boşlukları olduğunu göstermez.
:::

Bir adım yetmez: yeni $c$ noktası yeni boşluklar yaratır. Bir zincire ihtiyacımız vardır.

Süregelen öbür örnekler de aynı biçimde davranır. Varlıksal kapalı kümeler sonsuz kümelerdir. $K$ üzerindeki bütün vektör uzaylarının teorisi için bunlar sonsuz uzaylardır. Varlıksal kapalı bir cisim cebirsel kapalıdır (@exr:qelm-fields) ve Bölüm 5 karşıtını ispatlar.

## Kuruluş

::: theorem thm:qelm-existentially-closed (Varlıksal kapalı genişlemeler)
$T$ bir tümevarımsal $\mathcal{L}$-teorisi ve $\mathfrak{M}$, $T$'nin bir modeli olsun. O zaman $T$'nin $\mathfrak{M} \subseteq \mathfrak{N}$ ve $\lvert N \rvert \leq \lvert M \rvert + \lvert \mathcal{L} \rvert$ olan varlıksal kapalı bir $\mathfrak{N}$ modeli vardır.
:::

::: proof
$\kappa = \lvert M \rvert + \lvert \mathcal{L} \rvert$ olsun. Bu sonsuz bir kardinaldir. İspatın iki adımı vardır. Birinci adım, parametreleri $M$ içinde olan bütün sistemleri çözer, ikinci adım bunu tekrarlar.

*Adım 1. $T$'nin büyüklüğü en çok $\kappa$ olan ve şu özelliği taşıyan bir $\mathfrak{M}' \supseteq \mathfrak{M}$ modeli vardır. $a$, $M$ içinde olmak üzere bir $\varphi(a)$ ilkel formülü, $T$'nin $\mathfrak{M}'$'nü genişleten bir modelinde doğruysa $\mathfrak{M}'$'nde doğrudur.*

Bir ilkel formülden ve $M$ içindeki bir sıralıdan oluşan en çok $\kappa$ ikili vardır. Bunları, bir $\lambda \leq \kappa$ ordinali için $\alpha < \lambda$ olmak üzere bir $(\varphi_\alpha, a_\alpha)$ listesi olarak yazın. $\alpha \leq \lambda$ için $T$'nin büyüklüğü en çok $\kappa$ olan $\mathfrak{M}_\alpha$ modellerini, $\alpha < \beta$ için $\mathfrak{M}_\alpha \subseteq \mathfrak{M}_\beta$ olacak biçimde tanımlarız.

- $\mathfrak{M}_0 = \mathfrak{M}$.
- $\varphi_\alpha(a_\alpha)$, $T$'nin en az bir $\mathfrak{K} \supseteq \mathfrak{M}_\alpha$ modelinde doğruysa böyle bir model seçin. $\lvert K \rvert > \kappa$ ise $\mathfrak{K}$'nin yerine, $M_\alpha$'yı içeren ve büyüklüğü $\kappa$ olan bir elemanter alt yapısını koyun (@thm:mstr-downward). $\mathfrak{M}_{\alpha + 1} = \mathfrak{K}$ olsun. Böyle bir model yoksa $\mathfrak{M}_{\alpha + 1} = \mathfrak{M}_\alpha$ olsun.
- Bir $\beta \leq \lambda$ limit ordinali için $\mathfrak{M}_\beta$, $\alpha < \beta$ olan $\mathfrak{M}_\alpha$'ların birleşimi olsun. $T$ tümevarımsal olduğundan, @thm:cpct-chang-los-suszko gereğince bu $T$'nin bir modelidir. Büyüklüğü en çok $\kappa \cdot \kappa = \kappa$'dır.

$\mathfrak{M}' = \mathfrak{M}_\lambda$ olsun. $\varphi_\alpha(a_\alpha)$'nın $T$'nin bir $\mathfrak{K}' \supseteq \mathfrak{M}'$ modelinde doğru olduğunu varsayalım. $\mathfrak{K}' \supseteq \mathfrak{M}_\alpha$ olduğundan $\alpha$'da birinci durumu seçtik ve $\mathfrak{M}_{\alpha + 1} \models \varphi_\alpha(a_\alpha)$ olur. Bir ilkel formül daha büyük yapılarda doğru kalır, dolayısıyla $\mathfrak{M}' \models \varphi_\alpha(a_\alpha)$ olur.

*Adım 2.* $\mathfrak{N}_0 = \mathfrak{M}$ olsun ve $i \in \mathbb{N}$ için $\mathfrak{N}_{i + 1}$, Adım 1'in $(\mathfrak{N}_i)'$ yapısı olsun. $\mathfrak{N}$ bu zincirin birleşimi olsun. Yine $T$ tümevarımsal olduğundan bu $T$'nin bir modelidir ve büyüklüğü en çok $\aleph_0 \cdot \kappa = \kappa$'dır. $\varphi(a)$, $N$ içindeki bir $a$ ile, $T$'nin bir $\mathfrak{K} \supseteq \mathfrak{N}$ modelinde doğru olan bir ilkel formül olsun. $a$ sıralısı sonludur, dolayısıyla bir $N_i$ içindedir. $\mathfrak{K} \supseteq \mathfrak{N}_{i + 1}$ olduğundan Adım 1 gereğince $\mathfrak{N}_{i + 1} \models \varphi(a)$ olur. Dolayısıyla $\mathfrak{N} \models \varphi(a)$ olur.
:::

İspat, listeler ve $\mathfrak{K}$ modelleri için seçim aksiyomunu kullanır. Sonucun tek olması gerekmez. Örneğin sıralamasıyla $\mathbb{Z}$, $\mathbb{Q}$'nun ve $\mathbb{R}$'nin içindedir ve iki sıralama da varlıksal kapalıdır.

::: example ex:qelm-no-closed-model (Tümevarımsal olmayan bir teori)
$T$, uç noktasız ayrık doğrusal sıralamaların teorisi olsun: her noktanın bir sonraki ve bir önceki noktası vardır. $\mathfrak{M}$ bir model olsun ve $b$, $a$'dan sonraki nokta olsun. Sözlük sıralamasıyla $M \times \{0, 1\}$ içinde her noktanın yine iki komşusu vardır. $m \in M$'yi $(m, 0)$ ile özdeşleştiririz. Daha büyük modelde $a$ ile $b$ arasında $(a, 1)$ noktası vardır ve böylece $\exists y \, (a < y \wedge y < b)$ doğru olur. Demek ki $T$'nin hiçbir modeli varlıksal kapalı değildir. Teorem uygulanmaz, çünkü $T$ tümevarımsal değildir (@ex:cpct-discrete).
:::

Varlıksal kapalı bir model $T$'nin aksiyomlarından fazlasını sağlar. Sonraki kısım, geri kalanını yazıp yazamayacağımızı sorar.

::: check chk:qelm-existentially-closed

1. Varlıksal kapalı bir doğrusal sıralamanın sonsuz olduğunu, @ex:qelm-existential-orders örneğinin sonucunu kullanmadan gösterin.
2. $T$ model tam olsun. $T$'nin varlıksal kapalı modelleri hangileridir?
3. $\mathbb{F}_2$ üzerindeki hangi vektör uzayları, $\mathbb{F}_2$ üzerindeki en çok $8$ elemanlı vektör uzaylarının teorisi için varlıksal kapalıdır?
:::

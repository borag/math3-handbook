---
title: "Düzenli yerel halkalar"
label: sec:rlr-regular
source: content/A7-commutative-algebra/11-regular-local-rings/03-rlr-regular.md
source_hash: "f6a2bdcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım ve ilk örnekler

::: definition def:rlr-regular-local (Düzenli yerel halka)
$\operatorname{edim} A = \dim A$ ise $(A, \mathfrak{m}, k)$ yerel Noether halkasına **düzenli yerel halka** (regular local ring) denir.
:::

::: lean def:rlr-regular-local
:::

@prop:rlr-dim-edim gereğince bu, $\mathfrak{m}$'nin $\dim A$ üreteçten oluşan bir üreteç kümesi olduğunu söyler. $\dim A \le \operatorname{edim} A$ sınırı kullanışlı bir test verir: $\mathfrak{m}$'nin $r$ üreteci varsa ve $\dim A \ge r$ ise $A$ düzenlidir ve boyutu $r$'dir. Boyut $0$ iken tanım $\mathfrak{m} = 0$ olmasını ister. Demek ki boyutu $0$ olan düzenli yerel halkalar cisimlerdir ve $k[x]/(x^2)$ düzenli değildir.

::: example ex:rlr-first (Düzenli yerel halkalar)
- $\mathbb{Z}_{(p)}$'nin maksimal ideali $(p)$, boyutu $1$'dir.
- $k[[x_1, \dots, x_n]]$, $k[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$'nin tamlamasıdır (@prop:acmp-power-series). Noether halkasıdır ve yereldir, maksimal ideali $(x_1, \dots, x_n)$'dir ve @cor:hsam-completion gereğince boyutu $n$'dir. Demek ki düzenlidir.
- $\mathbb{Z}[x]_{(p, x)}$ halkasının maksimal ideali $(p, x)$'tir ve $0 \subset (p) \subset (p, x)$ zinciri $\dim \ge 2$ verir. Demek ki boyutu $2$ olan düzenli bir halkadır ve hiçbir cisim içermez.
:::

@ex:rlr-edim gereğince düğüm, sivri nokta ve koni orijinde düzenli değildir. @fig:rlr-edim iki eğriyi bir doğruyla karşılaştırır.

::: figure fig:rlr-edim {fig=a7-rlr-edim width=0.95}
Orijinde bir doğru, bir düğüm ve bir sivri nokta, yerel halkanın boyutu ve gömme boyutuyla birlikte. Halka, sayıların çakıştığı doğru için düzenlidir. İki tekil eğrinin sayıları $1$ ve $2$'dir.
:::

## Afin uzayın noktaları

Cebirsel kapalı bir cisim üzerinde $k[x_1, \dots, x_n]$'nin maksimal idealleri, $n$ üreteçli $(x_1 - a_1, \dots, x_n - a_n)$ idealleridir. Başka cisimler üzerinde daha çok maksimal ideal vardır; $\mathbb{R}[x]$ içindeki $(x^2 + 1)$ böyledir. Bunlar daha çok üretece ihtiyaç duymaz.

::: proposition prop:rlr-polynomial-local (Afin uzayın yerel halkaları)
$k$ herhangi bir cisim, $P = k[x_1, \dots, x_n]$ ve $\mathfrak{n}$, $P$'nin bir maksimal ideali olsun. O zaman $\mathfrak{n}$, $n$ elemanla üretilir ve $P_{\mathfrak{n}}$, boyutu $n$ olan düzenli bir yerel halkadır.
:::

::: proof
Her değişken için bir üreteç buluruz. $0 \le i \le n$ için $P_i = k[x_1, \dots, x_i]$ ve $\mathfrak{n}_i = \mathfrak{n} \cap P_i$ koyun. $P_i \subseteq P$ içermesine uygulanan @prop:nlst-residue-fields gereğince $\mathfrak{n}_i$, $P_i$'nin bir maksimal idealidir. Demek ki $K_i = P_i/\mathfrak{n}_i$ bir cisimdir.

$\mathfrak{n}_i$'nin $i$ elemanla üretildiğini $i$ üzerinden tümevarımla gösteririz. $i = 0$ için $\mathfrak{n}_0 = 0$'dır. $i \ge 1$ için $P_i = P_{i-1}[x_i]$'nin $\mathfrak{n}_{i-1}P_i$'ye göre bölüm halkası $K_{i-1}[x_i]$'dir. $\mathfrak{n}_i$'nin görüntüsü bu esas ideal bölgesinin bir maksimal idealidir, dolayısıyla tek bir polinom onu üretir. Bunu bir $h_i \in \mathfrak{n}_i$'ye kaldırın. O zaman $\mathfrak{n}_i = \mathfrak{n}_{i-1}P_i + (h_i)$ olur ve bunun $i$ üreteci vardır.

Demek ki $\mathfrak{n} = \mathfrak{n}_n$'nin $n$ üreteci vardır ve bunlar $P_{\mathfrak{n}}$'nin maksimal idealini üretir. @cor:nlst-polynomial-dimension gereğince $\mathfrak{n}$'nin yüksekliği $n$'dir ve $\dim P_{\mathfrak{n}} = n$ olur. Demek ki $\operatorname{edim} P_{\mathfrak{n}} \le n = \dim P_{\mathfrak{n}}$ olur ve $P_{\mathfrak{n}}$ düzenlidir.
:::

::: lean prop:rlr-polynomial-local
:::

$\mathbb{R}[x, y]$ içindeki $\mathfrak{n} = (x^2 + 1, y - x)$ için kalan sınıfı cismi $\mathbb{C}$'dir. İspat $h_1 = x^2 + 1$ ve $h_2 = y - x$'i bulur. Kotanjant uzayın boyutu $\mathbb{C}$ üzerinde $2$, $\mathbb{R}$ üzerinde $4$'tür.

## Boyut bir

::: proposition prop:rlr-dimension-one (Boyutu bir olan düzenli halkalar)
$(A, \mathfrak{m}, k)$, boyutu $1$ olan bir yerel Noether halkası olsun. O zaman $A$ ancak ve ancak bir ayrık değerleme halkası ise düzenlidir.
:::

::: proof
Bir DVR'nin maksimal ideali @thm:dede-dvr gereğince esas idealdir, dolayısıyla $\operatorname{edim} A \le 1 = \dim A$ olur ve $A$ düzenlidir.

Tersine, $\mathfrak{m} = (\pi)$ olsun. Önce $A$'nın bir tamlık bölgesi olduğunu gösteririz. $\pi$ nilpotent olsaydı $\mathfrak{m}$ biricik asal olurdu ve $\dim A = 0$ olurdu. Demek ki her $n$ için $\pi^n \ne 0$'dır. $a, b \in A$ sıfırdan farklı olsun. Krull kesişim teoremi (@thm:acmp-krull-intersection) gereğince $\bigcap_n \mathfrak{m}^n = 0$'dır. Demek ki $a \in (\pi^r)$ olan en büyük bir $r$ vardır ve $u \notin \mathfrak{m}$, yani $u$ tersinir olmak üzere $a = u\pi^r$ olur. Aynı biçimde, tersinir bir $v$ ile $b = v\pi^s$ olur. O zaman $ab = uv\pi^{r+s} \ne 0$'dır. Demek ki $A$, maksimal ideali esas olan bir tamlık bölgesidir ve @thm:dede-dvr uygulanır.
:::

::: lean prop:rlr-dimension-one
:::

Demek ki düzenli yerel halkalar DVR'leri her boyuta genelleştirir. $A$'nın bir tamlık bölgesi olduğu varsayımına burada gerek yoktur. Sonraki kısım bunu her boyutta ispatlar.

::: check chk:rlr-regular
1. $\mathbb{Z}/p^2$ düzenli bir yerel halka mıdır? $\mathbb{Z}/p$ öyle midir?
2. $\mathbb{Q}[x, y]$'nin $(\sqrt 2, \sqrt 2)$ noktasındaki maksimal ideali, yani $x, y \mapsto \sqrt 2$'nin çekirdeği için iki üreteç bulun.
3. $n \ge 1$ olmak üzere, hangi $n$ için $k[x, y]/(y - x^n)$'nin orijindeki yerel halkası bir DVR'dir?
:::
